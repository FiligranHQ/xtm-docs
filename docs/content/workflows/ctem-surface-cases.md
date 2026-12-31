---
title: Turn attack-surface drift and stale assets into cases, in XTM One
description: Follow a host no earlier pass saw and a repository its source no longer sees, from their signals to cases with an owner and a deadline, and a fix that waits for a person.
doc_type: journey
journey: ctem-surface-cases
products:
  - xtm-one
  - openaev
personas: [soc-manager, admin]
owner: docs-suite
last_reviewed: 2026-12-30
---

At the end of this journey, two changes of your attack surface that no vulnerability feed would report are cases: a host on the internet that no earlier pass saw, and an asset that its source stopped seeing long ago. Software flaws are one part of exposure; the attack surface also drifts, and assets age. The outside lens of the CTEM loop of XTM One turns both into signals, the scope gate decides each one by the exposure policy, and the CTEM loop fleet scopes the case and recommends the fix. At **Full human gates**, every fix waits for a person. An administrator can set the remediation decision to **Always runs alone**. A fix that rates an OpenCRQ control capability beyond its case still waits then. So does one whose expected loss is above the **Escalation threshold**, or unknown while that threshold is set, unless it is a pre-approved runbook; with no threshold, the expected loss holds nothing back. At any level but **Full autonomous**, a fix that archives, decommissions or deletes an asset, or that carries preconditions, still waits, whatever that setting. The steps below are the pages to follow, in order; the [outside lens journey](/workflows/ctem-outside-lens/) sets up where these signals come from.

::diagram{id=journey-ctem-surface-cases}

## Who takes part

- **The administrator** of XTM One declares the owned domains and address ranges the outside lens watches, and the age after which an asset is stale (step 1).
- **The SOC manager** reads the signals and the cases, and answers the decisions of the fleet (steps 2 to 5).

## Why it spans two modules

- **XTM One** runs its own outside pass against an internet scanner, reads the inventory once a day for the assets no source has seen for too long, records both as signals, runs the scope gate and keeps the cases.
- **OpenAEV** is a second source of the same paths: an asset it marks as stale reaches the loop through the live triggers XTM One installs in it.

## What you need

- **XTM One**, in either edition, with the CTEM menu, and an inventory fed by its sources: see [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).
- **The outside lens** switched on in the exposure policy, with the owned domains and address ranges, and an attack surface provider: see [Business and exposure policy](/xtm-one/use/ctem-inventory/#business-and-exposure-policy).
- **The CTEM loop fleet** set up and switched on, for the scoping and the recommendation: see [Set up the CTEM loop fleet and switch it on, in XTM One](/workflows/ctem-fleet-setup/). The fleet requires the Enterprise Edition with AI switched on. Without it, the signals still open their cases, and your team scopes them and chooses the fix from the page of each case: see [Work a case without agents](/xtm-one/use/ctem-cases/#work-a-case-without-agents).

## How it unfolds

The story: Grand Meridian Hotels runs its CTEM loop fleet at **Full human gates**. Its exposure policy lists the domains of the group and the address ranges of its booking platform, and its inventory is fed by the cloud account, the device management and the code hosting of the group.

### The outside lens watches what you own

Open :menu[CTEM > Cases], click **Configuration**, then the **Exposure policy** tab. The **Owned domains and outside lens** card holds the domains and address ranges the outside lens watches, its **Pass cadence (hours)**, 24 by default, and **Stale after (days)**, 14 by default: a host or an asset unseen for longer is stale ([step 1](/xtm-one/use/ctem-inventory/#business-and-exposure-policy)).

Open :menu[CTEM > Signals], click **Configuration**, then the **Paths** tab: the **Outside** lens holds the two paths of this journey, **Attack-surface drift** and **Stale or orphaned asset**, next to **New exposure**. **Stale or orphaned asset** lists the attack-surface pass of each provider, the inventory evaluation of XTM One and the OpenAEV listener. **Attack-surface drift** lists the attack-surface pass of each provider, and two sources off by default: a new asset found by an OpenAEV scan, and the runZero sync ([step 2](/xtm-one/use/ctem-signals/)).

### A host no earlier pass saw

The outside pass compares each pass with the previous one. One morning it reads `booking-staging.grandmeridian.example`, a host under an owned domain that no asset of the inventory declares and that no earlier pass saw, answering on 22/tcp with SSH. That is an **Attack-surface drift** signal when every read that saw the host completed in this pass and in the previous one, and the provider does not date the host before the previous pass. Otherwise the host joins the baseline silently. The signal's evidence states the host, its address, its open ports, the provider that read it and the time of the previous pass. The first pass of the lens sets the baseline: it raises no drift, only the new exposures and the stale or orphaned assets it finds against your inventory and policy.

The scope gate then decides the signal by the policy, with no model: a host that reaches a primary asset at or above the scope threshold opens a case, and Grand Meridian's booking platform is **Critical**. A host the gate can only place under an owned domain carries no criticality: it waits on the **Watchlist** instead, as the [exposure gate journey](/workflows/ctem-exposure-gate/#three-signals-three-states) shows. `booking-staging.grandmeridian.example` waits there until the administrator adds it to the inventory as an asset the booking platform runs on. Then select the signal in :menu[CTEM > Signals] and click **Check again**, above the table or under **More actions**: the scope gate decides the signal anew.

A person with **Decide on CTEM cases** need not wait for the inventory: select the signal and click **Open a case**. The dialog says which case opens, or which open case the signal joins, and asks for a **Reason**, kept in the history of the case. The case opens whatever the gate decided, and the signal reads "Case opened by" that person, then the reason. When its host is declared since, or its asset archived at its source, the case sweep proposes the close of such a case instead of applying it, and a person decides.

A host the inventory declares by the time the signal is decided opens no case when its drift records no open port, service or CVE. A declared host that still answers, as here on 22/tcp, opens its case with the record that declares it. A declared host that no inventory source has seen for longer than **Stale after (days)** opens no case either. Its signal is **Discarded** as not relevant, naming the source and the days unseen. A record of the same device ID seen within that age keeps the signal live. A discarded one is decided again once an inventory source sees the host. The scheduled case sweep resolves an open drift case whose every open member is a host declared since and no longer seen exposed: as fixed when newer evidence shows the exposure gone, as not relevant otherwise. A case being validated, or still owing an approved validation, is left to that validation's result. When the case's gate waits for a person, the close is proposed and the person decides; a host the inventory matched on its address alone gets no proposal, and its case stays open ([step 3](/xtm-one/use/ctem-signals/#follow-a-signal-through-the-loop)).

A case resolved as fixed, as not exposed or by its owner's answer stays resolved when a passive lookup, such as an internet scanner's, keeps listing the host's old ports. For 90 days by default after the proof that closed the case, its newest passing validation or else its close, such a sighting opens no case: the signal waits on the **Watchlist**, and the resolved case records it in its history. A case the sweep resolved as not relevant has no such hold. A new port, service or CVE, an active read showing the host open, or a sighting after those 90 days opens a case again.

A new asset found by an OpenAEV scan, once you switch that source on, names an address, never a port: it proves the asset exists, not that anything answers on it. When every rule of the exposure policy lets such a signal through, it reads **Waiting for a port scan** instead of opening a case. XTM One reads the port scans of each OpenAEV simulation or atomic test that finishes, with no agent run, and matches the asset on its OpenAEV ID alone. A port read open decides the signal again, and it opens its case. A scan that counted an open port OpenAEV has not named yet reads **Waiting for port name**: the next read of that scan opens the case, named or not. A scan of at least 1,000 ports over TCP, the default selection of Nmap, that finds none open discards the signal as not exposed, with the number of ports scanned. A FIN scan settles nothing, and neither does a host that was down or a scan cut by a timeout. A discarded signal is still read, less often, so a port opened later decides it again. A web application that answers only on 80 or 443, with no CVE, opens its case at P3 at most.

The title of such a case says what was read on the asset: "Close the exposure of" its name, then the port an active check read open, such as "443/tcp open". A drift case on a host that answers on nothing reads "Check new host", its name and "no open port seen yet"; a port only a passive source reported reads "reported, not confirmed by an active check". The title follows the checks recorded on the case, unless someone set it. A host a source saw answering keeps its opening title, and a declared host keeps its own.

### The fleet scopes the drift and recommends :ee[]

The case opens as "Close the exposure of booking-staging.grandmeridian.example: a host neither declared nor seen by an earlier pass", with its priority and its deadline from the policy. Since the declared host still answers, the next case sweep renames it "Exposure of a declared host", with the host, its record and 22/tcp. The fleet scopes it: the host is a cloud server of the staging platform that none of the inventory's syncs declared. The outside pass only sighted 22/tcp, and a passive sighting proves nothing about the port today. The scoping stays unproven, with 22/tcp listed as unconfirmed. The case is affected only once an active check reads the port open. Its evidence then names the tool, the target, the port and the date. The fleet chooses the route: a one-off check on the validation gate, a scan already running on the host, or a ticket to its owner. Here the fleet asks for a one-off check, the SOC manager approves it, and the check reads SSH open on 22/tcp.

Its remediation decision then recommends restricting SSH to the administration network, with the effect of each option and what stays exposed if nobody acts. When the fleet gives the steps of an option, the option shows them, or names the pre-approved runbook it matches: the person reads who applies the fix, and whether it needs a ticket, before choosing. A port closure is offered only for a port an active check read open, and an active check re-tests it. A remediation decision resting on the passive sighting alone is cancelled with that reason, and a missed deadline never files one. The decision waits for a person ([step 4](/xtm-one/use/ctem-cases/#follow-the-ctem-loop)).

### An asset nobody sees any more

Once a day XTM One reads the inventory as it stands. An asset whose source has not seen it for longer than **Stale after (days)** is **unseen**; an asset written by a sync that no longer exists is **orphaned**. Both are **Stale or orphaned asset** signals. An asset with a lifecycle tag, `archived`, `decommissioned` or `retired`, has ended rather than gone stale: it raises neither. An age proves an absence only when the sync looked for the asset since: an asset whose sync failed its last run, runs **Once**, is off or is late is held apart, since its age is the sync's, not the asset's. So is an asset its source named in a finding or a signal within that age. A signal raised while nobody looked for the asset, or on an asset its source named since, is discarded, and a case made only of such signals closes, unless a person opened it: its close is then proposed.

Staleness is judged per device. A record that a later record of the same EDR replaced, when the computer was enrolled again, raises nothing on its own, whatever its age: the current EDR record of its asset is the one judged. An unseen record raises nothing when another record of the organization carries the same device ID and was seen within **Stale after (days)**, from any source: the same machine renamed, or enrolled again under a new source ID. That match is on the device ID alone, never on a hostname or a MAC address.

At Grand Meridian, a code repository of the booking application has not been seen by its source for more than 500 days, and it is still tied to the product code of the booking platform. The signal opens its own case, "Decommission" and the repository's name, with a CTEM owner and a deadline like every case.

### Prove it before archiving it

Staleness alone proves nothing: the repository may be unmaintained, gone, renamed or transferred, or its source may have stopped reporting it. The fleet writes the case affected or not affected only after reading the asset's source: still there and unmaintained, or gone. The inventory's own record of the asset is not such a read. When no tool of the fleet, on any of its members, reads that source, the verdict stays unproven. The fleet then asks for the fact with an evidence request on the case. An option that archives, decommissions or deletes an asset is irreversible. It carries the precondition that the asset's existence and state are confirmed at its source. The fleet does not recommend it while the verdict is unproven. Here, scoping confirmed the repository is unmaintained: the fleet recommends archiving it once engineering confirms nothing still builds from it, and waits for the go ([step 5](/xtm-one/use/ctem-cases/#follow-the-ctem-loop)).

An asset archived at its source closes its own cases: when every record of the asset carries a lifecycle marker such as `archived`, the scheduled case sweep resolves its cases as not exposed and cancels their open decisions, once every open member of a case is such an asset. A case whose chosen option carries preconditions, as the archive here does, stays open for a person to close.

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 13 of 15: previous, [autonomy](/workflows/ctem-autonomy-medium/); next, [your own program](/workflows/ctem-own-program/).
- [See your attack surface from the outside, with OpenAEV and XTM One](/workflows/ctem-outside-lens/), where these signals come from.
- [Read how the CTEM loop gates each signal, in XTM One](/workflows/ctem-exposure-gate/), why a drift opens a case or waits.
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), what the loop does with a case once a person decides.
