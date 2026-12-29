# Citations, reports, and platform decisions

**Document type:** Reference
**Audience:** Internal — support, implementation, sales, product
**Last audited:** 2026-12-19, against `release/6.7.0`

Big-picture summary of product decisions outside Court and criminal trespass. Sources: the decision notes in the product repo under `LawEnforcement/Citations`, `Common/Reports`, `Common/Attachments`, `CAD/Calls`, `Accounting`, `RMS.WebAPI/Tlets`, `ThinLine.Data.Store`, `ReportModels/CallSheet`, `Utilities/Migration Tools`, and `Data/Demo`.

## Citations

- **Court issues warrants** decides whether a citation filed in a court needs the officer's probable cause statement. See [Court decisions](court.md#warrants-probable-cause-and-sworn-complaints).
- **Probable cause** is one sworn statement per offense, prefilled from a 43-entry Class C catalog. The sworn statement is saved as a PDF on the citation.
- **Racial profiling questions** on an issued citation can still be edited by a user who can modify citations. The rest of the issued citation stays locked.
- **Texas 2027 racial profiling (6.6.7 and later).** The agency-local event date selects the rules: events before January 1, 2027 keep the 2026 rules, and later events use 2027 capture on citations and traffic-related incident arrestees. Driver demographics come from the person when that person was the driver; otherwise, separate driver demographics are required. A record marked as already recorded skips duplicate entry.
- **Citation issue checks.** On desktop, the citation is validated before any certification dialog opens. The check does not issue or save the citation, and a failed check stops the officer before certification.
- **Mobile citation** does not show the Officer Certification heading; swearing happens in the probable cause dialog.

## Reports and printing

- **QuestPDF migration.** Reports are moving from the older Razor/Dink engine to QuestPDF, as planned in [2026 H2 monthly product releases](../../strategy/2026-h2-monthly-product-releases.md).
- **One switch for converted reports.** A system setting chooses the engine for reports that exist in both versions. It defaults to on, which prints the Razor version. Turning it off prints the QuestPDF version. Search grid prints and court legal documents stay on QuestPDF.
- **One report design.** Converted QuestPDF reports share one design: header, footer, sections, field grids, and tables. The shared footer shows the gray company wordmark, with "Printed by", the date and time, and the page count on the right.
- **Public call sheet** leaves off the call phone. The full call sheet and dispatch notes still include it.
- **Racial profiling summary by year.** Summary reports must stay within one calendar year, and search filters follow the selected Event Date range. The 2026 summary keeps its frozen SQL stored procedure and views in `ThinLine.API/ThinLine.Data.Store/Sql/RacialProfiling/`. The 2027 report is a separate Draft 2027 QuestPDF summary covering motor-vehicle-stop citations and traffic-related incident arrestees. Its total stops exclude draft citations, draft incidents, and already-recorded records, and the PDF lists those exclusion counts and prints dates in the agency time zone.
- **2027 racial profiling database change.** The 6.6.7 migration `20261218122408_AddRacialProfiling2027CaptureFields` adds the driver and already-recorded fields to `RacialProfilings` and seeds the new 2027 search reasons, leaving existing codes unchanged.
- **Police blotter** includes arrests for the selected agency and calls that a unit from that agency responded to.
- **Attachment preview** shows images as JPEG based on the file contents, whatever the file name says. Downloads return the original file.

## CAD

- **Call template opening note.** Free text entered when a call is created from a template is saved as a dispatch note, the same as a note typed on the call sheet.

## Accounting

- **Overpayments in deposits.** Overpayment amounts held for refunds are left out of the fee-deposit versus revenue comparison, like bond escrow. If the totals then match, Create & Post is allowed. A gap that remains still blocks posting.
- **GL export file names** separate dollars and cents with an underscore.

## TLETS access

- **Terminal agency coordinator (TAC).** The TAC role approves TLETS devices. Only the TAC grants or removes the two TLETS query permissions, on the TLETS operators tab. User administrators cannot add or remove those two permissions.

## Offense catalog and court mappings

- **Catalog offenses** are matched by their natural key (statute abbreviation, citation, and description), not by internal codes or ids. An offense is retired by setting an inactive date, never deleted. Education Code is stored as EDC; EC is Election Code.
- **Court mappings** follow the offense's DPS code. Fee lookup uses the mapping in effect on the citation date, preferring a current mapping and falling back to the most recent earlier one so older cases still resolve.
- **Master merge** must be updated in both merge paths whenever a master record link is added or changed.

## Migration and demo data

- **Conversions.** A citation with no court takes the court of its court cases when they all share one court. Conversion engagements and source data stay off git, and vendor templates stay agency-neutral.
- **Mutant City demo.** Demo court cases have an appearance date unless the missing date is the point of the case. The Mutant City court issues warrants and has a seal and judge signature for documents. There is one new case for each missing pre-plea fact. A failure to comply (CPF) demo case stays in the Compliance workflow.

## Related

- [Product decisions overview](README.md)
- [TLETS application (internal)](../../compliance/tlets/README.md)
