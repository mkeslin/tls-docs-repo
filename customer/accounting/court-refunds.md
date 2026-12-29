# Court refund disbursement

Pay refund dues owed back to violators after fee corrections or payment overpayments.

## When to use refunds

Use **Create Refund Due** on a court violation when:

- A fee correction leaves money owed back to the violator after you adjusted fees/balances, or
- A payment overpaid what the case still owed (including online payments).

**Create Refund Due** queues a **pending refund due**. The accounting and general ledger (GL) entries post when the disbursement batch is posted. It does **not** change fee amounts — adjust fees first on the case when needed.

## Create Refund Due (case)

1. Open the court violation → **Accounting**.
2. Choose **Create Refund Due**.
3. Confirm amount and payee (defaults to the violator; change with the person picker when needed).
4. Enter a **Reason** (required) explaining why the refund is owed.
5. Save — the due appears as pending until paid in a disbursement batch.

Refund events also appear on the case **History** / timeline.

## Court Refund Disbursement Batches

![Court Refund Disbursement Batches page with search filters and the New Batch button](../.gitbook/assets/accounting-court-refund-batches.png)

Court refunds are paid by check.

### Create a batch

![New Court Refund Disbursement Batch dialog with four eligible refund dues selected](../.gitbook/assets/accounting-court-refund-new-batch-eligible.png)

1. Open **Accounting** → **Court Refund Disbursement Batches**.
2. Choose **New Batch**.
3. Set search criteria and **Find Eligible**.
4. Select refund dues and **Create Batch**.

### Post the batch

1. Open batch detail — items group by **payee** when one batch pays multiple people.
2. In **DRAFT**, enter **Check #** for each payee group.
3. Set **Disbursement Date** and **Post Batch**. Posting the batch records the refund's accounting and GL entries.

### Exports

Posted batches support CSV export, an accountant PDF, and one **City GL** export (same pattern as bond refund batches). The City GL export downloads a single file in your agency's configured **City GL Export File Type**, set in **Admin → Agency Settings**: **TYLER ERP** or **CENTRALSQUARE ASYST**.

### Void

**Void** is **Thin Line Support only**. It reverses GL and returns dues toward pending. **Void Reason** is required. Clerks cannot void batches. If a posted batch must be voided, coordinate with the court and contact Thin Line Support.

## Related

- [From Court payments](from-court-payments.md)
- [Bonds](bonds.md)
- [Deposit batches](deposit-batches.md)
