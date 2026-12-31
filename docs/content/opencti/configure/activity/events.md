---
title: Activity events
description: Every activity event OpenCTI records, by type and scope, which ones are audit and which are extended, and how to read, filter and export them.
sidebar_position: 2
doc_type: reference
products:
  - opencti
edition: ee
ee_adds: "Logins, administration changes and refused actions are listed on one screen, to filter and export, next to the history of knowledge."
personas: [admin, auditor, soc-manager]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/administration/audit/events/
---

This page explains which events the OpenCTI activity records and when, and the screen where you read them. The [audit event reference](/reference/opencti/audit-events/) lists every event the platform publishes, with the message it writes and whether it is audit or extended. Each event has a type, a scope that refines it, an access (audit or extended) and a status (success or error). Use the types and scopes to filter the events screen and to write [activity triggers](/opencti/configure/activity/triggers/). For the difference between audit and extended activity, read [Audit who did what](/opencti/configure/activity/).

## The events screen

Open :menu[Settings > Activity > Events]. You need an Enterprise Edition license and the **Access security activity** capability.

:::only{opencti=">=7.261127"}
The former address of this list, `/dashboard/audits`, now opens :menu[Settings > Activity > Events], with the filters, search and sorting written in the address, so that bookmarks keep working.
:::

:::only{opencti="<7.261127"}
The same list also answers at `/dashboard/audits`.
:::

::screenshot{id=opencti-activity-events alt="The Events screen of Settings, Activity: a list of events with their timestamp, user, event type, event scope and message, under the filter bar and the Include knowledge checkbox."}

- Each line gives the **Timestamp**, the **User**, the **Event type**, the **Event scope** and a **Message** such as ``creates user `jdoe@example.com` ``.
- Click a line to open **Activity raw detail**: the message of the event, the fields it changed with their old and new values, and the **Raw data**. On a line of knowledge history or on an extended event, **Instance context** gives a **View the element** link to the element concerned. Audit events have no such link.
- Search the messages, and add filters, for example on the event type, the event scope or the user.
- Tick **Include knowledge** to add the [knowledge history](/opencti/configure/activity/#three-kinds-of-records) and the extended events to the list: both are stored as history. The checkbox shows when you also have the **Access knowledge** capability; without it, the screen lists audit events only.
- Export the list as CSV with the export button. The file holds the first 5,000 events of the list as it stands, with your filters, search and sorting: the 5,000 most recent with the default sorting by timestamp. It has one column per field: identifiers, type, scope, status, timestamp, link to the element (on knowledge history and extended events only), user, element concerned, message, origin of the request (`user_metadata`, as JSON: the headers listed in `app:audit_logs:trace_request_headers`), and changes.

:::only{opencti=">=7.261229"}
A message too long for its column ends with an ellipsis. Hover over it, or reach it with the Tab key, to read it whole in a tooltip; **Activity raw detail** gives it whole too.
:::

:::only{opencti=">=7.261204"}
A message that gives a date or a measure of a change, such as a new end date or a height, writes it in the time zone of your browser and in the **Language** and **Unit system** of your profile. The list, **Activity raw detail** and the CSV export give the same text, so an auditor in New York and an administrator in Paris each read the dates at their own local time.
:::

:::only{opencti=">=7.261215"}
These dates also follow the **Date format** and **Time format** of your [profile](/opencti/use/profile/#set-how-the-platform-looks-and-reads), or those of the [platform](/opencti/configure/parameters/#change-the-appearance) when your profile leaves them on **Platform default**. With **ISO 8601 (YYYY-MM-DD)** and `HH:mm`, a new end date reads `2026-01-14 09:30+01:00`, with the offset of your time zone. When neither your profile nor the platform sets a format, the date reads as in earlier versions, such as `January 14 2026, 9:30:00 AM` in English.
:::

:::only{opencti="<7.261204"}
A message that gives a date or a measure of a change is written in UTC, in English and in metric units in the list and in the CSV export. **Activity raw detail** writes the same message in the time zone of your browser and in the **Language** and **Unit system** of your profile.
:::

## Event types and scopes

| Type | Scopes | Access | Recorded when |
| --- | --- | --- | --- |
| `authentication` | `login`, `logout`, `forgot` | Audit | A user logs in, fails to log in (status error), is refused because of their IP address, logs out, or goes through a password reset |
| `read` | `read` | Extended | A user opens an entity, a relationship, a dashboard or an investigation. Counted at most once an hour per user and element on each platform node, which remembers its last 5,000 reads |
| `read` | `unauthorized` | Audit | A user tries to read something their capabilities do not allow |
| `mutation` | `create`, `update`, `delete` | Audit, or extended for personal objects | A user creates, changes or deletes a platform object: [Audit events](#audit-events) and [Extended events](#extended-events) say which |
| `mutation` | `unauthorized` | Audit | A user tries a change their capabilities do not allow |
| `file` | `read`, `download` | Extended | A user opens or downloads a file |
| `file` | `create`, `delete` | Extended | A file to import, an export, an analysis or an analyst workbench is uploaded, or one of them is deleted. A file uploaded to an entity, a new version of it and its deletion give an event that activity triggers catch but that the events screen does not list; the upload shows in the **History** of the entity instead |
| `file` | `disseminate` | Audit | A user sends files to a dissemination list |
| `command` | `search` | Extended | A user runs a global search |
| `command` | `enrich`, `analyze` | Extended | A user asks a connector to enrich or analyze an entity |
| `command` | `import`, `export` | Extended | A user asks for a file import or an export of knowledge |
| `command` | `send` | Audit | An administrator sends an [email template](/opencti/configure/email-templates/) to a user |

:::only{opencti=">=7.261117"}
A new password that the [password history](/opencti/administer/authentications/#stop-users-from-reusing-a-password) refuses also gives a `mutation` · `unauthorized` audit event, with the status error. Its data gives `operation` `password_reuse` and the account concerned, never the password.
:::

:::only{opencti=">=7.261127"}
These events are audit events too, recorded for everyone:

- `authentication` · `logout` with the message `logout (maximum session lifetime reached)`: a session reached the [maximum session lifetime](/opencti/administer/cookies/#end-sessions-after-a-fixed-time) set by `app:session_max_lifetime`, and the platform ended it. An ended session gives one event, even when several of its requests reach the limit at the same time.
- `ingestion_health`, with the scopes `critical`, `degraded` and `recovered`: the [health of a connector, a feed or a synchronizer](/opencti/use/ingest/connectors/) changed and stayed so. The message names the source and what fails, and the status is error, except for `recovered`.
:::

:::only{opencti=">=7.261204"}
Two more `authentication` events are audit events, recorded for everyone:

- `authentication` · `lock`, with the status error: the [account lockout policy](/opencti/administer/authentications/#lock-accounts-after-failed-logins) locked a local account once its failed logins reached the maximum. The message gives the account, the lock and the number of attempts, such as ``detects `account lock` for `jdoe@example.com`: locked for `15 minutes` after `10` failed authentication attempts``, or `locked until an administrator unlocks it` for a permanent lock. The event belongs to the locked user; for an email address that matches no account, it belongs to the system user and the lock is always temporary. Its **Raw data** gives, in `lock_source`, where the attempt that locked the account came from: `form`, `basic_auth`, `mfa` or `forgot_password`.
- `authentication` · `logout` with the message `logout (last tab closed)`: the user closed every tab of the platform with [Logout when the last tab is closed](/opencti/administer/authentications/#set-platform-wide-login-policies) on, and the platform ended the session after the grace period.
:::

## Audit events

Audit events are recorded for every user as soon as Enterprise Edition is on, and written to the audit log. They cover the creation, update and deletion of the objects that shape the platform: users, groups, roles and authentication settings; platform parameters; customization such as entity settings, custom fields, rules, retention and decay rules; connectors and ingestion feeds; data sharing feeds and streams; and collaboration objects shared with others. For example, creating a user writes ``creates user `jdoe@example.com` `` in the audit log.

The [audit event reference](/reference/opencti/audit-events/) lists each of these events by area, with its type, scope and message, so that you can pick the right ones for a filter or a trigger.

:::only{opencti=">=7.261210"}
An event about a [service account](/opencti/administer/service-accounts/) names the account by its name rather than by its email address: the feed Harbor Security Blog creates its account with ``creates user `[F] Harbor Security Blog` ``. The events that create, change or delete a user, change its groups or organizations, or generate or revoke an API token for it also give the user's name in their data, `entity_name`: in the **Raw data** of the event, and in `resource.data.entity_name` of the audit log.
:::

:::only{opencti=">=7.261127"}
Each run of a [retention policy](/opencti/configure/retention/) that deletes something, or fails to, writes one audit event of type `mutation` and scope `delete`, by the retention manager, such as ``Retention rule `Old activity` deleted `120` `activity` entries, `2` failed``. Its data gives the counts: per entity type for knowledge, with the identifiers of the deleted entries for history and activity.
:::

:::only{opencti=">=7.261204"}
A retention policy on drafts writes the same event, such as ``Retention rule `Draft retention` deleted `3` `draft` entries``, whose data gives the counts only.
:::

:::only{opencti=">=7.260811 <7.261127"}
Each run of a [retention policy](/opencti/configure/retention/) that deletes history or activity entries writes one audit event of type `mutation` and scope `delete`, by the retention manager, such as ``Retention rule `Old activity` deleted `120` `activity` entries``, with the identifiers of the deleted entries.
:::

## Extended events

Extended events are recorded only for the users, groups and organizations you [listen to](/opencti/configure/activity/configuration/). Besides the reads, files and commands of the table above, they cover part of the user's own work: the background tasks they launch or delete, the drafts they create or delete, the triggers they create for themselves, the public dashboards they publish or remove, the dashboards, investigations and playbooks they duplicate or import, and the JSON mappers they import. A duplicated JSON mapper is a creation, an audit event. The [audit event reference](/reference/opencti/audit-events/) marks each of them as extended.

Other personal actions are audit events, recorded for everyone: creating, changing or deleting a dashboard or an investigation, a trigger made for someone else, and the changes users make to their own profile. You do not need to listen to a user to see who deleted a dashboard.

## Audit log format

Each audit event is also written as one JSON line to the audit log file and to the console:

```json
{
  "category": "AUDIT",
  "level": "info",
  "message": "creates user `jdoe@example.com`",
  "auth": { "email": "admin@example.com", "ip": "10.0.0.12", "user_id": "…", "socket": "query" },
  "resource": {
    "version": "…",
    "type": "mutation",
    "event_scope": "create",
    "event_access": "administration",
    "data": { "id": "…", "entity_type": "User", "input": {} }
  },
  "timestamp": "2026-01-15T10:00:00.000Z",
  "version": "7.261030.1",
  "source": "backend"
}
```

`level` is `error` for failed actions. `auth` carries the user and the origin of the request, including the HTTP headers listed in `app:audit_logs:trace_request_headers`. Values of the fields listed in `app:app_logs:logs_redacted_inputs`, such as passwords, are replaced by `*** Redacted ***`.

:::only{opencti=">=7.261127"}
A text value longer than 8,192 characters, such as a long description, is stored cut there and ends with `[truncated]`, so that the event can still be stored: the **Raw data** of the events screen shows this value. In the audit log, `resource.data` is cut sooner: a text longer than `app:app_logs:control:max_string_size` characters, 5,000 by default, keeps its first 4,997 characters and ends with `...`. The message itself is not cut.
:::

To choose where the log goes, see [Choose what activity is recorded](/opencti/configure/activity/configuration/#send-activity-to-your-log-pipeline).

## Watch the platform from your SIEM

Once the audit log reaches your SIEM, the platform is one more system the SOC monitors. Match on these fields of the JSON line:

| To detect | Match |
| --- | --- |
| Failed logins, such as password guessing on one account | `resource.type` is `authentication`, `resource.event_scope` is `login` and `level` is `error`. The message names the account, as in ``detects `login failure` for `jdoe@example.com` `` |
| A user trying to go beyond their role | `resource.event_scope` is `unauthorized` |
| Changes to who can do what | `resource.type` is `mutation` and `resource.data.entity_type` is `User`, `Group` or `Role` |
| Where a request came from | `auth.ip`, and the headers listed in `app:audit_logs:trace_request_headers` |

:::only{opencti=">=7.260811"}
Refusals by the [IP allow list](/opencti/administer/authentications/) match the failed logins too: their `resource.data.provider` is `ip_whitelist`. When the request had no session or token, the event belongs to the system user and the message names the source IP address instead of an account.
:::

`auth.ip` is the client address as OpenCTI reads it. Behind a reverse proxy, OpenCTI takes it from `X-Forwarded-For` only when it trusts the proxy; otherwise `auth.ip` is the address of the proxy for every request. The header itself is in `auth.user_metadata` as long as `app:audit_logs:trace_request_headers` lists `x-forwarded-for`, as it does by default. See [Let OpenCTI trust the proxy](/deploy/install/reverse-proxy/#let-opencti-trust-the-proxy).

:::only{opencti=">=7.261207"}
With `app:http:trust_only_listed_proxies` set to `true`, which `app:http:secure_by_default` also turns on, OpenCTI trusts only loopback and the addresses of `trust_proxy_addresses`. Before you turn it on, list your reverse proxies there, or `auth.ip` gives the address of the proxy in every event.
:::

:::only{opencti=">=7.261204"}
To detect accounts the [account lockout policy](/opencti/administer/authentications/#lock-accounts-after-failed-logins) locked, match `resource.type` `authentication` and `resource.event_scope` `lock`. Many locks on unknown addresses, attributed to the system user, are what a credential stuffing attack looks like.
:::

The log carries extended events, such as reads and downloads, only when `app:audit_logs:logs_in_transports` includes `extended`. Inside OpenCTI, [activity triggers](/opencti/configure/activity/triggers/) catch the same events without a SIEM.

## What's next

- [Get alerted on security events](/opencti/configure/activity/triggers/) to be notified of some of these events.
- [Choose what activity is recorded](/opencti/configure/activity/configuration/) to listen to more users.
- The [audit event reference](/reference/opencti/audit-events/) for the full list of events.
