# IBRS

![IBRS page with the Import/Export menu and the Create IBRS Transmission form showing Agency, Report Year, Report Month, Create, and View History](../.gitbook/assets/import-export-ibrs-create.png)

Create, validate, download, and complete a monthly IBRS / NIBRS transmission.

## Create a transmission

1. Open **Import/Export** → **IBRS**.
2. **Create IBRS Transmission** — confirm agency, **Report Year**, **Report Month** (defaults often to the previous month).
3. Choose **Create**.
4. Open the new transmission.

## Validate and fix errors

1. Review tabs **Details** and **Errors/Warnings**.
2. If errors exist, open the listed incidents and fix data quality ([Incidents](../rms/incidents/README.md), [Data quality checklist](data-quality-checklist.md)).
3. Return to the transmission → **Rebuild & Validate**.
4. Repeat until errors are clear (warnings may remain per your state process).

You generally cannot finish a clean download while blocking errors remain.

If the month had no incidents to report, the transmission displays a notice that it is a zero report for that month. The notice may also say that the transmission includes a zero report in addition to other incident records (updates from previous months).

## Download and submit

1. When validation is clean, **Download IBRS File**.
2. Submit the file through your state process (for example Texas DPS portal — use the login link your screen provides).
3. When you receive an EDS / result file, **Upload EDS result file** on the transmission.
4. Use **View History** for prior months.

![IBRS History dialog with Report Period, Created By, Created On, Status, and number of incidents columns, showing no records](../.gitbook/assets/import-export-ibrs-history.png)

Exclude selected incidents from a transmission only when your agency process allows it.

**Cancel** on an IBRS transmission is **Thin Line Support only**. Contact Thin Line Support if a transmission needs to be canceled.

## Tips

- Assign one primary submitter per period so two people do not overlap months.
- Fix incidents at the source — rebuild does not invent missing NIBRS data.
- If validate says the agency NIBRS / state IBRS version is not configured, an administrator must set those fields under **Admin → Agency & Module Settings → General** before you can validate.
- Support-only debug downloads are not part of agency training.

## Related

- [Data quality checklist](data-quality-checklist.md)
- [Incidents — Print, attachments, history, and IBRS](../rms/incidents/print-attachments-history-ibrs.md)
