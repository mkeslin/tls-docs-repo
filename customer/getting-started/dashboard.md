# Dashboard

Your home base after login: tasks, optional self-dispatch, mobile citations, and mobile trespass, plus report history.

![Dashboard Tasks — the Dashboard menu, task filters, and a task group](../.gitbook/assets/gs-dashboard-tasks.png)

## Open the Dashboard

1. Sign in (or choose **Dashboard** from the left module rail).
2. Confirm the **agency** in the header.
3. Use the **Dashboard** menu (next to the rail) for Tasks, What’s New, and other destinations.

Bookmark your agency URL ending in `/dashboard` (or the landing page Thin Line gave you) — not a stale login-only link.

## Dashboard menu

| Destination | Purpose | Who typically sees it |
|-------------|---------|------------------------|
| **What's New** | Release notes for the current product version | Until you hide it for this version. In version 6.6.7, always at the bottom of the menu |
| **Tasks** | Work assigned to you / your queues (badge shows count) | Everyone with Dashboard access |
| **Self-Dispatch** | Officer-initiated CAD from the Dashboard | When CAD mobile + self-dispatch are enabled for you |
| **Mobile Citations** | Write citations from the Dashboard | When mobile citations are enabled and you can modify citations |
| **Mobile Trespass** | Record trespass warnings from the Dashboard | When mobile trespass is enabled for your agency and you can work trespass records |
| **Profile & Settings** | Your profile, login settings, and personal preferences | Everyone |
| **Report History** | Reports you (and sometimes others) previously ran | Everyone with report history access |

The Dashboard menu can also list **Pinned** and **Recent** records.

Charts under Dashboard are not in the live agency menu (use [Analytics](../analytics/README.md) instead).

## Tasks

**Tasks** is the default Dashboard home. You can also open it from the **Tasks** badge in the header.

1. Open **Dashboard** → **Tasks**.
2. Optionally filter by **Agency** (if you can access more than one) and by task filter.
3. Expand a task group and open the item that needs work.
4. Use **Refresh Tasks** after you complete work so counts update.
5. When the list is empty, the Dashboard shows *“You're all caught up.”*

![Tasks filter list with ALL TASKS, UNREAD MESSAGES, and SUBSCRIBED RECORDS](../.gitbook/assets/gs-dashboard-tasks-filters.png)

The task filter offers:

- **ALL TASKS**
- **UNREAD MESSAGES**
- **SUBSCRIBED RECORDS**
- **PERSONAL TASKS** and **SUPERVISOR TASKS**, for users who approve incidents

Task controls (hover for the tooltip):

| Control | What it does |
|---------|--------------|
| **Refresh Tasks** | Reloads the task list |
| **Collapse All** / **Expand All** | Collapses or expands every task group |
| **Mark Done** | Marks a task done |
| **Hide** | Hides a task from your list |
| **Remove** | Removes a task |
| **Open Chat** | Opens the chat for the record |

What appears depends on your **roles, permissions, and agency notification settings** ([Admin — Agency settings](../admin/agency-settings.md)). Two people at the same agency can see different task groups.

Tasks send you into the owning module (incidents awaiting approval, court work, and similar). They do not replace module Search for finding arbitrary records.

### Tasks across modules and agencies

| Idea | What to do |
|------|------------|
| **Owning module** | Opening a task jumps into Incidents, Court, Citations, Jail, etc. — finish work there, then return to Tasks and **Refresh Tasks** |
| **Agency filter** | If you can access more than one agency, filter Tasks so you are not clearing another agency’s queue by mistake |
| **Different people, different lists** | Permissions and notification settings hide whole task groups — compare with a coworker only after confirming the same agency |
| **Empty Tasks** | Often wrong agency or you are caught up — see [Working across agencies](working-across-agencies.md) |

Common task themes (labels vary by agency): incident / report approval, court review queues, **court reporting deadlines** (OCA, DPS conviction, State Quarterly, collections submission when past due), citation or mobile sync follow-up, jail intake readiness. Your go-live training names the exact groups your site uses.

### Tasks in version 6.6.7

- **Dashboard → Tasks** opens filtered to your active agency. If you switch the active agency in the header, Tasks switches to that agency too.
- When other agencies have open tasks, up to four agency chips show each agency and its number of open tasks, with **+N more** if there are additional agencies. Select an agency chip to see only that agency's tasks. This does not change your active agency. To return, select the chip with the home icon for your active agency. Clear the **Agency** filter to see tasks from all agencies.
- If the selected agency has no open tasks but another agency does, Tasks shows *“You're all caught up for {Agency Name}.”* It shows *“You're all caught up.”* when no agency has open tasks.
- The **Tasks** badges in the header and the Dashboard menu count tasks for your active agency, even while you view another agency's tasks. Hover over a badge to see whether other agencies have tasks.

## What's New

![What's New for the current version, with the View All Release Notes button](../.gitbook/assets/gs-whats-new.png)

1. Open **What's New** when it appears (often highlighted after an upgrade).
2. Read the release notes for the version shown. Select **View All Release Notes** to see earlier versions.
3. To hide What’s New until the next version, select the **X** (**Hide**) on the **What's New** entry in the Dashboard menu. It returns after the next upgrade. To bring it back sooner, use **Unhide "What's New"** in [Profile & Settings](logging-in.md#profile-settings).

In version 6.6.7, **What's New** stays at the bottom of the Dashboard menu and cannot be hidden. It is highlighted after an upgrade, and opening it clears the highlight. It shows the current version's highlights and a **Feature Spotlight** carousel. Use the previous and next controls to move between slides, or select a slide's screenshot to enlarge it. The carousel shows features for the modules your agency uses. If your version is up to date, the page shows **Up to date** with your version number.

Release notes are also available from **Help** → **Release Notes**.

## Self-Dispatch, Mobile Citations, and Mobile Trespass

| Path | Guide |
|------|-------|
| Dashboard → **Self-Dispatch** | [CAD — Self-dispatch](../cad/self-dispatch.md) · [CAD workshop](../training/cad-workshop.md) |
| Dashboard → **Mobile Citations** | [Citations — Mobile citations](../rms/citations/mobile-citations/README.md) |
| Dashboard → **Mobile Trespass** | [Criminal Trespass](../rms/criminal-trespass/README.md) |

These appear as Dashboard menu items and as tabs on the Dashboard home when enabled. If one is missing, you lack permission or the agency has not enabled that mobile path.

**Self-Dispatch**

![Dashboard Self-Dispatch tab showing the assigned unit and open calls](../.gitbook/assets/gs-dashboard-self-dispatch.png)

**Mobile Citations**

![Dashboard Mobile Citations tab showing the In-Progress and Printed/Issued citation lists and the Add button](../.gitbook/assets/gs-dashboard-mobile-citations.png)

## Profile & Settings

Use **Profile & Settings** to update your profile image, change your password or phone number, and reset personal settings. See [Sign in and sign out — Profile & Settings](logging-in.md#profile-settings).

Agency-wide settings live under [Admin](../admin/README.md), not Profile.

## Report History

![Report History with the Created By and Created On columns](../.gitbook/assets/gs-report-history.png)

1. Open **Dashboard** → **Report History**.
2. Filter by **Created By** and **Created Date**, or use the search.
3. Open or re-download a past report.

The list shows **Name**, **Created By**, **Created On**, **Module**, and **Type**. Users with elevated report permissions may see other users’ report history — see [FAQ](../support/faq.md).

For new statutory / transmission exports, start in [Import/Export](../import-export/README.md) or the module’s Reports menu, then return here to find prior runs.

## Dashboard vs other “dashboards”

| Surface | What it is |
|---------|------------|
| Left-rail **Dashboard** (this page) | Personal tasks, profile, report history, mobile shortcuts |
| **Court** module dashboard | Court clerk work-by-area / agenda — see [Court — Getting around](../court/getting-around.md) |
| **Accounting** dashboard | Finance close-out — see [Accounting](../accounting/README.md) |

## Related

- [Navigating Thin Line](application-shell.md)
- [Working across agencies](working-across-agencies.md)
- [Common workflows](journeys/README.md)
- [CAD — Self-dispatch](../cad/self-dispatch.md)
- [Support — FAQ](../support/faq.md)
