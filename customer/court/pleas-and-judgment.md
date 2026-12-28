# Pleas and judgment

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Plea recorded on court case](images/court-pleas-judgment.png)

Recording pleas, judgments, dismissals, transfers, and related disposition actions.

Step-by-step: [Record a plea and judgment](how-tos/record-a-plea-and-judgment.md).

<!-- scenario: court-preplea-menu -->
## Actions from Pre-plea

Cases in **Pre-plea** show a procedural-state control (often labeled **PRE-PLEA** on Violations search). Opening it offers actions such as **Enter plea**, **Modify appearance date**, and **Dismiss case** when the product allows them for that case.

## Enter a plea

<!-- scenario: court-preplea-enter-plea-nco -->

From **Pre-plea** (and related points where plea change is allowed):

1. Open the court violation (from Violations search or the case itself).
2. Choose **Enter plea** (or **Change plea** when changing an existing plea).
3. Record the plea:

| Plea | Typical next state |
|------|--------------------|
| **Guilty** or **No contest** | Post-plea, pre-judgment |
| **Not guilty** | Pre-trial |

Appearance and scheduling dates may be required or updated as part of the action, depending on your court’s practice and the dialog. On a court without Court V2, entering a **Not guilty** plea does not require a tablet or paper signature.

## Enter judgment

After a guilty or no contest plea (or after a guilty verdict):

1. Choose **Enter judgment** (wording may specify guilty / no contest).
2. Complete judgment details required by the dialog.
3. The case typically moves to **Convicted**, where fines, compliance orders, and payment plans are handled.

The printed judgment, including the e-sign copy, keeps the fine and costs that were assessed after a later payment. The e-sign remaining balance is what is still owed.

From post-plea, the court may instead **grant a court program** rather than entering judgment immediately — see [Court programs](court-programs.md).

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
| **Dismiss case** | Court disposes without conviction (rules and fees vary by path) |
| **Transfer to another court** | Case belongs in a different court |
| **Void citation** | Citation should not proceed as a live case |
| **Warning** | Warning disposition path when used by your agency |

These actions are only available in states where the product allows them. A case on the capias pro fine / failure to comply track is not dismissed in place. Clear the failure to comply first so the case is convicted again, then vacate the judgment or grant a new trial. Always follow your court’s legal procedures; the software enforces process steps, not legal advice.

At trial, **Plead guilty**, **Plead no contest**, and **Change plea** to guilty or no contest ask the ability-to-pay question in the same dialog when the case does not already have an answer. Change plea to not guilty, and a change of plea before trial, do not ask. A guilty or no contest plea at trial is a conviction, and the dialog includes the judge-signed judgment. A change of plea before trial to guilty or no contest goes to post-plea and does not include that judgment.

## Reject or withdraw a plea

Use **Reject/withdraw plea** when the plea should not stand. The case generally returns toward **Pre-plea** so a new plea can be entered.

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
