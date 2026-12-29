# Pleas and judgment

![PRE-PLEA Procedural State menu](../.gitbook/assets/court-pre-plea-menu.png)

Recording pleas, judgments, dismissals, transfers, and related disposition actions.

Step-by-step: [Record a plea and judgment](how-tos/record-a-plea-and-judgment.md).

## Where to find plea and judgment actions

Find the case in **Violations** or a Dashboard work area, then choose the case's button in the **Procedural State** column. You can also open this menu from the Calendar **DAY** view. The actions available depend on the case's current state.

Clerks can review the recorded plea and judgment on the case drawer's **COURT DETAILS** tab. For clerks, the **Plea** and **Judgment** fields there are read-only, so record them from the row's **Procedural State** menu.

![Court Details tab showing read-only plea information](../.gitbook/assets/court-court-details-pre-plea.png)

<!-- scenario: court-preplea-menu -->
## Actions from Pre-plea

The **PRE-PLEA** menu offers:

- **Enter Plea**, **Modify Appearance Date**, and **Dismiss Case**
- **Transfer to Another Court**, **Void Citation**, and **Enter Follow-Up Date**

## Enter a plea

<!-- scenario: court-preplea-enter-plea-nco -->

1. Open the case row's **PRE-PLEA** menu and choose **Enter Plea**.
2. If needed, use **Print Before Saving** to print the **PLEA FORM** for the **Violator**.
3. Choose the **Plea**, check the **Plea Date**, and add a **Note** if needed.
4. Select **I confirm this plea is accurate and authorized.** and choose **SAVE**.

| Plea | Next state |
|------|--------------------|
| **Guilty** or **No contest** | Post-plea, pre-judgment |
| **Not guilty** | Pre-trial |

Dismissals that are specific to the pre-plea stage are no longer available after a plea is recorded. Entering a **Not guilty** plea does not require a tablet or paper signature.

## Actions from Post-plea, pre-judgment

![Violation search result for a case in POST-PLEA PRE-JUDGMENT](../.gitbook/assets/court-search-post-plea-pre-judgment.png)

The **POST-PLEA PRE-JUDGMENT** menu offers **Enter Judgment - Guilty/No Contest**, **Grant Court Program**, **Reject/Withdraw Plea**, **Dismiss Case**, and **Enter Follow-Up Date**.

![POST-PLEA PRE-JUDGMENT Procedural State menu](../.gitbook/assets/court-post-plea-menu.png)

## Enter judgment

After a guilty or no contest plea:

1. Open the case row's **POST-PLEA PRE-JUDGMENT** menu and choose **Enter Judgment - Guilty/No Contest**.
2. Answer the ability-to-pay question: whether the defendant can pay the fine and costs now. The options are **CAN PAY NOW**, **PAYMENT PLAN (INSTALLMENTS)**, **COMMUNITY SERVICE**, and **WAIVE (IN FULL OR IN PART)**. Add details in **Note (optional)** if needed.
3. Check the **Judgment Date** and add a **Note** if needed.
4. Select **I confirm the judgment details are correct.** and choose **SAVE**.

The case then typically moves to **Convicted**, where fines, compliance orders, and payment plans are handled. Entering judgment starts fines, costs, and payment. A judgment can only be undone by vacating it or granting a new trial.

![Enter Judgment - Guilty/No Contest dialog with ability-to-pay options](../.gitbook/assets/court-enter-judgment-dialog.png)

The printed judgment, including the e-sign copy, keeps the fine and costs that were assessed after a later payment. The e-sign remaining balance is what is still owed.

From post-plea, the court may instead choose **Grant Court Program** rather than entering judgment immediately — see [Court programs](court-programs.md).

## Trial track (summary)

| Step | Typical action |
|------|----------------|
| Not guilty plea | Moves to Pre-trial |
| Set / update trial | Proceed to trial / update trial date |
| Guilty verdict | Convict — bench or jury → Verdict returned → Enter judgment |
| Not guilty verdict | Acquit — usually dismisses the case |
| Mistrial / reset | Return toward pre-trial |

## Dismiss, transfer, void, warning

<!-- scenario: court-preplea-dismiss-case -->

| Action | When you typically use it |
|--------|---------------------------|
| **Dismiss Case** | Court disposes without conviction (rules and fees vary by path) |
| **Transfer to Another Court** | Case belongs in a different court |
| **Void Citation** | Citation should not proceed as a live case |
| **Warning** | Warning disposition path when used by your agency |

These actions are only available in states where the product allows them. A case on the capias pro fine / failure to comply track is not dismissed in place. Clear the failure to comply first so the case is convicted again, then vacate the judgment or grant a new trial. Always follow your court’s legal procedures; the software enforces process steps, not legal advice.

At trial, **Plead guilty**, **Plead no contest**, and **Change plea** to guilty or no contest ask the ability-to-pay question in the same dialog when the case does not already have an answer. Change plea to not guilty, and a change of plea before trial, do not ask. A guilty or no contest plea at trial is a conviction, and the dialog includes the judge-signed judgment. A change of plea before trial to guilty or no contest goes to post-plea and does not include that judgment.

## Reject or withdraw a plea

On a **POST-PLEA PRE-JUDGMENT** case, open the row's **Procedural State** menu and choose **Reject/Withdraw Plea** when the plea should not stand. The case generally returns toward **Pre-plea** so a new plea can be entered.

## Vacate judgment / appeal

When your role and state allow it:

- **Vacate judgment** reverses a judgment path (notes may be required).
- **File appeal** moves the case onto an appealed track and **closes** the workflow (it is no longer Active or Inactive pending for OCA). Work those cases from Court Violations → **Reports** → **Appeals**.

## Related

- [How-to: Record a plea and judgment](how-tos/record-a-plea-and-judgment.md)
- [Case lifecycle](case-lifecycle.md)
- [Court programs](court-programs.md)
- [Payments](payments.md)
- [Documents and forms](documents.md)
