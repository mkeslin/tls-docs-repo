# Record a plea and judgment

![PRE-PLEA menu with Enter Plea](../../.gitbook/assets/court-pre-plea-menu.png)

## Goal

Enter a plea on a Pre-plea case, then enter judgment when the court convicts (or grant a court program instead).

## Prerequisites

- Case in **Pre-plea** (activated) — **Violations** shows **PRE-PLEA** in the case row's **Procedural State** column
- Modify rights on Court Violations
- Court order / judge direction for the plea and disposition

## Steps — plea

<!-- scenario: court-preplea-enter-plea-nco -->

1. Open **Court Violations** → **Violations** and find the case, or open the case's work area from the Dashboard.
2. In the case row, choose **PRE-PLEA** in the **Procedural State** column, then choose **Enter Plea**.
3. If the defendant needs to sign before you save, print the **PLEA FORM** for the **Violator** from **Print Before Saving**.
4. Choose the **Plea**:
   - **Guilty** or **No contest** → **POST-PLEA PRE-JUDGMENT**
   - **Not guilty** → Pre-trial
5. Check the **Plea Date** and change it if needed.
6. Add a **Note** if needed.
7. Select **I confirm this plea is accurate and authorized.** and choose **SAVE**.

![Enter Plea dialog](../../.gitbook/assets/court-enter-plea-dialog.png)

<!-- scenario: court-preplea-enter-plea-cancel -->
If you open **Enter Plea** by mistake, choose **CANCEL** — the case stays in Pre-plea and no plea is stored.

## Steps — judgment

When the court enters judgment after a guilty or no contest plea:

1. Find the case in **Violations** or its work area.
2. In the case row, choose **POST-PLEA PRE-JUDGMENT** in the **Procedural State** column, then choose **Enter Judgment - Guilty/No Contest**.
3. Answer the ability-to-pay question with **CAN PAY NOW**, **PAYMENT PLAN (INSTALLMENTS)**, **COMMUNITY SERVICE**, or **WAIVE (IN FULL OR IN PART)**. Add details in **Note (optional)** if needed.
4. Check the **Judgment Date** and add a **Note** if needed.
5. Review the details, select **I confirm the judgment details are correct.**, and choose **SAVE**.
6. Confirm the case moves to **Convicted** (or your court’s post-judgment state).

![Enter Judgment - Guilty/No Contest dialog](../../.gitbook/assets/court-enter-judgment-dialog.png)

A saved judgment can only be undone by vacating it or granting a new trial.

If the court grants deferred disposition or another program instead of judgment, stop here and follow [Grant a court program](grant-a-court-program.md).

## Expected result

- The plea is stored on the case and can be reviewed on the case drawer's **COURT DETAILS** tab.
- After judgment, the case is **Convicted** and ready for payments, plans, or compliance work.

## Related

- [Pleas and judgment](../pleas-and-judgment.md)
- [Case lifecycle](../case-lifecycle.md)
- [How-to: Grant a court program](grant-a-court-program.md)
- [How-to: Take and accept a payment](take-and-accept-a-payment.md)
