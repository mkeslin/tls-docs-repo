# Disbursements

Pay the collections vendor their share and document the outbound check.

## Disbursement Report

Shows court-collected activity where a vendor share is still owed. It is **not** the same as vendor remittances entered on [Payment entry](payment-entry.md) (those are money the vendor already collected).

1. Open **Collections** → **Disbursement Report**.
2. Filter by **Period**, **Transaction #**, **Violation #**, or **Defendant**.
3. Choose **Export PDF**, then **View PDF** or **Download PDF**, or choose **Export CSV** for finance review before cutting a check.

![Disbursement Report with expanded filters, Export PDF and Export CSV buttons, and a message that no collections-eligible payments match](../.gitbook/assets/collections-disbursement-report.png)

## Disbursement Batches

Requires Collections **modify**. Creates the outbound disbursement batch (check to vendor for TPC liability).

![Disbursement Batches list with New Batch button and columns for disbursement date, check number, vendor, items, total, and status](../.gitbook/assets/collections-disbursement-batches.png)

### Create

1. Open **Collections** → **Disbursement Batches**.
2. **New Batch** — set **Period** and **Disbursement Date**, and optionally **Vendor (optional)**.
3. **Find Eligible** → select lines → **Create Batch**.

![New Collections Disbursement Batch dialog with period, disbursement date, optional vendor, and a message that no eligible payments were found](../.gitbook/assets/collections-disbursement-new-batch.png)

### Post

1. Open the batch detail.
2. Choose **Post** → enter **Check #** → choose **Post Batch**.
3. Download **Disbursement PDF** or **Disbursement CSV** as needed.
4. After posting, use **Export journal entries** to export the general ledger entries in the format set by the agency’s **City GL Export File Type** (**Tyler ERP** or **CentralSquare Asyst**).

Posting narrative (conceptually): due-to-collections liability decreases; operating bank decreases.

### Void

**Void** on draft or posted batches is **Thin Line Support only**. Clerks cannot void batches. Contact Thin Line Support and coordinate with finance when a batch must be voided. **Void** requires a **Void Reason** (saved uppercase).

## Tips

- Run Disbursement Report before creating a batch so the period is agreed.
- Keep check numbers unique and retained with the batch for audit.

## Related

- [Payment history](payment-history.md)
- [Accounting](../accounting/README.md)
