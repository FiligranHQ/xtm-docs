---
title: Run a CTEM program without a license
description: Scope what you run, read the signals that reach it, open a case for each exposure to fix, price it, test the fix and close the case on its evidence, with the Community Edition.
doc_type: journey
journey: community-ctem-program
products: [xtm-one, opencti, openaev, opencrq]
personas: [soc-manager, cti-analyst, risk-manager]
owner: docs-suite
last_reviewed: 2026-12-31
sidebar_position: 79
---

At the end of this journey, your team runs continuous threat exposure management (CTEM) from end to end: an exposure is found, weighed, priced, fixed, tested, and closed with its evidence. XTM One holds the inventory, the signals and the cases, OpenCTI says who targets you, OpenCRQ says what the exposure could cost, and OpenAEV checks the fix. People do the work and take every decision, with the Community Edition of the four modules: no step needs a license. The steps below are the pages to follow, in order.

::diagram{id=journey-community-ctem-program}

## Who takes part

- **The administrator** connects the modules, fills the inventory and says how critical each asset is (steps 1 and 2).
- **CTI analysts** read the threats behind a signal (step 3).
- **The SOC manager** reads the signals, opens the cases, has each one fixed, closes it and follows the trend (steps 4, 5, 7, 9 and 10).
- **Risk managers** price what a case could cost (step 6).
- **Security validation engineers** test the fix (step 8).

## Why criticality comes first

XTM One opens a case on its own when a signal touches something important enough: **High** or above, by default. It weighs the signal by the criticality of the assets, the primary assets and the risk scenarios it touches. An asset can arrive from a sync with an unknown criticality. While your inventory says nothing about what matters, almost every signal stays on the watchlist and **Cases** stays empty. So set the criticality of your main assets before you expect a case.

You do not have to wait for the inventory to be complete. When a signal matters to you, open its case yourself, even from the watchlist: your reason stays in the history of the case. What the scope gate weighs is in [How cases are built](/xtm-one/use/ctem-cases/#how-cases-are-built).

## What you need

- **XTM One**, **OpenCTI**, **OpenAEV** and **OpenCRQ**, with the Community Edition. See [Deploy the XTM platform](/workflows/deploy-the-suite/). XTM One also runs with only some of them: the steps of a module you do not have are left out.
- The administrator role in XTM One for the first two steps, and **Decide on CTEM cases** for the people who open, work and close the cases. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- A Jira, ServiceNow or GitHub project if you want tickets. Without one, the cases stay in XTM One.

## How it unfolds

The story: Grand Meridian Hotels has no AI agent and a small security team. A penetration test finds the remote desktop port of a front-desk workstation open to the internet, the same week a vulnerability is published on the software of the front desks.

### Say what you run and what matters

The administrator connects OpenCTI, OpenAEV and OpenCRQ to XTM One ([step 1](/deploy/configure/connect-modules/)), then feeds the inventory from them ([step 2](/xtm-one/use/ctem-inventory/)). The front-desk workstations arrive with an unknown criticality. The administrator selects them, clicks **Update** and sets their **Criticality** to **High**, then does the same for the servers of the booking platform. XTM One checks again the signals it held for these assets, and opens their cases a few at a time.

### See what reaches you

An analyst reads in OpenCTI that Velvet Harbor targets hotels, and by which techniques ([step 3](/opencti/use/explore/threats/)). In XTM One, the SOC manager reads the signals of the week, and why each one opened a case or stayed on the watchlist ([step 4](/xtm-one/use/ctem-signals/)).

### Open the cases

The vulnerability of the front desks now has its case. Another signal stays on the watchlist, below the threshold, but the SOC manager wants it fixed: they select it and click **Open a case**. Signals with the same fix share one case. See [Open a case from signals](/xtm-one/use/ctem-signals/#open-a-case-from-signals).

The open port came from no source. The SOC manager opens its case from the **Cases** page, with a title, a priority, the workstation and a reason ([step 5](/xtm-one/use/ctem-cases/)). See [Open a case by hand](/xtm-one/use/ctem-cases/#open-a-case-by-hand).

### Weigh and fix

The risk manager reads in OpenCRQ what a theft of guest records would cost, to say which case comes first ([step 6](/opencrq/use/quantify/risk-scenarios/)). The SOC manager opens the case, clicks **Start**, then **Open a ticket**: the ticket opens in the project the administrator chose for the IT team ([step 7](/xtm-one/use/ctem-cases-configuration/)).

### Prove it and close

Once the change is made, the validation engineer replays the attack on the workstation in OpenAEV ([step 8](/openaev/use/simulations/)). The attack is prevented. On the case of the open port, the SOC manager clicks **More actions**, then **Record a validation**. They pick **The test passed** and give the simulation as the reference: the case closes ([step 9](/xtm-one/use/ctem-cases/)).

The case of the vulnerability closes on another proof, **The fix is installed**, checked on every workstation: a passing test does not show that the update is there. If a fix has to wait, the SOC manager accepts the risk instead, for 90 days at most, and the case comes back on that day. See [Work a case without agents](/xtm-one/use/ctem-cases/#work-a-case-without-agents).

### Start again

The home dashboard shows how the exposure moves from one week to the next, and which cases are late ([step 10](/xtm-one/use/dashboard/)).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## With the agents

The same work with the Enterprise Edition: the agents of the CTEM loop fleet read each signal, weigh it, prepare the fix, the ticket and the test, and hand you the decisions. See [From signal to fix with the CTEM loop](/workflows/ctem-loop/).

::try-enterprise[Have a fleet of agents work each exposure from its signal to its tested fix, and keep the decisions.]

## Where to go next

- [Track the threats that target your organization](/workflows/community-track-threats/), to feed the program with your own intelligence.
- [Test your defenses with a first simulation](/workflows/community-first-simulation/), to prepare OpenAEV for step 8.
- [Put a price on your exposure](/workflows/community-price-exposure/), to prepare OpenCRQ for step 6.
