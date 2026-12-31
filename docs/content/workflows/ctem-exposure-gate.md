---
title: Read how the CTEM loop gates each signal, in XTM One
description: Read the exposure policy the loop applies, then follow signals through the gate on the Signals page, with the state each one reaches and why.
doc_type: journey
journey: ctem-exposure-gate
products:
  - xtm-one
  - opencti
personas: [soc-manager, admin]
owner: docs-suite
last_reviewed: 2026-12-06
---

At the end of this journey, you know why one signal opens a case and another waits. Every signal the CTEM loop of XTM One records meets two things: the exposure policy of your organization, which says what deserves a case, and the context of your organization, which says what you run and what it serves. The gate between them is a set of rules, not a model: the same signal against the same policy and context always gets the same state, and that state always says why. The steps below are the pages to follow, in order; the [organization context journey](/workflows/ctem-organization-context/) fills the context, and the [CTEM loop journey](/workflows/ctem-loop/) takes a case from there to the fix.

::diagram{id=journey-ctem-exposure-gate}

## Who takes part

- **The administrator** owns the exposure policy and is the only one who changes it (steps 1 and 2).
- **The SOC manager** reads the signals, the state each one reached and why, and asks an administrator to add to the inventory what the loop could not match (steps 3 and 4).

## Why it spans two modules

Each part lives where its data is:

- **OpenCTI** holds the threats and the vulnerabilities: a relevant threat or a new vulnerability reaches the loop from it as a signal, with its scores.
- **XTM One** holds the exposure policy, the inventory and the gate, records the signals of every lens and opens the cases.

## What you need

- **XTM One**, in either edition: the gate and the signals call no model, so they run in the Community Edition too. You need an account that reads CTEM data: an administrator, or a member of a group with a CTEM right. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- **OpenCTI** connected to XTM One, with its signal sources on: see [Choose the sources of each signal type](/xtm-one/use/ctem-signals/#choose-the-sources-of-each-signal-type).

## How it unfolds

The story: Grand Meridian Hotels, a hotel group with a public booking site and offices across Europe, runs the CTEM loop of XTM One. Its SOC manager wants to know why some signals opened a case and others did not, before she trusts the loop with the next ones.

### The exposure policy says what deserves a case

Open :menu[CTEM > Cases], click **Configuration**, then the **Exposure policy** tab. Its cards hold the rules the loop applies. **Prioritization policy**, **Owned domains and outside lens** and **Evidence health** have their own **Edit**, for administrators; on **Intelligence policy**, an administrator changes each PIR in place. To follow the journey, read the cards and leave them as they are ([step 1](/xtm-one/use/ctem-inventory/#business-and-exposure-policy)).

| Card | What it holds |
| --- | --- |
| **Prioritization policy** | The **CVSS minimum** and the **EPSS minimum** of a vulnerability, and whether **Known exploited vulnerabilities always in** lets a vulnerability in CISA KEV pass the scores. Then the criticality of what it reaches: the **Minimum asset criticality** of the asset itself, High by default, the **Minimum primary asset criticality** of the primary asset it supports, **Any criticality** by default, and **How the two combine**. **Resulting criticality rule** says the rule they make in one sentence |
| **Intelligence policy** | The priority intelligence requirements (PIRs) read from OpenCTI, each with its **Minimum score** and its **Enabled in signals** switch: they decide which threats reach the loop as a signal, before the gate. **Refresh now** reads them at once. An OpenCTI in Community Edition gives no PIR: the card reads **PIRs need OpenCTI Enterprise Edition**, and the PIRs appear within an hour of its upgrade |
| **Owned domains and outside lens** | The domains and address ranges that are yours, and the outside lens that watches them from the internet |

The **Exposure policy** tab also holds **Evidence health**, the OpenCRQ pass that finds decayed evidence and blind spots.

The accepted risks have a page of their own: on :menu[CTEM > Cases], click **Accepted risks**, beside **Configuration**. Each one names what a person accepted and where: some devices, an asset or asset group, or everywhere. It also gives its end date, if any, and who accepted it. It comes from a case accepted as a risk, or an administrator adds it with **Add an accepted risk**. Until its end date, a signal it covers waits on the **Watchlist**. See [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/).

The scores apply together to a signal that names a CVE: it passes when it reaches the CVSS minimum and the EPSS minimum, each read from the signal, then from OpenCTI, then from the CVE knowledge base of OpenCRQ. When OpenCTI and OpenCRQ have each answered, or are not connected, and a score the policy needs is still missing, XTM One reads public data: the CISA KEV catalog marks a vulnerability known exploited, and FIRST gives its EPSS. Public data never gives a CVSS. With no CVSS read, the gate weighs the severity the source gives against the CVSS band of the minimum: a High severity meets a CVSS minimum of 7.0, and a Medium one waits on the **Watchlist** with "Severity Medium, with no CVSS read: below the policy minimum of 7". A minimum left empty is not checked. A missing EPSS, a missing CVSS with no severity either, or a score a module that did not answer may still hold, follows **Hold signals with no score**, which holds the signal on the **Watchlist** by default. XTM One reads the scores of a signal held this way again once it has waited 24 hours, from OpenCTI, then from OpenCRQ: a score found ends the hold, and the gate decides the signal again on today's policy. A signal still unscored waits another 24 hours. When the policy keeps known exploited vulnerabilities always in, a vulnerability in CISA KEV skips both scores and, on a code flaw or a new vulnerability, the development dependencies rule and the vulnerability severity minimum. An OpenAEV finding still meets the vulnerability severity minimum on its own severity, in CISA KEV or not, and every signal still meets the other rules. The fields of each card are in [Set the prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy) ([step 2](/xtm-one/administer/organization-profile/)).

### The gate decides each signal by rules, in order

A signal first goes through the reconcile: XTM One matches what it names, a host, a software, a CVE, a threat, to your inventory and your primary assets. When OpenCTI says a software has a CVE, the loop keeps one signal for that CVE: each other software OpenCTI relates to it adds its product to the same signal as a new sighting. The reconcile matches that signal on those products alone. A signal it cannot match stays **Unmatched**, and the reconcile discards a signal contradicted by a source or excluded by the policy. It also discards a signal about a host that no inventory source has seen for longer than **Stale after (days)**, 30 days by default, with "Not relevant: … not seen by … for … days", unless it is a **Blind spot or coverage gap**, **Stale or orphaned asset** or **Control or evidence decay** signal. An administrator sets that age on the **Stale and removed assets** card: click **Configuration** at the top right of :menu[CTEM > Inventory]. A new sighting of that signal, or an inventory sync, decides it again, so a host seen again gets its exposure back. Then the gate checks, in order, and stops at the first rule that fails: an accepted risk, the finding class and severity of an OpenAEV finding, the scores, the development dependencies rule and the vulnerability severity minimum of a code flaw or a new vulnerability, internet exposure when the policy requires it, a risk scenario when the policy requires one, and the criticality. A signal that passes every rule is confirmed for a case, with its priority. The case step then opens or joins its case, unless something holds it back: case opening paused, an accepted risk on its device, an open upgrade case for another product, or a closed case on the same subject with nothing new. The case step also discards an attack-surface drift on a host your inventory now declares, when the drift records no open port, service or CVE. A vendor fix that names no CVE, no affected range and no fixed version leaves nothing to install: it opens no upgrade case and waits under **Unmatched** for a person to validate. XTM One also opens 10 new cases a minute at most by default; the others open in the next minutes. A new vulnerability whose primary asset criticality rests on an inferred link, with nothing proven, gets P2 at most, never P1.

The criticality rule reads two levels for each asset a signal reaches: the criticality set on the asset, else the one its asset groups give, and that of the primary assets it supports. **How the two combine** decides which one counts:

- **Either one is enough**, the default: the asset at its minimum, or a primary asset at its own, lets the signal pass.
- **The asset's own level first**: the asset's level decides alone, and its primary asset counts only when that level is unknown.
- **Both are required**: one asset must reach its minimum and support a primary asset at its own.

A primary asset minimum left at **Any criticality** holds the primary asset to the asset minimum, and **Both are required** then checks the asset alone. With no primary asset in your profile, the asset minimum decides alone. A signal the rule holds waits on the **Watchlist** with what each level lacks, such as "Asset criticality Medium, below High. No primary asset linked.", and the **Policy funnel** of its trace sets both levels against their minimums. A save that changes the **Minimum asset criticality**, the **Minimum primary asset criticality** or **How the two combine** decides again every signal the criticality rule holds, and says how many, such as "12 signals on the watchlist will be checked again. Cases open a few at a time."

An accepted risk holds a signal only when the accepted risks in force cover every flaw on every device it names. Two of them can add up to cover one signal. The signal then waits on the **Watchlist**, with "Accepted risk on the same devices, owned by … until …", or "Accepted risk owned by … until …" when no device was compared. One flaw on one device left uncovered sends the signal on. So does a fact the person did not weigh when accepting: a CISA KEV flag, a PIR match, a proof of exploitation, a CVSS that rises by 1.0 or more, or an EPSS that rises by 0.1 or more. A fixed version is not such a fact: the fix was known when the risk was accepted. A risk accepted with no end date reads "with no end date" and holds until someone ends it. A risk accepted on a case holds only while that case stays accepted.

A leaked account reaches no inventory asset by itself. The owned domain the account is on stands for what it reaches in the criticality rule, at the criticality the policy gives the accounts of an owned domain, High by default. That level is held to the **Minimum asset criticality** and, when it reaches it, lets the signal pass whatever **How the two combine** says. An account on a domain that is not yours adds nothing.

Together the rules weigh how severe and how exploitable the subject is, how critical it is to the business and how relevant the threat is to you, against the owned domains that make up your attack surface. No model takes part: recording a signal and deciding it calls none; the policy decides. A held signal is decided again when its context changes: a new sighting decides a **Watchlist** signal again, so a rising EPSS or a new KEV flag can open its case, and a change of the inventory or the profile decides the **Unmatched** signals again. An inventory sync also decides again the signals the criticality rule holds, and confirms 50 of them at most to open or join a case. The others stay held for the next sync. `CTEM_RECHECK_HELD_OPEN_CAP` sets that number, and `0` removes the cap: see the [configuration reference](/reference/xtm-one/configuration/).

A vulnerability OpenCTI names in another catalogue than CVE, such as an EUVD or an advisory id, is read on its OpenCTI record: the CVEs among its aliases join the signal, which the gate then decides as that CVE. With neither a CVE nor an affected product known yet, it waits on the **Watchlist** with "No CVE and no affected product known for this vulnerability yet", and XTM One reads its record again a day later. When another signal already follows its CVE, it is **Discarded** with "Same vulnerability as …, which another signal follows".

A CVE signal held **Unmatched** as "Version not verified" matched your software by name only, with no running version proven. A new vulnerability an AI agent records that names a host but states no running or installed version waits there too, even for a CVE in CISA KEV: the host proves the machine, not the version. An endpoint source such as Microsoft Defender or Intune proves it: when its assets sync records a running version of that product, the loop decides the waiting signals that name the product again, oldest first, whatever source recorded them. The same sync decides again the "Not in your inventory" signals of any source that name a product it reports, with or without a version. The gate also reads the running version that an open vulnerability finding of an endpoint source recorded on the same CVE and the same asset: a version below the fix proves the reach. An installed version gives a verdict only when it is the product the CVE names: XTM One compares the publisher, the CPE and the package URL the inventory holds with those OpenCTI gives the CVE's affected software. A product that only shares the name gets no version verdict, and a field unknown on either side never takes a verdict away. While OpenCTI has not answered that read, the signal is not closed as not affected.

Two other holds wait under **Unmatched** for a person or a new fact. When several inventory assets share the name a signal gives, the gate does not lend one of them the primary asset of another. If only that link would let the signal pass, it reads "… assets are named …, and the signal does not say if it is the one linked to a primary asset". It is decided again once your inventory or a new sighting tells these assets apart. A source can also name a device affected while its reported OS version is at or above the fix. If only that device's primary asset would let the signal pass, it reads "Version not verified", for a person to validate.

When OpenAEV lists an asset as exposed, it says the asset exists, not that a port answers on it. When such a signal passes every rule, it waits under **Unmatched** as **Waiting for a port scan**, with "Exposure not confirmed: OpenAEV listed this asset, no conclusive port scan read yet". XTM One reads the port scans of the OpenAEV simulations and atomic tests that ran on the asset, with no agent run:

- An open port decides the signal again, and it becomes a case. While OpenAEV has not named the port yet, the signal reads **Waiting for port name**, and the next read of that scan opens the case.
- A scan of 1,000 TCP ports or more with none open discards the signal, with "Not exposed: … ports scanned over …, none open". XTM One still reads it, less often: a port opened later decides it again.
- A scan with no answer, such as a host down or a scan cut short, settles nothing.

The **Initial event** of its loop trace lists each scan under **Port scans read**, with what it answered. Once a port answers, a listed web application that answers on 80 or 443 alone, with no CVE, gets P3 at most.

A passive sighting from Shodan, Censys or Google Threat Intelligence (GTI) that brings nothing new does not reopen a resolved case. When a case on the same subject was resolved as not exposed, as fixed or by its owner's decision, the sighting goes to the **Watchlist** with "Seen again by a passive lookup with nothing new since its case was resolved", and the resolved case records it in its history. A new port, service or CVE, an active read, or a sighting dated more than 90 days, by default, after the case's closing proof opens a case as before.

Two other closings hold any signal, active or passive, when no open case covers its subject. A case a person closed by decision keeps the signals of its members with nothing new on the **Watchlist**. About a flaw or its fix, the decision holds only the devices its case covered, with "Seen again on the same devices with nothing new since a person closed its case by decision". The devices of each close by decision since the last case resolved another way add up, with those of the accepted risks on the flaw. A signal on a device none of them held opens a case. About another subject, such as a threat, the signal reads "Seen again with nothing new since a person closed its case by decision". A case closed because its threat scored below the relevance bar does the same, with "Seen again with nothing new since its case was closed as not relevant to your organization". Either case records the signal in its history and stays closed. A signal with a new fact opens or joins its case as any other: a CISA KEV flag or a PIR match the case did not hold, a proof of exploitation, a CVSS or an EPSS where the case held none, a CVSS that rises by 1.0 or more, or an EPSS that rises by 0.1 or more. After a decision, a fixed version or a subject the case did not hold counts too.

A case closed as not relevant compares each score with the highest its members held from the same source: two sources that rate one flaw differently bring no new fact. A signal about one device that names several CVEs, keyed on the device or on their shared fix, waits on the **Watchlist** only when each of its CVEs is settled not relevant. A CVE is settled when the newest closed case of that CVE was closed as not relevant, or, with no such case, when the closed case of the same device or fix was and one of its members names the CVE. One CVE that no such case weighed, or that an open case works on, opens or joins a case. Each case that settled one of the CVEs records the signal in its history.

A close as not relevant stands for the whole fix only when no fact left unread could lift its score to the relevance bar. Another device then changes nothing, except for a flaw in CISA KEV: an affected version proven on a device no close covered opens a case. Otherwise the close holds only the devices it covered, with "Seen again on the same devices with nothing new since its case was closed as not relevant to your organization". The devices of each close as not relevant since the last case resolved another way add up, and any other device opens a case. A signal whose CVEs are held partly on a final score and partly on the devices covered reads "Seen again with nothing new since its cases were closed as not relevant to your organization".

A signal with no source object behind it, such as a finding an AI agent records on a host, is told apart from the other findings on the same subject. XTM One reads the CVEs it names, else the MITRE ATT&CK techniques its evidence names, else its title: a credential dump and a blocked destination on one workstation make two signals, not one. When an AI agent or a person records the same finding again, through a tool or the API, with another summary, the signal keeps its first summary and adds the new one to its evidence. An open case records "signal re-seen with changed evidence: check whether a different finding joined this case" in its history. A closed case records "signal re-seen with changed evidence after the case closed: the signal goes back to the scope gate": the signal leaves it, back in **New**, and the gate decides it again, where the rules of a resolved case or a decision still apply.

### The loop trace shows each step of one signal

Open :menu[CTEM > Signals]. Type a CVE in **Search signal, type or source**, then click its row. **Loop trace** opens ([step 3](/xtm-one/use/ctem-signals/#follow-a-signal-through-the-loop)):

- **Initial event**: the trigger path and its lens, the subject, the state with its reason, the key figures and the evidence of its source.
- **Loop progress**: the steps of the loop, from **Signal received**, **Reconcile** and **Scope gate** through **Case opened** and **Prioritize** to **Close and feed back**, each passed, current, stopped, parked, skipped or not reached, with the reason and the next step where the signal stopped. On **Case opened**, a signal with no case offers **Open a case** to a person who can **Decide on CTEM cases**: whatever the gate decided, that person opens or joins its case, with a **Reason** kept in the case's history, and the signal reads "Case opened by …: …". An accepted risk on the signal, an open upgrade case for a product its assets do not run, or case opening paused, refuses it.
- **Policy funnel**: each rule of the policy the signal passed or failed.

### Three signals, three states

Read three signals from the list, each with its **State and why**:

| Signal | Trigger path and lens | State | Why |
| --- | --- | --- | --- |
| A threat that targets software you run, from OpenCTI | **Relevant new threat or actor**, World | **Case opened** | The threat reaches what the inventory holds, at a criticality the policy accepts: the signal opened or joined a case |
| An undeclared host answers on 443/tcp under one of your domains | **Attack-surface drift**, Outside | **Watchlist** | The host is under an owned domain, but nothing gives it a criticality: "Asset criticality unknown.", it waits instead of opening a case of its own |
| A subject your inventory does not hold | Most | **Unmatched** | "Not in your inventory": it stays there until your inventory holds it. A third party no primary asset depends on waits on the **Watchlist** instead, until an administrator links its tracked organization to a primary asset in **Primary assets that depend on it** ([Track the organizations your company depends on](/xtm-one/administer/tracked-organizations/)), and a fork or archived GitHub repository is **Discarded** |

The next step under each held signal says what would move it, such as "Becomes a case if its asset reaches High, or supports a primary asset at High or above". On an **Unmatched** signal, an administrator can select it and click **Add to inventory**: the host, the software or the email domain joins the inventory, and the loop decides the signal again ([step 4](/xtm-one/use/ctem-signals/#triage-the-signals)).

A signal that passed the gate can still wait for its case. When an open upgrade case already covers its fix, a signal that names assets joins it only if one of them runs the product of that case. A dependency signal (a package in a repository) or a signal that names no asset joins anyway, and so does any signal when XTM One cannot read which assets run that product. Otherwise the signal reads **Waiting for a case**, with "Not joined: none of its assets runs the product of the open upgrade case covering its fix", and **Loop progress** shows it **Parked** at **Case opened**. A signal with hits on a threat the PIR desk hunts reads the same while no case of that threat is open. Both are listed under the **Unmatched** tab, and the loop decides them again at the next change of your organization profile, such as an asset or a software added.

### The tabs read the states left to right

The state filter above the table reads the states in the order of the loop: **All**, **New**, **Confirmed**, **Unmatched**, **Discarded**, **Watchlist**, **Case opened** and **Case closed**. **New** waits for the reconcile, **Confirmed** passed the gate and waits for its case, **Case opened** counts the signals of open cases only. **Discarded** was dismissed by a person, contradicted by its source or another signal, excluded by the policy, or does not apply, for example a disabled account, a version not affected, a repository not imported or a temporary GitHub advisory fork, a host no inventory source has seen past the stale threshold, an asset OpenAEV listed on which a port scan found none open, or an attack-surface drift with no open port, service or CVE on a host your inventory now declares. Click a tab to read its signals, each with its reason under **State and why** ([step 3](/xtm-one/use/ctem-signals/#read-the-signals)).

The gate never decides a signal without the OpenCTI read it needs, such as the software that has a CVE. While OpenCTI does not answer, such a signal stays in **New**, with "Waiting for reconcile", and the loop reads it again until OpenCTI answers: after 5 minutes, then twice as long each time, up to 80 minutes between attempts. The Signals page then says it once, above the table: **OpenCTI is not answering**, with how many signals wait in **New** and since when. When OpenCTI answers but no account XTM One reads it as can read it, the signal reads "No OpenCTI account" and the notice **No account can read OpenCTI**: an administrator gives the **Run as** user of the OpenCTI source an OpenCTI account that can read its knowledge, or chooses another user, from **View sources**.

Across the whole estate, the **Prioritization funnel** of the command center counts the same narrowing, from the known vulnerabilities to the ones on software you run, the exploitable ones and the open cases. Its **After policy** layer names the rules it applied, and those the gate applies only when a case opens, such as a required internet exposure or risk scenario: see [Read the CTEM command center](/workflows/ctem-command-center/#the-funnel-narrows-the-known-vulnerabilities-down-to-the-cases).

A case opened by signals counts them by source under **Opened by**, such as "3 signals from OpenCTI"; **Show the signals** lists them, each with the same loop trace. The trace of a signal that joined a case already open reads **Joined the case** at the time it joined, with the case's own opening date beside it. A stage the case reached before that reads "Case step, before this signal": its date is the case's, not the signal's. See [how cases are built](/xtm-one/use/ctem-cases/#how-cases-are-built) ([step 5](/xtm-one/use/ctem-cases/)).

## The steps

Each step opens its page; the first one starts the journey, and every page of it then shows where you are.

::journey-steps

## Where to go next

- **In [CTEM end to end on XTM One](/workflows/ctem-end-to-end/)**, stage 7 of 15: previous, [the risk in money from OpenCRQ](/workflows/ctem-true-risk-in-money/); next, [cases](/workflows/ctem-case/).
- [Give the CTEM loop the context of your organization, in XTM One](/workflows/ctem-organization-context/), the inventory and primary assets the gate weighs each signal against.
- [Feed the CTEM loop with the threats that matter, from OpenCTI](/workflows/ctem-threat-informed-defense/), where the relevant threats come from.
- [See your attack surface from the outside, with OpenAEV and XTM One](/workflows/ctem-outside-lens/), where the attack-surface drift comes from.
- [From signal to fix with the CTEM loop](/workflows/ctem-loop/), what XTM One does with a case once the gate opened it.
