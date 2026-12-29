# Racial profiling

Capturing stop demographic / racial profiling (RP) data on a citation.

![Racial Profiling tab of a 2026 citation with the stop, search, arrest, and Result of Stop fields](../../.gitbook/assets/rms-citation-rp-2026.png)

## When it applies

Many Texas agencies collect racial profiling data on traffic and related stops. Your agency’s configuration and **citation type** determine whether the **Racial Profiling** tab is required before issue. Fields and required flags are agency-configured — not every agency or type uses the same set.

## Racial Profiling tab

1. Open the citation detail (**DRAFT** / editable state).
2. Select **Racial Profiling**.
3. Complete the fields your agency shows for the stop (demographics, stop reason, search/result style fields as configured).
4. Save / leave the tab so values persist before **Mark as Issued**.

If your agency requires RP for the citation type, incomplete data can block issue (validation dialog) or appear in follow-up work.

A user who can modify citations can still edit these questions after the citation is **ISSUED**. That save checks the questions and does not keep a change that fails the check. The person recorded at issue, and the rest of the citation, stay locked. The court copy of the citation stays read-only. A mobile citation that has not been synced stays locked.

## Texas 2027 racial profiling rules

Starting with version 6.6.7, Texas 2027 rules apply to motor vehicle stops and arrests in traffic-related incidents on or after January 1, 2027, based on your agency's time zone. Earlier events keep the 2026 rules on both desktop and mobile.

![Racial Profiling tab of a 2027 citation showing the already recorded option, driver question, and driver demographics](../../.gitbook/assets/rms-citation-rp-2027.png)

1. Answer **Was the violator the driver?**
   - **Yes:** Make sure the violator's person details include race, ethnicity, and gender.
   - **No:** Complete **Driver Race**, **Driver Ethnicity**, and **Driver Gender**.
2. Complete the remaining stop details.

The driver's race, ethnicity, and gender cannot be blank or **Unknown**. Otherwise, a validation message prevents you from issuing the citation.

If another citation or arrest from the same stop already records this information, select **RP already recorded on another citation/arrest from this stop**. The other racial profiling fields become read-only, and you can issue the citation without entering them again. Records marked this way are left out of the 2027 summary's total stop count.

### 2027 choices

| Field | Choices |
|-------|---------|
| **Reason Search Conducted** | CONSENT, CONTRABAND/EVIDENCE IN PLAIN SIGHT, INCIDENT TO ARREST, INVENTORY, PROBABLE CAUSE |
| **Result of Stop** | CITATION, WRITTEN WARNING, VERBAL WARNING, ARREST, CITATION AND ARREST, WRITTEN WARNING AND ARREST |

INVESTIGATORY STOP is no longer offered as a **Result of Stop** for 2027.

### Earlier events (2026 and before)

The 2026 form does not show the driver question or the already-recorded checkbox. **Reason Search Conducted** offers CONSENT, CONTRABAND/EVIDENCE IN PLAIN SIGHT, INCIDENT TO ARREST, INVENTORY SEARCH PERFORMED AS A RESULT OF TOWING, and PROBABLE CAUSE OR REASONABLE SUSPICION.

### Traffic-related incidents

For a traffic-related incident in 2027 or later, complete the arrestee's racial profiling section with the same 2027 choices. The driver question reads **Was the arrestee the driver?** You can also select **RP already recorded on another citation/arrest from this stop**. See [Arrests and affidavit](../incidents/arrests-and-affidavit.md).

## Tips

- Complete RP data while the stop details are fresh — do not wait until after print if your agency requires RP for issued tickets.
- Ask an administrator if a dropdown is missing a value; codes are maintained in Admin.
- **SYNCED** imports collect or verify stop data during [Mobile Citation Import](mobile-citations/import-synced.md); finish RP on the normal tabs after import when required. On mobile Issue, officers complete **Stop Information** — see [Write and issue](mobile-citations/write-and-issue.md).

## Related

- [Draft to Issued](draft-to-issued.md)
- [Offenses and warnings](offenses-and-warnings.md)
- [Search and print racial profiling reports](../../import-export/racial-profiling.md)
- [Arrests and affidavit](../incidents/arrests-and-affidavit.md)
