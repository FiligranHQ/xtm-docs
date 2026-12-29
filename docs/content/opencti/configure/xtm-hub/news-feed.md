---
title: Follow what XTM Hub publishes
description: Get notified in OpenCTI when the XTM Hub library publishes new dashboards, playbooks, custom views or integrations, and choose which kinds of news you receive.
sidebar_position: 2
doc_type: how-to
products:
  - opencti
personas: [cti-lead, admin]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/usage/xtm-hub-news-feed/
---

The XTM Hub news feed tells OpenCTI users when the [XTM Hub library](/opencti/configure/xtm-hub/content-library/) publishes new content, such as a dashboard or a playbook. A CTI team lead spots a ready-made dashboard or playbook the team can reuse instead of building it. This page shows where to read the news and how each user chooses what they receive; administrators find how long the platform keeps the news.

:::only{opencti="<7.260811"}
The news feed is not available in this version.
:::

::::only{opencti=">=7.260811"}
## Before you start

- An administrator has [connected the platform to the XTM Hub](/opencti/configure/xtm-hub/).
- Your role has the **Access knowledge** capability, and you are not working in a draft: the top bar icon that leads to the news only shows then. Each user manages their own preferences: no other capability is needed.

:::only{opencti=">=7.261127"}
- The page follows the same rule when you open it by its address: without **Access knowledge** you land on the dashboard, and from a draft on the overview of the draft.
:::

## How news reaches the platform

Every hour, a connected platform fetches the news published on the XTM Hub since the last check. Each item is a new library resource, such as a **Custom Dashboard**, a **Playbook** or a **Custom View**. New items pop up as notifications, with **Open in XTM Hub** on each and **Dismiss all** to close them. Beyond five new items, a banner gives the count of the others, with a link to the XTM Hub library.

Items whose **Original creation date**, their date on the XTM Hub, is more than 180 days old are deleted at each hourly run. To keep them for another period, an administrator sets `hub_registration_manager:news_feed_cleanup_interval_value`, a positive number, and `hub_registration_manager:news_feed_cleanup_interval_unit`, one of `seconds`, `minutes`, `hours`, `days`, `weeks`, `months` or `years`, in the [configuration](/reference/opencti/configuration/#engines-schedules-and-managers). A negative or non-numeric value, or another unit, stops the platform at startup; 0 or an empty value falls back to 180 days.

:::only{opencti=">=7.261119"}
When the items beyond the first five are all blog posts, the link of the banner opens the Filigran blog instead. The hourly cleanup skips blog posts: they stay until the XTM Hub drops them.
:::

:::only{opencti=">=7.261210"}
News you have not read yet also pops up when you open OpenCTI, not only when it arrives: at each login, page reload or new tab, the platform shows up to the 50 newest unread items of the kinds you receive. **Dismiss all** closes them for good in this browser: the items it closed do not pop up again at the next load, while an item that arrives later still does. When 50 unread items wait, the banner gives the count of the others followed by a plus sign, such as **(45+) Click to view all the new items**: more unread items may wait on the **News Feed** page.
:::
::::

::::only{opencti=">=7.261030"}
Items about new integrations read **Integration**. An item of a kind this version of OpenCTI does not know yet reads **Unsupported type**: it still opens in the XTM Hub.

## Read the news

:::steps

1. Click the **News Feed** icon, the megaphone in the top bar. A dot on it shows unread news.
2. Read the items of the **News feed** tab: **Type**, **Title**, **Original creation date** and **Tags**.
3. Click **Open in XTM Hub** on an item to review it and deploy it.

:::

:::only{opencti=">=7.261127"}
The global search also leads there: type `news` or `hub` in the search bar, and the **News Feed** page shows under **Application pages**.
:::

::screenshot{id=opencti-xtm-hub-news-feed alt="The XTM Hub News Feed page with its News feed and Settings tabs, the XTM Hub is disconnected banner with its Connect product to XTM Hub button, and the news table with its Type, Title, Original creation date and Tags columns, empty because the platform is not connected to the XTM Hub."}

:::only{opencti=">=7.261109"}
When the XTM Hub publishes blog posts for your version of OpenCTI, a **Blogpost** tab shows between **News feed** and **Settings**, with its own count of unread posts. It shows the latest six posts as cards, each with its reading time, such as `5 min read`: click a card to read the post on the XTM Hub, or **See all** for the other posts. The **News feed** tab then lists the other items only, and each tab marks its own items as read when you open it.
:::

:::only{opencti=">=7.261204"}
### Follow the new OpenCTI releases

When the XTM Hub sends the GitHub releases of OpenCTI to your platform, a **Last releases** tab shows before **Settings**, with its own count of unread releases. It lists the releases, newest first, with the total count, such as `12 releases`. Each line gives the type, **GitHub release**, the version, and the release date. Click the version, or **Open the GitHub release** at the end of the line, to open the release through the XTM Hub in a new tab; **See all releases** opens the releases page of OpenCTI on GitHub. Until a release arrives, the tab reads **No GitHub release has been received yet**.

A new release also pops up as a **New GitHub release** notification, whose link reads **Open the GitHub release** instead of **Open in XTM Hub**. Releases do not show in the **News feed** tab, and opening the **Last releases** tab marks them as read. To stop receiving them, turn off **GitHub release** in the **Settings** tab.

When an hourly fetch gets no answer from the XTM Hub, the **Blogpost** and **Last releases** tabs, and the kinds of news listed in **Settings**, stay as they were.

The blog post cards show the post's image, title, tags and summary, then the authors, the reading time and the publication date.
:::

Opening the page marks the items of the **News feed** tab as read. Blog posts and releases are marked as read when you open their own tab, or with the **News feed** tab when theirs does not show. When the platform is not connected, the page says **XTM Hub is disconnected**, with a **Connect product to XTM Hub** button. When the platform cannot reach the XTM Hub at all, for example behind a firewall that blocks it, the banner says **XTM Hub is unreachable and connection can't be established** and no news arrives.

## Choose what you receive

:::steps

1. On the **XTM Hub News Feed** page, open the **Settings** tab.
2. In the **XTM Hub News Feed settings** card, turn **Enable News Feed notifications** off to stop all news, or keep it on and turn off the kinds of content you do not want.

:::

The page stays available when all news is off, with the items you already have, but no new item and no notification reach you.

:::example[Follow only new dashboards and playbooks]
Ana Duval builds the dashboards and playbooks of the Example CERT team. New custom views and integrations are another colleague's job, so she only wants news about the first two.

1. On the **XTM Hub News Feed** page, open the **Settings** tab.
2. Keep **Enable News Feed notifications** on, keep **Custom Dashboard** and **Playbook** on, and turn off **Custom View**, **Integration** and, when listed, **Blogpost** and **GitHub release**.

From the next hourly fetch, Ana gets a notification only when the XTM Hub library publishes a dashboard or a playbook. The team reviews news once a quarter, so the administrator also keeps items for 90 days instead of 180, and restarts the platform:

```yaml
services:
  opencti:
    environment:
      HUB_REGISTRATION_MANAGER__NEWS_FEED_CLEANUP_INTERVAL_VALUE: 90
      HUB_REGISTRATION_MANAGER__NEWS_FEED_CLEANUP_INTERVAL_UNIT: days
```
:::
::::

::::only{opencti=">=7.260811 <7.261030"}
## Read the news

:::steps

1. Click the **Notifications** icon in the top bar.
2. Open the **XTM Hub News Feed** tab. It shows only when the platform is connected and your news is on.
3. Read the items: **Type**, **Title**, **Original creation date** and **Tags**. Click **Open in XTM Hub** on an item to review it and deploy it.

:::

Items are marked as read when you open the tab.

## Choose what you receive

:::steps

1. Open your profile.
2. In the **XTM Hub News Feed** card, turn **Enable News Feed notifications** off to stop all news, or keep it on and turn off the kinds of content you do not want.

:::

:::example[Follow only new dashboards and playbooks]
Ana Duval builds the dashboards and playbooks of the Example CERT team; new custom views are another colleague's job. In the **XTM Hub News Feed** card of her profile, she keeps **Enable News Feed notifications**, **Custom Dashboard** and **Playbook** on, and turns off **Custom View**. From the next hourly fetch, she gets a notification only when the XTM Hub library publishes a dashboard or a playbook. The team reviews news once a quarter, so the administrator keeps items for 90 days instead of 180, and restarts the platform:

```yaml
services:
  opencti:
    environment:
      HUB_REGISTRATION_MANAGER__NEWS_FEED_CLEANUP_INTERVAL_VALUE: 90
      HUB_REGISTRATION_MANAGER__NEWS_FEED_CLEANUP_INTERVAL_UNIT: days
```
:::
::::

## What's next

- [XTM Hub content library](/opencti/configure/xtm-hub/content-library/) for what you can deploy.
- [Notifications](/opencti/use/automate/notifications/) for the other notifications of OpenCTI.
