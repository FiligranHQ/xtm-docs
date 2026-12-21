---
title: From signal to fix with the CTEM loop
description: Follow one exposure through the CTEM loop of XTM One, from its signal to the case, the decisions, the Jira ticket, the OpenAEV validation, the Defender XDR detection and the OpenCRQ price.
doc_type: journey
journey: ctem-loop
products:
  - xtm-one
  - openaev
  - opencrq
personas: [soc-manager, validation-engineer, risk-manager]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, an exposure that reached your estate is fixed, tested and priced, and every step of it is on record. Continuous threat exposure management (CTEM) runs as a loop in XTM One: a signal names a change in your exposure, the scope gate decides whether it matters, a case tracks the one fix that closes it, and the agents of the CTEM loop fleet prepare each step. At **Full human gates**, the level the loop ships at, a person decides each step that writes outside XTM One. Jira carries the ticket, OpenAEV proves the fix, an EDR such as Microsoft Defender XDR receives the detection, and OpenCRQ prices what the case could cost and what the fix removes. The steps below are the pages to follow, in order.

::diagram{id=journey-ctem-loop}

## Who takes part

- **The administrator** of XTM One sets up the CTEM loop once, chooses its sources and its human approval level, and connects Jira, OpenAEV, OpenCRQ and Defender XDR (steps 1, 3 and 5).
- **The SOC manager** follows the signals and the cases, and answers the decisions of the loop (steps 1, 2 and 4).
- **The validation engineer** owns the OpenAEV scenario that proves the fix (step 6).
- **The detection engineer** of the SOC reviews the rule the loop deploys, and its rollback (step 7).
- **The risk manager** keeps the OpenCRQ scenarios and treatment plans the decisions read (step 8).

## Why it spans several modules

Each part of the loop lives where its data is:

- **XTM One** records the signals, runs the scope gate, keeps one case per fix with its severity and its service-level agreement (SLA), runs the CTEM loop fleet, and asks a person before each gate.
- **Jira**, or the case management system a ticket behaviour of the cases names, carries the ticket the people who fix work from, with a link back to the case.
- **OpenAEV** runs the scenario that proves the fix on the case's assets, and its expectations score each step.
- **Microsoft Defender XDR**, or another integration bound to the fleet, receives the change the loop applies in production: a custom detection rule, with the way to roll it back.
- **OpenCRQ** prices the risk: the expected loss each remediation option starts from and ends at, and the treatment plan the decision records.

Every module also feeds the loop from its own side: OpenCTI pushes what changes in the threat landscape, OpenAEV what its tests prove, and OpenCRQ what the risk costs. The tools the organization already runs feed it too, through their integrations: Wiz, Tenable, GitHub and Aikido among them. The **Configuration** button of the **Signals** list opens **Signals configuration** on its **Overview**: the **Sources** tab lists the integrations added as sources, each with its **Signals (30 days)** beside its **Findings (30 days)**, the **Paths** tab the trigger paths with the sources each one routes, and the **Destinations** tab the modules the findings are pushed to. Each source and each trigger path opens a page of its own. Everyone who reads the signals sees them; only an administrator adds, pauses or removes a source.

A list of vulnerabilities alone does not say which one to fix first, who fixes it, or whether the fix worked. In the loop, the scope gate keeps what lands on your primary assets, the case keeps the fix and its proof together, and at **Full human gates**, the level the loop ships at, each step that writes outside XTM One waits for the person who owns it.

## What you need

- **XTM One** in XTM One mode, with the CTEM menu. Reading signals and cases needs a role with **View CTEM signals** and **View CTEM cases**, which every account gets by default. Deciding needs **Decide on CTEM cases**, the capability of the built-in `CTEM Operator` role that the `CTEM Operators` group carries, or an administrator account. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- **An inventory** of your assets, primary assets and software in :menu[CTEM > Inventory]: the scope gate weighs each signal by them. See [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).
- **The agents of the loop** need the Enterprise Edition with AI switched on. Signals and cases work without AI.
- **OpenCTI and OpenAEV** registered with XTM One for the signals and the validation, **OpenCRQ** for the money, and a **Jira** and a **Microsoft Defender** integration for the ticket and the detection. See [Connect the modules to each other](/deploy/configure/connect-modules/).

## How it unfolds

The story: on 13 April 2026, OpenCTI reports CVE-2024-3400 on Example Edge Gateway, the gateway of Grand Meridian Hotels' Paris data center, host `edge-gw-01.paris.example.com`. Hélène Marchetti, the CISO, runs the CTEM loop of XTM One at **Full human gates**; Julien Bernard of the SOC answers its decisions.

### A signal reaches the scope gate

A signal is a change in your exposure, recorded on a trigger path by its source: **New vulnerability on a running version** from OpenCTI, **Relevant new threat or actor**, **Attack-surface drift**, **Stale or orphaned asset**, **Control or evidence decay**, and the other trigger paths of the **Paths** tab of **Signals configuration**. The scope gate then decides each signal. A signal whose subject your inventory does not hold, or whose running version nobody verified, stays **Unmatched**, to validate: an AI agent's vulnerability signal that names a host but no running version stays there too, known exploited or not. A signal whose decision needs an OpenCTI read stays **New** while OpenCTI does not answer, with "Waiting for reconcile". The scope gate reads it again 5, 10, 20, 40 then 80 minutes apart, then every 80 minutes until OpenCTI answers. Meanwhile, the **Signals** page says **OpenCTI is not answering** above the list, with how many signals wait and since when. A signal too slow to decide counts one attempt and goes behind the others, so it never holds the queue. Some signals your inventory does not hold go elsewhere: a GitHub signal on a fork or an archived repository, which the asset sync never imports, is **Discarded**, and a third party no primary asset depends on goes to the **Watchlist**. One that a test verdict or another signal contradicts, that the policy excludes, or whose assets all run the product at a version at or above the fix of its CVE, is **Discarded**. So is a signal about a host no inventory source has seen for longer than **Stale after (days)** of the outside lens, 14 by default, unless it is a **Blind spot or coverage gap**, **Stale or orphaned asset** or **Control or evidence decay** signal: it is decided again once a source sees the host. One the prioritization policy holds back goes to the **Watchlist**: below its scope threshold, **High** by default, under its severity, CVSS or EPSS floors, without the internet exposure it requires, or under an accepted risk. A signal that brings nothing new to a fix already settled goes there too, on the key of a case closed as not relevant to your organization or of a case a person closed by decision: known exploited, a match with a priority intelligence requirement (PIR), a proof of exploitation, a CVSS rise of 1.0 or an EPSS rise of 0.1 counts as new. On a case closed by decision, so does a subject that was not one of its members, or a fixed version none of its members recorded. A signal on a device a person accepted as a risk for that CVE or fix goes to the **Watchlist** as well, until the acceptance ends. On a case accepted as a risk for all its devices, a member's later signal goes there too, unless it brings one of the new facts above. A fixed version is not one there: the risk was accepted with the fix known. The others open or join their case, **Case opened**. While case opening is off, they stay **Confirmed**, and so do the signals past the 10 new cases XTM One opens a minute by default, until a later pass opens their cases. An upgrade signal that names no CVE, no affected range and no fixed version leaves nothing to install: it goes back to **Unmatched**, to validate. The CVE-2024-3400 signal lands on the Paris gateway, of criticality **Very high**: its state reads **Case opened** ([step 1](/xtm-one/use/ctem-signals/)).

### One case per fix, worked in order

A case gathers every issue one fix closes: here, "Upgrade Example Networks Example Edge Gateway to a fixed version". The scope gate gives the case its loop severity, P1 to P3, from the criticality of what it reaches and how sure the exposure is: proven by a test, listed as known exploited, or seen by three lenses counts most, then two lenses, then one. A **New vulnerability on a running version** case whose primary asset the scope gate links by inference only, with nothing that proves the exposure, opens at P2 at most. The prioritization policy gives each severity its SLA: by default 24 hours for P1, 72 hours for P2 and 30 days for P3. When the loop catches up the open cases nobody works yet, it takes them P1 first, then the soonest SLA ([step 2](/xtm-one/use/ctem-cases/)).

A case is one fix. It holds one device only when the fix is that device's own, such as restoring its coverage. A per-device patch case whose signals name one CVE, or one named fix for several CVEs, is folded into the case of that CVE or fix by the next sweep. A device signal that names one CVE joins the case of that CVE, and devices that need the same named fix for several CVEs meet on one case of that fix, each device a member. An upgrade case takes in a signal only when one of the signal's assets runs the product of the case. Otherwise the signal reads **Waiting for a case**, and joins the case once one of its assets is seen running the product. A signal that brings the same CVEs on the same assets from the same source as an open member adds a sighting to that member instead of a second member. On a case with more than 2,000 open members from that source, only the 2,000 oldest are compared, so the signal may join as a member of its own. Two findings on one asset that name no CVE and no identifier of their source are two signals when their evidence names different ATT&CK techniques, or else different titles: a credential dump and a blocked destination on one host never share a signal. A finding an AI agent or a person records again with another summary keeps its first summary. The case it belongs to notes the change in its history, "signal re-seen with changed evidence: check whether a different finding joined this case". When that case is closed, the signal goes back to the scope gate instead, which decides it anew.

A decayed control is one case per control, or per the fleet-wide fix that restores it, with every failing device as a member. Each read of the control's source brings the members in step: a device the read no longer lists closes with the read as its reason, one it lists failing again reopens, and a newly failing device joins the case. A **Blind spot or coverage gap** or **Control or evidence decay** signal whose own fix no open case holds joins the oldest open control or coverage case that already works its primary asset, else one of its asset groups, instead of opening a case of its own. A fleet-wide roll-up case never takes it this way, and neither does an asset group of more than 500 records.

A patch case whose every member the inventory reads as not affected, or as unseen past the stale threshold, closes as not relevant. It closes this way only when every open member is a signal. A case that resolves only on a passing re-test, or whose chosen remediation option names preconditions for its owner, stays open. A member stays exposed while its source still reports the finding open. An inventory that does not see the product never makes a member not affected when the member's own signal reports a running version. That signal also counts as a sighting, so a stalled inventory sync never makes the member stale. An open evidence request about a host outside the members keeps the case open. When the closing gate waits for a person, a close that rests on a stale member is proposed to that person instead. When cases are merged, the surviving case keeps its own phase and takes the most urgent severity among itself and the merged cases, with the earliest SLA among the cases at that severity; a case a split creates takes the priority of the issues it moves. When a merged duplicate was waiting for a remediation decision, its card ends with the merge: the surviving case's open remediation decisions are withdrawn, except one a run is working on, and the loop files one decision naming every member again. Answers already given are kept.

### Set up the loop and choose what waits

Hélène runs **Set up the CTEM loop**: the organization context, the modules, the security stack (the integrations of each capability), the gates and autonomy, what the fleet will do, and the enable step, whose review names as whom the loop acts in each module before it switches the automations on. Nothing runs before that last step ([step 3](/xtm-one/build/fleets/)).

The human approval level of the fleet decides which gates wait for a person. The loop ships at **Full human gates**, and that is the level to start with:

| Gate | Full human gates | Medium |
| --- | --- | --- |
| Close a case at scoping as not relevant | Waits | Runs alone, recorded |
| Validate: create or launch an OpenAEV scenario or atomic test | Waits | Waits |
| Review the threat package in its OpenCTI draft | Waits | Runs alone, recorded |
| Decide the remediation option and record it in OpenCRQ | Waits | Waits |
| Mobilize: tickets, owners notified, change handed over | Waits | Waits |
| Apply a change on production through an integration, with its rollback | Waits | Waits |
| Accept a residual risk beyond the policy cap | Waits | Waits |
| Close a case without a passing re-test | Waits | Waits |

At **Medium**, the low-impact gates run alone and the others wait, and the case history marks each step that ran alone validated by policy. A gate set to **Always waits** or **Always runs alone** keeps that setting at every level. The level goes from **Full human gates** through **Medium** and **Low** to **Full autonomous**. Only an administrator moves it toward less approval; whoever manages the fleet can add approval back.

Even where closing at scoping runs alone, an AI agent of the loop does not close a case as not relevant when the case's newest scoping verdict is proven affected. Nor does it when the relevance score sits below the bar but a fact no source could read might still lift it to the bar. The agent keeps the case in analysis with an evidence request for each fact it could not read, or files the decision for a person. Once a person has answered a gate of the case, the close goes through, and a person's own close is never held this way.

### A person decides

A gate that waits is one decision, which reaches the people it waits for in the notification bell, and as a Microsoft Teams card or an email when the loop sends one. Every gate of a case waits for the owner of the case, whoever the agent that filed it named. An owner who cannot decide hands it to the deciders of the owning team, else to the **Decision fallback**, else to the CTEM Operators ([Choose who decides when the owner cannot](/xtm-one/use/ctem-cases-configuration/#choose-who-decides-when-the-owner-cannot)). The card gives the question, its context, opened by the case's severity, the options with what each one does, the recommended option, and the deadline, the case's SLA. When the agent's context does not say what happens without an answer, the card adds "If nobody answers, nothing runs and the case waits for this decision." When a decision waits for a group, the first member to answer decides. A person usually gets one open decision per case: another card about the case that waits for a person, such as an SLA briefing or a drafted rule, folds into the decision already open on it, whichever was filed first. Some cards stay their own: an OpenAEV execution failure and its repair, a card the loop re-filed from an ended decision, and a drafted rule on a technique the decision's changes do not name. A decision that fixes a defect of a rule, or removes a duplicate detection change, takes in no card. When that decision ends, a drafted change its answer did not decide comes back on a card of its own, with the question and options it was filed with, once per case: a change the case has already applied is never asked again. A step the loop holds behind another work item, such as a hold, another member's decision or a gate, goes on by itself once that item ends or is cancelled. The fleet's automation "Work item released" then runs the step, one item of a case at a time, or closes the item with why it no longer applies. A validation launch first checks the case's validations and the scenario's last run, so it never runs twice. A step that still cannot finish stays blocked, with its reason. On a loop already on, this automation is on after the upgrade, as the same user as "Case opened or reopened". On a case whose exposure is not confirmed and whose relevance is below the bar, a mobilize card is a conditional suggestion: its context starts with "Exposure not confirmed", and it asks to check before changing anything. Julien opens the remediation decision of the gateway case: the recommended option upgrades the gateway, and its effect line gives its cost and the expected loss before and after ([step 4](/xtm-one/use/decision-links/)).

### The ticket carries the fix

Mobilize opens the ticket the **Tickets behaviors** set, on the **Response** tab of the **Configuration** of :menu[CTEM > Cases]: a **Default** and one behaviour per team. The assets of a case go to the behaviour of the team that is their CTEM owner, else to the behaviour of the team that owns the case, else to the **Default**, and each behaviour opens one ticket for the case in its **Ticketing integration** and **Ticketing project**. Until an administrator sets the integration of the **Default**, it opens none and those cases stay in XTM One. The ticket carries the fix, the due date, the labels and the priority mapped from the case severity. Its description is formatted text in the same sections on every tracker: "Why", "Steps", the affected assets, "Done when" and "Links", with the link "Open the case in XTM One". Once a team behaviour opens tickets, the assets of every ticket are listed by owner, the first 50 in the description, each one the inventory holds linked to its page in XTM One. Past 50, the ticket says how many more there are and attaches them all as a CSV file, or adds them in a comment on a tracker without attachments. Jira shows the formatting, ServiceNow the same text without it. A second run finds the same ticket again instead of opening another. A ticket several open cases follow carries one section per case, and a case that ends leaves it to the others without moving its status. By default P1 maps to the Jira priority Highest; Grand Meridian maps P1 to Blocker in the **Priority by severity** of its **Default** behaviour ([step 5](/xtm-one/administer/organization-profile/)).

### OpenAEV proves the fix

The validation decision names the scenario, its targets and what it will run on them. A case of at most 50 assets offers its own assets and the validation sample group of each platform they run. When the card has room, it adds "Run on another scope", where the person types the assets or the group to run on. The card recommends the sample only when it covers every platform the case's assets run, else the case's own assets. It names each sample group it leaves out and why, and each case asset left out because its OpenAEV executor is inactive. A broader case offers the asset groups the scenario targets, the validation sample group of each platform, or a set the person names. An answer that closes the case but whose words ask for another scope is recorded, not applied, until the person gives it again. A validation decision on a case that holds assets never targets a host outside them: that host is brought into the case first, or gets a case of its own. A payload that checks a vulnerability needs a finding parser of type CVE: the CVE finding it reports settles the expectation. A conclusive passing re-test resolves the case; a pass that proves nothing is recorded inconclusive and the case keeps its state. On an upgrade case like this one, only a check that reads the fixed version, or a re-scan by the source, resolves it. A pass that proves only a mitigation moves the case to **Mitigated, watching**. A failing re-test sends it back to remediation ([step 6](/openaev/use/simulations/)).

### The detection reaches production, with its rollback

A change in production is its own gate. Once Julien approves it, the loop deploys a custom detection rule through the Microsoft Defender integration and records it on the case as an applied change: the integration, the kind, what was pushed, the identifiers Defender returned, and the rollback. A change without its rollback is refused. The applied change moves the case to remediation, unless the case waits on an open gate. A detection rule never closes an upgrade case: a re-test that reads the fixed version does, or a person who approves closing it without a passing re-test ([step 7](/xtm-one/build/integrations/)).

### OpenCRQ prices the case and its treatment

Every cost and expected loss a remediation option gives is read from OpenCRQ, and names the scenario, what-if or treatment plan it came from; a figure without its source is refused. Pricing never holds the decision back: when the case already holds a risk read with an expected loss before and after on one scenario, that pair prices the recommended option; when no risk read is on the case, the options without figures say "risk step skipped". OpenCRQ prices in the currency of its tenant, USD by default. The decision is recorded in OpenCRQ as a treatment plan, attached to the case in its **Treatment plan** card, and OpenCRQ prices the plan again once its controls move ([step 8](/opencrq/use/decide/treatment-plans/)).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 2 of 15: previous, [the platform and the loop](/workflows/ctem-command-center/); next, [threats from OpenCTI](/workflows/ctem-threat-informed-defense/).
- [Run a CTEM cycle across the platform](/workflows/ctem-cycle/), the cycle in OpenCRQ that scopes the business and funds the plans.
- [Check your defenses against the threats you track](/workflows/threat-informed-validation/), the validation stage on its own.
- [Prove a threat against your defenses with the CTEM fleet](/workflows/ctem-threat-validation/), the fleet building, running and re-testing the scenario of a threat case.
- [Follow the decisions waiting on cases](/xtm-one/use/governance/#follow-the-decisions-waiting-on-cases).
