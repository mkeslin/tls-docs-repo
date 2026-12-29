# Custody episode charges and property

After **Accept into Custody**, a **custody episode** ties together bookings, charges, property, and other intake work. This page covers episode-level **Charges** and property patterns that extend booking intake.

## Open a custody episode

Use **Jail Intake** → **Custody Search** to open the episode. The episode tabs are **General**, **Custody**, **Charges**, **Property**, **Mental Health**, **Medical**, **Classification**, **Timeline**, **Attachments**, and **History**. The **History** tab requires audit access.

## Charges tab

The **Charges** tab displays each charge on the episode as a separate card, showing its type, description, statute, and level.

![Custody episode Charges tab showing offense and warrant cards and Add Charge / Hold](../.gitbook/assets/jail-episode-charges.png)

| Action | When it appears |
|--------|-----------------|
| **Add Charge / Hold** | When you may correct charges and the related booking is in an **accepted** status |
| **Add Offense** | Same conditions — opens offense search to add a statutory offense |
| Click a charge card | When you may correct charges and the related booking is accepted — opens the **Correct Charge** dialog |

Toolbar actions use the same permission and booking-status rules: add and correct are not offered until the booking is accepted and your role allows episode edits.

### Correct an episode after acceptance

After **Accept into Custody**, a user with **Jail Intake — Approve** rights can:

- On the **Charges** tab, click a charge card to open the **Correct Charge** dialog, make the changes, and choose **Save Correction**.
- On the other episode tabs, choose **Make Correction** to correct the information.

### Booking step vs episode tab

On the booking **Charges** step during intake, **Add Charge / Hold** is the primary button; open the split menu (**More add options**) for **Add Offense**.

## Property bags and seal status

![Custody episode Property tab showing two sealed containers and Property Receipt](../.gitbook/assets/jail-episode-property.png)

On the **Property** step (booking or episode property viewer):

| Task | Behavior |
|------|----------|
| **Add Container** | Create a property bag and add items |
| **Seal** | Unsealed bags show a seal action; optional seal number in the dialog |
| **Open** | Sealed bags show an open action to make the bag editable again |
| Seal status | Icons reflect sealed vs unsealed; you cannot edit bag contents while sealed |

After acceptance, the episode **Property** tab includes **Property Receipt**, which opens a read-only view of the staff and witness information, the person's acknowledgment, and property notes.

Clearing optional fields (seal number, storage location, item details, and similar) saves as empty and removes the stored value.

Currency fields such as **Bond Amount**, **Cash amount**, and **Estimated value** accept two decimal places.

## Reports and refresh

Charge and property toolbars include refresh controls and step reports where your agency prints intake PDFs. Long steps keep the step toolbar visible while you scroll.

## Related

- [Complete intake steps](intake-steps.md)
- [Start a booking](start-a-booking.md)
- [Accept into Custody](accept-into-custody.md)
