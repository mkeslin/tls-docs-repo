# Criminal trespass decisions

**Document type:** Reference
**Audience:** Internal — support, implementation, sales, product
**Last audited:** 2026-12-19, against `release/6.7.0`

Big-picture summary of the criminal trespass decisions. Source: `ThinLine.API/ThinLine.Business.Objects/LawEnforcement/CriminalTrespasses/DECISIONS.md` in the product repo, plus the migration tools decision notes. The module is still a soft-launch (pilot) module; see [Enable soft-launch RMS module](../../sops/operate/enable-soft-launch-rms-module.md).

## Lifecycle

- **A notice is served, not issued.** Users see Serve, Served, and Service.
- **Workflow and status are separate.** Workflow is the record state: Draft or Served. Status is the legal lifecycle: Pending, Active, Expired, Revoked, Superseded, or Void. A draft is Pending until it is served.
- **Serving is final.** After a notice is served, every field locks except the internal note. A change means a new notice.
- **Void, revoke, and replacement.** Void is for a notice served in error and needs a reason. Revoke ends a notice. A replacement supersedes the active notice it replaces. These actions sit in the menu under the Served button.
- **Expiration.** A notice with no expiration stays in force until it is lifted. A warning lasts through the whole expiration date. An agency can default new notices to no expiration or to one year, and a "+1 year" quick-set is available on drafts.
- **Active warning.** A notice counts as an active trespass only when it is served, Active, not expired, and matched to a person. This is worked out when records are read, not stored.
- **Trespass type.** The legal basis is criminal trespass (Penal Code §30.05) or school refusal of entry or ejection (Education Code §37.105). The type is fixed after the notice is created. School notices need a separate agency opt-in.

## People, authority, and service details

- **"Person Warned"** replaces "Subject" in everything users see.
- **Authority.** The Authority tab records who authorized the notice: the complainant or contact person and their role (owner, tenant, manager, employee or agent, other). The system records this; it does not verify it.
- **Service details** (delivery method, language, interpreter, witness, body camera ID) are on the General tab and lock when the notice is served. Delivery is oral, written, or both.
- **Signature.** The person signs the printed copy. Serving does not require a signature. On mobile, the person can sign on the device, using the same signing gesture as a mobile citation, or refuse.
- **Serving** saves copies of the person, location, and organization as they were at that time, the same way issuing a citation does.

## Notices and prints

- **Copies.** Each notice prints as a Person Warned copy, an Agency copy, or an Owner copy. The owner copy leaves out the person's date of birth and address and shows only part of the ID number. Service details print on the agency copy only.
- **Confidential locations** print "Protected location, contact agency" on copies that leave the agency.
- **Stored at serve.** The server renders and stores the official notices when the notice is served. After that, printing a notice returns the stored file unchanged. Notice prints are not logged; the details report is.
- **Two print menus.** The 4-inch menu lists the three 4-inch copies. The letter menu lists the details report, then the three letter copies.
- **Approved wording.** The 4-inch slip and the letter carry the same approved notice text in the same order, with a Spanish notice. The acknowledgment says signing only confirms receipt and is not an admission of guilt. How to ask that the notice be lifted prints under the term.
- **QR code** opens the record in the app and never carries personal information.
- **Converted notices** print "Reconstructed from legacy data" and never name the old vendor.

## Where trespass shows up

- The person's red **TRESPASSED** badge counts active served notices plus active CRIMINAL TRESPASS or TRESPASSED person notes. The popup names the premises and the served date. Search rows and jail lists show the active trespass count, like the warrant count.
- Trespass rows in the person, location, and organization records lists show the legal basis and effective status.
- Trespass search opens with no status filter.

## Mobile

- The main dashboard has a **Mobile Trespass** tab after Mobile Citations. It needs the trespass Modify permission and the Trespass - Mobile setting.

## Conversion

- Converted notices come in as served and Active. A notice whose expiration has passed reads as expired from its date. Notices with no matched person stay served and never raise a person hit.

## Related

- [Product decisions overview](README.md)
- [BL-014 Criminal trespass](../../backlog/plans/BL-014-criminal-trespass.md)
- [Enable soft-launch RMS module](../../sops/operate/enable-soft-launch-rms-module.md)
