# Admin Guide

This guide is for workspace administrators. It explains how to manage users, roles, data sources, security settings and billing in Product Name.

**In this guide:**

- [Admin Guide](#admin-guide)
  - [Admin responsibilities](#admin-responsibilities)
  - [Manage users](#manage-users)
    - [Invite a user](#invite-a-user)
    - [Change a user's role](#change-a-users-role)
    - [Remove a user](#remove-a-user)
  - [Roles and permissions](#roles-and-permissions)
  - [Manage data sources](#manage-data-sources)
    - [Add a data source](#add-a-data-source)
    - [Change the refresh schedule](#change-the-refresh-schedule)
    - [Remove a data source](#remove-a-data-source)
  - [Manage API keys](#manage-api-keys)
    - [Create a key](#create-a-key)
    - [Revoke a key](#revoke-a-key)
    - [**Best practices**](#best-practices)
  - [Configure security settings](#configure-security-settings)
  - [Review the audit log](#review-the-audit-log)
  - [Manage billing and seats](#manage-billing-and-seats)
  - [Need help?](#need-help)

## Admin responsibilities

As an administrator, you can:

- Invite, remove and change the role of users
- Connect and manage data sources
- Create and revoke API keys
- Enforce security policies for the whole workspace
- Review activity and manage the subscription

> **Note:** Only users with the **Admin** role can see the **Settings** menu described in this guide.

## Manage users

### Invite a user

1. In the sidebar, select **Settings > Members**.
2. Click **Invite members**.
3. Enter one or more email addresses, separated by commas.
4. Select a [role](#roles-and-permissions) for the new members.
5. Click **Send invites**.

Invitations expire after [7] days. To send a new one, open **Settings > Members**, find the user under **Pending** and click **Resend**.

### Change a user's role

1. Go to **Settings > Members**.
2. Find the user and click the role shown next to their name.
3. Select the new role and click **Save**.

### Remove a user

1. Go to **Settings > Members**.
2. Click the menu (**...**) next to the user and select **Remove from workspace**.
3. Confirm the removal.

> **Warning:** Removing a user takes away their access immediately. Content they created stays in the workspace and is transferred to [the workspace owner].

## Roles and permissions

| Permission | Viewer | Editor | Admin |
| --- | --- | --- | --- |
| View dashboards | Yes | Yes | Yes |
| Create and edit dashboards | No | Yes | Yes |
| Connect data sources | No | No | Yes |
| Invite and remove users | No | No | Yes |
| Manage API keys | No | No | Yes |
| Change security settings | No | No | Yes |
| Manage billing | No | No | Yes |

> **Tip:** Give users the lowest role that lets them do their job. You can change a role at any time.

## Manage data sources

### Add a data source

1. Go to **Settings > Data sources** and click **Add source**.
2. Choose a connector: [list your connectors].
3. Enter the connection details or sign in when prompted.
4. Click **Test connection**.
5. Click **Save**.

### Change the refresh schedule

1. Go to **Settings > Data sources**.
2. Select the data source and click **Refresh schedule**.
3. Choose how often data is refreshed: [every 15 minutes, hourly or daily].
4. Click **Save**.

### Remove a data source

1. Go to **Settings > Data sources**.
2. Click the menu (**...**) next to the source and select **Remove**.
3. Confirm the removal.

> **Warning:** Widgets that use this source will show "No data" after it is removed.

## Manage API keys

API keys let other applications connect to Product Name. Treat them like passwords.

### Create a key

1. Go to **Settings > API keys** and click **Create key**.
2. Enter a name that describes its use, such as "Sales report integration".
3. Select a role for the key.
4. Click **Create** and copy the key.

> **Warning:** The key is shown only once. If you lose it, you must create a new one.

### Revoke a key

1. Go to **Settings > API keys**.
2. Click the menu (**...**) next to the key and select **Revoke**.
3. Confirm the action. Applications using the key stop working immediately.

### **Best practices**

- Create one key for each integration.
- Give each key the lowest role it needs.
- Rotate keys every [90] days.
- Never store keys in shared chats or code repositories.

## Configure security settings

Go to **Settings > Security** to manage the following:

| Setting | What it does |
| --- | --- |
| Require two-factor authentication | Forces every member to set up 2FA at next sign-in |
| Single sign-on (SSO) | Lets members sign in with your company identity provider |
| Session timeout | Signs users out after a period of inactivity |
| Allowed email domains | Limits invitations to addresses from approved domains |
| Public link sharing | Allows or blocks links that anyone can open |

> **Tip:** Turning on **Require two-factor authentication** is the single most effective way to protect your workspace.

## Review the audit log

The audit log records who did what, and when. Use it to investigate unusual activity or to support compliance reviews.

1. Go to **Settings > Audit log**.
2. Filter by **user**, **action** or **date range**.
3. Click **Export** to download the results as CSV.

Audit log entries are kept for [12] months.

## Manage billing and seats

1. Go to **Settings > Billing**.
2. Review your current plan, seats used and renewal date.
3. Click **Change plan** to upgrade or downgrade, or **Add seats** to invite more members.
4. Update payment details under **Payment method**.

Invoices are available under **Billing history**.

## Need help?

- See [Troubleshooting](troubleshooting.md) for common problems.
- Read the [API Overview](api-overview.md) before creating keys for an integration.
- Contact [support@yourcompany.com](mailto:support@yourcompany.com) for account or billing issues.
