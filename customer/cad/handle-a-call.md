# Handle a call

This page follows a call from start to finish: creating the call, filling in the call sheet, assigning and clearing units, and closing the call with a disposition.

## Create a call

### Start a blank call

1. Open [live CAD](live-cad-overview.md).
2. On the **Calls** panel toolbar, select **Add Call**.
3. The new call opens and its call sheet loads.
4. Set **Call Type** and **Location**. Until both are filled in, the call sheet header shows them as incomplete.

### Create a call from a template

1. Select the arrow next to **Add Call** to open the **Add Call** menu.
2. Under **CALL TEMPLATES**, choose a template, such as **TRAFFIC STOP** or **ON VIEW**.
3. If the template asks for details, add them, then create the call.

![Add Call menu with Schedule call and the TRAFFIC STOP and ON VIEW call templates](../.gitbook/assets/cad-add-call-menu.png)

The new call opens with the template's details filled in. A field the template does not fill in, such as call type or location, shows **MISSING** until you complete it.

![Call created from the TRAFFIC STOP template](../.gitbook/assets/cad-template-call.png)

### Create a call from a unit

1. Open the unit's menu on the call row or in the Units panel.
2. Under **Create Call:**, choose a template, such as **TRAFFIC STOP** or **ON VIEW**.
3. Add any details the template asks for, such as a note or location, and select **CREATE CALL**.

![Unit menu with Create Call templates TRAFFIC STOP and ON VIEW](../.gitbook/assets/cad-unit-create-call-menu.png)

![ON VIEW create call dialog with a note and location](../.gitbook/assets/cad-unit-create-call-dialog.png)

The call is created with that unit assigned.

### Schedule a call

1. Open the **Add Call** menu and choose **Schedule call**.
2. In **Schedule Call**, set **Activate at** to the date and time the call should become active.
3. Select **SCHEDULE**.

![Schedule Call dialog with the Activate at date and time](../.gitbook/assets/cad-schedule-call-dialog.png)

A scheduled call shows a **Scheduled for** banner at the top of its call sheet, with **ACTIVATE** and **CANCEL** buttons. Select **ACTIVATE** to make the call active now, or **CANCEL** to cancel the scheduled call. Scheduled calls are also listed in the **Scheduled** section at the bottom of the Calls panel.

![Scheduled call banner on the call sheet with ACTIVATE and CANCEL](../.gitbook/assets/cad-scheduled-call-banner.png)

### Open an existing call sheet

| Method | Action |
|--------|--------|
| Call card | Select the details control on the card |
| Call Sheet # | Enter the number on the empty call sheet panel and search |

## Call sheet details

Select the call sheet header to expand the call details:

| Field | Purpose |
|-------|---------|
| **Call Type** | What kind of call it is |
| **Call Phone Number** | The phone number for the call. It also appears in the call sheet header. |
| **Priority** | Dispatch priority. A non-default priority, such as **HIGH**, stands out on the call card. |
| **How Reported** | How the call was received, such as by phone or by an officer |
| **Location** | The address or master location for the call |

Values save when you change them. The lists come from agency codes.

![Call sheet details expanded, showing Call Phone Number](../.gitbook/assets/cad-call-phone-number.png)

### Add a caller

1. In **Add person (Last First)...**, search for the person and associate them with the call.
2. If the caller is not known or does not want to be identified, use **Add unknown or anonymous caller** next to the person field and choose **UNKNOWN CALLER** or **ANONYMOUS CALLER**.

![Add unknown or anonymous caller menu with UNKNOWN CALLER and ANONYMOUS CALLER](../.gitbook/assets/cad-unknown-anonymous-caller-menu.png)

Add vehicles with **Add vehicle (License Plate #)...** and organizations with **Add organization (Name)...**. Search master records before adding a new one so later reports stay consistent. See [Master records](../getting-started/master-records/README.md).

### Notes, people, and the activity log

- Add notes in **Add note...**. You can tag a note to a unit with **Tag unit (optional)**. See [Dispatcher notes](dispatcher-notes.md).
- The activity log below the entry fields is a running record of the call: units assigned and cleared, notes, people, vehicles, and call events. Use the filter on the log to focus on one kind of entry.
- A note in the activity log has a green dot and a pencil to edit it.

## Assign and manage units

### Assign a unit

- **Drag** an available unit from the Units panel onto the call.
- **Double-click** a unit while the call sheet is open.
- Open the unit menu and choose the call under **Assign to Call:**.

Units that are inactive, already on a call, or out of vehicle generally cannot be dragged onto a call.

On a closed call sheet, **ADD UNIT** can attach a unit later when your process needs it.

### Primary unit

Use the star on the unit's row on the call sheet to mark one unit as the primary unit for the call.

### Response statuses

After a unit is assigned, it is typically **Dispatched**. Depending on your agency's settings, the unit can then be marked **En Route** and **Arrived**, or only **Clear**.

Clear a unit from the call with **CLR** on the call card, **Clear** on the unit's row on the call sheet, or, for your own unit in [Self-dispatch](self-dispatch.md), **Clear From Call**.

### Additional unit info

1. Open the unit's menu on the call row (the button to the left of **CLR**).
2. Enter text in **Additional unit info**, such as the unit's assignment or position.
3. Save it. The text appears on the unit's row on the call and on the call sheet.

![Unit menu on the call row with Additional unit info](../.gitbook/assets/cad-additional-unit-info.png)

The same menu includes **Add unit note...** and, when officer check-up reminders are enabled, the unit's check-up status with **PAUSE** or **RESUME**. See [Unit status and officer check-up timers](unit-status.md).

## Close a call

### Clear every unit first

1. Clear each assigned unit.
2. When no active units remain, the **Disposition** field appears on the call sheet.

![Unit cleared from the call, ready for a disposition](../.gitbook/assets/cad-unit-cleared-disposition.png)

### Set a disposition

1. Select **Disposition** on the call sheet.
2. Choose the disposition that matches the outcome, such as **ACCIDENT REPORT**.
3. The call closes and moves to **Closed Calls** at the bottom of the Calls panel, which lists calls closed in about the last 24 hours.

![Disposition list open on the call sheet](../.gitbook/assets/cad-disposition-dropdown.png)

Disposition codes are set by your agency.

Closing the call sheet panel only hides it. The call stays open until it has a disposition.

### Create a follow-up

After a call is closed, **CREATE FOLLOW-UP** appears at the top of the closed call sheet. Use it to start a follow-up call from the closed call.

![Closed call sheet with CREATE FOLLOW-UP](../.gitbook/assets/cad-close-disposition.png)

## After the call is closed

- For older calls, use [CAD Records — Search and print call sheets](records/call-sheets.md).
- If a report is required, create or link it from [Related incidents, citations, and multi-agency calls](related-incidents-and-citations.md).

## Tips

- Prefer an existing [master location](../getting-started/master-records/record-types.md#locations) so later incidents and searches stay consistent.
- Do not create a second call for the same event if the first is still open. Update the existing call instead.
- Do not clear another agency's unit unless your policy and permissions allow it.

## Related

- [Live CAD overview](live-cad-overview.md)
- [Dispatcher notes](dispatcher-notes.md)
- [Unit status and officer check-up timers](unit-status.md)
- [CAD call to incident](../getting-started/journeys/cad-call-to-incident.md)
