---
title: Set up your profile and API keys
description: Set your XTM One profile and second factor, check recent sign-ins, save your usual deck template, choose your default agent, review agents' memory, create API keys and manage AI clients' access.
doc_type: how-to
products: [xtm-one]
personas: [cti-analyst, developer, ai-builder]
owner: docs-xtm-one
last_reviewed: 2026-12-31
migrated_from:
  - xtm-one:/usage/my-profile/
---

**My Profile** is where you shape XTM One for yourself, apart from the platform's shared **Settings**: your name and time zone, a second factor at sign-in, your recent sign-ins, the template of the decks you ask for, the AI agent that answers you by default, what agents remember about you, your quota, and the API keys and MCP endpoint that let your own scripts and AI clients work with XTM One as you. Open it from your user menu, at the top right: **My Profile**. The most useful first changes are your time zone and your default chat agent.

::diagram{id=xtm-one-profile-tabs}

## Your account

The **Profile** tab holds your name, title, email, time zone, theme, language and how you sign in.

- **Timezone**: every time the platform shows you reads in it, and the agents and the schedule cards use it, so that "tomorrow at 9:00" means 9:00 where you are. Set it first: **Detect** fills in your browser's. While it is not set, times read in your browser's time zone, and agents use UTC.
- **Converted times**: in lists, traces and runs, a time your time zone moves away from UTC shows in the accent color with a dotted underline, so you never take it for the stored one. Hover or focus it: its tooltip gives the stored instant ("UTC time: 2026-04-12 07:30:00 UTC") and the zone it is shown in, "the time zone of your profile" or "your browser's time zone: set yours in your profile".
- **Email**: shown, never edited here. OpenCTI, OpenAEV and OpenCRQ find your account by this address, so only an administrator changes it; while you edit your profile, the field reads "Your email identifies you on the other platforms: an administrator changes it." See [Change the email of an account](/xtm-one/concepts/access/#change-the-email-of-an-account).
- **Password**: shown with a local account. With single sign-on, your identity provider manages it.
- **Work items waiting for you**: the notification bell lists each work item waiting for your decision until you answer it. Turn off **Notify me of work items waiting for me** to take them out of the bell only: the notice of the home dashboard and the **Waiting for me** view of :menu[Work > Tasks] still list them.
- **Reply suggestions**: once an agent has answered you in the chat, the platform's routing model proposes your likely next message, greyed out in the message box. The Tab key puts it in the box, typing or the Escape key dismisses it, and nothing is sent until you press Enter. **Suggest my next message** is on by default; turn it off and no suggestion is generated for you. None appears either while your administrator has turned **Reply suggestions** off or set no routing model (see [AI and models](/xtm-one/administer/settings/#ai-and-models)).
- **Companion**, for administrators only: turn on **Show the companion**, off by default, and pick a pet. The pet sits in the bottom right corner of every page and shows what Platform Health, the platform's built-in supervisor, and your runs are doing: "A run is waiting for your approval.", "A proposal is ready for your review.", or a run that did not go through. Click it to open its bubble: the open findings of Platform Health ("No open finding.", or how many critical findings or warnings are open), a button to :menu[Administration > Platform Health], named after Platform Health ("Open Platform Health" unless your administrator renamed it), and **Hide**, which turns the companion off until you turn it on again here.

### Turn on two-factor authentication

:::steps
1. On the **Profile** tab, under the password area, click **Set up**. A QR code appears.
2. Scan it with your authenticator app. If you cannot scan, choose **Enter the key manually** and type the key it shows.
3. Type the six-digit code your app shows, and click **Enable two-factor**.
4. Save the 10 recovery codes XTM One shows. This is the only time they appear: each one signs you in once, in place of your app, and nobody can retrieve them for you.

::screenshot{id=xtm-one-profile-two-factor alt="The Two-factor area of the Profile tab: Not enabled, with the Set up button that starts it."}
:::

From then on, signing in asks for the code after your password, or after your identity provider: the second factor applies even when your company's provider does not enforce one. One code screen completes one sign-in, checks five codes at most and stays valid five minutes: past them, it reads **Your verification session has expired. Please sign in again.**, and **Back to sign in** starts over. **Use a recovery code**, on the code screen, signs you in without your phone. **Recovery codes**, then **Generate new codes**, replaces your recovery codes. **Disable**, then **Disable two-factor**, asks for a current code (or a recovery code), plus your password when you have a local account; with single sign-on, the code alone. If you lose both your phone and your codes, ask an administrator to reset your enrollment.

### Check your recent sign-ins :ee[]

The **Recent sign-ins** card of the **Profile** tab lists your last successful sign-ins to XTM One, the most recent first, so that you can spot one you did not make. It requires the Enterprise Edition. Each line gives the date and time, in your time zone, and how you signed in:

- **Password**: with your email and password, or right after you set your password from a reset link.
- **SSO (OpenID Connect)** or **SSO (SAML)**: through your company's identity provider, or through the XTM Hub (listed as OpenID Connect).
- **XTM One Desktop**: you confirmed the sign-in of the desktop app on a machine. The browser sign-in it followed shows too.
- **Password (MCP authorization)**: you signed in to let an MCP client, such as Claude Desktop, use XTM One as you.

With two-factor authentication on, a sign-in is listed only once you typed the code. The card shows your last 5 sign-ins, unless your administrator set another number, up to 50; it disappears when they set 0 (see [Show people their recent sign-ins](/xtm-one/administer/sso/#show-people-their-recent-sign-ins)). When you do not recognize a sign-in, tell your administrator, who finds it in :menu[Administration > Audit logs]; with a local account, change your password too.

::screenshot{id=xtm-one-profile-recent-sign-ins alt="The Recent sign-ins card of Camille Roux's Profile tab: her last sign-ins, each with its date and time and the method Password, under the line asking to contact the administrator about one she does not recognize."}

:::example[Spot a sign-in Camille did not make]
On Monday 13 April 2026, Camille Roux, CTI analyst at Grand Meridian Hotels, opens **My Profile** after the weekend. Her **Recent sign-ins** card lists a **Password** sign-in on Saturday 11 April at 03:12, when she was not working. She changes her password on the **Profile** tab, then sends the date and time to Hélène Marchetti, who reads the matching entry in :menu[Administration > Audit logs].
:::

### Choose your usual presentation template :ee[]

When you ask an assistant for a deck in a chat and you can see several presentation templates, it asks which one to use (see [Create a deck](/xtm-one/use/presentations/#create-a-deck)). Save the template you always use on the **Usual presentation template** card of the **Profile** tab, and your new decks take it without the question. Presentations need the Enterprise Edition.

:::steps
1. On the **Profile** tab, find the **Usual presentation template** card.
2. In **Template**, pick the template. Each one lists the themes it supports, **Dark**, **Light** or both.
3. In **Theme**, keep **The template's own theme**, the one the template opens in: the line under the field names it, such as "This template's own theme is Light.". Or pick **Dark** or **Light**, among the themes the template supports.

::screenshot{id=xtm-one-profile-usual-presentation alt="The Usual presentation template card of Hélène Marchetti's Profile tab: the Template Grand Meridian briefing, and the Theme on The template's own theme, with the line saying this template's own theme is Light."}
:::

Each choice saves at once, with no save button; when it cannot, **Your usual presentation template was not changed** appears. From then on:

- **In a chat**, a new deck takes your template and theme, and the assistant says which ones it used: change them on the deck (**Edit slides**, **Deck**) or here. A template you name in your message wins for that deck, and so does a theme you ask for. Tell the assistant to choose, and it picks the template.
- **New presentation**, in :menu[Work > Presentations], opens on your template and theme, and no longer offers **Let my assistant ask me in the chat**.
- **Automations** keep the platform's default template, set by an administrator.

Telling an assistant "always use Grand Meridian briefing, in light" saves the same two fields. **Ask me each time**, at the top of the **Template** list, forgets your template: the assistant asks again whenever you can see several templates. A theme saved with **Ask me each time** applies to the template you choose in the chat, when that template supports it. Picking another template drops a saved theme it does not support.

When your saved template is deleted or no longer shared with you, the card reads "Your saved template no longer exists, or is no longer shared with you. Choose another one: until then, you are asked in the chat.", and the assistant tells you so before asking. A template that no longer supports your saved theme reads "Your saved template does not support your saved theme." in the same way: pick another theme.

:::example[Stop being asked for the crisis cell's template]
On 12 April 2026, Hélène Marchetti, CISO of Grand Meridian Hotels, answered `Grand Meridian` when **Crisis briefer** asked which template to use for the crisis cell's deck. She builds every deck of the cell in it, printed in light. She opens **My Profile** and, on the **Usual presentation template** card, picks **Grand Meridian briefing** in **Template**; **Theme** stays on **The template's own theme**, which reads "This template's own theme is Light." The next week, she asks **Crisis briefer** for the cell's update: the deck appears in the Grand Meridian briefing template without the question, and the assistant says it used her saved template.
:::

### The General Assistant's tools

**General Assistant Tools** shows on the **Profile** tab only while the **General Assistant** answers you by default, with no other **Default Chat Agent** chosen. There, override for yourself the built-in tools, integrations, MCP servers, custom tools and knowledge bases it uses; **Reset to defaults** brings back the platform's. You can add only what you could connect to an agent of your own. On XTM One, your default agent starts as the **CTEM Assistant**, so the section stays hidden until you pick **General Assistant**: see [Choose the agent that answers you](#choose-the-agent-that-answers-you).

## Choose the agent that answers you

On **Channels & Bots**:

- **Default Chat Agent**: the agent that answers your web chat conversations by default. On XTM One, it starts as the **CTEM Assistant**. When the agent you chose is no longer one you can chat with (deleted, disabled, closed to chat or no longer shared with you), the field reads **Unavailable agent**: pick another one.
- **External Channels**: for each messaging bot your administrator connected, the agent that answers your private conversations with it, or **Default routing**. Group channels follow the routing an administrator set: see [Talk to agents from your messaging apps](/xtm-one/administer/channels/).

**Agent Accounts** lists the accounts that let agents act in a channel under their own name: see [Give an agent its own account in a channel](/xtm-one/administer/channels/agent-accounts/). **Tool approvals** appears when tool approvals apply to you: it lists the choices you made, so you can take one back.

## Review what agents remember

The **Memory** tab shows what XTM One remembers about you, in two parts:

- **Cross-Agent Profile**: facts about you only, such as your name, role, time zone, language, writing preferences and key contacts. Every agent reads it.
- **Per-Agent Memory**: what each agent noted while working for you, such as a pending review or a triage rule. No other agent reads it. A note about something that can change is shown to its agent as unverified, with its date, and dropped after 72 hours.

**Clear**, on the **Cross-Agent Profile** card, clears it once you confirm with **Purge Profile**. **Clear** on an agent's card clears what it remembers, and the notes its work left in your profile. **Purge All** resets everything. Check this tab when an agent remembers something you no longer want it to.

### Opt out of Platform Health

Platform Health, the platform's built-in supervisor, improves the agents their managers opted in. To do so, it reads their memories and the content of their conversations, yours included. Excerpts become evaluation cases, unredacted, that the agent's managers and the administrators can see. You can keep your own content out of it.

:::steps
1. On the **Memory** tab, find the **Platform Health** card. Under **Opt out of Platform Health**, it reads "Your memories and conversations with opted-in agents may be read."
2. Turn on **Opt out of Platform Health**.
3. Confirm with **Opt out**.

::screenshot{id=xtm-one-profile-health-opt-out alt="The Platform Health card of the Memory tab: Opt out of Platform Health, still off, with the line saying your memories and conversations with opted-in agents may be read, and the notice on what Platform Health reads and who sees it."}
:::

The card then reads "Platform Health reads none of your memories and conversations.", and the evaluation cases already built from them are deleted at once. Turning the switch off again lets Platform Health read your content from then on, but does not bring the deleted cases back. Whether an agent is opted in is decided on its page: see [Let Platform Health improve it](/xtm-one/build/agents/#let-platform-health-improve-it).

:::example[Keep guest records out of the evaluation cases]
In May 2026, Sophie Laurent opts the **Velvet Harbor watcher** in to Platform Health. Camille Roux, CTI analyst at Grand Meridian Hotels, has pasted the names of guests whose records Velvet Harbor took into her conversations with the watcher. She opens **My Profile**, tab **Memory**, turns on **Opt out of Platform Health** and confirms with **Opt out**. Platform Health no longer reads her memories and conversations, and the cases built from them are gone. It goes on improving the watcher from the conversations of the colleagues who did not opt out.
:::

## Check your quota

The **Quotas** tab shows your agentic executions against your limit for the period, and where the limit comes from: a rule for you, a rule of your group, or the platform default. When your limit is the platform's shared pool, the gauge shows the whole platform's usage, including requests with no account behind them.

Your quota counts what you start, whoever owns the agent: each answer in the chat, each run you start by hand, from the browser extension or with an API key, and the work it hands on to other agents. When a colleague chats with an agent you own, the answer counts against their quota, not yours. The runs nobody starts, such as the schedules, webhook calls and events of the agents you own, count against your quota as their owner. An administrator can move those runs to the person they charge the agent to. The cost of every use of an agent you own counts for your department, unless an administrator charges it to another person.

When you own an agent, or an administrator moved an agent's quota to you, the notification bell tells you once your quota passes 80 % for the period, and again once it is spent, with the agents that used most of it. Once it is spent, you cannot start agents, and the schedules and events that count on your quota start nothing, until it resets or an administrator raises it. When a run counts against someone else's quota, such as the owner's, and that quota is spent, you read that the quota this agent is charged to is spent, and are asked to contact the agent's owner or an administrator. See [Whose quota a run counts against](/xtm-one/use/run-budgets/#whose-quota-a-run-counts-against). How much one run may spend is a separate limit: see [Set what one agent run may spend](/xtm-one/use/run-budgets/).

## Create an API key

An API key lets a script or a tool call XTM One as you. It can never do more than your account, and loses what your account loses. Creating one takes the **Create API keys** capability, which everyone holds until an administrator narrows the roles; without it, XTM One refuses the key and names the missing capability. See [Choose what each person may create](/xtm-one/concepts/access/#choose-what-each-person-may-create).

:::steps
1. Open the **API Keys** tab and click **Create Key**. The **New API key** dialog opens.
2. Give it a **Name** that says where it is used.
3. Under **Surfaces**, choose where it may be used: **Platform API** (the REST API under `/api/v1`) and **MCP endpoints** (your agents as MCP tools, and the platform MCP servers). A request elsewhere is refused with `403`.
4. Under **Access**, choose **Read-only** for a key that must never change anything: on the REST API it sends only `GET`, `HEAD` and `OPTIONS` requests; on the MCP endpoints it calls only the tools that read.
5. Optionally, **Limit to specific agents**: the key then reaches only those agents, and nothing else of the platform.
6. Under **Expiry**, choose 7, 30 or 90 days, a year, or a date. **No expiry** is offered only while your administrator has set no maximum lifetime.
7. Optionally, under **Limits**, set its own **Requests per minute** and **Quota** per day or month, on top of your own quotas.
8. Click **Create key**, and copy it now: it is never shown again.

::screenshot{id=xtm-one-profile-api-key alt="The top of the New API key dialog: the Name, and the two Surfaces, Platform API (the REST API under /api/v1) and MCP endpoints, both on."}
:::

Each key in the list shows its prefix, what it reaches (**Full access**, or its surfaces and agents), its expiry, its use of its own quota and its last use. The pencil edits it; deleting it stops everything that uses it at once. You are notified 7 days and 1 day before a key expires. A key created before a maximum lifetime was set and outliving it shows **Beyond the maximum lifetime**: give it an expiry within the limit. A key with no rate limit or quota of its own can create other keys through the API, never one that reaches further than itself; a key with its own limits creates none.

## Connect your AI client to XTM One

The **MCP Endpoint** tab connects an external MCP client, such as Cursor or Claude Desktop, to XTM One:

- **Endpoint URL**, at `/mcp/user`, exposes your agents as tools. Choose which agents; with none chosen, every agent you can see is exposed.
- **Platform MCP Servers** gives the MCP server of each connected OpenCTI, OpenAEV or OpenCRQ platform, with its address, status and client configuration. A platform not registered yet shows **Not connected**. While the Platform Tools MCP Server is off, this card holds **Install in your client**, as soon as one platform is connected.
- **Platform Tools MCP Server**, when an administrator enabled it, exposes XTM One's own tools (agents, assignments, runs, traces, knowledge bases) to read and fix an agent from your client. Its **Install in your client** block downloads a package that installs one live server in **Claude Code**, **Claude Desktop** or an **Agent Plugins** client.

The client authenticates with one of your API keys, or opens an XTM One page in your browser where you sign in and authorize it. See [Use XTM One's own MCP servers from other clients](/xtm-one/build/platform-mcp-servers/).

XTM One's MCP endpoints speak version `2026-07-28` of the Model Context Protocol (MCP), where every request names its version and no handshake comes first. They also speak `2025-11-25`, `2025-06-18` and `2025-03-26`, which a client opens with the `initialize` handshake. A request that names no version is read as `2025-03-26`. The versions and answers are in the [MCP servers reference](/develop/apis/mcp/).

### End an application's access

The **Authorized applications** card, on the **MCP Endpoint** tab, lists the applications you authorized by signing in, such as Claude Desktop, so that you can end the access of one you no longer use or do not recognize. An application that uses one of your API keys is not listed: delete its key instead. Each line gives:

- **Application**: the name the application gives itself and, under it, **Published by** followed by the site that publishes its description, **Registered by an administrator** when an administrator gave it its client ID, or **Registered itself, not verified** when nothing vouches for that name.
- **Can reach**: the MCP servers that accept its access. **Your agents** is `/mcp/user`, **Shared agents** `/mcp/global` and **Platform tools** `/mcp/xtm`; OpenCTI, OpenAEV and OpenCRQ keep their names. **Everything offered over MCP**: the application named no server when it asked for access. **An unknown address**: it named an address XTM One does not serve.
- **Authorization sent to**: the address that received your authorization. `localhost` is an application on the computer you signed in from.
- **Authorized** and **Last used**: when you authorized it, and when it last used its access. The last used comes first.

An application that does not renew its access for 30 days leaves the list, and so does one whose registration an administrator removed. One you authorized before the list existed appears the next time it renews its access.

:::steps
1. On the **MCP Endpoint** tab, find the application in **Authorized applications**. **Search applications** finds it by name, site or address; the **Can reach** filter keeps the applications that reach one server.
2. Click **End access** on its line. The **End this access** dialog warns that the application is signed out at once and must ask for your authorization to connect again.
3. Confirm with **End access**. The message **Access ended** appears.
:::

From then on, XTM One refuses every token the application holds for you. Your other applications, your sessions and your API keys keep working, and so does the same application for your colleagues. To use it again, connect it again: it asks for your authorization. **This access had already ended** means it no longer had one. An administrator who impersonates you cannot end an access. Each ended access is recorded in the [audit logs](/xtm-one/administer/audit-logs/), as a **Revoke** on your account. Signing out of XTM One ends none of these accesses.

Administrators can end some of them without you, with the MCP client options of **Security options**, in :menu[Administration > Settings], tab **Access and security**: on a password change, 90 days after you authorized an application that registered itself or that an administrator registered, or when the application named no server. An application whose description a site publishes always asks for your authorization again 90 days after you gave it. See [Access and security](/xtm-one/administer/settings/#access-and-security).

## Stop your agents at once

Your user menu also holds **Emergency stop**: it cancels every agent activity that runs for you and pauses your assignments. You confirm by typing the code the dialog shows. **Resume my activity**, in the same menu, or **Resume** on the red banner, lifts it. See [Stop every agent at once](/xtm-one/administer/emergency-stop/).

:::example[Set up Camille's profile and a read-only key for her notebook]
On 12 April 2026, Camille Roux, CTI analyst at Grand Meridian Hotels, opens **My Profile**:

| Where | Value |
| --- | --- |
| **Profile**, **Timezone** | `Europe/Paris` |
| **Profile**, two-factor | **Set up** with her authenticator app, recovery codes saved in the company password manager |
| **Channels & Bots**, **Default Chat Agent** | **Velvet Harbor watcher** |
| **Channels & Bots**, agent for Slack | **Velvet Harbor watcher** |

From then on, a run of the watcher that started at 07:30 UTC shows 09:30 in her lists, with a dotted underline: Paris is at UTC+02:00 in April, and the tooltip gives the UTC time.

She then creates a key for her analysis notebook, which reads her conversations with **Velvet Harbor watcher**:

| Field | Value |
| --- | --- |
| **Name** | `CTI notebook, read-only` |
| **Surfaces** | **Platform API** |
| **Access** | **Read-only** |
| **Limit to specific agents** | **Velvet Harbor watcher** |
| **Expiry** | 90 days |
| **Requests per minute** | `30` |

She copies the key once into her notebook's secret store. The notebook reads the conversations with the agent; any `POST` it sends, and any request about another agent, is refused.
:::

## What's next

- [Get answers from an agent in the chat](/xtm-one/use/chat/), with your default agent.
- [Use XTM One's own MCP servers from other clients](/xtm-one/build/platform-mcp-servers/), to connect Cursor or Claude Desktop.
- [Configure single sign-on](/xtm-one/administer/sso/), for how you sign in.
