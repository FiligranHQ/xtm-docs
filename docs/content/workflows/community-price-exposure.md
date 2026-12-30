---
title: Put a price on your exposure
description: Take an empty OpenCRQ to its first risk scenarios priced in money, then compare a treatment plan with the loss it removes, with the Community Edition.
doc_type: journey
journey: community-price-exposure
products: [opencrq]
personas: [risk-manager, executive]
owner: docs-opencrq
last_reviewed: 2026-12-30
sidebar_position: 82
---

At the end of this journey, you can say what a cyberattack would cost your company in a year, and which measure removes the most of that loss. OpenCRQ asks who you are, what an attacker can reach, who attacks, what defends and what a loss costs, then prices your first risk scenarios in money. A risk manager drives it, with the Community Edition of OpenCRQ: no step needs a license. The steps below are the pages to follow, in order.

::diagram{id=journey-community-price-exposure}

## Who takes part

- **Risk managers** drive the journey, from the company's profile to the treatment plan.
- The security team gives the size of the estate and how strong the controls are (steps 3 and 5).
- The finance team gives the revenue, the margin and the cost of downtime (step 6).
- **Executives** set the yearly loss the company accepts (step 7) and choose what to fund (step 10).

## Why every answer counts

A price is only as good as what it rests on. OpenCRQ simulates attacks on the estate you declare, by the threats you bring in, against the controls you assess, and turns what gets through into money with your financial figures. Leave a part empty and the price is wrong in a known direction: with no company profile and no estate, every scenario reads $0; a control left unassessed counts as absent, so the loss is overestimated. How the simulation works is in [How OpenCRQ quantifies risk](/opencrq/concepts/how-risk-is-quantified/).

## What you need

- **OpenCRQ**, with the Community Edition, connected to an XTM One, which signs people in. See [Deploy the XTM platform](/workflows/deploy-the-suite/).
- An account that is a member of the tenant: answering the steps needs no other capability. **Manage Security** switches the default threats on and sets up a connector.
- An idea of your figures: revenue, margin, number of employees, workstations and servers. A range is enough to start.
- Nothing else to connect: OpenCRQ comes with default threats derived from MITRE ATT&CK. If you run OpenCTI and OpenAEV, they can feed it, also without a license.

## How it unfolds

The story: Grand Meridian Hotels runs hotels in France and Spain. After Velvet Harbor copied guest records, its risk manager must tell the board what the next breach would cost.

### Say who you are and what you run

The risk manager opens **Get started** ([step 1](/opencrq/use/get-started/)), sets the sector, the countries and the size, which decide how often a company like this one is attacked ([step 2](/opencrq/use/get-started/company/)), and declares how many workstations, servers and accounts it runs, without importing a single asset ([step 3](/opencrq/use/get-started/assets/)).

### Say who attacks and what defends

The default threats of OpenCRQ bring the attacker groups and their techniques ([step 4](/opencrq/use/get-started/threats/)). The security team says how strong each control is ([step 5](/opencrq/use/get-started/defenses/)).

### Say what a loss costs

The financial figures turn an incident into an amount ([step 6](/opencrq/use/get-started/finances/)), and the tolerance says which yearly loss the company accepts ([step 7](/opencrq/use/get-started/tolerance/)).

### Price it

The risk manager picks what the company protects, such as the customer data ([step 8](/opencrq/use/get-started/protect/)). OpenCRQ suggests the scenarios that reach it, such as ransomware or data theft, creates the ones picked and prices them: each shows its expected annual loss, and the range around it ([step 9](/opencrq/use/get-started/scenarios/)).

### Decide

A treatment plan groups the controls to improve. OpenCRQ prices the scenarios again as if it were done, and sets the loss it removes against what it costs ([step 10](/opencrq/use/decide/treatment-plans/)).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## With the agents

The same work with the Enterprise Edition: **Ask Ariane** answers in OpenCRQ why a price moved, and the agents of XTM One read what OpenCRQ knows as they work your exposure. See [Read the true risk of your exposure in money](/workflows/ctem-true-risk-in-money/).

::try-enterprise[Ask an agent why a price moved, and let the agents of XTM One weigh your exposure with it.]

## Where to go next

- [Test your defenses with a first simulation](/workflows/community-first-simulation/), to replace an assumed control with a tested one.
- [Track the threats that target your organization](/workflows/community-track-threats/), to price your own threats instead of the default ones.
