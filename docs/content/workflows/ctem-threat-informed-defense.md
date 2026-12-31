---
title: Feed the CTEM loop with the threats that matter, from OpenCTI
description: Bring intelligence into OpenCTI, score the threats against your PIRs, read them in reports, graphs and dashboards, and let the CTEM loop of XTM One receive them as signals.
doc_type: journey
journey: ctem-threat-informed-defense
products:
  - opencti
  - xtm-one
personas: [cti-lead, cti-analyst, soc-manager]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, the threats that matter to your organization reach the CTEM loop of XTM One as signals, scored and explained, and your team reads the same threats in OpenCTI. Threat-informed defense starts from intelligence: OpenCTI ingests it through its connectors, a priority intelligence requirement (PIR) scores each threat against what your organization needs to know, reports, graphs and dashboards put it in context, and two objects XTM One provisions in OpenCTI, the PIR playbooks and a live trigger, hand each relevant change to the loop. The steps below are the pages to follow, in order; the [CTEM loop journey](/workflows/ctem-loop/) takes the signal from there to the fix.

::diagram{id=journey-ctem-threat-informed-defense}

## Who takes part

- **The CTI lead** decides which sources feed OpenCTI and which PIRs state the priorities (steps 1 and 2).
- **The CTI analyst** reads the reports, their graphs and the dashboards that follow the sector (steps 3 to 5).
- **The administrator** of XTM One turns on the OpenCTI sources of the CTEM loop, which provisions the playbooks and the trigger (steps 6 and 7).
- **The SOC manager** reads what the loop then does with each signal (step 8).

## Why it spans two modules

Each part lives where its data is:

- **OpenCTI** holds the knowledge: the connectors that bring it in, the PIRs that score it, the reports and graphs that explain it, and the playbooks and triggers that react to its changes.
- **XTM One** holds the CTEM loop: it records each change OpenCTI hands over as a signal on a trigger path, runs the scope gate against your inventory, and opens a case when the signal reaches what you run.

A threat feed alone does not say which threat matters to you. In this journey, the PIR keeps the threats that target your locations and industries, its score says how closely, and only what reaches the PIR or a type the loop listens to goes to XTM One.

## What you need

- **OpenCTI**, with an Enterprise Edition license for PIRs, playbooks and deploying from the connector catalog. Without it, you run the connectors yourself, and the live trigger still hands its changes to XTM One. Reading a PIR needs **Access PIR**; the playbook list needs **Manage Playbooks**.
- **XTM One** in XTM One mode, with OpenCTI connected as an integration. See [Connect the modules to each other](/deploy/configure/connect-modules/).
- **An administrator of XTM One** to turn on the OpenCTI sources of the loop, and an OpenCTI user with the rights to create triggers and playbooks, whom XTM One runs them as. See [Follow the signals that start the CTEM loop](/xtm-one/use/ctem-signals/).

## How it unfolds

The story: Example CERT serves Grand Meridian Hotels, a hotel group whose priority is the threats to European hospitality. Its CTI team runs OpenCTI; Grand Meridian runs the CTEM loop of XTM One.

### Integrations bring the intelligence in

Everything starts with what OpenCTI ingests. In :menu[Integrations], the **Deployed** tab lists the connectors and feeds the platform runs, grouped by type, each with its status and its last activity; the **Available** tab is the catalog to deploy new ones from, filtered by **Connector type** and **Use cases**. The team checks that each source delivers before trusting what the PIRs score ([step 1](/opencti/use/ingest/connectors/)).

### A PIR scores the threats against your priorities :ee[]

A PIR states the question, here "which threats target hospitality in Europe, and France first of all?", as criteria: targeted locations and targeted industries. Its **Threats** tab lists the flagged threats, highest score first. The score is the share of criteria a threat matches, and it explains itself: hover a score to see which criteria the threat matches ([step 2](/opencti/use/analyze/pir/)).

### Reports and a dashboard give the context

:menu[Analyses > Reports] lists the latest reports, and a report's **Overview** names its correlated containers. A custom dashboard, such as the threat landscape of the hospitality sector in :menu[Dashboards > Custom dashboards], shows the reports, the threats that target the sector and the targeted countries in one screen ([step 3](/opencti/use/explore/analysis/), [step 4](/opencti/use/dashboards/)).

### The graph shows how the threats connect

The **Correlation view** of a report's **Knowledge** tab is computed: it draws the report's observables and indicators linked to the other containers that share them. The toolbar sits under the graph; the legend lists the types drawn with the number of entities of each, and a click on a type fades it or brings it back. Pick a hierarchical layout in the toolbar to read the links in the direction of the relationships. To present a report's graph without changing it, filter and pick a layout rather than drag nodes: in the force-directed layout, the positions you drag are saved ([step 5](/opencti/use/analyze/graphs/)).

### Two PIR playbooks hand the scored threats to XTM One :ee[]

When the administrator turns on the PIR playbook sources of the CTEM loop in XTM One, XTM One creates one running playbook per trigger path in :menu[Data > Processing > Automation]:

| Playbook | What it hands over |
| --- | --- |
| **XTM One - Signals - OpenCTI PIR playbook - Relevant new threat or actor - Playbook** | An intrusion set, threat actor, campaign or malware that enters a PIR of the organization, or is updated while flagged in it, at its minimum score or above |
| **XTM One - Signals - OpenCTI PIR playbook - New vulnerability on a running version - Playbook** | A vulnerability a new relationship links to an entity flagged in a PIR: a vulnerability is never flagged in a PIR itself |

Each one has two steps, **Listen PIR events**, then **Send to XTM One**, and its description names the XTM One instance, the path, and that an edit made in OpenCTI is reverted: turn it off in XTM One ([step 6](/opencti/use/automate/playbooks/monitor/)).

### A live trigger hands over the other changes

The **Triggers** tab of the **Notification Center**, the bell icon of the top bar, lists the live trigger **XTM One - Signals - OpenCTI live listener - Trigger**. It listens to creations and updates of the types the loop's live listener sources read, such as vulnerabilities, intrusion sets, campaigns, malware and email addresses, and only those of the sources that are on: a source taken off its path in XTM One takes its types out of the trigger. Other triggers named **XTM One** appear when other parts of the loop are set up, such as the agents of the CTEM loop fleet ([step 7](/opencti/use/automate/notifications/)).

### The CTEM loop records the signal

Each delivery becomes a signal on its trigger path in XTM One, and the scope gate decides it against the inventory: it stays **Unmatched**, goes to the **Watchlist**, or opens or joins a case ([step 8](/xtm-one/use/ctem-signals/)).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 3 of 15: previous, [signals and the three lenses](/workflows/ctem-loop/); next, [the outside lens from OpenAEV](/workflows/ctem-outside-lens/).
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), what XTM One does with the signal next.
- [Check your defenses against the threats you track](/workflows/threat-informed-validation/), the threats of OpenCTI tested in OpenAEV.
- [Automate threat intelligence](/workflows/automate-intelligence/), the playbooks of your own team.
