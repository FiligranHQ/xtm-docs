---
title: Editions and licensing
description: What the Community and Enterprise Editions of OpenCTI, OpenAEV, OpenCRQ and XTM One include, how a Filigran license turns the Enterprise Edition on, and what happens when it expires.
doc_type: explanation
products:
  - opencti
  - openaev
  - opencrq
  - xtm-one
personas: [evaluator, admin, executive]
owner: docs-platform
last_reviewed: 2026-11-01
sidebar_position: 2
migrated_from:
  - opencti:/administration/enterprise/
  - openaev:/administration/enterprise/
---

OpenCTI, OpenAEV, OpenCRQ and XTM One each come in two editions. The Community Edition is free and open source. The Enterprise Edition adds the AI agents and what an organization needs to run at scale: automation, data segregation, single sign-on, audit. Both editions are the same software and the same container images: a Filigran license turns the Enterprise Edition on, and nothing needs to be reinstalled. One Filigran license, installed in XTM One, can cover the four modules. OpenCTI and OpenAEV also take a license of their own; OpenCRQ takes its license from XTM One only. When the license ends, the platform falls back to the Community Edition and keeps all its data. This page explains what each edition contains, how a license is applied, and what happens when it expires.

::try-enterprise[See the difference on your own data: agents that work your cases, playbooks that sort new intelligence, tests through the EDR you already have. The trial is free, for one month.]

::diagram{id=start-editions-license}

## The two editions side by side

| Module | Community Edition | The Enterprise Edition adds |
| --- | --- | --- |
| **OpenCTI** | The knowledge graph, connectors you run yourself, investigations, cases, drafts, dashboards, live streams and feeds | [Playbooks](/opencti/use/automate/playbooks/) that work on new knowledge as it arrives, [priority intelligence requirements](/opencti/use/analyze/pir/) that score the threats that matter to you, segregation between organizations, finished documents sent by email, AI, single sign-on, the audit log |
| **OpenAEV** | Scenarios, simulations and atomic tests through the OpenAEV agent, phishing and crisis exercises, findings, dashboards, collectors and injectors you run yourself | Tests through the [EDR you already have](/openaev/use/executors/), [chained and autonomous attacks](/openaev/use/attack-chaining/), scenarios and detection rules drafted by AI, several tenants, single sign-on, the audit log |
| **OpenCRQ** | Risk scopes, risk scenarios priced in money, controls, treatment plans, dashboards, the imports from OpenCTI and OpenAEV, one tenant | [**Ask Ariane**](/xtm-one/use/in-opencrq/), which answers from your risk data, and [several tenants](/opencrq/administer/tenants/) |
| **XTM One** | The exposure posture, the inventory, the signals, the scope gate and the cases of the CTEM loop, integrations, the MCP servers of the connected modules | [Agents](/xtm-one/build/agents/), the [chat](/xtm-one/use/chat/) and [fleets](/xtm-one/build/fleets/), including the CTEM loop fleet that works the cases with you, [the value of their work](/xtm-one/use/value/), single sign-on, SCIM provisioning |

In OpenCTI and OpenAEV, the Enterprise Edition also deploys integrations from the catalog, with [XTM Composer](/deploy/integrations/composer/).

## One code base, two licenses

The modules follow the open core model. The source code of the Enterprise Edition features is public, in the same GitHub repository as the rest of the platform, but under another license:

- the Community Edition is under the Apache License, Version 2.0;
- the Enterprise Edition is under the Enterprise Edition License of the module, in the `LICENSE` file of its repository.

Each source file says in its header which license it falls under; a file without such a header belongs to the Community Edition.

## Who gets a license

Filigran is the only provider of Enterprise Edition licenses.

| Situation | License |
| --- | --- |
| On-premises production use | An annual subscription, under a Filigran Enterprise agreement |
| Filigran SaaS | Included, without anything to do |
| Trying the Enterprise Edition | A free trial license, for one month, with **Start free trial** at the top of this page. Requested for XTM One, it covers the four modules |
| Development, testing and research, such as building a connector or a partner integration | Free of charge, on request |
| Charity organizations with NGO status | Free of charge, on request |

To ask for any of the others, choose **Contact sales** at the top of this page.

## What the Enterprise Edition adds to OpenCTI

The pages of these features carry the Enterprise Edition badge, or say in their first lines which part needs it.

| Area | Enterprise Edition features |
| --- | --- |
| Automation | [Automate with playbooks](/opencti/use/automate/playbooks/), [priority intelligence requirements](/opencti/use/analyze/pir/) |
| Access and segregation | [Separate data between organizations](/opencti/administer/organizations/), restricting an object to its [authorized members](/opencti/administer/sharing/), the restricted entities screen of [markings](/opencti/administer/markings/), [capabilities in drafts](/opencti/administer/roles/), [request access](/opencti/administer/request-access/) |
| Sign-in | [Single sign-on](/opencti/administer/sso/): every login provider other than local email and password, such as OpenID Connect, SAML or LDAP |
| Audit | [Audit who did what](/opencti/configure/activity/): the audit log of administration and security actions, its alerts, and user analytics |
| Finished intelligence | Fintel templates of [entity types](/opencti/configure/entities/), [fintel designs](/opencti/configure/fintel-designs/), [dissemination lists](/opencti/use/share/dissemination-lists/), [email templates](/opencti/configure/email-templates/) |
| Search and AI | [Search inside files](/opencti/configure/file-indexing/) to search inside documents, the AI features of [Refine content with AI](/opencti/use/enrich/refine-content/), [AI extraction](/deploy/configure/ai-extraction/) of entities from documents |
| Integrations | Deploying connectors from the catalog with [XTM Composer](/deploy/integrations/composer/): without the license, the catalog is read-only |
| Customization | Third-party analytics and **Remove Filigran logos**, in the [platform parameters](/opencti/configure/parameters/) |

:::only{opencti=">=7.260811 <7.261210"}
In the [draft workflow](/opencti/use/automate/draft-workflow/), the **Conditions**, **Organization sharing**, **Authorized members** and **Comment** of a transition, and the **On enter actions** and **On exit actions** of a status, need the Enterprise Edition. Statuses and transitions themselves work in both editions.
:::

:::only{opencti=">=7.261210"}
In the workflows of [drafts](/opencti/use/automate/draft-workflow/) and of [every entity type](/opencti/use/automate/entity-workflows/), the **Conditions**, **Organization sharing**, **Authorized members** and **Comment** of a transition, and the **On enter actions** and **On exit actions** of a status, need the Enterprise Edition. Statuses, transitions and closing reasons work in both editions.
:::

Throughout the interface, an Enterprise Edition feature on a Community platform carries an EE chip. An administrator can start the Enterprise Edition from there; other users get **Create a feedback**, to ask for it.

::::only{opencti=">=7.260811"}
:::xtm-one[XTM One and the AI features]
The AI features of OpenCTI need the Enterprise Edition. When OpenCTI is registered with XTM One, the XTM One agents take over the agentic AI of OpenCTI, under the same Filigran AI Terms. An administrator turns them on in the **Enterprise Edition** card of :menu[Settings > Filigran Experience]. See [Connect to XTM Hub](/opencti/configure/xtm-hub/) for the card and [XTM One in OpenCTI](/xtm-one/use/in-opencti/) for the agents.
:::
::::

## What the Enterprise Edition adds to OpenAEV

The **Enterprise Edition** card of the OpenAEV settings lists what the license unlocks:

- AI-powered scenario generation and remediation;
- agentless execution through your endpoint detection and response (EDR) tool, with executors such as CrowdStrike Falcon, SentinelOne and Tanium;
- [single sign-on](/openaev/administer/sso/);
- [multi-tenancy](/openaev/administer/multi-tenancy/), to serve several tenants from one platform;
- autonomous scenarios with chaining;
- deploying collectors and injectors from the catalog with [XTM Composer](/deploy/integrations/composer/);
- dedicated technical support.

The [audit log](/openaev/administer/audit-log/) of logins and changes needs it too.

An administrator applies the license from that card: its button opens the **OpenAEV Enterprise Edition (EE) license agreement** dialog, where you paste the license and click **Enable**. A license can also be set in `openaev.application-license`, in the [openaev block](/reference/openaev/configuration/#openaev) of the configuration reference: it replaces the one entered in the card, and the card then offers neither to change it nor to disable it. Once a license applies, the card reads **Activated** and shows its **License source**, **Organisation**, **Scope**, **Start date**, **Expiration date** and **License type**. It reads **Expired** once the license has ended, and **Disable Enterprise Edition** turns the edition off without losing data.

**With the Filigran license of your deployment.** The license installed on XTM One, signed by Filigran for the XTM platform, also works as the license of OpenAEV when its OpenAEV sub-license is global or names this instance. The **Platform identifier** it names is in the **OpenAEV platform** card of :menu[Settings > Parameters]. Enter the license in the card or set it in the configuration, as above: the **License source** then reads **Filigran license**, instead of **OpenAEV license**.

**Through XTM One.** OpenAEV can also take its Enterprise Edition from XTM One, without a license of its own. When OpenAEV is registered with XTM One and the Filigran license installed there covers this platform, XTM One returns it each time OpenAEV registers, every 5 minutes, and OpenAEV verifies its signature itself. The **License source** then reads **Filigran license (through XTM One)**, and the card notes that the Filigran license of the connected XTM One grants the edition. It has no **Disable Enterprise Edition**: OpenAEV holds no license to disable. A valid license entered in OpenAEV or set in its configuration takes precedence. How OpenAEV registers with XTM One is in [Connect the modules](/deploy/configure/connect-modules/#register-the-platforms-with-xtm-one).

An XTM One that answers without its license grants nothing. OpenAEV then logs a warning that starts with `[XTM One] XTM One reports ee_enabled=true but returned no Filigran-signed license certificate`, and asks for an XTM One upgrade.

A Filigran license, entered in OpenAEV or received from XTM One, keeps the Enterprise Edition on for 90 days after its expiration date. A trial license stops at once.

::screenshot{id=openaev-experience-enterprise-edition-card alt="The Enterprise Edition card of the OpenAEV Filigran Experience page, with its Activated chip and the License source, Organisation, Scope, dates and License type of the license in force."}

## What the Enterprise Edition adds to OpenCRQ

The Enterprise Edition of OpenCRQ adds two things, and nothing else needs it:

- **Ask Ariane**, the assistant of the top bar, answered by an AI agent of XTM One: see [XTM One in OpenCRQ](/xtm-one/use/in-opencrq/);
- more than one tenant on one platform: see [Run several tenants in one platform](/opencrq/administer/tenants/).

OpenCRQ takes its Enterprise Edition from XTM One only. To try it, request a trial license for XTM One: it covers OpenCRQ once OpenCRQ is registered. No license can be entered in OpenCRQ, neither in its interface nor in its configuration. Each time OpenCRQ registers with XTM One, every 5 minutes, XTM One returns the Filigran license installed there. OpenCRQ verifies it against the Filigran certificate authority built into its image. The license must sub-license OpenCRQ globally, or name this instance. A Filigran license installed on the platform before 17 November 2026 keeps working until it expires.

The **Filigran license** card of :menu[Settings > Parameters] shows the edition, the **License type**, **License valid until** and the **Source**: **Distributed by XTM One**, or **Installed on this instance**. How OpenCRQ checks the license, and how long a grant lasts, is in [Configure OpenCRQ](/deploy/configure/opencrq/#the-edition).

In the Community Edition, the card offers every user **Contact sales** and **Start free trial**, which open the Filigran website in a new tab. So do the dialogs that open from **Ask Ariane** and from **Create** on the **Tenants** page. OpenCRQ hides both when the fix is on XTM One's side, such as while XTM One cannot be reached: see [Check the edition, XTM One and the usage telemetry](/opencrq/configure/parameters/#check-the-edition-xtm-one-and-the-usage-telemetry).

## What the Enterprise Edition adds to XTM One

The Enterprise Edition licenses everything agentic in XTM One, and three administration features:

- agents and their assignments, the chat, fleets, knowledge bases, skills, and the bots of messaging apps;
- the exposure briefing and the AI assessment of each stage of the CTEM Command Center;
- [single sign-on](/xtm-one/administer/sso/), SCIM provisioning and the login history.

The CTEM loop shows the difference. In the Community Edition, XTM One records the signals, decides which ones matter and opens the cases, and your team works them. In the Enterprise Edition, the agents of the CTEM loop fleet also scope each case, recommend a fix and prepare the next step, and wait for your approval where you ask for it.

XTM One is in Enterprise Edition as soon as a Filigran license is installed in it, or an OpenCTI or OpenAEV with its own Enterprise Edition license is registered. [What each edition of XTM One brings](/xtm-one/administer/editions/) compares the two editions area by area, and explains how to install the license.

## Apply a license to OpenCTI

A license is a certificate in PEM format, which you enter in the interface or set in the configuration.

**In the interface.** Open :menu[Settings > Parameters] and click **Manage your Enterprise Edition license**, in the **OpenCTI platform** card. You need the **Manage parameters** capability. Paste the license in the **OpenCTI Enterprise Edition (EE) license agreement** dialog and click **Enable**: by doing so, you accept the Enterprise Edition license terms for your organization. The **Enterprise Edition** card of :menu[Settings > Filigran Experience] has the same button, and **Update license** to replace a license. The [platform summary](/opencti/configure/parameters/#read-the-platform-summary) then shows the license: who it was issued to, its scope, its dates and its type.

**In the configuration.** Set the certificate in `app:enterprise_edition_license`, or `APP__ENTERPRISE_EDITION_LICENSE` in the environment of the platform. A license set this way replaces the one entered in the interface, and the interface no longer offers to disable the Enterprise Edition. Use it when the configuration of your deployment is managed as code. The key is in the [Basic parameters](/reference/opencti/configuration/#basic-parameters) of the configuration reference.

:::only{opencti=">=7.261109"}
**With the Filigran license of your deployment.** The license installed on XTM One, signed by Filigran for the XTM platform, also works as the license of OpenCTI when its OpenCTI sub-license is global or names this platform. Enter it in OpenCTI or set it in the configuration, as above: the **License source** of the **Enterprise Edition** card then reads **Filigran license**, instead of **OpenCTI license**.

**Through XTM One.** OpenCTI can also take its Enterprise Edition from XTM One, without a license of its own. When OpenCTI is registered with XTM One and the Filigran license installed there covers this platform, XTM One returns it at each registration, and OpenCTI verifies its signature itself. The **License source** then reads **Filigran license (through XTM One)**. A valid license entered in OpenCTI or set in its configuration takes precedence. How OpenCTI registers with XTM One is in [Connect the modules](/deploy/configure/connect-modules/).

This needs an XTM One release that sends its license back each time OpenCTI registers, such as the one the [compatibility matrix](/deploy/upgrade/compatibility/) documents: upgrade XTM One before OpenCTI. With an older XTM One, OpenCTI gets no Enterprise Edition from it, and its logs warn `[XTM One] Enterprise Edition not granted by the XTM license`, asking for the XTM One upgrade.

::screenshot{id=opencti-experience-enterprise-edition-card alt="The Enterprise Edition card of the Filigran Experience page, with its Activated chip, the License source, Organization, Scope, dates and License type of the license."}
:::

### What OpenCTI checks

A license turns the Enterprise Edition on only when all of these hold:

- Filigran signed it, for OpenCTI;
- its scope covers the platform: **Global** covers every platform of your organization, **Current instance** only the platform whose **Platform identifier** it names. Give this identifier, from :menu[Settings > Parameters], when you ask for a license tied to one platform;
- today falls between its start date and its expiration date, grace period included;
- on a long-term support (LTS) version, it is an LTS license.

### Long-term support versions

An LTS version of OpenCTI, such as 7.260811 LTS, needs an LTS license before anything else. Until one is applied, every user who signs in sees the **OpenCTI LTS license agreement** dialog instead of the platform, with the **Platform identifier** to give Filigran. A user with the **Manage parameters** capability pastes the license there and clicks **Enable**. A trial or standard license does not open an LTS version. See [Release lifecycle](/deploy/upgrade/lifecycle/) to choose between an LTS line and the latest releases.

## When the license expires

| License | Before it ends | When it ends |
| --- | --- | --- |
| Trial | A banner counts the days left | The Enterprise Edition stops at once |
| Standard or LTS | From three months before, the license cards warn **Your Enterprise Edition license will expire in less than 3 months.** | A red banner counts down a grace period of three months, then the Enterprise Edition stops |

:::only{opencti=">=7.261030"}
A license that comes from XTM One gets a grace period of 90 days instead of three months.
:::

When the Enterprise Edition stops, the platform runs as a Community Edition:

- Enterprise Edition screens show the EE chip again, and the background work behind them stops. Playbooks no longer run, files are no longer indexed, and the audit log records nothing new.
- Your data stays intact: playbooks, PIRs, templates and every piece of knowledge are kept, and work again as soon as a valid license is applied.
- Single sign-on stops working. When no other way to sign in is left, OpenCTI turns local authentication back on, so an administrator can still sign in: see [Sign in the first time and keep an emergency account](/deploy/configure/first-access/).
- On an LTS version, the whole platform is blocked again behind the LTS license dialog.

To turn the Enterprise Edition off on purpose, click **Disable Enterprise Edition** in the **Enterprise Edition** card of :menu[Settings > Filigran Experience], then **Validate**. The same rules apply: features stop, data stays.

OpenCRQ keeps the Enterprise Edition for 90 days after the end date of a standard, LTS or not-for-resale (NFR) license, and a trial license gets no grace. Each verified answer of XTM One grants the edition for 7 days. After a restart, OpenCRQ runs the Community Edition until its next registration succeeds. When the Enterprise Edition stops, OpenCRQ deletes no data: **Ask Ariane** becomes unavailable, and each person reaches only one of their tenants. See [Run several tenants in one platform](/opencrq/administer/tenants/#before-you-start).

## What's next

- [Set the platform parameters](/opencti/configure/parameters/), where the edition and the license show.
- [Release lifecycle](/deploy/upgrade/lifecycle/), for LTS versions and their licenses.
- [Quick start](/start/quick-start/), to try OpenCTI in Community Edition on your machine.
