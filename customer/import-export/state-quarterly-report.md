# State Quarterly Report

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Import/Export reports](images/import-export-ibrs.png)

Quarterly court statistical pack, including remittance columns used for State filing.

## Create and download

1. Open **Import/Export** → **State Quarterly Report**.
2. **Create** — agency, **Report Year**, **Report Quarter** (`Q1`–`Q4`).
3. Open the report → **Rebuild** if needed (generation may show progress while rows calculate).
4. Review column totals and the **posted amount** total on the report details screen before filing.
5. **Download** summary/export options offered on the screen (PDF and GL formats when enabled).
6. Submit per your state’s quarterly calendar.

To inspect a quarter **without** creating a filing, use the **State Quarterly** preview card on Court Violations → **Reports**.

## Remittance on the report

State Quarterly remittance depends on court fee kits and payments allocated to Due-To-State remittance fees.

Older itemized court costs (**CCC**, **CVC**, **FA**, **JCD**, **JCPT**) are included on the same consolidated court-cost lines as current court costs, using the offense date. When the city’s share of a fee was already recorded at payment, Column 1 is only the amount due to the state, and the detail rows are adjusted so they add up to that column.

1. Confirm remittance fee associations and payment allocation are correct on cases before rebuild.
2. Set the remittance **sent** date when your agency has remitted for the quarter (required before some post/export paths).
3. Use available **GL export** and **accountant report** downloads from the report when your finance process needs them. The city GL file name follows the shared pattern, with the quarter in place of a day: `GL_Export_StateQtr_{Id}_Q3-2026_{Amount}_{Tyler or CentralSquare}.txt`.

## Remittance allocation reconciliation

When remittance fee dollars need review or rebalance against State Quarterly lines:

1. Open **Accounting** → **Remittance Allocation Reconciliation**.
2. Search the period / report context shown on the screen.
3. Review proposed allocations, then verify/apply only when the totals match your finance review.

<mark style="color:red;">**TODO:**</mark> Expand agency SOP screenshots and quarter close checklist once finance training confirms the final button labels for your filing path (Tyler ERP / CentralSquare / local GL).

## Related

- [OCA Report](oca-report.md)
- [Data quality checklist](data-quality-checklist.md)
- [Accounting](../accounting/README.md)
