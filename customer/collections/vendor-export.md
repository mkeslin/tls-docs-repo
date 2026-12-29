# Vendor export

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

Generate, preview, download, and transmit files for the collections vendor.

## When to use it

Use **Vendor File Export** in the Collections module when you need to generate or review the outbound placement, payment, or closed-case file.

Collections **access** lets you view and download existing export runs. Collections **modify** is required to generate or transmit files.

The exported files are pipe-delimited `.txt` files that follow the Perdue Brandon / PBFCM convention.

## Generate export files

1. Open **Collections** → **Vendor File Export**.
2. Select a **Period**.
3. Choose **Generate files** to create files from your agency’s data, or **Generate test** to create files with fictitious people and sample scenarios. Both actions create an archived run under **Export runs**.

## Work with export runs

Each row under **Export runs** has these actions:

- **View** — open the in-app preview.
- **Download** — download **ZIP (all files)**, **New placements**, **Payments / adjustments**, or **Closed cases**.
- **Transmit** — send the generated files to the collections vendor.

## Preview an export file

1. Open **Collections** → **Vendor File Export**.
2. Locate the archived export run you need under **Export runs**.
3. Choose **View** to open the in-app preview.
4. Review the **New placements**, **Payments / adjustments**, and **Closed cases** tabs.
5. Choose **Download this file** to download the file shown on the current tab.

Cash / remittance decreases that already appear as payments are not duplicated as vendor ADJUSTMENT rows in the export.

Export **periods** use inclusive agency calendar days: the last day of the selected range is fully included (not cut off at midnight).

## Monthly automatic export

When vendor SFTP is enabled, a monthly SFTP run on the 5th of each month sends the files for the prior month.

## Related

- [Referred accounts](referred-accounts.md)
- [Payment entry](payment-entry.md)
- [Payment history](payment-history.md)
- [Disbursements](disbursements.md)
