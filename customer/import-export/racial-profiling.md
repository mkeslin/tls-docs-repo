# Racial profiling

![Racial Profiling search results for this year, 2026, listing citations with event date, officer, demographic, and stop details](../.gitbook/assets/import-export-rp-2026.png)

Search and print racial profiling data collected on stops.

## Run a search

1. Open **Import/Export** → **Racial Profiling**.
2. Set event date range (often defaults to the current year) and other filters (officer, citation/incident #, type, gender, race/ethnicity fields). Turn on **Find Error(s) Only** to show only records with missing, unknown, or inconsistent racial profiling data.
3. Search.
4. Print **Grid** or **Summary** as your agency submits.

## Event dates and filters

Starting with version 6.6.7, the **Event Date** range determines which filters are available, based on your agency's time zone.

| Event Date range | Available filters |
|------------------|-------------------|
| Entirely before 2027 | The 2026 **Reason for Search** choices. The 2027-only filters are hidden. |
| Entirely in 2027 or later | The 2027 **Reason for Search** choices, plus **Violator/Arrestee Was Driver** and **RP Already Recorded**. |
| Spans December 31, 2026 and January 1, 2027 | The choices and filters for both years. Reasons whose names changed show a year, such as **PROBABLE CAUSE OR REASONABLE SUSPICION (2026)** and **PROBABLE CAUSE (2027)**. |

![Racial Profiling filters for 2027, including Reason for Search, Violator/Arrestee Was Driver, RP Already Recorded, and Find Error(s) Only](../.gitbook/assets/import-export-rp-2027-filters.png)

![Racial Profiling search spanning December 2026 and January 2027, with Reason for Search open showing 2026 and 2027 year labels](../.gitbook/assets/import-export-rp-cross-year.png)

**Result of Stop** also adjusts for the date range. For a range entirely in 2027 or later, **Result of Stop** drops the retired 2026 choice. Ranges before 2027, and ranges that span the end of 2026, still include that choice.

If you change the date range, any selected filter values that are no longer available are cleared.

## Print a summary report

A **Summary** report must cover a single calendar year. If your date range crosses into another year, print a separate summary for each year. For example, use 1/1/2027 through 12/31/2027 to print the full year.

- **2026 and earlier:** The summary uses the same reporting rules and format as before.
- **2027 and later:** The PDF is titled **Draft 2027 Texas Racial Profiling Summary**. Its layout is a draft based on TCOLE's August 21, 2026 data dictionary and may change when TCOLE publishes the final 2027 form.

In the 2027 PDF, **#1 Total Motor Vehicle Stops** counts motor-vehicle-stop citations and arrestees from traffic-related incidents, and shows each count separately. This total leaves out draft citations, draft incidents, and records marked **RP already recorded**. The **Excluded (informational)** line below the total shows how many were excluded for each reason. The date range at the top of the PDF uses your agency's time zone.

## Data quality

Incomplete citation (or related stop) racial profiling fields are the usual cause of thin or rejected extracts. Officers complete RP on the citation — see [Citations — Racial profiling](../rms/citations/racial-profiling.md) and the [Data quality checklist](data-quality-checklist.md).

## Related

- [Opening Import/Export](opening-import-export.md)
- [Citations — Racial profiling](../rms/citations/racial-profiling.md)
