# Duplicates and merge

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Masters merge](images/getting-started-modules-rail.png)

Cleaning up duplicate master records.

## Prevent first

Use [Search and add](search-and-add.md) — **Use Existing** whenever the person, plate, or serial already exists. Prevention is cheaper than merge.

## Merge from master search (day-to-day)

Duplicate cleanup applies to **person, location, organization, property, and vehicle** masters when your claims allow merge for that type.

When you have **merge** rights:

1. Open the master type search (for example Persons).
2. Select **two or more** duplicate candidates (merge toggle / multi-select as shown).
3. Choose **Merge (N)** / **Merge Master Records**.
4. Pick the **primary** record and which field values to keep.
5. Confirm the merge.

Only merge records that are truly the same real-world entity. Wrong merges are hard to untangle.

## Property merge caveat

You generally **cannot merge** two property masters that are tied to the **same incident through evidence**. Resolve evidence/custody first or keep them separate per the product rule.

## Who can merge

| Path | Who |
|------|-----|
| Merge from right-rail Masters search | Users with the appropriate **Master … Merge** claims |
| Bulk / scored duplicate tools inside Thin Line Admin | Thin Line Support only — not an agency Admin menu item |

Agency administrators do **not** rely on **Admin → Master Merge** for day-to-day cleanup. That bulk tool is for Thin Line staff (including **Exact Duplicates** merge and exclusions). On the scored list, a collapsed row shows a name, address, or other label for that cluster, and **Merge** is on the row. **Safe to merge** shows clusters that only fill blank fields, so support does not have to choose between two values. Your path is Masters search → select duplicates → **Merge**.

## Tips

- Agree which record is primary before merging (best identifiers, most attachments, correct DOB).
- The merge dialog shows a location category by its name. When a code has no description, it shows the stored code. A difference that is only spaces or letter case is not a conflict.
- After merge, spot-check a few [Records](persons.md) links and open a recent incident/citation.
- If you lack merge rights, report duplicates to your administrator — do not keep using both files.
- Large conversion cleanup may be coordinated with Thin Line Support during implementation.

## Related

- [Search and add](search-and-add.md)
- [Property](property.md)
- [Admin](../../admin/README.md)
- [Support](../../support/README.md)
