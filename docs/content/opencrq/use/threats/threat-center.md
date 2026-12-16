---
title: Follow the threats that target your scopes
description: Read the threat actors, intrusion sets and campaigns OpenCTI streams to OpenCRQ, see which ones weigh on a risk scenario and why, and follow their activity as it moves the price.
sidebar_position: 1
doc_type: how-to
products: [opencrq, opencti]
personas: [risk-manager, cti-analyst]
owner: docs-opencrq
last_reviewed: 2026-11-30
---

OpenCRQ prices a risk scenario against the attackers that pursue it. It does not ask you to name them: it reads the threats your OpenCTI instance streams, keeps the ones its model judges likely to lead to the scenario's outcome, weighs more the ones that target your sector or one of your countries, and weighs each by how recently it was seen acting. The **Threats** screen, the threat center, lists them. This page reads it, explains how a threat gets into a scenario and what it changes there, and shows how a threat's return moves the price. For the model behind the price, read [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/).

## Before you start

- You are a member of the tenant: every member reads the threats, those [they are cleared for](#which-threats-you-see).
- OpenCTI is connected with a Live Stream. When the deployment of OpenCRQ carries OpenCTI's URL and token for your tenant, OpenCRQ creates the stream `OpenCRQ threat feed` in OpenCTI and binds it, at start or within minutes of OpenCTI answering; otherwise an administrator with **Manage Security** chooses the stream. See [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/). Until then, the threats of **OpenCRQ Default Threats**, groups and campaigns derived from MITRE ATT&CK, can stand in. A new tenant starts with them switched off: someone with **Manage Security** clicks **Enable** in the **Threats** step of **Get started**, unless the deployment turns them off for every tenant.
- The risk scopes have a **Sector** and **Countries**: they are what a threat is matched on. A scope can name several countries, and a threat that targets any one of them matches it. See [Risk scopes, primary assets and supporting assets](/opencrq/concepts/risk-scopes-and-assets/).

## What OpenCTI brings

OpenCRQ keeps three kinds of STIX objects as threats: **Threat actor**, **Intrusion set** and **Campaign**. For each one it keeps what pricing needs:

- the countries and sectors it targets, each claim with its confidence;
- the ATT&CK techniques it uses, and the CVEs it targets;
- the threats it is attributed to, such as a campaign attributed to an intrusion set;
- its first and last seen dates, motivations, goals, resource level, sophistication and labels.

You cannot create or edit a threat in OpenCRQ: correct it in OpenCTI, and the stream brings the change. Besides the stream, **Analyze new bundle** imports a STIX bundle file, named `.json` in any case: OpenCRQ uploads no other file, and reads "Only .json STIX bundles can be uploaded." See [Analyze a STIX bundle](/opencrq/use/get-started/threats/#analyze-a-stix-bundle). A threat imported this way, and only that one, can be deleted. The **Source** of a threat says which way it came: **OpenCTI**, **OpenCRQ Default Threats** or **STIX import**.

## Which threats you see

Two members of the same tenant can see different lists. A threat streamed from OpenCTI shows only to the members OpenCTI lets read it:

- each of its markings, such as **TLP:AMBER**, is among the markings you hold in OpenCTI;
- when it is restricted to authorized members in OpenCTI, you are one of them;
- otherwise, when your OpenCTI instance has a platform organization you do not belong to, it is shared with one of your organizations. A user with **Bypass all capabilities** in OpenCTI is never held back by sharing or members.

Whose rights in OpenCTI count is the choice of the OpenCTI connector's **Threat visibility**. By default, OpenCRQ asks OpenCTI as you, with a token XTM One gives it for you, and OpenCTI recognizes you by your email address. When an administrator chose **As the service account**, every member reads what the connector reads. Either way, OpenCRQ asks OpenCTI again once its answer is a minute old, and a right changed there applies from the page after that refresh. Back after less than 6 hours away, your first page still reads with the rights of your last visit. See [Choose whose OpenCTI rights decide which threats members read](/opencrq/use/sources/opencti/#choose-whose-opencti-rights-decide-which-threats-members-read). When OpenCTI does not answer, or the deployment no longer connects the tenant to OpenCTI, you see only the threats with no marking and no restriction, and the screens say why: see [Read why some threats are hidden](#read-why-some-threats-are-hidden). The reports follow the same rule: a report you cannot read in OpenCTI does not tell you which threats it cites.

A threat imported from a STIX bundle or from **OpenCRQ Default Threats** follows the clearance of your groups in OpenCRQ instead, on the markings the tenant defines: a marking the tenant does not define holds no one back. See [Give people access with users, groups and roles](/opencrq/administer/users-and-roles/).

The prices are the same for everyone: OpenCRQ weighs every threat it mirrors, including those some members cannot see.

### Read why some threats are hidden

A screen that lists threats warns you when OpenCRQ could not learn what you may read in OpenCTI and the tenant holds threats from the stream that you miss for that reason. The notice heads the threat center, a scenario's **Relevant Threats** and its most active threats, the threats of an attack outcome, the attack section of a finding, a CVE's page and the **Threats** step of **Get started**. A figure that counts threats, on the dashboard, on a CVE's page and on a supplier's **Compromise signal** and **Threats that target it** cards, carries a warning sign beside it instead: hover it for the same notice. The notice names the cause:

| Notice | Why | What to do |
| --- | --- | --- |
| **Some threats are hidden until OpenCTI is linked.** | OpenCTI is not registered with the platform's XTM One, so OpenCRQ cannot tell what you may see there | Ask an administrator to register OpenCTI with XTM One, or to show every member what the connector reads |
| **Some threats are hidden because you have no OpenCTI account.** | OpenCTI did not recognize you, most likely because no account there has your email address | Ask an OpenCTI administrator for an account with the same email address |
| **Some threats are hidden for now.** | OpenCTI or XTM One did not answer or, when every member reads what the connector reads, OpenCRQ could not read OpenCTI with the connector's access | Wait: the threats come back once OpenCTI answers. If it lasts, tell an administrator |
| **Some threats are hidden because OpenCTI is no longer connected.** | The tenant still holds threats its OpenCTI connection brought, but the deployment no longer carries OpenCTI's URL and token, so there is no OpenCTI to ask | Ask an administrator to connect OpenCTI again: see [Give OpenCRQ the URL and the token](/opencrq/use/sources/opencti/#give-opencrq-the-url-and-the-token) |

A threat you open from a link while you cannot read it shows **This threat is hidden from you**, with the same reason. When OpenCTI answered and does not let you read it, the page says **OpenCTI does not let you read this threat.**, or **You cannot read this threat.** when every member reads what the connector reads. **See all threats** goes back to the list.

## Read the threat center

Three figures head the list, for every threat you can read whatever the filters: **Active threats**, the threats seen in the last 90 days out of all of them; **Strong match with your outcomes**, the threats at 60% or more on one of your attack outcomes; and **Targeted CVEs**, the CVEs the threats target in claims at or above the **Confidence gate**, with how many of them are findings on your estate. The three figures, and the notice of hidden threats above them, fold away once you scroll the rows of a list longer than the page, to leave it the whole height. They come back when, at the first row, you keep scrolling up, or press the Up arrow, Page Up or Home key once more.

While the OpenCTI stream replays its history, the header of the threat center reads **Initial import from the OpenCTI Live Stream**, with how many objects the connector holds so far, including those you cannot read. It leaves once the stream reaches its live tail: see [What comes in, and when](/opencrq/use/sources/opencti/#what-comes-in-and-when).

:::steps
1. Go to :menu[Threats > Threats]. Each line is a threat, with its **Type**, its **Top outcome**, its **Observed activity**, the number of **CVE** and **TTP** it carries and its **Source**. When OpenCTI or OpenAEV is connected to the tenant and holds the same threat, its mark shows beside the threat's name. Hover it to see the threat's type and name in that module; click it to open the threat there, in a new tab.

   ::screenshot{id=opencrq-threat-center alt="The threat center of Grand Meridian Hotels, 2 Active threats out of 9: Ember Tide matches Ransomware at 99% and its campaign Operation Low Season at 71%, both Active and last observed on Apr 8, 2026, and Velvet Harbor matches Data Breach & Resale at 71%, Dormant since its last activity on Jan 9, 2026."}

2. Read the **Top outcome**: the attack outcome the threat most likely leads to, with that probability. A model OpenCRQ ships gives each threat a probability for each attack outcome, from what its sources say of it: its description and the reports about it, its declared motivations and goals, its labels, its malware and its techniques. Only an outcome above 50% is named. For a threat of **OpenCRQ Default Threats**, the dataset OpenCRQ publishes can give judged probabilities instead. They replace the model's on the outcomes they cover, and the model fills the others. When the judgment covers every outcome, the threat's **Attack outcomes** card says "Judged by OpenCRQ on" and the date of the judgment. On **Harvest Now, Decrypt Later**, an analyst's label in OpenCTI can set the probability too: see [How a threat gets into a scenario](#how-a-threat-gets-into-a-scenario). Choose an outcome in **Filter by outcome** to list only the threats above 50% on that outcome: the column becomes **Probability**.
3. Read the **Observed activity**:
   - **Active**: last observed less than 90 days ago, with the date beside it. The chip is red under 14 days.
   - **Dormant**: longer ago.
   - **Not dated**: no source gives a date of activity.

   Only observed dates count: the start and stop times of the threat's relationships whose confidence is at or above the **Confidence gate** (a relationship that states none counts as 60), its last seen date (its first seen date when it has none), and those of the threats attributed to it, such as a campaign attributed to an intrusion set. Such a date climbs through attributions stated at or above the **Confidence gate**, up to three levels, and not from a campaign attributed to more than three threats. The date a report was written does not make a threat active. An observed date a source places after today counts as today.
4. Select a threat. Its header gives its type, its MITRE ATT&CK group ID when it has one, its last observed activity, the outcome it best matches (**Best match** reads **None** when no outcome scores above 0%, or when OpenCRQ has not enough data on the threat to assess its attack outcomes), how many of your countries and sectors it targets, and its **Resource level**. Its buttons:
   - The XTM One emblem, first. In colour, OpenCTI or OpenAEV holds the threat: for a threat from the stream, OpenCTI always does. Greyed, neither does. Click it to open **Across the XTM Platform**, with a section for OpenCTI and one for OpenAEV. A section reads **Found**, with the threat's type, name and facts there and **Open in OpenCTI** (or OpenAEV) to open it in a new tab; **Not found**, with how the threat gets there, by its STIX id; **Unavailable**; **No access**; or, for a person with **Manage Security** only, **Not connected**, with a button to connect the module. See [Open the same object in OpenCTI](/opencrq/use/sources/opencti/#open-the-same-object-in-opencti).
   - **Quantify risk**, when OpenCRQ has enough data on the threat to assess its attack outcomes: it opens the [risk scenario wizard](/opencrq/use/quantify/risk-scenarios/) with the outcome it best matches chosen, even one at 50% or below.
   - A menu, for a threat imported from a STIX bundle, to delete it.

   The modules answer with your own rights: a module that holds the threat but does not let you read it reads **Not found**.

   The threat's **Overview** shows its **Description**, the countries and sectors of yours it targets under **This concerns you**, its **Attack outcomes**, each with its **Probability**, **Weighs on** when it is above 50%, and **Analyst label** when the OpenCTI label `harvest-now-decrypt-later` set it, its **Profile**, with its **Declared intent**, and its **Attributions**, as a list or a graph. **Locations & Sectors** maps the **Targeted countries** and lists the locations and sectors, marking those that concern you. **CVE** lists the CVEs it targets, filtered **On your estate** or not, and **TTP** its techniques, with how your controls hold against each in **Prevention** and **Detection**. The "i" beside a control's figure opens its **Engine efficacy**. When OpenAEV tested a control on a technique the control does not declare, the engine leaves those tests out. The dialog then offers "Declare on" and the control's name, which links the technique to the control on that function without leaving the threat. Each line links back to OpenCTI when the threat came from the stream.

   ::screenshot{id=opencrq-threat-center-threat alt="The overview of Ember Tide, an intrusion set, with the XTM One emblem and Quantify risk in its header: Active, last activity observed on Apr 8, 2026, a best match of 99% on Ransomware, three countries and sectors of yours, and its attack outcomes, Ransomware at 99% and Data Theft Extortion at 76% marked Weighs on."}
:::

## How a threat gets into a scenario

A risk scenario names an attack outcome on primary assets of a risk scope, never an attacker. A threat weighs on the scenario when the model gives it a probability above 50% of leading to the scenario's outcome; the further above, the more it weighs. Its sources must also say something of what it is after: a description, a report summary of more than 100 characters, a declared motivation or goal, or, for a threat attributed to no more than three others, one of them that does. Techniques and malware alone are not enough: its **Attack outcomes** then read **Not enough data on this threat to assess its attack outcomes.** A threat whose probabilities the dataset of **OpenCRQ Default Threats** judges needs none of this: the judgment stands as its evidence.

A scenario of **Harvest Now, Decrypt Later** admits its threats in more ways. A threat's probability on that outcome comes from the first of these that applies:

- a judgment of the dataset of **OpenCRQ Default Threats**;
- the label `harvest-now-decrypt-later`, whatever its case, that an analyst puts on the threat in OpenCTI, or on a campaign attributed to it: 90%. Like a judgment, the label stands as the threat's evidence on that outcome, and it moves no other outcome;
- the rule: a threat whose class is **State sponsored**, above 50% on **Espionage** with enough data to assess it, and that uses a technique of bulk collection: network sniffing (T1040), adversary-in-the-middle (T1557), traffic duplication (T1020.001), network device configuration dump (T1602), network boundary bridging (T1599) or data from cloud storage (T1530), or a sub-technique of one of them. It takes its **Espionage** probability;
- the model's own probability, when there is no rule to apply or the model gives more.

The rest of its price is explained in [How a harvest now, decrypt later scenario is priced](/opencrq/concepts/how-risk-is-quantified/#how-a-harvest-now-decrypt-later-scenario-is-priced).

Targeting a scope does not make a threat weigh on its own: it raises the weight of a threat that already weighs. Targeting one of the risk scope's countries multiplies it by 2.5, however many of them it targets, its sector by 4, both by 10. A country or sector claim whose confidence is below the **Confidence gate** does not count. Open a scenario's **Threat** tab to see the **Relevant Threats** that weigh on it, each with:

- its **Score**, out of 100: the relevance times the threat's activity. A threat with no dated activity counts as active once, **Assumed activity age (days)** ago (365 by default);
- its **Relevance**, **Strong**, **Moderate** or **Weak**, from its probability on the outcome and its targeting;
- on a scenario of **Harvest Now, Decrypt Later**, what gave the threat its probability, under **Admitted by**: **Judgment**, **Analyst label**, **Rule**, or **Outcome counter** for the model. A sentence above the table recalls the order in which they apply;
- its **Source**: **OpenCTI**, **OpenCRQ Default Threats** or **STIX import**;
- its **Observed activity** and **Resource level**;
- the **Countries**, each with its flag, and the **Sectors** it targets, those that match your scope first and highlighted: a threat can match several of your scope's countries;
- beside its name, the mark of OpenCTI or OpenAEV when that module holds it: it opens the threat there, in a new tab.

Click a line to see why the threat weighs: its **Score**, **Relevance** and **Observed activity**. Under **Why the relevance is**, the panel gives the countries, the sector and the attack outcome it matches, with the claims behind each. The attack outcome says where its probability comes from: **Assessed by OpenCRQ's internal model**. When the dataset of **OpenCRQ Default Threats** judged it, it says "Judged by OpenCRQ on" and the date instead; when the OpenCTI label set it, "Judged by an analyst through the OpenCTI label" and the label. The "i" beside the **Score** opens the calculation (**How the threat score is computed**), and recalls that the score counts every object mirrored from OpenCTI, including those some members cannot see there: it is not computed again for what each member can read.

::screenshot{id=opencrq-threat-center-relevant-threats alt="The Relevant Threats of the scenario Ransomware on the Booking Platform, 5 entities by Score: Ember Tide at 74, Strong, observed 4 days ago; Operation Low Season at 13, Moderate, 4 days ago; Velvet Harbor at 5 and Harbor Syndicate at 0, Weak, 3 months ago; each targeting France and the hospitality sector."}

A scenario that no threat weighs on is not priced: OpenCRQ prices it again once a source brings a threat that qualifies. While OpenCRQ weighs the threats of a new or changed scenario, its tabs say **Weighing the threats for this scenario. This page updates on its own once it is done.**

## What a threat changes in the price

A threat does not change how often attacks come: the [threat event frequency](/opencrq/use/threats/threat-event-frequency/) does. It changes who attacks and how far they get.

- **Each threat takes a share of the attacks**, in proportion to its weight. Records that share a name, an alias or a MITRE ATT&CK group ID count as one attacker, at the weight of the strongest. A threat seen recently weighs more: its weight halves every 180 days after its last observed activity, or every 365 days after the last date a source wrote about it, when that date is more recent. A threat no source dates weighs one eighth of a threat active today, whatever the settings. Targeting one of your countries multiplies it by 2.5, your sector by 4, both by 10. And the higher its probability on the outcome, the more it weighs.
- **Each threat plays as its class.** OpenCRQ gives every threat an actor class, from its labels in OpenCTI (state-sponsored, ransomware, hacktivism, crimeware), else from its resource level. For a threat of **OpenCRQ Default Threats**, the dataset can state the class instead. For a campaign, that class can be the one of the groups it is attributed to. The class sets the attacker's capability, patience and stealth in the attack run. The classes are **State sponsored**, **Organized cybercrime** (ransomware and extortion labels), **Hacktivist**, **Opportunistic crime**, and **Unclassified actor** when nothing says. A scenario's **CRQ** tab shows the **Admitted actors** and, in its **Actors** card, the share of attacks each class takes, how often it lands an impact and the loss it accounts for.

The weighting and the gate are set for the tenant in :menu[Settings > Engine > Threat Relevance], which needs **Manage Security**: **Confidence gate** (**probably true (60)** by default), **Observed anchor half-life (days)** (180) and **Authored anchor half-life (days)** (365). **Assumed activity age (days)** (365), on the same page, only sets the **Score** of a threat with no dated activity: it does not change the price. See [Set how OpenCRQ weighs threats, controls and assets](/opencrq/configure/quantification-engine/).

:::example[Ember Tide is back]
On 10 April 2026, OpenCTI reports a new campaign against hotel chains, Operation Low Season, attributed to Ember Tide. The stream brings it to Grand Meridian Hotels the same day.

In the threat center, the campaign reads **Active**, and so does Ember Tide: its own last observed activity is 5 January 2026, but the campaign attributed to it was observed in April, and that date climbs to Ember Tide. The campaign matches **Ransomware** at 71%, Ember Tide at 99%; Ember Tide's overview lists the campaign under **Attributions**.

On the **Threat** tab of the scenario Ransomware on the Booking Platform (Grand Meridian France), the **Relevant Threats** are the five threats above 50% on **Ransomware**. Ember Tide leads with a **Score** of 74 and a **Strong** relevance, ahead of its campaign Operation Low Season at 13: both were observed 4 days ago. Velvet Harbor, also admitted for Data Breach & Resale, scores 5, and Harbor Syndicate and Velvet Harbour, a second record of Velvet Harbor under another spelling, score 0: their last activity is 3 months old, so they weigh little. On the **CRQ** tab, the **Actors** card splits the attacks between the classes of these threats, with the share each one takes, how often it lands an impact, and the part of the $254K of annual loss it accounts for. The amounts are in US dollars.

Example CERT marks Ember Tide **TLP:AMBER** in OpenCTI. When the OpenCTI connector shows each member what their own rights in OpenCTI allow, a colleague whose OpenCTI account does not hold that marking does not find Ember Tide in the threat center, nor on the **Threat** tab. The scenario's price is the same for both of you: Ember Tide still weighs on it.
:::

## Check that it works

- The threat center lists the threats of your OpenCTI stream, with **OpenCTI** as their **Source** and a **Last ingested** date in the **Profile** of their overview.
- Each risk scenario's **Threat** tab lists its **Relevant Threats**, and its **CRQ** tab counts its **Admitted actors**.
- A member who misses a threat a colleague sees holds fewer markings in OpenCTI, or no OpenCTI account with the same email address. Check it in OpenCTI, where the markings are granted. When the threat center says that some threats are hidden, the notice names the cause: see [Read why some threats are hidden](#read-why-some-threats-are-hidden).

## What's next

- [Set the threat event frequency](/opencrq/use/threats/threat-event-frequency/) of a scenario.
- [Review the findings on your assets](/opencrq/use/attack-surface/findings/): a CVE that an active threat cites scores higher.
- [Connect OpenCTI with a Live Stream](/opencrq/use/sources/opencti/).
