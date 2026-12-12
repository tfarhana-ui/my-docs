# API Overview

The Product Name API lets other systems read from and write to Product Name programmatically. Use it to automate reporting, keep data up to date, and show Product Name content inside your own tools.

**In this guide:**

- [API Overview](#api-overview)
  - [What the API covers](#what-the-api-covers)
  - [Base URL and versioning](#base-url-and-versioning)
  - [Authentication](#authentication)
  - [Make your first request](#make-your-first-request)
  - [Common endpoints](#common-endpoints)
  - [Errors](#errors)
  - [Rate limits](#rate-limits)
  - [Security best practices](#security-best-practices)
  - [Version and change policy](#version-and-change-policy)
  - [Need help?](#need-help)

## What the API covers

The API is organized into four resource groups. Each matches something users already see in the web application.

| Resource | Represents | What you can do |
| --- | --- | --- |
| Data sources | Systems Product Name reads from | Create, list, refresh and remove |
| Dashboards | Pages that combine multiple widgets | Create, copy, share, export and archive |
| Widgets | Individual charts, numbers and tables | Add, configure and reorder |
| Alerts | Rules that notify people when a metric crosses a limit | Create, pause and delete |

> **Note:** Anything you can do in the web application with a role you hold, you can also do through the API with a key of the same role.

## Base URL and versioning

All requests use the following base URL:

```text
https://api.[yourcompany].com/v2
```

The version number (`v2`) is part of the URL. See [Version and change policy](#version-and-change-policy) for how versions are retired.

## Authentication

Every request must include an API key in the `Authorization` header:

```text
Authorization: Bearer YOUR_API_KEY
```

Administrators create keys under **Settings > API keys**. For step-by-step instructions, see the [Admin Guide](admin-guide.md#manage-api-keys).

Each key has a role that limits what it can do:

| Role | Can do |
| --- | --- |
| Viewer | Read dashboards, widgets and data sources |
| Editor | Everything a Viewer can do, plus create and edit dashboards and widgets |
| Admin | Everything an Editor can do, plus manage data sources, alerts and members |

> **Warning:** Treat API keys like passwords. Never put them in front-end code, public repositories or shared chats.

## Make your first request

This example lists the dashboards in your workspace.

1. Create an API key with the **Viewer** role.
2. Run the following command, replacing `YOUR_API_KEY` with your key:

```bash
curl https://api.[yourcompany].com/v2/dashboards \
  -H "Authorization: Bearer YOUR_API_KEY"
```

3. You should receive a response similar to this:

```json
{
  "data": [
    {
      "id": "dash_1a2b3c",
      "name": "Weekly Sales Overview",
      "created_at": "2026-11-02T09:15:00Z"
    }
  ],
  "next_page": null
}
```

A `200` status code and a `data` list confirm that your key works.

## Common endpoints

| Operation | Method and path | Minimum role |
| --- | --- | --- |
| List dashboards | `GET /dashboards` | Viewer |
| Create a dashboard | `POST /dashboards` | Editor |
| Export a dashboard | `GET /dashboards/{id}/export` | Viewer |
| List data sources | `GET /sources` | Viewer |
| Refresh a data source | `POST /sources/{id}/refresh` | Admin |
| Create an alert | `POST /alerts` | Admin |

For parameters, request bodies and full response examples, see the [API reference](https://developers.yourcompany.com).

## Errors

The API uses standard HTTP status codes. Error responses include a message that explains what went wrong:

```json
{
  "error": {
    "code": "invalid_api_key",
    "message": "The API key provided is not valid."
  }
}
```

| Status | Meaning | What to do |
| --- | --- | --- |
| `400` | The request is malformed or missing a required field | Check the request body and parameters |
| `401` | The API key is missing or invalid | Confirm the key and the `Authorization` header |
| `403` | The key's role does not allow this action | Use a key with a higher role |
| `404` | The resource does not exist | Check the ID in the path |
| `429` | Too many requests | Wait, then retry (see [Rate limits](#rate-limits)) |
| `500` | A problem on our side | Retry after a short delay, then contact support |

## Rate limits

| Limit | Standard plan | Enterprise plan |
| --- | --- | --- |
| Requests per minute | [60] | [600] |
| Requests per day | [20,000] | [500,000] |

When you exceed a limit, the API returns a `429` response with a `Retry-After` header that says how many seconds to wait. Build your integration to pause and retry instead of sending requests in a loop.

> **Tip:** If you expect heavy usage, contact your account manager before launch to discuss higher limits.

## Security best practices

- Create **one key per integration**, so you can revoke one without affecting others.
- Give each key the **lowest role** it needs.
- **Rotate keys** every [90] days.
- Store keys in a secrets manager or environment variable, never in source code.
- Review the [audit log](admin-guide.md#review-the-audit-log) regularly to check how keys are being used.

All traffic is encrypted in transit, and stored data is encrypted at rest.

## Version and change policy

The current version is **v2**. When a new version is released:

1. The previous version stays available for at least [12] months.
2. Customers are notified by email at least [90] days before a version is retired.
3. A migration guide is published with the new version.

Changes that don't break existing integrations, such as new endpoints or new optional fields, can be added to the current version without notice. Announcements appear in the [release notes](release-notes.md).

## Need help?

- Check [Troubleshooting](troubleshooting.md) for common problems.
- See the [FAQ](faq.md) for quick answers.
- Contact [support@yourcompany.com](mailto:support@yourcompany.com) and include the request you sent and the error message you received. Never include your API key.
