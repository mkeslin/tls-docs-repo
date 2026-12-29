# Manage locations

![Manage Locations listing facility locations with their type, state, capacity, and group](../.gitbook/assets/jail-manage-locations.png)

Configure housing and movement locations for the Jail Command Center.

## Open Manage Locations

1. Open **Jail Intake** (RMS left rail) at a jail facility agency.
2. Choose **Manage Locations** (requires jail access; edits need appropriate modify rights).

## Add or edit a location

![Edit Facility Location dialog showing the settings for Cell A-1](../.gitbook/assets/jail-edit-location-dialog.png)

1. **Add Location** / **Add Facility Location**, or open **Edit Facility Location**.
2. Set:
   - **Name** (required)
   - **State** (required)
   - **Location Type** (required) — for example holding, intake, cell, court, visitation, offsite (codes are agency-configured)
   - **Group** (optional organizational grouping)
   - **Include in cell checks** — choose from the list whether to inherit the setting, include the location in **CELL CHECK** scope, or exclude it
   - **Capacity** (required)
3. Save.

## Why this matters

| Setting | Effect |
|---------|--------|
| Missing locations | Officers cannot house people; **Unassigned** grows |
| **Include in cell checks** set to exclude | Location omitted from routine cell-check passes |
| Wrong capacity / type | Layout and planning become misleading |

## Tips

- Configure locations in the training tenant before floor training.
- Coordinate naming with how officers speak about pods/cells on the radio.
- Do not delete locations that still have history without an agency archive plan — prefer inactivating when the product allows.

## Related

- [Housing and moves](housing-and-moves.md)
- [Cell checks and observation](observation-and-cell-checks.md)
- [Command Center basics](command-center.md)
