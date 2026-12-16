---
title: Set up the organization profile agents read
description: Fill the organization profile XTM One agents read, draft it from your platforms and documents, set the risk appetite, CTEM case sync and prioritization policy, and choose what agents receive.
doc_type: how-to
products: [xtm-one]
personas: [admin]
owner: docs-xtm-one
last_reviewed: 2026-11-29
---

Agents rank, scope and estimate with what they know of your organization: its sector and regions, its primary assets, its software, its risk appetite and costs. They read it in the organization profile. Who you are and what you can lose sit in :menu[Administration > Settings > Organization], on two tabs. What you run sits on :menu[CTEM > Inventory]: assets, asset groups, software, primary assets and the exposure policy. This page fills the Settings part, from your platforms and documents or by hand, sets the prioritization policy, and chooses how much of the profile every agent receives.

::screenshot{id=xtm-one-administer-organization-import alt="The Draft dialog of Settings > Organization: Platform facts, the connected platforms read on every draft, then Description, Documents and Website for the model to read, the note About one chat turn of your quota, and the Draft button."}

## Before you start

- Your account is an administrator. Only administrators open Settings, and only they change the profile. Every user with a CTEM right reads :menu[CTEM > Inventory] (see [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem)), and only administrators edit it.
- The profile is shared context. The info bubble next to its title, **About the organization profile**, says it: "Shared context: the whole profile is visible to every user and every agent of this XTM One platform."
- **Draft** reads the connected OpenCTI, OpenAEV and OpenCRQ: connect them in :menu[Administration > Settings > Integrations].
- **Draft** reads a description, documents and a website only with a model. With AI switched off, it reads the platforms only. See [Run XTM One with AI switched off](/xtm-one/administer/running-without-ai/).

## What the profile holds

The profile has two tabs on Settings, and the parts that describe what you run sit on the inventory. Each card is one part of what agents read.

| Where | Card | What agents learn from it |
| --- | --- | --- |
| **Organization** | **Identity** | The name, size, sector, sub-sector and regions of operation |
| **Organization** | **Enterprise knowledge** | Your procedures, which agents search on demand |
| **Organization** | **Organization context in agents** | Not read by agents: how much of the profile every agent receives |
| **Risk and response** | **Risk appetite and costs** | The currency, the hourly rate and the money thresholds |
| **Risk and response** | **CTEM case sync** | The ticketing project CTEM cases go to, and how the tickets follow the cases |
| **Risk and response** | **Reference exchange rates** | The rates that convert an amount priced in another currency |
| :menu[CTEM > Inventory] | The **Assets**, **Asset groups**, **Software**, **Business** and **Exposure policy** tabs | What runs where, the software, the primary assets, the shipped products, the tracked organizations, and the rules the CTEM funnel applies |

Each tab has its own address, so you can bookmark it or send it to a colleague: `/settings/organization` for **Organization**, `/settings/organization/profile/risk` for **Risk and response**. The addresses of the former tabs, such as `/settings/organization/profile/technology`, open **Organization**. Add `?card=` and a card's key to open the tab on that card. A card that moved to :menu[CTEM > Inventory] has its own address there, such as `/ctem/inventory/software`: its key after `?card=` opens nothing.

::screenshot{id=xtm-one-administer-organization-profile-tabs alt="The Risk and response tab of the organization profile of Grand Meridian Hotels. Under the tab bar, the line that counts the fields not filled on this tab, with Continue onboarding in chat. At the top of the tab, the fields not filled, among them Risk tolerance per scenario, Escalation threshold and Ticketing target, then the Risk appetite and costs card."}

Agents read some fields of the profile as a contract: the organization name, sector, regions and size, the primary assets, the software, the PIRs, the two money thresholds, the hourly rate, the currency and the ticketing target. Settings reports the fields of its two tabs, and :menu[CTEM > Inventory] the others. A tab with fields not filled shows their number on the tab bar. A line under the tab bar counts those of the open tab, names the other tab's, and offers **Continue onboarding in chat**. Each tab lists its own at the top under "Fields not filled, reported by every agent that needs them:". Click one to open the form on that field. The ticketing target is filled once **CTEM case sync** has both its **Ticketing integration** and its **Ticketing project**.

Each save writes a new version of the profile. The line under the title gives its number and date, and says "from the form" for a save of the form, or "from a draft of the platforms" for a version saved from a former draft. A version saved from **Draft**, with **Save accepted (n)**, shows only its number and date. Agents cite the fields they used and name the ones not filled; they never guess them.

**Edit** opens the form on both tabs. Switching tabs keeps what you typed, a tab with changes not saved shows **Unsaved**, and one **Save** at the bottom saves both. Leaving the page with an edit not saved asks you first. **Enterprise knowledge**, **Organization context in agents** and **Reference exchange rates** have their own **Edit**, and save on their own.

## Draft the profile from your platforms and documents

**Draft** reads your platforms, and with a model your own words and documents, then proposes values for the fields of the two tabs. Nothing is saved until you click **Save**.

:::steps
1. Open :menu[Administration > Settings > Organization] and click **Draft**.
2. Check **Platform facts**: the connected OpenCTI, OpenAEV and OpenCRQ, read on every draft. When none is connected, the dialog reads "No platform is connected." with a link to :menu[Administration > Settings > Integrations].
3. To give the model more to read, fill **Description**, **Documents** or **Website**.
4. Click **Draft**.
5. Review the proposals, then click **Save accepted (n)**.
:::

What the model reads:

- **Description**: up to 4,000 characters on your organization.
- **Documents**: up to 5 files of 10 MB each, 60,000 characters in all. They are read for this draft and not stored.
- **Website**: one page, and at most 4 links of the same site. Private addresses are refused.

A draft that calls the model costs about one chat turn of your quota. When the quota is used up, the dialog says so, with a link to your usage.

The platforms' values come first, with high confidence, and the model completes the rest. The review, "Review: n proposals", groups them by tab:

- A badge gives each proposal's confidence, **High confidence**, **Medium confidence** or **Low confidence**, and its tooltip the source.
- **Replaces your value** shows the current value the proposal would replace. **Check this** marks a value to verify.
- **Edit** changes a value before you accept it, and **Done** keeps the change. **Accept** and **Reject** decide one row.
- **Accept all** accepts the others, but skips the values that replace yours, those to check and those of low confidence, then says how many it accepted and skipped.
- "Unchanged (n)" lists the values the profile already holds. A platform that could not be read is named.

From the read profile, **Save accepted (n)** saves a new version, then the chat opens to continue the onboarding. With the form open, **Apply accepted (n)** fills it instead, on the first tab it changed, and nothing is saved before **Save**. When the draft proposes nothing, **Back to inputs** returns to the dialog's fields.

## Set the risk appetite and the case sync

**Risk and response** holds the money agents weigh, and where CTEM cases go. Click **Edit** to change it.

- In **Risk appetite and costs**, pick **Currency of the amounts** first: every amount of the card is in it. **Loaded hourly rate** feeds the ROI figures, and the card previews what one hour saved is worth in them. **Risk tolerance per scenario** ranks first the scenarios above it, and **Escalation threshold** flags them for approval.
- In **CTEM case sync**, pick the **Ticketing integration** and the **Ticketing project** where CTEM cases become tickets. Then set which cases get a ticket, the record type, the labels, the priority by severity and the status mapping. Without an integration and a project, cases stay in XTM One. A change applies to the next sync. The priority by severity maps the loop severity of a case, P1 to P3, to a priority of the project: by default P1 is Highest, P2 High and P3 Medium in Jira, and urgency 1, 2 and 3 in ServiceNow. Saving a priority the Jira project does not offer is refused, with the ones it allows; set Blocker for P1 when the project offers it. Through the API or an agent, a Jira sync can also fill the project's own fields per severity, such as its Severity field. It can assign each new ticket to one account too. **Save** refuses a field, a value or an account the project does not take. **Save** also reads the project with the integration's account: a project that does not exist or cannot be read, or a Jira project where that account cannot create issues, is refused on **Ticketing project**, which says what to fix. A credential that fails, or a ticketing system that cannot be reached, never blocks the save. After the save, Platform Health reads the project every hour, and opens **Ticketing project not usable** on its **XTM One** card when it no longer takes tickets: see [Read the health of each module](/xtm-one/administer/platform-health/#read-the-health-of-each-module). Each ticket links back to its case and its loop trace. See [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/).
- **Reference exchange rates** lists the rates agents use to convert an amount priced in another currency, such as an OpenCRQ figure in USD, into yours. Without a rate, the comparison is reported as unknown, never guessed. Its own **Edit** opens the rows, and **Add a rate** takes **From currency**, **To currency**, **Rate**, **As of** and **Source**.

## Fill the inventory

Assets, asset groups, software, primary assets and the exposure policy sit on :menu[CTEM > Inventory]. Every user with a CTEM right reads them, and an administrator edits each card with its own **Edit**. The imports and the syncs from OpenCTI, OpenAEV and OpenCRQ are on its **Sources** page. See [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).

## Set the prioritization policy

**Prioritization policy**, on the **Exposure policy** tab of :menu[CTEM > Inventory], holds the rules the CTEM funnel and its agents apply. Money thresholds stay in **Risk appetite and costs**, on **Risk and response**. Without a policy, findings rank as before, except code and dependency flaws and new vulnerabilities: the defaults of **Vulnerability severity minimum** and **Development dependencies** apply to them. Click the card's **Edit**, then **Use the recommended policy** to start from CVSS 7, EPSS 0.1, known exploited vulnerabilities always in, and these two defaults.

- **CVSS minimum**, from 0 to 10, and **EPSS minimum**, from 0 to 1. Empty: no threshold.
- **Minimum primary asset criticality** keeps only findings on assets linked to a primary asset at this level or above. **Any criticality** keeps them all.
- **Vulnerability severity minimum**, **High** by default, applies to the signal types **Code or dependency flaw before production** and **New vulnerability on a running version**. A flaw below it waits on the watchlist, whatever the criticality of its asset. The scope gate reads the severity the source gives, such as a Dependabot alert's, else the one its CVSS gives. A known exploited vulnerability passes it, and so does one whose EPSS reaches **EPSS minimum**. A flaw with no severity read, or one a test proved exploitable, passes it too. An OpenAEV finding below it on its own severity waits as well. **No severity minimum** turns it off.
- **Development dependencies** covers a flaw in a development or test dependency, as the source names its scope: a package the product does not ship. By default, **Watchlist unless known exploited or critical** holds such a flaw on the watchlist, unless it is in CISA KEV or critical. **Weighed as any dependency** applies the other rules to it.
- **Threat relevance minimum**, from 0 to 100, 50 by default: the relevance score from which a threat matters to your organization. The Threat Relevance Analyst scores a threat on six weighted factors: sector, region, software, primary assets, PIR and last activity. A sector or region with nothing to match, such as a vulnerability that targets no sector or country, is left out of the score. A threat below the minimum is not relevant, unless one of your PIRs flags it at or above that PIR's **Minimum score**. A vulnerability known exploited, in CISA KEV or in the wild, is relevant whatever its score once a running version is proven vulnerable. At scoping, the threat response orchestrator closes the case of a threat that is not relevant. When a fact not read yet, such as an installed version, could still lift the threat to the minimum, an evidence request on the case comes first. An emptied field goes back to 50.
- **Known exploited vulnerabilities always in**, on by default: a vulnerability in CISA KEV passes the thresholds whatever its scores. It passes the severity minimum and the development dependency rule too.
- **Hold signals with no score**, on by default, applies when a CVSS or EPSS minimum is set. The scope gate reads the score in the signal, then on the vulnerability in OpenCTI, then in OpenCRQ. When none holds it, the signal waits on the watchlist for validation. Off, the signal passes that minimum. Either way, its decision records that no score was read.
- **Internet exposure required**, off by default, keeps only findings on internet-facing assets. It drops the findings on user endpoints too.

**Accepted risks** lists what the organization accepts until a date, each with its **Decision owner** and **Expires on**. **Add an accepted risk** adds one. A risk shows **Expires soon** within 30 days of its date, then **Expired**.

## Point agents to your procedures

**Enterprise knowledge**, on the **Organization** tab, links the knowledge bases of your procedures, such as runbooks and patch policies. Click **Link a knowledge base**, pick it, and choose its **Kind**: **Standard operating procedure**, **Runbook**, **Patch policy**, **Reference** or **Other**.

Agents search them on demand, each within the knowledge bases its user can read. A knowledge base you cannot read shows **Not readable by you**.

## Choose what every agent receives

**Organization context in agents**, on the **Organization** tab, is the default of every agent and assignment. Click **Edit** to change it.

**Use organization context in every agent**, on by default, starts each agent with a summary of the profile: the name, sector, regions, size and risk appetite, then one line with the size of the inventory, its assets, software, asset groups and primary assets, and the functions that query it. The rows themselves are not preloaded, except in an assignment run of a fleet member, which starts from the whole profile, its primary assets and software included. An agent searches the inventory when it needs it, such as the assets that run a given software, and reads the rest of the profile with `get_organization_context`.

An agent's **Configuration** > **General**, and an assignment's parameters, set **Organization context** to Inherit, Always or Off. Inherit follows this card. Off also takes the reading tools away. See [Create an agent](/xtm-one/build/agents/).

## Let an agent maintain the profile

The built-in tool group **Organization Profile Editing** lets an agent change the profile, add or remove rows of the inventory, run imports, and list, create, run and update syncs. It also lists the past versions of the profile, and restores fields from one of them. Only an administrator binds it to an agent. Its tools are offered only on a turn that acts for an administrator. Each change is a new version authored by that administrator, with the agent and its basis kept.

The same group decides the proposals waiting for review. A proposal is a change nobody has applied yet: a batch of tracked organizations drafted with a model, or the fields the CTEM Assistant or Platform Health noted in a chat with an administrator, such as "add Salesforce to our software". Neither writes the profile itself. The agent lists the proposals, newest first, by state (pending, accepted or rejected), then accepts or rejects one as the administrator it acts for:

- It names the fields, or the organizations, it keeps. Naming none rejects the whole proposal, for example one already applied by hand.
- An accepted field is checked against the current version of the profile, so a save made since the proposal is never overwritten by a field it did not name. The result is a new version.
- A proposal already decided cannot be decided again.

Each decision writes an entry in :menu[Administration > Audit logs], "Organization proposal accepted by agent" or "rejected by agent", followed by the agent's name. For the drafts of tracked organizations, see [Track the organizations your company depends on](/xtm-one/administer/tracked-organizations/).

:::example[Grand Meridian Hotels drafts its profile]
Hélène Marchetti, CISO of Grand Meridian Hotels, wants every agent to estimate in euros and send the CTEM cases to the security team's Jira project.

- She clicks **Draft**. **Platform facts** lists OpenCTI and OpenAEV. In **Description**, she types that the group runs 38 hotels in France and Spain, then clicks **Draft**.
- The review proposes the sector and the regions with **High confidence**, from the platforms, and the size with **Medium confidence**, from her description. She clicks **Accept all**, then **Save accepted (3)**.
- On **Risk and response**, she clicks **Edit**, sets **Currency of the amounts** to EUR, **Loaded hourly rate** to 85 and **Risk tolerance per scenario** to 250,000, then picks the Jira integration and the SEC project in **CTEM case sync**. She clicks **Save**.
- In **Enterprise knowledge**, she links "Grand Meridian security policies" as a **Runbook**.
- On the **Exposure policy** tab of :menu[CTEM > Inventory], she clicks the card's **Edit**, then **Use the recommended policy**, and adds `CVE-2024-3094` on the legacy build server to **Accepted risks**, with Marc Dupuis as **Decision owner**, until the server is retired at the end of April.

On **Risk and response**, only **Escalation threshold** is still among the fields not filled. The risk quantifier now ranks first the scenarios above 250,000 euros a year, and the next sync sends the CTEM cases to SEC.
:::

## What's next

- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/)
- [Track the organizations your company depends on](/xtm-one/administer/tracked-organizations/)
- [Set up the platform in Settings](/xtm-one/administer/settings/)
- [Create an agent](/xtm-one/build/agents/)
