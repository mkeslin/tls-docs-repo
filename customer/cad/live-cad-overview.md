# Live CAD overview

The live CAD workspace is the dispatcher's board for open calls and units. This page covers the layout, call cards, sorting, notification sounds, keyboard shortcuts, and optional features your agency may enable.

![Live CAD board with the Units panel, Calls panel, and Call Sheet panel](../.gitbook/assets/cad-live-board.png)

## Open live CAD

1. Confirm the header shows the correct **agency**.
2. In the header, switch product mode to **CAD**.
3. The workspace opens with three panels.

If you only need history, use [CAD Records](records/README.md) instead of the live board.

## Board layout

| Panel | What you see | Typical actions |
|-------|--------------|-----------------|
| **Units** (left) | Units grouped by agency, with each unit's status | Change a unit's status, open a unit menu, drag a unit onto a call |
| **Calls** (center) | Open call cards, plus **Scheduled** and **Closed Calls** sections below | **Add Call**, sort calls, open a call sheet, clear units from a card |
| **Call Sheet** (right) | Details for the selected call | Edit call details, add notes, people, vehicles, and organizations, review the activity log |

To open a call sheet, select the details control on a call card, or enter a number in **Call Sheet #** on the empty panel.

## Call cards

Each open call card shows:

- The call number and call type
- The time the call was received and how long it has been open (for example, **Open 347h 00m**)
- The location
- The priority, when it is not the default. Priority is shown by name, such as **HIGH**, on a colored card.
- A row for each assigned unit, with the unit's status, the call it is on, the officer check-up countdown when reminders are enabled, and **CLR** to clear the unit

![Call cards showing HIGH priority and elapsed open time](../.gitbook/assets/cad-priority-and-elapsed.png)

## Sort calls

1. On the **Calls** panel toolbar, select **Sort by...**.
2. Choose **Priority**, **Newest First**, or **Oldest First**.

![Sort by menu with Priority, Newest First, and Oldest First](../.gitbook/assets/cad-sort-by-menu.png)

## Units panel

The Units panel lists units by agency. Use the controls at the top of the panel to expand or collapse units and to change how units are displayed. Open a unit's menu to change its status, add a unit note, add additional unit info, create a call from a template, or assign the unit to a call. See [Unit status and officer check-up timers](unit-status.md) and [Handle a call](handle-a-call.md).

## Notification sounds

1. Select the notification sounds control to open **Notification sounds**.
2. Under **Global**, turn on **Play Sounds**. Notifications are blocked for the site until you allow notifications in your browser settings, and **Play Sounds** must be on.
3. On the **CAD** tab, turn **CAD notification sounds** on or off, set the volume, and choose which events play a sound:
   - **NEW CALL**
   - **PRIORITY CALL**
   - **UNIT ASSIGNED**
   - **CONCURRENCY CONFLICT**
   - **HUB DISCONNECTED**
   - **OFFICER CHECK-UP**
4. Use the play control next to an event to preview its sound.
5. Select **CLOSE**.

Remote events only play, not events from your own actions. Repeats for the same call are suppressed for 45 seconds.

![Notification sounds dialog, CAD tab, including OFFICER CHECK-UP](../.gitbook/assets/cad-notification-sounds.png)

## Keyboard shortcuts

Press **Shift+/** to open the keyboard shortcuts list. You can also open it from the help button above Dispatcher Notes.

| Shortcut | Action |
|----------|--------|
| **Shift+/** | Open keyboard shortcuts |
| **F6** | Cycle panel focus |
| **Ctrl+1** / **Ctrl+2** / **Ctrl+3** | Focus the Units, Calls, or Call Sheet panel |
| **↑** / **↓** | Move to the previous or next call or unit in the focused list |
| **Enter** | Open the highlighted call, or assign the highlighted unit to the open call |
| **Esc** | Clear the highlight or close the call sheet; press again to clear panel focus |

On a Mac, use **⌘** in place of **Ctrl**.

## Optional features

Some features appear only when your agency enables them:

- **AVL map and ETA:** When AVL unit location tracking is enabled, assigned units can show an estimated arrival time, and map-based desk presets become available.
- **Desk presets and column layout:** The layout menu lets you choose a desk preset and allow column resizing, so dispatchers can arrange the workspace for their desk.

## Tips

- Closing the call sheet only hides the right panel. It does not close the call.
- Agency code lists drive call type, priority, how reported, and disposition. Administrators maintain them under [Admin — Codes](../admin/codes.md).

## Related

- [Handle a call](handle-a-call.md)
- [Unit status and officer check-up timers](unit-status.md)
- [Dispatcher notes](dispatcher-notes.md)
- [CAD call to incident](../getting-started/journeys/cad-call-to-incident.md)
