# CAM Workflow – How a Case Moves Between Stages

Endpoint: `POST /camWeb/applicationInfo?command=workflow`
Code: `CamFinalCalulationsController.workflow(...)`

> The file has **two** methods with this mapping. The one at **line ~727 is commented out** (a `/*` opens at line 722).
> The **live** method starts at **line ~1777** and ends around line 2763. Everything below describes the live method.

---

## 1. Core idea: status = role holding the case

`lead_application_loan_details.status` holds the **role ID whose queue the case is in**.
Moving a case means: work out the next role → `status = nextStatus` → save → write a tracker entry.
The case then appears on that role's dashboard.

The code treats status and role ID as the same thing:
- `alphaLimitMasterRepository.getSanctionLimitDesignationRoleId(...)` returns a `role_id`, which is then passed to `getCurrentStatusData(...)` as a `current_status`.
- The skip check counts users of **role = status** mapped to the branch (`alpha_master_branch_mapping`).

---

## 2. Rules table: `alpha_workflow_role_management_model`

| Column | Meaning |
|---|---|
| `current_status` | Stage / role the case is at now |
| `ipa_flag` | `1` = IPA (in-principle approval) ladder, `0` = final sanction ladder |
| `next_status` | Normal next stage |
| `rework_stage` | Stage for rework / send-back (not used by `workflow()`) |
| `sanction_stage` | Where the case goes when the current role **is the final approver** |
| `sequence` | Position in the approval ladder (higher = more senior) |
| `sanction_generate` | Value written to `sancation_generate` on a normal move |
| `skip_level` | `1` = skip the next level if no user of that role is mapped to the branch |
| `sanction_stage_sanction_generate` | Value written to `sancation_generate` when moving to `sanction_stage` |
| `sanction_rights` | `1` = this role sanctions; the user must have an `alpha_limit_master` row |

Other tables used:

| Table | Used for |
|---|---|
| `alpha_case_submit_validation (loan_status, role)` | Is this role allowed to submit at this status? (also stops double-submit) |
| `alpha_limit_master` | Sanction limit (`max_amt`) per user / business unit |
| `alpha_master_branch_mapping` | Which users (roles) are mapped to the branch, used for skipping |
| `alpha_cam_deviation.deviation_role_id` | Roles that must approve open deviations |
| `alpha_tracker_management_model (current_status, next_status)` | Tracker message for the move; **must exist** for every move |
| `alpha_modal_event_master` | IPA flag of the application |

> The old `cam_workflow` table (`AlphaCamWorkFlow`) appears only in commented-out code in this method.

---

## 3. Step by step

### Phase 1 – Checks (any failure goes back to the deviation screen with a message)

1. No `token` in the session → login page.
2. No `alpha_case_submit_validation` row for (current status, user role) → back to the dashboard.
3. `validationCAMToMifinCaseMove.validateLoanDetails(...)`.
4. **Only at status 21 and 28**: ROI deviation, Maatrum status (Rejected = blocked), NirnAI report must be approved (at 28),
   and **auto deviations** run (tenor, geo limit, SBL BT, agri – e.g. `checkAgriLoanDeviationRj`, …).
5. Any rejected deviation → *"Deviation Rejected Please rework this case"*.
6. **At 27**: special approvers (ZBH / NSM / SBM / FCU / FCU Head) must have approved.

### Phase 2 – Work out `nextStatus` (lines ~2085–2168)

Three rows are loaded from `alpha_workflow_role_management_model` (all filtered by `ipa_flag`):

| Variable | Source | Meaning |
|---|---|---|
| `Current` | `getCurrentStatusData(status)` | Where the case is now |
| `Limit` | `getSanctionLimitDesignationRoleId(branch, amount, BU)` | Role that can sanction this loan amount |
| `Sanction` | `getMaxRoleData(appId)` | Most senior role among open deviation approvers |

```
maxSeq = max(Limit.sequence, Sanction.sequence)          // highest approver needed

if Current.sanction_rights == 1 and user has no limit row
      -> "Sanction LIMIT Not Found! Please Update Sanction Limit First!"

if Current.sequence >= maxSeq:
      nextStatus = Current.sanction_stage                // final approver -> IPA done / sanctioned
      sanctionGenerate = Current.sanction_stage_sanction_generate
elif Current.skip_level == 0:
      nextStatus = Current.next_status                   // normal next level
      sanctionGenerate = Current.sanction_generate
else:
      walk up from next_status:
        while no user of that role is mapped to the branch:
            move to that level's next_status
            stop if that level's sequence == maxSeq
        nextStatus = first level that has a mapped user (or the maxSeq level)
```

**In short:** the case climbs the ladder one level at a time until it reaches the most senior role required,
either by **loan amount (sanction limit)** or by a **deviation**. That role's submit sends it to `sanction_stage`.
Levels with nobody mapped at the branch are skipped (when `skip_level = 1`).

### Phase 3 – Checks on the target stage

- No `alpha_tracker_management_model` row for (current, next) → *"Status Not Found!"*.
- `nextStatus` is 27 or 28 → pending bureau variation (FCU) blocks the move.
- `nextStatus` is 26 or 27 → life insurance is recalculated.
- `nextStatus` is 27 → *"Deviation Approval Is Pending."* if any deviation is still open.

### Phase 4 – Save

- Stage-specific records: CRIF checkbox (27), bureau status snapshot (100), ROI calculation audit (21 / 28),
  static top-up bank account (27), IPA / final sanction parameter history.
- The move itself (line ~2432):
  ```java
  leadApplicationLoanDetails.setSancationGenerate(sanctionGenerate);
  leadApplicationLoanDetails.setStatus(nextStatus);
  leadApplicationLoanDetailsRepository.save(leadApplicationLoanDetails);
  alphaTrackerService.trackerTrail(applicationId, nextStageMesssge, user);
  ```
- Partner app update (lead source `APAC000005`): status 28 → 11, 27 → 12, 100 → 13.
- Emails / SMS (IPA done, medical-test mail, ops mail), then back to the dashboard.

---

## 4. Current data (UAT)

Column mapping was inferred from the values (no headers in the export); please confirm against the table.

### Ladder 1 – IPA (`ipa_flag = 1`) → ends at **28 (IPA done)**

| seq | current_status | next_status | sanction_stage | rework_stage | skip_level | sanction_rights | sanction_generate | sanction_stage_sanction_generate |
|---|---|---|---|---|---|---|---|---|
| 1 | 21 | 22 | 22 | 4 | 0 | 0 | 0 | 0 |
| 2 | 22 | 55 | 28 | 21 | 1 | 0 | 0 | 0 |
| 3 | 55 | 61 | 28 | 21 | 1 | 1 | 0 | 0 |
| 4 | 61 | 23 | 28 | 21 | 0 | 1 | 0 | 0 |
| 5 | 23 | 42 | 28 | 21 | 1 | 1 | 0 | 0 |
| 6 | 42 | 45 | 28 | 21 | 1 | 1 | 0 | 0 |
| 7 | 45 | 47 | 28 | 21 | 0 | 1 | 0 | 0 |
| 8 | 24 | 25 | 28 | 21 | 0 | 1 | 0 | 0 |
| 9 | 47 | 25 | 28 | 21 | 0 | 1 | 2 | 0 |
| 10 | 25 | 27 | 28 | 21 | 0 | 1 | 0 | 0 |

```
21 → 22 → 55 → 61 → 23 → 42 → 45 → 47 → 25
              (final approver submits) ──► 28  IPA DONE
```

### Ladder 2 – Final sanction (`ipa_flag = 0`) → ends at **27 (sanctioned)**, then ops

| seq | current_status | next_status | sanction_stage | rework_stage | skip_level | sanction_rights | sanction_generate | sanction_stage_sanction_generate |
|---|---|---|---|---|---|---|---|---|
| 11 | 21 | 22 | 22 | 4 | 0 | 0 | 0 | 0 |
| 12 | 22 | 55 | 55 | 28 | 1 | 0 | 0 | 0 |
| 13 | 28 | 55 | 55 | 8 | 1 | 0 | 0 | 0 |
| 14 | 55 | 61 | 27 | 28 | 1 | 1 | 0 | 2 |
| 15 | 61 | 23 | 27 | 28 | 0 | 1 | 0 | 2 |
| 16 | 23 | 42 | 27 | 28 | 1 | 1 | 0 | 2 |
| 17 | 42 | 45 | 27 | 28 | 1 | 1 | 0 | 2 |
| 18 | 45 | 47 | 27 | 28 | 0 | 1 | 0 | 2 |
| 19 | 24 | 25 | 27 | 28 | 0 | 1 | 0 | 2 |
| 20 | 47 | 25 | 27 | 28 | 0 | 1 | 0 | 2 |
| 21 | 27 | 100 | 100 | 28 | 0 | 0 | 0 | 2 |
| 22 | 25 | 27 | 27 | 28 | 0 | 1 | 0 | 2 |
| 23 | 100 | 26 | 26 | 27 | 0 | 0 | 2 | 1 |

```
28 → 55 → 61 → 23 → 42 → 45 → 47 → 25
         (final approver submits) ──► 27 SANCTIONED ──► 100 ──► 26
```

### Main stage numbers (meaning inferred from code; real labels are in `alpha_tracker_management_model`)

| Status | Meaning in code |
|---|---|
| 21 | Credit appraisal before IPA (IPA LTV used, auto deviations run) |
| 28 | IPA done (IPA SMS / mails, partner status 11, auto deviations + NirnAI check run again) |
| 26 | Stage after ops (life insurance recalculated) |
| 27 | Final sanction / Branch QC (all deviations must be approved, CRIF checkbox, top-up bank, partner status 12) |
| 100 | Sent to central ops / pass to MiFin (bureau snapshot, partner status 13 "disbursement pending") |
| 22, 55, 61, 23, 42, 45, 47, 24, 25 | Approval levels (role IDs); names to be filled from the role master |

---

## 5. Example

Final ladder, case at **28**, loan amount needs role **61**'s sanction limit (seq 15), no deviations:

1. At 28 (seq 13 < 15) → `next_status` **55**. If no user with role 55 is mapped to the branch (`skip_level = 1`), skip to **61**.
2. Role 61 submits (seq 15 ≥ 15) → `sanction_stage` **27**.
3. 27 submits → **100**; 100 submits → **26**.

With an agri deviation that needs role **42** (seq 17): `maxSeq = 17`, so the case must also pass **23** and **42** before reaching **27**.

---

## 6. Problems found in the current data

1. **Role 24 can never receive a case.** No row has `next_status = 24` (42 → 45 → 47 → 25; 24 → 25 is never reached).
   If role 24 is the sanction-limit role (IPA seq 8 / final seq 19), the case goes 45 → 47, and 47 (seq 9 / 20) already
   passes `maxSeq`, so it is sanctioned there and role 24 is silently skipped.
   Fix (if 24 is meant to approve): put it in the chain, e.g. `45 → 24 → 47`.
2. **Role 25 has a higher `sequence` (22) than role 27 (21) on the final ladder.** It still works (a case at 27 goes to
   100 either way), but the order is confusing when reading the data.
3. **No sanction-limit row means the case cannot move.** If no `alpha_limit_master` user mapped to the branch covers the
   amount, `getSanctionLimitDesignationRoleId` returns 0 → `getCurrentStatusData(0)` returns nothing →
   `Limit.getSequence()` throws a NullPointerException. The submit fails, usually without a clear message.
4. **`rework_stage` is not used by `workflow()`.** It belongs to the rework / send-back flow.

---

## 7. Why a case does not move – checklist

| Symptom | Check |
|---|---|
| Submit returns to dashboard, nothing happens | `alpha_case_submit_validation` row for (status, role) |
| "Sanction LIMIT Not Found!" | `alpha_limit_master` row for the user and business unit (`status = 'A'`) |
| "Status Not Found!" | `alpha_tracker_management_model` row for (current_status, next_status) |
| "Deviation Approval Is Pending." / "Deviation Rejected…" | `alpha_cam_deviation` rows for the case |
| "<designation> not approved deviation" | Special approver deviations at status 27 |
| "Bureau Variation Approval Is Pending" | FPR details (type 108) for the case |
| Case goes to an unexpected role | `sequence`, `skip_level` and branch mapping (`alpha_master_branch_mapping`) |
| Submit fails silently | Server log: `ERROR In CamFinalCalulationsController:Workflow` (e.g. NullPointerException from a missing limit row) |



Parsing comments with a script isn't reliable here, so I'll read the compiled class instead. It contains only the code that actually runs.

The method at line 727 is an old, commented-out copy: a comment opens at line 722. The live endpoint starts at line 1777, so I'm reading that one.

How /applicationInfo?command=workflow moves a case

The file has two methods with this mapping:

Line 727 is dead code. A /* comment opens at line 722, so this copy is commented out.
Line 1777 is the live method. It's the one compiled into the class, and it runs until line 2763.

Everything below is about the live method.

The key idea: status = the role holding the case

lead_application_loan_details.status holds the ID of the role whose queue the case is in. The code treats status numbers and role IDs as the same thing:

getSanctionLimitDesignationRoleId(...) returns a role_id, and the code uses it as a current_status.
The skip check counts users with role = that status mapped to the branch.

So "moving the case" means working out the next role, saving status = nextStatus, and the case appears in that role's dashboard.

The rules table: alpha_workflow_role_management_model
Column	Meaning
current_status	stage/role the case is at now
sequence	position in the approval ladder (higher means more senior)
next_status	normal next stage
skip_level	1 = skip the next level if no user with that role is mapped to the branch
sanction_stage	where to go when this level is the final approver
sanction_generate, sanction_stage_sanction_generate	value for sancation_generate (controls sanction letter generation)
sanction_rights	1 = this role sanctions, so the user needs an alpha_limit_master row
ipa_flag	separate ladder for IPA (in-principle approval) vs final sanction

The older cam_workflow table (AlphaCamWorkFlow) appears only in commented-out code in this method.

Step by step (live method)
Phase 1: Checks (any failure sends the user back to the deviation screen with a message)
Session: no token in the session → login page.
Is this role allowed to submit at this status? alpha_case_submit_validation (loan_status, role) → no row means back to the dashboard. This also blocks forwarding the same case twice.
Loan detail checks: validationCAMToMifinCaseMove.validateLoanDetails(...)
At stages 21 and 28 only: ROI deviation, Maatrum status (Rejected → blocked), NirnAI technical report must be approved (at 28), plus the auto deviations. This is where checkAgriLoanDeviationRj, tenor, geo-limit and the other automatic deviations run.
Rejected deviations: "Deviation Rejected Please rework this case"
At 27: special approvers (ZBH, NSM, SBM, FCU, FCU Head) must have approved → "<designation> not approved deviation".
Phase 2: Working out nextStatus (lines 2085–2168)

The code loads three rows from the rules table, all filtered by ipa_flag:

Variable	Source	Meaning
Current	getCurrentStatusData(status)	where the case is now
Limit	the role from alpha_limit_master whose max_amt ≥ loan amount for this branch and BU	who can sanction this amount
Sanction	getMaxRoleData(appId)	the most senior role among active deviation approvers (alpha_cam_deviation.deviation_role_id)
maxSeq = max(Limit.sequence, Sanction.sequence)     // highest approver needed

if Current.sanction_rights == 1 and user has no limit row  -> "Sanction LIMIT Not Found!"

if Current.sequence >= maxSeq:
      nextStatus = Current.sanction_stage            // this user is the final approver -> sanction / IPA done
elif Current.skip_level == 0:
      nextStatus = Current.next_status               // normal next level
else:
      walk up from next_status:
        while no user of that role is mapped to the branch:
            move to that level's next_status
            stop if that level's sequence == maxSeq
        nextStatus = first level that has a mapped user (or the maxSeq level)

In plain words, the case climbs the ladder one level at a time until it reaches the most senior role required, either by the loan amount (sanction limit) or by a deviation. That role's submit sends it to the sanction stage. Levels with nobody mapped at the branch are skipped.

Phase 3: Checks on the target stage
Tracker message: alpha_tracker_management_model (current_status, next_status) must exist, otherwise "Status Not Found!". So every allowed move must be set up in that table.
nextStatus is 27 or 28 → pending bureau variation (FCU) blocks it.
nextStatus is 26 or 27 → life insurance is recalculated.
nextStatus is 27 → "Deviation Approval Is Pending." if any deviation is still open.
Phase 4: Saving (around line 2295)
Stage-specific records: CRIF checkbox (27), bureau status snapshot (100), ROI calculation audit (21/28), the static top-up bank account (27), and IPA or final sanction parameter history.
The move itself:
leadApplicationLoanDetails.setSancationGenerate(sanctionGenerate);
leadApplicationLoanDetails.setStatus(nextStatus);           // line 2432
leadApplicationLoanDetailsRepository.save(leadApplicationLoanDetails);
alphaTrackerService.trackerTrail(applicationId, nextStageMesssge, user);   // history entry
Partner app update (lead source APAC000005): status 28 → 11, 27 → 12, 100 → 13.
Emails and SMS (IPA done mail, medical-test mail, ops mail), then back to the dashboard.
The main stage numbers

These meanings come from how the code treats each number. The real labels are in alpha_tracker_management_model.

Status	Meaning in the code
21	Credit appraisal before IPA (IPA LTV is used, auto deviations run)
28	IPA done (IPA SMS and mails, partner gets 11; auto deviations and NirnAI check run again)
26	intermediate approval level (life insurance recalculated)
27	Final sanction / Branch QC (all deviations must be approved, CRIF checkbox, top-up bank, partner gets 12)
100	Sent to central ops / pass to MiFin (bureau snapshot, partner gets 13 "disbursement pending")
others	role-level approval stages between those (BCM, ZCM, CRO and so on), each a role ID
Example

A ₹32L case at status 21 with an agri deviation that a ZCM must approve:

The BCM submits. Limit is the role allowed to sanction ₹32L, Sanction is the ZCM. maxSeq is the higher of the two.
The BCM's sequence is below maxSeq, so the case goes to next_status, skipping roles with nobody mapped at the branch.
It moves up level by level. When the user at maxSeq submits, nextStatus = sanction_stage, which takes it to IPA done or final sanction.
Every move writes status and a tracker entry, so you can follow the path in the tracker table.

If a case doesn't move, the cause is usually data: a missing alpha_case_submit_validation row, a missing alpha_tracker_management_model pair, no alpha_limit_master row for the user, or a pending or rejected deviation.

alpha_workflow_role_management_model

1					1			21	1	22	4	22	1	0	0	0	0
2					1			22	1	55	21	28	2	0	1	0	0
3					1			55	1	61	21	28	3	0	1	0	1
4					1			61	1	23	21	28	4	0	0	0	1
5					1			23	1	42	21	28	5	0	1	0	1
6					1			42	1	45	21	28	6	0	1	0	1
7					1			24	1	25	21	28	8	0	0	0	1
8					1			25	1	27	21	28	10	0	0	0	1
9					1			21	0	22	4	22	11	0	0	0	0
10					1			22	0	55	28	55	12	0	1	0	0
11					1			28	0	55	8	55	13	0	1	0	0
12					1			55	0	61	28	27	14	0	1	2	1
13					1			61	0	23	28	27	15	0	0	2	1
14					1			23	0	42	28	27	16	0	1	2	1
15					1			42	0	45	28	27	17	0	1	2	1
16					1			24	0	25	28	27	19	0	0	2	1
17					1			25	0	27	28	27	22	0	0	2	1
18					1			27	0	100	28	100	21	0	0	2	0
19					1			100	0	26	27	26	23	2	0	1	0
20					1			45	1	47	21	28	7	0	0	0	1
21					1			45	0	47	28	27	18	0	0	2	1
22					1			47	1	25	21	28	9	2	0	0	1
23					1			47	0	25	28	27	20	0	0	2	1

this is my value

Here's how your rows work as two ladders. Your paste has no column headers, so I mapped the columns from the values. Each row reads as:

id … record_status | current_status | ipa_flag | next_status | rework_stage | sanction_stage | sequence | sanction_generate | skip_level | sanction_stage_sanction_generate | sanction_rights

The fit is clear: sequence runs 1–23 with no repeats, ipa_flag is 1 on IPA rows and 0 on final rows, and skip_level and sanction_rights are 0/1. Please confirm this against the real column headers.

Ladder 1: IPA (ipa_flag = 1), ends at 28 = IPA done
seq	Status (role)	next	sanction_stage	skip	sanction rights
1	21	22	22	0	0
2	22	55	28	1	0
3	55	61	28	1	1
4	61	23	28	0	1
5	23	42	28	1	1
6	42	45	28	1	1
7	45	47	28	0	1
8	24	25	28	0	1
9	47	25	28	0	1
10	25	27	28	0	1
21 → 22 → 55 → 61 → 23 → 42 → 45 → 47 → 25
                   (whoever is the final approver submits) ──► 28  IPA DONE
Ladder 2: Final sanction (ipa_flag = 0), ends at 27 = sanctioned, then ops
seq	Status (role)	next	sanction_stage	skip	sanction rights
11	21	22	22	0	0
12	22	55	55	1	0
13	28 (IPA done)	55	55	1	0
14	55	61	27	1	1
15	61	23	27	0	1
16	23	42	27	1	1
17	42	45	27	1	1
18	45	47	27	0	1
19	24	25	27	0	1
20	47	25	27	0	1
21	27 (sanctioned)	100	100	0	0
22	25	27	27	0	1
23	100 (ops / MiFin)	26	26	0	0
28 → 55 → 61 → 23 → 42 → 45 → 47 → 25
         (final approver submits) ──► 27 SANCTIONED ──► 100 ──► 26
How the code uses these rows on Submit

When someone submits:

Find the target. maxSeq is the higher of:
the sequence of the role whose sanction limit (alpha_limit_master.max_amt) covers the loan amount for this branch and BU, and
the sequence of the most senior role that must approve an open deviation.
Current sequence ≥ maxSeq: this user is the final approver, so the case goes to sanction_stage: 28 on the IPA ladder, 27 on the final ladder.
Otherwise: the case goes to next_status. If skip_level = 1, levels with no user of that role mapped to the branch are skipped. That's possible after 22, 55, 23 and 42.
status and sancation_generate are saved, and a tracker entry is written.

Example (final ladder): the case is at 28, the loan needs role 61's sanction limit (seq 15), and there are no deviations.

At 28 (seq 13 < 15): go to next_status 55. If nobody at the branch has role 55, skip to 61.
61 submits (seq 15 ≥ 15): go to sanction_stage 27.
27 submits: 100. 100 submits: 26.

If an agri deviation needs role 42 (seq 17), maxSeq becomes 17, and the case also has to go through 23 and 42 before reaching 27.

Problems I see in this data
Role 24 can never receive a case. No row has next_status = 24: 42 → 45 → 47 → 25, and 24 → 25 isn't reached. If 24 is the sanction-limit role (IPA seq 8, final seq 19), the case jumps from 45 to 47, and 47 (seq 9 / 20) already passes maxSeq, so it sanctions there. Role 24 is silently skipped. If role 24 is meant to approve, it needs to be in the chain, e.g. 45 → 24 → 47.
Role 25 has a higher sequence (22) than role 27 (21) on the final ladder. It works today, because the code only compares against maxSeq. It's confusing, though: a role-25 deviation makes maxSeq = 22, so a case already at 27 still has seq 21 < 22. It goes to next_status 100 anyway, so nothing breaks, but the order doesn't read logically.
No sanction-limit row means the case can't move. If no alpha_limit_master user mapped to the branch covers the amount, getSanctionLimitDesignationRoleId returns 0. Then getCurrentStatusData(0) finds nothing, and Limit.getSequence() throws a NullPointerException. The submit fails, usually with no clear message to the user.
rework_stage (4, 21, 28, 8, 27) isn't used by workflow(). It's for the rework/send-back flow.

I don't know which role name each number is (21, 22, 55, 61, 23, 42, 45, 47, 24, 25). Share the role ID → designation list (e.g. from user_data or your role master) and I'll add names to both ladders. Then you can check that 24 being skipped is really a mistake.

give me the md file

How a CAM case moves between stages, using your workflow table data and the problems found in it.

md
CAM_Workflow_Stage_Movement.md
11.2 kB

I've written the Markdown file: CAM_Workflow_Stage_Movement.md.

It covers:

The core idea: status is the ID of the role that holds the case.
The rules table: every column of alpha_workflow_role_management_model, plus the other tables the workflow reads.
Step by step: the four phases of the live workflow() method (checks, working out nextStatus, target-stage checks, save).
Your UAT data: as two ladders (IPA ending at 28, final sanction ending at 27 → 100 → 26).
A worked example.
Problems in the data: role 24 is never reached, the sequence order of 25 vs 27 is confusing, and a missing sanction limit causes a NullPointerException.
A checklist for "why doesn't my case move".

Two notes:

Column mapping: your export had no headers, so I worked out which column is which from the values. Please check it against the real table.
Not committed: the file is in the repo root of ALPHA-SURM. Move it or add it to git as you prefer.

How ALPHA-SURM works, end to end

ALPHA-SURM is the loan origination system (LOS) for secured business and home loans. A case moves from lead → application → verification → credit review (CAM) → sanction and eSign → MiFin → disbursal → post-disbursal. Each stage is handled by a different role and module.

I built this from the code structure: package names, controllers, endpoints and schedulers. The exact order of stages comes from the cam_workflow table, which I can't see.

1. The big picture
 Mobile app (RO/BM)      Web portal (credit/ops)     Other systems
        │                        │                         │
   Bearer token            Keycloak login             X-API-KEY
        └──────────────┬─────────┴─────────────────────────┘
                       ▼
           Spring Security (3 chains)
                       ▼
   ┌───────────── ALPHA-SURM (Spring Boot 4) ─────────────┐
   │ /RO/            Lead creation & sourcing             │
   │ /ALPHAAPPLICATION/  Application capture (mobile)     │
   │ /VERIFICATION/  Field verifications                  │
   │ /camWeb/        Credit appraisal (CAM) – web JSP     │
   │ /external/...   APIs for other projects              │
   └──────────────────────────────────────────────────────┘
          │              │                 │
       MySQL       MiFin (Oracle, HFC/NBFC)    3rd-party APIs
   (Alpha data)     core loan system           (bureau, eSign, PG…)

Size: the biggest areas are cam (534 classes), application (322), lead (193), verification (173) and quickdisbursal (117).

2. Stage by stage
Stage 1: Lead

Who: the RO (Relationship Officer), on the mobile app. Partners and other systems can also create leads.

/RO/ endpoints in AlphaLeadController, AHMELeadMasterResponse (64 endpoints) and LeadAnalysis
External sources: /external/lead/save and /callCentre (call centre, other projects, X-API-KEY), the partner app (partner/, UPDATELEADIDPARTNER) and marketing activity
Pre-login checks (prelogin/, preloginbureau/): an early bureau check (CIBIL/CRIF), PAN/Aadhaar checks (Karza, PanAadharVerification) and dedupe (dedupe/)
A lead can be rejected here (rejectLead). An auto-reject scheduler (alphaAutorejcetSchedular) closes leads that go stale.
Stage 2: Application

Who: the RO captures it and the BM (Branch Manager) approves it.

/ALPHAAPPLICATION/ in AlphaApplicationController (105 endpoints) and ApplicationStageController
Captures the applicant and co-applicants, addresses, KYC, documents, photos (with lat/long) and PD questions
Moving the case on: submitApplicationtoBM → BM approveApplicationByBM or reworkApplicationByBM
Documents are stored in Alfresco (ALFRESCO.*). Files are served through endpoints such as /documentByPath.
Stage 3: Verification

Who: field teams and outside vendors.

/VERIFICATION/: BusinessVerification, ResidenceVerification, ReferenceVerification, CollateralVerification
Vendor reports such as legal and technical valuation come through the vendor portal (vendorPortal/, AlphaCamExternalVendorController). Navanc and NirnAI technical reports, plus the lat/long and distance checks we worked on earlier, belong here.
Collateral details (alpha_collateral_details) are saved here, including the agri flags from the deviation question.
Stage 4: CAM, the credit appraisal

Who: credit roles such as BCM, ZCM, CRO and sanction authorities. This is the biggest part of the system, the web portal under /camWeb/.

Area	Controllers / packages
Case dashboard and data	AlphaCamController (168 endpoints), AlphaCamCustomerController
PD notes, business and verification review	AlphaCamPDNotesController, AlphaCamBusinessVerificationController, AlphaCamVerificationController
Final calculations: eligibility, FOIR/LTV, auto deviations	CamFinalCalulationsController → AlphaCamCommonService (tenor, geo limit, agri, SBL BT and similar)
Scorecard (colour: Green, Amber, Red, NTC)	scorecardManagement/. It decides who approves each deviation.
ROI and pricing	roi/, ROIDeviationPortalController
AML, FCU, dedupe	AlphaCamAMLController, DedupeFcuPortalConttroller
Insurance	AlphaCamInsuranceDetailsController, icici/, iciciprudential/
Bank statements	Finbit, RiskGauge (BSA)
QC	AlphaCamQcController, AlphaCamIpaQcController, rmuqcchecklist/

How a case moves inside CAM: the cam_workflow table decides it. Each role has current_action → next_action / previous_action, plus approval limits.

Deviations (alpha_cam_deviation) are raised automatically or by hand. Each is routed by deviation master × scorecard colour × sanction limit to the role that must approve it (approveRequest / rejectApplication / submitByCRO).
The sanction limit portal (sanctiolimit/) sets who can approve up to which amount.
Stage 5: Sanction, documents and eSign
Sanction letter and loan agreement generated (documentgenerator/, templatization/)
eSign (AlphaCamEsignController, ESIGN) and eNACH mandate with penny-drop bank verification (ENACH, PENNYDROP)
Amended-document flow when terms change (AlphaCamAmendedDocumentController)
Login fee and processing fee collected through a payment gateway: QR or SMS link (PG.*, Cashfree)
Stage 6: Push to MiFin, the core loan system

MiFin is the loan management system, an Oracle database with HFC and NBFC datasources (CustomHFCDataSourceConfig / CustomNBFCDataSourceConfig). Schedulers push approved cases across:

alphaPasstoMifin, alphaPasstoMifinProcessStart, alphaMifinNewLoanAndMof, alphaMifinAddMof, alphaNewLoanReTryScheduler, rejectCasesNewLoanCreationAndMofAndCrDecision
Alpha also reads MiFin directly, for example to check that a LAN exists and is active (iSurePay).
Stage 7: Disbursal
Normal disbursal, plus Quick Disbursal (quickdisbursal/: QD cases are sent to CU, approveQDfromCU)
Tranche disbursal (tranchePortal/), top-up (TopUpAllocationController), STL product (stl/)
Disbursal status goes back to partners (UPDATEDISBURSALSTATUS). Schedulers send reminder SMS (sendPendingDisbusralSchedulerSMS).
Stage 8: After disbursal
OTC/PDD, documents still pending after disbursal (AlphaCamotcpddController, pendency/)
Collections and receipts: collectionmapping/, receipt schedulers, iSurePay cash-deposit callbacks (/isurepay/*), payment status updates
CKYC upload (alphaCkycScheduler), AML monitoring (AMLBureauMonitoring, webhook)
MIS and oversight reports (mis/, oversigntreport/), business SMS summaries, the helpdesk (/HELPDESK/), branch compliance
3. Supporting pieces
Concern	How
Security	Keycloak (AD-backed). Three chains: vendor (X-API-KEY), bearer (mobile, X-ALPHA-ROLE), web (session). Roles come from user_data.
Databases	MySQL (spring.datasource) for Alpha data, Oracle (oracle.datasource) for MiFin, and Falcon DB
Documents	Alfresco DMS
Notifications	SMS and OTP (MOBILE.OTP*), email OTP, WhatsApp (Gupshup), FCM push to the partner app
Background jobs	34 @Scheduled jobs: MiFin sync, auto-reject, CKYC, bureau triggers, receipts, SMS, MIS
Audit	audit trail tables (alphaAddApplicationInAutidTable, API audit trail, deviation audit)
4. One case through the system
RO creates lead ─► pre-login bureau + dedupe ─► application captured (mobile)
   ─► submit to BM ─► BM approve / rework
   ─► field + vendor verifications (business, residence, reference, legal, technical)
   ─► CAM: credit appraisal, final calc, auto deviations, scorecard routing
   ─► deviations approved by BCM / ZCM / CRO per cam_workflow & sanction limits
   ─► sanction ─► eSign + eNACH + fees
   ─► pushed to MiFin (new loan / MOF) ─► disbursal (normal / QD / tranche)
   ─► OTC/PDD, collections, CKYC, MIS

If it helps, I can go deeper into one stage, for example how cam_workflow moves a case between credit roles, or how the MiFin push schedulers work.