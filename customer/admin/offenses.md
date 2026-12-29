# Offenses

{% hint style="info" %}
**Offenses** requires the **Super Admin** role, which includes the `Admin.Offenses.Modify` permission. It is not shown to standard agency administrators.
{% endhint %}

![Offenses, All Offenses tab, showing the search bar and the list of offenses](../.gitbook/assets/admin-offenses-all-list.png)

Maintain the offense and ordinance catalog used on citations, incidents, warrants, and court cases.

## Open Offenses

1. Open **Admin**.
2. Choose **Offenses**.

You need Super Admin access.

## Tabs

| Tab | Contents |
|-----|----------|
| **ALL OFFENSES** | Combined list of offenses, including class, subclass, description, statute, citation, level, and active and inactive dates |
| **DPS VIOLATIONS** | State DPS violation catalog; search by **DPS Code** or use **3XXX Only** to narrow the list |
| **CITY ORDINANCES** | Local ordinance offenses your agency maintains |

## All Offenses

**ALL OFFENSES** shows **Class**, **Subclass**, **Description**, **Statute**, **Citation**, **Level**, **Active**, and **Inactive** columns. Use **View Statute** at the right end of a row to view that offense's statute. The last column shows an edit action or a lock for some offenses.

To find an offense:

1. Enter text in the **Search** field. Set **Exact** and **Occurrence Date** as needed, then press Enter or choose the **Search** button above the search bar.
2. For more filters, choose the arrow at the right end of the search bar to expand **Class**, **Subclass**, **Statute**, and **Level**. Choose your filters, then choose the **Search** button.
3. To remove your filters, choose the clear-filters icon next to the record count.

![All Offenses search results for THEFT](../.gitbook/assets/admin-offenses-search-results.png)

![All Offenses with additional Class, Subclass, Statute, and Level filters expanded](../.gitbook/assets/admin-offenses-filters-open.png)

## DPS Violations

**DPS VIOLATIONS** shows **DPS Code**, **Description**, **Statute**, **Citation**, **Level**, **Active**, and **Inactive** columns.

To narrow the list, enter a code in **DPS Code**, turn on **3XXX Only**, or do both, then choose **SEARCH**.

![DPS Violations tab with the 3XXX Only and DPS Code filters and the violations list](../.gitbook/assets/admin-offenses-dps-violations.png)

## City Ordinances

**CITY ORDINANCES** shows **Description**, **Statute**, **Citation**, **Level**, **Active**, and **Inactive** columns, plus action columns. Unlike **ALL OFFENSES**, this tab does not show **Class** or **Subclass**.

![City Ordinances tab with the Add City Ordinance button and no existing ordinances](../.gitbook/assets/admin-offenses-city-ordinances.png)

### Add or edit a city ordinance

1. Search **ALL OFFENSES** and **CITY ORDINANCES** to make sure the offense does not already exist.
2. On **CITY ORDINANCES**, choose **ADD CITY ORDINANCE**, or choose **Edit** on an existing ordinance that is not locked. The **Add/Edit City Ordinances** dialog opens.
3. Enter or update the **Description**, **Citation**, **Active Date**, and **Inactive Date**. If needed, choose a **Court Punishment Type (Teen Court Eligibility)**. Add or change local charges only after your agency's legal process has approved the text.
4. Choose **SAVE**, then check the offense picker on a citation or incident. Choose **CANCEL** to close the dialog without saving.

![Add/Edit City Ordinances dialog with Description, Citation, Active Date, Inactive Date, and Court Punishment Type](../.gitbook/assets/admin-offenses-add-city-ordinance-dialog.png)

To retire an unused city ordinance, set its **Inactive Date** rather than deleting it, so past citations and court cases keep their references.

## Tips

- Coordinate offense text with your prosecutor or municipal attorney before go-live.
- Keep one offense per charge; duplicates confuse officers and court imports.
- Statute abbreviations distinguish **EDC** (Education Code) from **EC** (Election Code).
- Offense Search in the header, when available, is a quick lookup. Maintain offenses here in Admin.

## Related

- [Codes](codes.md)
- [Citations — Offenses and warnings](../rms/citations/offenses-and-warnings.md)
- [Court](../court/README.md)
