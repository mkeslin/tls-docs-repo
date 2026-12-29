# Write and issue (mobile)

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

Create and issue a citation from **Dashboard → Mobile Citations** (same form is used from patrol **Citations** / Traffic Stop shortcuts when enabled).

![Mobile citation form — header and violator](../images/mobile-citation-header-violator.png)

## Open the form

1. Open **Dashboard → Mobile Citations** (menu item or home tab).
2. On **In-Progress**, choose **Add**.
3. Or open an existing draft by citation number from the list.

Quick paths (when your agency shows them): **Traffic Stop**, **Start Citation**, or **Quick Issue** (Quick Issue prefills Date/Time).

A new draft gets a temporary citation number such as **TEMP-1234** with a note that the real number is **assigned when issued**. The draft **auto-saves** to the browser — the toolbar shows **Draft Saved**.

## Toolbar

| Control | Purpose |
|---------|---------|
| **Back** / **Close** | Leave the form (embedded patrol uses Close) |
| **Draft Saved** | Confirms auto-save to local storage |
| **Preview** | Toggle print-style preview of the ticket |
| **Issue** | Validate, generate number, render PDF, sync to RMS (also available as a floating button when scrolled) |

After a successful Issue: **Print** and **Download** replace Issue.

![Mobile citation — Preview and Issue toolbar](../images/mobile-citation-toolbar.png)

Use **Preview** to toggle a print-style view of the ticket before Issue:

![Mobile citation Preview](../images/mobile-citation-preview.png)

## Form sections (top to bottom)

The mobile ticket is one scrollable form (not the desktop RMS tabs).

### Header

| Field | Notes |
|-------|--------|
| **Citation #** | TEMP until Issue |
| **Type** | e.g. motor vehicle stop, parking, city ordinance — drives required fields |
| **Date/Time** | Cited date/time (cannot be more than about one hour in the future) |
| **Issued By** | Citing officer (usually fixed to you unless you are full support) |
| **Court** | Court facility |
| **Appearance Date** | Required when the ticket has **Violations** (not warnings-only) |

### Violator

![Mobile citation — Violator section](../images/mobile-citation-violator.png)

- **Scan Driver License** / **Select Person** / person lookup. A scan reads the card's version from the issuer number and fills the person from that card. A 2020 card fills race. A 2025 card fills the commercial-driver flag and does not treat the old race field as race. Empty values such as NONE stay blank. Height and weight are inches and pounds.
- Name, address, phone, DOB, sex, hair, eyes, height, weight, race, ethnicity  
- DL number, state, class; **Is CDL/CMV**; SSN when CDL/CMV rules require it  

Parking-type tickets may not require a full violator; motor vehicle and many ordinance types do.

### Vehicle and location

![Mobile citation — Vehicle and Location](../images/mobile-citation-vehicle-location.png)

**Vehicle:** Scan registration, **Select Vehicle**, plate lookup; category, tag, state, VIN, year/make/model/style/color, passengers, hazmat.

**Location:** **Use Current Location**, **Select Location**, **County**.

### Violations and warnings

![Mobile citation — Violations and warnings](../images/mobile-citation-offenses.png)

- **Add Offense** under **Violations** and/or **Warnings**  
- Empty states: **No Violations** / **No Warnings**  
- **PC** (probable cause) where shown  

You must have **at least one** violation or warning before Issue.

### Violation Information

Stop context for the ticket: alleged speed, speed limit, speed detected, radar calibrated, construction / workers / school zone, accident, insurance, traffic/weather factors, other conditions.

If any violation description indicates **speeding**, alleged speed and speed limit are typically required (whole numbers).

### Stop Information (racial profiling)

![Mobile citation — Stop Information](../images/mobile-citation-stop-information.png)

For motor vehicle–style tickets, complete Stop Information (race/ethnicity known prior to stop, reason for stop, approximate location, search/arrest/contraband/use of force/result of stop, and related reason fields when search or arrest is yes).

This is the mobile equivalent of the RMS [Racial Profiling](../racial-profiling.md) tab.

For stops on or after January 1, 2027 (in your agency's time zone), answer **Was the violator the driver?** If the violator was not the driver, complete **Driver Race**, **Driver Ethnicity**, and **Driver Gender**. If the stop was already recorded, select **RP already recorded on another citation/arrest from this stop**. Earlier stops keep the 2026 choices. See [Texas 2027 racial profiling rules](../racial-profiling.md#texas-2027-racial-profiling-rules).

### Court note and signature

![Mobile citation — Signature, certification, Issue](../images/mobile-citation-certify-issue.png)

- **Court Note** — appears on court-facing copies  
- **Signature** — **Edit Signature** → pad → **Accept** / **Cancel**  

Mobile citations do not show a separate **Officer Certification** heading on the form. When the court has **Court issues warrants** turned on, swearing happens in the **probable cause** dialog (one sworn affidavit per offense, prefilled from the Class C catalog, using the standard officer oath). When the court does not issue warrants, the officer certifies the complaint at issue without a probable cause statement.

## Issue

1. Complete required sections for the citation **Type**.  
2. Choose **Issue** and complete the certification / probable cause prompt for the court.  
4. Fix any items listed under **Errors** if validation fails (*Correct errors and try again*).  
5. Watch the progress overlay (number → PDF → person/vehicle → sync → attach PDF → cleanup).  
6. Complete the system print dialog when it appears.  
7. Confirm the ticket under **Printed/Issued** on the list; use **Go to Citation** to open RMS.

Only the **citing officer** (or full support) can Issue.

### Issue progress (typical steps)

1. Generating citation number…  
2. Rendering PDF…  
3. Saving person…  
4. Saving vehicle…  
5. Syncing with server…  
6. Attaching PDF to citation…  
7. Storing PDF as attachment…  
8. Cleaning up local data…  

If sync fails partway through, the local ticket moves to a **needs sync** state — see [List, sync, and offline](list-sync-and-offline.md).

## After Issue in RMS

RMS receives the citation (often **SYNCED** until records finish [import](import-synced.md)). Desktop **Mark as Issued** is a separate path for citations created in the Citations module — mobile Issue already runs the officer certify/print pipeline.

## Tips

- Prefer **Scan Driver License** / plate scan when available to reduce typos.  
- Search or select existing masters when the lookups find a match — fewer duplicates for records.  
- Use **Preview** before Issue when training or checking layout.  
- Do not invent a second ticket number if Issue fails — use **Sync Now** on the same local row.

## Related

- [List, sync, and offline](list-sync-and-offline.md)
- [Import SYNCED into RMS](import-synced.md)
- [Offenses and warnings](../offenses-and-warnings.md)
- [Racial profiling](../racial-profiling.md)
