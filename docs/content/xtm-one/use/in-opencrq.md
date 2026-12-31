---
title: XTM One in OpenCRQ
description: What XTM One does in OpenCRQ, from Ask Ariane and its approvals to the CTEM Command Center, the XTM One emblem and the MCP server, with whose rights an agent works, and what each edition brings.
doc_type: explanation
products:
  - xtm-one
  - opencrq
personas: [risk-manager, admin, ai-builder]
owner: docs-opencrq
last_reviewed: 2026-12-20
---

XTM One is the AI of the XTM platform, and OpenCRQ cannot run without it: OpenCRQ registers with XTM One when it starts, and the XTM license XTM One returns decides its edition. In OpenCRQ, XTM One answers your questions about risk in the **Ask Ariane** assistant, asks your approval before an agent changes something when a tool requires it, and lets your own AI client work with OpenCRQ through its MCP server. Each time, an XTM One AI agent works with OpenCRQ as you. XTM One also opens the **CTEM Command Center** of the XTM platform, shows where an asset, a CVE, a finding or a threat of OpenCRQ lives across the platform, and lists the CTEM cases it holds on the endpoints of a supplier. This page explains how the pieces connect, what each edition brings, and what an agent can reach.

::diagram{id=xtm-one-in-opencrq}

## What the AI does for your work

| Your goal | Where | Edition |
| --- | --- | --- |
| Ask why a scenario costs what it costs, or draft a new one | **Ask Ariane**, in the top bar | Enterprise |
| Let an agent change OpenCRQ, after your approval | The approval prompt of **Ask Ariane** | Enterprise |
| See the exposure of the whole XTM platform, beyond risk in money | **CTEM Command Center**, in the top bar | Community |
| Find an asset, a CVE, a finding or a threat in XTM One, OpenCTI and OpenAEV | The XTM One emblem, in the header of its page, and the marks of its row in a list | Community |
| Follow the CTEM cases on the endpoints of a supplier | The **XTM One** tab of the supplier | Community |
| Query or update OpenCRQ from Cursor, Claude Desktop or your own agent | The **XTM One MCP server** card of your profile | Community |

Every answer is written by a language model and can be wrong. Check a figure an agent gives against the scenario's own page before you put it in front of a board.

## Ask Ariane, the assistant :ee[]

:::note
Ask Ariane requires the Enterprise Edition of OpenCRQ, which comes from the XTM license XTM One returns for your platform. In the Community Edition, the **Ask Ariane** button shows with an **EE** chip, and opens **Ask Ariane is an Enterprise Edition feature** instead of the chat. An administrator who can manage the platform also gets **Install the license in XTM One**. The button shows only once OpenCRQ is configured with XTM One.
:::

**Ask Ariane**, in the top bar, opens a chat with an XTM One agent about the risk data of your tenant. The panel opens at the side of the page, where you can widen it, or floating. The page of a supplier also offers the assistant among its actions, as the XTM One icon alone, **Ask Ariane - AI assistant** on hover: it opens or closes the same panel at the side of the page, and in the Community Edition opens the same Enterprise Edition notice, without the chip. It suggests a few questions to start from: **Summarize our compliance posture**, **Which controls have the biggest maturity gaps?**, **Help me draft a new risk scenario** and **Explain the financial impact of this risk**.

What the assistant knows when you ask:

- **The page you are on.** OpenCRQ sends the address of the page, without its query, so "Explain the financial impact of this risk" on a scenario is about that scenario.
- **The files you attach.** They go to XTM One with your message.

Everything else, the assistant reads from OpenCRQ as you, with the tools of its agent. An answer can also produce a slide deck, a report or a video, which you download from its card. Your browser never talks to XTM One directly: OpenCRQ relays each message, with a short-lived token it signs for you.

The panel also follows the turns another tab of OpenCRQ starts in the conversation, and its own turn once its stream drops or goes silent in a background tab. It reads them through OpenCRQ from `GET /api/v1/platform/chat/conversations/<id>/events` of XTM One, which answers only for a conversation of your own. XTM One 1.261215.2 and later, such as 1.261230.0, the version this documentation describes, serve that route. XTM One 1.261214.0 serves it only to its own interface: OpenCRQ passes the refusal on, and the panel follows no conversation. See the [Compatibility matrix](/deploy/upgrade/compatibility/).

An answer stops when the connection of the panel drops: a reload, a network cut, or a proxy that closes it. OpenCRQ 0.261227.0 stops a turn only by closing its stream, so XTM One cannot tell a lost connection from **Stop**. XTM One 1.261230.0 keeps what the agent had written, followed by "This answer was stopped before it was finished: Stop was pressed, or the chat lost its connection. Send your message again to get a full answer." Send your message again. A tab in the background that stays connected keeps its answer: XTM One waits for it. See [Publish the platforms over HTTPS](/deploy/install/reverse-proxy/).

The agent that answers is the one XTM One binds to the assistant of OpenCRQ. When OpenCRQ registers, it declares the tasks its screens ask XTM One for, and an XTM One administrator binds agents to each; the one with the highest priority answers first. In this version, OpenCRQ declares one task, the assistant (`global.assistant`), which **Ask Ariane** calls: the agents bound to it are the ones that answer. See [Choose which agent answers each AI feature](/xtm-one/administer/intents/).

### Approve what the assistant does

An XTM One administrator can make tools ask before they run, such as every tool that changes OpenCRQ. When the agent wants to run one, the answer stops, and the panel shows the tool and the values it would use, with what each one means. Nothing runs until you answer, in one of three ways:

| Answer | Effect |
| --- | --- |
| Approve it once | The tool runs. The next call asks again |
| Decline it | The tool does not run. Give a reason: the agent receives it and adapts |
| Approve it from now on | The tool runs, and stops asking you, including in runs nobody watches, such as scheduled ones |

Reloading the page keeps the question: the panel reads again what the agent is waiting for. OpenCRQ tells XTM One it can ask you only while it runs the Enterprise Edition. In the Community Edition there is no panel to ask in, and an XTM One administrator decides alone whether the tools of OpenCRQ run.

## What an agent can reach, and with which rights

An agent never holds an OpenCRQ account of its own. Each call carries your identity:

:::steps
1. When you send a message, OpenCRQ signs a short-lived token that names your email address, and passes your message to XTM One with it.
2. XTM One runs the agent as the XTM One account with that email. When the agent needs data, XTM One calls the OpenCRQ API with a token it signs for that XTM One account.
3. OpenCRQ checks the signature against the keys XTM One publishes, finds the account tied to that XTM One account, and applies its tenants and capabilities.
:::

The consequences:

- **An agent sees what you see**, in the tenants you belong to.
- **An agent changes only what you could change.** The **OpenCRQ Assistant**, which answers **Ask Ariane** first, and the **CTEM Assistant** have every OpenCRQ tool of XTM One; the **XTM-One Assistant**, also offered, has none. These tools read and change risk scopes, primary and supporting assets and their evidence, risk scenarios, their loss estimates and threat event frequency, financial profiles and risk tolerance, controls and their postures, compliance assessments and their answers, and the engine settings; they run a simulation; they create and change treatment plans and their moves; they read budget reviews, findings and threats; they configure and run connectors, and cancel or retry background jobs; and, for an administrator, they manage users, groups, roles and tenants. A tool your capabilities do not allow fails as you would.
- **The MCP server has fewer tools.** Your own AI client, through `/mcp/opencrq`, gets no tenant, user, group or role administration, no service accounts, no engine or threat relevance settings, and no connectors. It cannot cancel or retry background jobs, and reads treatment plans without creating or changing them. See [Tools of the OpenCRQ server](/develop/apis/mcp/#tools-of-the-opencrq-server).
- **Your OpenCRQ account must be tied to your XTM One account.** OpenCRQ ties them the first time you sign in to OpenCRQ through XTM One: an account an administrator added for your email address waits for that sign-in, even when you already had an XTM One account (see [Add people to the tenant](/opencrq/administer/users-and-roles/#add-people-to-the-tenant)). OpenCRQ then matches an agent's calls to that account, never to an email address. A person whose XTM One account is tied to no OpenCRQ account gets no data. OpenCRQ's super administrator is the account of XTM One's `ADMIN_EMAIL` (`XTM_ADMIN_EMAIL` in xtm-docker), who signs in to OpenCRQ through XTM One. Another XTM One administrator gets no right in OpenCRQ from that role: see [Sign in to OpenCRQ](/deploy/configure/opencrq/#sign-in-to-opencrq).
- **What leaves OpenCRQ** is your message, the address of the page, the files you attach, and what the agent reads through the API. XTM One sends them to the language models its administrator configured.

## CTEM Command Center

**CTEM Command Center**, the radar icon of the top bar, opens XTM One in a new tab, on the exposure posture across the modules of the XTM platform. It works in the Community Edition, as soon as OpenCRQ is configured with XTM One.

## Find an object across the XTM platform

The header of an asset, of a CVE, of a finding and of a threat starts its row of actions with the XTM One emblem. Its mark is purple when at least one module of the XTM platform holds the object, grey otherwise. Select it to open the **Across the XTM Platform** panel: a section for XTM One on an asset, and on a finding only when XTM One pushed it, then one for OpenCTI and one for OpenAEV, each with a chip such as **Found**, **Not found** or **No access**. OpenCTI or OpenAEV, when the tenant is not connected to it, has a section only for a member with **Manage Security**, which reads **Not connected**. A section that found the object opens it there with **Open in XTM One**, **Open in OpenCTI** or **Open in OpenAEV**. The emblem works in the Community Edition.

On a finding, OpenCTI and OpenAEV are looked up by its CVE, or by its technique for a technique finding. A finding XTM One pushed adds the section of XTM One first. It reads **Found**, with the type **Finding**, and **Open in XTM One** opens the finding in XTM One. Below it, a count such as "2 cases" heads the CTEM cases the finding joined, each opening the case in XTM One in a new tab. OpenCRQ reads these cases as you, with the short-lived token it signs for you, and lists none when XTM One does not answer within 5 seconds. Reading the finding and its cases in XTM One needs a CTEM capability or the admin role there: see [Read everything a source reports about a finding](/xtm-one/use/ctem-finding/). XTM One 1.261215.2 and later, such as 1.261230.0, the version this documentation describes, serve both. XTM One 1.261214.0 serves neither the page of a finding nor its cases: **Open in XTM One** lands on **Page not found**, and no case is listed. See [See the CVE in OpenCTI and OpenAEV](/opencrq/use/attack-surface/findings/#see-the-cve-in-opencti-and-openaev).

The lists of OpenCRQ show the same look-up as marks beside the name of a row: one small mark for each module that holds the object, nothing for a module that does not. The **Assets** list marks XTM One, OpenCTI and OpenAEV on each asset. The list of threats, the relevant threats of a scenario and the **Unique findings** view of **Findings**, for a CVE, mark OpenCTI and OpenAEV. Hover over a mark for a preview of the object there; select it to open the object in that module. An asset that came from OpenAEV, such as a repository without a hostname, carries the OpenAEV mark from its source link, whatever the look-up answers. A module the look-up cannot read, or the tenant is not connected to, adds no mark: the list never shows an error for it.

Each module is read as you, through XTM One:

- **XTM One**: OpenCRQ looks the asset up in the CTEM inventory of XTM One with the short-lived token it signs for you, as for **Ask Ariane**. The section shows what your XTM One account can read there, with the **Criticality** and **Category** XTM One gives the asset.
- **OpenCTI and OpenAEV** trust the tokens XTM One signs, not those of OpenCRQ. OpenCRQ exchanges your token at XTM One for one addressed to the module, which XTM One gives only for a module registered with it under that address. The module then applies the rights of your account there, the one with your email address. When XTM One refuses, the section reads **No access** and says whom to ask: the module is not linked to the platform's XTM One, or it has no account for your email.

This needs two routes of XTM One: the token exchange, `POST /xtm/auth/exchange`, and the look-up of its inventory, `POST /api/v1/inventory/assets/lookup`. XTM One 1.261214.0 and later, such as 1.261230.0, the version this documentation describes, answer both. XTM One 1.261210.1 answers the look-up only at `POST /api/v1/organization-context/assets/lookup`, where OpenCRQ 0.261210.0 and earlier call it, and which XTM One 1.261214.0 and later no longer answer. OpenCRQ 0.261216.0 and later, such as 0.261227.0, the version this documentation describes, call the new path. With OpenCRQ 0.261216.0 or later and XTM One 1.261210.1, or OpenCRQ 0.261210.0 and XTM One 1.261214.0 or later, the section of XTM One reads **Unavailable**, and the **Assets** list shows no XTM One mark. The sections of OpenCTI and OpenAEV keep working. An older XTM One, such as 1.261119.1, has neither route: the section of XTM One and those of the connected modules then read **Unavailable**, except the one of the module the object came from, such as OpenCTI for a threat of its stream, which reads **Found** from that source. See the [Compatibility matrix](/deploy/upgrade/compatibility/) and [XTM One 1.261214.0](/deploy/upgrade/breaking-changes/#xtm-one-1-261214-0). What each section says, and how OpenCRQ finds an asset without a hostname, is in [See the asset in XTM One, OpenCTI and OpenAEV](/opencrq/use/attack-surface/assets/#see-the-asset-in-xtm-one-opencti-and-openaev).

OpenCRQ answers the same look-up the other way round, through its procedure `xtm.lookup`: OpenCTI and OpenAEV ask it whether it holds a threat, a CVE or an asset they show. XTM One can also ask for a finding it pushed, by the key it pushed the finding under, `xtm_one:<source>:<XTM One finding id>`: OpenCRQ answers with the address of the finding's page in OpenCRQ, and no other fact. XTM One 1.261215.2 and later, such as 1.261230.0, the version this documentation describes, ask for a finding they pushed when the finding's page opens, and link that page to the finding in OpenCRQ: see [Open the same finding in OpenCRQ or OpenAEV](/xtm-one/use/ctem-finding/#open-the-same-finding-in-opencrq-or-openaev). XTM One 1.261214.0 never asks for its findings, so none of its pages links to a finding of OpenCRQ.

## Follow the CTEM cases on a supplier's endpoints

The **XTM One** tab of a supplier, in **Suppliers**, lists the CTEM cases XTM One holds on the supplier's endpoints, under **CTEM cases on its endpoints**: for each case, its title, the **Endpoint** it names, its **State**, **Priority**, **Owner** and the date it was **Opened on**, with a link to open the case in XTM One. The header of the supplier counts the open ones, the cases not yet resolved, mitigated or accepted, as **Open CTEM cases in XTM One**. The tab works in the Community Edition.

XTM One knows no supplier, so OpenCRQ asks XTM One for the cases on each endpoint by its name, as you, with the short-lived token it signs for you: the tab shows the cases your XTM One account can see. The **Owner** is the CTEM owner of the case in XTM One, the person who routes it, not the asset owner nor the device user of the endpoint. OpenCRQ shows the member of the tenant whose account is tied to that person's XTM One account. The column stays empty for a case a team owns, and for an owner with no such member. OpenCRQ asks for the first 20 names of endpoints at most; when some names go unasked, or an endpoint holds more cases than OpenCRQ reads, the tab says that XTM One holds more cases than the list shows. When one of these reads fails, the tab shows no partial list: it reads **XTM One could not be read, so the CTEM cases on this supplier's endpoints are unknown. Try again later.** A supplier without endpoints has no case to show: XTM One finds its cases by the endpoints they name.

## Use OpenCRQ from your own AI client

XTM One exposes OpenCRQ to any client of the Model Context Protocol (MCP), such as Cursor, Claude Desktop or an agent your team builds. The client works with frameworks, controls, assessments and risk scenarios, as you. It works in the Community Edition, and nothing is installed in OpenCRQ: the server answers as soon as the platform is registered, while AI is switched on in XTM One and its administrator has not turned off **Platform MCP Servers** in :menu[Administration > Settings > Integrations > MCP Endpoint].

On your profile, the **XTM One MCP server** card gives the address where XTM One serves the OpenCRQ tools, ending with `/mcp/opencrq`, with **Copy MCP endpoint URL**: paste it in the client. The client authenticates with a personal API key you create in XTM One, passed as a bearer token. **Manage in XTM One** opens the MCP page of your XTM One profile: the connection status and a client configuration to copy. Its **Authorized applications** card lists the clients you allowed by signing in, where you end the access of one you no longer use. A client that uses an API key is not listed there: delete its key instead.

::screenshot{id=opencrq-xtm-one-mcp-card alt="The XTM One MCP server card of the OpenCRQ profile, with the MCP endpoint URL of XTM One, its copy button and Manage in XTM One."}

:::example[Rank Grand Meridian's scenarios from Cursor]
Claire Morel, Grand Meridian's cyber risk manager, prepares the budget review in Cursor. She creates a personal API key in XTM One, keeps it in the environment variable `XTM_ONE_API_KEY`, and adds OpenCRQ to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "opencrq": {
      "url": "https://xtm-one.example.com/mcp/opencrq",
      "headers": {
        "Authorization": "Bearer ${env:XTM_ONE_API_KEY}"
      }
    }
  }
}
```

Asked "Which risk scenarios cost us more than $100K a year?", Cursor calls the OpenCRQ tools with her rights, and lists Ransomware on the Booking Platform, $254K in Grand Meridian France, and Data Breach on Front-Desk Card Payments, $225K in Grand Meridian Spain. Data Breach on Guest Records, at $33K, stays below the line.
:::

## Govern AI on the platform

This part is for administrators: what XTM One requires of OpenCRQ, and who decides what agents do.

**XTM One is required.** OpenCRQ does not start without the address of XTM One, the registration token and its own public URL. It registers when it starts and every 5 minutes. Each registration also sends XTM One the health of the background jobs, one per kind of job and tenant, 200 at most, with the tenant's name. XTM One's Platform Health reads it, and opens **OpenCRQ job failing** for each kind of job whose last run ended in the dead-letter queue, while no new run of it is queued or running: see [Read the health of each module](/xtm-one/administer/platform-health/#read-the-health-of-each-module). When XTM One stops answering, nobody can sign in to OpenCRQ, and the people signed in lose it at most an hour after their last sign-in. **Ask Ariane** is unavailable while XTM One does not answer. When the first registration since the start fails, or registrations keep failing 10 minutes after the last success, OpenCRQ warns every signed-in user until a registration succeeds: one lost registration shows nothing. The warning's **Go to details** opens **Parameters**, in the **Settings** of OpenCRQ, where the **XTM One** card gives the state of the registration, the address of XTM One and, for a refused registration or an unreadable answer, what to check: see [Check the edition, XTM One and the usage telemetry](/opencrq/configure/parameters/#check-the-edition-xtm-one-and-the-usage-telemetry). An Enterprise Edition that XTM One's license granted lasts 7 days after its last answer, and ends sooner if OpenCRQ restarts: OpenCRQ then runs the Community Edition until XTM One answers again. A platform engineer sets the connection: see [Configure OpenCRQ](/deploy/configure/opencrq/#xtm-one).

**The edition follows the XTM license.** OpenCRQ takes its license from XTM One, and none can be installed in OpenCRQ: a Filigran license an earlier version installed keeps working until it expires. At each registration, XTM One returns the XTM license that covers the platform, if any, and OpenCRQ verifies it: the Enterprise Edition brings **Ask Ariane** and more than one tenant. A platform with no such license runs the Community Edition, with the CTEM Command Center, the XTM One emblem and the MCP server.

**Assets and findings XTM One pushes.** The API of OpenCRQ takes the assets and findings XTM One pushes into a tenant, at most 200 per call, and keeps them as XTM One's own record of each asset. In XTM One, an **Assets** sync to OpenCRQ pushes the assets of the inventory, and the OpenCRQ card of the **Destinations** tab of **Signals configuration** pushes the findings. When OpenCRQ does not answer a push of findings, or a gateway in front of it answers 502, 503 or 504, XTM One tries again after 2, 10 and 30 seconds. If OpenCRQ still does not answer, the run stops there without counting any finding as rejected, and the next run starts again from those findings. A run cut another way, such as by a failed read or a worker that stops, keeps every page of findings OpenCRQ accepted: the next run goes on after the last of them, not from the first finding. XTM One pushes only open findings. A finding its source then fixes, ignores or deletes is withdrawn at the next run that reads every finding. OpenCRQ then closes it, unless another of its sources still reports it.

A pushed asset names the asset owner XTM One holds, never its device user: OpenCRQ shows that name as the asset's **Person**, not its **Owner**. Its criticality is the level another source states or a person typed in XTM One, never a derived one. An **Assets** sync from OpenCRQ reads the criticality OpenCRQ derives from the primary assets an asset serves, and XTM One shows it as derived, but never sends it back as a declared level: see [Choose how records merge](/xtm-one/use/ctem-inventory/#choose-how-records-merge). XTM One's tags show on the asset beside the others, but the **Your tags** field of the asset's form leaves them out: they follow XTM One's pushes and cannot be edited by hand. With each asset, XTM One names the records of the integrations behind it, up to 32 (`sameAs`): OpenCRQ joins the asset to them first, then by its own rules, so a push does not duplicate a host, a web application, a repository or a laptop an integration already reports. When the records one pushed asset names already sit on two assets or more of OpenCRQ, such as the two assets a computer re-enrolled in Microsoft Defender left, one per device ID, OpenCRQ 0.261227.0, the version this documentation describes, merges those assets into one once the push is written, for good, and scores their findings again. It keeps them apart, with the warning `Assets one push names as the same kept apart` in its log, when another asset of the same push names one of them, when one of them holds the record of another asset XTM One pushed, or when their families of categories, hardware UUIDs or cloud resource IDs differ. See [Assets one XTM One push names as the same](/opencrq/concepts/asset-consolidation/#assets-one-xtm-one-push-names-as-the-same).

A finding names its CVE or, when it has none, the weakness in the scanner's words, which OpenCRQ files as a weakness finding on its asset: see [Read the weaknesses that name no CVE](/opencrq/use/attack-surface/findings/#read-the-weaknesses-that-name-no-cve). XTM One 1.261216.1 and later, such as 1.261230.0, also send the description the finding's source gave, up to 4,000 characters, and for a weakness the name XTM One shows for it, the source's words without the asset they end on. Each goes only to an OpenCRQ whose `supportingAssets.upsertPushedEvidence` takes it on a finding, as `description` or `name`: OpenCRQ 0.261227.0, the version this documentation describes, takes neither, as no version since 0.261216.0 did, so it keeps the CVE or the weakness alone. XTM One 1.261222.0 and later, such as 1.261230.0, also send the operating system of an asset and its version, with the assets and with the findings it pushes, each picked from the sources of the inventory by their precedence, and never a value of `unknown`. They go only to an OpenCRQ whose `supportingAssets.upsertPushedAssets` takes them, as `operatingSystem` and `osVersion`, as OpenCRQ 0.261227.0 does. On a machine, such as a host, a cloud resource or a network device, they fill the **Operating system** and **OS version** of the asset's **Machine** card as another source's would, and OpenCRQ keeps nothing of them for another category. OpenCRQ 0.261224.0 and earlier take neither, and get no operating system from XTM One. XTM One 1.261215.2 and later, such as 1.261230.0, push assets and findings only to an OpenCRQ whose `supportingAssets.upsertPushedAssets` takes `sameAs`, as OpenCRQ 0.261216.0 and later do, such as 0.261227.0. To OpenCRQ 0.261210.0 or earlier, XTM One refuses the sync, with a message that starts with `needs OpenCRQ with supportingAssets.upsertPushedAssets taking sameAs`, the OpenCRQ card reads **Not supported**, and neither the assets nor the findings reach OpenCRQ. See [Feed the inventory from your platforms](/xtm-one/use/ctem-inventory/#feed-the-inventory-from-your-platforms) and [Push the findings to the other modules](/xtm-one/use/ctem-signals/#push-the-findings-to-the-other-modules). How OpenCRQ merges such a record with those of the integrations is in [Assets XTM One pushes](/opencrq/concepts/asset-consolidation/#assets-xtm-one-pushes).

**Devices OpenCRQ cannot measure.** XTM One's evidence health pass reads the evidence OpenCRQ holds for its scenarios, and opens one CTEM case per cause for the gaps it finds, such as "Restore OpenCRQ coverage: OS version unreadable on 12 devices". The title counts the devices, not the signals: a newer reading of a device replaces its earlier one. The pass reads every tenant its account can access, the **Run as** user or else the owner of the integration. When it reads several, each tenant gets its own case per cause, its name in lower case after "OpenCRQ", such as "Restore OpenCRQ (grand meridian spain) coverage: OS version unreadable on 3 devices". A device leaves an OS version case once the XTM One inventory holds its version from another source, or once OpenCRQ reads the version itself. OpenCRQ counts a machine's version as read when any of its records reports one, the record XTM One pushes included: with OpenCRQ 0.261227.0, a device whose version XTM One pushes no longer reads as version unknown in OpenCRQ, and leaves the case at the next pass that finds its evidence up to date. See [How cases are built](/xtm-one/use/ctem-cases/#how-cases-are-built).

**Duplicate assets an AI agent merges.** XTM One's tool `dedupe_opencrq_supporting_assets`, which the **OpenCRQ Assistant**, the **CTEM Assistant** and the clients of the MCP server all get, calls `supportingAssets.dedupeAssets` of OpenCRQ as the person who asks, who needs **Manage Security** in the tenant. The tool tells the AI agent to run the dry run first, and to merge only once you confirm, since a merge cannot be undone. By default, OpenCRQ 0.261227.0 merges the groups an identifier proves, and leaves alone a group of machines that share nothing but a host name. The dry run tells the two apart. It counts the groups and duplicates it would merge, per category, and lists the 15 largest groups, each with the asset kept and up to 5 duplicates. Each duplicate names the identifier that joined it, such as `hardwareUuid`. The dry run then lists up to 20 groups left alone because only the host name matches, with up to 25 duplicates each. To merge one of them, confirm to the agent that its assets are one machine. The agent then names, by the asset each keeps, every group to merge: the groups it does not name stay apart, the proven ones included. XTM One sends that list as `survivorIds` only to an OpenCRQ whose procedure manifest lists it, as 0.261227.0 does. Otherwise it sends nothing and says why. See [Merge the duplicates already made](/opencrq/concepts/asset-consolidation/#merge-the-duplicates-already-made).

**In XTM One**, its administrators decide which agents answer the tasks of OpenCRQ, in which order, whether tools ask for approval, and how many agent runs each person may spend. The runs of an agent count for the person an administrator charges it to, else for its owner. The **OpenCRQ Assistant**, a built-in agent, counts for each person who asks **Ask Ariane**, unless an administrator charges it to someone. Another agent bound to the assistant spends the quota of the person it is charged to, else of its owner, whoever asks in OpenCRQ. Once that quota is spent, it answers nobody until the quota resets: see [Charge its quota and cost to another person](/xtm-one/build/agents/#charge-its-quota-and-cost-to-another-person). [XTM One in OpenCTI](/xtm-one/use/in-opencti/#govern-ai-on-the-platform) describes these settings for OpenCTI; they work the same way for every registered platform.

## What's next

- [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/), to judge what an agent says about a price.
- [Finish the setup of OpenCRQ](/deploy/configure/opencrq/#finish-the-setup-after-the-install), with its registration with XTM One.
- [XTM One in OpenCTI](/xtm-one/use/in-opencti/), the same AI in the threat intelligence platform.
- [XTM One](/xtm-one/), to build and govern the agents.
