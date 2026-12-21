---
title: Review who changed what on the platform
description: Read the audit log of XTM One in Administration > Audit logs, find who created, changed, shared or deleted an agent or a setting, and keep the evidence of it.
doc_type: how-to
products: [xtm-one]
personas: [admin, auditor]
owner: docs-xtm-one
last_reviewed: 2026-11-16
---

XTM One writes an entry in its audit log when someone signs in, or creates, changes, shares or deletes an agent, an assignment, an integration, a user, a group, a role or a setting, and when the platform acts on its own. Not every action writes one: a person deleting one of their own conversations, for one, leaves no entry. :menu[Administration > Audit logs] reads that log: who did what, to which agent, assignment, integration or setting, when and from which address. Open it when something changed and nobody knows why, to answer an auditor, or to check a person's actions before you change their access. What agents did with the AI, step by step, is in their traces instead: see [Follow what agents do and what they cost](/xtm-one/administer/observability/).

::screenshot{id=xtm-one-audit-logs-list alt="The Audit logs table filtered on Sophie Laurent: the search, the Action, Entity, User and Time range filters and the count of her entries out of all on one row, then one row per entry with its date, its summary, its action and entity badges and her email, for the agents, assignments, custom tool, variables, skill and prompt she created and changed."}

## Before you start

- Your account is an administrator. **Audit logs**, in the **Administration** menu, is shown to administrators only (a group manager sees that menu with **Model usage** alone), and the audit log's API answers administrators only.
- A user who is not an administrator reads only the entries filed under their own account, through an agent that carries the **Platform Insights** tool. Those are their actions, what an administrator did while signed in as them, and what the platform recorded about them. See [Get answers about the platform's own activity](/xtm-one/use/platform-insights/). With the Enterprise Edition, their own last sign-ins also show in the **Recent sign-ins** card of their profile, read from this log.

## What the log records

Each entry has a one-line summary ("Created agent 'Night shift triage'"), an **action**, the **entity** it touched with its name and identifier, the email of who acted, the IP address the request came from, and when. Some entries also keep details, such as the values a change set or the fields it touched. In the details, dates and times are written in ISO 8601, and identifiers as text.

The table and its filters show each action and entity by its name (**Sign-in**, **User group**); the event's JSON and the API keep the key the platform records (`login`, `group`), given in brackets below. An action or an entity with no name of its own shows its key in words: `retention_purge` reads "Retention purge".

| Kind of event | Examples of actions | Entities |
| --- | --- | --- |
| Sign-ins | **Sign-in** (`login`): a sign-in with a password or single sign-on, and the session a registration or a password reset link opens. An account with two-factor authentication first gets a **Sign-in** on **MFA**, such as "Password accepted, awaiting second factor", then its **Sign-in** on **User** once its code is checked. **Sign-in refused** (`login_refused`: a single sign-on XTM Hub refused for an existing account, or a single sign-on to a disabled account; a refused password sign-in writes no entry) | **User**, **MFA** |
| Changes to what people build | **Create**, **Update**, **Delete**, **Share**, **Unshare**, **Toggle**, **Run now** (`trigger`), **Import**, **Export**, **Transfer ownership** (`transfer_ownership`) | **Agent**, **Fleet**, **Assignment**, **Integration**, **Knowledge Base**, **MCP Server**, **Custom Tool**, **Template**, **Presentation**, **Flow** |
| Administration | **Create**, **Update**, **Delete**, **Bind** and **Unbind** (a group member or manager), **Impersonate** | **User**, **User group**, **Role** (its capabilities, its groups, the platform default), **Password**, **API Key**, **SSO**, **LLM Provider**, **General Assistant**, **Channel Bot**, **OAuth Default**, **Security**, **Security Audit finding** |
| Settings | **Configure**, **Toggle**, **Create**, **Update** | **Observability**, **Platform settings**, **General Assistant** (which also holds the quotas), **Platform Health settings**, the security options |
| Security events | **Security alert** (`security_alert`: a prompt injection detected in a chat or a channel message, a tool result, a model answer or a memory an agent writes, or a refused action on an autonomous run) | **Security** |
| Oversight | **Break glass** (`break_glass`: an administrator read another person's conversation files, delegations or runner commands), **Inspect traces** and **Inspect audit log** (an agent read traces or this log for someone) | **Conversation files**, **Agent delegations**, **Runner commands**, **Agent** (Inspect traces), **Audit log** (Inspect audit log) |

- **What the platform does on its own** is recorded too: an assignment paused automatically, the hourly deletion of finished runs past their retention (an **Assignment run** entry such as "Deleted 120 finished run(s) past the 90-day run retention"). The hourly deletion of the CTEM signals nobody acted on, past **Discarded CTEM signals (days)** or **Watchlist CTEM signals (days)**, writes one entry each time it deleted some, by `system:ctem_signal_retention` (`retention_purge` on `ctem_signal`), such as "Deleted 40 CTEM signal(s) past retention: 30 discarded, 10 watchlist". It never deletes an unmatched signal, whatever **Unmatched CTEM signals (days)** says: that signal stays until the scope gate places it. The email then starts with `system:` and names the component that acted; the entry is filed under the person it happened to, and the deletions of runs and signals under the oldest active administrator account. An emergency stop is recorded under the person who pressed it; one pressed with the emergency stop API token, under the administrator who generated that token, or the oldest active administrator once that one no longer is.
- **Decisions an agent answers for an administrator**: through the API (`POST /api/v1/decisions/delegations`), an administrator lets an agent answer the decisions of a fleet or a workspace on their behalf. The grant and its revocation are entries of that administrator (`decision_delegation_grant` and `decision_delegation_revoke` on a `decision_delegation`), such as "Let agent Night shift triage answer the decisions of fleet Tier 1 on their behalf"; the revocation names the agent and the fleet or workspace by their identifiers. Each decision the agent then answers writes a `decision_delegate_answer` entry on a `decision`, filed under the administrator: its email is `system:decision-delegate:` followed by the agent's identifier, and its summary names the decision, the agent, the administrator and the option chosen. `GET /api/v1/decisions/delegations` lists the delegations in force; with `include_revoked=true`, the revoked ones too, which are kept.
- **Files an agent deletes**: when an agent deletes a stored file with its `delete_conversation_file` tool, a **Delete** entry on a **File** is filed under the person the agent acted for, such as "Deleted file 'night-shift-summary.pdf' with delete_conversation_file". Its details name the agent, and why the deletion was allowed: the person may delete the file themselves (`file_access`), or owns the agent that stored it (`agent_owner`).
- **CTEM signal purges and resyncs**: each purge of the CTEM signals, resync of chosen signal routes, resumed resync and cleared lock of a dead purge writes an entry of the administrator who started it, on the entity `ctem_signal_purge` (shown "Ctem signal purge"). Their actions are **Delete**, `resync_routes`, `resync_resumed` and `purge_lock_cleared`, such as "Cleared the lock of a dead CTEM signal purge job".
- **Ownership transfers**: each change of an owner writes a **Transfer ownership** entry of the person who made it, such as "Transferred ownership of agent 'Night shift triage' to Marc Dupuis". Its details hold the identifiers of the former and the new owner, and the new owner's email. The owner of a personal [agent](/xtm-one/build/agents/) or [fleet](/xtm-one/build/fleets/) gives it away from its page menu; an administrator transfers any agent or fleet but the built-in ones and those of Platform Health. A fleet transferred with **Transfer its agents too** writes one entry for the fleet and one for each agent it moved.
- **Groups and their roles**: each change of the roles a group carries, on its **Roles** tab, writes an **Update** on the **User group**, such as "Group 'SOC': 1 role(s) added, 0 removed", with the identifiers of the roles added and removed in its details. A group created from a SAML claim at a single sign-on writes a **Create** filed under the person who signed in, such as "Auto-created group 'SOC' from SAML claim". When an administrator removes the last active member of a group that open decisions wait on, those decisions go to another recipient, and an **Update** on the group says so: "Rerouted 2 open decision(s): its group lost its last active member".
- **Lost runs run again**: when an administrator clicks **Re-run** on a run that [Platform Health](/xtm-one/administer/platform-health/) lists as lost before it started, an entry on an **Assignment run** is filed under that administrator, with the action `rerun` (shown "Rerun"). Its summary starts with "Re-ran lost assignment run" and names the lost run and the new one by their identifiers, which its details hold too.
- **Impersonation**: what an administrator does while signed in as someone else is recorded under that person's email. Only the **Impersonate** entry that starts it is the administrator's.
- **A read is recorded when it is oversight**: an administrator reading another person's conversation files, delegations or machine commands, or an agent reading traces or the audit log. A read of delegations or runner commands is recorded once every 15 minutes per administrator and agent or machine; an agent's read, once every 15 minutes per identical read; a read of conversation files each time the administrator confirms access to them. A few other reads are recorded too: an agent reading another stored conversation of the user (`read_conversation`), the download of a knowledge base export package (`download`), and the exports of agents and knowledge bases (`export`). Opening a page, a conversation or this log in the browser is not recorded.
- **Platform Health** leaves its entries too, once an administrator turns it on. A change of its settings reads "Updated the Platform Health settings", with the settings before and after in its details. A request to improve an agent or a flow is a **Run now** on a **Platform Health cycle**. Each time it reads the content of an agent or a flow its managers opted in (a trace, a memory, a dataset entry, a flow run's journal), an entry such as "Platform Health read a trace" is written before the content goes to a model. Its email is `system:concierge`, and it is filed under the person whose content it is, or else the owner of the agent or flow. A person who wants none of their memories and conversations read turns on **Opt out of Platform Health** in their [profile](/xtm-one/use/profile/), tab **Memory**.
- **What agents say and do** during a run is not in this log: it is in the run's trace.

## Find an entry

Open :menu[Administration > Audit logs]. The log is a table, one row per entry, with the columns **Date**, **Summary**, **Action**, **Entity** and **User**, the newest entries first. **Date** shows each time in the time zone of your [profile](/xtm-one/use/profile/), or in your browser's when your profile sets none. The toolbar shows the number of entries; once a search or a filter narrows the list, it reads "12 of 480": the entries that match out of the whole log. The **i** next to the title, **About audit logs**, reminds you how many days entries are kept.

:::steps
1. Type in the search field (**Search...**) to match the summary, the entity's name or the email of who acted.
2. Click **Action**, **Entity** or **User** and select one value or several: the list keeps the entries that match one of them. Each button shows how many values it holds. The actions and entities offered are the ones the log holds.
3. Click **Time range** and choose **Last hour**, **Last 24 hours**, **Last 7 days**, **Last 30 days**, **Last 90 days**, or a **From** and **To** day on the line under it. **All time** removes the bound.
4. Click the header of **Date**, **Action**, **Entity** or **User** to sort on it; click it again to reverse the order.
5. Click a row to open **Audit Log Event**: the summary, who acted (their email opens their user page), then **Raw Event (JSON)** with every field and the details. **Copy** puts the JSON in your clipboard.
:::

**Clear all filters** removes the search, the filters and the time range at once. **Columns** hides **Action**, **Entity** or **User**, and shows **IP address**, hidden by default. The page size, 25 rows by default, changes from 10 to 100 rows per page, with the pager under the table. The search, the filters, the time range, the sort and the page stay in the address: bookmark a view ("every deletion of an agent in the last 30 days") or send it to another administrator.

A user's own page, tab **Activity**, shows the same table restricted to that person's entries, without the **User** column and filter (see [How access works in XTM One](/xtm-one/concepts/access/)).

## Keep the evidence

- **How long entries stay**: XTM One deletes the entries older than **Audit log retention (days)**, 90 by default, every hour. Each user's most recent sign-in stays past that window, so the users list still shows when they last signed in. So do the sign-ins their login history lists: as many as **Sign-ins shown**, 5 by default, in the **Login history** card of :menu[Administration > Settings > Access and security > Authentication] (see [Show people their recent sign-ins](/xtm-one/administer/sso/#show-people-their-recent-sign-ins)). Changing that number writes an entry such as "Changed the number of sign-ins shown in login history from 5 to 10".
- **Keep them longer**: in :menu[Administration > Settings], tab **Usage and quotas**, section **Observability**, click **Configure**, set **Audit log retention (days)** from 30 to 3650 (ten years), and click **Save**. An empty field goes back to 90 days. Choose the window your audit policy requires before entries older than it are gone: a deleted entry does not come back. Saving writes the entry "Updated observability settings"; when the window changed, its details hold the old and the new one. While AI is turned off, for the platform or for your group, the section shows the value but cannot be changed.
- **People who leave**: disable their account rather than delete it (see [How access works in XTM One](/xtm-one/concepts/access/)), and export their entries before any deletion you must make.
- **Export**: the page has no export button. Copy an event's JSON for one entry, or read the log from `GET /api/v1/audit-logs` with an administrator's API key: the same filters as the page (`search`, `user_id`, `action`, `entity_type`, each with one value or several separated by commas, and `date_from`, `date_to` in ISO 8601), the same sort (`sort` on `time`, `action`, `entity` or `user`, `direction` `desc` by default or `asc`), up to 200 entries a call with `limit` and `offset`. A scheduled script that loads it into your SIEM keeps the log longer than the retention window.

:::example[Find who raised the night shift's quota]
On Tuesday 14 April 2026, Julien Bernard, SOC manager of Grand Meridian Hotels, sees in **Model usage** that his team ran 340 traces on Sunday night, where the quota of 50 agentic executions a day per user should have stopped them. He tells Hélène Marchetti, who opens :menu[Administration > Audit logs] and sets:

| Filter | Value |
| --- | --- |
| Search | `SOC` |
| **Action** | **Update** |
| **Time range** | **Last 7 days** |

One entry remains: "Updated group 'SOC'", by marc.dupuis@grand-meridian.example on 10 April at 18:12. Its **Audit Log Event** gives the address it came from, 198.51.100.24. Marc confirms he set the group to **Unlimited** on its **Quotas** tab for the Velvet Harbor alert weekend. Hélène sets the limit back to 50 and notes the change in the crisis cell's log. Her own change shows at the top of the list right away, under her email.
:::

## What's next

- [Follow what agents do and what they cost](/xtm-one/administer/observability/), for what agents did during their runs.
- [How access works in XTM One](/xtm-one/concepts/access/), to disable, impersonate or delete an account.
- [Get answers about the platform's own activity](/xtm-one/use/platform-insights/), to ask "who deleted an agent last week?" in the chat.
