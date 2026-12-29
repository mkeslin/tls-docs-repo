# Deposit batches

![Deposit Batch Search showing a draft pending deposit and the Create & Post Batches button](../.gitbook/assets/accounting-deposit-batches.png)

Group accepted payment transaction sets for bank deposit and post them.

## What a deposit batch does

When posted, funds move from clearing toward your **operating bank** accounting path. Batches can include cash, checks, processor clearing, and ACH clearing. The product expects **one deposit batch per agency per date**.

## Create and post

1. Open **Accounting** → **Deposit Batch**.
2. Choose **Create & Post Batches**.
3. Review pending transaction sets (Transaction #, Date, Amount, Payment Method, Description).
4. Select the rows to include (default is often all pending).
5. Confirm **Create & Post Batches**.

Create & Post also posts the matching **revenue allocation** in the same step. If allocation fails (for example no eligible trust balances), the deposit is rolled back so the pair stays together. Retry after you fix the allocation error, or ask Support if the message is unclear.

Overpayment amounts held for refunds are excluded from the fee-deposit versus revenue comparison (the same way bond escrow is handled). When the remaining totals match, **Create & Post** is allowed; any remaining gap still blocks posting.

If you see **No transactions in the pending batch**, nothing accepted is waiting — return to [From Court payments](from-court-payments.md).

## Search existing batches

Filter by agency, status (**DRAFT** / **POSTED** / **VOIDED**), deposit slip number, deposit date range, and amount range as shown. A synthetic **Pending** row may appear for work not yet batched.

## After post

Typical row actions on posted batches:

| Action | Use |
|--------|-----|
| **Payment report** | Print or review the payment report (hover over the row's report button to see this tooltip) |
| City GL export | Download one journal-entry file in your agency's configured **City GL Export File Type**: **TYLER ERP** or **CENTRALSQUARE ASYST**. Combined **pending bundle** exports renumber transaction numbers so a single merged CentralSquare file does not reuse the same Trans Number across batches |
| **Void Batch** | **Thin Line Support only.** Reverses a DRAFT or POSTED batch — **Void Reason** required |

## City GL export and handoff

When your city uses **City GL** exports, download the file from the batch row. Each City GL export downloads **one file** in the format selected in your agency's **City GL Export File Type** under **Admin → Agency Settings**: **TYLER ERP** or **CENTRALSQUARE ASYST**. The download name is `GL_Export_{Type}_{Id}_{Date}_{Amount}_{Tyler or CentralSquare}.txt` (for example `GL_Export_Deposit_1842_2026-09-15_1250_00_Tyler.txt` — dollars and cents are separated with an underscore). Payouts, refunds, collections, remittance, and State Quarterly remittance use the same pattern. A combined pending bundle uses `Bundle` and, when the rows span more than one day, a `{first}_to_{last}` date.

### GL Export Queue

![GL Export Queue with source, export status, bank reconciliation, and posted date filters](../.gitbook/assets/accounting-gl-export-queue.png)

Open **Accounting** → **GL Export Queue** to track City GL exports. After importing an export into the city ledger, mark it **complete** so finance staff can see what still needs city-side import. On this queue you can mark a handoff **reconciled** (or **unreconciled**) after the city bank/ledger match is confirmed, filter the list by bank-reconciliation status, and **print** the current filtered work list. Date filters include the entire last selected day in the agency’s time zone. From a queue row you can also open the matching **batch detail** PDF (payment/settlement report, refund, collections disbursement, remittance, or State Quarterly remittance, depending on the source).

## Tips

- Align deposit date with the physical bank deposit.
- **Void Batch** is **Thin Line Support only**. Clerks cannot void batches. If a posted batch must be voided, coordinate with your finance lead and contact Thin Line Support.
- Card/online paths also appear in [Online payments and payouts](online-payments-and-payouts.md); do not double-count the same money in two mental “deposits.”

## Related

- [Revenue allocation](revenue-allocation.md)
- [Reconciliation and disputes](reconciliation-and-disputes.md)
