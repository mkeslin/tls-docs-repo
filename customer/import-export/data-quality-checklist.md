# Data quality checklist

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Import/Export](images/import-export-ibrs.png)

Fix source records **before** Create / Rebuild / Download. Exports do not invent missing facts.

## IBRS

- [ ] Incidents for the month are approved / complete per agency NIBRS rules
- [ ] Offenses, victims, offenders, property, and arrest segments required by your state are populated
- [ ] Rebuild & Validate shows no blocking errors ([IBRS](ibrs.md))

## Racial profiling

- [ ] Citations (and related stops) have required RP fields completed
- [ ] Officers trained on [Citations — Racial profiling](../rms/citations/racial-profiling.md)
- [ ] Date range matches the submission period
- [ ] For events in 2027 or later, the driver question is answered and the driver's race, ethnicity, and gender are recorded, unless the stop is marked as already recorded
- [ ] For a 2027 summary, citations are issued and traffic-related incidents are no longer drafts; drafts are excluded from the total stop count
- [ ] Each summary report covers a single calendar year (see [Racial profiling](racial-profiling.md))

## DPS Conviction / OCA / State Quarterly

- [ ] Agency identifiers configured (DPS location code / OCA id as required)
- [ ] Dispositions and conviction data for the period are complete on court violations
- [ ] Agreed single submitter and calendar (month vs quarter)

## General

- [ ] Correct **agency** in the header before creating a transmission
- [ ] Training tenant used for rehearsal; production only for real submissions
- [ ] Copies retained per records retention

## Related

- [Opening Import/Export](opening-import-export.md)
- [Support](../support/README.md)
