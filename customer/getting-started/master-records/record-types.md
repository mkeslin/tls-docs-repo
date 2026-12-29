# Record types

![Master Person card for HAMATO, LEONARDO, showing the General section](../../.gitbook/assets/gs-master-person-card-general.png)

The five master record types — **Persons**, **Organizations**, **Vehicles**, **Property**, and **Locations** — and the sections on each card.

To find or add a master record, see [Master records](README.md).

## Sections shared by every type

A master card does not use horizontal tabs. The sections are in a **section dropdown** (for example **General ▾**) at the top left of the card. Open the dropdown and choose a section.

![Master Person card with the section dropdown open: General, Records, Associations, SMTs, Notes, Attachments, and History](../../.gitbook/assets/gs-master-person-section-menu.png)

Every master card uses the same basic sections:

| Section | Contents |
|-----|----------|
| **General** | Identity fields for that type (see each section below) |
| **Records** | Module records linked to this master (incidents, citations, and more) |
| **Associations** | Other master records linked to this one |
| **Notes** | Notes on the master |
| **Attachments** | Files attached to the master |
| **History** | Audit-style changes (when you can access RMS audit) |

## Persons

The shared **Persons** master for people across Thin Line.

1. Right rail → **Persons**.
2. Search or add (see [Master records](README.md)).
3. Open the person card. In addition to the shared sections, persons have:

| Section | Contents |
|-----|----------|
| **General** | Name, DOB/DOD, identifiers (SSN, DL, FBI #, SID, agency IDs), demographics, aliases, phones, emails, unknown-person flags |
| **Associations** | Linked locations, vehicles, property, organizations, other persons |
| **SMTs** | Scars, marks, tattoos, and similar descriptors |
| **Attachments** | Files and avatar photo |

### Attachments and avatar

![Master Person card Attachments section with an image attachment and the Upload Attachment button](../../.gitbook/assets/gs-master-person-attachments.png)

There is no separate “Photos” product name — use **Attachments**. The first or designated attachment can serve as the person’s **avatar** in the UI.

- Select **Upload Attachment** to open **Upload Files**. One upload can total up to **500 MB**. Use **Link existing video** to attach a video that is already stored.
- Depending on the file, an attachment offers **View PDF**, **Download**, **Edit Attachment**, **Print Images**, **Set as Primary Image**, and delete.

### Tags and cues

Person cards may show tags — such as an active **warrant** cue or, when [Criminal Trespass](../../rms/criminal-trespass/README.md) is enabled for your agency, a red **TRESPASSED** badge (hover or open it to see the premises and served date). Treat tags as alerts to investigate — open [Warrants](../../rms/warrants/README.md), [Criminal Trespass](../../rms/criminal-trespass/README.md), or **Records** for detail.

### Tips

- Prefer one master person per real person; merge duplicates instead of maintaining two files — see [Duplicates and merge](duplicates-and-merge.md).
- Update identifiers (DL, DOB) carefully; modules store snapshots that may not auto-refresh — see [Linking records and saved copies](linking-and-snapshots.md).
- Unknown / provisional persons should be upgraded to a full master when identity is confirmed.

## Organizations

The shared **Organizations** master for businesses and other organizations.

1. Right rail → **Organizations**.
2. Search by name / type (and advanced fields as shown).
3. Open the organization card.

| Section | Contents |
|-----|----------|
| **General** | Name, organization type, and related identity fields |
| **Associations** | Linked locations, vehicles, property, persons |

### When to use an organization

Use **Organizations** when the party is a business, agency, or group — not when the party is an individual ([Persons](#persons)). Incident involved parties and similar screens often allow either a person or an organization depending on role.

### Tips

- Search before add — store names vary (“Joe’s Garage” vs “Joes Garage LLC”).
- Associate a [Location](#locations) when the org has a known address.
- Keep attachments for licenses or correspondence on the org master when policy allows.

## Vehicles

The shared **Vehicles** master for plates, VINs, and vehicle identity.

1. Right rail → **Vehicles**.
2. Search by plate, VIN, make/model, and related fields.
3. Open the vehicle card.

| Section | Contents |
|-----|----------|
| **General** | Category, year, make, model, style, colors, VIN, license plate # / state / country |
| **Records** | Module records that used this vehicle |
| **Associations** | Linked persons and organizations |

### Tips

- Always include **plate + state** (and VIN when known) before creating a new vehicle.
- Citations and incidents link vehicle snapshots — fix the live master, then understand module copies may lag until updated — see [Linking records and saved copies](linking-and-snapshots.md).
- Associate the registered owner [Person](#persons) or [Organization](#organizations) when known.

## Property

The shared **Property** master for items — distinct from Evidence room custody workflows.

1. Right rail → **Property**.
2. Search by type, brand, model, serial #, description, and related fields.
3. Open the property card.

| Section | Contents |
|-----|----------|
| **General** | Type, brand, model, serial #, color, description; drug-related fields when applicable |
| **Evidence** | Evidence numbers linked to this master property — see [Evidence](../../rms/evidence/README.md) |
| **Records** | Module records (for example incident property lines) |
| **Associations** | Linked persons and organizations |

### Property master vs Evidence module

| Concept | Meaning |
|---------|---------|
| **Property master** | Shared identity of an item (what it is) |
| **Evidence** | That item taken into agency control with custody history |

Incident **Property** lines and evidence intake both hang off property identity. Search masters before creating duplicates so chain of custody does not split across two property files.

### Tips

- Serial numbers and unique marks are the best search keys.
- You generally **cannot merge** two property masters that share the same incident through evidence — see [Duplicates and merge](duplicates-and-merge.md).
- For booking into the property room, follow [Evidence — From incident property](../../rms/evidence/from-incident-property.md).
- See also [Evidence — Master property and evidence](../../rms/evidence/master-property-and-evidence.md).

## Locations

The shared **Locations** master for addresses and places.

1. Right rail → **Locations**.
2. Search by address, city, type, and related fields.
3. Open the location card.

| Section | Contents |
|-----|----------|
| **General** | Location type, address lines, city, state, ZIP (labels vary by type) |
| **Records** | Module records that used this location |
| **Associations** | Linked persons and organizations |

### Quick Locations

**Quick Locations** (favorites-style menu) helps users jump to frequently used places when that feature is enabled for your role. Prefer Quick Locations for common reporting locations (station, jail, hospital) instead of retyping addresses.

### Tips

- Normalize addresses (street abbreviations, apartment numbers) so searches hit existing masters.
- Incidents, citations, and jail intake often store a **location snapshot** — update the live master when the canonical address changes, then fix module records if required — see [Linking records and saved copies](linking-and-snapshots.md).
- Associate a business [Organization](#organizations) when the location is a storefront.

## Related

- [Master records](README.md)
- [Linking records and saved copies](linking-and-snapshots.md)
- [Duplicates and merge](duplicates-and-merge.md)
