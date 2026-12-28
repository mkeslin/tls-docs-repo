# Direct LETS queries

Run **driver license** and **vehicle registration** inquiries through Thin Line's generally available (GA) TLETS integration. Direct queries are available when your agency is set up for them, your TAC has given you a **DPS User ID** and the **TLETS queries** permission, and the browser you are using is an approved device.

## Where to open TLETS

| Place | Who sees it | What it does |
|-------|-------------|--------------|
| Right-edge **TLETS** button | Your agency has direct queries on, and you can run TLETS queries | Opens the **TLETS** slideout with the **Query**, **Devices**, and **History** tabs |
| **Dashboard** button on the slideout | Agencies with **TLETS Dashboard** turned on | Opens the full-page **TLETS Dashboard** |
| CAD **TLETS queries** button | Users who can view LETS queries, on the CAD console | Opens a monitor of your agency's queries from the **last 24 hours**. It does not run queries |

### TLETS slideout

Select the **TLETS** button on the right edge of the screen. The slideout title is **TLETS**, and it has three tabs:

| Tab | Purpose |
|-----|---------|
| **Query** | Check authorization, submit an inquiry, and read the result |
| **Devices** | See the devices registered to you and their status (read-only) |
| **History** | Review past queries and expand a row for details |

### TLETS Dashboard

When your agency has **TLETS Dashboard** turned on, the slideout shows a **Dashboard** button. It opens the full-page **TLETS Dashboard**, where the inquiry form, the returned record, and **Last 24 hours** sit side by side. A TAC who can open **Admin → TLETS** also sees **Queries** and **Admin** tabs on the dashboard.

## Register this browser

Before you can run a direct query, the browser you are working from must be registered and approved by your TAC.

1. Open the **TLETS** slideout and stay on the **Query** tab.
2. Review the two authorization cards:
   - **User authorization** shows your **TLETS user ID**, whether **TLETS queries** is granted, and whether direct queries are enabled for your agency.
   - **Device authorization** shows the status of this browser's device.
3. If **Device authorization** says **Device not registered**, select **Register This Device**. The note under the button tells you whether this browser registers as a desktop or a mobile device.

![TLETS slideout with the device not registered](images/tlets-drawer-device-not-registered.png)

4. The card changes to **Device pending approval**. You cannot run queries from this browser until your TAC approves it. See [TAC administration](tac-admin.md).

![Device registered and pending approval](images/tlets-device-pending-approval.png)

5. After approval, the authorization cards are replaced by the query form, and the header shows **User** and **Device** status indicators.

![Authorized TLETS Query tab](images/tlets-drawer-query-tab.png)

Each card is green when that side is ready, amber when something is pending, and red when a query would be blocked.

### Devices tab

The **Devices** tab lists the devices registered to you, with **Label**, **Type**, **Status**, **Registered**, **Approved**, and **Last Verified**. The device for the browser you are using is marked **THIS BROWSER**. The list is read-only; use **Refresh** to reload it.

![TLETS Devices tab with this browser marked](images/tlets-devices-this-browser.png)

## Run a query

On the **Query** tab, choose **DRIVER** or **VEHICLE**.

| Field | Notes |
|-------|-------|
| **Query Reason** | Your agency's query reason list. Optional on a direct query |
| **Requesting Officer** | Active officers only. Use it when you run the inquiry for an officer |
| **DRIVER** fields | **License Number**, **License State**, **Last Name**, **First Name**, **Middle Name**, **Date of Birth**, and **Sex** when it applies |
| **VEHICLE** fields | **Plate**, **Plate State**, **Plate Year**, **Plate Type** when it applies, and **VIN** |

The signed-in user is always recorded as the operator. A blank state uses your agency's state. Required fields are marked with an asterisk.

### Driver

- Enter a license number, or a last name and first name.
- **Texas** returns the driver record, including history when the record has it.
- **Another state** returns the current license record. When one record comes back, **Driver History** requests that person's history from the same state.
- A name search for another state needs **Date of Birth** and **Sex**.

### Vehicle

- **Texas** accepts a plate or a VIN. Enter **Plate Year** when you have it.
- **Another state** accepts a plate with **Plate Year** and **Plate Type**, or a VIN.

Select **Run Query** to submit, or **Reset** to clear the form.

## Read the result

The returned record appears below the form.

![Driver query result with Last 24 hours](images/tlets-driver-query-result.png)

![Vehicle query result](images/tlets-vehicle-query-result.png)

- A driver result shows whether a record was found, such as **HIT** or **NOHIT**, and the returned record.
- A vehicle result shows the registration return.
- If the inquiry is denied, an error message explains why.

### Last 24 hours

**Last 24 hours** lists recent inquiries with the query type, the outcome, and the date and time. Select an entry to review it.

## History tab

The **History** tab lists queries with **Date & Time**, **Type**, **TLETS Outcome**, and **Device**. Expand a row to see:

- **Reason**, **Officer**, and **Note**, when they were recorded
- **Query**: the details that were sent
- **Response**: a short summary and the returned record
- **Technical details**: the full stored result

![Expanded row on the TLETS History tab](images/tlets-history-expanded-row.png)

For audit searches across the agency, including manual LETS queries logged on CAD call sheets, use [CAD Records → LETS Queries](../cad/records/lets-queries.md).

## Tips

- Follow CJIS and agency policy for every query and result.
- If **Device authorization** is pending, ask your TAC to approve the device.
- Device approvals and permission changes are audited. Work only on approved devices.

## Related

- [TLETS overview](README.md)
- [TAC administration](tac-admin.md)
- [Manual LETS queries and history](manual-lets-and-history.md)
- [TLETS onboarding and agency application](onboarding.md)
