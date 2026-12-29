# DPS Conviction Report

![Create DPS Conviction Report form with Agency and Report Week fields, Catch up multiple weeks turned off, and Create and View History buttons](../.gitbook/assets/statutory-dps-create.png)

Weekly DPS-style conviction reporting pack for court agencies (Sunday–Saturday week).

## Prerequisites

Thin Line Software Support configures **DPS Conviction Location Code** and **DPS Conviction File Name Court Token** under **Admin → Agency → Court Reporting**. If you see "DPS conviction reporting is not configured for this court.", contact Thin Line Software Support. You cannot create a valid file until setup is complete.

## Create and download

1. Open **Import/Export** → **DPS Conviction Report**.
2. Select the agency and **Report Week (Sun–Sat)**, then click **Create**. The week list shows the latest **8** weeks. Typical clerk workflow: generate on **Monday** for the prior week; the file is **due Tuesday**.
3. To file several missed weeks in one file, turn on **Catch up multiple weeks**, then choose **First week (Sun–Sat)** and **Last week (Sun–Sat)**. The catch-up lists show the latest **52** weeks. One file covers every Sun–Sat week in the selected span, up to **26** weeks. The due date is the Tuesday after the last Saturday.

   ![DPS Conviction Report with Catch up multiple weeks turned on, showing First week and Last week fields](../.gitbook/assets/statutory-dps-catch-up.png)

4. Open the report and review **Number of Errors** and the **DPS submission validation** column. If the source data changed, correct it and click **Rebuild**.
5. From **Download**, choose:
   - **Flat Text File** — the fixed-width .txt file to submit to DPS.
   - **PDF Report** — a readable copy of the report.
6. Submit the **Flat Text File** per DPS instructions, then click **Mark Complete**.
7. Use **View History** for prior periods.

If an open report already exists, the page opens directly to that report and hides **Create** until the report is completed. You can have only one open report at a time. A report you already completed for the same week does not block a new one. Cancelling a DPS Conviction Report is **Thin Line Support only**.

Court Violations → **Reporting Status** also shows whether the current DPS week is on track — see [Court — Reports](../court/reports.md). A catch-up file counts for every week it includes. To inspect a week or a catch-up span **without** creating a file, go to **Court Violations** → **Reports** → **Periodic reporting** → **Refresh** → **Open** on the **DPS Conviction Report** card (the same **Catch up multiple weeks** control).

## Data quality

Conviction / disposition completeness on court violations for the week drives the file — see [Data quality checklist](data-quality-checklist.md).

## Related

- [OCA Report](oca-report.md)
- [State Quarterly Report](state-quarterly-report.md)
- [Court Statutory Reporting](court-statutory-reporting.md)
