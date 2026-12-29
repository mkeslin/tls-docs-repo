# Getting around

How to navigate Court Violations day to day.

## Open the module

From the main navigation, open **Court Violations** (module code **CRT**). Confirm the header agency is your **court** agency. Your access depends on agency permissions (view, modify, and report claims). If you cannot see a menu item, ask your agency administrator.

For click-path training tasks, start with [How-tos](how-tos/README.md).

## Left navigation

![Court dashboard and left navigation](../.gitbook/assets/court-dashboard.png)

| Menu item | What it is for |
|-----------|----------------|
| **Dashboard** | Today's schedule, pinned cases, and work areas |
| **Calendar** | Scheduled appearances, show-cause, pre-trial, and trial dates |
| **Violations** | Search for court violations by number, name, or other filters |
| **Citations** | View the source citations written to your court |
| **Reports** | Clerk operational rosters (**Open Violations**, **Appeals**, **Pre-Trials**, Court Programs, Disposed, Payment Summary, New Cases, Payment Plans, **Bonds**) plus **preview** cards for OCA, DPS, and State Quarterly. Official filings stay under [Import/Export](../import-export/README.md). Case PDFs are listed under [Documents and forms](documents.md). Report preview screens load OCA / DPS identifiers from **court report settings** without opening full agency admin. |
| **Reporting Status** | Whether OCA, DPS conviction, State Quarterly, and Child Safety Seat and Seat Belt Fines periods are upcoming, due, past due, failed, or complete |
| **Violation Health** | Cases that need a health check, such as unexpected balances or unfinished dispositions |
| **CONFIGURATION** | Expandable group of court configuration options |
| **PAYMENT LINKS** | Expandable group of court payment links |
| **Recent** | Recently opened court cases |

The **Court Violation #** box at the top of the left navigation lets you look up a case directly by its number.

Admin and setup areas (when your role includes them) may also include offense-to-fine mapping, speeding fine tables, OmniBase submissions, and health checks. A new mapping keeps the offense's existing DPS code. A retired mapping can still supply the fine for a citation that was already filed. Version 6.7.0 fills a global Class C mapping that is still $0, or still at the $200 default, with a Texas-trend base fine. A fine the court already changed, an agency-specific mapping, and speeding or weight mappings are left alone.

## Dashboard

The **Dashboard** has three cards:

- **Today's Schedule** shows today's schedule. Choose **OPEN CALENDAR** to go to the calendar.
- **Pinned Court Violations** lists cases you pinned from a work area or search results. Choose **OPEN COURT VIOLATIONS** to go to the violation search.
- **Work Areas - Clerk** lists the cases that need attention, grouped by type of work. See [Work queues](work-queues.md).

A judge sees **Work Areas - Judge**, then **Work Areas - Clerk** (the clerk card starts collapsed). A judge dashboard does not list today's hearings; those stay on the calendar.

## Violation search

Open **Violations** to see **Court Violation Search**.

![Court Violation Search results](../.gitbook/assets/court-violation-search.png)

1. Enter a **Court Violation Number** or **Violator Name (last first)**.
2. To narrow the results further, expand the filter panel with the arrow on the right side of the search bar.
3. Choose any additional filters: **Citation Agency**, **Workflow**, **Procedural State**, **Compliance Status**, **Type**, **Offense**, **Offense Type**, **Balance**, **Follow-Up**, and **Cited Date**. For **Cited Date**, choose **ALL**, **TODAY**, **WEEK**, **MONTH**, **YEAR**, or a **From** and **To** range.
4. Choose **Search** (the magnifying glass).

![Court Violation Search with filters expanded](../.gitbook/assets/court-violation-search-filters.png)

The same toolbar has **Print Grid** and **Reset Options**. **File Complaint** appears on this page only when complaint filing is enabled for your agency.

Results show **Violation #**, **Cited Date**, **Offense / Violator**, **Procedural State**, **Workflow**, and **Balance**. Use the pin on a row to pin or unpin a case. Favorites (pin/unpin), disposition-plan, and payment-plan indicators help you spot cases that already have programs or plans in place.

## Case detail

Select a case's **Violation #** to open it in a drawer at the bottom of the screen. The drawer title is the court violation number. Close the drawer with the **X** in its upper-right corner.

![Case drawer showing Citation Details](../.gitbook/assets/court-case-citation-details.png)

| Tab | What it shows |
|-----|---------------|
| **CITATION DETAILS** | Defendant, vehicle, citation information, offense, and incident conditions. Use **PRINT** to print from the citation section. |
| **ATTORNEY** | Attorney information for the case |
| **HISTORY** | Case timeline and notes. Type in **Add note...** and choose **ADD NOTE** to add a note, or filter the timeline by type of event. |
| **OCA DETAILS** | Office of Court Administration (OCA) details for the case |
| **ATTACHMENTS** | Files attached to the case |
| **COURT DETAILS** | **Workflow Status**, **Procedural State**, appearance and hearing dates, plea, judgment, disposition, and compliance information |
| **DOCUMENTS** | Court forms for the case. Choose **PRINT REPORT** next to a form to print it. |

New cases that have not been activated show a **REVIEW** tab first and do not show **COURT DETAILS**. See [Activate a new case](how-tos/activate-a-new-case.md).

![Case drawer showing the Documents tab](../.gitbook/assets/court-case-documents.png)

Actions available on a case depend on its **current procedural state**. The action menu is grouped for readability (for example Scheduling, Plea & disposition, Compliance & financial, and Post-judgment & enforcement). A blocked action stays in the menu so the reason is visible. Menu items and dialog titles are Title Case. A dialog for one case shows the court violation number under the title.

The Judge role can open the clerk work areas, master records, collections, and court civil screens the clerk role already uses. The Clerk and Judge roles can open court reports (DPS, OCA, State Quarterly, and the seat belt fine report). The prosecutor role does not get that report claim. A judge-only user is still only the Judge role.

## Tips

- Prefer **work queues** for “what needs attention,” and **search** when you already know a name or number.
- Use the **calendar** when planning a docket day, not only when looking up one defendant.
- If an action is disabled, the case usually fails a business rule (for example an active bond, plan, or missing date). Resolve the blocking condition, then try again.

## Related

- [Create and import cases](create-and-import.md)
- [Case lifecycle](case-lifecycle.md)
- [Work queues](work-queues.md)
- [Reports](reports.md)
- [Documents and forms](documents.md)
