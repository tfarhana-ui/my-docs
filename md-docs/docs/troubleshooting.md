# Troubleshooting

Use this guide to diagnose and fix common problems in Product Name. Find the area where the problem occurs, then look for the symptom you see.

**In this guide:**

- [Troubleshooting](#troubleshooting)
  - [Try these first](#try-these-first)
  - [Sign-in and account problems](#sign-in-and-account-problems)
  - [Data source problems](#data-source-problems)
  - [Dashboard and widget problems](#dashboard-and-widget-problems)
  - [Sharing and export problems](#sharing-and-export-problems)
  - [Alert problems](#alert-problems)
  - [API problems](#api-problems)
  - [Contact support](#contact-support)

## Try these first

Many problems are fixed by one of these quick checks:

1. **Refresh the page.** Press **Ctrl + R** (Windows and Linux) or **Cmd + R** (macOS).
2. **Check your browser.** Confirm you are using a supported version. See the [system requirements](getting-started.md#system-requirements).
3. **Try a private window.** If the problem disappears, a browser extension or saved data may be the cause.
4. **Check the service status page** at [status.yourcompany.com](https://status.yourcompany.com) for known outages.
5. **Check your role.** Some actions are limited to Editors or Admins. See [Roles and permissions](admin-guide.md#roles-and-permissions).

## Sign-in and account problems

| Symptom | Likely cause | Solution |
| --- | --- | --- |
| "Invalid email or password" | Wrong password, or the account uses single sign-on | Click **Forgot password**. If your company uses SSO, click **Continue with SSO** instead |
| Verification email not received | Email filtered as spam, or the address was mistyped | Check your spam folder and click **Resend**. Add noreply@yourcompany.com to your safe senders |
| Invitation link has expired | Invitations are valid for [7] days | Ask an administrator to resend the invitation |
| Two-factor code is rejected | Your device clock is out of sync | Turn on automatic date and time on your phone, then try the new code |
| Locked out after losing your authenticator app | No second factor available | Sign in with a recovery code. If you have none, ask an administrator to reset your 2FA |

> **Tip:** Administrators can reset a member's two-factor authentication under **Settings > Members**.

## Data source problems

| Symptom | Likely cause | Solution |
| --- | --- | --- |
| "Connection failed" when adding a source | Wrong credentials, or a firewall is blocking Product Name | Re-enter the credentials. Ask your IT team to allow Product Name's IP addresses, listed under **Settings > Data sources** |
| Source worked before but now shows an error | Password changed or access token expired | Open the source and click **Reconnect** |
| Data looks out of date | Refresh schedule is too infrequent, or the last refresh failed | Check **Last refreshed** on the source. Click **Refresh now**, or shorten the [refresh schedule](admin-guide.md#manage-data-sources) |
| A table or column is missing | The source account has no permission to read it | Grant read access to that table in the source system, then refresh |
| CSV upload fails | File is too large, or has inconsistent columns | Keep files under [50 MB] and make sure every row has the same number of columns |

## Dashboard and widget problems

| Symptom | Likely cause | Solution |
| --- | --- | --- |
| Widget shows "No data" | The date range has no records, or filters are too narrow | Widen the date range, clear filters, and check the data source's last refresh time |
| Numbers differ from the source system | Different time zones, or filters applied in one place only | Compare the date range and time zone settings in both systems |
| Dashboard loads slowly | Too many widgets, or a very long date range | Keep dashboards to [20] widgets or fewer, use shorter date ranges, and add filters |
| Widget shows an error icon | The source is disconnected, or the metric was deleted | Hover over the icon for details, then reconnect the source or choose a new metric |
| Changes are not saved | Your session expired, or you have the Viewer role | Sign in again. If the problem continues, ask an administrator to check your role |
| Deleted a dashboard by mistake | n/a | Open **Dashboards > Trash** and click **Restore** within [30] days |

## Sharing and export problems

| Symptom | Likely cause | Solution |
| --- | --- | --- |
| Invited person cannot open the dashboard | Their email domain is not allowed, or the invitation is still pending | Check **Settings > Security > Allowed email domains** and **Settings > Members > Pending** |
| "Anyone with the link" option is missing | Public link sharing is turned off for the workspace | Ask an administrator to change it under **Settings > Security** |
| Exported PDF is cut off | Widgets cross a page boundary | In the export dialog, turn on **Fit to page** |
| Export is empty or incomplete | The dashboard was still loading when you exported | Wait for all widgets to finish loading, then export again |

## Alert problems

| Symptom | Likely cause | Solution |
| --- | --- | --- |
| Alert emails do not arrive | Notifications are off, or emails went to spam | Check **Settings > Notifications** and your spam folder |
| Slack alerts do not arrive | The Slack connection has expired | Reconnect Slack under **Settings > Integrations** |
| Alert fires too often | The threshold is too close to normal values | Edit the alert and adjust the condition or add a minimum time between notifications |
| Alert never fires | The data source is not refreshing | Check the source's last refresh time. An alert can only react to data that has arrived |

## API problems

| Status | Meaning | Solution |
| --- | --- | --- |
| `401` | Missing or invalid API key | Check the key and the `Authorization` header. Create a new key if needed |
| `403` | The key's role does not allow the action | Use a key with a higher role. See [Authentication](api-overview.md#authentication) |
| `404` | The resource does not exist | Check the ID and the version in the URL |
| `429` | Rate limit exceeded | Wait for the number of seconds in the `Retry-After` header, then retry. See [Rate limits](api-overview.md#rate-limits) |
| `500` | A problem on our side | Retry after a short delay. If it continues, contact support |

For the full list of errors, see [Errors](api-overview.md#errors) in the API Overview.

## Contact support

If these steps do not solve the problem, contact [support@yourcompany.com](mailto:support@yourcompany.com). Including the following details helps us resolve your issue faster:

- Your **workspace name** and the **email address** you sign in with
- Your **browser and version**, and your operating system
- A **screenshot** of the problem or error message
- The **steps** you took before the problem appeared
- The **time** it happened, including your time zone

> **Warning:** Never send your password, recovery codes or API keys to support. We will never ask for them.
