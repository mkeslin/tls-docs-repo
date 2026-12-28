# Duplicates and merge

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

![Masters merge](images/getting-started-modules-rail.png)

Cleaning up duplicate master records.

## Prevent first

Search before you add — **Use Existing** whenever the person, plate, or serial already exists (see [Master records](README.md)). Prevention is cheaper than merge.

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

Users with the appropriate **Master … Merge** claims can merge duplicates from the right-rail master search. If you lack merge rights, report duplicates to your administrator — do not keep using both files.

For large duplicate cleanups, such as after a data conversion, contact Thin Line Software support.

## Tips

- Agree which record is primary before merging (best identifiers, most attachments, correct DOB).
- The merge dialog shows a location category by its name. When a code has no description, it shows the stored code. A difference that is only spaces or letter case is not a conflict.
- After merge, spot-check a few [Records](record-types.md#persons) links and open a recent incident/citation.

## Related

- [Master records](README.md)
- [Record types — Property](record-types.md#property)
- [Support](../../support/README.md)
