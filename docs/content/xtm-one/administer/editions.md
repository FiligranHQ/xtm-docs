---
title: What each edition of XTM One brings
description: What the Community Edition and the Enterprise Edition of XTM One give, the two ways to activate the Enterprise Edition, what a license carries, and what happens when the Enterprise Edition ends.
doc_type: explanation
products: [xtm-one]
personas: [admin, platform-engineer]
owner: docs-xtm-one
last_reviewed: 2026-12-20
migrated_from:
  - xtm-one:/administration/editions-and-licensing/
---

XTM One is one platform with two editions, and every deployment contains all of it. The edition decides whether AI is licensed, and three administration features besides: single sign-on, SCIM provisioning and the login history. In the **Community Edition**, the platform runs without AI: password sign-in, users, settings, integrations, the connections to OpenCTI, OpenAEV and OpenCRQ and their MCP servers work, while agents, chat and automations are listed but locked. In the **Enterprise Edition**, every capability is available. A deployment is in Enterprise Edition as soon as an OpenCTI or OpenAEV instance in Enterprise Edition is connected to it, or an XTM One license is installed; no redeployment is needed. OpenCRQ is never a source: it takes its own edition from the XTM One license. Whether AI actually runs is a separate switch an administrator holds: see [Run XTM One with AI switched off](/xtm-one/administer/running-without-ai/).

::diagram{id=xtm-one-editions-activation}

## What each edition gives

| Area | Community Edition | Enterprise Edition |
| --- | --- | --- |
| Password sign-in, two-factor authentication, users, groups, invitations, API keys | Yes | Yes |
| [Single sign-on](/xtm-one/administer/sso/) through OpenID Connect or SAML, and the XTM Hub sign-in gate that goes through it | No | Yes |
| [SCIM provisioning](/xtm-one/administer/settings/#provision-accounts-from-microsoft-entra) from an identity provider | Deactivating and deleting accounts only | Yes |
| The login history: the **Recent sign-ins** card of each profile | No | Yes |
| :menu[Administration > Settings], branding, :menu[Administration > Audit logs], the security audit, secret vaults | Yes | Yes |
| :menu[Administration > Filigran Experience]: the edition, the license and the [XTM Hub](/xtm-one/administer/xtm-hub/) connection | Yes | Yes |
| Registering OpenCTI, OpenAEV and OpenCRQ, and the exposure figures of the CTEM dashboards | Yes | Yes |
| [CTEM cases](/xtm-one/use/ctem-cases/#work-a-case-without-agents) worked by hand: opening a case from signals or for an exposure no source reported, then taking it to its close | Yes | Yes |
| The MCP servers of the connected platforms, such as `/mcp/opencti`, for AI clients | Yes | Yes |
| Connecting and setting up an integration from the catalog, an OpenAPI integration included, except Agent-to-Agent (A2A) integrations | Yes | Yes |
| Integrations already connected, relays, browser profiles: kept and editable | Yes | Yes |
| Preparing AI providers in :menu[Administration > Settings > AI and models > Models], for use once the Enterprise Edition is active | Yes | Yes |
| :menu[Administration > Observability]: what AI activity already happened | Yes, read only | Yes |
| Chat, in XTM One, in messaging apps and in the assistants of OpenCTI, OpenAEV and OpenCRQ (in OpenCRQ, only when the license names it as a Sub-License) | No | Yes |
| Agents and their assignments, background tasks, workspaces | No | Yes |
| :menu[Orchestration > Fleets]: [teams of agents](/xtm-one/build/fleets/) that work in one workspace | No | Yes |
| The **Value** tab of :menu[Work > Tasks]: [what the agents' work is worth](/xtm-one/use/value/), in hours saved and net value | No | Yes |
| :menu[Agent Studio]: knowledge bases, prompts, templates, skills | No | Yes |
| Connecting a new MCP server or custom tool; creating variables | No | Yes |
| The agent MCP endpoints and Agent-to-Agent interoperability, A2A integrations included | No | Yes |
| The exposure briefing, the AI assessments of each CTEM stage, and **Check now** on a case, which asks the fleet that runs the case to read its source again | No | Yes |
| Agentic capacity | None | The included allowance, or the license's capacity |

There is nothing in between: the Enterprise Edition from a connected platform and the Enterprise Edition from a license unlock the same capabilities. They differ only in their capacity, described in [What a license carries](#what-a-license-carries) and [The included allowance](#the-included-allowance).

In the Community Edition, the locked areas stay in the menu with a lock, and hovering one says why. A creation button opens **Activate Enterprise Edition to unlock AI**, which lists the two ways to activate it with **Start free trial** and **Contact sales**. The integration catalog is the exception: a card opens its setup, and only an A2A card opens that dialog. On the home dashboard, the notice **AI is not activated - this deployment runs Community Edition** has a close button: once closed, it stays closed for that person, on every device. **Fleets** opens on a notice that fleets need the agentic AI license: the fleets are kept, and listed again once the Enterprise Edition is back. **Value** opens on "Value is part of Enterprise Edition." with the same two buttons. Both stay open when the Enterprise Edition is active and an administrator switches AI off. In :menu[Administration > Settings > Access and security], the **Single Sign-On (SSO)**, **Login history** and **SCIM provisioning** cards say that they require the Enterprise Edition; the administrator's AI switch has no effect on these three. Everything else that exists stays readable, and nothing you prepare, such as users, groups, AI providers or platform connections, is lost when the edition changes.

## Activate the Enterprise Edition

Two ways, neither needs a redeployment:

- **Connect a platform in Enterprise Edition.** Register an OpenCTI or OpenAEV instance that holds its own Enterprise Edition license: XTM One is in Enterprise Edition as soon as the registration is accepted. An OpenAEV license issued under the product's former name counts too. OpenCRQ sends no license when it registers, so registering it does not change the edition of XTM One. See [Connect the modules to each other](/deploy/configure/connect-modules/).
- **Install an XTM One license.** In :menu[Administration > Settings > Platform], copy the **Instance ID** from the card of that name at the top: Filigran needs it to issue the license. Then open :menu[Administration > Filigran Experience] and, in the **Enterprise Edition** card, click **Install License**, paste the license's PEM certificate and confirm. You can set it in `ENTERPRISE_LICENSE` instead, on the platform and on the worker, then restart: the variable wins over a license pasted in the interface, and the card then offers no button to change it. See the [XTM One configuration](/reference/xtm-one/configuration/#platform-mode).

The **Enterprise Edition** card of :menu[Administration > Filigran Experience] says where the edition comes from. In the Community Edition, it reads **Community Edition** and offers **Install License** and **Start free trial**. With the Enterprise Edition from a connected instance, its **Source** reads **Connected Enterprise Edition platform**, and it lists the **Connected platforms**. With a license, it shows its **Source**, **Organization**, **Scope**, **Start date**, **Expires** and **Type**, with **Update License**, and **Remove License** for a license pasted in the interface.

A license is refused when it was not issued by Filigran for XTM One, or has ended. After its end date, a standard license keeps working for a 90-day grace period, and the card warns **License expires within 3 months** beforehand; a trial license stops at its end date.

## What a license carries

A license carries two things, and never switches a capability on or off:

- **Agentic capacity**: how many agentic executions the deployment may run per day, per month and per year. One agentic execution is one complete request: a chat turn, an assignment run, a background task, however many agents and tools it involves. The day and the month are calendar periods; the year runs from the start date of the license to its anniversary, not from 1 January. The license banner of :menu[Administration > Settings > Usage and quotas > Quotas] lists the ceilings under **Agentic execution quotas**, daily, monthly and yearly, with `∞` for a period the license sets no ceiling for.
- **Sub-Licenses**: the OpenCTI, OpenAEV and OpenCRQ instances the license also puts in Enterprise Edition, by instance or **Global** for every instance of that module. A license issued from 17 November 2026 puts every instance of the three in Enterprise Edition, whatever its Sub-Licenses. Each gets its Enterprise Edition from XTM One when it registers.

::screenshot{id=xtm-one-editions-license-card alt="The Enterprise Edition card of Filigran Experience with its Activated tag: a license read from an environment variable, issued to Filigran, with its scope, start date, expiry date and type, and the platforms connected to XTM One."}

### The included allowance

When the Enterprise Edition comes from a connected instance and no XTM One license is installed, the deployment runs under an included allowance of 3,000 agentic executions a year, shared by all its users, with no daily or monthly ceiling. Its year runs from the date the platform was created. It is sized to discover and try the agents, not for production. Installing a license replaces it with the license's capacity.

:menu[Administration > Settings > Usage and quotas > Quotas] shows which ceilings apply and where they come from, and lets you give users a default share and set overrides per group or per user within those ceilings. Under the included allowance, nothing caps a single day: a default share per user keeps a few people from spending the year's allowance in a few weeks.

## When the Enterprise Edition ends

A deployment returns to the Community Edition when its last source goes: the connected platform reports, when it registers again, that it lost its Enterprise Edition, or it is unregistered; or the license is removed or ends. Within a few seconds, or up to five minutes after a license reaches its end, AI stops starting, in the interface and in the automations:

- Schedules, integration events, webhooks and messaging bots start no AI work. A person writing to a bot is told that the Enterprise Edition is required; an assignment's webhook answers its sender with a `403` and the same explanation, and the webhook of a flow with a step that needs AI with a `429` asking to retry later; a flow without AI runs as usual.
- A run that comes due is **Held** and starts by itself once the Enterprise Edition is back, or fails with the cause **AI not licensed** after `AI_UNAVAILABLE_HOLD_MAX_SECONDS` (one week by default).
- Decisions keep waiting for their answer. A decision on a CTEM case can still be answered. XTM One records the answer, and the case's agent goes on with it once the Enterprise Edition is back. A work item that no agent owns can be answered too. Any other decision, such as a tool approval or a paused run, is read only, with the reason: "Answering this starts an agent, and agents need Enterprise Edition. You can answer once Enterprise Edition is active." Under **Waiting for me**, in :menu[Work > Tasks], its recipient can end it with **Dismiss decision**.
- Nothing is deleted, paused or charged. When the Enterprise Edition is back, everything resumes on its own; a schedule that missed several occurrences runs once, not once per occurrence.

Work already running finishes under its own time limit.

Sign-in and provisioning change at the same moment. Their configuration is kept, and applies again as it was once the Enterprise Edition is back:

- The sign-in page offers no identity provider, and password sign-in is on, even where it was turned off. An account that signs in only through single sign-on can be given a password, which stops working when the Enterprise Edition is back. See [Single sign-on without the Enterprise Edition](/xtm-one/administer/sso/#single-sign-on-without-the-enterprise-edition).
- SCIM provisioning only deprovisions: the identity provider can still read, deactivate and delete accounts, so people who leave still lose their access, and every other call is refused with a `403`. No new token can be generated; the existing ones can still be listed and revoked.
- The **Recent sign-ins** card leaves the profiles. The sign-ins stay in :menu[Administration > Audit logs].

When an XTM One license alone keeps the Enterprise Edition, and single sign-on or SCIM provisioning is in use, administrators see a banner on every page during the last 30 days before the license ends, grace period included, with **Renew the license**, which opens :menu[Administration > Filigran Experience]. A connected instance in Enterprise Edition also keeps the Enterprise Edition: the banner then does not show.

:::example[From a connected OpenCTI to a license of its own]
Grand Meridian Hotels runs OpenCTI in Enterprise Edition. Marc Dupuis installs XTM One at https://xtm-one.grand-meridian.example, and Hélène Marchetti registers OpenCTI with it.

- As soon as OpenCTI registers, the **Enterprise Edition** card of :menu[Administration > Filigran Experience] reads that the Enterprise Edition is active through the connected platform, under the included allowance. Sophie Laurent builds **Velvet Harbor watcher** and the SOC tries **Night shift triage**.
- After a month, :menu[Administration > Settings > Usage and quotas > Quotas] shows a third of the year's allowance spent, mostly by the SOC. Hélène sends the **Instance ID** to Filigran and receives a license with a yearly capacity sized for the three teams, and OpenAEV and OpenCRQ as **Sub-Licenses**.
- Marc keeps the license in the deployment's configuration rather than in the database. The reference deployment already passes `XTM_ONE_ENTERPRISE_LICENSE`, from `.env`, to `xtm-one` and `xtm-one-worker` as `ENTERPRISE_LICENSE`: he sets it in `.env` to the PEM certificate, between double quotes, and restarts.

  ```bash
  # .env
  XTM_ONE_ENTERPRISE_LICENSE="-----BEGIN CERTIFICATE-----
  ...
  -----END CERTIFICATE-----"
  ```

  ```bash
  docker compose up -d
  ```

  After the restart, the **Source** of the **Enterprise Edition** card reads **Environment variable**, and the license banner of **Quotas** shows the license's daily, monthly and yearly ceilings.
:::

::try-enterprise[Put agents on the exposures you already follow: they read the signals, work the cases and brief you, and you keep the decisions.]

## What's next

- [Run XTM One with AI switched off](/xtm-one/administer/running-without-ai/)
- [Set up the platform in Settings](/xtm-one/administer/settings/)
- [Govern how AI is used](/xtm-one/administer/ai-governance/)
