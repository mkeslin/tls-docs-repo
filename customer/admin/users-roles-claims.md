# Users, roles, and claims

![Users, Roles, & Claims, Users tab, listing agency users with their sign-in settings, roles, and direct claims](../.gitbook/assets/admin-users-list.png)

Create and maintain Thin Line accounts, permissions, and officer profiles.

## Open Users

1. Open **Admin**.
2. Choose **Users, Roles, & Claims**.
3. Complete the **step-up** sign-in when asked. Opening **Users, Roles, & Claims** requires you to verify your session again before the page opens.

You need user-administration access.

## Tabs

| Tab | Purpose |
|-----|---------|
| **Users** | Search, add, and maintain accounts |
| **Roles** | Review roles and the claims each role includes |
| **Claims** | Review claims, the roles that include them, and who holds them |

On **Users**, search by username and use **Show only Active** or **Show only Officers** to narrow the list. Turn off **Show only Active** to find inactive accounts. **Print User Audit List** produces a list of users for review.

![Roles tab, listing each role, its note, the claims it includes, and the users who hold it](../.gitbook/assets/admin-roles-tab.png)

![Claims tab, listing each claim, its note, the roles that include it, and a summary count](../.gitbook/assets/admin-claims-tab.png)

## Add a user or officer

1. Choose **Add User/Officer**.
2. Under **Account Information**, associate the user with a master person record and enter the **Username**, **Email**, and **Phone**. Choose **Create User & Continue**.
3. Under **Officer Information**, turn on **Is Officer** if the person is an officer. Enter the **Badge #** and dates, then choose **Add Officer Details & Continue**. For a user who is not an officer, choose **Skip Officer Details & Continue**.
4. Under **Permissions**, assign the roles and claims the person needs, then choose **Save Roles & Claims**.

## Manage permissions

![Manage Permissions dialog, with the user's roles on the left and claims on the right](../.gitbook/assets/admin-manage-permissions.png)

1. Find the user on the **Users** tab.
2. Open the user's details and choose **Manage Permissions**.
3. In **Manage Permissions**, add or remove roles and claims that match their job.
4. Choose **Save**. If the user's menus do not refresh, have them sign out and back in. Choose **Cancel** to close the dialog without saving.

Grant only the permissions the user needs. The **Roles** and **Claims** tabs are for reference.

**Direct LETS / TLETS:** Your agency's Terminal Agency Coordinator (TAC) manages the **TLETS queries** permission. Standard user administrators cannot add or remove it here. See [TAC administration](../tlets/tac-admin.md).

## User actions

Open the **Actions** menu on a user's row. Available actions depend on the user's status and agency.

| Action | What it does |
|--------|--------------|
| **Send Invitation** | Sends an invitation to an active user who has an email address and is configured for sign-in |
| **Change Username/Employee ID...** | Changes the user's username or employee ID |
| **Make Officer** | Creates an officer profile for a user who is not yet an officer; then maintain the profile under [Officers](#officers) |
| **Set Inactive** / **Set Active** | Marks the user inactive or active again |
| **Revoke Access** | Removes the user's ability to sign in, for example if the account may be compromised |
| **Grant Access** | Restores sign-in access for a user who is configured for sign-in |
| **Terminate Account...** | Opens separate actions to revoke access and set the user, and any associated officer and unit, inactive |

## Sign-in settings and password resets

In the user's details, use **Change Sign-In Settings** to update the email address or phone number used for sign-in.

Password resets and account management follow your agency's sign-in configuration. See [Sign in and sign out](../getting-started/logging-in.md). If Thin Line displays a temporary password, save it securely and share it through a secure channel; it cannot be viewed again.

## Officers

![Officers list with name, badge number, started and ended dates, and active status](../.gitbook/assets/admin-officers-list.png)

The **Officers** screen maintains the officer roster used on citations, incidents, and related records. Officers are usually created through **Add User/Officer**. Use **Officers** to keep badge and profile information current without changing login permissions.

1. Open **Admin → Officers**. You need officer-administration access.
2. Find the officer. Turn off **Show Only Active** to include inactive officers.
3. Choose **Edit** to change the **Badge #**, **Started**, or **Ended** date, then choose **Save**. Choose **Cancel** to close the dialog without saving.
4. Choose **Edit Image** and **Upload New Image** to update the officer's photo.
5. To change whether the officer is active, open **More Actions** and choose **Set Active** or **Set Inactive**.

![Edit Officer dialog with Badge #, Started, and Ended](../.gitbook/assets/admin-edit-officer.png)

After updating an officer, check a citation or incident picker to confirm the officer appears correctly.

- Align badge numbers with your agency's paper and mobile device conventions before go-live.
- Set separated officers inactive promptly, and do not reuse badges without a clear agency policy.
- Users who are not officers, such as clerks and records or jail staff, can have accounts without an officer profile.

## Tips

- Keep a short list of who may manage user accounts.
- After go-live, review accounts that still have broad access from training.

## Related

- [Admin](README.md)
- [Citations](../rms/citations/README.md)
- [FAQ](../support/faq.md)
