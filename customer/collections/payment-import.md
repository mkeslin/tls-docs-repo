# Payment import

![Collections Payment Import preview of pasted CSV content showing two matched rows and one unmatched row with an error](../.gitbook/assets/collections-payment-import-preview.png)

Import a vendor remittance CSV (requires Collections **modify**).

## Expected columns

Provide a CSV with (headers as the import screen documents):

`ViolationNumber,CourtCash,VendorTpc,Note`

| Column | Meaning |
|--------|---------|
| ViolationNumber | Violation number or ID |
| CourtCash | Court cash portion |
| VendorTpc | Collections fee withheld (TPC) — not court cash |
| Note | Optional |

**Court cash** on each row cannot exceed the outstanding **non-TPC** balance for that case. Put TPC in **VendorTpc** / agency fee withheld — the product rejects court cash that overstates the principal balance.

## Steps

1. Open **Collections** → **Payment Import**.
2. Enter **Vendor reference number** and **Payment received date**.
3. Optional batch note.
4. Copy the CSV content from your file and paste it into the **CSV content** box. File upload is not available on this screen.
5. **Preview** — review matched / unmatched chips and line errors.
6. Fix unmatched rows in the source CSV and paste the corrected content into **CSV content**, then choose **Preview** again.
7. **Post payments** when matches and header fields are valid. Only matched rows are posted; unmatched rows are not posted.

## Tips

- Agree the file layout with your vendor and Thin Line during implementation — ad-hoc columns fail matching.
- Spot-check [Payment history](payment-history.md) after post.
- Import follows the same rules as [Payment entry](payment-entry.md): remittance can post on **FTA warrant** / **CPF warrant** cases; full pay does not auto-close the warrant path.

## Related

- [Payment entry](payment-entry.md)
- [Referred accounts](referred-accounts.md)
