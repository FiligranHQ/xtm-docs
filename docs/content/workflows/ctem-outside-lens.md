---
title: See your attack surface from the outside, with OpenAEV and XTM One
description: Let OpenAEV discover your exposed assets with scheduled scenarios, read them on its graph, and let the CTEM loop of XTM One receive each change and its own outside pass as signals.
doc_type: journey
journey: ctem-outside-lens
products:
  - openaev
  - xtm-one
personas: [validation-engineer, soc-manager, admin]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, what an attacker sees of you from the internet reaches the CTEM loop of XTM One as signals, and your team reads the same exposure in OpenAEV. The outside lens has two eyes. OpenAEV discovers actively: scheduled scenarios enumerate, scan and check what you expose, and its graph shows which asset groups were tested and how. XTM One looks on its own: a scheduled outside pass reads an internet scanner and compares each pass with the previous one. The live triggers XTM One installs in OpenAEV hand each relevant change to the loop. The steps below are the pages to follow, in order; the [CTEM loop journey](/workflows/ctem-loop/) takes the signal from there to the fix.

::diagram{id=journey-ctem-outside-lens}

## Who takes part

- **The validation engineer** declares the assets and schedules the discovery scenarios in OpenAEV (steps 1 and 2).
- **The SOC manager** reads the graph and the findings the scenarios leave (step 3).
- **The administrator** of XTM One turns on the OpenAEV sources of the CTEM loop, which installs the triggers, and sets what the outside pass looks up (steps 4 to 6).

## Why it spans two modules

Each part lives where its data is:

- **OpenAEV** holds the active discovery: the assets and asset groups, the scenarios that test them on a schedule, the findings they leave, and the triggers that react to their changes.
- **XTM One** holds the CTEM loop: it records each change OpenAEV hands over as a signal on a trigger path, runs its own outside pass, runs the scope gate against your inventory, and opens a case when the signal reaches what you run.

One eye alone misses things. A scenario tests what you told OpenAEV about; the outside pass sees what an internet scanner sees, declared or not. Together they show the asset nobody declared and the declared asset nobody tested.

## What you need

- **OpenAEV** with the assets and asset groups of your perimeter, and a role with **Manage assessment** and **Launch assessment** to schedule scenarios. See [Build a scenario](/openaev/use/scenarios/build/).
- **XTM One** in XTM One mode, with OpenAEV connected as an integration. See [Connect the modules to each other](/deploy/configure/connect-modules/).
- **An administrator of XTM One** to turn on the OpenAEV sources of the loop and the outside pass, and an OpenAEV user with the rights to create triggers, whom XTM One runs them as. See [Follow the signals that start the CTEM loop](/xtm-one/use/ctem-signals/).

## How it unfolds

The story: Example CERT validates the defenses of Grand Meridian Hotels, a hotel group with a public booking site and offices across Europe. It runs OpenAEV; Grand Meridian runs the CTEM loop of XTM One.

### OpenAEV knows what to test

Discovery starts from the assets you declare: endpoints and their addresses, gathered in asset groups such as the booking servers or the office gateways. A scan works from outside, so it reaches agentless assets too ([step 1](/openaev/use/targets/assets/)).

### Scheduled scenarios discover actively

Each discovery is a scenario on a schedule, one technique per scenario, so that its result reads on its own. A typical set:

| Scenario | Technique | Cadence |
| --- | --- | --- |
| Passive DNS enumeration | Lists the subdomains and records public sources hold for your domains, without touching your hosts | Daily |
| Port scan | Lists the open ports and services of the declared addresses | Daily |
| Vulnerability scan, read-only | Checks the exposed services for known vulnerabilities, without exploiting them | Weekly |

The scenario list shows each one **Scheduled**, with its **Last run**. Its header names who set the schedule: the simulations run in their name. To follow the journey, read the scenarios and their simulations; never click **Launch now** from this walkthrough, which runs a scan outside its schedule ([step 2](/openaev/use/scenarios/build/)).

### The graph shows what was tested, and how it went

The **Graph** of OpenAEV opens on **Estate overview**: one node per asset group, sized by its number of assets, coloured by the outcome of the tests that reached it. A group no test reached yet reads **Not tested yet** in the legend. The **Start here** panel lists the top findings, the place to begin. Double-click a group to unfold its assets. **Top exposure story** is the second view. The findings themselves are listed on the findings page, with the asset and the scenario that left each one ([step 3](/openaev/use/findings/)).

### Live triggers hand the changes to XTM One

When the administrator turns on the OpenAEV sources of the CTEM loop in XTM One, XTM One installs live triggers in OpenAEV. In the **Notification center**, the **Triggers** tab lists them, each named **XTM One - Signals - OpenAEV listener - Trigger -** followed by its event:

| Event | What it hands over |
| --- | --- |
| Asset created | An asset that appears in OpenAEV |
| Asset stale | An asset OpenAEV marks as stale |
| Finding created, updated or deleted | A finding a scenario leaves, changes or clears |
| Scenario score degraded | A scenario that scores lower than its previous simulation |
| Critical asset reached :ee[] | A chained simulation whose attack path reaches an asset of high criticality |
| Simulation finished | A simulation that ends, with its results |

Read this tab, do not change it: XTM One owns these triggers, and an edit made in OpenAEV does not decide what the loop records ([step 4](/openaev/configure/notifications/)).

### XTM One decides which events become signals

In XTM One, the **Sources** page under **Signals** groups the trigger paths by lens. The **Outside** lens holds **New exposure**, **Stale or orphaned asset** and **Attack-surface drift**. Each path lists its sources, the OpenAEV listener among them: **Use on this path** decides whether its events become signals on that path, and taking a source off a path takes its events out of the loop ([step 5](/xtm-one/use/ctem-signals/)).

### The outside pass of XTM One compares each pass with the last

XTM One also runs its own **Scheduled pass** against an internet scanner, on the domains and address ranges of your exposure policy. Each pass is compared with the previous one. A host or an open port that nobody declared raises an **Attack-surface drift** signal; its evidence states what changed since the last pass and the source that saw it. A pass with no owned domain or address range has nothing to look up ([step 6](/xtm-one/use/ctem-inventory/#business-and-exposure-policy)).

Each signal, from OpenAEV or from the pass, then goes through the scope gate: it stays **Unmatched**, goes to the **Watchlist**, or opens or joins a case.

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 4 of 15: previous, [threats from OpenCTI](/workflows/ctem-threat-informed-defense/); next, [organization context and inventory](/workflows/ctem-organization-context/).
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), what XTM One does with the signal next.
- [Feed the CTEM loop with the threats that matter, from OpenCTI](/workflows/ctem-threat-informed-defense/), the world lens of the same loop.
- [Get notified of score drops and changes](/openaev/configure/notifications/), the triggers of your own team.
