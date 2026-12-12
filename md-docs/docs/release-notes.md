# Release Notes

This page lists what's new, improved and fixed in each version of Product Name. The newest version is at the top.

**Versions on this page:**

- [Version 2.4](#version-24-month-day-year)
- [Version 2.3](#version-23-month-day-year)
- [Version 2.2](#version-22-month-day-year)

> **Tip:** To get notified about new releases, go to **Settings > Notifications** and turn on **Product updates**.

## Version 2.4 ([Month Day, Year])

**Summary:** [One or two sentences describing the main theme of this release.]

### New features

- **Dashboard templates:** Start a new dashboard from a ready-made template instead of a blank page. See [Create a dashboard](user-guide.md#create-a-dashboard).
- **Slack alerts:** Send alert notifications to a Slack channel as well as email. See [Set up alerts](user-guide.md#set-up-alerts).
- **API key roles:** Limit each API key to Viewer, Editor or Admin access. See [Manage API keys](admin-guide.md#manage-api-keys).

### Improvements

- Dashboards with many widgets now load up to [40%] faster.
- The **Export** dialog remembers your last chosen format.
- Error messages in the API now include a machine-readable `code` field.

### Bug fixes

- Fixed an issue where exported PDFs cut off widgets at the page edge.
- Fixed an issue where the global date range did not apply to table widgets.
- Fixed a problem that caused invitation emails to be delayed.

### Deprecations

- **[Feature or endpoint name]** is deprecated and will be removed on [date]. Use [replacement] instead. See the [migration guide](api-overview.md#version-and-change-policy).

### Known issues

- [Describe the issue and any workaround, or write "None" if there are no known issues.]

### Upgrade notes

No action is required. This release is applied automatically to all workspaces.

---

## Version 2.3 ([Month Day, Year])

**Summary:** [One or two sentences describing the main theme of this release.]

### New features

- **Audit log export:** Download audit log results as CSV. See [Review the audit log](admin-guide.md#review-the-audit-log).
- **Allowed email domains:** Limit invitations to approved company domains.

### Improvements

- Search now includes dashboard descriptions as well as names.
- The data source list shows the last refresh time and status.

### Bug fixes

- Fixed an issue where two-factor codes were sometimes rejected on the first attempt.
- Fixed incorrect totals in KPI cards when a filter excluded all rows.

### Known issues

- None.

---

## Version 2.2 ([Month Day, Year])

**Summary:** [One or two sentences describing the main theme of this release.]

### New features

- **Trash for dashboards:** Restore deleted dashboards within [30] days.
- **Rate limit headers:** API responses now include a `Retry-After` header when a limit is exceeded. See [Rate limits](api-overview.md#rate-limits).

### Improvements

- Improved the layout of the Settings menu.

### Bug fixes

- Fixed a problem where the profile menu did not open on smaller screens.

### Known issues

- None.

---

## Need help?

- Questions about a change? See the [FAQ](faq.md) or [User Guide](user-guide.md).
- If a release caused a problem, check [Troubleshooting](troubleshooting.md) or contact [support@yourcompany.com](mailto:support@yourcompany.com).
