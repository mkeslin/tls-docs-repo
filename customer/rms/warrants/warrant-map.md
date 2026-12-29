# Warrant-to-Court Violation Mapping

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

Use **Warrant-to-Court Violation Mapping** to compare law-enforcement warrants with court violations and transfer existing warrants to the court.

This page requires the **Warrant Map** access permission granted to your user account. If you do not see **Warrant Map**, contact Thin Line Support.

## Open Warrant Map

1. Open **Warrants** → **Warrant Map**.
2. Stay on the **Mappings** tab to review matched pairs. You can also view **Unmapped Warrants** and **Unmapped Warrant States (FTA/CPF)**.
3. Optionally filter by **Warrant Number** or **Court Violation Number**, and select **Unmapped warrants only** if needed.
4. Choose **Search** at the top right.
5. Compare the warrant and court violation, including their statuses, before acting. Expand a row to see more detail.

## Individual transfers

Open the row's **Actions** menu. Only actions available for that pair are shown.

| Action | What it does |
|--------|--------------|
| **Transfer to Court** | Associates the law-enforcement warrant with the matched court violation and transfers ownership to the court. |
| **Align open and transfer** | Reopens a closed or cleared law-enforcement warrant to active (**ACT**) to match the court's active warrant state, then associates the records and transfers ownership to the court. |
| **Update and transfer** | Updates the court violation to the **Target warrant state** you select (**FTA WARRANT** or **CPF WARRANT**), then associates and transfers the existing law-enforcement warrant. You can enter an **Event note**. This does not create a new court warrant. |
| **Transfer closed warrant** | Associates a closed law-enforcement warrant with the court violation and transfers ownership to the court while keeping the warrant closed. |
| **Align closed and transfer** | Use when the law-enforcement warrant is closed or cleared but the court violation is still in an active warrant state. Recalls the court warrant, associates the records, and transfers ownership to the court. The law-enforcement warrant stays closed. |

Review the confirmation dialog, then choose the corresponding button to confirm the transfer.

## Bulk transfers

On the **Mappings** tab, bulk buttons appear at the top when there are eligible matches. Each button shows the number of eligible matches.

- **Transfer open matches** transfers active (**ACT**) warrants matched to court violations in **FTA WARRANT** or **CPF WARRANT**.
- **Transfer closed matches** transfers non-active warrants matched to closed court violations with a zero balance.

Neither bulk action changes warrant statuses or court procedural states. Review the matches before confirming.

## Print

Choose the printer icon (**Print grid**) at the top right to print the grid for the current tab and filters. The control is unavailable when there are no records.

Exact eligibility depends on warrant status, agency settings, and your permissions. If an action is disabled or returns unauthorized, stop and escalate — do not create a second warrant to work around ownership.

**Warrant numbers must be unique across agencies.** Transfer and map actions that would create a duplicate warrant number are blocked with a clear error — resolve the collision (or choose a different number) before retrying.

## Related

- [Warrants overview](README.md)
- [Court-owned FTA and CPF](court-owned-fta-cpf.md)
- [Court — FTA, warrants, and bonds](../../court/fta-warrants-bonds.md)
