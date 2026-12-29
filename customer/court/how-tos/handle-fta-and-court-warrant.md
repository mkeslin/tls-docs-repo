# Handle FTA and court warrant

![Failure to appear Procedural State menu](../../.gitbook/assets/court-fta-procedural-state-menu.png)

## Goal

Work a failure to appear, recall an FTA warrant when needed, and review or resolve a bond.

## Prerequisites

- Case that missed a required appearance, or a case already in **FAILURE TO APPEAR** or **FTA WARRANT**
- Modify rights; warrant claims as required by your agency
- Understanding of whether the court issues warrants. See **Court issues warrants** on [FTA, warrants, and bonds](../fta-warrants-bonds.md).

## Steps — FTA

1. Open the case from the **calendar**, **Violations**, or **FTA - Missed Appearance** on the Dashboard.
2. If the case is not yet marked, use **BATCH MARK "FAILURE TO APPEAR"** on **FTA - Missed Appearance**, or the enabled mark action. Set or confirm the second appearance date when prompted.
3. On a **FAILURE TO APPEAR** case, open the **Procedural State** menu. Under **Scheduling**, use **Clear FTA**, **Change Second Appearance Date**, or **Enter Follow-Up Date**.
4. Confirm the case is on the FTA track.

## Steps — warrant and bond

1. On an **FTA WARRANT** case, open the **Procedural State** menu. Use **Recall FTA Warrant**, **Mark Warrant Executed**, **Change Second Appearance Date**, or **Enter Follow-Up Date**.
2. **Recall FTA Warrant** returns the case to FTA. Use **Clear FTA** next to return to Pre-Plea. Set **Second Appearance Date**, and use **Remove FTA Fee** or **Remove Warrant Fee** only when the court directs it. Choose **SAVE**, or **CANCEL** to leave the warrant unchanged.
3. If the court issues new warrants, the judge uses **Issue Warrants** from the FTA case. That action stays disabled when the defendant was **under 17 at the offense**. Law enforcement works service in [Warrants](../../rms/warrants/README.md). See [Court-owned FTA and CPF](../../rms/warrants/court-owned-fta-cpf.md).
4. If a surety bond is on the case, the warrant menu also offers **Modify Bond** and **Resolve Bond**. Open **Accounting** → **BOND & ESCROW** to post a bond receipt when the bond is **SET**, or to resolve the bond when it is **POSTED**.

![FTA WARRANT Procedural State menu](../../.gitbook/assets/court-fta-warrant-procedural-state-menu.png)

![Recall FTA Warrant dialog](../../.gitbook/assets/court-recall-fta-warrant-dialog.png)

![Bond and Escrow with a surety bond set](../../.gitbook/assets/court-bond-escrow-set.png)

## Review the probable cause statement

When the court issues warrants, the judge opens **Issue FTA Warrant** and reviews the checklist before saving.

1. Confirm **Sworn Complaint** is satisfied. Use **View Complaint** to read it.
2. Open **Review PC Statement**.
3. If the officer's statement is ready, check **Execute the probable cause statement jurat with this warrant** and choose **Execute PC Statement Jurat**. If the officer swore the statement on paper, check **The officer swore this probable cause statement on paper**, complete the affiant, sworn date, and oath administrator, and choose **Record PC Statement On Paper**.
4. If the statement needs a correction, choose **SEND BACK FOR REVISION**, enter **Revision reason for officer**, and choose **CONFIRM SEND BACK**. The officer gets the statement back on a dashboard task.
5. After the jurat is executed, the checklist shows the sworn probable cause statement as satisfied.

The judge cannot issue an FTA warrant unless the officer's probable cause statement is sworn or recorded as sworn on paper. A missing sworn complaint still blocks the warrant.

![Issue FTA Warrant checklist before the probable cause statement jurat is executed](../../.gitbook/assets/court-issue-fta-warrant-review.png)

## Expected result

- The FTA case has the right second appearance date, or has been cleared with **Clear FTA**.
- A recalled FTA warrant returns the case to FTA, ready for **Clear FTA**.
- Bond status is visible on **Accounting** → **BOND & ESCROW**.

## Related

- [FTA, warrants, and bonds](../fta-warrants-bonds.md)
- [Journey: Court warrant to LE service](../../getting-started/journeys/court-warrant-to-le-service.md)
- [Working across agencies](../../getting-started/working-across-agencies.md)
- [Calendar and appearances](../calendar-and-appearances.md)
