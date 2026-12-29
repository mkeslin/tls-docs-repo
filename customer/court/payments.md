# Payments

![Citation In-Person Payment on Review and Pay](../.gitbook/assets/court-in-person-payment-review-and-pay.png)

Collect payments on court violations at the counter or online, and review the case balance and fee breakdown in Accounting.

Step-by-step: [Take and accept a payment](how-tos/take-and-accept-a-payment.md).

## Where payments start

In the Court Violations left navigation, expand **PAYMENT LINKS**. Each item opens in a new tab:

| Item | Who uses it | What opens |
|------|-------------|------------|
| **Citation In-Person Payment** | Clerk at the counter | **Process Citation Payment** |
| **Citation Online Payment** | Defendant | **Pay Citation Online**, on **Verify Citation** |

**PAYMENT LINKS** is a navigation group. It is not a staff list of payment links, and there is no **Create Payment Link** dialog. The case drawer does not have a **Take Payment** or **Accept Payment** button. Clerks record a counter payment on **Citation In-Person Payment**.

![Court Dashboard with PAYMENT LINKS expanded to Citation Online Payment and Citation In-Person Payment](../.gitbook/assets/court-payment-links-expanded.png)

## Review the balance and fees

1. Open **Violations** and find the case by court violation number or violator name.
2. Check **Balance** on the search row.
3. Open **Accounting** from the row. The dialog is titled **Accounting**, with the court violation number under the title.
4. On **TRANSACTIONS**, review each posted amount and **Total Balance**.
5. Expand a transaction to see the fee breakdown: **Fee Code**, **Fee**, **Type**, **Category**, and **Amount**.

The Accounting dialog also has **BOND & ESCROW** and **COLLECTIONS** tabs.

![Convicted court violation with a balance due](../.gitbook/assets/court-search-convicted-balance-due.png)

![Accounting Transactions tab showing the posted amount due and total balance](../.gitbook/assets/court-accounting-transactions.png)

![Accounting transaction expanded to the fee breakdown](../.gitbook/assets/court-accounting-fee-breakdown.png)

## Citation In-Person Payment

The counter page uses three steps: **VERIFY CITATION**, **REVIEW & PAY**, and **CONFIRMATION**.

On **Review & Pay**:

1. Confirm the citation, offense, balance, and **Payment Amount**. **Hide Zero Balances** hides citations with no balance.
2. Review **Payment Summary**: the selected violations, **Subtotal**, and **Total Amount**.
3. Choose a **Payment Method**: **FRONT-DESK CASH**, **FRONT-DESK MONEY ORDER**, or **FRONT-DESK CHECK**.
4. Optionally enter **Clerk/Employee Name (Optional)** and **Email Address for Receipt (Optional)**.
5. Choose **PROCESS PAYMENT** for the total, or **BACK** to return.

The violator name and date of birth are masked on this page. **Court Information** at the bottom shows the court's public contact details.

![Citation In-Person Payment Payment Summary with Back and Process Payment](../.gitbook/assets/court-in-person-payment-summary.png)

![Citation In-Person Payment Payment Method options](../.gitbook/assets/court-in-person-payment-methods.png)

## Citation Online Payment

**Citation Online Payment** is the defendant self-service page. **Step 1 of 3: Verify Citation** asks for **Citation Number** and **Date of Birth (MM/DD/YYYY)**. **DON'T KNOW YOUR CITATION NUMBER?** helps when the number is unknown. **VERIFY CITATION** continues to review and pay.

The **Notice** says that submitting payment is a plea of "No Contest", warns against paying online in order to contest the citation, and says a processing fee applies. **Terms and Conditions** follow the notice.

![Citation Online Payment on Verify Citation](../.gitbook/assets/court-online-payment-verify-citation.png)

## Apply an external payment

Use **Apply Payment/Credit** on the court violation **Accounting** dialog when money was collected outside Thin Line and the case balance needs to be updated without posting to the general ledger or deposit/revenue batches.

**Access:** **Apply Payment/Credit** on Accounting is available to Thin Line **full support** users. Day-to-day counter and online collection use **Citation In-Person Payment** and **Citation Online Payment**.

A payment recorded this way can still wait in **Payment - Accept New** until it is accepted. See [From Court payments](../accounting/from-court-payments.md).

## Off-plan amounts on a payment plan

If the violation has an active payment plan and additional balance that is **not** covered by remaining installments, the in-person and online citation payment flows can collect that **off-plan** portion without treating it as an installment payment. See [Payment plans](payment-plans.md#paying-amounts-outside-the-plan-off-plan).

## Accept pending payments

1. Open **Dashboard** and go to **Work Areas - Clerk**.
2. Open **Payment - Accept New** under **Payment & Fees**.
3. Review each payment (amount, method, and case).
4. Accept the payment, or follow your agency’s reject or correct process if something is wrong.

Clear this work area daily so receipts and deposits stay current.

Until acceptance, do not treat the payment as fully posted for close-out or official receipt purposes.

## Receipts and balances

- Print or provide the **final receipt** after acceptance. Receipts summarize payment-plan installment vs direct / off-plan application when both apply.
- Case **statements** show chronological activity with a **running balance**.
- Case balances and closure logic update as accepted payments, jail credit, adjustments, and fees are applied.
- Paying in full does not always close the case automatically if other conditions (compliance, plans, or state rules) remain open. Check the case state and any health warnings.

## Jail credit and adjustments

When authorized, clerks may **Apply Jail Credit** from the **CONVICTED** case's **Procedural State** menu. Jail credit is separate from a counter or online payment. It can change the balance and may contribute to closure. Use it only with proper court authority, and document the reason when the dialog requires it.

## Related accounting

Accepted payments flow into broader accounting processes (deposits, settlements, payouts) outside the individual case screen. Cashiers generally stop at collection and acceptance; finance staff use [Accounting](../accounting/README.md) for deposit batches and reconciliation. Referred balances may also appear in [Collections](../collections/README.md).

## Related

- [How-to: Take and accept a payment](how-tos/take-and-accept-a-payment.md)
- [Journey: Court payment to accounting](../getting-started/journeys/court-payment-to-accounting.md)
- [From Court payments](../accounting/from-court-payments.md)
- [Court finance workshop](../training/court-finance-workshop.md)
- [Payment plans](payment-plans.md)
- [Work queues](work-queues.md)
- [Case lifecycle](case-lifecycle.md)
- [Accounting](../accounting/README.md)
- [Collections](../collections/README.md)
