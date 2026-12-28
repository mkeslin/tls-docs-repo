# Linking records and saved copies

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Masters linking](images/getting-started-modules-rail.png)

How modules attach to master records, and why a case sometimes shows older details than the live master.

## Linking from a module

When an incident, citation, warrant, jail booking, or similar screen asks you to pick a person, vehicle, location, or property:

1. The UI opens master search in **lookup / select** mode.
2. You search and choose an existing master (or add one carefully).
3. The module stores a **snapshot** reference (a point-in-time link to that master).

That keeps the case readable even if someone later edits the live master — but it also means the case may show older values until updated.

## Live master vs module copy

| View | Meaning |
|------|---------|
| **Live master** | The shared Persons/Vehicles/… record in the right rail — editable with modify rights |
| **Module record copy** | Data stored on the incident/citation/etc. — may show a notice that you are viewing module-stored data |

If you see a message like *you are viewing data stored on the module record*, use **Master Record** to jump to the live master. Edit the live master when the shared file should change; update the module link/fields when the case copy must change.

### Example

A citation links to a vehicle master with plate **ABC-1234**. Later, the registered owner replaces the plate, and records staff update the live vehicle master to **XYZ-5678**.

- **Before:** The live master and the citation both show **ABC-1234**.
- **After the master is updated:** The live master shows **XYZ-5678**, but the earlier citation can still show **ABC-1234**, because it kept the details saved when the vehicle was linked.

If the citation itself must show the new plate, update the vehicle on that citation as well. Do not create a second vehicle master for the new plate unless it is truly a different vehicle.

## Where masters are used (examples)

| Module | Typical masters |
|--------|-----------------|
| **Incidents** | Persons, organizations, locations, property (→ evidence) |
| **Citations** | Person, vehicle, location |
| **Warrants** | Person |
| **Evidence** | Property |
| **Jail intake** | Person, location |
| **Court** | Person context via citations / violations |

## Tips

- Fix identity errors on the **live master**, then confirm critical cases still show the right data.
- Do not create a second master “just for this case” to avoid snapshot confusion — that creates duplicates.
- Associations on the master (person↔vehicle) help future lookups but do not automatically rewrite every old case.

## Related

- [Master records](README.md)
- [Record types](record-types.md)
- [Duplicates and merge](duplicates-and-merge.md)
