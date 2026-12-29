# Navigating Thin Line

How the Thin Line window is laid out, how to open modules and find records, and what the header and user menu offer.

![RMS shell — header, left module rail, Dashboard menu, and the right rail with master records and TLETS](../.gitbook/assets/gs-rms-shell-rails.png)

## Screen layout

You will see these areas:

| Zone | Where | What it is for |
|------|-------|----------------|
| **Top header bar** | Across the top | Product mode, agency, Tasks, Help, Admin, user menu |
| **Left module rail** | Far left icons | Switch between modules (Incidents, Citations, Warrants, and so on) |
| **Module menu** | Wider panel next to the rail | Search, Add, Reports, and other actions for the active module |
| **Main content** | Center | The page you are working on (search grids, record details, boards) |
| **Right rail** | Far right | Master records (Persons, Organizations, Vehicles, Property, Locations), TLETS, and Feedback |

Security or system banners may appear above the main content when your agency or Thin Line posts them.

CAD and the Jail Command Center use specialty shells: the left RMS module rail and right rail may be hidden or reduced while you work in those modes. Switch back to **RMS** in the header to return to the full records shell.

### Main content habits

- Most pages show a **page title** at the top of the content area (not a full breadcrumb trail on desktop).
- Record screens often use **tabs** (General, Status, History, and so on) inside the page — those tabs are local to that record, not global navigation.
- There is **no single global search** for the whole product. Use the active module’s **Search**, **Offense Search** in the header when it is shown, or a **master record** search on the right.

### Collapse the left nav

Use the **hamburger** control at the left of the header to collapse or expand the left module rail when you need more room for the page.

## Product modes (header toggle)

The header can show **RMS**, **CAD**, and **JAIL** (only modes your permissions allow):

| Mode | Plain-language purpose |
|------|------------------------|
| **RMS** | Records management — modules, dashboard, admin, help, analytics |
| **CAD** | Live computer-aided dispatch console |
| **JAIL** | Jail Command Center and jail booking / observation workflows |

These are **product modes**, not the same thing as a single left-rail module. For example, Court Violation is an RMS module; Jail Intake is available from RMS navigation and also from JAIL mode.

Product mode is also separate from your **agency**. Switching to **CAD** does not change the agency you are working in — see [Working across agencies](working-across-agencies.md).

## Modules and navigation

The far-left column is a list of **module icons**. What you see depends on your agency’s modules and your permissions — missing icons usually mean you do not have access or the module is not enabled for your agency, not that the product is broken.

Hover or click a module icon to open its **module menu** (the wider panel). From there you typically choose **Search**, **Add**, **Reports**, or other module-specific destinations.

The **Dashboard** menu can list **Pinned** and **Recent** records so you can jump back to records you pinned or opened recently. **Clear Recent/Favorites** in [Profile & Settings](logging-in.md#profile-settings) clears those lists.

At the bottom of the left rail, a small dot shows whether you are **Connected** or **Disconnected**.

### Common pattern: Search and Add

Most records modules follow the same habit:

1. Open the module from the left rail.
2. Choose **Search** to find existing work, or **Add** to create new work (when your role allows Add).
3. Open a result to work the record in the main content area.

Court, Jail, Accounting, Collections, Evidence, Analytics, and Import/Export add specialized destinations on top of this pattern.

### Modules you may see

Labels match the product UI. Abbreviations in parentheses are the short codes shown on the rail icons. Links go to customer guides when published.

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
| **Court Civil** | CVC | Enabled for some agencies |
| **Civil Process** | CVP | Enabled for some agencies |
| **Cases** | CAS | Enabled for some agencies |
| **Warrants** | WAR | [Warrants](../rms/warrants/README.md) |
| **Collections** | COL | [Collections](../collections/README.md) |
| **Close Patrol** | CLO | [Close Patrol](../rms/close-patrol/README.md) |
| **Notepad** | PAD | [Notepad](../rms/notepad/README.md) |
| **Code Enforcement** | COD | [Code Enforcement](../rms/code-enforcement/README.md) |
| **Trespass** | TRP | [Criminal Trespass](../rms/criminal-trespass/README.md) (enabled per agency) |
| **Jail Intake** | JLI | [Jail](../jail/README.md) |
| **Accounting** | ACC | [Accounting](../accounting/README.md) (court agencies) |
| **Evidence** | EVI | [Evidence](../rms/evidence/README.md) |
| **Equipment** | EQP | Enabled for some agencies |
| **Fleet** | FLM | Enabled for some agencies |
| **K9** | K9M | Enabled for some agencies |
| **Vehicle Custody** | VCS | Enabled for some agencies |
| **Admin** (header) | — | [Admin](../admin/README.md) |

### Right rail

The far-right rail opens master record searches and a few shared tools:

| Icon | What it opens |
|------|---------------|
| **Persons**, **Organizations**, **Vehicles**, **Property**, **Locations** | Master record search for that type — see [Master records](master-records/README.md) |
| **TLETS** | Direct TLETS queries, under Locations, for agencies and users set up for them — see [TLETS](../tlets/README.md) |
| **Feedback** | Send product feedback — see [Support — Feedback](../support/feedback.md) |

### CAD and JAIL vs CAD Records

| Destination | What it is |
|-------------|------------|
| Header **CAD** | Live dispatch console — [CAD](../cad/README.md) |
| Left-rail **CAD Records** | Search historical CAD data — [CAD Records](../cad/records/README.md) |
| Header **JAIL** | Jail Command Center / jail ops shell — [Jail](../jail/README.md) |
| Left-rail **Jail Intake** | Booking search and intake steps |

### Tips

- If you expected a module and do not see it, ask your agency administrator to check which modules are enabled and what your permissions include ([Admin](../admin/README.md)).
- Prefer the module **Search** for day-to-day find work; use [master records](master-records/README.md) on the right when you need a person, vehicle, or location across modules.
- After you open a module once, the module menu stays oriented to that module until you pick another.

## Header and user menu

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

![Header Tasks badge with the Tasks tooltip](../.gitbook/assets/gs-header-tasks-tooltip.png)

| Control | Purpose |
|---------|---------|
| **Tasks** | Badge showing your task count. Select it to open **Tasks** on the Dashboard |
| **Offense Search** | Look up offense codes without opening a module first, when shown |
| **Help** | Opens the Help pages, starting with **Support** |
| **Admin** | Agency administration tools (administrators only) — see [Admin](../admin/README.md) |
| **User avatar** | Opens the user menu |

**Help** is a direct link, not a dropdown. It opens the Help pages, which have their own side menu:

![Help pages opened from the header Help icon, with the Help side menu](../.gitbook/assets/gs-help-menu.png)

- **Support**
- **User Guide**
- **Release Notes**
- **CJIS Compliance**
- **Document Vault** (when you have access)
- **NIBRS Information**
- **About**

These customer guides add step-by-step training for each module alongside the in-app User Guide and Release Notes.

### User menu

![User menu — Agency, Theme, Notification sounds, Profile & Settings, and Log Out](../.gitbook/assets/gs-user-menu.png)

Open the user menu from your avatar (your initials or photo) in the upper-right header. From there you can:

- Switch **Agency**
- Change **Theme** (light / dark)
- Open **Notification sounds**
- Open **Profile & Settings** — see [Sign in and sign out](logging-in.md#profile-settings)
- **Log Out**

If location tracking is enabled for you, the menu may also show **Enable location** or **Location blocked**.

After you log out, close the browser window on shared computers.

### Notification sounds

![Notification sounds dialog with the Play Sounds toggle and the RMS TASKS and TLETS tabs](../.gitbook/assets/gs-notification-sounds.png)

**Notification sounds** controls audio alerts:

- **Play Sounds** turns all notification sounds on or off.
- If your browser blocks sound, the dialog shows a warning asking you to allow notifications in your browser settings, and offers **Play Sounds** again.
- Tabs group the sounds by area. Depending on your role, you may see **JAIL**, **RMS TASKS**, **CAD**, and **TLETS**. Each tab has its own on/off switch, volume, and sound choices.

## Related

- [Dashboard](dashboard.md)
- [Working across agencies](working-across-agencies.md)
- [Master records](master-records/README.md)
- [Common workflows](journeys/README.md)
- [Admin](../admin/README.md)
