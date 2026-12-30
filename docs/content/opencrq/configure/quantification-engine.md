---
title: Set how OpenCRQ weighs threats, controls and assets
description: Choose which threat intelligence counts and how it ages, tune the simulation and the finding scores, and link supporting assets to primary assets with dependency rules, for a tenant.
sidebar_position: 2
doc_type: how-to
products:
  - opencrq
personas: [risk-manager, admin]
owner: docs-opencrq
last_reviewed: 2026-12-02
---

Every price and score OpenCRQ gives rests on a few assumptions: which threat intelligence is reliable enough to read, how fast an actor's weight fades when it goes quiet, how a threat with no dated activity ranks, how many worlds a price draws, how much stacked controls add to a finding's score, and what an asset that declares nothing counts as. **Settings > Engine** holds them for the whole tenant, with the dependency rules that link supporting assets to primary assets. This page explains each assumption, its default and what moves when you change it, then how to write a rule. Read [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/) first if the attack run is new to you.

## Before you start

- Your role has **Manage Security** in the tenant. Without it, **Engine** does not show under **Settings**, and its address leads back to the tenant's home: only those who hold the capability read and change these settings. See [Give people access with users, groups and roles](/opencrq/administer/users-and-roles/).
- The settings apply to every risk scope of the tenant. A change reprices every scenario it touches, so note the current values before you change one: the pages keep no history.

## Choose which threats count

**Threat Relevance** decides which intelligence about threat actors OpenCRQ reads and how much each actor weighs. OpenCRQ's internal model gives each threat a probability of leading to each attack outcome, from what its intelligence says of it: its description, motivations and goals, malware, techniques and reports. For each scenario, OpenCRQ admits the actors whose probability for the scenario's attack outcome is above 50 % and rests on enough evidence for its model, or comes from a judgment, which is its own evidence: a judgment of OpenCRQ's default threats or, for **Harvest Now, Decrypt Later** alone, the `harvest-now-decrypt-later` label an analyst puts on the threat or on a campaign attributed to it. **Harvest Now, Decrypt Later** also admits a state-sponsored actor whose **Espionage** probability is above 50 % on enough evidence and that uses a technique collecting data in bulk, such as network sniffing or adversary-in-the-middle. It weighs each actor more when it targets one of the risk scope's countries (×2.5), its sector (×4) or both (×10), then weighs the ATT&CK techniques of the scenario by the actors that use them. The confidence gate and the half-lives act on that mixture of attackers.

**Confidence gate.** Each relationship that OpenCTI streams, such as "Ember Tide targets the hospitality sector" or "Velvet Harbor uses Phishing", carries the confidence its producer gave it. OpenCRQ reads a relationship only when its confidence reaches the gate. A relationship whose producer states no confidence, such as every relationship of a MITRE ATT&CK bundle, counts as 60. A relationship below the gate is kept, not read: lowering the gate brings it back without importing anything again. The attack outcome probabilities of OpenCRQ's model do not depend on the gate.

| Level | Reads |
| --- | --- |
| **confirmed (100)** | Only relationships confirmed by their producer |
| **confirmed by other sources (80)** | Relationships at 80 or more |
| **probably true (60)** | Relationships at 60 or more. The default |
| **possibly true (40)** | Relationships at 40 or more |
| **doubtful (20)** | Relationships at 20 or more |
| **improbable (0)** | Every relationship |

A gate too high drops the targeting claims that do not reach it. The admitted actors stay the same, and the attack run still plays every technique they are known to use, whatever the gate. Their country and sector weights, the relationship dates that make them recent, and the technique weights the scenario's **TTP** tab shows come only from the relationships that pass. When none of the techniques that pass belongs to the scenario's attack outcome, the scenario has no attacker mixture left and cannot be priced. A gate above **probably true (60)** also drops every relationship that states no confidence. A gate too low lets weak claims shape your prices.

**Activity half-lives.** An actor weighs less as its last known activity ages: after one half-life, its weight is halved. OpenCRQ dates that activity from two kinds of anchor:

| Field | Anchored on | Default |
| --- | --- | --- |
| **Observed anchor half-life (days)** | The start or stop date reported for an activity | `180` |
| **Authored anchor half-life (days)** | Only the date the intelligence relationship was written | `365` |

An authored date says less about when the actor was active, so it decays more slowly. Each half-life is a whole number of days from 7 to 3,650, and the observed one cannot exceed the authored one.

**Threats Without a Dated Activity.** A scenario's **Relevant Threats** ranks the admitted actors by their relevance and their activity. An actor whose intelligence carries no observed activity date still needs an activity to rank on: **Assumed activity age (days)** scores it as if it had a single activity that many days old. The default is `365`, a whole number of days from 7 to 3,650. A lower value ranks undated threats higher, next to the recently active ones; a higher value pushes them down. The setting moves the ranking and the threat score it shows, not the attacker mixture a scenario is priced with. There, an actor with no observed activity date weighs from the date a relationship about it that passes the gate was written, on the **Authored anchor half-life (days)**. Only an actor nothing dates, neither observed nor written, counts one eighth of an actor active today, whatever the settings.

:::steps
1. Open :menu[Settings > Engine]. **Threat Relevance** opens first; **CRQ Indicators** and **Dependency Rules** are the other entries of the menu on the right.

   ::screenshot{id=opencrq-engine-threat-relevance alt="The Threat Relevance settings of the Grand Meridian Hotels tenant: the Confidence gate set to probably true (60), the observed and authored anchor half-lives at 180 and 365 days, and the start of the Threats Without a Dated Activity section."}

2. Choose the **Confidence gate**.
3. Set the **Observed anchor half-life (days)** and the **Authored anchor half-life (days)**.
4. Set the **Assumed activity age (days)** of **Threats Without a Dated Activity**. The field is required.
5. Click **Save changes**. OpenCRQ confirms with **Threat relevance settings updated successfully.**
:::

## Tune the simulation and the scores

**CRQ Indicators** holds the parameters of the simulation and of the finding scores. Each section of the page is one assumption:

| Section and field | What it changes | Default and values |
| --- | --- | --- |
| **Monte Carlo** > **Iterations** | How many worlds each price draws, each a draw of the uncertain inputs, with ten simulated years in each. The CRQ tab of a scenario shows the count as **Worlds drawn**. More worlds make the figures steadier and each run slower | `1000`; a whole number up to 2,000, above which OpenCRQ refuses the value |
| **Exposure Weights** > **Internet facing**, **Internal** | The multipliers the finding score applies by exposure, to how reachable a flaw is and how much an asset matters for each technique | `1` and `0.4`; any number above 0 |
| **Unknown exposure** > **Counts as** | The exposure of an asset that declares none: on its TTP tab, in the finding score, and in the simulation at initial access and along the paths. A harvest from outside the perimeter records the traffic of internet-facing assets only: an asset that carries the data and declares no exposure counts in it only at **Internet-facing** | **Internal**, or **Internet-facing** |
| **Control aggregation** > **Diminishing returns factor (γ)** | How stacked controls weigh in each finding score. The strongest counts fully, the second is discounted by γ, the third by γ², and so on. At `1` every control counts fully; at `0` only the strongest counts. The price itself credits every control on a technique at its full efficacy | `0.7`, from 0 to 1 |
| **Phishing simulations** > **People caught (%)**, **Campaign measured on** | The share of your people your last phishing simulation caught, which replaces the default rate for phishing at initial access | Empty: the engine reads 7 %, the share of recipients who enter credentials or enable a macro on a phishing email before any awareness training. Both fields are set together or cleared together with **Clear the declaration**; the date cannot be after today (UTC) |
| **Validity of a test result** > **Result stays valid for (days)** | When a control's test result stops counting as a validation of the control, and when a declared phishing simulation gives way to the default rate | Empty: a result counts however old it is |
| **Unknown criticality** > **Counts as** | The criticality of an asset that declares none, in the weight of the assets an attacker moves through and in the finding score. The finding score uses it only when the asset's links to primary assets derive no criticality either: a derived level takes its place | **Low**; **Medium**, **High** or **Very High** |

Two choices deserve a second look on a young estate:

- **Unknown exposure** and **Unknown criticality** decide how every undeclared asset counts. Leaving them at **Internal** and **Low** prices a half-documented estate as if it were mostly safe; counting unknown assets as **Internet-facing** is the cautious choice until your inventory says otherwise.
- **People caught (%)** is read as measured under the awareness training you declare today. When the training changes, run a new campaign and declare it again.

:::steps
1. Open :menu[Settings > Engine], then **CRQ Indicators** in the menu on the right.

   ::screenshot{id=opencrq-engine-crq-indicators alt="The CRQ Indicators settings at their defaults: 1000 iterations, exposure weights of 1 for internet-facing and 0.4 for internal assets, unknown exposure counted as Internal, and a diminishing returns factor of 0.7."}

2. Change the fields of the assumptions you revisit. To declare a phishing campaign, fill in both **People caught (%)** and **Campaign measured on**.
3. Click **Save changes**. OpenCRQ confirms with **CRQ indicator settings updated successfully.**
:::

:::example[Declare Grand Meridian's phishing campaign and age old test results]
After the multi-factor rollout of March 2026, Grand Meridian's security team ran a phishing simulation on the front desks of its French hotels. The risk manager declares it and decides that a control test older than a year no longer proves anything:

- **People caught (%)**: `4`.
- **Campaign measured on**: `2026-03-16`.
- **Result stays valid for (days)**: `365`.

Every other field keeps its default. Wherever an attack starts with phishing, the engine now reads 4 % of people caught under the awareness training declared today, in place of its default of 7 % before training, lowered by that same training. The declaration counts until 16 March 2027 included: from 17 March, the campaign has expired and the default applies again. A control whose last test is more than a year old counts on what its declaration claims, not on that test.
:::

## Link supporting assets to primary assets with rules

A dependency rule links supporting assets to a primary asset by what they are, so that an inventory your integrations sync stays linked without a person making each link. The attack run aims at the supporting assets linked to a scenario's primary assets, so an unlinked asset is never a target. **Dependency Rules**, in :menu[Settings > Engine], lists the rules of the tenant: their **Name**, **Conditions**, **Primary asset**, **Role**, the **Links** each one holds now and their **Status**, **Enabled** or **Disabled**. **Search rules...** finds a rule by its name or by its primary asset's name, and the **Status** filter keeps the enabled or the disabled ones.

A rule holds a **Primary asset**, shown with its risk scope, and the **Role** of the links it writes: one or more of the roles of a link made by hand, with the **Inherited criteria** they pass on. **Unknown** combines with no other role. The role counts in a **Harvest Now, Decrypt Later** scenario: only a link that **Transmits** or **Stores** the data makes a supporting asset a target of the harvest. The role also decides the criticality a link passes to the supporting asset: on each criterion, the primary asset's security need in full, one level lower, or nothing, as [Links and their roles](/opencrq/concepts/risk-scopes-and-assets/#links-and-their-roles) lists. A need rated **Not applicable** passes nothing. The asset's finding scores read its retained criticality, the highest of its declared one and the derived ones; the price does not read the derived level. The rule's **Conditions** decide which supporting assets it links. A supporting asset matches when it meets every condition set, and a rule needs at least one. The rule reads every supporting asset of the tenant, whatever its risk scope.

| Condition | A supporting asset matches when |
| --- | --- |
| **Category**, **Subcategory** | It has this category or this subcategory. The subcategories offered follow the category chosen |
| **Name or hostname** | Its name, or any host name a source reports for it, matches the pattern, whatever the case. With **Pattern kind** at **Wildcard (\* and ?)**, the default, the pattern matches the whole name: `*` stands for any run of characters and `?` for one character. With **Regular expression**, a POSIX regular expression matches any part of the name |
| **Tag** | It carries the tag, or a tag merged into it |
| **Reported by** | This integration reports it |

An enabled rule links the matching assets in the background as soon as you save it, then at each sync that changes what it reads. A link made or removed by hand always wins: no rule changes a pair a person linked, or links again a pair a person unlinked. See [Links a dependency rule makes](/opencrq/concepts/risk-scopes-and-assets/#links-a-dependency-rule-makes).

:::steps
1. Open :menu[Settings > Engine], then **Dependency Rules** in the menu on the right, and click **Create**.

   ::screenshot{id=opencrq-engine-dependency-rule-create alt="The Create a dependency rule panel: the rule Front-desk hosts read the booking platform links the hosts tagged front-desk to the Online booking platform of Grand Meridian France with the role Reads / renders, and its preview lists one supporting asset, Front-desk workstations."}

2. Enter a **Name**, unique in the tenant.
3. Choose the **Primary asset**, then click one or more roles under **Role**.
4. Set the **Conditions**. The **Preview** counts the supporting assets the rule links and lists the first 50. It also counts the matching assets it leaves alone because a person linked them by hand, or unlinked them. A matching asset whose markings your clearance does not cover is counted, not listed: the count says how many are "hidden by your clearance", and the rule links them all the same.
5. Leave **Enabled: links matching assets now and at every sync** on to write the links. Turned off, the rule is saved and links nothing.
6. Click **Create**. OpenCRQ confirms with **Rule created. Its links are written in the background.**
:::

To change a rule, click its row: **Edit the dependency rule** opens, and **Save** rewrites its links in the background. The row's menu also holds **Disable** or **Enable**, and **Delete**: deleting a rule removes the links it wrote, and the links a person made stay. Each pass that writes the links shows in :menu[Settings > Jobs] as a `dependency-rules-apply` run, with the links it added, rewrote and removed.

:::example[Link Grand Meridian's front-desk hosts to the booking platform]
The front-desk staff of Grand Meridian's hotels take bookings on the online booking platform, and the front-desk machines carry the tag `front-desk`. Rather than link each machine by hand, the risk manager writes one rule:

- **Name**: `Front-desk hosts read the booking platform`.
- **Primary asset**: **Online booking platform (Grand Meridian France)**.
- **Role**: **Reads / renders**.
- **Category**: **Host**, and **Tag**: `front-desk`.

The **Preview** reads "Links 1 supporting asset." and lists the front-desk workstations, linked by hand so far to the guest records only. Once the rule is created, the booking platform's **Business dependencies** show them, with the rule's name under **Linked by**. Every host tagged `front-desk` that a later sync brings in is linked at that sync, with no one to remember it.
:::

## What happens after you save

OpenCRQ keeps its figures current without a manual recompute: the background jobs that score findings, refresh the threat lists and price scenarios run again when the settings they read change. A new confidence gate also refreshes what the threats list reads of each threat, and the attackers weighed in each scenario. A scenario whose price the change does not move keeps its latest run: OpenCRQ stores no new one. Follow the runs in :menu[Settings > Jobs]; [Background processes](/reference/opencrq/processes/) lists what each job reads.

To see the effect on one scenario at once, open it and run its simulation: [Build and price a risk scenario](/opencrq/use/quantify/risk-scenarios/).

:::xtm-one[Change the settings with XTM One :ee[]]
You change every setting by hand in both editions. With the Enterprise Edition of XTM One, its agents read and update most settings of both pages, the threat relevance settings and the CRQ indicator settings, as the person who asks them: that person needs **Manage Security** in the tenant. Set **Assumed activity age (days)** and the phishing declaration (**People caught (%)**, **Campaign measured on**) on these pages. Ask Ariane, the assistant, needs the Enterprise Edition; an XTM One administrator can make the update tools wait for your approval before they run. See [XTM One in OpenCRQ](/xtm-one/use/in-opencrq/).
:::

## What's next

- [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/), for where each assumption enters the attack run.
- [Explore the ATT&CK, CVE and CWE catalogues](/opencrq/configure/attack-and-vulnerability-catalogues/), to see the techniques the threats are weighed on.
- [Read the risk catalogues and manage asset tags](/opencrq/configure/risk-taxonomies/).
- [Background processes](/reference/opencrq/processes/), for the jobs that apply a change.
- [Risk scopes, primary assets and supporting assets](/opencrq/concepts/risk-scopes-and-assets/#links-a-dependency-rule-makes), for how the links a rule makes count, and when a person's link wins.
- [Build the attack surface from your assets](/opencrq/use/attack-surface/assets/), to see the links of each asset.
