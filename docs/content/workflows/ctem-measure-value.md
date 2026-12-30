---
title: Measure how efficient your CTEM agents and fleets are, in XTM One
description: Count CTEM work in units of work against the manual time it replaces, tune the defaults, read each fleet's return and compare every agent and fleet on the Value page.
doc_type: journey
journey: ctem-measure-value
products:
  - xtm-one
personas: [executive, soc-manager, admin]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, your organization knows what its CTEM agents and fleets are worth: each piece of work they finish counts as a unit of work, valued at the minutes a person would spend on it by hand, and the AI cost is taken off. You read the return of each fleet from its own runs, and the Value page puts every agent and fleet side by side.

::diagram{id=journey-ctem-measure-value}

## Who takes part

- **The administrator** tunes the minutes and the rates, or adds units of the organization's own (step 2).
- **The SOC manager** declares what each agent's runs count and reads the fleet's return (steps 1 and 3).
- **The executive** reads and exports the Value page (step 4).

## What you need

- The Enterprise Edition: the Value page, the fleet's **ROI** tab and the agent's **ROI** section belong to it. See [Measure what your agents' work is worth](/xtm-one/use/value/#before-you-start).
- The CTEM loop fleet, or a CTEM agent of your own, that has finished runs: see [Build your own CTEM program with an agent, in XTM One](/workflows/ctem-own-program/).
- To change a default or add a unit: the administrator role.

## How it unfolds

The story: Grand Meridian Hotels runs its CTEM loop fleet and the CTEM program agent its SOC manager built. Its board asks what the agents' work is worth, and whether they are efficient on CTEM in particular.

### Count each piece of work as a unit

Only declared work counts ([step 1](/xtm-one/build/agents/#count-what-an-agent-produces)). On an agent's page, **Configuration** > **Outcomes**, **Pick a unit** picks the **Unit of work** its runs deliver, from the catalog's **Security units** or the organization's **Custom** units, and its **Counting mode**: **Per run**, **Per output item** or **Per work item**. An agent of a fleet counts the fleet's unit until you **Customize** it, and an orchestrator declares none, so a fleet's work is never counted twice.

The CTEM loop fleet ships with its units. The catalog holds these CTEM units:

- **Posture**: **CTEM scope reviewed**, **Exposure inventory refreshed**, **Exposure backlog prioritized**, **Validation results reviewed** and **Remediation mobilization plan**.
- **CTEM loop**: one unit per type of case taken to a decision, such as **Vulnerability case taken to a decision** or **Threat case taken to a decision**, one for each trigger path of the loop, and **CTEM case taken to a decision (other type)** for any other. A case unit's manual minutes are the sum of the catalog units the case goes through by hand, from triage to the decision, such as a CVE assessed, its exploitability validated, a remediation ticket drafted and a re-test.

Each unit carries a low, likely and high number of manual minutes, the review minutes a person spends checking the result, and the role whose hourly rate values the time.

### Tune the defaults, or replace them with your own

The catalog's minutes and rates are estimates ([step 2](/xtm-one/concepts/value-methodology/#how-to-change-a-default)). An administrator changes them in :menu[Administration > Settings > Organization > Units of work] and **Rates by role**: a changed value reads **Customized**, survives an upgrade, and **Reset to default** removes it. **New unit of work** adds a unit the catalog lacks, with **Who does it by hand**, **Rate role**, **Source of the minutes**, **Manual minutes, low**, **Manual minutes, likely**, **Manual minutes, high** and **Review minutes**; it then appears under **Custom units** for every agent and fleet. A unit you archive can no longer be picked, and what it already counted stays.

A changed minute or rate moves the past too: note the figures you presented before you change it.

### Read each fleet's return

On the CTEM loop fleet's page, the **ROI** tab gives the fleet's return ([step 3](/xtm-one/build/fleets/#read-a-fleet-s-page)): it counts the runs of the fleet's own members only, and reads "This fleet's runs only. The organization total counts every agent." Its three cards read **Hours saved**, with the runs counted under it, **Net value**, with the AI cost under it, and **Review rate**, then a row per agent of the fleet. The figures add up from every run the fleet finished: each run counts its units, and its model calls count in the cost. **How this is computed** gives, unit by unit, the units counted, the manual minutes minus the review minutes, the rate, and the value, then the hours saved and the net value: the value minus the model cost. After a reset of a built-in fleet to its factory state, the tab says from which date it measures.

On an agent of your own, the **ROI** section of its **Value** tab gives the same figures for that agent alone.

### Compare every agent and fleet on the Value page

The **Value** tab of :menu[Work > Tasks] puts it all together ([step 4](/xtm-one/use/value/)). Its cards read **Hours saved**, **Value**, **AI cost**, **Net value**, **ROI** and **Payback**, for **Mine** or the **Whole organization**, over **Last 7 days**, **Last 30 days**, **Last 90 days**, **This quarter** or **All time**. The tabs **By fleet**, **By agent** and **By unit of work** show where the value comes from: the CTEM loop fleet next to every other fleet, the program agent next to every other agent, and each CTEM unit next to the others. **Export CSV** and **Export PDF** take the figures to the board, with the origin of every input: **Default**, **Customized**, **Assumption**, **Published estimate** or **Measured**.

While some minutes or rates are still the catalog's, the page says "Estimated: some minutes or rates are catalog defaults. Set your own to replace them." Grand Meridian presents its figures as an estimate until its own minutes replace the defaults.

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

::try-enterprise[Read what the work of your agents is worth, in hours saved and in money, net of the AI cost.]

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 15 of 15, the last: previous, [your own program](/workflows/ctem-own-program/); then back to [the five proofs](/workflows/ctem-end-to-end/#the-five-proofs).
- [Measure what your agents' work is worth](/xtm-one/use/value/), every figure of the Value page and its exports.
- [How XTM One computes the value of agents' work](/xtm-one/concepts/value-methodology/), the model, the origin of each input and who sees what.
- [Build your own CTEM program with an agent, in XTM One](/workflows/ctem-own-program/), the agent whose work you measure.
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), what the fleet does on its own.
