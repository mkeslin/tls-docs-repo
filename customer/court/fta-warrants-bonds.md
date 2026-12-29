# FTA, warrants, and bonds

![Failure to appear Procedural State menu](../.gitbook/assets/court-fta-procedural-state-menu.png)

Failure to appear, warrant-related paths, and bond handling on court violations.

Step-by-step: [Handle FTA and court warrant](how-tos/handle-fta-and-court-warrant.md).

## Failure to appear (FTA)

When a defendant misses a required appearance, the case moves onto the **FTA** track. The workflow is often **INACTIVE** until the case is resolved.

The **FTA - Missed Appearance** work area shows a **Second Appearance Date** column. Batch actions on that work area include **BATCH SET SECOND APPEARANCE DATE**, **BATCH PRINT**, and **BATCH MARK "FAILURE TO APPEAR"**. **Mark failure to appear** keeps the show-cause date you enter. **Clear FTA** still applies the agency default date.

![FTA - Missed Appearance work area with the Second Appearance Date column](../.gitbook/assets/court-fta-missed-appearance-second-appearance.png)

On a case already in **FAILURE TO APPEAR**, open the **Procedural State** menu. Under **Scheduling**, the menu offers:

- **Clear FTA**
- **Change Second Appearance Date**
- **Enter Follow-Up Date**

From FTA, common next steps include updating the second appearance date, returning the case with **Clear FTA**, or moving to an FTA warrant when the court issues warrants.

## Warrants

**Court issues warrants** is on Agency settings → General → Court Settings. Version 6.7.0 turns it off for every court. Leave it off when this court does not issue warrants. Turn it on when this court issues failure-to-appear and capias pro fine warrants.

While the switch is off, new warrant actions stay hidden. **FTA - Missed Show Cause** and **Compliance - Missed Show Cause** stay available so clerks can still work the hearings. The queue titles do not say a warrant is required. A warrant that was already issued can still be recalled, served, cleared, and resolved.

While the switch is on, Court Violations coordinates with the **[Warrants](../rms/warrants/README.md)** module for FTA and related enforcement.

Typical path when the court issues warrants:

1. From the FTA case (often **FTA - Missed Show Cause**), use **Issue Warrants**. Issuing the warrant stays with the judge. **Issue Warrants** is disabled when the defendant was under 17 at the offense (those cases also stay off the warrant-issuance work queues). The judge confirms the case before save, including a case that already meets every other requirement.
2. Confirm the warrant number and court-owned fields on the warrant record. An **e-signed arrest warrant PDF** is attached to the warrant automatically (CPF paths attach the **Capias Pro Fine** warrant PDF).
3. Law enforcement works service from the Warrants module — see [Court-owned FTA and CPF](../rms/warrants/court-owned-fta-cpf.md).

FTA **show-cause notices** and **address labels** print from **FTA - Missed Appearance** batch print (set show-cause dates first). Case-level affidavits and related forms are on the case **DOCUMENTS** tab — see [Documents and forms](documents.md).

Post-judgment non-compliance may follow a **CPF** (capias pro fine) track, including CPF warrant and CPF failed-to-comply states. Treat those as enforcement paths after conviction / compliance failure, not as a first-appearance FTA.

### FTA warrant actions

On a case in **FTA WARRANT**, the **Procedural State** menu offers, under **Post-Judgment & Enforcement**:

- **Recall FTA Warrant**
- **Mark Warrant Executed**
- **Change Second Appearance Date**
- **Enter Follow-Up Date**

![FTA WARRANT Procedural State menu](../.gitbook/assets/court-fta-warrant-procedural-state-menu.png)

**Recall FTA Warrant** says: "Recalls the FTA warrant and returns the case to FTA; use Clear FTA next to return to Pre-Plea." The dialog has **Second Appearance Date**, the current date on the case, a suggested date, **Remove FTA Fee**, **Remove Warrant Fee**, and **Note**. Choose **SAVE** to recall the warrant, or **CANCEL** to leave it unchanged.

![Recall FTA Warrant dialog](../.gitbook/assets/court-recall-fta-warrant-dialog.png)

### Probable cause, sworn complaints, and warrant review

- **FTA warrants need a sworn probable cause statement.** The judge cannot issue an FTA warrant unless the officer's probable cause statement is sworn (the jurat copy is on file) or recorded as sworn on paper.
- **CPF warrants** never require the officer's probable cause statement, and issuing a CPF warrant is not blocked by the sworn complaint check.
- **Warrant review.** The judge must check every case before saving. When items are missing or unverified, checking the box acts as an acknowledgment override, except a missing sworn complaint still blocks an FTA warrant. A single-case warrant opens with **Add Warrant Fee** on.
- **Findings and orders.** **Findings and Order for Arrest Warrant** (e-signed by the judge at issue) and **Findings and Order for Capias Pro Fine** (judge picks the finding at issue) replace the older FTA and clerk CPF affidavits.

### Reviewing the probable cause statement before an FTA warrant

**Issue FTA Warrant** lists the requirements for the citation. The dialog says to review each case before you sign, and to check each case before you save.

The **Sworn Complaint** row shows whether the complaint is satisfied, with **View Complaint**. The **Sworn Probable Cause Statement** row shows the officer's statement status. Before the jurat is executed, that row can read "Submitted by officer — jurat not yet executed." **Review PC Statement** opens **Sworn Probable Cause Statement**.

In that dialog the judge can:

- Check **Execute the probable cause statement jurat with this warrant**, then choose **Execute PC Statement Jurat**.
- Record a paper statement with **The officer swore this probable cause statement on paper**, including **Affiant (Officer)**, **Sworn Date**, and **Oath Administered By**, then **Record PC Statement On Paper**.
- Choose **SEND BACK FOR REVISION**, enter the **Revision reason for officer**, and choose **CONFIRM SEND BACK**.

After the jurat is executed, the statement dialog says "Satisfied — PC statement jurat executed," and the checklist row reads "Sworn Probable Cause Statement: Satisfied — PC statement jurat executed."

A missing sworn complaint still blocks an FTA warrant. The acknowledgment checkbox is "I acknowledge the missing/unverified items and override to issue this warrant." **Add Warrant Fee** is on the same dialog.

![Issue FTA Warrant checklist with the sworn complaint and probable cause statement rows](../.gitbook/assets/court-issue-fta-warrant-review.png)

![Sworn Probable Cause Statement dialog with a revision reason ready to send back](../.gitbook/assets/court-issue-fta-warrant-send-back.png)

![Execute PC Statement Jurat checked on the sworn probable cause statement](../.gitbook/assets/court-execute-pc-statement-jurat.png)

![Issue FTA Warrant checklist after the probable cause statement jurat is executed](../.gitbook/assets/court-issue-fta-warrant-pc-satisfied.png)

Cross-agency handoff: [Journey — Court warrant to LE service](../getting-started/journeys/court-warrant-to-le-service.md).

## Bonds

When a surety bond is on an **FTA WARRANT** case, the **Procedural State** menu also offers **Modify Bond** and **Resolve Bond**, along with the warrant actions.

![FTA WARRANT Procedural State menu with Modify Bond and Resolve Bond](../.gitbook/assets/court-surety-bond-procedural-state-menu.png)

Open **Accounting** from the case row, then open **BOND & ESCROW**.

| Status | What the page says | Typical next action |
|--------|--------------------|---------------------|
| **SET** | "Bond is configured. Post the bond receipt from Court Violation Accounting → Bond & Escrow when payment is received." | **POST BOND RECEIPT** |
| **POSTED** | "Receipt is in escrow and queued for bank deposit. Resolve the bond when conditions are met." | **RESOLVE BOND** |

Both views show **Bond Type**, **Bond Amount**, **Escrow Posted**, **Depositor**, and **Linked Violations**. **PRINT AUDIT REPORT** and **MANAGE BOND** are also available. **Agency workflows** holds **BOND REFUND BATCHES** and **BOND DEPOSIT EXPORT**. Those tools are for the agency. Violation-specific actions stay on the bond card.

![Bond and Escrow with a surety bond set](../.gitbook/assets/court-bond-escrow-set.png)

![Bond and Escrow with a surety bond posted](../.gitbook/assets/court-bond-escrow-posted.png)

To find bonds across cases, open **Reports** and choose **Bonds**. That roster can be filtered by bond type, status, amount, and bond dates.

When you enter or resolve a bond that has a **surety person**, that person is used as the **default depositor**. Change it only when the deposit belongs to someone else.

Bond rules can **block** other transitions until the bond situation is consistent with the next court action. If a plea or disposition action is disabled, check for an outstanding bond requirement.

## Returning from FTA

Typical resolution patterns (availability depends on state):

- Defendant appears → use **Clear FTA** to return the case toward Pre-Plea, and update the second appearance date if needed.
- Bond posted → post the bond receipt on **BOND & ESCROW**, then resolve the bond when conditions are met.
- Warrant recalled → **Recall FTA Warrant** returns the case to FTA. Use **Clear FTA** next to return to Pre-Plea.

## Related

- [How-to: Handle FTA and court warrant](how-tos/handle-fta-and-court-warrant.md)
- [Warrants](../rms/warrants/README.md)
- [Journey — Court warrant to LE service](../getting-started/journeys/court-warrant-to-le-service.md)
- [Working across agencies](../getting-started/working-across-agencies.md)
- [Case lifecycle](case-lifecycle.md)
- [Calendar and appearances](calendar-and-appearances.md)
- [Work queues](work-queues.md)
- [Documents and forms](documents.md)
