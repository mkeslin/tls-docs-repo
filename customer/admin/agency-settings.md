# Agency & Module Settings

![Agency & Module Settings, General tab, showing the agency location, agency image, and agency details](../.gitbook/assets/admin-agency-general.png)

Configure your agency's identity, notifications, patrol stop settings, and printed headers.

## Open Agency & Module Settings

1. Open **Admin**.
2. Choose **Agency & Module Settings**.

The page has six tabs: **General**, **Modules**, **Notifications & Workflow**, **Patrol**, **Reports**, and **Documents**.

All fields are read-only until you choose **Edit** on the tab. Make your changes, then save.

## General

The **General** tab contains your agency's identity and other agency-wide settings. The settings shown depend on your agency type.

| Setting | What you can change |
|---------|---------------------|
| **Agency Details** | **Name**, **Abbreviation**, **Latitude**, **Longitude**, and **County Name**. **Type** and **State** are set by Thin Line Software support. |
| **Agency images** | Upload or clear the **Agency Image**, **Code Enforcement Letter Head Image**, **Agency Seal**, and **Agency Signature** |
| **Agency Theme** | Choose a color palette or set custom primary and accent colors. Color changes apply to all users in the agency. |
| **Law Enforcement Details** | Review the agency's law enforcement identifiers and reporting settings, including **Enable Direct LETS Queries** and **TLETS Dashboard**. See [TAC administration](../tlets/tac-admin.md) for TLETS operators and devices. |
| **CAD Webhooks** | Shows whether the agency receives CAD webhook notifications. Only Thin Line Software support can change CAD webhook settings. |
| **Officer check-up** | Turn **Officer check-up reminders** on or off and set the **Check-up interval (minutes)**. See [Unit status and officer check-up timers](../cad/unit-status.md#agency-setup-officer-check-up-reminders). |
| **Fiscal Year** (court agencies) | Set **Fiscal Year Start Month** from 1 through 12. October (10) is the default. Comptroller form 40-138 uses this year; see [Child Safety Seat and Seat Belt Fines](../import-export/seat-belt-fine-report.md). |

![General tab scrolled to the letterhead, seal, and signature images, Law Enforcement Details, CAD Webhooks, and Officer check-up](../.gitbook/assets/admin-agency-general-details.png)

### Settings configured by Thin Line Software support

Thin Line Software support configures specialized court, payment, and state-interface settings. These include default courts, court notices and virtual appearances, court workflow, payments, and state reporting. To request a change, open a [support request](../support/support-request.md).

For how court notice settings appear on printed notices, see [Documents and forms](../court/documents.md). For warrant settings, see [FTA, warrants, and bonds](../court/fta-warrants-bonds.md).

## Modules

![Modules tab with the note to contact Thin Line support to change module settings](../.gitbook/assets/admin-agency-modules.png)

The **Modules** tab is a read-only view for agency administrators. It shows which modules are enabled for your agency and their numbering patterns. The page notes: "To change module settings, please contact Thin Line support." If a module is missing or numbering is wrong, open a [support request](../support/support-request.md).

## Notifications & Workflow

![Notifications & Workflow tab with Dashboard Notifications and Workflow Validation](../.gitbook/assets/admin-agency-notifications-workflow.png)

1. Open **Notifications & Workflow** and choose **EDIT**.
2. Under **Dashboard Notifications**, turn notifications on or off to match your agency's workflow.
3. Under **Workflow Validation**, set **Validate on Submit** and **Validate on Approve** as needed.
4. Save, and confirm with a user who should receive the notifications.

See [Dashboard](../getting-started/dashboard.md) for how notifications appear to users.

## Patrol

![Patrol tab showing patrol stop workflows and traffic stop outcome dispositions](../.gitbook/assets/admin-agency-patrol-tab.png)

The **Patrol** tab holds patrol stop settings for your agency. Completion outcomes map to CAD disposition codes, and Thin Line writes the disposition when a stop is completed.

1. Open **Patrol** and choose **EDIT**.
2. Under **Workflows**, turn these options on or off as needed:
   - **Auto-open complete picker on issue/serve**
   - **Sync citation person/vehicle/location to call**
   - **Post citation started/issued notes to call**
   - **Dispose CFS when discarding a stop**
3. For each stop type, such as **Traffic Stop**, review the outcome dispositions. Choose the disposition code for each outcome, and use **Show in picker** to control whether that outcome appears when the stop is completed.
4. Save your changes.

## Reports

![Reports tab showing Report Header Info with the agency name, address, and contact fields](../.gitbook/assets/admin-agency-reports-tab.png)

1. Open **Reports** and choose **EDIT**.
2. Under **Report Header Info**, update the agency name, address, and contact information that appear on reports.
3. Save, then run a sample report from a training record to check the layout.

## Documents

![Documents tab showing Document Information with the agency name, addresses, and contact fields](../.gitbook/assets/admin-agency-documents-tab.png)

1. Open **Documents** and choose **EDIT**.
2. Under **Document Information**, update the agency name, physical and mailing addresses, and contact information printed on documents.
3. Save, then print a document from a training record to check the layout.

Keep printed headers aligned with your agency's letterhead and court stationery.

## Related

- [Admin](README.md)
- [Support](../support/README.md)
