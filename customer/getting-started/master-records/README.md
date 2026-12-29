# Master records

![Persons icon on the right rail, with the Persons tooltip](../../.gitbook/assets/gs-right-rail-persons.png)

Shared **Persons**, **Organizations**, **Vehicles**, **Property**, and **Locations** used across Thin Line modules, and how to search for them and add new ones without creating duplicates.

## What master records are

Master records are the agency’s shared indexes. Modules (incidents, citations, warrants, jail bookings, and more) **link** to masters instead of inventing a disconnected copy of every person or plate each time.

| Master type | Typical use |
|-------------|-------------|
| [**Persons**](record-types.md#persons) | People on incidents, citations, court cases, bookings, warrants |
| [**Organizations**](record-types.md#organizations) | Businesses and other organizations |
| [**Vehicles**](record-types.md#vehicles) | Vehicles on stops, incidents, and related records |
| [**Property**](record-types.md#property) | Property items (distinct from day-to-day Evidence room custody — see [Evidence](../../rms/evidence/README.md)) |
| [**Locations**](record-types.md#locations) | Addresses and places on calls and reports |

## Where to find them

Icons on the **far-right rail** in the RMS shell open a slide-out for that master type. The rail is usually hidden in live CAD or Jail Command Center modes — switch to **RMS** if you need master search from those boards.

The right rail also includes **TLETS** (under Locations, for agencies and users set up for direct TLETS queries) and **Feedback** (product comments) — see [Support — Feedback](../../support/feedback.md).

## Search for a master record

![Master Person search for HAMATO, with Reset, Add, and Search buttons and result cards](../../.gitbook/assets/gs-master-person-search.png)

1. Click a master type on the right rail (for example **Persons**).
2. A slide-out opens titled for that type.
3. Enter search criteria (basic and advanced fields as shown).
4. Choose **Search** to run the search. Choose **Reset** to clear the criteria.

Results appear as cards. Open a result to view or edit the live master (when you have rights). Choose **Add** to create a new master record.

## Search before you add

When you choose **Add**:

1. The system typically **re-searches** with your criteria.
2. If a likely match exists, a **Please Confirm** prompt asks whether you want to view the existing record.
3. Choose **View Existing** to open the existing record instead of creating a duplicate. When you are picking a master from inside a module, the prompt offers **Use Existing** or **Choose from Existing** instead.
4. Only choose **Add Record** when you are sure no suitable master exists.

![Please Confirm duplicate-match prompt with Add Record and View Existing](../../.gitbook/assets/gs-master-person-duplicate-prompt.png)

The **Please Confirm** prompt has no separate Cancel button. If you are not sure, choose **View Existing** so you do not create a duplicate.

This habit is the single best way to keep people, vehicles, and property clean across Incidents, Citations, Warrants, Jail, and Court.

## Print results

**Print Results** (when available) prints the current search result set for offline review.

## Permissions

| Action | Needs |
|--------|--------|
| See the rail icon / search | Search rights for that master type |
| Add | Modify rights for that master type |
| Merge | Merge rights (separate from ordinary modify) |

If an icon is missing, ask your administrator — see [Support — FAQ](../../support/faq.md).

## Tips

- Enter enough identifying fields (name + DOB, plate + state, serial #) before Add.
- Do not create a new person because the first search was too vague — refine and search again.
- When linking from a module field (lookup mode), the same search-before-add rules apply.

## Topics in this guide

| Topic | When to use it |
|-------|----------------|
| [Record types](record-types.md) | Sections and tips for Persons, Organizations, Vehicles, Property, and Locations |
| [Linking records and saved copies](linking-and-snapshots.md) | Module links vs the live master |
| [Duplicates and merge](duplicates-and-merge.md) | Merge duplicate masters from search |

## Related

- [Navigating Thin Line](../application-shell.md)
- [Evidence — Master property](../../rms/evidence/master-property-and-evidence.md)
