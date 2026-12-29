# Codes

{% hint style="info" %}
We're currently updating this guide with refreshed steps and screenshots for version 6.7. Contact Thin Line Software support if you have questions in the meantime.
{% endhint %}

{% hint style="info" %}
**Codes** requires **Super Admin** access. It is not shown to standard agency administrators.
{% endhint %}

![Codes](images/admin-codes.png)

Maintain the **code lists** used in dropdowns across Thin Line.

## Open Codes

1. Open **Admin**.
2. Choose **Codes**.

You need Super Admin access.

## Code groups

Code types are organized into three groups. Use **Search Code Types** to find a type, or **Expand All** and **Collapse All** to browse the tree.

| Group | Contents |
|-------|----------|
| **NIBRS** | National Incident-Based Reporting System code lists |
| **NCIC** | National Crime Information Center code lists |
| **Thin Line** | Thin Line code lists, such as statuses and payment methods |

## Add or edit a code

1. Select a code type to see its codes.
2. Search the existing values before adding a new one. Reactivate or edit an existing code rather than creating a near-duplicate.
3. To add a code, choose **Add Code**. Enter a **Description** and set **Is Active**. Thin Line assigns the **Code** automatically.
4. To edit a code, choose **Edit** on its row and change the description or active status.
5. Choose **Save**.

Use **ALL UPPERCASE** for descriptions, for example `NOT COMPLETED` or `SERVED`. Match your agency's existing wording when migrating from a legacy system, and keep new values uppercase.

Inactive codes typically stop appearing for new work, while historical records keep their stored values.

## Locked types and codes

Some code types and individual codes are locked, often because they are used for state or federal reporting. **Add Code** does not appear for a locked type, and a locked code shows a lock icon instead of **Edit**. If a required value is missing, contact Thin Line Support. Do not create a parallel local code with the same meaning.

## Tips

- After adding a code, open a screen that uses the list and confirm the new option appears.
- Decide who approves new codes for Court, Jail, and RMS so lists stay consistent.

## Related

- [Offenses](offenses.md)
- [FAQ — dropdown values](../support/faq.md)
- [Master records](../getting-started/master-records/README.md)
