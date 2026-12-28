---
title: "Dashboard Overview"
sidebar_position: 8
---

# Dashboard Overview

Ultimate Multisite has a dedicated **Dashboard** under the Ultimate Multisite menu, and also adds widgets to the Network Dashboard. This article covers what you'll see in both places.

## The Network Dashboard

Ultimate Multisite injects useful widgets into the network-level dashboard found at **My Sites → Network Admin → Dashboard**.

![Network Dashboard with Ultimate Multisite widgets](/img/admin/network-dashboard-full.png)

Here's what each widget provides:

**First Steps:** Appears on a fresh installation and reminds you to complete setup tasks like configuring a payment method and creating a test account.

![First Steps widget](/img/admin/network-dashboard-first-steps.png)

**Summary:** Reports the number of signups and revenue for the day. The MRR (Monthly Recurring Revenue) indicates a projected total across customers with revenue-generating memberships.

![Summary widget](/img/admin/network-dashboard-summary.png)

**Activity Stream:** Reports on events across Ultimate Multisite — signups, cancellations, site creations, deletions, and other activities.

![Activity Stream widget](/img/admin/network-dashboard-activity-stream.png)

**Right Now:** Displays a short summary of users and sites in the network with shortcuts to create new sites or users.

![Right Now widget](/img/admin/network-dashboard-right-now.png)

**News & Discussions:** Fetches and displays the latest Ultimate Multisite news including updates, critical bugs, and security fixes.

![News widget](/img/admin/network-dashboard-news.png)

## The Ultimate Multisite Dashboard

While the network dashboard presents holistic information about the network, the Ultimate Multisite dashboard (at the top-level of the Ultimate Multisite menu) presents information about the service.

![Ultimate Multisite Dashboard](/img/admin/um-dashboard-top.png)

**Monthly Recurring Revenue Growth:** Displays a monthly breakdown of revenue over a 12-month calendar period. New revenue is shown in blue while cancellations appear in red.

![MRR Growth chart](/img/admin/um-dashboard-mrr.png)

**Date-range Support:** Filter dashboard data by time period to focus on the information you need. The date range controls what's displayed in the widgets below.

![Date range and dashboard stats](/img/admin/um-dashboard-date-range.png)

The dashboard widgets include:

- **Revenue** — Total revenue for the period with MRR and per-product breakdowns
- **New Memberships** — How many new memberships were created in the selected period
- **Signups by Countries** — Geographic breakdown of signups
- **Signups by Forms** — How many customers signed up via each checkout form vs. added by admins
- **Most Visited Sites** — The most visited sites on your network (requires enabling visit counting at **Ultimate Multisite → Settings → Sites → Enable Visits Limitation and Counting**)

![Dashboard statistics](/img/admin/um-dashboard-stats.png)

## Error Notices

When Ultimate Multisite logs an error, an admin notice shows the latest error from the last 24 hours and links to the log viewer (**Ultimate Multisite → Activity Logs**). Open the link to read the full entry and the messages around it, and use them to troubleshoot problems such as failed host integrations. This is an admin notice, not a dashboard widget.
