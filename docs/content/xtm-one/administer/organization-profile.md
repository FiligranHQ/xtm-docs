---
title: Set up the organization profile agents read
description: Fill the organization profile XTM One agents read, set the risk appetite and the prioritization policy, accept a risk until a date, choose what agents receive, and let an agent update the profile.
doc_type: how-to
products: [xtm-one]
personas: [admin]
owner: docs-xtm-one
last_reviewed: 2026-12-30
---

Agents rank, scope and estimate with what they know of your organization: its sector and regions, its primary assets, its software, its risk appetite and costs. They read it in the organization profile. Who you are sits in :menu[Administration > Settings > Organization]. What you can lose sits on the **Validation & Risk** tab of the cases configuration, behind the **Configuration** button of :menu[CTEM > Cases]. What you run sits on :menu[CTEM > Inventory]. This page fills the profile by hand, sets the risk appetite and the prioritization policy, chooses how much of the profile every agent receives, and lets an agent update it. The risks you accept are not part of the profile: they have their own page, **Accepted risks**, beside **Configuration** on :menu[CTEM > Cases].

::screenshot{id=xtm-one-administer-organization-profile alt="The organization profile of Grand Meridian Hotels on Settings > Organization: the line that says every field of this page is filled and links to the fields not filled on Cases > Configuration > Validation & Risk, then the Identity card with its Edit."}

## Before you start

- Your account is an administrator. Only administrators open Settings, and only they change the profile.
- The cases configuration and the inventory are read by every user whose role carries a CTEM capability, and edited by administrators only. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- The profile is optional. XTM One creates your organization when it starts without one, so CTEM records the signals, findings and cases of your integrations before anyone fills the profile.
- The profile is shared context, never private to a team: every signed-in user of XTM One can read it, and agents read it as [Choose what every agent receives](#choose-what-every-agent-receives) describes.

## What the profile holds

Each card is one part of what agents read.

| Where | Card | What agents learn from it |
| --- | --- | --- |
| :menu[Administration > Settings > Organization] | **Identity** | The name, size, sector, sub-sector and regions of operation |
| :menu[Administration > Settings > Organization] | **Enterprise knowledge** | Your procedures, which agents search on demand |
| :menu[Administration > Settings > Organization] | **Organization context in agents** | Not read by agents: how much of the profile every agent receives |
| **Validation & Risk**, in the cases **Configuration** | **Risk appetite and costs** | The currency, the hourly rate and the money thresholds |
| **Validation & Risk**, in the cases **Configuration** | **Reference exchange rates** | The rates that convert an amount priced in another currency |
| **Exposure policy**, in the cases **Configuration** | **Prioritization policy** and the other cards of the tab | The rules the CTEM funnel applies |
| :menu[CTEM > Inventory] | The **Assets**, **Asset groups**, **Software** and **Business** tabs | What runs where, the software, the primary assets, the shipped products and the tracked organizations |

The settings page is at `/settings/organization`. The addresses of its former tabs, such as `/settings/organization/profile/technology`, open it. The former address of the risk tab, `/settings/organization/profile/risk`, opens **Validation & Risk** for every user who reads the cases. Add `?card=` and a card's key to an address to open the page on that card. A link to the former accepted risks card, `?card=accepted_risks`, opens the **Accepted risks** page instead.

Agents read some fields of the profile as a contract: the organization name, sector, regions and size, the primary assets, the software, the PIRs, the two money thresholds, the hourly rate and the currency. Settings reports the fields of **Identity**, and **Validation & Risk** those of **Risk appetite and costs**. **Escalation threshold** is never reported: left empty, it is a choice, not a gap. The software sits in the inventory: neither page nor any agent reports it as not filled. While fields are not filled, a line at the top of each page counts those of the page, or reads "Every field of this page is filled." when the missing ones sit elsewhere. It also links to those of the other page, such as "3 more on Cases > Configuration > Validation & Risk". Each page lists its own above its cards, under "Fields not filled, reported by every agent that needs them:". Click one to open the form on that field. Agents cite the fields they used and name the ones not filled; they never guess them.

On the settings page, the **Edit** in the header of the **Identity** card opens its form. On **Validation & Risk**, the **Edit** of **Risk appetite and costs** opens its form. **Save** at the bottom saves it, and XTM One confirms with "Organization profile saved". Reloading or closing the browser tab with an edit not saved asks you first. Moving to another page of XTM One does not: save or cancel before you leave. **Enterprise knowledge**, **Organization context in agents** and **Reference exchange rates** have their own **Edit**, and save on their own. On the settings page, while **Enterprise knowledge** is open, the **Edit** of **Identity** waits: "Save or cancel the edit first." The other two do not hold the form back: save or cancel them before you open it.

Each save updates the profile in place. A save that changes a field is recorded in :menu[Administration > Audit logs]. A save made by someone else, or by another card of the same page, after you opened the form is never overwritten: your **Save** is refused, "The organization profile was not saved", and nothing is saved. Cancel, then edit again from the current profile.

## Set the risk appetite and costs

The money agents weigh sits on the **Validation & Risk** tab of the cases configuration. A user who is not an administrator reads it without **Edit**.

:::steps
1. Open :menu[CTEM > Cases], click **Configuration**, then the **Validation & Risk** tab.
2. Click **Edit** on the **Risk appetite and costs** card.
3. Pick **Currency of the amounts** first: every amount of the card is in it.
4. Fill **Loaded hourly rate** and **Risk tolerance per scenario**, and **Escalation threshold** if remediations above an amount must wait for a person. Click **Save**.
:::

::screenshot{id=xtm-one-administer-organization-validation-risk alt="The Validation & Risk tab of CTEM > Cases > Configuration for Grand Meridian Hotels: the fields of the profile not filled, among them Risk tolerance per scenario, then the Risk appetite and costs card with its Edit and its Escalation threshold left empty."}

- **Loaded hourly rate** feeds the ROI figures, and the card previews what one hour saved is worth in them.
- **Risk tolerance per scenario** is the annual loss your organization accepts on one scenario: agents receive it in the profile summary and read it with `get_organization`.
- **Escalation threshold** is optional. Above it, the risk quantifier flags the scenario for approval. A CTEM remediation whose expected loss is above it, or unknown, waits for a person, unless its option is a pre-approved runbook. Left empty, nothing is flagged and the expected loss holds no remediation back: it is decided by policy. A fix that reaches beyond its case, or that the fleet's level holds, still waits. So does one that archives, decommissions or deletes an asset, or that carries preconditions, at any level but **Full autonomous**. See [Choose what waits for a person](/xtm-one/build/fleets/#choose-what-waits-for-a-person).
- **Reference exchange rates** lists the rates agents use to convert an amount priced in another currency, such as an OpenCRQ figure in USD, into yours. Without a rate, the comparison is reported as unknown, never guessed. Its own **Edit** opens the rows, and **Add a rate** takes **From currency**, **To currency**, **Rate**, **As of** and **Source**.

The tab opens with **Validation sample groups**, the OpenAEV asset groups a broad case is validated on. The accepted risks are no longer on it: see [Accept a risk until a date](#accept-a-risk-until-a-date). Where CTEM cases become tickets is set on the **Response** tab, in **Tickets behaviors**: see [Choose where tickets open](/xtm-one/use/ctem-cases-configuration/#choose-where-tickets-open).

## Fill the inventory

Assets, asset groups, software and primary assets sit on :menu[CTEM > Inventory]. Every user whose role carries a CTEM capability reads them, and an administrator edits each card with its own **Edit**. An asset names three people, and only one routes its cases. The **CTEM owner**, a platform user or team, receives the cases on the asset. The **Asset owner**, accountable for the asset, and the **Device user**, the person an endpoint manager or an endpoint detection and response (EDR) tool reports on the device, are for information. A primary asset you rename on the **Business** tab keeps the assets and groups linked to it; one you remove loses its links. The imports and the syncs from OpenCTI, OpenAEV and OpenCRQ are on the inventory's own **Configuration** page, behind the **Configuration** button of :menu[CTEM > Inventory]. Its **Stale and removed assets** card is part of the profile too, saved like the other cards. **Stale after (days)**, 30 by default, marks an asset no source has seen for that long as stale. With **Remove the assets no source sees any more** on, the default, the asset leaves the inventory after **Removed after (days)**, 90 by default, which must be longer than the stale age. An asset a person added, or one its source has not looked for since, stays. See [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).

## Set the prioritization policy

**Prioritization policy**, on the **Exposure policy** tab of the cases configuration, holds the rules the CTEM funnel and its agents apply. Open :menu[CTEM > Cases] and click **Configuration**: **Exposure policy** is the first tab. The former address `/ctem/inventory/exposure` opens it too. Money thresholds stay in **Risk appetite and costs**, on **Validation & Risk**, and the accepted risks on their own page. Without a policy, the defaults still apply. A finding passes the criticality when its asset, or a primary asset it supports, is High or above. **Vulnerability severity minimum**, High, holds on the watchlist the code and dependency flaws, new vulnerabilities and OpenAEV findings below it. **Development dependencies** holds the flaws of development dependencies there, and **Threat relevance minimum** is 50. Click the card's **Edit**, then **Use the recommended policy** to start from CVSS 7, EPSS 0.1 and known exploited vulnerabilities always in. The criticality, the severity minimum and development dependencies take their defaults. The button shows only while these fields keep their defaults: **CVSS minimum**, **EPSS minimum**, the three criticality fields, **Known exploited vulnerabilities always in** and **Internet exposure required**.

- **CVSS minimum**, from 0 to 10, and **EPSS minimum**, from 0 to 1. Empty: no threshold.
- **Vulnerability severity minimum**, **High** by default, applies to the signal types **Code or dependency flaw before production** and **New vulnerability on a running version**. A flaw below it waits on the watchlist, whatever the criticality of its asset. The scope gate reads the severity the source gives, such as a Dependabot alert's, else the one its CVSS gives. While **Known exploited vulnerabilities always in** is on, a known exploited vulnerability passes it, and so does one whose EPSS reaches **EPSS minimum**. A flaw with no severity read, or one a test proved exploitable, passes it too. An OpenAEV finding below it on its own severity waits as well. **No severity minimum** turns it off.
- **Development dependencies** covers a flaw in a development or test dependency, as the source names its scope: a package the product does not ship. By default, **Watchlist unless known exploited or critical** holds such a flaw on the watchlist, unless it is in CISA KEV or critical. **Weighed as any dependency** applies the other rules to it.
- **Threat relevance minimum**, from 0 to 100, 50 by default: the relevance score from which a threat matters to your organization. The Threat Relevance Analyst scores a threat on six weighted factors: sector, region, software, primary assets, PIR and last activity. A sector or region with nothing to match, such as a vulnerability that targets no sector or country, is left out of the score. A threat below the minimum is not relevant, unless one of your PIRs flags it at or above that PIR's **Minimum score**. A vulnerability known exploited, in CISA KEV or in the wild, is relevant whatever its score once a running version is proven vulnerable. At scoping, the threat response orchestrator closes the case of a threat that is not relevant. When a fact not read yet, such as an installed version, could still lift the threat to the minimum, an evidence request on the case comes first. Until that fact is read, XTM One refuses an agent's close as not relevant. It refuses it too while the newest scoping verdict of the case is proven affected. A person can still close the case, and a person's answer to one of its decisions lifts the refusal. An emptied field goes back to 50.
- **Minimum asset criticality**, **High** by default, is the level an asset must reach on its own. The scope gate reads the criticality typed or declared on the asset, else the one its asset groups give. A level derived from the primary assets it supports counts on their side.
- **Minimum primary asset criticality** is the level a primary asset must reach for the assets that support it. **Any criticality**, the default, sets no minimum of its own: a primary asset is then held to **Minimum asset criticality**.
- **How the two combine** says what counts when the asset and its primary asset differ. **Either one is enough**, the default, lets a finding pass when the asset or its primary asset reaches its minimum. With **The asset's own level first**, the asset's level decides alone, and the primary asset decides only when that level is unknown. **Both are required** needs one asset that reaches its minimum and supports a primary asset at its own. A critical asset that supports a low primary asset passes with the first two, not with the third.
- **Known exploited vulnerabilities always in**, on by default: a vulnerability in CISA KEV passes the thresholds whatever its scores. For a code or dependency flaw and a new vulnerability, it passes the severity minimum and the development dependency rule too. An OpenAEV finding below the minimum on its own severity still waits.
- **Hold signals with no score**, on by default, applies when a CVSS or EPSS minimum is set. The scope gate reads the score in the signal, then on the vulnerability in OpenCTI, then in OpenCRQ. When OpenCTI and OpenCRQ have answered, or are not connected, and a score is still missing, XTM One reads public data. The CISA KEV catalog says whether the vulnerability is known exploited, and FIRST gives its EPSS. Public data never gives a CVSS. With no CVSS read, the severity the source gives is weighed against the CVSS band of the minimum. A High severity meets a CVSS minimum of 7, and a Medium one waits on the watchlist. The switch decides when no EPSS is read, when neither a CVSS nor a severity is read, or when a connected module did not answer. On, the signal waits on the watchlist for validation. Its scores are read again once 24 hours have passed since the last read: one found since, such as a score OpenCTI added later, is weighed on the current policy. Off, the signal passes that minimum. Either way, its decision records that no score was read.
- **Internet exposure required**, off by default, keeps only findings on internet-facing assets. It drops the findings on user endpoints too.

With no primary asset in the profile, the asset minimum decides alone. With **Any criticality** as primary asset minimum, **Both are required** checks the asset alone. **Resulting criticality rule**, on the card, says the rule the three criticality fields make in one sentence. A save that changes one of them decides again every signal on the watchlist for its criticality. "Organization profile saved" then says how many, such as "12 signals on the watchlist will be checked again. Cases open a few at a time." See [The gate decides each signal by rules, in order](/workflows/ctem-exposure-gate/#the-gate-decides-each-signal-by-rules-in-order).

A leaked account reaches no asset by itself. An account on one of your **Owned domains** counts as High by default, held to **Minimum asset criticality**. When it reaches that minimum, it passes whatever **How the two combine** says. An account on another domain adds nothing.

## Accept a risk until a date

The accepted risks are not part of the profile. They sit on their own page: open :menu[CTEM > Cases], then click **Accepted risks**, beside **Configuration**. It lists the risks accepted on a case and the risks added directly, each with what it **Covers**, its **End date** and its **Status**. Until its end date, a risk holds back the signals it covers: they open no case. On that day, its case reopens as **New**, or resolves when everything it covers is proven fixed, and those signals are judged again.

Every user whose role carries a CTEM capability reads the page. Only an administrator adds a risk that comes from no case:

:::steps
1. On the **Accepted risks** page, click **Add an accepted risk**.
2. Fill **Name**, then **Flaws, products or findings**: a CVE identifier, or a name exactly as your sources write it. Press Enter after each.
3. Name the **Devices, assets or groups** it covers, or turn on **Everywhere**.
4. Write the **Reason**, and pick the **Owner**, a person or a team.
5. Pick the **End date**, or turn on **No end date**: the risk then lasts until a person ends it.
6. Read **What this does**, then click **Accept risk**.
:::

A product accepted by its name covers its future flaws too, and **Everywhere** covers the devices found later, until the end date. **What this does** counts the current signals concerned and the open cases that hold them: those cases stay open, and the risk applies to what arrives from now on. An open upgrade case often works several flaws of one update. The signals of that case the risk covers leave it and wait on the watchlist until the risk ends. The case goes on with the others, and its **History** notes each signal that left. A case the risk covers whole stays as it is: closing it is the decision of its own card. The same happens when what an active risk covers changes.

**Ending soon** keeps the active risks that end within 14 days. Select risks to **Change the end date** or **End now**, and write **Why this change**, kept in their history. A risk accepted on a case is changed by whoever may decide on that case. A risk added directly, or one that covers everywhere, is changed by an administrator only. Nothing is deleted: an ended risk stays readable. See [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/).

Accepted risks still stored in the prioritization policy move to the page by themselves, with their subject, owner, reason and end date. On the page, the **How it was accepted** filter names them **Former exposure policy**.

## Point agents to your procedures

**Enterprise knowledge**, on :menu[Administration > Settings > Organization], links the knowledge bases of your procedures, such as runbooks and patch policies. Click **Link a knowledge base**, pick it, and choose its **Kind**: **Standard operating procedure**, **Runbook**, **Patch policy**, **Reference** or **Other**.

Agents search them on demand, each within the knowledge bases its user can read. A knowledge base you cannot read shows **Not readable by you**.

## Choose what every agent receives :ee[]

In the Community Edition, no agent runs to read the profile. The inventory, the scope gate and the cases use your prioritization policy all the same. **Organization context in agents**, on :menu[Administration > Settings > Organization], is the default of every agent and assignment. Click its **Edit** to change it.

**Use organization context in every agent**, on by default, starts each agent with a summary of the profile: the name, sector, regions and size, the risk appetite, the currency and the reference rates, then the index of the categories it reads with `get_organization` and the fields not filled. The rows themselves are not preloaded, except in an assignment run of a fleet member, which starts from the profile's fields, its primary assets included. Its assets, asset groups, prioritization policy and enterprise knowledge are only counted there: the enterprise knowledge is read with `get_organization`, the assets with `search_assets`, the asset groups with `list_asset_groups` and the policy with `get_ctem_cases_settings`.

An agent reads the rest of the profile with `get_organization`: the primary assets, the shipped products, the PIRs, the enterprise knowledge and the tracked organizations. The inventory and the CTEM settings are read with their own tools, such as `search_assets` and `search_software` of **Inventory and findings**, and `get_ctem_cases_settings`.

The inventory is not part of the organization context. Every agent bound to the built-in tool group **Inventory and findings** starts each chat and run with one line: the size of the inventory and the functions that query it. That line follows the tool group, whatever the agent's **Organization context**: Off does not remove it, and this card does not add it.

An agent's **Configuration** > **General**, and an assignment's parameters, set **Organization context** to Inherit, Always or Off. Inherit follows this card. Off also takes `get_organization` away. See [Create an agent](/xtm-one/build/agents/).

## Let an agent maintain the profile :ee[]

An administrator edits the profile by hand in every edition. With the Enterprise Edition, every agent whose **Organization context** is not Off can update the profile with `update_organization`, even when it does not receive the summary, but only for an administrator. The tool checks, at each call, that the person the turn acts for is an administrator; for anyone else, each call is refused: "Refused: only an administrator can change the organization profile."

- It changes the fields of your own profile, or of a [tracked organization](/xtm-one/administer/tracked-organizations/). A CTEM setting, such as the prioritization policy, is refused with the name of the tool that changes it.
- It sets the two ages of the **Stale and removed assets** card too, `attack_surface.stale_after_days` and `asset_retention`. A removal age that is not longer than the stale age is refused, and nothing is saved.
- A primary asset it renames keeps its linked assets and groups when the call names the former name. Without it, only a call that changes one name and nothing else of that asset reads as a rename. Otherwise the former asset is removed, with its links, and a new one is added.
- It can name the revision of the profile it read. When someone saved the profile since, the call is refused and nothing is saved: the agent reads the profile again first. A call without a revision applies its changes to the current profile.
- Its answer names the organization, the new revision and the fields it changed: "The audit log records the change." Each change is recorded in :menu[Administration > Audit logs].

The rows of the inventory, its imports and its syncs are written by the tools of **Inventory and findings**. Any agent can be bound to that group to query the inventory and the findings. Its row writes and imports are previewed first. A sync is created or changed at once, and a run is queued at once unless the agent asks for a preview. Every write is refused unless the person the turn acts for is an administrator. See [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).

:::example[Grand Meridian Hotels sets its risk appetite]
Hélène Marchetti, CISO of Grand Meridian Hotels, wants every agent to estimate in euros, and to leave aside a flaw the group already decided to live with.

- On :menu[Administration > Settings > Organization], she clicks the **Edit** of the **Identity** card, sets **Sector** to Hospitality, picks France and Spain in **Regions of operation**, and clicks **Save**.
- In **Enterprise knowledge**, she links "Grand Meridian security policies" as a **Runbook**.
- In :menu[CTEM > Cases], she clicks **Configuration**, then **Validation & Risk**. She clicks **Edit** on **Risk appetite and costs**, sets **Currency of the amounts** to EUR, **Loaded hourly rate** to 85 and **Risk tolerance per scenario** to 250,000, then clicks **Save**.
- On **Exposure policy**, she clicks the **Edit** of **Prioritization policy**, then **Use the recommended policy**.
- Back on :menu[CTEM > Cases], she clicks **Accepted risks**, then **Add an accepted risk**. She names it "CVE-2024-3094 on the legacy build server", enters `CVE-2024-3094` and the legacy build server, and writes the **Reason**: "The server is retired at the end of April." She picks Marc Dupuis as **Owner**, April 30 as **End date**, and clicks **Accept risk**.

On **Validation & Risk**, no field of **Risk appetite and costs** is reported as not filled: she leaves **Escalation threshold** empty, and remediations are decided by policy. The risk quantifier reads 250,000 euros a year as the risk tolerance per scenario of the profile. Until the end of April, the flaw of the legacy build server opens no case.
:::

## What's next

- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/)
- [Track the organizations your company depends on](/xtm-one/administer/tracked-organizations/)
- [Set up the platform in Settings](/xtm-one/administer/settings/)
- [Create an agent](/xtm-one/build/agents/)
