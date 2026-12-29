# State Quarterly Report

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Import/Export reports](images/import-export-ibrs.png)

Texas Comptroller quarterly fee and cost report, form **CD40-144**. The report covers calendar quarters **Q1 (January–March)**, **Q2 (April–June)**, **Q3 (July–September)**, and **Q4 (October–December)**, and is due **30 days after the end of the quarter**.

## Create and download

1. Open **Import/Export** → **State Quarterly Report**.
2. **Create** — agency, **Report Year**, **Report Quarter** (`Q1`–`Q4`).
3. Open the report → **Rebuild** if needed (generation may show progress while rows calculate).
4. Review the **CD40-144 Summary** tab for the form totals and the **Detail** tab for the individual rows, including each row's **Posted Amount**.
5. Before posting, use **Download** to get the **Summary PDF** and **Detail PDF**.
6. Enter the **Remittance Sent Date** → click **Save** → click **Post**. **Post** appears only after you save the remittance sent date.
7. After posting, use **Download** for:
   - **Remittance accountant report (PDF)**
   - Your agency's city GL file, either **TYLER ERP** or **CENTRALSQUARE ASYST**
   - **Remittance GL (CSV)**

Cancelling a State Quarterly Report is **Thin Line Support only**.

To inspect a quarter **without** creating a filing, go to **Court Violations** → **Reports** → **Periodic reporting** → **Refresh** → **Open** on the **State Quarterly Report** card.

## Remittance on the report

State Quarterly remittance depends on court fee kits and payments allocated to Due-To-State remittance fees.

Older itemized court costs (**CCC**, **CVC**, **FA**, **JCD**, **JCPT**) are included on the same consolidated court-cost lines as current court costs, using the offense date. When the city’s share of a fee was already recorded at payment, Column 1 is only the amount due to the state, and the detail rows are adjusted so they add up to that column.

1. Confirm remittance fee associations and payment allocation are correct on cases before rebuild.
2. Enter and **Save** the **Remittance Sent Date** when your agency has remitted for the quarter. You must save this date before you can **Post** the report.
3. After posting, download the city GL file, **Remittance GL (CSV)**, and **Remittance accountant report (PDF)** for your finance process. The city GL file name follows the shared pattern, with the quarter in place of a day: `GL_Export_StateQtr_{Id}_Q3-2026_{Amount}_{Tyler or CentralSquare}.txt`.

## Remittance allocation reconciliation

When remittance fee dollars need review or rebalance against State Quarterly lines:

1. Open **Accounting** → **Remittance Allocation Reconciliation**.
2. Choose a **Run mode**:
   - **VERIFY ONLY** saves a run without changing the GL.
   - **APPLY** posts adjusting journal entries.
3. Optionally enter **SQ header id (optional)**.
4. Click **Run now**, then confirm **Run reconciliation**.
5. Expand a run to review its details.

## Related

- [OCA Report](oca-report.md)
- [Data quality checklist](data-quality-checklist.md)
- [Accounting](../accounting/README.md)
