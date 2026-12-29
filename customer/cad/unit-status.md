# Unit status and officer check-up timers

Use the Units panel to see and update each unit's status. When your agency enables officer check-up reminders, dispatchers also see a check-up countdown for each unit assigned to a call.

## Unit statuses

Find the unit on the **Units** panel and open its menu to change its status.

| Status | Meaning |
|--------|---------|
| **Available** / **Back in Vehicle** | Ready to take a call |
| **Inactive** | Not in service for assignment |
| **On-Call (Standby)** | On call or standby, depending on agency use |
| **Break** | Out of vehicle on a break |
| **Meal** | Out of vehicle for a meal |
| **Other** | Out of vehicle for another reason |

Units that are out of vehicle often show as **UNAVAILABLE** and cannot be dragged onto a call until they are back in service.

Statuses such as **Dispatched**, **En Route**, **Arrived**, and **Cleared** describe a unit's progress on a specific call. See [Handle a call](handle-a-call.md#assign-and-manage-units).

When your agency maintains duty assignment codes, a unit can also carry a **Duty Assignment**.

## CAD Settings → Units

CAD administrators can select the **CAD Settings** gear icon at the top right of the **Units** panel to open the **CAD Settings** dialog, which has **Agencies**, **Units**, and **Call Templates** tabs. Open **CAD Settings → Units** to maintain the unit roster, including creating and editing units. Day-to-day dispatchers usually do not need this.

## Call Templates

CAD administrators can manage call templates in the **CAD Settings → Call Templates** tab or under **Admin → CAD → Call Templates**.

![CAD Settings dialog open on the Call Templates tab, showing the ON VIEW and TRAFFIC STOP templates](../.gitbook/assets/cad-settings-call-templates.png)

1. Select **Add template**, or select **Edit template** next to an existing template.
2. Enter a **Template name** and choose a **Call type**.
3. Under **Where should this appear?**, use **Self-dispatch quick action** to offer the template in [self-dispatch](self-dispatch.md), and **Full CAD unit menu** to offer it in the unit menu on live CAD. Dispatchers can use any active template from **Add Call** on the call board.
4. Under **Ask when the call is created**, choose whether to prompt for a **License plate**, **Note**, or **Location**.
5. Optionally expand **Preset call details (optional)** to fill in call details or set the template's **Sort order**.
6. Select **Save**.

Turn off **Active** to hide a template from officers and dispatch quick lists without affecting existing calls. Use **Show only active** to filter the template list. To use a template on live CAD, see [Create a call from a template](handle-a-call.md#create-a-call-from-a-template).

## Officer check-up reminders (version 6.7)

Officer check-up reminders help dispatchers keep regular contact with units on a call. A countdown starts when a unit is assigned to a call, and the dispatcher records a check-up to restart it.

### Agency setup: officer check-up reminders

CAD administrators can set this up in either place:

- **Admin → CAD → Agencies**: the **Check-up** column shows which agencies have reminders on. Select the edit icon for the agency, then use **Officer check-up**.
- **Admin → Agency & Module Settings → General → Officer check-up**.

![Admin CAD Agencies list with the Check-up column](../.gitbook/assets/cad-agencies-checkup-column.png)

1. Turn on **Officer check-up reminders**.
2. Set **Check-up interval (minutes)**. The interval can be from 1 to 120 minutes, and the default is 10.
3. Save your changes.

![Agency and Module Settings, General, with Officer check-up reminders and the check-up interval](../.gitbook/assets/cad-checkup-agency-general-settings.png)

### Countdown states

The countdown starts automatically when a unit is assigned to a call. It appears on the unit's row on the call card.

| Display | Meaning |
|---------|---------|
| **CHK mm:ss** | Time remaining until the next check-up is due. The chip is neutral while more than 2 minutes remain. |
| **CHK mm:ss** in amber | 2 minutes or less remain |
| **OVERDUE** in red, for example **OVERDUE (15m)** or **OVERDUE (2h 15m)** | The check-up is overdue. The chip shows minutes for less than an hour, for example **OVERDUE (15m)**, and hours and minutes from 60 minutes onward, for example **OVERDUE (2h 15m)**. The row is highlighted, and the **OFFICER CHECK-UP** notification sound plays if sounds are on. |
| **CHK PAUSED** in gray | Check-up reminders are paused for this unit on this call |

![Unit on a call with a neutral CHK countdown and the Reset check-up timer tooltip](../.gitbook/assets/cad-checkup-neutral.png)

![Unit on a call with an amber CHK countdown](../.gitbook/assets/cad-checkup-amber.png)

![Unit on a call showing OVERDUE in red](../.gitbook/assets/cad-checkup-overdue.png)

To hear the overdue alert, turn on sounds and make sure **OFFICER CHECK-UP** is on under **Notification sounds → CAD**. See [Live CAD overview](live-cad-overview.md#notification-sounds).

### Record a check-up

- While the countdown is running, select the **CHK** chip. The tooltip reads **Reset check-up timer**.
- When the unit is overdue, select the **OVERDUE** chip. The tooltip reads **Record check-up**.

![Overdue unit with the Record check-up tooltip](../.gitbook/assets/cad-record-checkup.png)

Recording a check-up logs it and restarts the countdown from the full interval.

![Unit countdown restarted after a check-up was recorded](../.gitbook/assets/cad-checkup-reset.png)

The countdown also restarts when:

- A dispatcher adds a note on the call that is tagged to that unit. A note that is not tagged to a unit does not restart it. See [Dispatcher notes](dispatcher-notes.md).
- The unit's status on the call is updated.

### Pause and resume

1. On the call card, open the unit's menu with the button to the left of **CLR**.
2. Next to **Officer check-up**, select **PAUSE**. The chip changes to gray **CHK PAUSED**.
3. To start the countdown again, open the same menu and select **RESUME**.

Pause and resume are on the unit menu on the call row, not on the Units panel.

![Call-row unit menu showing Officer check-up with PAUSE](../.gitbook/assets/cad-checkup-pause-menu.png)

![Unit on a call showing gray CHK PAUSED](../.gitbook/assets/cad-checkup-paused.png)

![Call-row unit menu showing Officer check-up CHK PAUSED with RESUME](../.gitbook/assets/cad-checkup-resume-menu.png)

### Dispatcher-only visibility

Check-up countdowns and the check-up, pause, and resume controls are for dispatchers on live CAD. Officers using [Self-dispatch](self-dispatch.md) do not see them.

### Check-up history

Every check-up, timer reset, pause, resume, and overdue event is recorded for a unit on a call, so dispatchers and records staff can review it later.

Open the **Check-up history** dialog in either of these places:

- **On a call sheet:** expand **Details** on the unit's card, then select the **Check-up history** icon. The same call sheet opens from **CAD Records → Call Sheets** with **Open Call in Dialog**, so you can review history for closed calls too.
- **On live CAD:** open the unit's menu on the call row and select the **Check-up history** icon next to **Officer check-up**.

The dialog shows the check-up interval, the last timer reset, the unit's current check-up status, and a **Check-up timeline**. Timeline entries include:

- **MANUAL CHECK-UP RECORDED** when a dispatcher records a check-up
- **TIMER RESET (UNIT-TAGGED NOTE)** when a note tagged to the unit restarts the countdown
- **TIMER RESET (STATUS CHANGE)** when the unit's status on the call changes, including when the unit is cleared
- **CHECK-UP TIMER PAUSED** and **CHECK-UP TIMER RESUMED**
- **CHECK-UP OVERDUE** when the interval elapses without dispatcher interaction

![Check-up history for MC-11 showing manual check-ups, pause, resume, and overdue events](../.gitbook/assets/cad-checkup-history-manual-pause-resume-overdue.png)

The history stays available after a unit is cleared. For a cleared unit, the status reads **Unit cleared (check-up ended)**.

![Check-up history for cleared MC-1 showing a unit-tagged note reset and the cleared status change](../.gitbook/assets/cad-checkup-history-unit-tagged-note-and-cleared.png)

## Related

- [Handle a call](handle-a-call.md)
- [Dispatcher notes](dispatcher-notes.md)
- [Self-dispatch](self-dispatch.md)
- [CAD Records — Search unit status and logs](records/unit-status-and-logs.md)
