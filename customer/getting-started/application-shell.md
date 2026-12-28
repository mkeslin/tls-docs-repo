# Navigating Thin Line

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

How the Thin Line window is laid out, how to open modules and find records, and what the header and user menu offer.

![Application shell — header, left rail, module menu, main content, and master records rail](images/application-shell.png)

## Screen layout

In the standard (classic) layout you will see these areas:

| Zone | Where | What it is for |
|------|-------|----------------|
| **Top header bar** | Across the top | Product mode, agency, Offense Search, Help, Admin, user menu |
| **Left module rail** | Far left icons | Switch between modules (Incidents, Citations, Court, and so on) |
| **Module menu** | Wider panel next to the rail | Search, Add, Reports, and other actions for the active module |
| **Main content** | Center | The page you are working on (search grids, record details, boards) |
| **Master records rail** | Far right | Quick search/add for Persons, Organizations, Vehicles, Property, Locations |

Security or system banners may appear above the main content when your agency or Thin Line posts them.

CAD and the Jail Command Center use specialty shells: the left RMS module rail and right master rail may be hidden or reduced while you work in those modes. Switch back to **RMS** in the header to return to the full records shell.

### Main content habits

- Most pages show a **page title** at the top of the content area (not a full breadcrumb trail on desktop).
- Record screens often use **tabs** (General, Status, History, and so on) inside the page — those tabs are local to that record, not global navigation.
- There is **no single global search** for the whole product. Use the active module’s **Search**, **Offense Search** in the header, or a **master record** search on the right.

### Collapse the left nav

Use the **hamburger** control at the left of the header to collapse or expand the left module rail when you need more room for the page.

## Product modes (header toggle)

The header can show **RMS**, **CAD**, and **JAIL** (only modes your permissions allow):

| Mode | Plain-language purpose |
|------|------------------------|
| **RMS** | Records management — modules, dashboard, admin, help, analytics |
| **CAD** | Live computer-aided dispatch console |
| **JAIL** | Jail Command Center and jail booking / observation workflows |

These are **product modes**, not the same thing as a single left-rail module. For example, Court Violations is an RMS module; Jail Intake is available from RMS navigation and also from JAIL mode.

Product mode is also separate from your **agency**. Switching to **CAD** does not change the agency you are working in — see [Working across agencies](working-across-agencies.md).

## Modules and navigation

![Module rail](images/getting-started-modules-rail.png)

The far-left column is a list of **module icons**. What you see depends on your agency licenses and your user claims — missing icons usually mean you do not have access, not that the product is broken.

Hover or click a module icon to open its **module menu** (the wider panel). From there you typically choose **Search**, **Add**, **Reports**, or other module-specific destinations.

### Common pattern: Search and Add

Most records modules follow the same habit:

1. Open the module from the left rail.
2. Choose **Search** to find existing work, or **Add** to create new work (when your role allows Add).
3. Open a result to work the record in the main content area.

Court, Jail, Accounting, Collections, Evidence, Analytics, and Import/Export add specialized destinations on top of this pattern.

### Modules you may see

Labels match the product UI. Abbreviations in parentheses are short codes used in navigation and permissions. Links go to customer guides when published.

| Module | Code | Guide |
|--------|------|-------|
| **Dashboard** | — | [Dashboard](dashboard.md) |
| **Analytics** | — | [Analytics](../analytics/README.md) |
| **CAD Records** | — | [CAD Records](../cad/records/README.md) |
| **Import/Export** | — | [Import/Export](../import-export/README.md) |
| **Incidents** | INC | [Incidents](../rms/incidents/README.md) |
| **Fire Incidents** | FIR | Enabled for some agencies; dedicated customer guide not published yet |
| **Citations** | CIT | [Citations](../rms/citations/README.md) |
| **Court Violation** | CRT | [Court](../court/README.md) |
| **Warrants** | WAR | [Warrants](../rms/warrants/README.md) |
| **Collections** | COL | [Collections](../collections/README.md) |
| **Close Patrol** | CLO | [Close Patrol](../rms/close-patrol/README.md) |
| **Notepad** | PAD | [Notepad](../rms/notepad/README.md) |
| **Code Enforcement** | COD | [Code Enforcement](../rms/code-enforcement/README.md) |
| **Criminal Trespass** | — | [Criminal Trespass](../rms/criminal-trespass/README.md) (enabled per agency) |
| **Jail Intake** | JLI | [Jail](../jail/README.md) |
| **Accounting** | ACC | [Accounting](../accounting/README.md) (court agencies) |
| **Evidence** | EVI | [Evidence](../rms/evidence/README.md) |
| **TLETS** | — | [Direct LETS queries](../cad/direct-lets-queries.md) (agencies configured for direct LETS) |
| **Admin** (header) | — | [Admin](../admin/README.md) |

### CAD and JAIL vs CAD Records

| Destination | What it is |
|-------------|------------|
| Header **CAD** | Live dispatch console — [CAD](../cad/README.md) |
| Left-rail **CAD Records** | Search historical CAD data — [CAD Records](../cad/records/README.md) |
| Header **JAIL** | Jail Command Center / jail ops shell — [Jail](../jail/README.md) |
| Left-rail **Jail Intake** | Booking search and intake steps |

### Tips

- If you expected a module and do not see it, ask your agency administrator to check **licenses and user claims** ([Admin](../admin/README.md)).
- Prefer the module **Search** for day-to-day find work; use [master records](master-records/README.md) on the right when you need a person, vehicle, or location across modules.
- After you open a module once, the module menu stays oriented to that module until you pick another.

## Header and user menu

![User menu — agency, theme, Profile & Settings, and Log Out](images/header-user-menu.png)

### Left side of the header

| Control | Purpose |
|---------|---------|
| **Hamburger** | Collapse or expand the left module rail |
| **Product logo** | Shows whether you are in the RMS or CAD branded shell |
| **RMS / CAD / JAIL** | Switch product mode (only modes you can access) |
| **Environment banner** | On non-production sites, may show deploy / environment info |
| **Clock** | Shown in CAD / Jail contexts when enabled |

### Agency

The header shows your **current agency** (name and logo when configured). Always confirm you are in the correct agency before creating or editing records — especially if your login can access more than one.

To change agency (when allowed), open the **user menu** (avatar, upper right), use the **Agency** selector, and confirm the header updates before continuing work. If your login can open more than one agency, [Working across agencies](working-across-agencies.md) explains which agency to use for each task.

### Right side of the header

| Control | Purpose |
|---------|---------|
| **Notifications** | In-app notices when your role receives them |
| **Offense Search** | Look up offense codes without opening a module first |
| **Help** | Support, User Guide, Release Notes, CJIS / Document Vault / NIBRS links, About |
| **Admin** | Agency administration tools (administrators only) — see [Admin](../admin/README.md) |
| **User avatar** | Opens the user menu |

**Help** opens the in-app User Guide and Release Notes that ship with the product. These customer guides add step-by-step training for each module.

### User menu

The screenshot above is the avatar menu itself (opened from the user initials in the header). From there you can typically:

- Switch **Agency**
- Change **Theme** (light / dark style options)
- Adjust jail / task **audio** settings when those options appear
- Open **Profile & Settings** — see [Sign in and sign out](logging-in.md#profile-and-password)
- **Log Out**

After you log out, close the browser window on shared computers.

## Related

- [Dashboard](dashboard.md)
- [Working across agencies](working-across-agencies.md)
- [Master records](master-records/README.md)
- [Common workflows](journeys/README.md)
- [Admin](../admin/README.md)
