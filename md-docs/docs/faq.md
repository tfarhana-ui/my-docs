# Frequently Asked Questions

Quick answers to common questions about Product Name. If you can't find what you need, check the [User Guide](user-guide.md) or [Troubleshooting](troubleshooting.md).

**In this guide:**

- [Account and sign-in](#account-and-sign-in)
- [Data and refresh](#data-and-refresh)
- [Dashboards and widgets](#dashboards-and-widgets)
- [Sharing and permissions](#sharing-and-permissions)
- [API and integrations](#api-and-integrations)
- [Plans and billing](#plans-and-billing)
- [Security and privacy](#security-and-privacy)

## Account and sign-in

### Do I need to install anything?

No. Product Name runs in your web browser. See the [system requirements](getting-started.md#system-requirements) for supported browsers.

### Is there a mobile app?

Product Name works in mobile browsers, and dashboards resize to fit smaller screens. Building and editing is easier on a laptop or desktop. [A native mobile app is not currently available.]

### I forgot my password. What should I do?

On the sign-in page, click **Forgot password** and follow the instructions in the email. If your company uses single sign-on, click **Continue with SSO** instead.

### How do I turn on two-factor authentication?

Click your profile picture, select **Security**, and turn on **Two-factor authentication**. See [Sign in and secure your account](getting-started.md#step-2-sign-in-and-secure-your-account) for the full steps.

## Data and refresh

### Which data sources can I connect?

[List your connectors, such as Google Analytics, PostgreSQL, CSV upload and REST API.] An administrator can add a source under **Settings > Data sources**. See [Manage data sources](admin-guide.md#manage-data-sources).

### How often is my data refreshed?

Every [hour] by default. Administrators can change the schedule for each source. To update a source immediately, click **Refresh now**.

### Does Product Name store a copy of my data?

[Describe what is stored and for how long. For example: "Product Name stores a copy of the data it imports so dashboards load quickly. You can remove a data source at any time to stop further imports."]

## Dashboards and widgets

### How many widgets can a dashboard have?

We recommend no more than [20] widgets per dashboard for best performance.

### How do I change the date range for all widgets at once?

Use the date range picker in the top bar. It applies to every widget until you reset it.

### Can I recover a deleted dashboard?

Yes. Open **Dashboards > Trash** and click **Restore**. Deleted dashboards are kept for [30] days.

### Can I copy a dashboard?

Yes. Open the dashboard menu and select **Duplicate**. The copy includes all widgets and settings.

## Sharing and permissions

### What is the difference between Viewer, Editor and Admin?

Viewers can only look at dashboards, Editors can also create and change them, and Admins can manage users, data sources and security settings. See the full [roles and permissions](admin-guide.md#roles-and-permissions) table.

### Can I share a dashboard with someone outside my company?

Yes, if an administrator allows public link sharing. Anyone who has the link can open the dashboard, so only use this for data that isn't sensitive. See [Configure security settings](admin-guide.md#configure-security-settings).

### How many people can I invite?

It depends on your plan. Administrators can see the number of available seats under **Settings > Billing**.

## API and integrations

### Do I need to be a developer to use the API?

Using the API requires some programming knowledge. If you are a manager or stakeholder, read the [API Overview](api-overview.md) to understand what it can do, and ask your development team to build the integration.

### Where do I get an API key?

Administrators create keys under **Settings > API keys**. See [Manage API keys](admin-guide.md#manage-api-keys).

### Is there a limit on API requests?

Yes. Limits depend on your plan. See [Rate limits](api-overview.md#rate-limits).

### Will updates to the API break my integration?

Existing versions are not changed in ways that break integrations. A retired version stays available for at least [12] months after the announcement. See the [version and change policy](api-overview.md#version-and-change-policy).

## Plans and billing

### How do I change my plan or add seats?

Administrators can do this under **Settings > Billing**. See [Manage billing and seats](admin-guide.md#manage-billing-and-seats).

### Where can I find my invoices?

Go to **Settings > Billing > Billing history**.

### Is there a free trial?

[Describe your trial offer, or remove this question if you don't have one.]

## Security and privacy

### Is my data encrypted?

Yes. Data is encrypted in transit and at rest.

### Who can see what I do in the workspace?

Administrators can review activity in the audit log, which records who did what and when. See [Review the audit log](admin-guide.md#review-the-audit-log).

### Where can I read your privacy policy?

[Add a link to your privacy policy and security documentation here.]

## Didn't find your answer?

- Search this site using the search box.
- Browse the [Release Notes](release-notes.md) to see recent changes.
- Contact [support@yourcompany.com](mailto:support@yourcompany.com).
