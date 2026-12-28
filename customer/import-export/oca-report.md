# OCA Report

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Import/Export reports](images/import-export-ibrs.png)

Monthly Office of Court Administration–style reporting pack.

## Prerequisites

Agency must have an **OCA court identifier** configured. If create is blocked for missing identifier, escalate to Admin / Thin Line.

## Create and download

1. Open **Import/Export** → **OCA Report**.
2. **Create** for **Year** and **Month**.
3. Open the report → **Rebuild** if needed → **Download** (PDF may be available depending on build flags).
4. Retain history for audit.

To inspect OCA misdemeanor matrix totals **without** creating a filing, use the **OCA Report** preview card on Court Violations → **Reports** (pick year and month, then open preview). Preview does not replace Create / Download for CARD submission.

Each **OCA criminal month** keeps the activity that occurred in that month. **Appealed** cases are closed for workflow / pending inventory (they do not stay in Active or Inactive pending counts). A case that returns from compliance or closed stays on the inactive docket lines. Vacating a judgment or moving to deferred removes dispositions only from the month of the reversal forward; after a case is reopened (vacated or remanded), a new disposition in that spell can be counted without stacking on the prior month’s conviction.

Juvenile lines that count failure to attend school use Education Code offenses only (statute abbreviation EDC, section 25.093). An Election Code offense is not counted on those lines.

## Related

- [DPS Conviction Report](dps-conviction-report.md)
- [Court — Reports](../court/reports.md)
