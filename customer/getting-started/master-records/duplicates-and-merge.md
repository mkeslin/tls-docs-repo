# Duplicates and merge

![Merge icon on a Master Person result card, with the Merge tooltip](../../.gitbook/assets/gs-master-person-merge-toggle.png)

Cleaning up duplicate master records.

## Prevent first

Search before you add — choose **View Existing** (or **Use Existing** when picking a master from a module) whenever the person, plate, or serial already exists (see [Master records](README.md)). Prevention is cheaper than merge.

## Merge from master search (day-to-day)

Duplicate cleanup applies to **person, location, organization, property, and vehicle** masters when you have merge rights for that type.

When you have **merge** rights:

1. Open the master type search (for example Persons) and search for the duplicates.
2. Select the **Merge** icon on each duplicate candidate — select **two or more**.
3. Choose **Merge (N)**, where N is the number of records you selected. The **Merge Master Records** dialog opens.
4. Choose **Set as Primary Record** on the record to keep, and choose which field values go into the **Merged Record**.
5. Select **Apply Merge**. Select **Close** to leave without merging.

![Two Master Person records selected, with the Merge (2) button](../../.gitbook/assets/gs-master-person-merge-selected.png)

![Merge Master Records dialog with Record 1, Record 2, the Merged Record column, Set as Primary Record, Close, and Apply Merge](../../.gitbook/assets/gs-merge-master-records-dialog.png)

Only merge records that are truly the same real-world entity. Wrong merges are hard to untangle.

## Property merge caveat

You generally **cannot merge** two property masters that are tied to the **same incident through evidence**. Resolve evidence/custody first or keep them separate per the product rule.

## Who can merge

Users with merge rights for a master type can merge duplicates of that type from the right-rail master search. If you lack merge rights, report duplicates to your administrator — do not keep using both files.

For large duplicate cleanups, such as after a data conversion, contact Thin Line Software support.

## Tips

- Agree which record is primary before merging (best identifiers, most attachments, correct DOB).
- The merge dialog shows a location category by its name. When a code has no description, it shows the stored code. A difference that is only spaces or letter case is not a conflict.
- After merge, spot-check a few [Records](record-types.md#persons) links and open a recent incident/citation.

## Related

- [Master records](README.md)
- [Record types — Property](record-types.md#property)
- [Support](../../support/README.md)
