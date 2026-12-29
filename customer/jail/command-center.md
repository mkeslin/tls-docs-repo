# Command Center basics

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Jail Command Center](images/jail-command-center.png)

Day-to-day use of the **Jail Command Center** (header **JAIL**).

## Open the board

1. Switch the header to **JAIL**.
2. Select the correct **agency / facility** if prompted.
3. Confirm heartbeat counts look plausible before moving or releasing anyone.

## Main board areas

| Area | Purpose |
|------|---------|
| **Heartbeat** | Click **Active**, **Onsite**, **Offsite**, **Unassigned**, or **Suicide Watch** to filter the board. **Due Now** and **Overdue** are display-only. **Unassigned** appears in the heartbeat only when its count is above 0 |
| Top actions | **Search by name**, **Notification sounds**, **Add Booking**, roster **View PDF** / **Download PDF**, **RMS Records** |
| **Roster** / **Layout** | List vs location-oriented views; **Hide Empty Locations** on Layout |
| Roster sections | **In Booking Process**, **Onsite**, **Offsite** |
| Layout zone | **Unassigned** — people who have not been assigned a location |
| Left panel | **Passes** (Start Pass) and **Medications** (due / upcoming) |
| Location rail | Destinations for moves + **Live Feed** at the bottom |
| Episode drawer | Selected person — flags, alerts, location, meds, Move / Release / Transfer Out |
| In-booking checklist rail | When a booking is in progress, shows person name, booking status, **Open Booking**, and **Custody Timeline** quick actions |

**Transfer Log** is not currently shown on the board in the shipping UI — use search/history paths your agency documents instead.

## Roster vs Layout

| View | Use when |
|------|----------|
| **Roster** | Scan who is in custody; open an episode quickly; **Sort: Name** / **Sort: Location** |
| **Layout** | See occupancy by cell/location for housing; people without a location appear in the **Unassigned** zone |

## In Booking Process

- See draft / in progress / ready bookings
- **Open booking** to finish steps or **Accept into Custody**
- Spot ready work waiting on intake

## Passes and Medications (left panel)

| Panel | Actions |
|-------|---------|
| **Passes** | **Next scheduled**; **Start Pass** → choose **Pass type** (**CELL CHECK** / **SUICIDE CHECK**), **Group**, **Start** — see [Cell checks](observation-and-cell-checks.md) |
| **Medications** | **Upcoming (next 90 minutes)** — see [Flags, alerts, and medication](flags-alerts-medication.md) |

## Filters

Click **Active**, **Onsite**, **Offsite**, **Unassigned**, or **Suicide Watch** in the heartbeat to filter the board. A banner such as **Filtering: Suicide Watch Only** shows the active filter. Use **Clear filters** when you need the full board. **Due Now** and **Overdue** show counts only and do not filter the board.

## Live updates

Moves and tasks from other users refresh the board. If the connection drops, reconnect and re-confirm the roster before release or transfer.

## Related

- [Housing and moves](housing-and-moves.md)
- [Cell checks and observation](observation-and-cell-checks.md)
- [Manage locations](manage-locations.md)
