# Arrests and affidavit

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Arrest Search](images/rms-incident-arrest-search.png)

Arrest information, Arrest Search, and suspect arrest affidavits.

## Arrest information (arrestee)

On an involved person with an **Arrestee** (or equivalent arrest) role, complete arrest fields such as:

| Field | Meaning |
|-------|---------|
| **Arrested on** | Date/time of arrest |
| **Arresting officer** | Officer who made the arrest |
| **Arrest type** | Agency arrest type code |
| **Cleared by** | Clearance / arrest clearance context when shown |

Exact labels follow your agency codes. Incomplete arrest data often fails IBRS or supervisory review.

## Racial profiling for traffic-related arrests

Starting with version 6.6.7, an arrestee in a traffic-related incident on or after January 1, 2027 (in your agency's time zone) uses the Texas 2027 racial profiling rules. Complete the arrestee's racial profiling section and answer **Was the arrestee the driver?** If the stop was already recorded, select **RP already recorded on another citation/arrest from this stop**.

See [Texas 2027 racial profiling rules](../citations/racial-profiling.md#texas-2027-racial-profiling-rules) for the required driver details and available choices.

## Arrest Search

Use **Incidents → Arrest Search** to find arrests across incidents — see [Search incidents](search.md).

## Arrest affidavit (suspect)

On a **Suspect** role, authorized users can enter **Arrest Affidavit** / PC narrative text and use **Print Arrest Affidavit** when configured.

- Affidavit content should match your agency’s legal and supervisory standards.
- Print from the suspect / affidavit UI after the text is complete.
- Legacy help may say “PC Affidavit” on older person tabs — current UI uses **Involved** with affidavit on the **Suspect** context.

## Booked in Jail

Suspect / arrest contexts may include **Booked in Jail** (or similar) to reflect jail booking. For full jail intake, see [Jail](../../jail/README.md); the incident flag does not replace Jail Intake booking steps.

Walk the full handoff (PD vs facility agency): [Arrest to jail booking](../../getting-started/journeys/arrest-to-jail-booking.md).

## Tips

- Coordinate affidavit prints with your magistrate / prosecutor process.
- If Arrest Search is missing, you may have a DA read-only or limited role — ask your administrator.
- Changing arrest data after approval may require a new supplement — see [Workflow, versions, and approval](workflow-versions-and-approval.md).

## Related

- [Arrest to jail booking](../../getting-started/journeys/arrest-to-jail-booking.md)
- [Involved persons](involved-persons.md)
- [Related records](related-records.md)
