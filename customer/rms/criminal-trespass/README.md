# Criminal Trespass

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

> **Optional / pilot module:** Criminal Trespass is enabled per agency. If it does not appear in your RMS rail or Dashboard, contact Thin Line Support.

Open **Trespass** from the RMS module rail to search for notices. To create a notice, choose **Add** in the Trespass menu to open **Trespass Add**.

Record, serve, print, and track criminal trespass notices (and, where enabled by the agency, school refusal-of-entry or ejection notices) from desktop RMS or Mobile Trespass.

## Notice lifecycle

- **Served, not issued.** Trespass notices use **Serve**, **Served**, and **Service**.
- **Workflow vs. Status.** **Workflow** tracks the record state (**Draft** or **Served**). **Status** tracks the legal lifecycle (**Pending**, **Active**, **Expired**, **Revoked**, **Superseded**, or **Void**). A draft stays **Pending** until it is served.
- **Serving is final.** Once a notice is served, every field locks except the internal note. Serving also saves point-in-time snapshots of the person, location, and organization. If a detail needs to change, create a replacement notice rather than editing the served record.
- **Void, revoke, and replace.** Open the menu under the **Served** button to:
  - **Void** a notice served in error (requires a reason),
  - **Revoke** an active notice to lift it, or
  - **Create replacement** for an active notice (the new notice supersedes the prior active notice). If a replacement already exists, the menu shows **Open replacement** instead.
- **Expiration.** A notice with no expiration date remains in force until lifted. A notice with an expiration date stays active through the entire expiration date. Agencies can default new notices to no expiration or to one year, and drafts include a **+1 year** quick-set.
- **Trespass type.** Choose the legal basis when creating the notice — **Criminal Trespass** (Texas Penal Code §30.05) or, when separately enabled for your agency, **School Refusal of Entry / Ejection** (Education Code §37.105). The type cannot be changed after creation.

## Person Warned, authority, and service details

A trespass notice has these tabs: **General**, **Narrative**, **Authority**, **Attachments**, and **History**.

- **Person Warned.** Notices identify the recipient as the **Person Warned**.
- **Authority tab.** Record who authorized the notice: the complainant or contact person and their role (owner, tenant, manager, employee/agent, or other). The software records this information; it does not verify legal authority.
- **Service details.** Delivery method (oral, written, or both), language, interpreter, witness, and body camera ID live on the **General** tab and lock when the notice is served.
- **Signatures.** The Person Warned may sign the printed copy — or, on Mobile Trespass, sign on the device (or refuse). Serving a notice does **not** require a signature.

## Notices and prints

When a notice is served, Thin Line renders and stores the official notice PDFs so later reprints return the exact stored document unchanged.

| Print menu | What it includes |
|------------|------------------|
| **4-inch** | The three 4-inch slip copies: **Person Warned**, **Agency**, and **Owner** |
| **Letter** | The **Details report**, followed by the three letter-size copies (**Person Warned**, **Agency**, and **Owner**) |

Key print rules:

- **Owner copy privacy.** The **Owner** copy leaves out the Person Warned's date of birth and address and masks part of the ID number.
- **Service details** print on the **Agency** copy only.
- **Confidential locations** print *"Protected location, contact agency"* on copies that leave the agency.
- **Approved bilingual wording.** Both the 4-inch slip and the letter carry the same approved English and Spanish notice text, confirm that signing only acknowledges receipt (not an admission of guilt), and explain how to request that the notice be lifted.
- **QR code.** The printed QR code opens the record in Thin Line and never contains personal information.

## Where active trespass warnings appear

A notice counts as an active trespass warning only when it is **Served**, **Active**, not expired, and matched to a master person.

- **Person card:** Shows a red **TRESPASSED** badge (counting active served notices plus active trespass person notes). Opening or hovering the badge lists the premises and served date.
- **Search and jail lists:** Person search rows and jail lists show the active trespass count alongside warrant counts.
- **Master Records tabs:** Person, location, and organization **Records** tabs list linked trespass notices with their legal basis and effective status.
- **Trespass search** opens with no status filter applied so you can see all notices or narrow as needed.

## Mobile Trespass

Officers can create, serve, and collect on-device signatures from **Dashboard → Mobile Trespass** (located after Mobile Citations). Access requires the Criminal Trespass **Modify** permission and the agency **Trespass - Mobile** setting.

## Related

- [RMS overview](../README.md)
- [Master records — Persons](../../getting-started/master-records/record-types.md#persons)
- [Mobile citations](../citations/mobile-citations/README.md)
