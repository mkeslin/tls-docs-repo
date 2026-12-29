# Case lifecycle

![Case drawer showing workflow status, procedural state, and court details](../.gitbook/assets/court-case-court-details.png)

How a court violation moves from intake through disposition and compliance.

## Two ways to think about status

| Concept | What it means |
|---------|----------------|
| **Procedural state** | Where the case is in court process (for example Pre-plea, Court program, Convicted, FTA warrant) |
| **Workflow status** | Broader work bucket used for queues and filtering (New, Active, Inactive, Closed, Compliance) |

Clerks mostly work from **actions** on the case. Choosing an action (Enter plea, Mark failure to appear, Enter judgment, and so on) moves the procedural state when the action is allowed.

## Common procedural states

| State | Plain-language meaning |
|-------|------------------------|
| **New** | Created; not yet moved into active court flow. A citation that creates a case lands here. **Proceed to Pre-Plea** needs an appearance date already saved on the case, and an effective fine above $0 (the filed complaint fine, otherwise the mapping, or the speeding band when both speeds are on the case). Automatic move to Pre-Plea is off unless an administrator turns on **Automatically move new citations to Pre-Plea**, and that move still requires the same checks |
| **Pre-plea** | Awaiting plea / first appearance work |
| **Post-plea, pre-judgment** | Plea recorded; judgment or court program not yet final |
| **Pre-trial / Trial / Verdict returned** | Not-guilty track through trial |
| **Court program** (deferred disposition) | Diversion-style program with conditions |
| **Court program — failed to comply** | Program failure; show-cause path |
| **Convicted** | Judgment entered; fines/compliance/payment work |
| **FTA / FTA warrant** | Failure to appear; may include warrant |
| **CPF warrant / CPF failed to comply** | Capias pro fine / post-judgment enforcement track |
| **Dismissed / Transferred / Voided / Warning** | Closing or exit paths |
| **Appealed** | Post-judgment appeal; workflow is **Closed**. Use the **Appeals** operational report — these cases are not Active/Inactive pending |

Exact labels in your environment follow the product UI. Some actions are available in many states (for example bond enter/modify/resolve, or enter follow-up date).

## How to move a case

1. Open **Violations** and select the case's **Violation #**, or open the case from a **Dashboard** work area. The case opens in a drawer at the bottom of the screen.
2. Review **Workflow Status** and **Procedural State** on **COURT DETAILS**. New cases show **REVIEW** first instead of **COURT DETAILS**.
3. Choose an **enabled** action from the action menu.
4. Complete any required dialog (plea, dates, notes, plan details).
5. Confirm the new state and check the **HISTORY** tab. Confirm that the calendar and work areas match the outcome.

If an action is missing or disabled, a **guard** is usually blocking it (active bond rules, payment plan rules, missing appearance date, a $0 fine, missing show-cause date, juvenile rules, and similar). The action stays in the menu so you can read why. Fix the underlying condition rather than forcing a different path.

A work-area action that has already succeeded (complaint jurat, mark failure to comply, mark capias pro fine failure to comply, refer to collections, complete a court program, mark a bond as batched) is gray. Print stays available. Set Show Cause Date is gray once the case has left the state that action belongs to.

The second line under the cited date follows the state: appearance on New and Pre-plea, pre-trial or trial date on those states, compliance on convicted, show cause on failure to appear and a failed program, the capias pro fine hearing on failure to comply, and the program due date on a court program. Warrant states and closed states leave that line blank. The case header still shows the appearance date for failure to appear.

## Track changes in History

![Case history timeline](../.gitbook/assets/court-case-history.png)

The **HISTORY** tab groups events by day, including upcoming dates. Filter the timeline with **Status**, **Financial**, **Documents**, **Schedule**, **Plans**, **Notes**, or **System**, or choose **ALL** or **NONE**. To record a note, type in **Add note...** and choose **ADD NOTE**.

## Typical happy paths (overview)

**Guilty / no contest**

New → Pre-plea → Enter plea → Post-plea pre-judgment → Enter judgment → Convicted → pay / payment plan / close

**Court program**

… → Post-plea pre-judgment → Grant court program → complete program (often dismiss) **or** fail / revoke paths

**Not guilty**

Pre-plea → Enter plea (not guilty) → Pre-trial → Trial → Verdict → Judgment or acquittal/dismissal

**Missed appearance**

From an appearance state → Mark failure to appear → FTA track → warrant / bond / return paths as applicable

## Related

- [Pleas and judgment](pleas-and-judgment.md)
- [Court programs](court-programs.md)
- [FTA, warrants, and bonds](fta-warrants-bonds.md)
- [Work queues](work-queues.md)
