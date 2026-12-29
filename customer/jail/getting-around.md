# Getting around

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Jail intake search](images/jail-intake-search.png)

How to navigate **Jail Intake** and the **Jail Command Center**.

## Two places to work

| Where | How to open | Typical use |
|-------|-------------|-------------|
| **Jail Command Center** | Header product mode **JAIL** | Live floor ops: roster, moves, passes, release |
| **Jail Intake** | Left-rail **Jail Intake** (in RMS) | **Custody Search**, Booking Add, Pass History, Medication Log, Manage Locations |

Many agencies start a booking from the Command Center (**Add Booking**), finish steps in Intake, then return to the board after **Accept into Custody**.

From the Command Center, **RMS Records** jumps to **Custody Search** when you need history without leaving the jail context for long.

## Jail Intake menu (facility agencies)

| Destination | Purpose |
|-------------|---------|
| **Custody Search** | Find bookings and custody episodes using **Custody Number**, **Status**, **Person Name (last first)**, and **Started Date**. Grid columns: Custody #, Person Name, DOB, Status, Booked, Released |
| **Booking Add** | Create a booking (wizard). **Scan Driver License** reads the card the same way a mobile citation does: the version comes from the issuer number, and race or the commercial-driver flag follows the card year. |
| **Pass History** | Search completed observation / cell-check passes |
| **Medication Log** | Search medication administration history |
| **Manage Locations** | Housing and movement locations — [Manage locations](manage-locations.md) |

**Visitor Log** is currently off and does not appear in the menu. **Dashboard**, **Booking Health**, and **JLM Settings** are support-only.

Partner / arresting-agency users may only see **Custody Search** and Booking Add (no Accept, no floor tools).

## Permissions

| Capability | Typical meaning |
|------------|-----------------|
| **Jail Intake — Access** | Command Center, search, locations, medication log |
| **Jail Intake — Modify** | Booking Add, complete steps, **Release**, related edits |
| **Jail Intake — Approve** | Add/edit episode medications (and related approve paths) |
| **Jail Observation — Access** | Pass History |
| **Jail Observation — Modify** | **Start Pass** / run Pass Runner |

**Accept into Custody** appears only when the app agency is a **jail facility** type — not a typical PD-only agency.

## Tips

- Keep the **same agency / facility** selected in the header when moving between Intake and **JAIL** mode.
- Use **Custody Search** for history; use the Command Center for “who is here right now.”
- If the board is empty, confirm agency selection before assuming there are no inmates.

## Related

- [Start a booking](start-a-booking.md)
- [Command Center basics](command-center.md)
- [Role: Jail intake](../training/roles/jail-intake.md) · [Role: Jail floor](../training/roles/jail-floor.md)
