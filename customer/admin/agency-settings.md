# Agency settings

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Agency settings](images/admin-agency.png)

Configure agency identity, notifications, and print headers under **Agency & Module Settings**.

## Open Agency settings

1. Open **Admin**.
2. Choose **Agency & Module Settings**.

Requires the agency-administration claim.

## Tabs

| Tab | What agencies typically change |
|-----|--------------------------------|
| **General** | Agency display name and related identity; court / import options your claim allows, including **Document Court Hours** (required for court agencies), **virtual appearance** join details, **continuance notice hours**, **Show Cause Hearing Text**, and **Pretrial Hearing Text** for court setting notices |
| **Modules** | View which modules are enabled and numbering patterns — **usually view-only**; contact Thin Line Support to change enablement |
| **Notifications & Workflow** | Dashboard / task-board notification preferences |
| **Reports** | Names and addresses that appear on report output |
| **Documents** | Header information for printed documents |

Some fields on **General** are maintained by Thin Line Support only. If a control is disabled, request the change through Support rather than inventing a workaround.

## Typical workflows

### Update report / document headers

1. Open **Reports** or **Documents**.
2. Edit agency name, address, or other header fields shown.
3. Save.
4. Run a sample report or print from a training record to verify layout.

### Default court (code enforcement)

Code enforcement agencies show **Default Court** on **General**. Thin Line full support sets it. New citations from that agency copy that court. Law enforcement agencies still set Default Court on the law enforcement card.

### Fiscal year (court agencies)

On **General**, a court agency sets **Fiscal Year Start Month** (1 through 12). October (10) is the default. Comptroller form 40-138 uses that year. See [Child Safety Seat and Seat Belt Fines](../import-export/seat-belt-fine-report.md).

### Court virtual appearance (court agencies)

On **General**, court agencies can enable standing virtual-appearance details for setting notices (provider label such as ZOOM, join URL, meeting ID, dial-in) and set **continuance notice hours** (default 48). Leave the join URL as entered — it is case-sensitive. Print a setting notice or **Order Setting Pretrial Hearing** from a training case to confirm the block appears only when enabled.

### Document court hours (court agencies)

On **General**, **Document Court Hours** is required for a court agency. Any court notice that prints court hours will not print until this field is set.

### Court issues warrants (court agencies)

On **General**, under **Court Settings**, **Court issues warrants** starts off. Version 6.7.0 turns it off for every court.

Turn it on only for a court that issues failure-to-appear and capias pro fine warrants. While it is on, a citation filed in that court needs the officer's complaint certification and a probable cause statement. While it is off, the officer certifies the citation without a probable cause statement, and the court does not offer new warrants. Warrants already issued can still be recalled, served, cleared, and resolved. The missed show-cause queues stay either way.

**Show Cause Hearing Text** replaces the citation business-hours line on show-cause letters when it is filled in. Clear it to fall back to the citation hours. **Pretrial Hearing Text** is used on a pretrial order when the case has no time; a time on the case prints instead.

### Direct LETS

**Enable Direct LETS Queries** stays off unless Thin Line Support has configured a gateway and ORI for that agency. Agency admins see the switch as read-only. **Admin → TLETS** appears when that switch is on for the environment and for this agency. **Operators** is where each person gets the **DPS user id** this agency sends on a query. Steps for running a query and approving devices are in [Direct LETS queries](../cad/direct-lets-queries.md).

### Adjust notifications

1. Open **Notifications & Workflow**.
2. Enable or disable dashboard / task notifications that match your staffing.
3. Save and confirm with a user who should receive those notices.

### Review modules

1. Open **Modules**.
2. Confirm purchased products appear as expected.
3. If a module is missing or numbering is wrong, open a [support request](../support/support-request.md) — do not expect self-service toggles for every setting.

## Tips

- Keep printed headers aligned with letterhead and court stationery.
- After changing General court/import options, validate with a citation → court path in a training tenant first.
- Multi-agency or record-sharing options, when present, are Thin Line Support territory for most customers.

## Related

- [Opening Admin](opening-admin.md)
- [Implementation](../implementation/README.md)
- [Support](../support/README.md)
