# TAC administration

Your agency's **Terminal Agency Coordinator (TAC)** manages who can run TLETS queries and which devices are approved. TAC administration is part of Thin Line's generally available (GA) TLETS integration.

Open **Admin → TLETS**. The page appears when direct TLETS queries are on for your agency and you have TAC device and operator rights (the **TLETS terminal agency coordinator (TAC)** role) or Thin Line support access. It has two tabs: **Devices** and **Operators**.

## Operators

Use **Operators** to give each person the **DPS User ID** that your agency sends on a query, and to grant or remove **TLETS queries**.

1. Open **Admin → TLETS → Operators**.
2. Leave **Active users only** on to list active users, or turn it off to include inactive users.
3. Enter the person's **DPS User ID**. Clear the field to remove it.
4. Check **TLETS queries** to allow the person to run queries, or clear it to remove that permission.
5. Select **Save** on that row. A confirmation appears when the operator is saved.

![Operators tab with DPS User IDs and TLETS queries saved](images/tac-operators-dps-user-ids.png)

A direct query cannot run until the signed-in user has a **DPS User ID** stored for the agency and **TLETS queries** is granted. Only the TAC can grant or remove **TLETS queries**. Standard user administrators cannot add or remove it from **Users, Roles & Claims**.

## Devices

Use **Devices** to approve browsers that operators have registered, and to suspend or revoke devices that should no longer query.

The grid shows **Device**, **Assigned To**, **Status**, **Permissions**, and **Activity**. Use the **Status** filter to show **All**, **Pending**, **Active**, **Suspended**, or **Revoked** devices.

![Admin TLETS Devices tab](images/tac-devices-tab.png)

### Approve a pending device

1. Find the pending device. Filter **Status** to **Pending** if the list is long.
2. Review the row, including **Assigned To** and **Activity**.
3. Hover the check mark on the pending row to see **Approve**, then select it.

![Pending device with the Approve action](images/tac-devices-approve-action.png)

4. In **Approve Device**, review the device, the assigned user, and **Permissions: TLETS queries**. The dialog notes that approving grants what is checked in the device row, and that **TLETS queries** is always included.
5. Enter a **Reason (optional)** if you want one, then select **Approve**.

![Approve Device dialog](images/tac-approve-device-dialog.png)

6. The device status changes to **Active**, **TLETS queries** is checked on the row, and a confirmation appears. The operator can then run direct queries from that browser.

![Device approved and active](images/tac-devices-approved-active.png)

### Suspend or revoke

An active device can be suspended or revoked, and a suspended device can be reactivated. A pending device can be approved or revoked. A revoked device has no further actions.

## CAD monitor

Dispatchers who can view LETS queries can open the CAD **TLETS queries** button to see the agency's queries from the **last 24 hours**. That monitor does not approve devices or change operator permissions. TAC changes stay on **Admin → TLETS**.

## Related

- [TLETS overview](README.md)
- [Direct LETS queries](direct-lets-queries.md)
- [TLETS onboarding and agency application](onboarding.md)
- [Users, roles, and claims](../admin/users-roles-claims.md)
