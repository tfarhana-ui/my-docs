# User Guide

This guide explains how to use Product Name day to day: building dashboards, adding widgets, filtering data, sharing your work and setting up alerts. If you haven't set up your account yet, start with [Getting Started](getting-started.md).

**In this guide:**

- [User Guide](#user-guide)
  - [Before you begin](#before-you-begin)
  - [Work with data sources](#work-with-data-sources)
  - [Create a dashboard](#create-a-dashboard)
  - [Add widgets](#add-widgets)
  - [Arrange and edit widgets](#arrange-and-edit-widgets)
  - [Filter your data](#filter-your-data)
    - [Change the date range for the whole dashboard](#change-the-date-range-for-the-whole-dashboard)
    - [Filter a single widget](#filter-a-single-widget)
  - [Share a dashboard](#share-a-dashboard)
  - [Export a dashboard](#export-a-dashboard)
  - [Set up alerts](#set-up-alerts)
  - [Keyboard shortcuts](#keyboard-shortcuts)
  - [Tips for better dashboards](#tips-for-better-dashboards)
  - [Need help?](#need-help)

## Before you begin

Some features depend on your role:

| Task | Viewer | Editor | Admin |
| --- | --- | --- | --- |
| View dashboards | Yes | Yes | Yes |
| Create and edit dashboards and widgets | No | Yes | Yes |
| Share dashboards | No | Yes | Yes |
| Connect data sources | No | No | Yes |

If you can't see a button described in this guide, check your role with your administrator. See [Roles and permissions](admin-guide.md#roles-and-permissions) for the full list.

## Work with data sources

A data source is where Product Name gets its data. Administrators connect sources. As an Editor, you can see which sources are available and when they were last updated.

1. In the sidebar, select **Data sources**.
2. Review the list. Each source shows its **status** and **Last refreshed** time.
3. To update a source right away, click **Refresh now**.

> **Note:** If you need a source that isn't listed, ask an administrator to add it. See [Manage data sources](admin-guide.md#manage-data-sources).

## Create a dashboard

A dashboard is a page that brings several widgets together.

1. In the sidebar, select **Dashboards**, then click **New dashboard**.
2. Enter a clear name, such as "Weekly Sales Overview".
3. Choose **Blank** or select a template.
4. Click **Create**. The empty dashboard opens.

> **Tip:** Name dashboards after the question they answer or the team that uses them, so they're easy to find with search.

To copy an existing dashboard, open its menu (**...**) and select **Duplicate**.

## Add widgets

A widget is a single chart, number or table on a dashboard.

1. Open the dashboard and click **Add widget** in the top bar.
2. Select a widget type from the table below.
3. In the right-hand panel, choose a **data source** and a **metric**.
4. Set the **date range** and add any **filters**.
5. Click **Apply**.

| Widget type | Best used for |
| --- | --- |
| KPI card | A single headline number, such as monthly revenue |
| Line chart | Trends over time |
| Bar chart | Comparing categories, such as sales by region |
| Table | Detailed rows that users can sort and search |

> **Note:** Each widget shows data from one source. To combine data from several sources, add one widget for each.

## Arrange and edit widgets

- **Move:** Drag a widget by its title bar to a new position.
- **Resize:** Drag a corner of the widget.
- **Edit:** Click the widget, then change its settings in the right-hand panel.
- **Duplicate:** Open the widget menu (**...**) and select **Duplicate**.
- **Delete:** Open the widget menu and select **Delete**.

> **Warning:** Deleting a widget removes its settings. You can undo the deletion right away with **Ctrl + Z** (Windows and Linux) or **Cmd + Z** (macOS), but not after you leave the dashboard.

## Filter your data

You can narrow what a dashboard shows in two ways.

### Change the date range for the whole dashboard

1. Click the date range picker in the top bar.
2. Select a preset, such as **Last 30 days**, or choose custom dates.
3. Click **Apply**. Every widget updates.

The dashboard date range overrides individual widget ranges until you click **Reset**.

### Filter a single widget

1. Click the widget.
2. In the right-hand panel, open **Filters** and click **Add filter**.
3. Choose a field, a condition and a value, for example **Region is North**.
4. Click **Apply**.

> **Tip:** If a widget shows "No data" after you add a filter, the filter may be too narrow. Remove it and check again. See [Troubleshooting](troubleshooting.md#dashboard-and-widget-problems).

## Share a dashboard

1. Open the dashboard and click **Share**.
2. Enter a colleague's email address, or click **Copy link**.
3. Choose a role for the person: **Viewer** or **Editor**.
4. Click **Send invite**.

> **Warning:** Links set to **Anyone with the link** can be opened by people outside your workspace. Use this option only for data that isn't sensitive. Administrators can turn it off. See [Configure security settings](admin-guide.md#configure-security-settings).

## Export a dashboard

1. Open the dashboard and wait for all widgets to finish loading.
2. Click **Export** in the top bar.
3. Choose a format:
| Format | Use it for |
| --- | --- |
| PDF | Printing or emailing a snapshot |
| PNG | Pasting an image into a presentation |
| CSV | Opening the underlying data in a spreadsheet |

4. For PDF, turn on **Fit to page** to stop widgets being cut off.
5. Click **Download**.

## Set up alerts

An alert sends a notification when a number crosses a limit you choose.

1. On a KPI card, open the widget menu (**...**) and select **Create alert**.
2. Set the condition, for example "drops below 500".
3. Choose how to be notified: **Email** or **Slack**.
4. Click **Save alert**.

To pause or delete an alert, go to **Settings > Alerts** and use the menu next to it.

> **Note:** An alert can only react to data that has arrived. If the data source isn't refreshing, the alert won't fire. See [Troubleshooting](troubleshooting.md#alert-problems).

## Keyboard shortcuts

| Action | Windows and Linux | macOS |
| --- | --- | --- |
| Open search | Ctrl + K | Cmd + K |
| New dashboard | Ctrl + Shift + N | Cmd + Shift + N |
| Add widget | Ctrl + Shift + W | Cmd + Shift + W |
| Save | Ctrl + S | Cmd + S |
| Undo | Ctrl + Z | Cmd + Z |
| Export | Ctrl + E | Cmd + E |
| Show all shortcuts | ? | ? |

## Tips for better dashboards

- **Start with a question.** Decide what the dashboard should help someone decide, then add only the widgets that answer it.
- **Put the most important numbers at the top.** Use KPI cards first, then charts, then detailed tables.
- **Keep it small.** Aim for [20] widgets or fewer so the dashboard loads quickly.
- **Use clear titles.** "Monthly revenue by region" is better than "Chart 3".
- **Check freshness.** Look at the **Last refreshed** time before you share numbers in a meeting.

## Need help?

- See [Troubleshooting](troubleshooting.md) for common problems.
- Check the [FAQ](faq.md) for quick answers.
- Look up unfamiliar terms in the [Glossary](glossary.md).
- Contact [support@yourcompany.com](mailto:support@yourcompany.com).
