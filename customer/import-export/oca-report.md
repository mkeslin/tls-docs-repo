# OCA Report

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Import/Export reports](images/import-export-ibrs.png)

Monthly Office of Court Administration (OCA) report of court activity. The report is due on the **20th of the following month**.

## Prerequisites

Thin Line Software Support configures **OCA Court Identifier** under **Admin → Agency → Court Reporting**. If the identifier is missing and you cannot create a report, contact Thin Line Software Support.

## Create and download

1. Open **Import/Export** → **OCA Report**.
2. Select **Report Year** and **Report Month**, then click **Create**.
3. Review the **Criminal**, **Civil**, **Juvenile**, and **Other activities** tabs. Click a count to see its details. If the source data changed, click **Rebuild**.
4. From **Download**, choose **XML Report** for submission to CARD. **PDF Report** is disabled in 6.7.
5. After submitting, click **Mark Complete**.
6. Use **View History** to find earlier reports and retain them for audit.

If an open report already exists, the page opens directly to that report. Complete it before creating another. Cancelling an OCA Report is **Thin Line Support only**.

To inspect OCA misdemeanor matrix totals **without** creating a filing, use the **OCA Report** preview card: go to **Court Violations** → **Reports** → **Periodic reporting**, pick **Report Year** and **Report Month**, then choose **Refresh** → **Open**. Preview does not replace Create / Download for CARD submission.

Each **OCA criminal month** keeps the activity that occurred in that month. **Appealed** cases are closed for workflow / pending inventory (they do not stay in Active or Inactive pending counts). A case that returns from compliance or closed stays on the inactive docket lines. Vacating a judgment or moving to deferred removes dispositions only from the month of the reversal forward; after a case is reopened (vacated or remanded), a new disposition in that spell can be counted without stacking on the prior month’s conviction.

Juvenile lines that count failure to attend school use Education Code offenses only (statute abbreviation EDC, section 25.093). An Election Code offense is not counted on those lines.

## Related

- [DPS Conviction Report](dps-conviction-report.md)
- [Court — Reports](../court/reports.md)
