---
title: Connect agents to your tools with integrations
description: Connect a service such as Jira, Slack or Microsoft 365 once, bind it to an agent with only the tools it needs, and share it without lending more than you intend.
doc_type: how-to
products: [xtm-one]
personas: [ai-builder, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-31
migrated_from:
  - xtm-one:/usage/resources/integrations/
---

An integration connects XTM One to a service your team works in, such as Jira, Slack, Microsoft 365, GitHub or a threat intelligence feed, with its credentials. An AI agent bound to it gets the service's tools: it reads tickets, posts in a channel, searches mail. This page connects a service, shows what it gives an agent, binds it with only the tools the agent needs, and shares it safely. The OpenCTI, OpenAEV and OpenCRQ registered with XTM One are integrations too, created for you.

::diagram{id=xtm-one-build-integrations-binding}

## Before you start

- In the Community Edition, you connect and set up every integration of the catalog, an OpenAPI integration included, except the agent-to-agent (A2A) ones, which are offered only where chatting with agents is. The agents that use an integration need the Enterprise Edition. Integrations keep working when an administrator switches AI off, for the flows and syncs that use no model. See [What each edition of XTM One brings](/xtm-one/administer/editions/).
- Creating an integration takes the **Create integrations and tools** capability, which the roles of your groups give: see [How access works in XTM One](/xtm-one/concepts/access/). Until an administrator narrows the roles, everyone holds it. You create an integration for yourself. Only an administrator creates a company-managed one, which every user can use and only administrators edit.
- For an OAuth service, an administrator may already have registered the OAuth app of your organization in :menu[Administration > Settings > Integrations > OAuth Defaults]: you then only sign in. Otherwise, you need the client ID and secret of your own OAuth app, or an API key.
- Talking to an agent from Slack or Microsoft Teams is a different connection, a channel bot set up by an administrator: see [Talk to agents from your messaging apps](/xtm-one/administer/channels/). An integration gives an agent the tools of the service.

## The integrations of the registered modules

When an administrator registers OpenCTI, OpenAEV or OpenCRQ with XTM One, the registration creates a company-managed integration named after the platform, for example **Grand Meridian OpenCTI**. Its **Authentication mode** is **Managed by the platform**: it stores no credential, and every call carries a short-lived token signed for the person the agent works for. An agent bound to it reads and writes in OpenCTI with that person's rights, never more.

Its configuration is kept up to date by the registration and cannot be edited, with a few exceptions. An administrator changes them with **Edit** on the **Configuration** card, then **Save changes**, and the next registration keeps them:

- On OpenAEV, the **Webhook secret**, which OpenAEV's events need, and, on a multi-tenant OpenAEV, the **Tenant ID**, which makes every OpenAEV tool work in that tenant.
- On OpenCTI, the **Webhook secret**, and the Live writes field, which decides where the knowledge changes of agents go. Off, the default, agents stage their changes in a draft that a person reviews in OpenCTI. On, their changes go to the live graph with no review.

With Live writes on, agents also get the tools that validate a draft and that create, update or delete labels, and they can delete any draft, open or validated, not only those of their run. The **Available Tools** card lists these tools whatever the setting, so a tool scope can name them before Live writes is on; agents get them only once it is, with one exception. In a fleet whose gate decides the validation of a draft, such as the CTEM analyst review, an agent gets the tool that validates a draft with Live writes off, unless its binding is read-only: the gate, not the setting, decides each validation. Such an agent may also delete the draft that holds a case's threat package when a review refuses it. The setting is the default of the bound agents: each agent can override it on its **Tooling** tab, as [Create an agent](/xtm-one/build/agents/) shows.

In a run no person is watching, such as an assignment or the background build of a CTEM cycle, XTM One does not send OpenCTI a request the person's role cannot pass. The tool answers that the request was not sent, and the run goes on, so the OpenCTI audit log records no refused access in that person's name. In a chat, the request goes to OpenCTI, since the person asked for it.

Agents name an OpenCTI marking by its identifier or by its name, such as `TLP:CLEAR`. When no marking definition matches a name, the agent's write stops, and nothing is created. Adding a TLP or PAP marking, to one object or to many at once, raises it: the lower markings of that type are removed, so an object never holds two levels, and a marking at or below the level the object already holds is left out. With Live writes off, an agent's change answers that it is staged in the OpenCTI draft and not applied to the live graph, and a deletion that it is staged for deletion. When an agent turns collected indicators into detection rules in bulk, each rule is linked to its source indicators with a derived-from relationship, and to the threats the agent names with an indicates relationship. A new rule given no confidence takes the lowest confidence of its sources. A rule is never named after its pattern: an item that carries no name, pattern or pattern type is refused, and nothing is written for it. To repair rules in bulk, agents name their source indicators: the change goes to the rules derived from them, narrowed to a container when the agent names one, never to the sources. When several rules derive from the same sources and the pattern type does not pick one, the item fails and the answer lists them. Each item is checked before its first write: a pattern that is not STIX, such as KQL or Sigma, is refused on a STIX indicator. A field that fails to save stops the item, and its markings and links are not added.

Agents that administer OpenCTI also create service accounts, which have no password and sign in with a token, and turn a user into a service account or back. They read and set a group's allowed markings, its default markings per entity type and its maximum shareable markings. Default markings must stay among the allowed ones, or nothing is written. Reading the RSS, CSV, JSON and TAXII feeds gives each running feed's ingestion health as OpenCTI rates it, critical, degraded or healthy, with the checks that failed, and the status of its last run.

In OpenAEV, agents read a payload or a threat arsenal action with its command, cleanup command and description whole, up to 8,000 characters each, and a list cuts a long one with a note naming the read that shows it. Agents list where a threat arsenal action runs: the scenario injects, atomic testings and scenario steps that use it. To list the injects of a scenario or simulation that run one action, XTM One reads up to 5,000 rows. It compares each inject's own action, since OpenAEV filters injects by injector only. A list that could not read them all starts with `INCOMPLETE`. Agents list the simulations and the atomic testings in a given status, such as running, last updated first. The list says how many the account can see, and each atomic testing shows its status, or none when it was never launched. Agents also sort the assets by name, hostname, IP address or external reference, and the asset groups by name or description, and page through them.

Reading an inject gives its status and scores first, then its payload and contract. The contract's definition is left out, and the answer names the tool that returns it. A list of injects shows each one's planned delay, and the results of an inject give its ID and the time it was sent. An inject an agent creates with a content keeps the expectations its contract predefines. An inject whose payload leaves the endpoint changed and has no cleanup command is created disabled, and the answer says so, unless the agent enables it on purpose. Such a payload creates a service, a scheduled task or an account, writes the registry, or writes a file outside the temporary folders. The check reads the payload's prerequisites too, with the default values of its arguments.

OpenAEV sets an action's status only when the action is created: an agent's update names the status as not applied, never as done. A list of the threat arsenal keeps the actions of one status. To retire an action, an agent revokes the payload version it runs, with a reason that OpenAEV stores and shows to whoever runs it. That version no longer runs in the tenant, and its content and usages stay, as [Revoke a version](/openaev/use/threat-arsenal/#revoke-a-version) explains. The agent reads each action back, and its answer lists where a revoked action is still used. It revokes up to 50 actions in one call, and lifts a revocation the same way, except one made by the Filigran catalogue. An action without a payload, such as one an injector provides, cannot be revoked. Reading an action says whether it is revoked. Creating an inject or an atomic testing on a revoked action, or moving an inject to one, is refused, and nothing is written. During a run of the Attack Path Orchestrator, an agent revokes only the actions that run created. Revoking and lifting take **Revoke threat arsenal** in the tenant: on the registered OpenAEV, the person the agent works for needs it, as [How access works in OpenAEV](/openaev/concepts/access/) shows.

In OpenCRQ, agents explain what moved a risk scenario's figures between two simulation runs, page through its whole run history, and read every scenario a price recompute job moved.

What XTM One does in each module is in [XTM One in OpenCTI](/xtm-one/use/in-opencti/), [XTM One in OpenAEV](/xtm-one/use/in-openaev/) and [XTM One in OpenCRQ](/xtm-one/use/in-opencrq/).

## The built-in web search

When the deployment sets a Brave Search or a Google Search API key, XTM One creates one company-managed integration that searches the web, named Brave Search or Google Search. It is read-only, and the built-in assistants, such as the OpenCTI, OpenAEV and OpenCRQ assistants, are bound to it. With both keys set, Brave Search wins. When Brave answers that the key's plan does not include an endpoint, such as news, images or answers, agents stop being offered that tool for 24 hours; the web search itself is never withheld. Google stops its Custom Search on 1 January 2027: see [Built-in web search on Brave Search](/deploy/upgrade/breaking-changes/#xtm-one-1-261116-0), and the keys in the [configuration reference](/reference/xtm-one/configuration/).

## The integrations the deployment declares

A deployment can declare integrations in its configuration, so that XTM One starts with them ready, as [Declare integrations in the deployment](/deploy/configure/xtm-one/#declare-integrations-in-the-deployment) shows. On the list and on its page, such an integration carries the badge **Managed by the deployment**. Nobody edits or deletes it in XTM One, administrators included: the declaration changes it at the next start. Once the deployment no longer declares it, the badge goes, and administrators can edit or delete it.

## Connect a service

:::steps
1. Open :menu[Tools & Integrations > Integrations] and click **New Integration**.
2. Search the catalog, or narrow it with the filters on its left, and pick the service. A filter whose name is too long for the column ends with an ellipsis: hover it to read it whole. **Certified** marks the integrations Filigran qualifies and supports: the Filigran products, and the services its own agent fleets run on every day in production. Among them are Jira, GitHub, Slack, Microsoft 365, Google, Notion, HubSpot, Microsoft Defender and HackerOne. **Preview** marks the other built-in services; a custom integration your organization defined carries neither. A provider an administrator switched off shows **Disabled by your administrator**.
3. Enter a **Name** your colleagues will recognize, and a **Description** of what the connection reaches. Agents read the description as context for its tools, so say which workspace, site or projects it covers.
4. Fill in the credentials the **Authentication mode** asks for:
   - **OAuth**: when your administrator set up the app, the form reads **OAuth credentials pre-configured by admin** and asks for nothing. To use your own app instead, click **I want to use my own Client ID & Secret instead** and enter its **Client ID** and **Client Secret**; **Use admin pre-configured credentials** takes you back. Register your platform's address followed by `/api/oauth/callback` as the redirect URI of your own app.
   - **API key** or **Bot token**: paste the key the service issued for XTM One.

   The fields follow the mode you choose, and so does the **Setup guide** when the provider has one. The line under each credential field says where your account of the service shows it. Some services also ask for settings of their own, such as their address: the bubble next to a field's name explains it, and **Optional** marks a field you may leave empty. A value the field does not accept, such as a number out of its range, is named under it, and XTM One saves nothing until you correct it.
5. For a service inside your network, choose its relay group in **Route through**, or keep **Direct (from the platform)** when the platform reaches it. A model server such as LM Studio works either way: enter its address as the platform, or the relay, reaches it. See [Reach on-premise tools through a relay](/xtm-one/build/relays/).
6. Click **Create integration**, then, for OAuth, click **Authorize** and sign in at the service with the account the agents will act as. Accept every permission the consent screen asks for.
7. Click **Test connection**. A **Connection successful** answer means the credentials work.
:::

When the account declines at the consent screen, or your organization makes an administrator approve the app first, you come back to XTM One with **OAuth failed**. Its message says that access was declined or cancelled at the provider: ask an administrator to grant consent, then authorize again. Any other refusal asks you to check the OAuth configuration and try again.

Filigran Flow signs people in with a code, and asks for no client ID or secret. Its **Authorize** opens **Sign in with a code**: click **Open the sign-in page**, enter the code shown, and approve the access there. The window reads **Signed in: the integration is connected.** once you have, and the **Connection status** card names the method **Sign-in with a code**. The token acts as the person who signed in: to share it, turn on **Don't share my connected account**, so that each person signs in for themselves.

The status badge of each card on the list page tells you at a glance whether a connection is **Connected**, **Not tested**, **Pre-configured** but not authorized yet, **Not connected**, or in **Error**. An API key or a bot token entered at creation, replaced later, or entered when you switch the **Authentication mode** from OAuth, reads **Not tested** until someone clicks **Test connection**: the badge follows the credentials stored now, never the former mode's. A successful test turns it **Connected**, a failed one **Error**. Testing your own account of an integration whose members each connect theirs leaves the badge as it is. A provider's card shows the worst status of its integrations. **Re-authorization required** means its permissions changed, the service refused its token, or the account that signed in declined a permission on the consent screen. In that last case, the **Overview** tab lists the missing ones under **Requested scopes not granted**: the calls that need them fail until someone clicks **Re-authorize** and accepts all of them. An OAuth integration that holds no token reads **Not connected**, whatever was stored before.

::screenshot{id=xtm-one-build-integrations-list alt="The Installed section of the Integrations page: Filigran AI marked Preview, and OpenAEV, OpenCRQ and OpenCTI marked Certified, all four Connected, OpenCTI with its Events badge."}

## Ask someone else to sign it in

An OAuth integration acts with the account that signed it in. When that account belongs to someone else, such as the administrator of a service account, ask that person to sign it in. They get the sign-in, and nothing else of the integration. Only the integration's owner or an administrator asks.

:::steps
1. Open the integration's **Overview** tab. On an OAuth integration, the **Sign-in by someone else** card shows under the connection status.
2. In **Person**, type at least 2 characters of a name or an email, and pick the person. Any active account can be named.
3. Optionally, write what they need to know in **Message (optional)**, such as the account to sign in with. Their notification shows it.
4. Click **Ask to sign in**. **Sign-in requested** confirms that they were notified with a link to the integration.
:::

Their link opens a page with the integration's name and a **Sign-in requested** card quoting your message. Nothing else of the integration shows: no tools, configuration, credentials, bindings or sharing. The person clicks **Connect** and signs in at the service with their own account. Someone who already uses the integration finds the same card on its **Overview**, and keeps their access once signed in.

Once they are signed in:

- The integration acts with their account, and keeps its owner: it stays yours, or company-managed. Everyone it is shared with, and every agent bound to it, acts with that account, as [Share it](#share-it) explains.
- Their sign-in access ends, and you receive a notification that the integration is signed in. The [audit logs](/xtm-one/administer/audit-logs/) record the request and the sign-in.
- XTM One raises the platform event **Integration signed in**, which an assignment's trigger can wait for.
- The **Configuration** card reads that the integration is connected with their account, not its owner's. Its advice to reconnect is for an integration that changed hands: reconnecting replaces their account with yours.

While the request waits, the card names the person and the date it lasts until, 7 days after the request. **Ask them again** sends them a new request, valid 7 days from then. **Cancel request**, confirmed with **Cancel request**, withdraws it: the person is told and loses the access. A new request replaces the pending one, and its person is told so. When a request expires, XTM One notifies the person and you.

You can also ask the General Assistant in the chat, naming the integration and the person's email. It adds your message, keeps the request from 1 to 30 days, 7 by default, and cancels it when you ask.

## See what it gives an agent

Open the integration's **Configuration** tab. The **Available Tools** card splits its tools into **Read Tools**, which retrieve information, and **Write Tools**, which change something in the service. That split is how you judge the risk of binding it. Hover a tool and click **Test** to try it with the real credentials before any agent does.

Some write tools reach far. The Microsoft Intune integration creates and updates configuration policies and remediation scripts, runs a remediation on a device, and assigns a policy, script or app to groups, to every device or to every user. Its reads of a device give its Entra device ID and its Wi-Fi and Ethernet MAC addresses, or "not reported" when the device has not sent them, as often on macOS. The Entra device ID reads unknown when Intune answers its own device ID in its place. Its list of devices takes a filter of up to 20 alternatives, written with `or` or `in`, and says when more devices match than it shows. A compliance policy reads with every setting it configures, such as the password complexity of an Android policy, and a credential it holds reads as configured, never its value. When Microsoft answers only with its stable API, the policy starts with a warning that settings may be missing, as a configuration profile always does. The compliance overview says when its counts are partial. The Microsoft integration posts in Teams chats as the signed-in account, renames a group or meeting chat, which takes the Chat.ReadWrite permission, and adds or removes an emoji reaction on any message of a chat that account belongs to. Its answer to a chat message it sends, or to a chat it opens, names the account it was sent as. When the agent opens a one-to-one chat with someone the account already chats with, Teams gives back that chat, with its history: the answer says the chat was reused, and since when it exists. A message it posts in a chat or a channel can show PNG, JPEG or GIF files of the conversation, where its text places them, up to 4 MB of images per message. An image that cannot be embedded refuses the message, and nothing is posted. An edit keeps the images and files the message already shows, below its text. It cannot add an image: such an edit is refused, and nothing changes. The integration also renames and moves OneDrive and SharePoint files and folders, sends them to the recycle bin, and converts a Word, PowerPoint or Excel file to PDF, kept in the conversation or also saved beside the original. It creates a folder, with its missing parents, in OneDrive or in a document library of a SharePoint site named by the agent, and uploads a file to such a library. A move can create its destination folder. It shares a OneDrive or SharePoint file or folder with up to 20 people named by email, with the read role by default, or the write role. Such a share always asks its recipients to sign in. No invitation email is sent unless the agent asks for one, and only that email carries the agent's message, of 2,000 characters at most. A recipient outside the tenant's verified domains refuses the whole share, and nothing is shared, unless the call allows external recipients (`allow_external`). When the tenant's domains cannot be read, the signed-in account's own domain stands for them; when neither can be read, only a call that allows external recipients shares. It also creates a sharing link to a file or folder, a view link by default or an edit link, with an expiry date when asked. The link opens for people signed in to the organization, unless the person asked for one that anyone opens without signing in. A link never carries a password: a call that sets one is refused. A link for chosen people is refused too, since Microsoft takes no recipients with it: the agent shares with them by email instead. Microsoft may give back a link of that kind the item already has, and the answer then says that no new link was created. The link is read back, and the agent is told to warn the person when it differs from the one asked for. When the organization's sharing policy refuses it, the answer says that no narrower link was made instead. The integration also lists who can access an item: each person or sharing link, its roles, whether it is direct or inherited, and its permission ID, and for a link its address, its expiry and whether it asks for a password. It revokes one direct permission by that ID. A permission inherited from a parent folder is not revoked: the answer says to remove it on that folder. The owner's permission is never removed. Each share and each revocation is read back from the item's permissions before the agent is told it is done. It writes the metadata columns of a file in a SharePoint document library: a date-only column reads back as SharePoint stores it, in UTC, with the date in the site's time zone beside it when the site's settings can be read. That date is the day written whenever the stored instant holds it. A site whose time zone reads only as a fixed offset, without daylight saving, shows no local date. It edits an Excel workbook of OneDrive or SharePoint, an `.xlsx` or `.xlsm` file, in place, even while it is open in Excel. It writes values or formulas into a range, up to 20,000 cells at a time, clears a range, adds, renames or deletes a worksheet, and appends up to 500 rows to a table. Each change is read back before the agent is told it is done. Uploading a whole file that is open in Office is refused, and the answer names these workbook tools instead. It adds people to a team, or to a private or shared channel, as members or owners, and removes them. The permissions these tools need, TeamMember.ReadWrite.All and ChannelMember.ReadWrite.All, take an administrator's consent in most tenants. The OpenAEV integration reads and changes OpenAEV's runtime settings, such as the inject execution threshold, except a setting its environment variable pins. The Microsoft Defender XDR integration offboards a device from Defender for Endpoint, with a reason: its sensor stops, and only the device's local onboarding package brings it back. That tool needs the Machine.Offboard permission, which takes an administrator's consent. The Microsoft Purview integration purges the results of an eDiscovery search from mailboxes, and from Teams messages when asked. The purge runs only after an estimate that succeeded, with the counts it read, and only as a soft delete recoverable for 14 days. Purview also blocks a sender or a whole domain on the Tenant Allow/Block List of Defender for Office 365, for 30 days by default. That tool needs the Exchange.ManageAsApp permission and the Exchange role Tenant AllowBlockList Manager. The OVHcloud integration reboots, starts and stops bare metal servers, Public Cloud instances, VPS and Hosted Private Cloud virtual machines. The Grafana integration creates, updates and deletes Grafana-managed alert rules; it queries data sources by their UID, which Grafana 13 requires. The GitHub integration submits a pull request review with its line comments in one step, and reads one code scanning alert by its number. On a base branch protected by a merge queue, merging a pull request adds it to the queue and answers with its position, even when the account could bypass the branch's rules. Before that, XTM One checks it against the pull requests already queued, with reads only, for 30 seconds at most. A conflict it can prove with a queued pull request refuses it, and nothing is written: the answer names that pull request and the files. Otherwise the pull request is queued, and the answer says whether the check was made, and what it left out. Only a direct merge, which the agent asks for when a person wants this pull request merged at once, skips the queue, and its answer names what it skipped: the merge queue, or a required review. When whether the base has a merge queue cannot be read, nothing is merged. The commits the GitHub tools write on their own, such as a merge commit or the update of a pull request's branch, have a conventional commit message that starts with `chore(github):`, which a ruleset requiring that format accepts. Reading a commit's CI status takes every check run and commit status, up to 1,000 of each. A read that missed some never answers green: it reads INCOMPLETE, and says how many it read. The summary of a failed job's log names the tests that failed, even in a job cancelled before its test report. When the Drata integration updates a personnel record, its answer names each field Drata applied, and any field Drata accepted but did not apply. Marking a record as a service account or out of scope takes a reason. Keep such tools for the agents whose task needs them.

The Microsoft Defender XDR integration checks a custom detection rule against Defender's limits before it creates it, or changes its query, alert text, entities or automated actions. Each automated action, such as isolating a device or quarantining a file, needs a kind Defender knows and the query column that locates its target, such as `DeviceId` or `SHA1`. The alert title and description use at most 3 distinct dynamic properties. Each mapped entity and automated action column must be in the query's output. A file action may not target only signed system binaries such as `powershell.exe`, and Defender has no process kill action. A MITRE technique must belong to the rule's category when that category is an ATT&CK tactic. A technique that ATT&CK now files under Stealth or Defense Impairment fits the DefenseEvasion category, which Defender kept. A category that is not an ATT&CK tactic, such as SuspiciousActivity or Malware, takes no technique at all. A sub-technique such as T1071.001 is sent under its parent technique, as Defender requires. A rule that breaks a limit is refused, and nothing is written. The same tools check a change without writing it, so that the CTEM agents ask a person to approve only a rule change Defender accepts. The check of a new rule also reads the tenant's rules, and refuses a display name or an alert title another rule already uses, which Defender refuses too. It reads up to 1,000 rules, and says when it could not read them all: a duplicate among the others is then not excluded. After a write, the tool reads the rule back: when Defender stored other automated actions than those sent, the agent gets an error naming both, never a success. A rule can still carry legacy response actions, which Microsoft Graph no longer changes since 1 October 2026. A change of that rule's automated actions then answers that it is not complete, naming them: a person removes them in the Microsoft Defender portal, in the Automated actions step of the rule's edit. Reading a rule lists its automated actions with their columns, and its legacy response actions apart. It also gives the rule's status and its schedule, with its frequency and lookback period. Microsoft Graph no longer returns a rule's run history since 1 October 2026: read it on the rule's page in the Microsoft Defender portal. The list of custom detection rules starts with the oldest, reads up to 1,000 at once, and gives a page token to read on. A change to a rule whose stored techniques Defender now refuses under its category drops them, and says which. Machine actions read with their request source and their creation and update times, and alerts with their creation, last update and resolution times. An incident's comments come newest first, 5 per call, each cut at 200 characters unless the agent asks for whole texts. A piece of alert evidence that lacks its usual fields shows what still identifies it, such as a hash, a path or an address, or else the names of its properties. Defender's device API gives no antivirus status: a device read says to look it up in the advanced hunting table `DeviceTvmInfoGathering`. A security recommendation read by its id is that exact recommendation, with its recommended version or program. When Defender answers with another recommendation, XTM One looks the exact id up again, and the agent gets an error when no single recommendation matches it.

The HubSpot integration also works on workflows, forms, marketing emails and the options of properties. Agents list the workflows, or those that use a property, a form, a list, an email or a webhook address, and read one with its trigger, its settings and every action in order. They read how many records a workflow enrolled per day, week or month. They create a workflow, off unless they switch it on, from nothing, from a copy of another or from a kept definition. They change it, switch it on or off, delete it, and enroll a contact in a contact workflow or remove one: HubSpot's API enrolls no other record type. A change of a workflow can replace an exact text inside a long value of an action, such as its code: once, unless the agent asks for every occurrence. The hidden parts of a credential are never matched, and stay as they are. A change after which a hidden value would show is refused. Within one revision, a workflow's triggers read in the same order every time. A change that names a trigger by its position is refused unless it names the revision the agent read. They read, create, change and delete forms, and read, copy, change and publish marketing emails. A change of a marketing email goes to its draft, and what is live stays as it is until the draft is published. Publishing an automated email puts it live; publishing a regular one sends it to its recipients. Agents also add options to a dropdown, radio or checkbox property, or change the label of an option: no option is removed, and no value changes. A property whose options HubSpot fills itself, such as owners, or does not let change, is refused, and so are two options with the same label.

A change, a switch or a deletion is refused, with nothing written, when the item changed in HubSpot since the agent read it. A preview shows the result and writes nothing, and the answer to a write lists what changed, as read back from HubSpot. Before a change or a deletion, the previous definition is kept as a file in the conversation. The agent can create a workflow or a form again from that file: HubSpot cannot restore a deleted workflow. A form made in HubSpot's new form editor cannot be changed through HubSpot's API. The agent offers a copy instead, a form of the legacy editor, which pages and workflows use only once they are pointed at it. The credentials a workflow holds, such as those of a webhook, read as `***`. HubSpot's API does not show whether an internal email to teams notifies default team members only, and a write may switch it on. The answer to a write on such a workflow says to check it in HubSpot's editor.

These tools need more scopes in the HubSpot private app: `automation` for workflows, `forms` for forms and `content` for marketing emails. Changing the options of a property takes the schema write scope of its object type, such as `crm.schemas.contacts.write`, `crm.schemas.companies.write` or `crm.schemas.deals.write`, or `tickets` for tickets. Publishing a marketing email takes Marketing Hub Enterprise and the `marketing-email` scope, or the transactional email add-on and the `transactional-email` scope: without them, publish it in HubSpot. HubSpot hides the workflows that use sensitive properties unless the app also holds the matching sensitive data scopes, such as `crm.objects.contacts.sensitive.read`, so a workflow missing from a list can still exist.

The XTM Hub integration gives one tool per operation of the XTM Hub API, each acting with the personal API token the integration holds. The tools of its queries read and those of its mutations write, so a read-only binding keeps the reads.

The GIPHY integration, connected with an API key from the GIPHY Developers dashboard, gives four read-only tools: search GIFs and stickers, the best GIF for a phrase, a random GIF for a tag, and the trending ones. The agent puts the GIF in its answer: the web chat shows it, and Teams, Slack and the other messaging channels receive it as an image. Every call asks for a content rating, G by default and never above PG-13. In a Teams message the agent posts with a Microsoft Teams message tool, the GIF comes as a card with GIPHY's attribution and a link to its page. Say in the agent's instructions when a GIF fits, such as a resolved incident.

Some reads also say what they leave out. A Jira issue search shows the fields the agent names, such as a due date or a resolution. A named field that is empty reads "none". A named field Jira did not return is listed at the end of the answer. Its ID may be wrong, since field IDs are case-sensitive, or the field is hidden. An assignee Jira did not return never reads "Unassigned". The Ashby integration reads offers for their status only when the agent asks: their IDs, statuses, candidate, job, and start and decision dates. Their salary, custom fields and files are then left out. The list of offers also filters on the decision date, within the page it reads, and shows each offer's latest version. Reading one offer shows its earlier versions, one line each, with their start date and approval. The approvals of an offer are found by the ID of one of its versions, which reading the offer shows as its latest version, never by the offer's own ID. A search of an offer's approvals that finds none says where to find that ID. A HiBob employee search that names fields shows each requested value on every employee's row. A summary then names the requested fields that are empty or withheld, with the number of employees for each.

::screenshot{id=xtm-one-build-integrations-tools alt="The Available Tools card of the OpenCTI integration: the Read Tools group first, each tool with its description and its Read badge."}

On the same tab:

- **Ask for approval before running its tools** makes an agent that asks before running tools stop for a person's decision on every tool of this integration. See [Protect your data and approve what agents do](/xtm-one/administer/ai-governance/).
- For a service that sends events, the **Event Triggers** card lists the changes an agent can react to, and the **Webhooks** card what to set up in the service. See [Let agents react to a service's events](#let-agents-react-to-a-service-s-events).

The **Overview** tab says why a connection works or does not (authentication, authorized and missing scopes). Its **Who can use it** card lists everyone who reaches the integration: look there before you change a shared integration. See [Share it](#share-it).

## Let agents react to a service's events

An assignment can wake an agent when something changes in a service: a message, a ticket, an alert. [Create an agent](/xtm-one/build/agents/) sets up these assignments. On the integration's **Configuration** tab, the **Event Triggers** card lists the events and how each one arrives: read by polling, sent by the service to a webhook, or read in real time from an event stream. When the service sends its events, the **Webhooks** card gives the address to enter in it. A service whose events are all read by polling needs nothing: its creation form says that no webhook needs to be configured. Every call a service sends to a webhook address of XTM One, accepted or refused, is listed for administrators on the **Webhook calls** tab of the audit logs, with whether its sender was proven and what it started: see [Trace the calls received on webhook URLs](/xtm-one/administer/audit-logs/#trace-the-calls-received-on-webhook-urls).

- New Slack messages, and new Microsoft 365 emails and Teams messages, are read every 5 minutes with no setup. For Slack messages in real time, set the URL of the **Webhooks** card as the Request URL of your Slack app. Store the app's Signing Secret in the integration's **Signing secret** field (or in the Slack OAuth default, when your administrator provides the app) before you enter the URL.
- A Jira integration wakes the assignments that react to Jira: new issues, changes, transitions, reassignments and comments are read every minute. For a Jira integration connected with OAuth, XTM One also registers a Jira webhook, so that a change arrives the moment it is made, when the platform's address is a public `https` URL Jira can call. The webhook is registered only when the assignment's filter names a project, an assignee, an issue type or a status. A JQL query the filter adds is not part of the webhook. Each delivery is checked against it on the issue as Jira last wrote it, before any run. When Jira cannot answer, the next read of Jira applies the change. Once its deliveries arrive, the assignment reads Jira every 15 minutes only, as a safety net. When an agent mentions a Jira user in a comment, a description or a worklog it writes, the mention is a real one, and Jira notifies that person.
- On a GitHub integration, the **Webhooks** card lists the webhooks XTM One manages on GitHub, one row per repository or organization. Each row names its events as the **Event Triggers** card does, what it feeds, **Integration** or **Assignment**, and its age. A webhook created for an assignment names that assignment, with a link to it; once the assignment is deleted, the row reads **Deleted assignment**, and the webhook is left for you to remove. **Add Webhook** creates one, and **Open on GitHub** opens its settings there. To remove one, click its bin icon and confirm with **Remove the webhook**: it is deleted on GitHub, and its events stop reaching XTM One. A new **Webhook secret** saved on the integration, by you or by the General Assistant, goes to every webhook of the list. Each row then starts with "Secret updated" and when, or "Secret not updated". An alert on the card lists the webhooks that do not sign with the current secret, whose calls are refused, each with the reason. A reason says what to do, such as connecting an account that administers the repository, or waiting for GitHub's rate limit. Click **Send the secret** on a webhook, or **Send to all**. The webhooks made by hand on GitHub are not updated: change their secret there. Removing the secret leaves GitHub as it is, and the webhooks' calls are no longer verified. Someone who does not manage the integration, or an integration not connected, shows the same webhooks read-only, under **Managed webhooks** on the **Configuration** card.
- GitHub and LinkedIn integrations that run on the app of the OAuth defaults share one address. The administrator's OAuth default shows it as the **Shared Webhook URL**: configure it once at the provider, and every integration on that app gets its events. The address answers only while that OAuth default exists. An integration on its own app gets its events at the address of its own **Webhooks** card.
- A Horizon3 NodeZero integration wakes the assignments that react to its tripwire alerts, as [Receive NodeZero tripwire alerts](#receive-nodezero-tripwire-alerts) shows.
- A Wordsmith integration wakes the assignments that react to Wordsmith events, such as a task assigned, a review completed or an input request from a Wordsmith agent. For each enabled assignment, XTM One creates a signed webhook endpoint in Wordsmith, checks it every 6 hours, and deletes it when the assignment stops reading Wordsmith. Every 15 minutes it also reads the Wordsmith event log, so a delivery Wordsmith gave up on still runs once. Connected with OAuth, XTM One registers itself with Wordsmith: there is no client ID to enter, but Wordsmith must first allow the platform's redirect URI. Until then, use an API key.

### Receive Notion's events

A Notion integration wakes the assignments that react to a new comment, a new page, a change of a page's properties or content, or a change of the rows of a database. Notion sends them through its webhooks: XTM One polls nothing. Only the people who manage the integration see its setup.

:::steps
1. Open the Notion integration, then its **Configuration** tab. In the **Webhooks** card, copy the URL of the **Notion webhook setup**.
2. In Notion, open the connection's Webhooks tab, and create a subscription with this URL. Notion sends a verification token to XTM One.
3. Back on the integration's page, click **Copy the verification token** under the URL. While the card still says that no verification token was received, reload the page.
4. In Notion, paste the token in the Verify form of the subscription.
:::

XTM One keeps the token encrypted, and refuses every event that is not signed with it. It keeps the first token it receives, and refuses another subscription's while it holds one. A delivery Notion sends again runs once.

### Receive Drata's events

Drata sends its events from its workflows, when a control, a piece of evidence, a risk or a person changes. Each one wakes the assignments that react to Drata.

:::steps
1. Choose a long random secret. On the Drata integration's **Configuration** card, click **Edit**, enter the secret in **Webhook token**, and click **Save changes**.
2. Copy the URL of the **Webhooks** card.
3. In Drata, open Workflows, create a workflow on a control, evidence, risk or personnel trigger, and add a Send webhook step.
4. In that step, enter the URL, add the custom header `Authorization` with the value `Bearer` followed by a space and the secret, and select the properties the agent needs.
:::

XTM One refuses a delivery without the secret or with another one, and every delivery while the integration holds no secret. A delivery Drata sends again runs once.

### Receive Microsoft Defender XDR alerts in real time

A Microsoft Defender XDR integration wakes the assignments that react to **Defender XDR alert raised** or **Defender XDR alert evidence**. Defender streams its alerts to an Azure Event Hub of your tenant, and XTM One reads that hub: the service calls no URL.

:::steps
1. In the Microsoft Defender portal, open Settings > Microsoft Defender XDR > Streaming API, and stream the AlertInfo and AlertEvidence tables to an Event Hub.
2. Give the integration's Entra app the Azure Event Hubs Data Receiver role on that hub, or copy a connection string of the hub.
3. On the integration's **Configuration** card, click **Edit**. Enter the **Event Hub namespace**, its `<name>.servicebus.windows.net` host, and the **Event Hub name**.
4. Enter the **Event Hub connection string** if you use one, and an **Event Hub consumer group** other than `$Default` if you need one. Click **Save changes**.
:::

XTM One reads the hub only while an enabled assignment reacts to these alerts, over port 443. It starts with the newest alerts, without going back over older ones, and runs each alert once. An integration routed through a relay gets no alerts this way.

## Bind it to an agent :ee[]

The agents that work with an integration need the Enterprise Edition. In the Community Edition, no agent can be created and none chats, but the integrations bound to an existing agent, such as a built-in assistant, stay editable.

:::steps
1. Open the agent, its **Configuration** tab, then **Tooling**.
2. Under **Integrations**, click **Edit**, then click the integration to bind it.
3. Click the tool scope button next to it (**All tools** by default), keep only the tools the agent needs, then click **Apply** and **Save**.
:::

A company-managed agent can bind only company-managed integrations. To make each person who talks to a shared agent use their own account of a service, rather than one connection for everyone, use **Advanced: Dynamic integrations (per-user)** in the same card.

An agent bound to a HiBob integration also knows who it is talking to. In a conversation, XTM One looks the person's email up in HiBob, through that binding and with its permissions, and gives the agent their name, title, department, site and time zone, manager, direct reports and start date. No other field of the directory is read, such as pay or personal contacts. The profile is kept 24 hours per person, a person missing from HiBob is named as such, and when HiBob does not answer the conversation goes on without it. A turn that answers another agent gets no profile.

Two more settings narrow what the agent does with an integration:

- **Read-only**: an integration can be made read-only for one agent, which then keeps only the tools that read and is refused any write, whatever its prompt says. [Create an agent](/xtm-one/build/agents/) shows how.
- **Scope(s)**: select the repositories, channels or object types the agent works on. By default a selection is **Guidance only**: the agent is told to focus on them, but its tools can still reach other elements. For GitHub repositories, Slack channels, Microsoft Teams channels and HubSpot object types, turn on **Enforce as a boundary**: the card then reads **Enforced**, and the tools cannot reach anything else, in chats and in assignments. With HubSpot object types enforced, the agent loses the workflow and marketing email tools, since a workflow can change records of any type, and keeps the form tools only when contacts are selected. It changes the options of properties of the selected types only. Other selections, such as Jira projects, cannot be enforced: restrict the integration's own credentials instead.

## Share it

A shared integration lends its credentials. Everyone it is shared with, and every agent, assignment, knowledge base source or skill that carries it, acts with the account that authorized it: in Jira or Slack, their actions appear as that account. Before a change lets new people act with your credentials, XTM One names the credential and who will use it, and asks you to confirm. Sharing with a group or with people takes the **Share with groups and people** capability.

For an OAuth integration, the owner (or an administrator) can turn on **Don't share my connected account**. The integration stays shared, but everyone it is shared with connects their own account in the **Your account** card of its page (**Connect your account**), and each chat or run acts with the account of the person it works for. Someone who has not connected theirs gets no tools from it, and a note under the agent's answer says so. An agent bound to other integrations of the same service, such as a second Jira site, is told that only this one is missing, and keeps using the others.

An integration connected with an API key is shared the same way. When you share it, the **Configuration** card warns that everyone it is shared with acts using your API key, and offers **Don't share my API key**; an administrator who does not own it sees **Don't share the owner's API key**. Only the owner or an administrator can turn it on. Once saved, **API key not shared** confirms it, and the card reads that the integration is shared without its owner's API key. Everyone it is shared with then enters their own in the **Your account** card of its page: paste it in **Your API key** and click **Save**. Their key is never shown back, and only their own chats and assignments use it. **Remove my API key** takes it away, after a confirmation. For the people who manage the integration, its **People's own accounts** card lists who entered a key, never the keys. Someone who has not entered one gets no tools from the integration, as with OAuth. Turning the switch off again shares your key, and saving removes the keys people entered.

The **Who can use it** card of the integration's **Overview** lists every way its credential reaches people, in one list. Its first line names whose account the integration acts with and who can use it. Then come:

- **Direct shares**: the integration shared with the company, a group or people, and who can use it that way.
- **Agents bound to it**: each agent once, with its owner, who it reaches, and what runs with the integration (chats, assignments, its public link, messaging channels). Click a row to open the agent.
- **Through other entities**: the assignments, knowledge base sources, skills and other resources that carry it.

A personal integration of yours bound to an agent you share is lent with the agent: the people it is shared with run it with your account, in chats, assignments, flows and channels. Anyone who may edit the agent can withhold it, and only you can lend it again, as [A shared agent and its integrations](/xtm-one/build/sharing/#a-shared-agent-and-its-integrations) shows. On the **Who can use it** card, the agent's row of a withheld integration reads **chats: each person uses their own**, and only the callers no account names, such as its public link, anonymous channels and A2A partners, still act with your account.

::screenshot{id=xtm-one-build-integrations-who-can-use-it alt="The Who can use it card of the OpenCTI integration: the Direct shares section, then the Agents bound to it section with Crisis briefer, Night shift triage and Velvet Harbor watcher, each with its owner."}

An agent's binding works only while its owner can see the integration. When the owner loses access, because a share was revoked or they left a group, the agent stays bound, but every run refuses the integration's tools: chats, assignments, its public link and channels. The card marks it **Owner no longer has access**, and someone who manages the agent clicks **Unbind** to remove the binding. A company-managed agent is never cut off this way. Before you save a change of sharing that would cut an owner off, the confirmation lists their agents under **These agents would lose this integration**, with **Unbind them too** already checked: those bindings are removed in the same step unless you clear it.

How sharing works for every resource is in [Share agents and resources](/xtm-one/build/sharing/).

## Let a partner's agents work with yours over A2A :ee[]

An agent-to-agent (A2A) integration requires the Enterprise Edition, as chatting with agents does, and is never offered while AI is switched off. The A2A protocol lets an agent outside the platform, at a partner or on another XTM One, send work to one of your AI agents, or lets yours hand work to it. An A2A integration holds that trust: **OAuth A2A** for any partner that can run an OAuth exchange, **Foundry A2A** for Azure AI Foundry partners and **Google Agent Platform A2A** for Google partners. In the Community Edition, picking one of them in the catalog opens **Activate Enterprise Edition to unlock AI**.

The **Direction**, chosen at creation, decides what binding the integration to an agent does. It cannot change while an agent binds the integration.

- **Inbound: a partner tasks our agents**: binding it exposes the agent to the partner. The partner's work runs as the agent's owner, or as the user an administrator chose for a company-managed agent, and sees what that user sees: see [Choose who a partner's work runs as](#choose-who-a-partner-s-work-runs-as). It uses the agent's whole tool set, and that of the agents it hands work over to: bind only agents whose tools you accept to lend. It reads the agent's fleet only once **Partners read this agent's fleet** is on, and the fleets, fleet health and runs that user can read only once **Partners read fleets and runs as this user** is on, each read audited: see [See its A2A partners](/xtm-one/build/fleets/#see-its-a2a-partners). Neither switch lets it write.
- **Outbound: our agents task a partner**: you enter the partner's agent card URLs, its token endpoint, and the client ID and secret it issued you. Each partner agent XTM One verifies becomes one tool the bound agent uses to delegate work. In a chat, the agent can continue the partner's task in a later message of the same conversation: answer the partner's question, or collect its result.

### Give a partner its credential

An inbound **OAuth A2A** integration carries one credential, issued by XTM One: a client ID and a secret the partner exchanges for a short-lived token. It works on every agent the integration is bound to. Generating it requires the right to manage the integration.

:::steps
1. Open :menu[Tools & Integrations > Integrations], click **New Integration**, and pick **OAuth A2A**.
2. Enter a **Name**, choose **Inbound: a partner tasks our agents**, and click **Create integration**.
3. On its **Configuration** tab, click **Generate credential** in the **Partner credential** card. Copy the client ID and the secret at once, or both with **Copy both**: the secret is never shown again.
4. Bind the integration to each agent the partner should reach, as in [Bind it to an agent](#bind-it-to-an-agent).
5. Send the partner the client ID, the secret, the agent's address from the **Agent card URLs** card, and the **Token URL** of the **Partner credential** card. The token URL shows once a bound agent publishes its card. A partner on XTM One pastes it into the Partner token endpoint field of its outbound OAuth A2A integration.
:::

The **Partner reachability** card then reads **Ready. This partner has not connected yet.**, or names what still blocks the partner: no credential, no agent bound, or a bound agent with no published card.

::screenshot{id=xtm-one-build-integrations-a2a-credential alt="The Partner credential card of an inbound OAuth A2A integration: the client ID with its copy button, the Regenerate secret button at the top, and Rotate client ID and secret below."}

When the secret is lost or leaked, click **Regenerate secret**. The client ID stays the same: the partner pastes the new secret only. The old secret stops working at once on every bound agent, and so do the tokens the partner obtained with it. To change the client ID too, click **Rotate client ID and secret**: both change, and the partner pastes the new pair.

When the partner's token request fails, the card shows the **Last refused token request**, with its date, the client ID presented and the reason:

- **Wrong secret for the current client ID**: the partner must paste the latest secret.
- **Client ID rotated away**: the partner presents a client ID you rotated, and must paste the current client ID and secret.
- **No agent exposed**: the credential is valid, but no agent bound to the integration is exposed.

Only the people who manage the integration see this panel: the partner receives the same refusal whatever the reason.

:::example[Let Example CERT's triage agent task the Velvet Harbor watcher]
Example CERT runs its own XTM One and wants its triage agent to ask the **Velvet Harbor watcher** of Grand Meridian Hotels for the latest sightings. Hélène Marchetti opens :menu[Tools & Integrations > Integrations], **New Integration**, **OAuth A2A**:

- **Name**: `Example CERT triage partner`
- **Direction**: **Inbound: a partner tasks our agents**

She clicks **Create integration**, then **Generate credential**, and copies the pair with **Copy both**. She binds **Example CERT triage partner** to **Velvet Harbor watcher**, and sends Example CERT the client ID, the secret, the watcher's agent card URL and the token URL, `https://xtm-one.grand-meridian.example/mcp/oauth/token`.

A month later the secret leaks in a support ticket. Hélène clicks **Regenerate secret** and sends only the new secret: Example CERT keeps its client ID, and the leaked secret no longer gets a token.
:::

### Choose who a partner's work runs as

An agent bound to an inbound A2A integration first runs the partner's work as its owner. Its **Tooling** tab says so under **Integrations**: "External work runs as this agent's owner: partners see exactly what that user sees." The owner of a built-in agent is the account the platform was set up with, which often has no user in OpenCTI or OpenAEV. On a company-managed agent, an administrator can choose another user. A personal agent always acts as its owner.

:::steps
1. Open the agent, which must be on, then its **Configuration** tab and **Tooling**.
2. Under **Integrations**, click **Change** on the line that says who external work runs as.
3. In **Run external work as**, pick an active user. Prefer a dedicated account that has only the rights partners need.
4. Read what the dialog says the choice changes, then click **Change user**.
:::

Before you save, the dialog warns that partners will see exactly what that user sees, personal and group-shared data included. It names the modules where that user has no account, or that are not connected for that user: partner tasks get nothing from them. A module the agent works on that is not connected for that user blocks the choice. So does a user connected to none of the agent's modules. Connect them for that user, or choose another one.

Once saved, the line names the chosen user. The next partner task runs as that user, in this agent and in every agent it calls. A task already running finishes as the user it started as. The card URL and the partner's credential stay the same. **Partners read fleets and runs as this user** is switched off: switch it on again if partners may read that user's runs. The chosen user and the former one are notified, and the audit logs record the change. Partner tasks still count against the quota of the agent's owner, since a partner holds no account. In a partner task, the agent is told before its first step which modules refuse the account it acts as.

When the chosen user is deactivated, partners can no longer reach the agent until an administrator chooses another user. Exposing the agent again, by switching it off and on or by binding the integration again, goes back to its owner. The line then names the user chosen before, and asks you to choose again.

## Connect an API from its OpenAPI document

Any REST API that publishes a Swagger 2.0 or OpenAPI 3 document can become an integration, without code. Choose **OpenAPI / Swagger** in the catalog, paste the URL of the raw document or upload it, and click **Load spec**. Then check the base URL, choose the authentication among those the document declares, and select the operations to expose: each one becomes one tool, and **Read only** keeps only the operations that read. The integration's **API Spec** tab changes that selection later, and **Refresh from URL** reloads the document.

An OpenAPI integration is bound as that specific integration, never per user: for the members of a shared agent to use it, share it with their groups.

## Let agents send email from the platform's address

The **Platform email** integration lets agents send email from the platform's own address, through the mail server of the deployment. The catalog lists it only for administrators, and only once the deployment sets a mail server, as [Mail](/deploy/configure/xtm-one/#mail) shows. It holds no credential, and it is always company-managed.

:::steps
1. Open :menu[Tools & Integrations > Integrations], click **New Integration**, and pick **Platform email**.
2. Under **Allowed recipient domains**, type each domain agents may write to, such as `example.com`, and press Enter. With none, every send is refused.
3. Set **Emails per agent per day**, from 0 to 1000. It is 50 by default, and 0 stops every send.
4. Click **Create integration**, then **Test connection**. The test fails without a mail server, and warns when no domain is allowed or the limit is 0.
5. Bind it to the agents that may send, as in [Bind it to an agent](#bind-it-to-an-agent).
:::

The agent writes a subject and a body in Markdown, which XTM One sends as HTML in the platform's email layout. One email reaches 50 recipients at most, copies and blind copies included, and can attach files of the conversation, up to 20 MB together. Each recipient's domain must be an allowed domain itself, not a subdomain of one: a single address outside them refuses the whole email. A message identical to one the agent just sent to the same recipients is held back.

Every send, delivered or refused by the mail server, writes an entry in the [audit logs](/xtm-one/administer/audit-logs/) with the agent, the recipients and the subject. The daily limit counts these entries for each agent, and starts again at 00:00 UTC. For an agent set to ask before running tools, every email waits for a person's decision, whatever standing approval it has, unless an administrator clicked **Suspend all approvals** for the whole platform. See [Protect your data and approve what agents do](/xtm-one/administer/ai-governance/).

:::example[Let the crisis briefer email the on-call team]
Grand Meridian Hotels gave XTM One a mail server. Hélène Marchetti wants **Crisis briefer** to send its situation reports to the SOC on-call mailbox, and to nobody outside the company. She opens :menu[Tools & Integrations > Integrations], **New Integration**, **Platform email**:

- **Name**: `Grand Meridian mail`
- **Allowed recipient domains**: `grand-meridian.example`
- **Emails per agent per day**: `20`

She clicks **Create integration**, then **Test connection**, and binds `Grand Meridian mail` to **Crisis briefer**. Its next report goes to `soc-oncall@grand-meridian.example`. An email that also names an address at `harbor-cti.example`, or at a subdomain such as `paris.grand-meridian.example`, is refused whole.
:::

## Run NodeZero pentests from agents

Horizon3 NodeZero runs autonomous pentests of your networks. A **Horizon3 NodeZero** integration, connected with a NodeZero API key, lets agents read its pentests and their findings. With a person's approval, they also start pentests and verify weaknesses. The catalog marks it **Preview**.

:::steps
1. In the NodeZero Portal, open Settings > API Keys and create a key. A read-only role reads the pentests and feeds CTEM. The User role also starts pentests, 1-Click Verify, templates and schedules.
2. Open :menu[Tools & Integrations > Integrations], click **New Integration**, pick **Horizon3 NodeZero**, and paste the key as the API key.
3. In **Region**, choose the region of your NodeZero account: **US - horizon3ai.com**, **EU - horizon3ai.eu** or **AU - horizon3ai.au**.
4. Click **Create integration**, then **Test connection**. It signs in with the key, reads its account, and answers "Connected to Horizon3 NodeZero as" followed by the account's name.
:::

Agents read the pentests, their weaknesses and weakness series, attack paths, captured credentials and hosts, security control events and action logs. They also read the asset groups, templates, schedules, runners, rapid responses, and the tripwires with their alerts. A pentest's PDF report comes into the conversation. A read-only GraphQL query tool reaches the rest: a mutation, or a field that holds a secret, is refused.

The write tools create, rerun, resume, pause and cancel a pentest, and run a 1-Click Verify of weaknesses with `verify_nodezero_weaknesses`. They save and delete templates, schedule a pentest, and enable, disable or trigger a schedule. They also create an asset group, authorize assets, annotate a weakness series and test a tripwire.

A tool that attacks live systems asks a person at every call, whatever the agent's approval settings. These are creating, rerunning or resuming a pentest, a 1-Click Verify, updating a template, and creating, triggering or enabling a schedule. [Which tools ask first](/xtm-one/administer/ai-governance/#which-tools-ask-first) says where such a call is refused instead. Pausing, cancelling and disabling are never held. A network pentest that names no scope, as IP addresses or CIDR ranges, and no template is refused, and the answer says that nothing was started. A write whose outcome is unknown is never sent again. The command that launches NodeZero on a host is not given to agents: copy it in the NodeZero Portal.

The NodeZero CTEM signals are a weakness proven exploitable, a weakness without proof, and a credential a pentest captured and used. They are off by default: an administrator turns them on, as [Choose the sources of each signal type](/xtm-one/use/ctem-signals/#choose-the-sources-of-each-signal-type) shows.

### Receive NodeZero tripwire alerts

NodeZero sends its tripwire alerts to a webhook. Each one wakes the assignments that react to it. A tripwire alert is not a CTEM signal.

:::steps
1. Choose a long random secret. On the NodeZero integration's **Configuration** card, click **Edit**, enter the secret in **Webhook token**, and click **Save changes**.
2. Copy the URL of the **Webhooks** card.
3. In the NodeZero Portal, open Settings > Integrations, click Add Integration, and pick Tripwires Webhook. Creating it takes the Org Admin role in NodeZero.
4. Paste the URL, and add the header `X-NodeZero-Webhook-Token` with the secret as its value.
5. Create a route that sends the Tripwires data set to this webhook.
:::

Horizon3 delivers webhooks only to the domains it approved: ask your Horizon3 representative to approve your platform's domain. Once the integration holds a secret, XTM One refuses a delivery without it or with another one, with "Invalid NodeZero webhook token".

The **Event Triggers** card lists three events. **NodeZero tripwire alert** is a real alert, and leaves the tests out. **NodeZero tripwire test** is a test alert. **NodeZero tripwire event, test or not unknown** is a delivery that does not say which it is.

## Read a member's LinkedIn messages

A LinkedIn integration whose **Account type** is **Personal Account** can also read the member's LinkedIn messages. LinkedIn gives them only to members in the European Economic Area and Switzerland, through its Member Data Portability API. That API takes a token of its own, held in the optional **Member data portability token** field, which shows only for a **Personal Account**.

:::steps
1. In the LinkedIn Developer Portal, create a second app, associated with LinkedIn's Member Data Portability (Member) Default Company page, not your own.
2. On its Products tab, request the Member Data Portability API (Member).
3. Open Docs and tools > OAuth Token Tools and click Create token. Select this app and the scope `r_dma_portability_self_serve`, then allow the access.
4. On the LinkedIn integration's **Configuration** card, click **Edit**, paste the token in **Member data portability token**, and click **Save changes**.
5. Click **Test connection**. "The member data portability token works." confirms it.
:::

Agents then get two read-only tools. `list_linkedin_conversations` lists the conversations, latest first, 20 per page by default and up to 50. Each one shows its participants with a link to their profile, the date and author of its last message, and its number of messages. The list filters the conversations awaiting a reply, a period or a text. `read_linkedin_messages` reads one conversation from oldest to newest, up to 100 messages per page, the latest page by default. Neither tool sends a message: the agent drafts a reply, and the member sends it in LinkedIn. XTM One keeps the inbox it read for up to an hour.

When the token has expired or has another scope, or the member is outside the European Economic Area and Switzerland, the answer says so. After LinkedIn's rate limit, try again in an hour. Without a token, the integration gives the same tools as before. A person who connects their own LinkedIn account never uses the integration's token.

## Follow and cap the spend of an Abliteration account

Abliteration serves OpenAI- and Anthropic-compatible models under policies its customer controls. An **Abliteration** integration, connected with an Admin API key of the Abliteration organization, gives agents seven read-only tools: the account and its balance, the costs and the usage per day or per model, the projects, a project's API keys without their secrets, and the policies. It also adds four tabs to the integration's page, **Usage**, **Projects**, **Policies** and **Models**, which only the people who manage the integration see, and only while AI is switched on.

:::steps
1. In the Abliteration Console, create an Admin API key for the organization with the permissions you will use: at least `billing:read`, for the balance, the costs and the usage.
2. Open :menu[Tools & Integrations > Integrations], click **New Integration**, pick **Abliteration**, and paste the key as the API key.
3. Optionally, paste a Project API key of the organization, the one that starts with `ak_`, in its own field: only it lists the models of its project and the organization's credits, and the platform's Abliteration LLM provider runs on it.
4. Click **Create integration**, then **Test connection**. It checks the Admin API key, and the Project API key when you gave one; without `organization:read`, the key still passes, with a note that it lacks that permission.
:::

- **Usage** shows the organization's **Available balance**, what was **Spent this month**, what is **Owed** beyond the prepaid balance and the **Credits left**, then the **Monthly spend limit**, the **Cost per day**, in total, **Per project** or **Per line item**, and the **Usage per model**, over the last 7, 30 or 90 days.
- **Projects** lists the projects with their cost over the last 30 days and their monthly limit. Click a project to list its API keys: **Create key** makes one, shown once, and the bin icon revokes one, which stops everything that calls Abliteration with it.
- **Policies** lists what Abliteration monitors or blocks, with each policy's state and published version. You write, test and publish them in the Abliteration Console.
- **Models** lists the models the Project API key's project may use, with their prices per million tokens. Its **Platform LLM provider** card and **Offered** column feed the platform's Abliteration provider, as [Feed a platform LLM provider from an integration](#feed-a-platform-llm-provider-from-an-integration) shows.

A part the Admin API key has no permission for says which permission is missing, in place of its figures. Creating and revoking keys and setting a limit belong to the holder of the account: an administrator for a company-managed integration, its owner otherwise. **Set a limit** asks for the **Monthly limit (USD)**, counted from the first of each month, UTC, and an optional **Alert threshold (%)**, at which Abliteration warns the organization's admins. Abliteration stops serving requests once the month's spend reaches the limit, and the change applies at once.

## Read the MeraGPT catalog and the cost of a request

MeraGPT sells small models that each do one job: typed decisions, field extraction, restyling, search fan-out. A **MeraGPT** integration, connected with an API key of the MeraGPT account, gives agents two read-only tools. `meragpt_list_models` lists the catalog, with each model's prices, context window and availability. `meragpt_get_usage_record` reads one request by its id, never its text. The integration also adds two tabs to its page, **Models** and **Requests**, which only the people who manage the integration see, and only while AI is switched on.

:::steps
1. In the MeraGPT dashboard, open the API keys and create a key. Leave its allowed models empty to allow them all; a lifetime spend cap is optional.
2. Copy the key, which starts with `mg-live-` and is shown once.
3. Open :menu[Tools & Integrations > Integrations], click **New Integration**, pick **MeraGPT**, and paste the key as the API key.
4. Click **Create integration**, then **Test connection**. It checks that MeraGPT knows the key, and spends no credit.
:::

- **Models** lists the catalog with each model's **Kind**, status, context window, maximum output, release date and prices per million input and output tokens. A **Chat model** answers on the chat completions route and calls no tools. A **Decision model** picks one of the labels a flow's Classify node declares, and does not chat. The **Platform LLM provider** card and the **Offered** column feed the platform's MeraGPT provider, as [Feed a platform LLM provider from an integration](#feed-a-platform-llm-provider-from-an-integration) shows.
- **Requests** reads one request. Paste its id in **Request ID**, from the `id` field of MeraGPT's answer or its `X-Request-Id` header, and click **Look up**. It shows the model, the status, the **Cost**, the **Tokens in / out** and the **Latency**. A Restyler request adds the **Blocks rewritten** and each paragraph's status. Failed requests are not charged.

MeraGPT is prepaid and publishes no balance or usage listing: top up, and follow the spend per day, model and key, in the MeraGPT dashboard. When MeraGPT refuses the integration's API key, both tabs say so: replace the key on the integration's **Configuration** tab.

## Run on the open models of OVHcloud AI Endpoints

OVHcloud AI Endpoints serves open models, such as gpt-oss, Qwen, Mistral, Llama and DeepSeek, and embedding models, from its European data centers. An **OVHcloud AI Endpoints** integration, connected with an AI Endpoints API key, gives agents one read-only tool, `ovhcloud_ai_endpoints_list_models`: the catalog with each model's vendor, kind, context window and prices. It also adds a **Models** tab to the integration's page, which only the people who manage the integration see, and only while AI is switched on.

:::steps
1. In the OVHcloud Control Panel, open a Public Cloud project that has a payment method: a project in Discovery mode cannot use AI Endpoints.
2. Open AI > AI Endpoints > API keys, create a key, and copy it: it is shown once.
3. Open :menu[Tools & Integrations > Integrations], click **New Integration**, pick **OVHcloud AI Endpoints**, and paste the key as the API key.
4. Click **Create integration**, then **Test connection**. It checks that OVHcloud knows the key, and spends nothing.
:::

**Models** lists the catalog with each model's **Vendor**, **Kind**, **Context**, **Max output**, prices per million input and output tokens, and **Date added**. Only a **Chat model** can be offered to the platform. An **Embedding model** reads **Embeddings only** in the **Offered** column: the platform's settings pick it as the embedding model instead. A speech or image model reads **Not for chat**. The **Platform LLM provider** card and the **Offered** column feed the platform's OVHcloud AI Endpoints provider, as [Feed a platform LLM provider from an integration](#feed-a-platform-llm-provider-from-an-integration) shows.

OVHcloud publishes no usage or key API for AI Endpoints: read the calls and tokens per model in the project's AI Endpoints > Metrics tab, and create or revoke keys there. A key allows 400 requests per minute for each model.

## Feed a platform LLM provider from an integration

An OpenRouter, Abliteration, MeraGPT, OVHcloud AI Endpoints or LM Studio integration can feed the platform's LLM provider of the same name. An LM Studio provider holds no key of its own: it reaches the server through the integration's address, token and relay. The chat and the agents then run on the account the integration holds, with the models you pick in its catalog. Every user shares that provider, so only an administrator feeds it, and only from a company-managed integration. Anyone else reads "Only an administrator can feed the platform LLM provider from" followed by the integration's name.

:::steps
1. Open the integration's **Models** tab. On Abliteration, paste a Project API key on the integration first: Abliteration refuses the Admin API key for running models.
2. In the **Offered** column, switch on the models the platform offers. The star beside a model makes it the provider's default.
3. On the **Platform LLM provider** card, click the button that counts them, such as **Create the provider with 3 models**.
:::

To feed a provider an administrator already added in :menu[Administration > Settings > AI and models > Models], pick it on the same card and click **Link**. It keeps its models and takes the integration's key. A provider whose key comes from an environment variable cannot be linked, and an integration feeds one provider at most.

From then on, the provider's key follows the integration's: replacing the key on the integration replaces it on the provider. To change the models, switch them in **Offered**, then click **Save models**, or **Discard**. On MeraGPT, a decision model reads **Classify only**: it is never offered for chat, yet the provider serves it to the Classify nodes of flows.

**Unlink** stops the feed: the provider keeps running on the key and the models it has. The feed also stops when the integration is deleted or is no longer company-managed. **Open in Settings** leads to the provider among the platform's models, described in [AI and models](/xtm-one/administer/settings/#ai-and-models). The integration's **Overview** tab repeats the card, and its **Pick the models** opens the **Models** tab.

## Keep agents under the row level security of a Supabase project

A Supabase integration connected with a Management API personal access token reaches the project's data with roles that bypass row level security, and gives agents free SQL tools. To hold agents to what your row level security allows, give them a Postgres login role of their own. The **Database access** tab of the integration shows to the people who manage it.

:::steps
1. Open the Supabase integration, then its **Database access** tab.
2. Under **Database role**, choose the **Project** and the **Connection host**. The **Session pooler** works on every network; **Direct connection (IPv6)** works only over IPv6.
3. Choose the **Role**, type its **Password** and the **Database**, and click **Probe**. XTM One lists what it finds in the project, and the functions the role may execute. A role that bypasses row level security cannot be chosen.
4. Under **Functions agents may call**, allow the functions the agents need, then click **Save**.
:::

Agents then reach the data as that role, under its grants and row level security. The free SQL tools and the log query tool are withheld: agents list and call only the allowed functions. **Tables the role can still read directly** lists the tables the role can still select from: revoke that grant in Supabase so that the data goes through the functions only. To change the role, the host or the project, type the password again.

The database connection never goes through a relay: a Supabase integration routed through a relay refuses database calls. **Remove the role** brings back the Management API roles and the free SQL tools.

:::example[Let the triage agent read the SOC's Jira tickets]
The SOC of Grand Meridian Hotels tracks its incidents in Jira. Paul Garnier wants **Night shift triage** to find the ticket already open for an alert before it suggests a new one. Hélène Marchetti registered the organization's Atlassian app in the OAuth defaults, and Julien Bernard owns the SOC's service account in Jira.

Julien opens :menu[Tools & Integrations > Integrations], **New Integration**, **Atlassian Jira**:

- **Name**: `Jira SOC`
- **Description**: `Grand Meridian Jira site: the SOC incident project and its service desk queue.`
- **Authentication mode**: **OAuth**. The form reads **OAuth credentials pre-configured by admin**, so he enters no client ID.

He clicks **Create integration**, **Authorize** with the SOC service account, then **Test connection**: **Connection successful**. He shares **Jira SOC** with the group **SOC**, and confirms that its members will act with the service account.

Sophie Laurent binds **Jira SOC** to **Night shift triage** in **Tooling**, keeps only its search and read tools in the tool scope, and selects the incident project under **Scope(s)**, as guidance. The agent now quotes the open ticket in its triage notes, and cannot create, comment on or close one.
:::

## What's next

- [Create an agent](/xtm-one/build/agents/)
- [Reach on-premise tools through a relay](/xtm-one/build/relays/), for a service inside your network.
- [Give agents recurring work](/xtm-one/use/work-items/), with assignments that react to an integration's events.
