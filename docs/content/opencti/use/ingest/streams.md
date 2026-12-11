---
title: Import from another OpenCTI instance
description: Consume the live stream of another OpenCTI instance, so that its knowledge, its updates and optionally its deletions reach your instance in real time.
sidebar_position: 2
doc_type: how-to
products:
  - opencti
personas: [cti-lead, cti-analyst, admin]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/usage/import/internal-streams/
---

An OpenCTI stream connects your instance to a live stream of another OpenCTI instance: every creation, update and, if you choose, deletion published on the remote stream is replayed on yours, as it happens. Use it to receive intelligence from a partner or a parent organization, or to replicate one instance to another. For how imported data reaches the knowledge base, read [How intelligence gets into OpenCTI](/opencti/use/ingest/).

## Before you start

- Your role has the **Manage ingestion** capability.
- You have the URL of the remote platform and, unless its stream is public, a token from it. The remote user behind the token needs the **Access data sharing** capability and access to the live stream. An administrator of the remote platform shares it in [Share with feeds and streams](/opencti/use/share/feeds/).
- To let the form create a service account, an administrator has set **Default group for Service accounts** in :menu[Settings > Security > Policies]. Otherwise, create the user that will write the data first: see [One account and one author per source](/opencti/use/ingest/#one-account-and-one-author-per-source).

## Create the stream

Open the creation form:

::::only{opencti=">=7.260811"}
Open :menu[Integrations], select the **Available** tab, and click **Create** on the **OpenCTI Stream** card.
::::

::::only{opencti="<7.260811"}
Open :menu[Data > Ingestion > OpenCTI Streams] and click the create button.
::::

Then fill it in:

:::steps

1. Enter a **Name** that says where the data comes from.
2. Enter the **Remote OpenCTI URL**: the address of the remote platform, without any path, such as `https://cti.partner.example`.
3. Enter the **Remote OpenCTI token**. Leave it empty for a public stream.
4. Click **Validate**. The platform connects to the remote one and lists the live streams the token can read.
5. Choose the stream in **Remote OpenCTI stream ID**.
6. Keep **Automatically create a service account** on and set its confidence level, or turn it off and choose an existing account in **Service account responsible for data creation**.
7. Check **Starting synchronization (empty = from start)**. It defaults to the start of today, so only events from today on are replayed. Set an earlier date to replay more, or clear it to import everything the stream holds.
8. Keep **Take deletions into account** on, its default, so that objects deleted on the remote platform are deleted on yours too. Turn it off to keep them.
9. Turn on **Verify SSL certificate** to check the certificate of the remote platform. It is off by default.
10. Click **Verify**. Once the connection is verified, click **Create**.
11. Open the actions menu of the new stream and choose **Start**.

:::

:::only{opencti=">=7.261210"}
**Create** opens the page of the new OpenCTI stream, under :menu[Integrations]: choose **Start** in the actions menu (⋮) at the top right of that page. A stream created from a configuration you import, or from an XTM Hub link, opens its page the same way.
:::

:::example[Receive the hospitality stream of the national CERT]
Example CERT runs its own OpenCTI instance and shares a live stream named "Hospitality sector" with its members. It gave your team a token of a user who can read that stream.

- **Name**: `Example CERT - Hospitality sector`
- **Remote OpenCTI URL**: `https://cti.example-cert.example`, without `/graphql` or any other path
- **Remote OpenCTI token**: the token Example CERT gave you
- **Validate**, then **Remote OpenCTI stream ID**: `Hospitality sector`
- **Automatically create a service account**: on, with a confidence level of 75, as Example CERT is a reliable source
- **Starting synchronization (empty = from start)**: `2026-01-01 12:00 am`, to receive the whole Velvet Harbor campaign without the older history
- **Take deletions into account**: on, so an indicator Example CERT deletes as a false positive disappears from your platform too
- **Verify SSL certificate**: on

Once started, the stream replays the events since 1 January 2026: the intrusion set Velvet Harbor, its malware and indicators, and the report "Velvet Harbor targets hotel booking systems" arrive with their relationships, then each change Example CERT makes reaches your platform within seconds.
:::

::screenshot{id=opencti-ingest-streams-create alt="The Create an OpenCTI Stream form: the remote OpenCTI URL and token with the Validate button, the service account and its confidence level, the synchronization start date, and the Verify and Create buttons."}

## Advanced options

The **Advanced options** section of the form holds two settings meant for specific cases:

- **Avoid dependencies resolution** imports the objects of the stream without the objects they refer to. By default, a malware shared on the stream comes with its relationships and their targets. References such as the author are still resolved.
- **Use perfect synchronization** makes the remote platform the only source of truth: an object it sends overwrites the local one. Use it only to replicate one platform to another.

:::note
**Take deletions into account** does not delete an object that another source also imported on your platform.
:::

::::only{opencti=">=7.261030"}
:::tip[Keep processing statuses]
Imported entities lose their processing status, because the remote status does not exist on your platform. To keep it, give your workflow statuses the same names as the remote ones, then, on your platform, turn on the **Entity status sync** switch in the **Workflow** card of each entity type you receive, in :menu[Settings > Customization > Entity types]. The remote platform needs no setting, but it must run version 7.261030 or later: earlier versions do not send status names in their streams. See [Customize entity types](/opencti/configure/entities/).
:::
::::

:::only{opencti=">=7.261204"}

## Receive large files from a stream

The files attached to the objects of an OpenCTI stream, such as malware samples or PDF reports, travel by default inside the bundles your platform sends to its workers, encoded in Base64. A remote platform that holds large files then weighs on RabbitMQ and on the memory of the workers. A platform engineer can turn on the file reference mode of the streams in the platform configuration; it applies to every OpenCTI stream of your platform.

With `sync_manager:file_reference_mode_enabled` (`SYNC_MANAGER__FILE_REFERENCE_MODE_ENABLED`) set to `true`:

- A file larger than `sync_manager:file_reference_mode_size_threshold_kb` (`5000` KB by default) is copied to your platform's file storage, and the bundle carries a reference to it. When the worker imports the object, your platform copies the staged file to the object's files, then deletes the staged file.
- Smaller files still travel inside the bundle, as do the files of external references and the files of events other than creations and updates.
- A file larger than `sync_manager:file_reference_mode_max_size_mb` (`5120` MB by default) is skipped: the object arrives without it, and your platform logs a warning.
- The sync inflight cleanup manager deletes the staged files no worker consumed: every hour (`sync_inflight_cleanup_manager:interval`), those older than a week (`sync_inflight_cleanup_manager:ttl`). Both are in milliseconds. The manager runs while file reference mode is on; set `sync_inflight_cleanup_manager:enabled` to `true` to keep it cleaning up after you turn the mode off.

The mode is off by default, and the reference deployment, xtm-docker, does not set it. The workers must run the same version as the platform: an older worker does not read the reference and attaches no file. To turn the mode on with Docker, add the variables to the `opencti` service and restart it:

```yaml
services:
  opencti:
    environment:
      - SYNC_MANAGER__FILE_REFERENCE_MODE_ENABLED=true
      - SYNC_MANAGER__FILE_REFERENCE_MODE_SIZE_THRESHOLD_KB=5000
```

The [Engines, Schedules and Managers](/reference/opencti/configuration/#engines-schedules-and-managers) section of the configuration reference lists these keys.

:::

## Check that it works

::::only{opencti=">=7.260811"}
Open the stream from the **Deployed** tab of :menu[Integrations]. Its page shows its configuration and the date of the last event it processed. New entities appear with the stream's service account as creator.

:::only{opencti=">=7.261030"}
The **Logs** tab shows each connection to the remote platform.
:::
::::

::::only{opencti="<7.260811"}
In :menu[Data > Ingestion > OpenCTI Streams], the stream shows as running with the date of the last event it processed. New entities appear with the stream's service account as creator.
::::

If nothing arrives, check that the remote user still has access to the stream and that your platform can reach the remote URL. On the remote platform, your connection shows in the **Consumers** column of its live streams, with how far behind it is: its administrator can tell you whether your platform keeps up, as [Share knowledge with your security tools](/opencti/use/share/feeds/#keep-consumers-in-sync) explains.

::::only{opencti=">=7.261127"}
A remote platform on your internal network, such as one on a private IP address, works by default: your platform logs a warning that names the host. When your platform engineer blocks internal destinations (`outbound_requests:block_internal_destinations`), the stream reaches such a platform only if `outbound_requests:allow_list` holds its host, its domain, its IP address or a range that contains it: otherwise **Validate**, **Verify** and the running stream fail, and the stream's **Logs** show `Feed execution failed` with an error that starts with `Synchronizer:` and names the host. See [Internal destinations](/opencti/use/ingest/feed-options/#internal-destinations).
::::

## What's next

- [Manage a feed](/opencti/use/ingest/#manage-a-feed): update, stop, export or delete the stream.
- [Share with feeds and streams](/opencti/use/share/feeds/), to publish your own live streams.
- [Import from a TAXII server](/opencti/use/ingest/taxii-feed/), to poll a collection of another platform instead of following its stream.
