# Child Safety Seat and Seat Belt Fines

Comptroller form **40-138**. Half of the base fines collected on child safety seat and child seat belt cases is due to the state.

## What the report includes

- Transportation Code **545.412** (child safety seat) and **545.413(b)** (child seat belt).
- Only the base fine that was collected through posted deposits or completed settlements. The local child-safety fund fee is not included.
- Adult seat belt, Transportation Code 545.413(a), is not included.
- If nothing was collected during the fiscal year, you must still file the report. Nothing is remitted, and posting a zero report creates no journal or GL entry.

## Fiscal year

The year is the court agency's fiscal year. Set **Fiscal Year Start Month** under **Admin → Agency & Module Settings → General → Fiscal Year**. October is the default. **Fiscal Year Ending** lists the five most recent fiscal years that have ended. The report is due **30 days after the fiscal year ends**.

## Create and post

![Create Child Safety Seat and Seat Belt Fines Report form with Agency and Fiscal Year Ending fields, filing due date, and Create and View History buttons](../.gitbook/assets/statutory-seat-belt-create.png)

1. Open **Import/Export** → **Seat Belt Fine Report**.
2. Select the fiscal year in **Fiscal Year Ending**, then click **Create**.
3. Review the collected total and the amount due to the state (half of the collected base fines).
4. Open the **Form 40-138** tab to print the Comptroller form, or use **Download → Summary PDF**. Use **Download → Detail PDF** for the individual fines.
5. When the remittance is ready, click **Post** and confirm in the dialog. Posting adds the city's net entry to the **GL Export Queue**. If the report is zero, posting creates no journal or GL entry.
6. After posting, **Download** also offers **Remittance accountant report (PDF)**. When an amount is due, you can also download your agency's city GL file (**TYLER ERP** or **CENTRALSQUARE ASYST**) and **Remittance GL (CSV)**.

Users with **Rms.CourtViolation.Modify** can **Cancel** a draft report or **Void** a posted report. Click **Void** and confirm in the dialog. Voiding reverses the posted entry in ThinLine. A file the city has already imported is reversed in the city ledger.

A posted report is complete on Court Violations → **Reporting Status** and appears on the dashboard as **Child Safety Seat and Seat Belt Fines**.

## Related

- [Court — Reports](../court/reports.md)
- [State Quarterly Report](state-quarterly-report.md)
- [Agency settings](../admin/agency-settings.md)
