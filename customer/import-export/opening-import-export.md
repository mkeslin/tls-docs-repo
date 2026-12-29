# Opening Import/Export

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Import/Export](images/import-export-ibrs.png)

1. Open **Import/Export** from the left module rail.
2. Choose the export you are authorized to run.
3. If an item is missing, you lack the claim or module access — ask your administrator ([Admin — Users](../admin/users-roles-claims.md)).

## Who sees what (high level)

| Menu item | Needs |
|-----------|--------|
| **IBRS** | Incident access plus IBRS access. **Cancel** is Thin Line Support only. |
| **Racial Profiling** | Incident or citation access, plus the racial profiling report permission |
| [**DPS Conviction Report**](dps-conviction-report.md) | Court enabled + **Rms.CourtViolation.Report** |
| [**OCA Report**](oca-report.md) | Court enabled + **Rms.CourtViolation.Report** |
| [**State Quarterly Report**](state-quarterly-report.md) | Court enabled + **Rms.CourtViolation.Report** |
| [**Seat Belt Fine Report**](seat-belt-fine-report.md) | Court enabled + **Rms.CourtViolation.Report** |

You may see only a subset of the menu.

Creating, changing, and downloading court statutory reports also requires **Rms.CourtViolation.Modify**. Cancelling a DPS Conviction, OCA, or State Quarterly report is Thin Line Support only. Users with **Rms.CourtViolation.Modify** can Cancel a draft or Void a posted Seat Belt Fine Report. See [Court Statutory Reporting](court-statutory-reporting.md) for an overview.

## Related

- [Data quality checklist](data-quality-checklist.md)
- [IBRS](ibrs.md)
