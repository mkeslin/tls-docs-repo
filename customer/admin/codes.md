# Codes

{% hint style="info" %}
**Codes** requires the **Super Admin** role, which includes the `Admin.Codes.Modify` permission. It is not shown to standard agency administrators.
{% endhint %}

![Codes categories NIBRS, NCIC, and Thin Line, with an empty area on the right before a code type is selected](../.gitbook/assets/admin-codes-categories.png)

Maintain the **code lists** used in dropdowns across Thin Line.

## Open Codes

1. Open **Admin**.
2. Choose **Codes**.

You need Super Admin access.

## Code groups

Code types are organized into three groups. Enter part of a code type name in **Search Code Types** to find a type, or use the **Expand All** and **Collapse All** icons beside the search box to browse the groups.

| Group | Contents |
|-------|----------|
| **NIBRS** | National Incident-Based Reporting System code lists |
| **NCIC** | National Crime Information Center code lists |
| **Thin Line** | Thin Line code lists, such as statuses and payment methods |

The right side of the page stays empty until you select a code type. The selected code type shows a table with **Description**, **Code**, and **Is Active** columns, plus an actions column on the right.

![Codes with Search Code Types filtered to Call and the codes for CALL TYPE CODE displayed](../.gitbook/assets/admin-codes-filtered-list.png)

## Add a code

Before adding a code, review the existing values. Reactivate or edit an existing code rather than creating a near-duplicate.

1. Select the code type and choose **ADD CODE**.
2. In the **Add Code** dialog, enter a **Description**. The **Code** field is read-only; Thin Line generates the value automatically.
3. Check **Is Active**, which is on by default.
4. Choose **SAVE**, or choose **CANCEL** to close the dialog without saving.

![Add Code dialog with Description, a read-only generated Code, and Is Active](../.gitbook/assets/admin-codes-add-dialog.png)

## Edit a code

Existing codes are edited directly in their rows.

1. Choose the **Edit** icon at the right end of the code's row.
2. Change the **Description**, or use the **Is Active** switch to activate or deactivate the code.
3. Choose the **Save** icon in that row to keep your changes, or the **Cancel** icon to discard them.

![Inline editing of an existing code, with Cancel and Save icons in the row](../.gitbook/assets/admin-codes-inline-edit.png)

Use **ALL UPPERCASE** for descriptions, for example `NOT COMPLETED` or `SERVED`. Match your agency's existing wording when migrating from a legacy system, and keep new values uppercase.

Inactive codes typically stop appearing for new work, while historical records keep their stored values.

## Locked types and codes

Some code types and individual codes are locked, often because they are used for state or federal reporting. **ADD CODE** does not appear for a locked type, and a locked code shows a disabled lock icon instead of **Edit**. If a required value is missing, contact Thin Line Support. Do not create a parallel local code with the same meaning.

## Tips

- After adding a code, open a screen that uses the list and confirm the new option appears.
- Decide who approves new codes for Court, Jail, and RMS so lists stay consistent.

## Related

- [Offenses](offenses.md)
- [FAQ — dropdown values](../support/faq.md)
- [Master records](../getting-started/master-records/README.md)
