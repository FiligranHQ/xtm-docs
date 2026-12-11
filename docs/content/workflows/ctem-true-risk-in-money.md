---
title: Read the true risk of your exposure in money, with OpenCRQ and XTM One
description: Read what a risk scope can lose in a year, which assets carry each primary asset, how rules link them, what a scenario costs and covers, and how OpenCRQ feeds the CTEM loop of XTM One.
doc_type: journey
journey: ctem-true-risk-in-money
products:
  - opencrq
  - xtm-one
personas: [soc-manager, admin]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, the exposure the CTEM loop works on has a price. OpenCRQ says how likely a loss is this year, how large it would be and what a year costs on average, for each risk scope and each risk scenario. It knows which supporting assets carry each primary asset, links new ones by rule as the inventory grows, and says which attack techniques a scenario walks and which of them a control covers. XTM One reads the same evidence on a schedule, so an asset nobody measured recently becomes a signal of the loop instead of reading as safe.

::diagram{id=journey-ctem-true-risk-in-money}

## Who takes part

- **The SOC manager** reads the risk of the scope, the assets behind a primary asset and the price of a scenario (steps 1, 2 and 4).
- **The administrator** of OpenCRQ reads the dependency rules (step 3); the administrator of XTM One reads where the loop gets the evidence of OpenCRQ (step 5).

## Why it spans two modules

Each part lives where its data is:

- **OpenCRQ** holds the money: the risk scopes, their primary assets and the supporting assets linked to them, the risk scenarios and their simulations, the controls and the techniques they cover.
- **XTM One** holds the CTEM loop. It reads the evidence of OpenCRQ as the integration's user, on a schedule; nothing is installed in OpenCRQ for it.

## What you need

- **OpenCRQ** with a risk scope, its primary assets and at least one simulated risk scenario. Sign in with **Sign in with XTM One** when OpenCRQ is registered with XTM One. Reading :menu[Settings > Engine] needs the **Manage Security** capability: see [Manage users, groups and roles](/opencrq/administer/users-and-roles/).
- **XTM One** with OpenCRQ connected as an integration: see [Connect agents to your tools with integrations](/xtm-one/build/integrations/).

## How it unfolds

The story: Grand Meridian Hotels, a hotel group with a public booking site and offices across Europe, runs the CTEM loop of XTM One. Its SOC manager wants to know what the exposure the loop works on could cost the group, in money, before the next board meeting.

### The home of the risk scope gives the risk in money

Open the risk scope. Its home opens on three figures, each with its twelve-month curve:

- **Likelihood**: the probability of at least one loss event this year.
- **Loss magnitude**: what a loss event costs.
- **Annual loss exposure**: the loss to expect on average over a year, the loss event frequency times the loss magnitude.

The **What it means and how it is computed** button next to a figure gives its definition, its computation and its limits ([step 1](/opencrq/use/decide/dashboards/)).

### A primary asset shows the supporting assets that carry it

In the sidebar, under the risk scope, click :menu[Primary Assets]. The list gives the primary assets of the scope: what the business would lose, such as the employee workstations, the booking platform or the guest records. OpenCRQ is where the risk management process declares the primary assets and gives each its criticality level; XTM One reads them, with that criticality, into the **Business** tab of its inventory. Open one and its **Business dependencies** tab.

The graph shows the supporting assets the primary asset rests on, with counters of the critical, exposed and unowned assets in the chain. When the chain is large, the graph draws only part of it and says how many it shows of how many it reached, with **See the whole chain** to open the rest. Click an asset of the graph to read its criticality, its exposure, its owner and its findings beside it ([step 2](/opencrq/concepts/risk-scopes-and-assets/)).

### Dependency rules link supporting assets without a person making each link

With an inventory synced from several sources, nobody links thousands of assets by hand. Open :menu[Settings > Engine], then **Dependency Rules** in the menu on the right. Each rule links every supporting asset that matches its **Conditions** to one primary asset, with the roles it writes on each link.

Open a rule to read it. Its conditions are a **Category** and a **Subcategory**, a **Name or hostname** pattern, a wildcard or a regular expression, a **Tag** and the connector that reports the asset (**Reported by**); an asset matches when it meets every condition set. The **Preview** under the conditions says how many supporting assets the rule links and lists the first of them; it also counts the matches it leaves alone, because a person linked or unlinked the pair by hand. The preview writes nothing. To follow the journey, read the rule and close the drawer: never click **Save** or **Create** from this walkthrough, since a saved rule rewrites its links in the background.

A person always wins over a rule: a link made by hand is never rewritten by a rule, and a rule link a person removes is never written again ([step 3](/opencrq/configure/quantification-engine/)).

### A risk scenario gives its price and what its controls cover

Click :menu[Risk Scenarios] and open a scenario, such as **Ransomware across the corporate estate**. Its **Overview** tab gives the **Annual Loss Exposure** and the factors it multiplies.

The **Loss exceedance curve** gives, in the currency of the tenant, the probability that the year's loss exceeds each amount. When no risk tolerance applies to the scenario, its own or its scope's, the card offers **Set a risk tolerance**: to follow the journey, read the curve and leave the tolerance as it is.

The **Technique Coverage** card counts the **Total techniques** the scenario's attacks walk, those **Covered by controls** and those **Uncovered**. A scenario whose techniques no control covers yet prices every attack as if nothing stopped it: that is where a control would remove the most ([step 4](/opencrq/use/quantify/risk-scenarios/)).

### XTM One reads the evidence of OpenCRQ on a schedule

In XTM One, open the **Signals** page of the CTEM loop and click **Sources**. The row **Control or evidence decay**, on the **Inside** lens, is fed by OpenCRQ through a **Scheduled pass**: XTM One reads the evidence behind each supporting asset of the risk scenarios, as the user of the OpenCRQ integration, and records a signal for an asset whose evidence expired or was never measured. A blind spot, an asset no source measures, feeds **Blind spot or coverage gap** the same way. Nothing is installed in OpenCRQ: the pass only reads ([step 5](/xtm-one/use/ctem-signals/)).

Each signal then goes through the scope gate of the loop: it stays **Unmatched**, goes to the **Watchlist**, or opens or joins a case.

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 6 of 15: previous, [organization context and inventory](/workflows/ctem-organization-context/); next, [the exposure gate](/workflows/ctem-exposure-gate/).
- [Run a CTEM cycle across the platform](/workflows/ctem-cycle/), the same stages run as a quarterly budget cycle led from OpenCRQ.
- [Give the CTEM loop the context of your organization, in XTM One](/workflows/ctem-organization-context/), where the primary assets of OpenCRQ meet the inventory of XTM One.
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), what XTM One does with a signal.
- [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/), the model behind every figure of this journey.
