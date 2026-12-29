# Accounting dashboard

![Accounting Dashboard Processing tab showing deposit and revenue allocation drafts ready to post](../.gitbook/assets/accounting-dashboard-processing.png)

1. Open **Accounting** from the left rail (court agency + accounting access).
2. Choose **Dashboard**.
3. Review current pending activity on the **Processing** tab, or open **History** to see posted batches.
4. Drill into **Deposit Batch**, **Revenue Allocation**, or other menu items to act.

## Processing and History

- **Processing** shows current pending activity and the batches posted today. Review the **Deposit Payments** and **Credit Card Payments** cards here.
- **History** lists posted batches under **Posted Batches**. From each row you can open the payment report or batch detail report, or download the City GL export.

At the top of **Processing**, the **Status** chip and its accompanying message show the current state. The chip can show **Ready to Post**, **Waiting on Card Payout**, **Mismatch Detected**, **Posted**, **No Batches**, or **Pending**.

On **Deposit Payments**, **Deposit Batch** and **Revenue Allocation** also show their own status chips.

The dashboard is an overview. **Create & Post Batches** from here (or from Deposit / Revenue Allocation search) posts the deposit and its matching revenue allocation as one step. If the allocation cannot post, the deposit is rolled back too — you will not be left with a posted deposit and no allocation.

![Create & Post Batches dialog with a selected cash payment transaction set](../.gitbook/assets/accounting-create-post-batches-dialog.png)

## Credit Card Payments

The **Credit Card Payments** card on **Processing** shows card payouts that are not yet posted or completed, including their status. When card payments are waiting for a payout, select the **"$X still pending"** link (for example, **$125.00 still pending**) to open **Card Payments Awaiting Payout** and see those card payments.

## Batch detail reports

Deposit and settlement batch cards can download a **batch detail** PDF for the selected posted batch (line items including card-processor **CC Fee** where applicable). Use it as a companion print when reconciling the day’s batches. The same companion PDFs are available from the matching row on the **GL Export Queue**.

## Deposit tender breakdown

On the **Deposit Payments** card, deposit batches show a **tender matrix** (cash, checks, money orders, and other) with amounts and counts for payments, collections, and bonds. Use it to reconcile what landed in the day’s deposit before Create & Post.

## Deposit vs revenue mismatch

When fee totals on the deposit do not match revenue allocation, the dashboard shows a **mismatch** alert (expected, actual, and difference). **Bond escrow** and an **overpayment held in Refunds Payable** are excluded from that fee comparison. If fees match after those amounts are set aside, you see an informational note and **Create & Post** stays available. The cash column still shows the full tender. A difference that remains after those exclusions still blocks posting. Pay the overpayment later from the refund list. Treat bond deposits separately from fee/revenue close-out.

## Related

- [Deposit batches](deposit-batches.md)
- [From Court payments](from-court-payments.md)
