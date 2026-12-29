# Bonds

![Bond Refund Disbursement Batches page with search filters and the New Batch button](../.gitbook/assets/accounting-bond-refund-batches.png)

Bond refund disbursement and bond deposit export tools in Accounting.

## Bond Refund Disbursement Batches

Pay out exonerated cash bonds that are ready for refund.

### Create a batch

![New Bond Refund Disbursement Batch dialog with two eligible exonerated cash bonds selected](../.gitbook/assets/accounting-bond-refund-new-batch-eligible.png)

1. Open **Accounting** → **Bond Refund Disbursement Batches**.
2. Choose **New Batch**.
3. Set the resolved period and **Disbursement Date**.
4. Choose **Find Eligible**.
5. Select bonds (empty message: no eligible exonerated cash bonds in the period).
6. **Create Batch**.

### Post the batch

1. Open the batch detail.
2. Items group by **depositor payee** when one batch pays multiple people — enter **Check #** for each payee group in **DRAFT**.
3. Confirm **Disbursement Date** and **Post Bond Refund Batch** — posts check-clearance GL (bond escrow / operating bank) and marks bonds **REFUNDED**.

Posted batches support CSV export (**Export CSV**), an accountant PDF (**Accountant report**), and one **City GL** export. The City GL export downloads a single file in your agency's configured **City GL Export File Type**, set in **Admin → Agency Settings**: **TYLER ERP** or **CENTRALSQUARE ASYST**.

### Void

**Void** is **Thin Line Support only**. It reverses GL and returns bonds toward exonerated / refund-pending. **Void Reason** is required. Clerks cannot void batches. If a posted batch must be voided, coordinate with the court and contact Thin Line Support.

## Bond Deposit Export

![Bond Deposit Export page showing Bond Deposit Reconciliation results and the Export CSV button](../.gitbook/assets/accounting-bond-deposit-export.png)

Reconcile bond deposits to deposit batches using the **Bond Deposit Reconciliation** card.

1. Open **Accounting** → **Bond Deposit Export** to view the **Bond Deposit Reconciliation** card.
2. Set **Posted Date** range (required).
3. Optionally filter **Pending deposit only**.
4. **Search**, then **Export CSV** as needed.

Columns typically include bond #, receipt #, deposit status, deposit batch, defendant/depositor, and linked violations. Use the pending total when not all bonds are fully deposited.

## Case-level bonds

Issue / exonerate / related court actions live on the court case — see [Court — FTA, warrants, and bonds](../court/fta-warrants-bonds.md).

## Related

- [Deposit batches](deposit-batches.md)
- [Court — FTA, warrants, and bonds](../court/fta-warrants-bonds.md)
