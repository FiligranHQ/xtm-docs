---
title: Set up the platform in Settings
description: What each of the seven tabs of the XTM One Settings is for, in the order a first setup goes through them, and where each one is explained in detail.
doc_type: how-to
products:
  - xtm-one
personas: [admin, platform-engineer]
owner: docs-xtm-one
last_reviewed: 2026-12-30
migrated_from:
  - xtm-one:/administration/settings/
---

:menu[Administration > Settings] holds what applies to the whole platform: the profile of your organization that agents read, the fleets and agent runs, the integrations and channels, the AI models and the shared assistant, access and security, usage and quotas, and the platform's identity and license. Only administrators open it. This page says what each of its seven tabs is for, which ones a first setup goes through, and links the pages that explain each one in detail. Read [How access works in XTM One](/xtm-one/concepts/access/) first if you are new to the platform.

::diagram{id=xtm-one-administer-settings-tabs}

## Before you start

- Your account is an administrator. A user who is not sees no **Settings**, and every address under `/settings` takes them back home, except the former risk address `/settings/organization/profile/risk`, which opens the **Configuration** of :menu[CTEM > Cases] for whoever sees Cases.
- While AI is switched off, **AI and models**, the **Agent runs** and **CTEM stage agents** sections of **Agents and automations**, and the **Observability** section of **Usage and quotas** are read-only, and the prices of **Model pricing** cannot be saved. On Community Edition, prepare providers, users and groups now: nothing you configure is lost when the Enterprise Edition is activated. See [What each edition of XTM One brings](/xtm-one/administer/editions/).
- A value set by an environment variable shows an **Env** badge and cannot be changed here: change the variable and restart. The variables are in the [XTM One configuration reference](/reference/xtm-one/configuration/).

Each tab and each of its sections has its own address, such as `/settings/usage/observability`. The addresses of the former tabs (`/settings/parameters`, `/settings/models`, `/settings/channels`, `/settings/quotas`...) are no longer redirected: they show "Page not found". Update the bookmarks that still use them.

## Set up the platform

:::steps

1. In **Platform**, check the **Instance ID**. Install the license with **Install License** on the **Enterprise Edition** card of :menu[Administration > Filigran Experience], or connect an Enterprise Edition OpenCTI or OpenAEV. Choose the **Default language** under **Platform Language**, then click **Edit** on **Platform Branding** to set the platform's name, logo and colors.
2. In **AI and models** > **Models**, click **Add Provider**, validate it, and choose the platform default model. Choose the embedding model before anyone fills a knowledge base: changing the model or its dimensions later indexes every knowledge base again.
3. In **Access and security**, open **Authentication** and connect your identity provider. See [Configure single sign-on](/xtm-one/administer/sso/). To let it create and deactivate the accounts too, see [Provision accounts from Microsoft Entra](#provision-accounts-from-microsoft-entra).
4. Still in **Access and security**, open **Security audit** and select **Re-run**. Fix each `Critical` and `Warning` finding, or dismiss the ones you accept on purpose.
5. In **Usage and quotas** > **Quotas**, set the agentic limit per user, then the exceptions per group or per user.
6. In **Integrations** > **Channels & Bots**, connect the messaging apps your teams use. See [Talk to agents from your messaging apps](/xtm-one/administer/channels/).
7. In **Usage and quotas** > **Observability**, choose how long traces and audit log entries are kept, and whether traces keep the prompts and answers. In **Storage & retention**, choose how long the files people upload and agents create are kept.
8. In **Organization** > **Profile**, fill in the profile of your organization that agents read: name, size, sector and regions. Set the risk appetite and costs from :menu[CTEM > Cases], with **Configuration**, on its **Validation & Risk** tab. Map your primary assets, software and assets in :menu[CTEM > Inventory]. See [Set up the organization profile agents read](/xtm-one/administer/organization-profile/).

:::

::screenshot{id=xtm-one-administer-settings-parameters alt="The Platform tab of Settings: the Instance ID a license is generated for, then the Artificial Intelligence card that switches AI on for the platform."}

Every change made in Settings is recorded in :menu[Administration > Audit logs].

## Provision accounts from Microsoft Entra :ee[]

With SCIM provisioning, Microsoft Entra ID manages the XTM One accounts for you: it creates the account of each person you assign to the application, keeps their name, title and department current, adds them to groups, and deactivates the account when they leave. People still sign in through single sign-on: an account SCIM creates has no password, and it is a user account, never an administrator.

Before you start:

- Your account is an administrator, and the platform runs the Enterprise Edition. Without it, the card reads "SCIM provisioning requires Enterprise Edition. Without a license the identity provider can only deactivate and delete accounts, and no token can be generated.": **Generate token** is disabled, and every call other than reading, deactivating and deleting an account is refused with a `403`. The existing tokens can still be listed and revoked. See [What each edition of XTM One brings](/xtm-one/administer/editions/).
- [Single sign-on](/xtm-one/administer/sso/) works with Microsoft Entra ID, through OpenID Connect or SAML.
- In Microsoft Entra, you may create an enterprise application and configure its provisioning (Application Administrator or Cloud Application Administrator).
- Microsoft Entra reaches XTM One from the internet: its provisioning service calls the platform from Microsoft's cloud.

:::steps

1. Open :menu[Administration > Settings > Access and security > Provisioning] (`/settings/security/provisioning`). On the **SCIM provisioning** card, copy the **Endpoint URL** with **Copy**: the address you open XTM One with, followed by `/api/v1/scim/v2`.
2. In **Token name**, name the identity provider, such as `Microsoft Entra production`, and select **Generate token**. Use one token per identity provider, so that you can revoke one without stopping the others.
3. Copy the token at once: it shows only this time, and XTM One keeps only a hash of it.
4. In the Microsoft Entra admin center, open **Enterprise applications** > **New application** > **Create your own application**, name it `XTM One`, and choose the application you don't find in the gallery.
5. In the application, open **Provisioning** > **Get started** and set **Provisioning Mode** to **Automatic**.
6. Under **Admin Credentials**, paste the endpoint URL in **Tenant URL** and the token in **Secret Token**. Select **Test Connection**, then **Save**.
7. Under **Users and groups**, assign the people or the groups who should have an XTM One account.
8. Under **Provisioning**, set **Provisioning Status** to **On** and save.

:::

::screenshot{id=xtm-one-administer-settings-provisioning alt="The SCIM provisioning card of Settings > Access and security > Provisioning: the Endpoint URL ending with /api/v1/scim/v2 and its Copy button, the token Microsoft Entra production with its prefix, Never used and Revoke, and the Token name field with Generate token."}

Microsoft Entra runs a first cycle, then one about every 40 minutes; **Provision on demand**, in the application, tests one person first. The token's line then shows when it was last used, and **Latest SCIM changes** lists the last 50 accounts and groups the identity provider created, changed or deactivated. Each line reads in the language of the interface, such as "Account Camille Roux provisioned" or "Group SOC changed", with its date. A call XTM One refused is not listed there: Entra's provisioning logs show it (`401` for a wrong or revoked token, `409` for an email already linked to another Entra user).

What Microsoft Entra sends:

| Entra attribute | XTM One field |
| --- | --- |
| `userPrincipalName` (or `mail`) | The email, which the person signs in with |
| `objectId` | The link to the Entra user |
| `active` (the default mapping) | Whether the account is active or deactivated |
| `displayName`, `jobTitle`, `department` | The full name, the title and the department |

The other attributes (phone numbers, addresses, manager) are accepted and ignored. When Entra creates a person whose email already has an account, created by single sign-on or by an administrator, XTM One links that account instead of creating a second one, and the **Users** list then shows the account comes from SCIM. To provision groups, turn on the group mappings in Entra: when it changes a group's members, SCIM only removes the members it added itself, never one an administrator or the SAML group sync added. A group Entra creates under the name of an existing group is linked to it, and when Entra deletes that group, XTM One deletes it, with all its memberships, whoever added them, unless a model provider keeps that group off with **Never use for people and groups**: XTM One then refuses the deletion (`409` in Entra's provisioning logs) until an administrator takes the group out of that provider's exclusions.

When Entra disables, unassigns or deletes a person, XTM One deactivates the account at once, as **Disable** does on the person's page: sign-in is refused, the personal API keys are revoked, the runs stop, the private agents are disabled, the person's own credentials on integrations are deleted and their private integrations disconnected, and what the person shared moves to an administrator. Like **Disable**, it refuses the bootstrap account of `ADMIN_EMAIL`, which stays active: Entra's provisioning logs show a `400`. The account itself is not deleted: a deletion in Entra also shows **Removed by the identity provider**. Reactivating the person in Entra gives back the agents and assignments that nobody marked in **Deactivation review** and that the administrator still holds. The revoked API keys, the deleted credentials and the stopped runs do not come back. See [How access works in XTM One](/xtm-one/concepts/access/).

**Deactivation review**, on the same page, lists each deactivated account, whatever deactivated it, while it still has items to review, with what the deactivation did to each of its objects: **Moved**, **Paused**, **Disconnected**, **Kept, no administrator** (no other active administrator could take it) or **Used by another agent**. Check each item, then record what you decided with **Mark as kept**, **Mark as reassigned** or **Mark as deleted**: these buttons record your review, and an item you marked is no longer given back if the account is reactivated. The transfer or the deletion itself is yours to make. The account's group memberships are kept for audit.

**Revoke**, beside a token, cuts the identity provider off: it can no longer create, update or deactivate accounts until you generate a new token and paste it in **Secret Token**. Each token makes at most 600 calls a minute; beyond, Entra waits and retries on its own. Every change it makes to an account is recorded in :menu[Administration > Audit logs] under the token's name; a change to a group is recorded only while the administrator who generated the token still has an account.

:::example[Let Microsoft Entra ID manage the Grand Meridian accounts]
Grand Meridian Hotels signs its staff in with Microsoft Entra ID through OpenID Connect. Hélène Marchetti opens **Provisioning** on `https://xtm-one.grand-meridian.example`, types `Microsoft Entra production` in **Token name** and selects **Generate token**. In the Entra admin center, she creates the enterprise application "XTM One", pastes `https://xtm-one.grand-meridian.example/api/v1/scim/v2` in **Tenant URL** and the token in **Secret Token**, and **Test Connection** succeeds. She assigns the Entra groups of the SOC and of the CTI team, runs **Provision on demand** for Camille Roux, whose existing account is linked rather than duplicated, and sets **Provisioning Status** to **On**.

When Paul Garnier leaves the SOC, Entra deactivates his account in its next cycle. His private agent is disabled, and not listed for review; **Deactivation review** lists the agent he shared with the SOC as **Moved** to the administrator of the platform. Hélène Marchetti gives that agent to Julien Bernard, then selects **Mark as reassigned**.
:::

## The tabs

### Organization

What agents know about your organization, and what the Value page counts their work with.

**Profile** is the organization profile every agent and fleet reads before it ranks, scopes or estimates. It is shared context: every signed-in user can read it. Agents cite the fields they used and name the ones not filled, never guess them. Each save is recorded in :menu[Administration > Audit logs], with the fields it changed.

The page, at `/settings/organization`, holds **Identity** (name, size, sector, regions of operation), whose **Edit** opens the profile's form, **Enterprise knowledge**, and **Organization context in agents**. That card chooses whether every agent set to Inherit starts with the organization's identity and can read the rest of the profile with `get_organization`. Most addresses of the former tabs, such as `/settings/organization/profile/technology`, open it.

How cases are prioritized, routed and synced with your ticketing sits on :menu[CTEM > Cases], behind its **Configuration** button:

| Tab | What it holds |
| --- | --- |
| **Exposure policy** | The **Prioritization policy**, with its **Threat relevance minimum**: 50 by default, below which a threat case closes at scoping as not relevant. Also the intelligence policy, the outside lens and the evidence health |
| **Validation & Risk** | **Validation sample groups**, **Risk appetite and costs** (currency, hourly rate, thresholds), **Reference exchange rates** |
| **Response** | **Case owner routing**, **Decision routing**, and **Tickets behaviors**: one per team, plus the default |

Every user who sees :menu[CTEM > Cases] reads this configuration; only administrators edit it. The former address of the risk and response tab, `/settings/organization/profile/risk`, opens **Validation & Risk**. See [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/).

What you run sits on :menu[CTEM > Inventory]: the assets, the asset groups, the software, and on **Business** the primary assets and the [tracked organizations](/xtm-one/administer/tracked-organizations/). Its **Configuration** button opens the inventory's **Configuration** page, at `/ctem/inventory/configuration`: **Sources and syncs** runs the imports and the syncs from the platforms, and **Asset matching** merges the records of several sources into one asset. On **Stale and removed assets**, an asset no source has seen for **Stale after (days)**, 30 by default, is marked stale, and one unseen for **Removed after (days)**, 90 by default, leaves the inventory while **Remove the assets no source sees any more** is on, as it is by default. An asset a person, a CSV import or an agent wrote stays, and so does one a source that lists what exists, such as a CMDB, still lists. Every user whose role carries a CTEM capability reads the inventory, and only administrators edit it. See [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).

While fields are not filled, a line at the top of the page counts them. It also links to those the CTEM pages hold, such as the fields of **Validation & Risk**. The fields are listed under "Fields not filled, reported by every agent that needs them:", and each one opens the form on that field. An address followed by `?card=` and a card's key opens the page on that card. See [Set up the organization profile agents read](/xtm-one/administer/organization-profile/).

The other sections of the tab:

- **Departments**: the org units [Platform Insights](/xtm-one/use/platform-insights/) rolls usage up by, and who belongs to which, from group rules, the department your identity provider sends at sign-in, or an import. The usage of an agent counts for the department of the person it is charged to, its owner by default. The usage of a built-in agent that no person started (an assignment run nobody triggered, a webhook, a channel bot) counts for the **Cost department** an administrator sets on the agent, else on its fleet: see [Charge its automatic runs to a department](/xtm-one/build/agents/#charge-its-automatic-runs-to-a-department). The **People** card lists each active person, the department they count for, and what decided it under **Decided by**: **Main department**, **Directory department** or **Group rule**. To set a person's main department, click the pencil of their row, or select people and click **Set main department**, then choose the **Main department**. It decides before the directory and the group rules, for new usage only; **No main department** lets them decide again. Usage already stored moves only after **Apply the mapping to history**, or when an agent with the **Platform Insights** tools applies the mapping for an administrator, from a given day on.
- **Units of work** and **Rates by role**: the minutes each kind of work takes by hand and the hourly rate of each role, which the Value page computes hours saved and value with. See [How XTM One computes the value of agents' work](/xtm-one/concepts/value-methodology/).
- **Value visibility and privacy**, under **Rates by role**, chooses who sees the value figures:
  - **Organization totals for every user**, on by default: every user may read the organization's figures. Off, only administrators read the organization totals; the others still read the figures of the agents and fleets they can see.
  - **Smallest group shown apart**: 5 people by default, from 2 to 50. For users who are not administrators, a fleet, agent, unit of work or week backed by fewer people is folded into "Other". Exports and agent tools apply the same rule.
  - **By person breakdown for administrators**, off by default, adds a breakdown of the value by person. Every read of it is written to the audit log.

### Agents and automations

- **Fleets** holds the **Member presets** that **Apply a preset** offers in every fleet's **Members** view. A preset writes, on the fleet's defaults or on the members you select, any of **Conversation shared**, **Organizations** and **Collaboration instruction**. Three built-ins come with the platform, such as **Own organization, a summary**; **New preset** adds your company's own. A preset writes its values once: editing or deleting it later changes no fleet. The fleets themselves are listed on the Fleets page: see [Run agents as a team with fleets](/xtm-one/build/fleets/).
- **CTEM stage agents**, on XTM One only: the platform's default analyst for the dashboard briefing and for each of the five CTEM stages, per vertical. Each user can still pick their own in their profile.
- **Agent runs** bounds the `wait` tool for every run of chat, assignments and evaluations: **Longest single wait** and **Total wait per run**, in seconds. An agent or an assignment may lower them, never raise them. **Waits on named work are not counted** leaves out of the total the waits that name the tasks or runs they wait for.
- **Quality**: the feedback criteria people score when they rate an agent's work, beyond the thumbs up or down. A criterion is a **Scale** (1 to 5, for example), **Categorical** (options, each worth a score from 0 to 1) or **Numeric**, with a weight. Its kind cannot change once created. Deleting a criterion deletes the scores given on it; switch it off to keep them.
- **Platform Health** (`/settings/automations/health`) sets up the platform's own maintenance agents. They consolidate memories, diagnose agents and flows, try changes on sandbox copies and propose improvements that the managers approve. **Open Platform Health** leads to what it found and proposes, in :menu[Administration > Platform Health]: see [Review what Platform Health finds and proposes for your agents](/xtm-one/administer/platform-health/). **Edit** opens the settings below, and one **Save** keeps them together. A bar at the top jumps to each group: **Status and scope**, **Spend limits**, **Health checks**, **Alerts** and **Companion pets**.
  - **Status**, at the top of **Status and scope**, holds every switch of Platform Health, each with a line under it that says why it cannot run when something is missing. The settings of each switch stay in the groups below.
    - **Platform Health for XTM One**, off by default, supervises agents, fleets and flows: schedules, signals and proposals. While it is off, Platform Health starts no cycle, and its settings are kept. The checks of its **Overview** tab still run. On, its line counts the schedule cycles switched on, such as "3 of 4 schedule cycles on."
    - **Platform Health for the modules**, on XTM One only and on by default, lets the Module Analyst investigate OpenCTI, OpenAEV and OpenCRQ, never writing to them. Its line reads "Cannot run while Platform Health for XTM One is off." or "Cannot run: no run-as user is set below." The checks the modules push themselves show whatever this switch says.
    - **Analyse the findings**, off by default, writes an AI summary of each module whose findings changed, once a day at most on its own. **Analyse now**, on a module's card in Platform Health, writes one at once. Either runs on the routing model, else on the **Fallback Model** of **Models**, else on the platform default model. Its line names what stops it: AI switched off, neither a routing nor a default model ("Cannot run: no routing or default model is set in AI and models."), or an empty spend ceiling of the analysis.
    - **Send alert emails**, off by default, emails what the checks find to the recipients of **Alerts**. Its line warns when the platform email (SMTP) is not configured.
    - **Log every write instead of executing it**, off by default, logs every write of Platform Health's agents (memories, proposals, sandbox copies) without making it. Use it to see what Platform Health would do before letting it act.
  - **Run agentic checks as**, on XTM One only, right under **Status**: the **User** the agentic checks of OpenCTI, OpenAEV and OpenCRQ read each module as. The XTM One administrator often has no access to the modules: choose a user who has. Until it is set, no agentic check runs; the checks the modules push themselves need no user. Saving refuses a user who is deactivated or cannot reach a registered module.
  - **Name** is what people call Platform Health on its page, in the inbox and on its agent: up to 40 characters, "Platform Health" when empty.
  - **Supervision scope**: **All agents and flows**, the default, or **Selected agents and flows**, picked in **Supervised agents** and **Supervised flows**. Either way, it reads an agent or a flow only once its managers opted it in, and never the memories and conversations of a user who opted out.
  - **Budget**, in **Spend limits**: Platform Health's own caps, on top of the license and the quotas. A cycle that reaches **Tokens per cycle**, 500,000 by default, or **Cost per cycle (USD)**, 5, starts no more work. Past **Tokens per month**, 10,000,000, or **Cost per month (USD)**, 100, it starts nothing until the next month. The line below the caps gives what it spent this month.
  - **Analysis**, in **Spend limits**: the ceilings of **Analyse the findings**, 100,000 tokens and 1 USD a day, 3,100,000 tokens and 31 USD a month by default.
  - **Module Analyst**, in **Spend limits**, on XTM One only: the ceilings of **Platform Health for the modules**, 600,000 tokens per cycle, 4,000,000 tokens and 4 USD a day, 60,000,000 tokens and 60 USD a month by default. Its token ceilings count the tokens read from and written to the prompt cache. An empty ceiling refuses every call. **Today** and **This month** give what it spent.
  - The spend of **Analysis** and **Module Analyst** is outside the agentic quotas. So all the spend ceilings stay locked at their defaults: set `PLATFORM_HEALTH_SPEND_LIMITS_UNLOCKED` to `true` to change them. The switches of **Status** stay editable. See the [XTM One configuration reference](/reference/xtm-one/configuration/).
  - **Module thresholds**, on XTM One only: what the checks of OpenCTI and OpenAEV compare with, read at the next pass, within 5 minutes. For OpenCTI, **Connector silent after** (30 minutes by default), **Connector errors above** (10 works), **Queue depth above** (100,000 messages), **Search engine disk above** (85 %) and **Ingestion lag above** (15 minutes). For OpenAEV, **Integration silent after** (60 minutes). The check of the OpenAEV agents takes no threshold: it reports the servers whose agent has been offline for more than 24 hours. See [Find the OpenAEV servers that went offline](/xtm-one/administer/platform-health/#find-the-openaev-servers-that-went-offline).
  - **Schedule**: when each fleet-wide cycle starts, as a **Cron expression** read in the **Timezone** (UTC by default). **Memory consolidation** runs every day at 02:00 (`0 2 * * *`); **Quality review**, **Flow review** and **Weekly digest** run every Monday at 03:00, 04:00 and 07:00. Each one can be switched off.
  - **Signals**: thresholds read without any model call. A crossing starts one investigation on its agent or flow, never a second while one is open there. **Feedback drop**: a score down 10 points over 3 days, with at least 10 ratings. **Failure spike**: above 5 % over the last 20 runs. **Cost drift**: the cost per run up by 20 % over the last 7 days against the 7 before, with at least 10 runs in each. **Model change**: the model of a supervised agent changes.
  - **Durations**: an applied improvement is watched for **Watch an applied proposal**, 7 days, and a regression in that time proposes the rollback. A flow that replaces an assignment first runs beside it without acting, for **Flow shadow** (3 days) and **Shadow pairs needed** (5 runs side by side). Once it replaced the assignment, it is watched for **Watch a switched-over flow**, 7 days.
  - **Alert emails**, in **Alerts**: once **Send alert emails** is on in **Status**, what the checks find goes to up to 20 **Recipients**, from the platform sender. While it is off, the group reads "Off: turn it on in Status, at the top." Nothing is sent while the platform email (SMTP) is not configured. **Critical findings at once** sends one email per critical finding still open after **Send after**, 15 minutes by default, so that a restart sends nothing; `0` sends it at once. **Daily digest** lists once a day (UTC) the open findings at or above the **Minimum severity**, warnings by default, and only when there is one. No model is called.
  - **Companion pets**, outside **Edit**: the pets users may pick for their companion. **Add a pet** takes a package of up to 8 MB in the Codex pet format: `pet.json` and an 8-column spritesheet of 192x208 cells, in PNG or WebP. Upload it as one `.zip` or as the two files. The pets that come with the platform show **Built-in** and stay. Removing a pet you added gives the users who picked it the default pet.

  The cycles, the analysis and the Health Checkers work only with AI switched on and the Enterprise Edition. The checks and the alert emails call no model and run in every edition; only the checks of the agents pause while AI is switched off.

::screenshot{id=xtm-one-administer-settings-health alt="The Status and scope group of the Platform Health settings at rest, with Open Platform Health and Edit: the Status block lists its five switches, Platform Health for XTM One Off, Platform Health for the modules On with the line Cannot run while Platform Health for XTM One is off, Analyse the findings, Send alert emails and Log every write instead of executing it Off, and Run agentic checks as reads Not set."}

### Integrations

- **Catalog** chooses which integration types users are offered.
- **OAuth Defaults** holds the OAuth applications your company registered with a provider, so that users connect an integration without creating their own application. Editing a saved default never shows its stored values: a field left empty keeps its value, and **Remove** beside a stored value clears it on **Save**. A different **Client ID** is another application: the integrations that use the default must sign in again, and the confirmation counts them.
- **Channels & Bots**: the bots of Slack, Microsoft Teams, WhatsApp, Telegram, Discord and Google Chat, which agent answers on which channel, who may write to them, and whether people without an account may. See [Talk to agents from your messaging apps](/xtm-one/administer/channels/).
- **MCP Endpoint**: how external MCP clients reach XTM One:
  - **The platform MCP endpoint**: its URL, the global MCP key (a call made with it has no account and counts against the platform-wide cap), and the agents exposed there.
  - **Platform MCP Servers**: the OpenCTI, OpenAEV and OpenCRQ MCP servers, on by default, active once a platform is registered. See [Use XTM One's own MCP servers from other clients](/xtm-one/build/platform-mcp-servers/).
  - **Platform Tools MCP Server**: XTM One's own tools at `/mcp/xtm` (traces, agents, assignments, knowledge bases...), **off by default** because it exposes the platform's configuration. Each caller only reaches what they can see and manage.
  - **Install in your client** downloads a package that installs one live server in **Claude Code**, **Claude Desktop** or any client of the **Agent Plugins** format; **Other** gives the configuration for Codex, ChatGPT desktop, Cursor or VS Code. With **Include the API key** on **Yes**, the default, a new API key is created and written in the Claude Code and Claude Desktop packages. The Agent Plugins package never holds a key, since its standard forbids credentials in the package: you add one in the client's own MCP configuration. The block sits on the **Platform Tools MCP Server** card while that server is on. While it is off, it sits on the **Platform MCP Servers** card, as soon as that card is on and an OpenCTI, OpenAEV or OpenCRQ server is connected. Its buttons are disabled on Community Edition and while AI is switched off.

### AI and models

**Models** holds the model providers and the models each capability runs on: chat and reasoning, embeddings, and the **Decision Model**. A provider's **Models** list holds the models that chat; the other capabilities are chosen in their own section, with **Configure**.

While no default agent model is saved, the **Active default agent LLM model** card names the model runs use in its place, with the badge **Automatic**: the General Assistant's model, else the default model of a configured chat provider, which on a Filigran AI Gateway is the model the gateway marks as default. The embedding card, while no embedding model is chosen, likewise names the one in use. When no model is in use, the card says why:

- "Not configured: the AI Gateway marks no default model for this type and none is picked here. Unavailable until an admin picks one: agents and chat." The embedding card ends with "knowledge base embedding and semantic search".
- "Unknown: the model in use could not be read, so whether one is in use is not known.", for example when the gateway's model list could not be read.

The **Decision Model** answers closed questions instead of writing a reply: it chooses each click when an agent acts on the page of an embedded chat, and agents cannot act on pages while it is not set. The API `POST /api/v1/decision-model/decide` also asks it when the call names no model of its own; without one, it refuses with "No decision model is set". An agent whose model is **Decision model** asks it one choice question per turn: see [Make it answer with one decision](/xtm-one/build/agents/#make-it-answer-with-one-decision).

OpenRouter, Abliteration, MeraGPT and OVHcloud AI Endpoints providers can be fed by an integration of the same name. When a company-managed integration of that provider already holds the account's key, **Add Provider** says so, and **Create from** followed by the integration's name opens its **Models** tab: the provider is created there, from the models you pick in its catalog, and its key follows the integration's. You can still add the provider here with a key:

- **Abliteration** takes a Project API key (`ak_...`): the Admin API key of the organization does not run models.
- **MeraGPT** takes an API key (`mg-live-...`). Its small task models chat without tools, and are listed as its chat models. Its decision models are offered in **Decision Model**, and serve the Classify nodes of flows.
- **OVHcloud AI Endpoints** takes an API key of a Public Cloud project, created in the OVHcloud console under AI Endpoints, then API keys. It serves open chat models and embedding models hosted by OVHcloud in Europe, and can be chosen as the embedding provider.

Three choices on a provider card matter for governance:

- **Access** restricts a provider to some groups and people, for example to bill each team's runs to its own API key. The card shows **Restricted**. A run only considers the providers its user may use; keep one provider unrestricted, since callers without an account and platform maintenance only use those.
- **Never use for people and groups**, in **Access**, keeps some people off a provider whatever else grants it, for example where a regulation forbids a vendor for one jurisdiction. The card shows **Exclusions**. Embeddings and image generation are platform-wide: an excluded person's knowledge base searches and image requests are refused rather than sent to that provider.
- **Delete** first shows what moves to another provider: the default models, the agents and users that picked a model on it. The embedding model moves only to a remaining provider that serves the same model; otherwise it is cleared, never switched to another model, because content indexed with one model cannot be found with another.

**Fallback Model**, in **Models** below **Agent LLM Models**, is the chat model tried first when a call still fails after its retries: a rate limit, an overload, an error on the provider's side. It is tried only among the providers the run's user may use. A run budget set to finish on a cheaper model also moves a run to it when the run can no longer pay for its own model: see [Set what one agent run may spend](/xtm-one/use/run-budgets/). **Configure** picks it; **Provider defaults** leaves it empty.

- **Without a Fallback Model**, a Filigran AI Gateway provider may mark one in its model list. XTM One then fails over to that model, on that gateway, and the card shows it with the badge **Automatic**.
- **When a Filigran AI Gateway marks no fallback**, the card reads **No fallback model**, with "Fallback not configured: the AI Gateway marks no fallback model for this type and none is picked here. Unavailable until an admin picks one: chat failover." When the gateway's model list could not be read, it reads "Fallback unknown: the fallback in use could not be read, so whether one is in use is not known."
- **Without a gateway and without a model you pick**, the card reads **Provider defaults**: failover tries the default models of the other configured providers.
- **A model you pick** wins over the gateway's, and so does one set by `DEFAULT_FALLBACK_MODEL`, which shows the **Env** badge.

XTM One shapes each request to the model it calls. Claude Opus 5.6 (`claude-opus-5-6`) and Claude Sonnet 5.6 (`claude-sonnet-5-6`) run on the Claude API and on Amazon Bedrock, through a `global.` profile or a regional one. Both models always think, and XTM One sends them no temperature: the temperature an agent sets does not apply to them. When one of them declines a request that another model may answer, such as a cyber security request, XTM One asks the same provider again, before the **Fallback Model**: Claude Opus 4.8 for Opus 5.6, and Claude Sonnet 5.5, then Opus 4.8, for Sonnet 5.6. A model that provider does not serve is skipped.

A model its provider is retiring carries a warning in the model pickers of Settings and of an agent's configuration. Its row reads "Retires on {date}, replaced by {replacement}", or "Retires on {date}", "Being retired, replaced by {replacement}" or "Being retired by its provider" when the provider gives less. Once picked, the field reads the model followed by ", retires on" and the date, or ", being retired". The **Fallback Model**, **Image Generation** and **Speech Generation** cards carry the same warning under the model they show, and the fallback line of **Image Generation**, **Speech Generation** and **Music Generation** reads "Fallback retires on {date}, replaced by {replacement}", "Fallback retires on {date}", "Fallback being retired, replaced by {replacement}" or "Fallback being retired by its provider". Only the Filigran AI Gateway reports retirements, dated in UTC; a gateway that does not answer within 3 seconds leaves the picker without its warnings. Move the default models, the fallbacks and the agents off a retiring model before its date.

When every chat provider is configured but offers no model, the section says so: "The configured LLM providers offer no model". Agents and the features that call a model wait until one does. For a provider set by environment variables, it names the `LLM_PROVIDER_<NAME>_MODELS` variable to set before a restart, or `LLM_PROVIDER_MODELS_EDITABLE=true` to choose its models here; otherwise, select models on a provider of the section. See [AI providers](/reference/xtm-one/configuration/#ai-providers).

Changing the embedding model or its dimensions indexes every knowledge base again, and their documents cannot be searched until they are. Moving the same model, with the same dimensions, to another provider keeps what is indexed: use it when a provider fails, for example from OpenAI to Azure OpenAI with the same `text-embedding-3-small`. The documents that failed to index on the former provider are then tried again at once. Without an embedding model chosen, each provider uses its own default, so changing the provider indexes everything again.

With an SMTP server (`SMTP_HOSTNAME`), changing the default model or the model list offers to email the users about it. Set `MODEL_ANNOUNCEMENT_EMAILS_DISABLED` to `true` to turn these emails off: XTM One then says that the users cannot be emailed. See the [XTM One configuration reference](/reference/xtm-one/configuration/).

See [Protect your data and approve what agents do](/xtm-one/administer/ai-governance/) for what is sent to a provider.

**Media** chooses the models of **Image Generation**, **Video Generation**, **Speech Generation** and **Music Generation**. With the Filigran AI Gateway as provider, an image model the gateway declares for editing also takes up to three reference pictures and a mask. Agents can then edit a picture, as with OpenAI's own image models, rather than only draw a new one.

Each of the four sections also takes a **Fallback Model**, which **Configure** opens below the default model. It serves a generation once when its model fails for a reason another model may not share: no answer from the provider, an error on its side, a rate limit, a quota run out, a model no longer served. A request the provider refuses, such as a prompt or a size, still fails. **None**, the default, keeps the error, except in **Image Generation** and **Speech Generation**: there, the fallback model a Filigran AI Gateway marks for the type serves the generation, and the summary names it.

- **The default model is never offered as its own fallback**: picking it as the new default clears the fallback, and saving refuses a model its provider no longer lists.
- **Speech** adds a **Fallback Voice**: the voice a whole narration switches to when the speech model fails. **Default** takes the counterpart of the video's voice, else the first voice of the fallback model.
- **Video** keeps an ordered list of fallbacks, tried once each. Settings edits the first; the others, set through the API, are kept and listed under the field.
- **The summary of each section** shows the fallback set, such as "Fallback: gpt-image-1 (OpenAI)". A fallback whose provider was removed, or which the requester may not use, is skipped, and the first error stands.
- **When a Filigran AI Gateway marks no model** for image or speech and none is picked, the card says what goes without, such as "Not configured: the AI Gateway marks no default model for this type and none is picked here. Unavailable until an admin picks one: image generation." The **Speech Generation** card then reads **No speech model**. A missing fallback reads "Fallback not configured: the AI Gateway marks no fallback model for this type and none is picked here. Unavailable until an admin picks one: speech generation failover.", or "image generation failover".

**General Assistant** is the assistant every user can talk to without picking an agent: its prompt, its model, the tools and resources it may use (**Built-in Tools**), the agents it may hand work to (**Agent Handover**), its **Skills** and its behavior on the channels (**Channels & Routing**).

- **Reply suggestions**, on by default: once an agent has answered, the routing model proposes the user's next message in the chat's message box, taken with the Tab key. Without a routing model, none is written. Each user can turn it off in their profile.
- **Max Iterations** is the number of tool-calling rounds after which an agent is asked to wrap up: 300 by default, up to 1000. A run still making progress then gets another block of the same size, up to 1000 rounds in all, unless `AGENT_LOOP_AUTO_EXTEND_ITERATIONS` is `false`. An agent's own value wins, else that of its fleet.
- **Link to Agent** makes an enabled company-managed agent answer in the assistant's place, with its own model, tools and persona. Only an agent every user can chat with can be linked. On XTM One, the assistant is linked to the **CTEM Assistant**.

**Workspace knowledge** sets how much of a workspace's sources agents receive whole (15 % of the context window by default), and after how many quiet minutes a conversation becomes searchable (30 by default). It shows with the Enterprise Edition only.

### Access and security

Ten sections, each with its own address under `/settings/security/`:

| Section | What it is for |
| --- | --- |
| **Security audit** | Checks the configuration the platform runs with and reports findings as `Critical`, `Warning` or `Info`, with how to fix them. **Findings** and **Controls** are its two views; **Dismiss finding** accepts a finding you chose on purpose, and **Dismiss all** accepts the findings shown: they leave the counts and the score, and are never notified. **Restore all** brings the dismissed ones back. It runs every hour, and a new `Critical` or `Warning` finding notifies every administrator once. |
| **Security options** | The platform-wide security switches: session lifetime and idle timeout, password length, link lifetimes, webhook secrets, the prompt guard, the code interpreter and custom tools. **Trusted certificates for web fetches** takes the PEM certificate of a private certificate authority, or a host's self-signed one, so that `web_fetch`, the knowledge base URL crawl and Deep Investigation reach an internal site. Verification stays on and the host name must still match; paste the certificate only, never its private key. Empty, only the system certificate store is trusted. Four MCP client options are off by default. **MCP client self-registration** lets an external MCP client register itself with the platform; off, an administrator registers one by hand in **MCP clients**. **End MCP client access on a password change** asks a person's MCP clients for a new authorization once the password changes. **90-day limit for registered MCP clients** does the same 90 days after the last one, for a client that registered itself or one an administrator registered. **Require MCP clients to name their server** refuses a client that asks for access without naming one. Each option is also an environment variable, which wins, such as `WEB_FETCH_TRUSTED_CA_CERTIFICATES`. See [Security switches](/reference/xtm-one/configuration/#security-switches). |
| **Tool approvals** | Whether agents ask a person before running tools, and which tools ask. See [Protect your data and approve what agents do](/xtm-one/administer/ai-governance/#approve-what-agents-do). |
| **Authentication** | Local accounts, OpenID Connect, SAML and allowed email domains. See [Configure single sign-on](/xtm-one/administer/sso/). The **Login history** card sets **Sign-ins shown**, how many of their last sign-ins each person reads in **My Profile**: 5 by default, from 0 to 50, and 0 hides them. It requires the Enterprise Edition. See [Show people their recent sign-ins](/xtm-one/administer/sso/#show-people-their-recent-sign-ins). |
| **Provisioning** | **SCIM provisioning**, the endpoint and the tokens an identity provider creates and deactivates accounts with; **Deactivation review**, what each deactivation moved, paused, disconnected or kept; **Latest SCIM changes**. See [Provision accounts from Microsoft Entra](#provision-accounts-from-microsoft-entra). |
| **Secret vaults** | The vaults secret fields read from. See [Keep secrets in your vault](/xtm-one/administer/secret-vaults/). |
| **API keys** | Every personal API key of the platform, whoever owns it, with **Revoke**. The key itself is never shown. |
| **MCP clients** | The applications that sign people in over MCP with a client ID: those an administrator registered, and those that registered themselves while self-registration was on. **Register a client** gives an application its client ID, whatever self-registration allows. **Remove** ends a client for everyone. See [Register an MCP client by hand in XTM One](/deploy/operate/harden/#register-an-mcp-client-by-hand-in-xtm-one). |
| **Emergency stop** | The token that stops every agent from outside a session. See [Stop every agent at once](/xtm-one/administer/emergency-stop/). |
| **Memory purge** | Deletes every agent memory of the platform, for good. |

::screenshot{id=xtm-one-administer-settings-mcp-clients alt="The MCP clients section of Settings > Access and security, with Register a client: n8n production and its client ID, registered by An administrator, with no authorization recorded and its Remove button."}

### Usage and quotas

**Quotas** holds the agentic limits: how many agentic executions (a chat turn, an assignment run, a background task) people may run per day, month and year. Requires the Enterprise Edition.

- **The platform-wide cap** comes from your license, or from the included allowance of a connected Enterprise Edition platform: 3,000 a year, with no daily or monthly ceiling. A license already issued keeps the ceilings it carries.
- **A limit per user, per group or on a user** is what one person may spend. `0` stops them. An empty field inherits: the user's own limit, then their groups', then the default per user. **Unlimited** lifts the limit.
- **A person in several groups** gets the most permissive group limit.
- **A run a person starts** counts on that person's limit, whoever owns the agent: a chat turn, a manual run, the browser extension or an API call, and the work it hands on. A run nobody starts, such as a schedule, a webhook or an event, counts on the limit of the agent's owner, or of the person an administrator charged the agent to with **Also move the quota of runs nobody starts** on. See [Whose quota a run counts against](/xtm-one/use/run-budgets/#whose-quota-a-run-counts-against).
- **Requests with no account** (a public chat widget, an anonymous channel user, the platform MCP key) count against the platform-wide cap only.

**Agent Failure Pool** credits back, per person and per agent, the first failed runs of each pool year, which starts on the anniversary of the license (of the platform's creation without one), and every run that never reached a model. The pool does not apply to an **Unlimited** person, nor to a run with no account behind it. **Enter a support code** takes a code from Filigran support that recharges the pool or resets the platform-wide counters. **Reset usage**, on a user's **Quotas** tab, resets that user's own counters.

**Observability** decides what is kept of the agents' activity:

- **Enable local trace storage**: whether the language model calls are traced at all.
- **Store full payloads**: whether a trace keeps the prompts, answers, tool arguments and tool results, or only timings, token counts, cost, model, tool names and status.
- **Trace retention (days)**: 90 by default, from 1 to 365.
- **Archive expired traces**, off by default: each day, the traces past their retention are copied to the S3 bucket before they are deleted, under **Archive prefix** (`trace-archive/` by default, ending with `/` and outside `traces/`), and kept there for **Archive retention (days)**, 365 by default, from 1 to 3650. It cannot be turned on without the object storage settings. The **Store size** block, below, gives the rows and size of the trace tables, and their estimated size at the current retention once 7 days of traces are recorded.
- **Audit log retention (days)**: how long the audit log entries and the webhook calls are kept, 90 by default, from 30 to 3650. Older entries and calls are deleted every hour. The webhook calls are those of :menu[Administration > Audit logs], tab **Webhook calls**: see [Trace the calls received on webhook URLs](/xtm-one/administer/audit-logs/#trace-the-calls-received-on-webhook-urls). Each user's last sign-in is kept past the window, and so are the sign-ins their login history lists: as many as **Sign-ins shown** in **Authentication**. So is every transfer of an agent's ownership, so that past usage keeps counting for the owner of that time.
- **Langfuse export**: an optional export of the traces, which the two switches above do not govern.
- **Coordination retention**: how long work items, shared state, worksets and runs are kept once they are closed, and CTEM signals once they are no longer seen. `0` keeps them for good. **Discarded CTEM signals (days)** (30 by default) and **Watchlist CTEM signals (days)** (90) count from the last time a source reported the signal; an hourly sweep deletes the older ones. A signal in a case is never deleted, nor one a person dismissed. **Unmatched CTEM signals (days)** (30) changes nothing: an unmatched signal stays whatever its age, until the scope gate places it, and each change of your organization profile decides it again. The defaults come from `CTEM_SIGNAL_DISCARDED_RETENTION_DAYS`, `CTEM_SIGNAL_WATCHLIST_RETENTION_DAYS` and `CTEM_SIGNAL_UNMATCHED_RETENTION_DAYS`, which xtm-docker does not set.

A change to the two switches applies within seconds, to the traces written from then on. See [Follow what agents do and what they cost](/xtm-one/administer/observability/).

**Model pricing** holds the price of each model, which **Model usage** computes costs with. Its **LiteLLM model catalog** card reads LiteLLM's `model_prices_and_context_window.json` from GitHub: the router takes each model's type from it, and agents their context window and output limit.

- **GitHub file**: the file as GitHub shows it, or its raw address. Only github.com and raw.githubusercontent.com are read. Empty, it reads LiteLLM's own file, or the one `MODEL_PRICES_GIT_SYNC_URL` names; **Use the default file** goes back to it. A new address is saved once it is read.
- **Sync now** reads the file at once, and also updates the prices you did not set by hand. The scheduler reads it again every `MODEL_PRICES_GIT_SYNC_INTERVAL_MINUTES`, 360 minutes by default; these reads update the prices too only when `MODEL_PRICES_GIT_SYNC_ENABLED` is `true`, as the line under the field says.
- **The badge** counts the models read, or reads **Last read failed**, with the error below, or **Not read yet**.

The card cannot be changed while AI is switched off. See [Language models](/deploy/configure/xtm-one/#language-models) for the network access it needs.

**Reprice $0 traces**, in the same section, gives a cost to the traces whose model had no price when they ran. It runs in the background, and the card waits for it: **Sync now** and the field are disabled until the section reads **Traces repriced** or **Trace repricing failed**. See [Follow what agents do and what they cost](/xtm-one/administer/observability/).

**Manage model prices**, in the same section, opens **Model prices**: one row per provider and model id, with its input, output, cache read and cache write prices in US dollars per million tokens. A row marked **Seed** comes from the price list XTM One ships. XTM One applies that list again at every start while AI is switched on, and **Sync detected seed** applies it at once. **New row** adds a row of your own, marked **Custom**: costs use it before the shipped price of the same model, and no start or sync changes it. A **Seed** row you edit keeps its badge, so the next start puts the shipped price back.

The shipped list prices Claude Opus 5.6 and Claude Sonnet 5.6 on the Claude API (provider `anthropic`) and on Amazon Bedrock (provider `bedrock`), in US dollars per million tokens:

| Model | Input | Output | Cache read | Cache write |
| --- | --- | --- | --- | --- |
| `claude-opus-5-6`, and `global.anthropic.claude-opus-5-6` on Bedrock | 4 | 20 | 0.20 | 5 |
| `anthropic.claude-opus-5-6` on Bedrock, regional, such as `eu.anthropic.claude-opus-5-6` | 4.40 | 22 | 0.22 | 5.50 |
| `claude-sonnet-5-6`, and `global.anthropic.claude-sonnet-5-6` on Bedrock | 2 | 10 | 0.10 | 2.50 |
| `anthropic.claude-sonnet-5-6` on Bedrock, regional | 2.20 | 11 | 0.11 | 2.75 |

The cache read of Claude Sonnet 5.5 is now 0.10 per million tokens on the Claude API and on Bedrock `global.`, and 0.11 on Bedrock regional, half the former price. The traces already priced keep their cost: **Reprice $0 traces** only prices the traces that have none.

**Storage & retention** (`/settings/usage/storage`) decides how long each category of stored file is kept. Its table shows, per category, how many files and how much space it holds today, and in **Last sweep** how many files the last sweep deleted:

| Category | What it holds | Kept by default | Counted from |
| --- | --- | --- | --- |
| **Agent working files** | Scratch files agents write while they work | 60 days | The last use |
| **Agent deliverables** | Files agents hand to people to download | 60 days | The last use |
| **Other agent files** | Files tools and MCP servers return | **Never** deleted | The file's creation |
| **Chat uploads** | Files people attach in a conversation | **Never** deleted | The upload |
| **Channel files** | Files received from Teams, Outlook and other channels | **Never** deleted | The file's arrival |
| **Check pictures** | Frames and captures a tool makes for the agent to look at | 7 days | The capture |

- **The last use** of a file is a download, a preview or an agent reading it.
- **Edit** takes a number of days per category, from 0 to 3650. `0` keeps the files for good.
- **A category set by its environment variable** shows "Set by" and the variable, such as `FILE_RETENTION_CHAT_DAYS`, and cannot be changed here. See [Performance](/reference/xtm-one/configuration/#performance) in the configuration reference.
- **A sweep runs every hour**, and the line below the table dates the next one and the last one. It never deletes a file younger than an hour, or one that a work item, a workset, a shared state, a presentation, a report or a video still uses. Past their days, check pictures are kept only while a video uses them.
- **A deleted file**, except a check picture, stays in its conversation as a card, "Deleted on {date} by the retention policy": only its content goes, and it can no longer be downloaded. A check picture goes entirely. See [Find the files agents created and received](/xtm-one/use/files/).

Shortening a retention, or giving days to a category kept **Never**, deletes files at the next sweep. **Save** then waits for **Preview**, which counts what the next sweep would delete, per category and in all, and the files kept because they are in use.

::screenshot{id=xtm-one-administer-settings-storage alt="The Storage & retention section of Settings > Usage and quotas: six categories of stored files, from Agent working files to Check pictures. Agent working files and Agent deliverables are kept 60 days after the last use, Check pictures 7 days after creation, the other three Never; each row gives its files and their size."}

:::xtm-one[Ask what fills the storage, and purge it, from the chat :ee[]]
The built-in tool suite **Platform Insights** lets an administrator's agent read what fills the object store, beyond the categories of this table. Ask "what fills the storage of the platform?": the agent starts a storage report, which a worker runs in the background, then reads its figures. They give the bytes and objects per category, such as the files of chat uploads, per working folder, and what no file accounts for, with its largest folders and objects. A report is kept one day.

The same suite applies the retention now, without waiting for the sweeps: ask "purge the working storage older than 7 days". It deletes the check pictures, the media of recordings and AI shots no video uses, the figure stills of the video editor, the render and narration caches of Video Studio and the keyframes of its recordings, older than the days you give, and never anything younger than an hour. A file that a video, a presentation, a report or an open work item still uses is never deleted. The agent counts first, by default. A purge runs in the background while the agent reads its progress, unless it covers one category and at most 1,000 items.

Asked by name, it also removes the objects that no file of the platform names any more, or whose file was deleted, such as failed uploads or what deleted conversations left behind. That purge always runs in the background. Both tools refuse anyone but an administrator, and each purge that deletes writes an audit log entry under the administrator's name.
:::

### Platform

The platform's identity: the **Instance ID** that a license is generated for, the **Default language** of the interface for the users who have not chosen one (**Platform Language**), the **Default Presentation Template** applied to the decks agents generate, the **Brand asset source**, and **Platform Branding**: **Identity** (platform name, login message), **In-App Colors**, **Browser & PWA** and **Media Assets** (logo and favicon).

The **Default Presentation Template** serves a deck generated without a template: by automations, and in chats where the assistant cannot ask. In a chat, a user who can see several templates is asked which one to use, unless they saved their **Usual presentation template** in their [profile](/xtm-one/use/profile/).

The license and the registration on the XTM Hub sit on :menu[Administration > Filigran Experience], for every administrator. The license is installed with **Install License** on its **Enterprise Edition** card, or set with `ENTERPRISE_LICENSE`, which then wins. See [Connect XTM One to the XTM Hub](/xtm-one/administer/xtm-hub/).

**Brand asset source** reads your company's brand packs from a GitHub folder. See [Brand the decks and reports agents produce](/xtm-one/build/templates/).

- **GitHub folder**: a folder address, such as `https://github.com/owner/repository/tree/main/brand-assets`. Each sub-folder that holds a `manifest.json` is a pack. An address without `/tree/` reads the root of the default branch.
- **GitHub integration**: a connected GitHub integration that may read the repository's contents. Connect one in **Integrations** first.

The packs are read when you save, and at every restart. **Sync now** reads them again, and **Clear** removes the source. A pack the platform also ships keeps the platform's own files.

**Artificial Intelligence** is the switch that turns AI on and off for the whole platform. See [Run XTM One with AI switched off](/xtm-one/administer/running-without-ai/).

**Onboarding**, on XTM One only, clears the progress of the guided setup **Set up the CTEM loop** with **Reset onboarding**, as after a fresh install. The guided setup then starts again from its first step, and nothing opens by itself: start it from the **CTEM Command Center**, on :menu[Home], or from the page of the CTEM loop fleet. See [Read the home dashboard](/xtm-one/use/dashboard/). Your organization profile, integrations and fleets are not changed.

:::example[Prepare the platform of Grand Meridian Hotels]
Hélène Marchetti sets up `https://xtm-one.grand-meridian.example`, which Marc Dupuis deployed with an XTM One license in its environment.

- **Platform**: the license shows as set by `ENTERPRISE_LICENSE`. She names the platform "Grand Meridian AI" and uploads the company logo and favicon.
- **AI and models** > **Models**: she adds an Azure OpenAI provider for chat, and an Ollama provider in the Paris datacenter, which she chooses as the embedding model so that the documents of "Grand Meridian security policies" never leave the network.
- **Access and security** > **Authentication**: Microsoft Entra ID through OpenID Connect, with **On-the-fly user creation** on and `grand-meridian.example` as the only allowed domain.
- **Access and security** > **Security audit**: **Re-run** reports sessions that last 7 days; she sets **Absolute session lifetime (minutes)** to `1440` in **Security options**, so that everyone signs in again every day.
- **Usage and quotas** > **Quotas**: 50 agentic executions a day per user, and **Unlimited** on the group **SOC**, whose night shift runs "Night shift triage" all night.
- **Usage and quotas** > **Observability**: **Trace retention (days)** at `30`, **Store full payloads** off, **Audit log retention (days)** at `365`.
- **Usage and quotas** > **Storage & retention**: **Chat uploads** at `365` days, as the company's data policy asks. **Preview** finds nothing older to delete, and she saves.
- **Agents and automations** > **Platform Health**: in **Status**, she turns on **Platform Health for XTM One** with **Log every write instead of executing it**, to read what it would change before letting it act. In **Run agentic checks as**, she picks Marc Dupuis, who can read OpenCTI and OpenAEV.
- **AI and models** > **Media**: in **Image Generation**, she keeps the image model of the Azure OpenAI provider and picks `gpt-image-1` of a second provider, OpenAI, as **Fallback Model**, so that an outage or a quota run out on Azure does not stop the pictures agents draw for their decks.
- **Organization** > **Profile**: hospitality and Europe in **Identity**. From :menu[CTEM > Cases], **Configuration** > **Validation & Risk**, she sets the euro and an hourly rate of 85 in **Risk appetite and costs**. On the **Business** tab of :menu[CTEM > Inventory], she adds the payment platform and the booking engine as primary assets.

The next morning, the audit shows no `Critical` finding, and Julien Bernard sees the SOC's usage in **Model usage**.
:::

## What's next

- [Configure single sign-on](/xtm-one/administer/sso/)
- [Protect your data and approve what agents do](/xtm-one/administer/ai-governance/)
- [Keep secrets in your vault](/xtm-one/administer/secret-vaults/)
- [XTM One configuration reference](/reference/xtm-one/configuration/)
