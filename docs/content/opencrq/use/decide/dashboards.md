---
title: Track cyber risk in money with dashboards
description: Read OpenCRQ's CISO dashboard and its twelve-month trends, pick the dashboard each person opens on Home, and present the cyber risk of a scope in money.
sidebar_position: 1
doc_type: how-to
products:
  - opencrq
personas: [risk-manager, executive]
owner: docs-opencrq
last_reviewed: 2026-12-10
---

OpenCRQ's dashboards put the cyber risk of your organization in money on one screen: the annual loss to expect, how likely a loss is this year, how far each scenario sits from your risk tolerance, and which control would remove the most. Every money figure comes from the latest simulation of each risk scenario, and the findings, threat and compliance figures from the findings, threats and assessments themselves, so the trends move when OpenCTI reports a new threat or a control changes. This page shows how to read them, how to narrow them to one risk scope, and how to choose the dashboard Home opens on.

## Before you start

- Every member of the tenant reads the dashboards and chooses their own home dashboard: no capability is needed.
- Setting the home dashboard of the whole tenant needs the **Manage Security** capability.
- The figures need priced risk scenarios. See [Build and price a risk scenario](/opencrq/use/quantify/risk-scenarios/).
- OpenCRQ works in US dollars: it shows every amount in dollars.
- A marking hides records, never the money figures. The simulations price every scenario on every asset and threat of the tenant, whatever its markings, so every member reads the same annual loss, likelihood and loss magnitude. The lists of threats show only the threats you may read. See [Limit what people see with markings](/opencrq/administer/users-and-roles/#limit-what-people-see-with-markings).

## The dashboards

OpenCRQ ships five dashboards. :menu[Dashboards] in the sidebar lists them, with a search field and, in the **Home** column, which one is **My home** and which one is the **Tenant home**.

::screenshot{id=opencrq-dashboards-list alt="The list of dashboards: CISO, Risk treatment, Risk (Sankey), Findings & Assets and Remediation pace, each with its description, the CISO dashboard marked My home and Tenant home."}

| Dashboard | What it answers |
| --- | --- |
| **CISO** | Aggregate risk, recommendations, top risks and scope inputs. It is the default home dashboard |
| **Risk treatment** | Each risk scenario's likelihood, annual loss exposure, loss exceedance curve against its tolerance, and the controls to improve first |
| **Risk (Sankey)** | How the annual loss expectancy flows from threat actors to attack outcomes, techniques and loss drivers, and the levers that reduce it |
| **Findings & Assets** | The findings backlog, their triage and the exposed estate |
| **Remediation pace** | Incoming findings against the team's closing capacity, per severity band, over a **Time window** you choose |

Opened from **Home** or **Dashboards**, each dashboard has a **Risk scope** menu at the top right: **All risk scopes** adds up every scope of the tenant, and a scope narrows the figures to it, except the **Threat catalog**, which stays tenant-wide, and the **Compliance** card and **Riskiest risk scopes**, which show on **All risk scopes** only. Under a risk scope in the sidebar, **Overview** opens your home dashboard on that scope, and **Dashboards** lists the five dashboards for it, with no menu: they stay on that scope. An address that names none of the five dashboards opens **Dashboard unavailable**, with **See all dashboards** back to the list.

## Read the CISO dashboard

The CISO dashboard reads from top to bottom like a board briefing.

::screenshot{id=opencrq-dashboards-aggregate-risk alt="The Aggregate risk group of the CISO dashboard: a Likelihood of 4%, up 3 points, a Loss magnitude of $12.6M, down $28.4M, and an Annual loss exposure of $512K, up $182K, each with its twelve-month curve."}

- **Risk scope**: what the figures cover. On **All risk scopes**, the tenant with its count of risk scopes and of risk scenarios; on one scope, its name, its **Countries**, sector and annual revenue.
- **Aggregate risk**: three figures, each with a curve of the last twelve months and its change:
  - **Likelihood**: the probability of at least one loss event in the year, across the scope's scenarios.
  - **Loss magnitude**: the annual loss exposure divided by the loss event frequency. It also carries the response cost of the attacks evicted in time, which are not loss events. For the full cost of one loss event, read the **Loss magnitude (LM)** on a scenario's **Overview**.
  - **Annual loss exposure**: the loss to expect on average over a year, the loss event frequency times the loss magnitude. It is the sum of the scenarios' mean annual loss; no band is given, since adding up the scenarios' bands would treat them as if they moved together, which overstates the spread of the total. A scenario's own p10 to p90 band, on its page and in the **Risk scenarios** table of the **Risk (Sankey)** dashboard, is the range its expected annual loss takes in eight worlds in ten as the uncertain inputs vary, not the range of a single year's loss.
- **Risk treatment recommendations**: the **Top recommended controls**, the control moves that would remove the most annual loss, one per control, and the **Top recommended findings** to remediate first. Do not add up the **ALE reduction** column: each move is priced as if the others did not happen. **Create a risk treatment plan** starts a plan from here: see [Choose the treatment plan that removes the most loss](/opencrq/use/decide/treatment-plans/).
- **Gap to tolerance**: how far the scenarios sit from the risk tolerance applied to them, their own or their scope's: first those that overrun it most, then those that keep the thinnest margin. It shows eight at most; a line under them counts the others and how many of them are still outside their tolerance, with **See all in Risk treatment**, which opens the **Risk treatment** dashboard. A bar to the right overruns the tolerance by that amount; to the left, it keeps that margin. Scenarios with no tolerance are counted below. When they all belong to one scope, a **Set its risk tolerance** button opens that scope's tolerance.
- **Where the risk sits**: on **All risk scopes**, the **Riskiest risk scopes**, ranked by annual loss exposure (not shown on one scope); the **Top risks**, a flow from primary assets to scenarios, attack outcomes and loss categories with each one's share; and the **Worst performing risk scenarios** and **Best performing risk scenarios**, whose likelihood rose or fell most over the last month.
- **Threats**, **Attack surface** and **Defenses and compliance**: the tenant's threats, from OpenCTI, **OpenCRQ Default Threats** or a STIX import, the estate and its findings, and how the controls and the compliance assessments stand. The threat figures count only the threats you may read. When OpenCTI keeps some from you, a warning mark beside the titles of **Threat catalog** and **Most active threats** says why, such as **Some threats are hidden because you have no OpenCTI account.**, and who can act on it: see [Which threats you see](/opencrq/use/threats/threat-center/#which-threats-you-see). In **Attack surface**, the **Findings** card counts the **Open findings**, vulnerabilities and technique findings: the misconfigurations an OpenAEV check reports stay out of the dashboards. It then counts how many of them are **Critical**, **Internet exposed**, **Actively exploited** and open for more than 90 days. Only the vulnerabilities carry a score and a KEV listing, so a technique finding counts in neither **Critical** nor **Actively exploited**.

The **What it means and how it is computed** button next to a figure or a group gives its definition, its computation and its limits.

## Read the Findings & Assets dashboard

The **Findings & Assets** dashboard reads the vulnerability findings of the estate as a work queue: what to fix first, which patch fixes the most assets, and where the findings pile up. Its **The queue**, **Patch leverage** and **Where findings concentrate** cards count pairs of an asset and a CVE, not findings, and **Estate coverage** counts the assets that carry at least one open pair, out of the assets of each exposure or category. A CVE counts once on an asset, however many sources report it there. The pair stays open while any of its findings is not dismissed: dismissing the finding of one source does not hide a CVE that another source still reports on that asset.

::screenshot{id=opencrq-dashboards-findings-assets alt="The Patch leverage and Where findings concentrate cards of the Findings & Assets dashboard: CVE-2024-3400 on one asset, and the Head-office VPN gateway with its criticality and its count of critical and high findings."}

- **The queue**: the **Open findings**, split by CVSS severity, how many are known exploited, then the pairs to work first: the known-exploited ones first, then by CVSS, then by EPSS. Each row shows its EPSS and opens the most recent open finding of the pair.
- **Patch leverage**: the CVEs found on the most assets. The figure of a row is the number of assets one patch would fix. Its chips show the highest CVSS and EPSS among the CVE's open findings.
- **Where findings concentrate**: the assets ranked by a triage score. Each open pair weighs by its severity, 10 for critical, 5 for high, 2 for medium, 1 for low or unscored and 0 for a CVSS of 0, doubled when the CVE is known exploited; an asset whose pairs all weigh 0 is not ranked. The sum is multiplied by the asset's criticality: 4 for **Very High**, 3 for **High**, 2 for **Medium** and 1 for **Low** or unknown. The row's figure is the count of critical and high pairs, out of the asset's total.

The criticality **Where findings concentrate** weighs is the retained one: the higher of the criticality declared on the asset and the level passed by the primary assets it is directly linked to. A server linked with the **Stores** role to records rated **Very High** on confidentiality weighs as **Very High**, even when nobody raised its declared criticality. The information button beside the level, such as "Where the criticality of Head-office VPN gateway comes from", opens the **Criticality** dialog, which says which level wins and why. See [The criticality a supporting asset takes from its primary assets](/opencrq/concepts/risk-scopes-and-assets/#the-criticality-a-supporting-asset-takes-from-its-primary-assets).

## Read a trend

The curves are drawn from the daily figures of the last twelve months, each day reading the latest simulation of every scenario on that day. The chip next to each figure is the change from the first day of the curve to today, red when the risk rises and green when it falls. When the scenarios were first priced less than twelve months ago, the curve starts on that day, and the chip's tooltip says **Change since** that month instead of **Change over 12 months**.

A step in a curve is a day something changed in the model: a new threat streamed from OpenCTI, a control declared at a new posture, an estimate set by hand. To explain a step to a board, open the scenario that moved: its own history says which input changed.

## Choose the dashboard Home opens on

Each person chooses their own; an administrator chooses the one for everyone who has not.

:::steps
1. Open your profile: click **Account** in the top bar, then **Profile**.
2. In the **Preferences** card, choose a dashboard in **Home dashboard**. **Tenant home** followed by the tenant's choice in parentheses keeps the tenant's home dashboard, and follows it when it changes.
:::

The choice is saved at once, and **Home** opens that dashboard from then on. On a new tenant whose **Get started** wizard is not finished, the first time you open the tenant in a browser, OpenCRQ opens **Get started** instead; **Home** in the sidebar opens your dashboard. See [Set your profile and follow your notifications](/opencrq/use/profile/).

To set the tenant's home dashboard, open :menu[Settings > Parameters] and choose a dashboard in **Home dashboard**: it is shown on Home to every user who has not chosen their own. Without the **Manage Security** capability, the field shows the current choice and cannot be changed.

:::example[Show the board how the risk of Grand Meridian Hotels moved since January]
On 12 April 2026, the risk manager of Grand Meridian Hotels opens the **CISO** dashboard from **Dashboards**, on **All risk scopes**, and presents the **Aggregate risk** group:

- **Annual loss exposure**: $512K, up $182K since January 2026.
- **Likelihood**: 4%, up 3 points.
- **Loss magnitude**: $12.6M per loss event, down $28.4M.

The **Annual loss exposure** curve tells the story of the quarter: $330K on 12 January, when the scenarios were first priced; a step up on 19 January, once the risk manager set the ransomware frequency from the sector's incident reports, 1 to 10 attempts a year, 3 most likely; a step down on 2 March, when MFA covered every front-desk account; and a rise again on 10 April, when OpenCTI reported Ember Tide's new campaign against hotel chains, to $512K.

**Riskiest risk scopes** puts Grand Meridian France first, at $287K, ahead of Grand Meridian Spain at $225K. In **Top risks**, the online booking platform carries $254K, about half of the exposure. Among the **Top recommended controls** is Secure Remote Access (VPN / ZTNA), not deployed at Grand Meridian France yet: it is the control the plan Zero-trust remote access for the hotels, priced on 10 April, moves.
:::

## What's next

- [Choose the treatment plan that removes the most loss](/opencrq/use/decide/treatment-plans/), to turn a recommendation into a costed plan.
- [Review a year's security budget against the loss it avoided](/opencrq/use/decide/budget-reviews/), to report what last year's spend bought.
- [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/), for the model behind every figure.
