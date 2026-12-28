# Getting around

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Court violation search](images/court-violation-search.png)

How to navigate Court Violations day to day.

## Open the module

From the main navigation, open **Court Violations** (module code **CRT**). Confirm the header agency is your **court** agency. Your access depends on agency permissions (view, modify, and report claims). If you cannot see a menu item, ask your agency administrator.

For click-path training tasks, start with [How-tos](how-tos/README.md).

## Main areas

![Court dashboard](images/court-dashboard.png)

| Area | What it is for |
|------|----------------|
| **Dashboard** | Work areas and links into queues. Cards use Title Case and can collapse. A judge sees **Work Areas - Judge**, then **Work Areas - Clerk** (the clerk card starts collapsed). A judge dashboard does not list today's hearings; those stay on the calendar. **Dashboard** and **Calendar** are not marked beta |
| **Reporting Status** | Whether OCA, DPS conviction, State Quarterly, and Child Safety Seat and Seat Belt Fines periods are upcoming, due, past due, failed, or complete |
| **Violation search** | Find cases by violation number, name, citation, filters |
| **Citation search** | Find source citations when you need to create or locate related court work |
| **Calendar** | Scheduled appearances, show-cause, pre-trial, and trial dates |
| **Bond search** | Find and manage bonds across cases |
| **Work queues** | Exception-driven lists (missed appearance, pending payment acceptance, collections eligible, and more) |
| **Reports** | Clerk operational rosters (**Open Violations**, **Appeals**, **Pre-Trials**, Court Programs, Disposed, Payment Summary, New Cases, Payment Plans, **Bonds**) plus **preview** cards for OCA, DPS, and State Quarterly. Official filings stay under [Import/Export](../import-export/README.md). Case PDFs are listed under [Documents and forms](documents.md). Report preview screens load OCA / DPS identifiers from **court report settings** without opening full agency admin. |

Admin and setup areas (when your role includes them) may also include offense-to-fine mapping, speeding fine tables, OmniBase submissions, and health checks. A new mapping keeps the offense's existing DPS code. A retired mapping can still supply the fine for a citation that was already filed. Version 6.7.0 fills a global Class C mapping that is still $0, or still at the $200 default, with a Texas-trend base fine. A fine the court already changed, an agency-specific mapping, and speeding or weight mappings are left alone.

## Violation search results

Search results typically show the court violation number, violator, status indicators, and shortcuts into common actions. Favorites (pin/unpin), disposition-plan, and payment-plan indicators help you spot cases that already have programs or plans in place.

## Case detail

Opening a court violation shows the case record. Common tabs and panels include:

| Area | Typical contents |
|------|------------------|
| **General** | Parties, citation link, key identifiers, balances |
| **Status** | Current procedural state and available actions |
| **Offenses** | Charge / offense detail on the violation |
| **Attachments** | Documents and files |
| **History** | Timeline of events and prior actions |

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
