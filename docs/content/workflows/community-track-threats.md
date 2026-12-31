---
title: Track the threats that target your organization
description: Bring threat intelligence into OpenCTI, read who targets your sector, get alerted when it changes, work it as a case and feed your security tools, with the Community Edition.
doc_type: journey
journey: community-track-threats
products: [opencti]
personas: [cti-analyst, soc-analyst]
owner: docs-opencti
last_reviewed: 2026-12-30
sidebar_position: 80
---

At the end of this journey, you know which threats go after your organization, you hear about it when they change, and your security tools block what they are known for. Your sources feed OpenCTI on their own, you read the threats that target your sector, you work what concerns you as a case, and OpenCTI publishes the indicators to your tools. A cyber threat intelligence (CTI) analyst drives it, with the Community Edition of OpenCTI: no step needs a license. The steps below are the pages to follow, in order.

::diagram{id=journey-community-track-threats}

## Who takes part

- **Platform engineers** run the connectors of your sources next to OpenCTI (step 1).
- **CTI analysts** read the threats, set the alerts and open the cases (steps 2 to 5).
- **SOC analysts** receive the alerts, work the cases and read the indicators in their tools (steps 4 to 6).

## Why it starts from your sector

A platform that imports several sources soon holds more threats than a team can read. Your sector and your organization are the filter: an intrusion set that targets them comes first, whatever its fame. OpenCTI keeps that link as a relationship, with its source and its dates, so you can check why a threat is on your list and take it off when the evidence is old. How the types connect is in [Explore threats](/opencti/use/explore/threats/#how-opencti-represents-a-threat).

## What you need

- **OpenCTI**, with the Community Edition. See [Deploy the XTM platform](/workflows/deploy-the-suite/).
- A host that runs Docker for the connectors, and the API key of each source that asks for one. With the Community Edition you run the connectors yourself: deploying them from the catalog of OpenCTI needs a license.
- The capabilities, by their label in OpenCTI's role editor: **Access knowledge** to read the threats and to create your own triggers, **Create / Update knowledge** to work a case, and **Manage data sharing** to publish a feed.

## How it unfolds

The story: Velvet Harbor lures hotel staff with a fake booking request for the European Hospitality Summit 2026. An analyst of Example CERT watches the hospitality sector for Grand Meridian Hotels.

### Bring the intelligence in

The platform engineer runs one connector per source, each with its own user, so that everyone can tell what each source wrote ([step 1](/deploy/integrations/manual/)). The connectors then import on their schedule.

### Find the threats that target you

The analyst opens the hospitality sector and lists everything that targets it: Velvet Harbor is there ([step 2](/opencti/use/explore/entities/)). Its page says whom else it goes after, which malware it uses and which techniques it relies on, and what the attribution rests on ([step 3](/opencti/use/explore/threats/)).

### Hear about it, and act

A live trigger on Velvet Harbor alerts the duty analyst when it changes, in the platform or by email ([step 4](/opencti/use/automate/notifications/)). When a member hotel reports the lure, the analyst opens an incident response, puts the evidence in it and splits the work into tasks ([step 5](/opencti/use/analyze/cases/)).

### Pass it to your tools

A live stream or a CSV feed publishes the indicators to the SIEM and the firewall, and each tool stays in sync with what the analysts change ([step 6](/opencti/use/share/feeds/)).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## With the agents

The same work with the Enterprise Edition: a playbook filters and enriches what comes in, and an XTM One agent reads it, writes the weekly brief and hands you what needs a decision. See [Put XTM One agents to work on your intelligence](/workflows/ai-assisted-intelligence/).

::try-enterprise[Have agents read, sort and summarize your intelligence, and playbooks act on it, under your governance.]

## Where to go next

- [Test your defenses with a first simulation](/workflows/community-first-simulation/), to check whether you would stop the threats you found.
- [Put a price on your exposure](/workflows/community-price-exposure/), to say what they could cost.
