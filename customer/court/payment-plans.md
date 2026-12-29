# Payment plans

![Create Payment Plan dialog](../.gitbook/assets/court-create-payment-plan-dialog.png)

Installment plans for court violation balances.

Step-by-step: [Set up a payment plan](how-tos/set-up-a-payment-plan.md).

## When to use a payment plan

After judgment, typically when the case is **CONVICTED**, the court may allow the defendant to pay over time instead of paying in full immediately. Follow local policy and the actions enabled on the case.

## Create a plan

**Create Payment Plan** is on the case row's **Procedural State** menu, not on the case drawer.

1. Open **Violations** and find the **CONVICTED** case.
2. Choose the **CONVICTED** button in the **Procedural State** column.
3. Under **Compliance & Financial**, choose **Create Payment Plan**.
4. In **Payment Plan**, select the court violations to include. The list shows **Court Violation #**, **Offense**, **Procedural State**, **Workflow**, and **Balance**, plus **Selected Total**.
5. Set **Schedule Type**, **Start Date**, and **Frequency**.
6. Choose **PREVIEW PAYMENTS** to review the schedule, then **CREATE PAYMENT PLAN**. **CLOSE** leaves without creating a plan.

**Print Before Saving** can print **APPLICATION FOR TIME PAYMENT, EXTENSION, COMMUNITY SERVICE, OR WAIVER** for the **Violator**.

The same **CONVICTED** menu also offers **Apply Jail Credit**, **Add Compliance Order**, **Modify Compliance Due Date**, **Mark Failed to Comply**, **Vacate Judgment**, and **Enter Follow-Up Date**.

![CONVICTED Procedural State menu with Create Payment Plan](../.gitbook/assets/court-convicted-menu-create-payment-plan.png)

## Review active plans

Open **Reports** and choose **Payment Plans**. The roster lists court violations on a payment plan and can be filtered by plan status and plan start date.

Columns include **Violation #**, **Cited Date**, **Violator**, **Offense**, **Plan #**, **Plan Status**, **Start Date**, **Next Due Date**, and **Balance**. Use **WORK** or **REPORT** to change the display.

When a case has an active payment plan, the search row also shows a payment-plan icon.

![Reports Payment Plans listing active plans](../.gitbook/assets/court-report-payment-plans.png)

Court clerks, judges, and other users with Court Violation access can open **View Payment Plan** in read-only mode. **Create Payment Plan** and **Cancel Payment Plan** require Accounting modify permission and are hidden for users without it.

![View Payment Plan dialog showing the read-only plan](../.gitbook/assets/court-view-payment-plan-read-only.png)

## Paying amounts outside the plan (off-plan)

While a payment plan is open, the case balance can still include amounts that are **not** covered by remaining installments (for example fees assessed after the plan was created). On in-person citation payment and online citation payment, those **off-plan** amounts can be paid **without** applying the money to installments.

- Off-plan / direct-payable is about the case balance minus remaining installment balances.
- Paying off-plan does not satisfy the next installment by itself. Continue collecting scheduled installments per the plan.
- Receipts and statements distinguish plan installment application from direct / off-plan application.

## Missed installments

When an installment is missed:

- Cases appear in **Compliance - Missed Payment**.
- Follow your court’s notice process. **Compliance - Missed Payment** can batch-print **Show Cause Capias Pro Fine** and **address labels**. See [Documents and forms](documents.md).
- Use **Mark Failed to Comply** when enforcement is required.

## Time-payment fee

Some agencies assess a time-payment (or similar) fee for installment plans. **Payment Plan - Fee Eligible** helps clerks find cases eligible for that assessment. Follow your court’s fee schedule and local rules.

## Cancel or change a plan

- Review active plans in **Reports** → **Payment Plans**.
- Use **Cancel Payment Plan** (requires Accounting modify permission) when the court voids the arrangement or the case disposition changes (for example dismissal paths that require plan cleanup).
- Do not leave active plans on disposed cases. Health checks flag these situations.

## Closing cases with plans

Before considering a case complete:

- Confirm the balance and plan status
- Complete or cancel the plan appropriately
- Accept any pending payments
- Confirm procedural state and workflow status match a closed outcome

## Related

- [How-to: Set up a payment plan](how-tos/set-up-a-payment-plan.md)
- [Payments](payments.md)
- [Work queues](work-queues.md)
- [Pleas and judgment](pleas-and-judgment.md)
- [Documents and forms](documents.md)
- [Reports](reports.md)
