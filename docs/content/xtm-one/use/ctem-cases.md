---
title: Track the fixes that close your exposures
description: Follow each fix that closes the exposures of your organization as an XTM One case, from the signal that opens it through the CTEM loop to its evidence or accepted risk.
doc_type: how-to
products: [xtm-one, opencti, openaev]
personas: [soc-manager, soc-analyst, executive]
owner: docs-xtm-one
last_reviewed: 2026-12-31
---

In continuous threat exposure management (CTEM), a case is one fix and the open issues it closes. XTM One opens a case when a signal about your organization passes the scope gate, then keeps it up to date on its own. You follow each fix from **New** through the CTEM loop to **Resolved** or **Accepted risk**. Cases are shared across your organization, and each one keeps the history of who changed what.

::diagram{id=xtm-one-ctem-cases}

## How cases are built

XTM One reads the open issues with your own access, through the OpenCTI and OpenAEV integrations of your organization:

- From OpenCTI, the vulnerabilities that affect a software of your organization, listed in the **Software** tab of :menu[CTEM > Inventory]. A software matches by its Common Platform Enumeration (CPE) name, or by its product and vendor. Without software, OpenCTI adds nothing.
- From OpenAEV, the common vulnerabilities and exposures (CVE) findings still open and seen in the last 90 days.

Each open issue becomes a signal: **New vulnerability on a running version** for OpenCTI, **Proven exploitable to a primary asset** for OpenAEV. XTM One ties the signal to your assets, asset groups, primary assets and software. A signal it cannot tie stays to validate. A signal that a verdict contradicts, or that your exposure policy excludes, is discarded. So is a signal about a host that no inventory source has seen for longer than **Stale after (days)**, 30 days by default. This setting is on the **Stale and removed assets** card of the **Configuration** of the inventory: see [When the asset is stale](/xtm-one/use/ctem-asset/#when-the-asset-is-stale). Such a signal is decided again once a source sees the host.

The scope gate then weighs each signal:

- Its criticality is the highest of the assets that run the software, the primary assets and the OpenCRQ risk scenarios it touches.
- At or above the scope minimum of the [prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy), **High** by default, the signal is confirmed. Below it, or unknown, the signal goes to the watchlist. A threat hunted for a priority intelligence requirement (PIR) is the exception when it reaches no asset, or meets your software with no running version proven: its case opens at P3, the lowest severity, its reach unproven.
- The other thresholds of the policy can also send a signal to the watchlist. Examples are a minimum Common Vulnerability Scoring System (CVSS) score, a minimum Exploit Prediction Scoring System (EPSS) score, or internet exposure.
- A signal held only by a missing or low score, or as a development dependency, still joins the open case that already covers its fix. That case is an upgrade case whose target closes the signal too, or the patch case of its CVE, whatever fixed version the signal names. On a patch case, the signal takes the CVSS and EPSS scores that the case already holds.

A confirmed signal opens the case of its fix, or joins the open case of that fix. XTM One finds the fix that closes each issue:

- A course of action that remediates or mitigates a vulnerability gives a case named after it.
- Otherwise, the affected product gives an upgrade case, such as "Upgrade Example Networks Example Edge Gateway to a fixed version". When the fixed version is known, the name gives it.
- A dependency alert that names a package and its fixed version gives one upgrade case per package, and per repository when the alert names one, such as "Upgrade lodash to 4.17.21 in booking-web". An alert on the same package that names another fixed version joins this case, and the case moves to the higher version.
- An OpenAEV finding joins the OpenCTI case of the same CVE.
- A device signal that names one CVE opens or joins the case of that CVE, such as "Patch CVE-2024-3400". It joins the open case of that CVE whatever fixed version it names. When it also names the update that fixes the CVE, the next CVE of that update joins this case, on any device.
- A device signal that names several CVEs and the one update or fixed version that closes them joins the case of that update, with every device that needs it. Its title names the update, such as "Apply KB5036893 to Windows 11". Without a named update, the device keeps a case of its own.
- An issue with no known fix opens no case.

An upgrade case admits a signal only when one of the assets it names runs the product of the case, as the inventory reads it. Otherwise, the signal stays to validate, with the reason "Not joined: none of its assets runs the product of the open upgrade case covering its fix". It joins once one of its assets is seen running the product. Doubt never keeps a signal out: a dependency alert, a signal that names no asset, or a case whose running assets cannot be read joins as before.

A case holds one issue per CVE and asset. A signal whose source, CVEs and assets an open member of the case already carries adds a sighting to that member: no new issue, and no new event in the **History**. A signal that names no CVE joins as before.

A patch case titled after its CVEs follows what it holds. It names up to three CVEs, past that their count and product, then its device, or the count of its devices. A host named twice, such as `web-01` and `web-01.example.com`, counts once. An example is "Patch CVE-2024-3400 and CVE-2024-21762 on 6 devices". A title that a person or an agent set is kept.

Signals of other kinds also open cases, such as **New exposure**, **Credential or secret leak** or **Blind spot or coverage gap**. You see a case when you can see at least one of its issues in OpenCTI or OpenAEV, or one of its signals. Its other issues count as restricted, without their details.

A **Control or evidence decay** signal on an asset that OpenCRQ has never measured asks for a first measurement. XTM One rolls these signals up into one case per group: the OpenCRQ risk scenario the signal names, else the first risk scenario or primary asset of its scope, else `unscoped`. The title counts the assets still waiting, such as "Measure 4 assets of Ransomware on the Booking Platform for the first time (no test evidence yet)". Each asset leaves the case once OpenCRQ records its first measurement, and the case resolves with the last one. The sweep of the cases folds the open first-measurement cases opened one per asset into the case of their group.

Any other **Control or evidence decay** signal joins one case per control, whatever the device. The case is named after the first of these that the signal gives:

- The fix that restores the control across the fleet, such as a policy: "Restore the control:" and the fix.
- The control or check, such as a Microsoft Defender for Endpoint configuration check: "Restore the control" and its name.
- The health state of the EDR sensors, such as "Restore the EDR sensors: no sensor data".
- The OpenCRQ risk scenario whose evidence expired or is only attested, such as "Re-test the controls of Ransomware on the Booking Platform".

Every failing device is a member of the case. A signal that names none of these keeps a case for its device. A reading can count the failing devices without naming them. XTM One then reads them from the connected Microsoft Defender for Endpoint integration, for a configuration check or a sensor health state. The title of a configuration check case then counts them, such as "Restore the control Turn on Microsoft Defender Firewall (12 devices failing)".

Each Defender read keeps the members in step with the control. A newly failing device joins the case. A member that the read no longer lists closes, and the **History** reads "recovered on the control read" with the read. A member closed this way reopens when a read lists it again. A read cut at the source limit, or one that would close every open member, closes nothing: the validation decides. XTM One ties each member to its inventory asset by the Defender device ID. On a sensor health case, the names of one device count once, and a device whose EDR sent an event in the last hour is left out.

One note of the **History** gives the last read, such as "Microsoft Defender for Endpoint reports 12 devices failing scid-2070.", with when it was last tried, or why the read failed. XTM One reads Defender again after 30 minutes, or 10 minutes after a failed read. The read needs the `AdvancedQuery.Read.All` permission on the Defender integration. Without it, XTM One reads the configuration export, with the `Vulnerability.Read.All` permission that the Defender sync already uses.

A sensor health read also needs the last sensor activity of each device, which tells a silent sensor from an idle one. When Defender refuses that query, the read lists the devices without telling which ones are silent: it brings no device into the case and reopens none. The note of the last read then says, for example, "12 not judged as the last sensor activity was not read", with the error, and XTM One reads Defender again after 10 minutes. A device that joined the case while its sensor activity was unknown leaves it at the next read that shows its sensor active within **Stale after (days)**. The **History** reads "it was never read as silent", with the last sensor activity. A device that a person opened the case on stays, and the case never loses its last open member this way.

A **Blind spot or coverage gap** signal rolls up into one case per source and cause, such as "Restore OpenCRQ coverage: OS version unreadable on 12 devices" or "Restore OpenCRQ coverage: no source reports on 3 assets". The blind spots of the EDR fleet that XTM One finds in the inventory roll up the same way, under "EDR":

- "Restore EDR coverage: no sensor reports on 12 devices", for the devices that no EDR sensor reports.
- "Restore EDR coverage: sensor silent on 2 devices", for the devices whose sensor checks in without sending activity, or has not reported within **Stale after (days)**.
- "Restore EDR coverage: sensor on an unmerged duplicate asset on 1 device", for a device whose sensor reports under another asset of the inventory, a possible match that the inventory kept apart. This case asks you to merge or split the two records: the device is not uncovered.

The title counts the devices, not the signals, and keeps the count up to date. A device keeps one open member per cause: a newer reading of the same device replaces the earlier member. Its issue closes, and the **History** reads "replaced by a newer reading of the same device". Each OpenCRQ evidence health pass also applies this rule to the cases already open. When a person closes a coverage case as not relevant or dismissed, the blind spots of that cause that wait for a case are set aside too.

On an OS version case, a device leaves the case in two ways. The XTM One inventory can hold its OS version from another source: XTM One finds the device by the OpenCRQ record it holds, else by its name. OpenCRQ can also read the version itself, and the **History** then reads "OpenCRQ now reads the OS version". The case resolves as fixed with the last device.

The sweep of the cases folds the open cases opened one per device into the case of their fix, control or cause. The case kept takes the most urgent severity and the earliest SLA of the cases folded in. A case folded in whose scoping proved it not affected gives neither. Its open remediation decisions are cancelled, and the CTEM loop files one decision that names every member device. A decision already answered stays as it is. The **History** records the fold, such as "3 per-device case(s) folded into this case".

A **Blind spot or coverage gap** or **Control or evidence decay** signal whose own fix no open case holds joins the open control or coverage case that already works the same primary asset, else the same asset group, instead of opening a case of its own. The oldest such case wins, and the signal's decision names the case and what they share. A roll-up case per cause or per group never takes a signal this way, and neither does an asset group of more than 500 records.

The sweep also merges the open cases that hold one fix: the same main fix, or a fix they share with the same kind of remediation. A fix that a case carries only as a secondary fix, left by an earlier fold or join, never merges it with a case of another kind. When a case merged this way was waiting for a decision, its decision card ends with the merge, and so does its wait: as cancelled, never as an answer. The case kept never waits on that card. Its own wait on the same gate stays, and so does a wait whose card is still open. The open remediation decisions of the case kept are cancelled, the CTEM loop is asked to file one decision that names every member, and a note of its **History** names the cases that were waiting. Answers already given are kept. A case kept in **Waiting for decision** that the merge leaves with no open decision goes back to **Analyzing**, and the CTEM loop is asked to work it again: its **History** reads "no decision is open on this case after the merge: its next step is decided again". A fold ends the waits of the cases it folds in the same way.

A passive sighting, such as a Shodan or Censys lookup, opens no case when it brings nothing new on a resolved case. This holds for a case resolved as not exposed, as fixed or by a decision. The signal goes to the watchlist, and the resolved case records the sighting in its **History**. A new port, service or CVE opens a case again. So does an active read, or a sighting dated more than 90 days after the proof that closed the case.

A fix that scoping closed as not relevant stays closed the same way, for active and passive signals alike. When the newest resolved case of a fix closed at scoping below the relevance bar, a later signal on that fix opens no case without a new fact. The signal goes to the watchlist, and the resolved case records it in its **History**. A new fact is one of these:

- A proven exploitation.
- A KEV entry or a PIR match that no member of the case carried.
- A CVSS score 1.0 or more above the highest of the members from the same source, or an EPSS score 0.1 or more above it. Another source that rates the same flaw differently brings no new fact. A score counts as new when the members held none, from any source.

A device signal that names several CVEs, for the case of its device or of their shared fix, goes to the watchlist this way only when each of its CVEs is settled. One CVE that an open case works, or that no settled case weighed, is enough for the signal to open or join a case. When the signal goes to the watchlist, each settled case records it in its **History**.

A case that a person closed by decision holds the signals of its members the same way. There, a host that is not a member of the case, or a fixed version that no member recorded, also counts as new.

The priority is the more urgent of the severity of the signal and of the issues you can see:

- **Critical**: an issue is in the Known Exploited Vulnerabilities (KEV) catalog, or has a CVSS score of 9 or more.
- **High**: a CVSS score of 7 or more, or an EPSS score of 0.5 or more.
- **Medium**: a CVSS score of 4 or more, or an EPSS score of 0.1 or more.

A priority rises with new issues, and never drops while they stay open. Each priority gives the case a service-level agreement (SLA) the prioritization policy does not change: 24 hours for **Critical**, 72 hours for **High** and 30 days for **Medium**.

A case a signal opens also carries the severity of the CTEM loop, P1, P2 or P3, which the scope gate computes from the criticality of what the signal reaches and from how many lenses saw it: a critical asset seen by one lens is P2, by two lenses P1. Proof, such as a KEV entry or a test that proved the exposure, counts as much as three lenses: a critical asset seen by one lens with proof is P1 too. A **New vulnerability on a running version** signal whose criticality comes only from inferred primary assets, with no proof, never rises above P2. A host seen answering on no port, service or CVE, or a passive change of its cryptography with no CVE, stays at P3. So does a coverage gap whose primary asset is inferred only. A finding whose primary asset is inferred only never rises above its own severity, P3 when it states none. The prioritization policy gives each severity its SLA, which sets the case's due date: by default 24 hours for P1, 72 hours for P2 and 30 days for P3. When the loop takes up the open cases nobody works yet, it takes them P1 first, then the soonest SLA. A ticket the loop opens maps the severity to the priority of the ticketing system, as the **Tickets behaviors** of the **Response** tab, behind the **Configuration** button of :menu[CTEM > Cases], set it.

### How cases stay up to date

XTM One reads the issues again every 15 minutes by default. No screen sets this interval: an admin changes it through the organization profile API, in `cases_recompute.interval_minutes`, from 5 minutes to 24 hours. When you open the list after a longer time, it reads them for you.

A read adds the new issues. It closes an issue when your read shows it closed at the source, or OpenCTI shows the versions you run not affected. A source such as Microsoft Defender tells when each device last sent data: an issue closed once its device sent data after the source last listed it stays closed, however long the device is silent later. See [Its findings](/xtm-one/use/ctem-asset/#its-findings). On an upgrade case, it also closes an issue whose fixed version is at or below every version the inventory shows running. It never changes an owner, a due date or a note. It changes a status only to resolve a case, when its issues all closed or the inventory shows every asset on the fixed version, or to reopen one whose issues open again. If OpenCTI or OpenAEV does not answer, a line names it with the time, and no case changes. Its link opens the integration.

When every issue of a case is closed, **System** resolves the case, unless its risk is accepted or a validation is still pending. An upgrade case resolves when the inventory shows every asset on the fixed version or later. A patch case also needs every member checked. A product a signal names without a fixed version keeps it open. So does a member outside the inventory, a name on several records, or an asset with no reading of the product.

The sweep of the cases also resolves an open patch case as not relevant when none of its members is exposed any more. Each member must be one of these:

- Not affected: the inventory reads none of the products of the case on its asset, or reads the fixed version or later.
- Stale: no reading of the product, and no source has seen its asset for longer than **Stale after (days)**, 30 days by default. No other record of the same device was seen in that time.

A member outside the inventory, on several records, or below, unknown or not comparable to the fixed version counts as exposed. So does a member whose source still reports its issue open, whatever the inventory reads, and one where the inventory reads none of the products but its own signal reports a running version. A case with a validation plan stays open. So does a case with an open evidence request about a host that is not a member, or whose chosen remediation option lists steps **Before applying**. The **History** gives the count, such as "no member affected: 3 not affected, 1 stale past 30 days". The open decisions and timers of the case are cancelled with that evidence. When the gate waits for a person, as at **Full human gates**, a stale member only proposes the close to that person.

A resolved case whose issues open again returns to **New**. An accepted risk returns to **New** on its expiry date. When a closed case opens again, the issues that its close closed open again too, and the **History** of each reads "the close that closed this issue was undone". An issue that its source closed stays closed.

## Before you start

- [Connect OpenCTI or OpenAEV](/xtm-one/build/integrations/) to XTM One, with your own access to it: XTM One reads the issues as you.
- In :menu[CTEM > Inventory], list your software and the assets that run it, each with its criticality. The scope gate weighs the signals by them. See [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).
- The cases belong to your organization, which XTM One creates when it starts without one: they are recorded before anyone fills the [organization profile](/xtm-one/administer/organization-profile/).
- To read cases, you need **View CTEM cases**. To change them, you need **Decide on CTEM cases** or the admin role. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- Cases call no model: they work with AI switched off, in every edition. Only the agents need the Enterprise Edition, those of the CTEM loop included. Without them, you move each case yourself: see [Work a case without agents](#work-a-case-without-agents).

## Open the cases

:::steps
1. Go to :menu[CTEM > Cases]. **Open Cases**, in the **Cases** widget of the home page, and **View all cases**, on the **Remediation** stage of the [dashboard](/xtm-one/use/dashboard/#follow-the-funnel-and-the-cases), open the same list.
2. The list opens on **Open**: the cases in **New**, **Analyzing**, **Waiting for decision**, **Remediating** and **Validating**. The other scopes are **Waiting for decision**, **Closed** and **All**, each with its count.
3. Narrow the rows with **Mine**, **Unassigned**, **Overdue** or **Critical and high**, which combine. Type in **Search fix, product or version** to find a fix.

::screenshot{id=xtm-one-ctem-cases-list alt="The Cases list of Hélène Marchetti on the Open scope: one Critical case, Upgrade Example Networks Example Edge Gateway to a fixed version, owned by the SOC team, with Group by at the top."}
:::

Each row gives the **Priority**, the **Fix**, the **Primary assets** it touches, whether an issue is in **KEV**, and the **Assets**. It also gives the **CTEM owner**, the **Due** date, the date **Created**, the **Last change**, the **Status** and who the case **Waits on**. Next to the priority of an open case, **Version not read** means no version was read on one of its devices, and **Version not known** that OpenCTI cannot place the version reported, so it cannot tell whether it is affected. Hovering the chip names the devices, such as "Version not read on web-01.", and the open request, if any. The case keeps its assets, its priority and its SLA.

On an open case other than a patch or upgrade case, **Assets** counts the devices still open once some have closed, such as "2 of 29". Hovering it reads "2 devices still open on this case, of 29". The column sorts by the devices still open, and the CSV export adds **Assets still open**.

The **Issues**, **Signals** and **Age** columns are hidden by default. Unless the screen is very wide, **KEV**, **Assets** and **Created** are hidden too, and **Columns** brings them back. On a narrow screen, so are **Primary assets**, **CTEM owner**, **Due** and **Waits on**. The rows are sorted by **Last change**, newest first, 25 per page. XTM One filters, sorts and counts them on the server, and the CSV export holds every case that matches, not only the page. Click the **Priority** header to sort by priority instead. A saved view or a link that sets no sort also opens on **Last change**.

A primary asset is proven when a person or OpenCRQ linked it to the asset. It is inferred when an inventory rule, a name match or the evidence ties it. When a case reaches inferred primary assets only, **Primary assets** reads their count, such as "2 inferred".

**Waits on** gives one reading, the same in the list, the Kanban view, its filter and the case page, on every open status. It reads the first of these that applies:

- A decision, on a gate or an open decision card: who it waits on and since when, such as "Hélène Marchetti, since 14 Apr".
- An evidence read by an agent: **Agent read**. On hover, it gives the agent, what it reads and its next try.
- A run of the CTEM loop on the case: **Loop at work**. On hover, it says since when the loop has been working on the case.
- A scheduled check: "Next check" and the day.
- An open ticket: "Ticket" and its key. On hover, it gives the end of its follow-up window, and says that no check is scheduled.
- A stalled case: "Nobody, since" and the date.
- For a **New** case, its place in the queue of the loop.
- Otherwise, **No next check**: "No decision card, reminder, ticket or loop run is open on this case."

"Nobody", **No next check** and **Not queued: asks spent** show in a warning tone. **Not known** means that what the case waits on could not be read: reload the page. A closed case reads "-". The Kanban cards and the case page give the same reading in a line with a clock icon, such as "Waits on Hélène Marchetti since 14 Apr, 09:30", "Waits on ticket" and its key, or "Waits on nobody since" and the date.

When no fleet can run, in the Community Edition or with AI switched off for everyone, a case that waits on nobody gives the next step to a person who decides on CTEM cases instead: "Next: start the case" in **New** and **Analyzing**, "Next: take the decision" in **Waiting for decision**, "Next: apply the fix" in **Remediating**, and "Next: record a validation" in **Validating** and **Mitigated, watching**. Anyone else reads **A person**, or "Waits on a person" on the case page and the Kanban cards. See [Work a case without agents](#work-a-case-without-agents).

For a **New** case that the CTEM loop has not asked to work yet, **Waits on** gives its place in the queue of the loop, such as "CTEM loop: queued 3/12". On hover, it says when the loop asks, such as "Asked by the next pass.": the most urgent first, by severity, then SLA. Each pass asks at most 100 cases, and asks again after 15 minutes when no run takes the case. After 3 asks, **Waits on** reads **Not queued: asks spent**: start the case by hand. The queue needs an active CTEM loop fleet.

When the CTEM loop puts off a case to a later check, **Waits on** reads "Next check" and the day, so the case never looks abandoned. On hover, it gives the time and the step the loop then takes. A check that falls after the SLA due date shows in a warning tone, with "(after the SLA due date)" on hover. While the SLA is still ahead, such a check does not count as a wait: when nothing moves the case, the sweep finds it stalled and the loop works it again. The sweep raises the case once for that check and SLA, and again only when the check is set again, the SLA moves or the check comes due. Once the SLA has passed, a scheduled check counts as a wait. The case page and the Kanban cards give the same line with a clock icon, followed by "after SLA" when it applies.

While the scoping of the CTEM loop finds the exposure unproven, the SLA of the case is indicative only. The case page and the Kanban cards read "Indicative SLA:" and the date, without a countdown. Its SLA never breaches while the exposure is unproven. Its due date, set from that SLA, still counts in the list: past it, **Overdue** keeps the case. The SLA runs once the scoping proves the case affected. When the scoping proves the case not affected, a breach already recorded is cleared. A case left open after that verdict breaches its SLA like any other.

**Closed** holds the resolved cases and the accepted risks. The cases in **Mitigated, watching** show in **All** only.

The filters narrow the rows further: **Status**, **CTEM phase**, **Priority**, **Opened by**, **Signal type**, **CTEM owner**, **Due**, **Waits on**, **Primary assets**, **KEV** and **Created**. In **Due**, **Overdue** keeps the open cases past their due date. **Accepted risk expiring** keeps the accepted risks that expire within 14 days. In **Waits on**, **A person** keeps the cases waiting on a decision. **The CTEM loop** keeps those an agent reads, the loop works or the loop queues. **Time (a scheduled check)** keeps the cases put off to a next check, and **A ticket** those that wait on a ticket. **Nobody** keeps the stalled cases, the cases whose asks are spent and those with no next check. **Opened by** tells **A signal** from **A split**, and from the **Legacy** cases opened before signals. **Signal type** keeps the cases with a signal of that type, such as **New exposure**. Its **No signal** keeps the split and legacy cases. **Clear all filters** removes the search, the column filters and the **Mine**, **Unassigned**, **Overdue** and **Critical and high** toggles at once: the scope and the sort stay.

When the **Open** or **All** scope holds no case, every product answered and case opening is on, the list says **No open case**. One line then gives the reason that holds back most signals, with one link:

- The criticality of their assets is unknown: **Set asset criticality**, or **Show these assets** for a person who is not an admin.
- Their severity, their criticality or another rule of your exposure policy keeps them on the watchlist: **Open the exposure policy**.
- No reason holds most of them, such as "12 signals are on the watchlist.": **Show the watchlist**.
- No signal is on the watchlist, but some are unmatched: **Show the unmatched signals**.
- "No signal received yet.": **Connect a source**, or **Show the signal sources** for a person who is not an admin.

With other filters, the list says that no case matches them. When an admin turned case opening off, it says **Case opening is off**. If OpenCTI or OpenAEV could not be read, the list says so, because open exposures there may be missing.

### Group, save and switch views

- **Group by** gathers the rows by **CTEM owner**, **Status**, **CTEM phase**, **Priority** or **Fix family**, such as **Migrate cryptography** for the post-quantum cases. The header of each group counts its cases over every page. **No grouping** goes back to one list.
- **Views** keeps the current list under a **Name of the view** when you click **Save view**. Views are saved in this browser only.
- **Kanban view** shows the cases as cards, in one column per status, or per CTEM phase when you group by phase. It reads one page of at most 200 cases. Each column header counts every case of that column that matches, such as "1.3K", and hovering a short count gives the exact figure. A column cut short reads "Showing 48 of 1.3K" and offers **See all results**, which opens the list filtered on that status or phase. **List view** goes back to the rows.

## Read the cases configuration

The **Configuration** button of :menu[CTEM > Cases] opens the settings of the cases on one page. Every person who sees the cases reads it, and admins edit it. **Back to Cases** returns to the list. The page has three tabs:

- **Exposure policy** holds the owned domains, the outside lens, and the prioritization, intelligence and evidence health policies. See [Business and exposure policy](/xtm-one/use/ctem-inventory/#business-and-exposure-policy).
- **Validation & Risk** holds the validation sample groups, the risk appetite and costs, and the reference exchange rates. See [Choose where a broad case is validated](/xtm-one/use/ctem-inventory/#choose-where-a-broad-case-is-validated).
- **Response** holds the routing and the ticketing: **Case owner routing**, with the default case owner, **Decision routing**, with the fallback of the decisions, and the **Tickets behaviors** of each team. See [Set how CTEM cases are routed and ticketed](/xtm-one/use/ctem-cases-configuration/).

The accepted risks have their own page, beside **Configuration**: see [Review the accepted risks](#review-the-accepted-risks).

## Open a case by hand

Open a case yourself for an exposure that no source reported, such as a finding of a penetration test. The **Open a case** button shows at the top right of :menu[CTEM > Cases], beside **Configuration**, to a person with **Decide on CTEM cases** or the admin role. It works in every edition, with AI switched off too.

:::steps
1. Go to :menu[CTEM > Cases], then click **Open a case**. The **Open a case** dialog opens: "For an exposure no source reported."
2. Enter the **Case title**, up to 300 characters.
3. Choose the **Priority**: **Critical**, **High** or **Medium**, the default. It sets the due date from the SLA of the [prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy).
4. In **Affected assets**, type in **Search an asset** and pick up to 50 assets of the inventory. Leave it empty when no asset of the inventory is concerned.
5. Choose the **CTEM owner**, or leave it empty: the case follows the rules of [Who owns a case](#who-owns-a-case), and becomes yours when they find nobody.
6. Enter the **Reason**, up to 1000 characters. The **History** of the case keeps it.
7. Click **Open a case**. The case page opens, and XTM One confirms "1 case opened".

::screenshot{id=xtm-one-ctem-cases-open-case alt="The Open a case dialog of Hélène Marchetti on the Cases list, with the Case title, Priority, Affected assets, CTEM owner and Reason fields."}
:::

XTM One records your case as a **New exposure** signal opened by hand. The same title on the same assets gives one case: while it is open, XTM One says "This case is already open" and opens it. Once that case is closed, the same title opens a new case. No case opens while an admin turned case opening off, or when the risk is already accepted: "This risk is already accepted. Withdraw it in Accepted risks to open a case."

To open the cases of signals that a source reported, select them on the [Signals](/xtm-one/use/ctem-signals/) page, or open the trace of one, then click **Open a case**. Signals with the same fix share one case.

:::example[Grand Meridian opens a case from a penetration test]
A penetration test of Grand Meridian finds that the Paris data center edge gateway still accepts a default administrator password. No connected source reports it. Hélène Marchetti clicks **Open a case** on :menu[CTEM > Cases]. She enters the title "Change the default administrator password of the Paris edge gateway", chooses **High**, picks the Paris data center edge gateway in **Affected assets** and leaves **CTEM owner** empty. In **Reason**, she writes "Penetration test report of March 2026, finding 4". The case opens in **New**, with its due date 72 hours ahead, and its **History** keeps her reason.
:::

## Take a case in hand

Changing a case needs **Decide on CTEM cases** or the admin role. With **View CTEM cases** only, the case is read only.

In the list, select one or more cases, then click an action:

- **Start** moves the cases to **Remediating**. You become the owner of those without one; the others keep theirs.
- **Assign CTEM owner** gives the cases to a team or a person: type two letters of a name in **Search a person or a team**, under **CTEM owner**. A team owns each case as a whole: its active managers and members act for it, and at least one of them must see an issue of the case. A person who owns a case must see at least one issue of it.
- **Set due date** sets the **Due date**, 30 days ahead by default.

**Start** applies at once. **Assign CTEM owner** and **Set due date** open a dialog for the selected cases, confirmed by the button of the same name. XTM One then tells you how many cases it updated. It lists each refused case with the rule it breaks: for example, a case moves to **Remediating** only with an owner.

On the case page, **Start** opens **Start this case**: you become its owner if it has none.

### Who owns a case

When XTM One opens a case, it gives the case to the first owner it finds, in this order:

1. The CTEM owner that most affected assets of the case share. Each asset brings the CTEM owner set on it, else the CTEM owner of its smallest owned asset group, else the default case owner. That default owner competes in this majority like any other. A host named twice, such as `web-01` and `web-01.example.com`, counts once.
2. The default case owner, a person or a team that an admin sets on the **Case owner routing** card of the **Response** tab, else the owner a platform engineer sets in `CTEM_CASE_DEFAULT_OWNER`: an email, or the name of a platform group.
3. A person who decides CTEM: the active members of the groups whose role carries **Decide on CTEM cases**. When only one such group has an active member, the case goes to that group as a team. Otherwise, the oldest active member of these groups gets it, else the oldest active admin when no group has an active member. The bootstrap account of `ADMIN_EMAIL` gets it only when it is the only candidate.
4. Nobody: the case stays **Unassigned**.

A case has one owner: a team or a person. An owner written as an email gives the case to the active account of that email. An owner that names a platform group with an active member gives the case to the team. The case page then shows a team icon and the team name next to the owner: every member of the team sees the case as theirs. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem). The **CTEM owner** of an asset, set on its page or inherited from its group, routes the cases of that asset. The **Asset owner**, who is accountable for the asset, and the **Device user** that Intune or Defender reports are information only: they never route a case. See [Its CTEM owner](/xtm-one/use/ctem-asset/#its-ctem-owner).

On the case page, the info button next to the owner opens **Why this owner**. It gives the reason, such as "Owner of the asset group Paris data center, which holds 3 of the 4 affected assets." "Set by a person." means that someone chose the owner.

An owner that a person sets or clears is kept: XTM One never routes that case again. The sweep of the cases gives an owner to the open cases that have none. When the CTEM owners of the assets or the default case owner change, it also routes again the open cases XTM One gave to a fallback owner. A case routed to the CTEM owner of its assets stays settled. When the sweep finds no owner, it keeps the current one. The **History** records an owner when the sweep changes it, or the reason it holds the case.

### Follow the CTEM loop

An open case moves through the statuses of the CTEM loop. In the Enterprise Edition, the CTEM loop agents move it, or you do. In the Community Edition, you do:

- **New**: a signal or a split opened the case, or it was reopened.
- **Analyzing**: the triage has begun.
- **Waiting for decision**: a step waits on a person. The **Waits on** column names who, and since when. A later move to another status ends the wait, such as a failed re-test that returns the case to **Remediating**. **Waits on** then names a person only while a decision card of the case is still open. A case waits on its evidence requests only while an open decision asks a person for them. Without one for 15 minutes, the sweep returns the case to **Analyzing**.
- **Remediating**: a ticket, a plan or a change is under way.
- **Validating**: the ticket is done and a re-test is pending. A failed re-test returns the case to **Remediating**.

A passing re-test resolves the case. When it proves only a mitigation, the case moves to **Mitigated, watching**. A case with a validation plan closes only on a passing validation, unless a person decides. An agent closes a **Control or evidence decay** case only on a passing validation, or at scoping as not relevant. Otherwise, a person first answers a decision of the case: to close it without a re-test, as not exposed, or to reject and close it. In the Enterprise Edition, the fleet's [human approval level](/xtm-one/build/fleets/#choose-what-waits-for-a-person) sets whether that close waits for a person. At the levels where the fleet acts alone, it closes the case without asking, unless the newest re-test failed, a person declined to close it, a close card is already open, no fleet owns the case, or a scoping or evidence request is still open. :ee[]

An agent does not close a case as not relevant while the newest scoping finds it proven affected. Neither does it when the scoping puts the case below the relevance bar without settling it there, because a fact that no source could read could still lift the score to the bar. The agent then keeps the case in analysis with an evidence request for each fact it could not read, or files a scoping decision for a person. This holds until a person answers a decision of the case, and never applies to a person's own close.

A person can choose to close the case as not relevant on any decision of the case. An agent then applies that close, whatever the scoping found. The person picks an option worded as the close of the case, such as "Close as not relevant now" or "Not relevant, close the case", or says it in their own words. A close put off, such as "Close the case once patched", or refused, such as "Keep it open, do not close", is no close. The evidence in the **History** names the agent, the person and the decision. When the person chose another option, that decision supports no close. On a gate or an evidence request, the agent's close must then stand on its own evidence. On any other decision, it is refused.

A closed case waits on nobody. When a case moves to **Resolved**, **Mitigated, watching** or **Accepted risk**, its open decisions and work items are cancelled and its timers stop. A PIR desk card that approves an intelligence draft goes back to the PIR desk instead. When the draft serves only this case, XTM One answers the card with its discard option. When the draft also serves another case, or the standing case of its PIR, the card stays open for it. This holds whether a person, an agent or XTM One closes it: XTM One resolves a case on a passing validation, or at opening when the inventory already shows every asset on the fixed version. When an agent or XTM One closes the case, an item that a run is working on stays with that run.

### Work a case without agents

In the Community Edition, or with AI switched off, no agent analyzes the case, files a decision or runs a re-test. You take it from the signal to the evidence yourself. This needs **Decide on CTEM cases** or the admin role:

:::steps
1. Open the case from the list. Read its issues, its signals and its **Assets** to decide what to fix.
2. Click **Start**. You become the owner if the case has none, and it moves to **Remediating**.
3. Click **Open a ticket** to hand the fix to the team that applies it. The button shows on an open case with no ticket, once [a ticketing integration is set](/xtm-one/use/ctem-cases-configuration/#choose-where-tickets-open). XTM One then follows the status of the ticket.
4. Once the fix is applied, check it yourself, for example with a simulation in OpenAEV. Click **More actions**, then **Move to validation**: "The case waits for proof that the exposure is gone. Record a validation to close it."
5. Click **More actions**, then **Record a validation**, and give what you checked. When you decide not to fix the exposure for now, [accept its risk](#accept-the-risk) instead.
:::

When the ticket is done, the **History** of the case records it. The case stays in **Remediating** until you record a validation or resolve it.

The **More actions** menu of the case page holds the actions you take by hand. An action that the status of the case refuses is greyed out, with the reason on hover, such as "Already in validation". Each one confirms with "Case updated", and the **History** records it with your name:

- **Add a note**, in any status: enter your **Analysis or note**, up to 2000 characters.
- **Record the fixed version**, on a patch or upgrade case still open whose fixed version no source names. Enter the **Product**, the **Fixed version**, which the devices of the case are compared with, and **Where you read it**, such as a vendor advisory, a release note or a link. A text that is not a version reads "Enter a version number, for example 1.27.4." The **Assets** card then reads, for example, "Fixed version of Example Edge Gateway: 10.2.9, recorded by Julien Bernard on 14 Apr 2026. Read in:" and your source. While the fix is missing, "Decision needed:" offers the same button: "Record the fixed version, so the devices can be compared with it."
- **Wait for a decision**: enter **What the case waits on**. The case moves to **Waiting for decision**, and **Waits on** names its owner.
- **Move to validation**: the case moves to **Validating**.
- **Record a validation**, on an open case or one in **Mitigated, watching**. In **What was checked**, pick what you checked, then enter the **Reference**, such as a ticket, a change or a test report, and optional **Details**. XTM One confirms "Validation recorded", and the **History** reads "Reference:" and your reference.
- **Dismiss as not relevant**, on an open case: enter the **Reason**. The case closes without a fix, and you can reopen it.

**What was checked** sets what happens to the case:

- **The fix is installed**: checked on every device of the case. The case closes.
- **The test passed**: a test shows that the exposure is gone, and the case closes. On a patch or upgrade case, the case stays open: a passing test does not show that the fix is installed.
- **Still exposed**: a case in **Validating** goes back to remediation, and a case in **Mitigated, watching** opens again. Any other case stays open.

In the Enterprise Edition, the agents of the CTEM loop do this work: they scope the exposure, propose the remediation, open the ticket once the remediation is decided and run the re-test when the ticket is done. The fleet's [human approval level](/xtm-one/build/fleets/#choose-what-waits-for-a-person) sets which steps wait for you.

### Validate a threat case :ee[]

Without a license, you test the threat yourself with a simulation in OpenAEV, then give its result as the evidence that closes the case: see [Resolve or reopen a case](#resolve-or-reopen-a-case).

A vulnerability case matched on the versions your assets run is already proven by the inventory: a patch or upgrade case resolves only on remediation evidence, every in-scope asset at or above the fixed version, and a detection test recorded on it never resolves it. A threat case has no version to read: it is proven by testing it. In the Enterprise Edition, when the fleet recommends closing a threat case at scoping, a person can answer the decision without closing it and ask the fleet to test the threat. The fleet then drafts the threat package in OpenCTI, has OpenAEV build a scenario from it and asks where to run it; the launch waits for a person at **Full human gates**. When the arsenal has no payload for some techniques, the case reads that the scenario is not playable, and the fleet asks whether to test by hand, drop the test or build the steps. A validation recorded as failed keeps the case open; a passing re-test resolves it, and its **History** keeps every run. The whole path is told in [Prove a threat against your defenses with the CTEM fleet](/workflows/ctem-threat-validation/).

## Resolve or reopen a case

:::steps
1. Open the case from the list.
2. On a case in **Remediating** or **Validating**, click **Resolve**.
3. In **Evidence**, give what closed the exposure: a ticket, a change or a validation run.
4. Confirm. The case moves to **Resolved**.
:::

A case is resolved only with evidence, unless it closes as dismissed, without evidence or re-test. A person sets that resolution with **Dismiss as not relevant**, in **More actions** on the case page, or through the API. A person can also answer a decision of the case with its option to reject and close: an agent then closes it as dismissed. **Reopen**, on a closed case or one in **Mitigated, watching**, asks for a **Reason** and returns the case to **New**.

## Accept the risk

When you decide not to fix an exposure for now, accept its risk for a time. Only a person accepts a risk. When you accept it in your answer to a decision of the case, an agent may apply your answer: XTM One records the acceptance in your name, and the **History** names the agent in its evidence. An agent never accepts a risk on its own.

:::steps
1. On the case page, click **Accept risk**. In the list, select the cases, then click **Accept risk**.
2. Enter the **Reason**, up to 500 characters.
3. In **Expires on**, choose a day at most 90 days away. The case returns to **New** on that day.
4. In the list, also choose the **CTEM owner**. On the case page, the case keeps its owner, or you become its owner.
5. Confirm. The case moves to **Accepted risk**, and its page shows the reason and the expiry date.
:::

To correct the reason of an accepted case, click **Edit reason** on its **Accepted risk** card. This needs **Decide on CTEM cases** or the admin role. In **Edit the accepted reason**, change the **Reason**, then click **Save**. The case stays accepted until the same date, and no decision is filed. The **History** records "Edited the accepted reason" with the previous reason. An agent edits the reason only in the words of a person it names, who must be able to act on the case. The event then reads "Relayed by" and the name of the agent.

Until the acceptance expires, a later signal on a device accepted for the same CVE or the same fix joins no case. It goes to the watchlist, with the owner and the end date of the acceptance. The accepted case records the sighting in its **History**, and its status does not change. A member of a case accepted as a whole opens no twin case either, unless the signal brings a new fact, such as proven exploitation or a CVSS or EPSS rise.

A decision card that asks a person to accept the risk lists by name every device a check proved exposed, besides those the signals of the case name, each once. The answer accepts what the card listed. A device proven exposed after the card, or that the card did not list, stays open: the risk is accepted in part, and the case stays open on that device. An acceptance of the whole case does not cover a device proven exposed after it either, unless the acceptance names it. A case you accept with **Accept risk** on its own page is accepted whole.

The **Accepted risk** card of the case gives the reason and "Expires on" with the end date, or **No end date**. **Open the accepted risk** opens its page among the accepted risks: see [Review the accepted risks](#review-the-accepted-risks).

## Review the accepted risks

The **Accepted risks** page lists the risks a person accepted, on a case or directly. Until its end date, a risk holds back the signals it covers: they open no case. On that day, its case reopens as **New** and those signals are judged again. Every person with a CTEM capability reads the page, in every edition.

:::steps
1. Go to :menu[CTEM > Cases].
2. Click **Accepted risks**, beside **Configuration**.
3. Pick **Active**, the default, **Ending soon**, **Ended** or **All**. **Accepted by me**, **Still reported** and **Known exploited** narrow the list further.
4. Click a risk to open its page. **Back to Accepted Risks** returns to the list.

::screenshot{id=xtm-one-ctem-accepted-risks alt="The Accepted risks page of Hélène Marchetti on the All scope: the risks Grand Meridian Hotels added directly, such as Front-desk printer firmware 2.1 in Paris, each with what it covers, its end date and its status."}
:::

Each row gives the **Accepted risk**, what it **Covers**, its **Priority**, who it was **Accepted by** and when, its **End date** and **Why**. **Comes from** names the case it was accepted on, else reads "Added directly", or "A case merged or deleted since". **Still reported** counts the issues it covers that your sources still list open, and **Signals held** the signals that open no case because of it. **Status** reads **Active**, **Ended** or **Expired**. The **Flaws**, **Known exploited**, **Owner**, **CVSS**, **EPSS**, **Last change**, **Last changed by**, **Ended on** and **Why it ended** columns are hidden by default. The CSV export holds every risk that matches.

The page of a risk opens with one sentence: who accepted it, where, and what happens on its end date. The reason and whose words it is follow, then what the risk covers with whether each part is still reported, the signals it holds now, and every change with who made it and why. The actions show only to a person who may take them. An admin adds a risk with no case with **Add an accepted risk**, changes its end date or ends it now: see [Accept a risk until a date](/xtm-one/administer/organization-profile/#accept-a-risk-until-a-date). An ended risk is read, not changed.

:::example[Grand Meridian Hotels reviews its accepted risks]
Hélène Marchetti, the CISO of Grand Meridian Hotels, clicks **Accepted risks** on :menu[CTEM > Cases] and picks **All**. `Front-desk printer firmware 2.1 in Paris` covers that firmware at the Paris front desk until 30 June, with the reason "The vendor ships the fixed firmware in June." She opens it to read the signals it holds back before the vendor ships the firmware.
:::

## Split or merge cases

Split a case when some of its issues need another fix:

:::steps
1. On the case page, click **More actions**, then **Split into a new case**.
2. In **Issues to move**, pick the open issues that need another fix.
3. Enter the **Name of the new case**, then click the button that counts the issues, such as **Split 2 issues into a new case**.
:::

The action needs **Decide on CTEM cases** or the admin role, and shows while the case holds an open issue you can see.

The new case opens. It starts in **New** and keeps these issues through every read. A closed issue stays with its case. The signals of the issues move with them, and the new case takes the fixes they name. A fix that an issue left behind still carries stays with its source case.

The new case takes the priority of the issues you moved, from their KEV, CVSS and EPSS scores, else the most urgent severity of the source cases. Its SLA is the earliest SLA of a source case at that severity, else the default SLA of that severity from the split. Its due date is the earliest due date of the source cases still ahead, else that SLA. When that SLA has passed too, the due date is the default SLA of that severity from the split: a split case is never born overdue. The new case takes the signal type of the earliest signal you moved, else the one its source cases share, else **New vulnerability on a running version**. A source case that keeps open issues takes the priority of what it keeps.

A split case carries on the CTEM loop work of the case it comes from: the threat package with its analyst review, the validation scenario, the treatment plan, the expected loss, the tickets and the validation results. When the issues you split come from several cases, a part is copied only when those cases hold the same one. A note of the **History** names the source cases and the parts copied or left out. A source case left with no open issue folds into the new case at once: its fixes, signals, history and tickets move with it.

To merge cases that share one fix, select two cases or more in the list, then click **Merge**. Choose the **Case to keep**: it keeps its status, owner, due date and history, and takes the issues, history and tickets of the others. It also takes the most urgent severity of all these cases, with the earliest SLA of that severity, so a merge never makes a case less urgent. Without a due date, it takes the earliest due date of the others. A case whose scoping verdict is "proven not affected" gives none of these: that verdict settles its own subject only. A note of the **History** records what the case kept took. The wait of a merged case whose decision card ended with the merge ends too, as cancelled: the case kept never waits on it, and goes back to **Analyzing** when it was waiting for a decision and none is left open. The other cases disappear, and later reads never reopen them. A merge, a fold, a split or a change of target version is recorded in the phase the case is in: it never moves the case back to discovery. The **Audit logs** record each case merged away, by a person or an agent. On the case page, **Merge into another case**, in **More actions**, asks for the **Case to merge into**.

The case kept also keeps its own scoping verdict. When it has none, it takes the newest verdict of a case merged in, except "proven not affected": it then has no verdict until the CTEM loop scopes it. In the **History**, a scoping entry that a merge brought in reads "From a case merged into this one:", then the entry.

## Pause case opening or delete cases

Admins choose when cases open, and remove the cases opened by mistake.

The **Case opening** switch, on the **Cases** page and at the top right of the **Paths** tab of **Signals configuration** and of the page of each trigger path, is on by default. While it is off, the confirmed signals wait instead of opening cases, and the switch counts them. A manual split still creates a case. When you turn the switch on with signals waiting, confirm with **Turn on** in **Turn case opening on?**. The signals then open or join cases.

XTM One opens at most 10 new cases a minute in each vertical, **Cyber**, **FIMI** and **Fraud**, by default. The confirmed signals past this number open their cases in the next minutes. A signal that joins an open case does not wait. A platform engineer changes the number with `CTEM_CASE_OPEN_PER_MINUTE`, where 0 removes the limit: see the [configuration reference](/reference/xtm-one/configuration/).

To delete cases:

:::steps
1. In the list, select the cases, then click **Delete**. The trash icon of a row deletes that case only.
2. Read the preview: the cases, their history, and the open work items and timers that stop. Their signals return to the scope gate.
3. Type the confirmation, then confirm. This cannot be undone.
:::

A deleted case whose signals still match opens again, fresh, at the next read. To remove a duplicate, merge it into the case you keep instead.

## Copy a case for a demo

Admins copy a case to walk an audience through it without touching the live case. A demo copy holds the issues, status, owner, SLA, evidence and history of its source case, and reads exactly like it: nothing on screen marks it as a copy. The source case does not change.

To make a copy, an admin asks an agent that updates cases in the [chat](/xtm-one/use/chat/), which calls its `clone_ctem_case` tool, or calls `POST /api/v1/ctem-cases/{case_id}/clone`. A `title` names the copy. A `reset_to_gate` of `scoping`, `mobilize` or `validation` starts the copy on that decision, pending, with its own decision card, which waits for the admin who made the copy. No copy is made while a signal purge runs.

A demo copy stays outside the CTEM loop: no read, sweep, SLA, ticket sync, owner routing or notification moves it, and no count includes it. The Cases list and the Kanban view hide it. An admin lists the copies with the live cases by adding `?c_demo=1` to the address of :menu[CTEM > Cases]; a saved view never keeps this parameter. Anyone else gets **Case not found** on the link of a copy.

The answer to the decision of a copy reset to a decision is worked as in production: from then on, the copy follows the loop as a live case would, while staying out of the counts, the signal matching and the external tickets. On a copy that was not reset, an answer is only recorded in its **History**. Delete a copy as any other case: its source keeps its signals.

:::example[Rehearse a mobilization decision for the board]
Before the board meeting of Grand Meridian, the XTM One admin asks the Loop Orchestrator in the chat to copy the case "Upgrade Example Networks Example Edge Gateway to a fixed version", reset to `mobilize`. The copy waits on its mobilization decision. During the meeting, the admin opens :menu[CTEM > Cases] with `?c_demo=1`, opens the copy and answers the decision while Hélène Marchetti explains it. The live case keeps its own state.
:::

## Read a case

The case page shows the fix as its title, with its status, its priority, **Version not read** or **Version not known** when it applies, and its owner. **Why this case needs attention now** opens the page. Besides the reasons that raise its score, it names the highest severity of the case, **Development dependency only** when every issue comes from a development dependency, and the decision the case waits on. While the SLA is indicative, its **Due date** gives the due date of the case, not the SLA. A case opened on a PIR match shows the **PIR match** tile with the score and the bar, such as "72 / 60". Its reason names them, such as "APT29 scores 72 in the intelligence requirement Finance sector threats, at or above its bar of 60". A closed case gives no reason about its SLA.

The cards count the **Open issues** and the **KEV** ones, the **Max CVSS** and the **Assets**:

- **Max CVSS** is the score of the case, or else the highest of the open issues you can see. XTM One reads the CVSS v4 score of an issue first, then v3, then v2. The card names the version and the source of the score, such as "CVSS v4 (OpenCTI), EPSS 94%", with the highest EPSS score of the case. Without a score but with an advisory severity, it reads that severity, such as "Severity: high (advisory)". Otherwise, it reads "-" with **Not scored**, or "Unknown: CVE facts not readable for you". The **CVSS** cells of the **Assets** table also give the version, such as "8.4 (v4)".
- **Assets** counts the proven and the inferred primary assets, such as "1 proven primary asset, 2 inferred". When no asset matched, it gives what the case opened on, such as "No asset matched; opened on: Asset group".

On a closed case, the CVEs, **KEV**, **Max CVSS** and EPSS figures read every member of the case, not only the open ones. The cards still say what the case was about.

On an upgrade case, **Running versions** comes first. It gives each version of the product with its asset count and its **Sources**, and compares it with the fixed version when one is known. Its status reads **Below fix**, **Fixed or later** or **Not comparable**:

- A dependency upgrade case, opened by a dependency alert on a repository, reads the package the alert names as its product. Its running versions include the language packages of the inventory, such as an npm or PyPI package of a repository. A server or operating system case leaves those packages out. Its **Manifest** column names the manifest files that declare each vulnerable version, with their dependency scope.
- When the advisories of a package case name vulnerable ranges, each version is read against them. A version outside every range reads **Not affected**, and hovering the status names the advisories. The card reads "Upgrade target:" with the version to reach, and counts the assets that still run a version inside a vulnerable range, and those that run the fix of their range or later.
- A version that a conclusive validation read on the hosts has the source **Validation**. When no inventory source reports the product, the card reads, for example, "A conclusive validation read Example Edge Gateway on 2 assets in 1 version.", and these versions are not compared with the fixed version.

### Read the state of each asset

The **Assets** table gives one row per asset of the case. Each row gives the **State** of the asset, its **Running version** and **Fixed version**, and when a source **Last seen** it. It also gives the **Severity**, **CVSS**, **EPSS** and **KEV** of its findings. On a narrow screen, **Fixed version**, **Last seen** and **Severity** are hidden, and **Columns** brings them back.

The rows are sorted by state, worst first, 10 per page. Filter them by **State** or **Source**: a source counts for a row when it reports the product of the case or another product of the device. Type in **Search asset** to find an asset by its name, its running version or another product it runs. A row whose issue you cannot see gives the asset name only, with a lock icon. Click a row to open the asset in the inventory. The CSV export adds the **Other products** of each asset.

Each asset has one state, and every column agrees with it:

- **Exposed**: a source reports the finding open and no newer reading proves it fixed. A device also reads **Exposed** when its newest reading or a retest runs a version below the fix, or when another product on it is still reported open. The reason then names that product, such as "Microsoft Edge WebView2 Runtime is still reported open on this device".
- **Fix unknown**: a version is read, but no fixed version is known for this product or platform.
- **No data**: no source reads the product on the device. A short reason follows: **not in inventory**, **silent** when no source has read the device for 14 days, or **no source** when no source reports the product on it.
- **Accepted**: a person accepted the risk on this asset. An acceptance of the whole case covers its members only: a device that joins later from the inventory below the fix reads **Exposed**. A device accepted for the same CVE in another case reads **Accepted** until that acceptance expires.
- **Fixed**: the newest reading or a retest runs the fixed version or later, or every source reports the finding fixed.
- **Closed**: every issue of the case on this device is closed, which does not prove a fix. Hovering it gives the date and the reason, such as "Closed on 14 Apr: a sensor reports the device again".
- **Not affected**: the inventory reads the device, and the product is not on it.

The assets with nothing left to do, **Fixed**, **Closed**, **Not affected** or **Accepted**, are settled. While other assets still need work, the settled ones show only with **Show settled**, which counts them. When no device is left to act on, the card says "No device of the case is left to act on."

On a case that no version closes, such as a fix of the **Close exposure**, **Restore control**, **Restore coverage**, **Rotate credential** or **Decommission** family, a check can prove a device exposed that no issue of the case names. Every device that a conclusive failed exposure check names is then a device of the case: it has its row in **Assets**, and counts in the devices of the case, its title, its ticket and its owner. It stays a device of the case after a later check passes on it, so the count never drops. A host a check only ran on, or that an inconclusive check or a failed test names, is not a device of the case, and no longer holds its close. Two inventory assets that share a name count as two devices. A case named after a course of action does not take these devices yet.

The table reads the devices of the case when you open it: "Reading the devices of this case". Above it, "Updated" gives the time of the last read, with "Refreshing..." while XTM One reads them again. "The last update failed, trying again" keeps the rows of the last read.

Hover a state to read why, such as "Why this state: Microsoft Defender XDR reports it open". The tip gives the facts of each source: **Source**, **Product**, **Version seen**, **Fixed version**, **Finding state**, **First seen** and **Last seen**. Click the state to open **Finding on this device**, with the same facts and **Fixed at the source**:

- **Open in** and the source name opens the finding in that source.
- **Open the finding page** opens the finding in XTM One, as described in [Its findings](/xtm-one/use/ctem-asset/#its-findings).
- **Open the device page** opens the asset in the inventory.

A finding of the case can name another product of the device than the product of the case. Each asset still keeps one line:

- **Running version** lists the versions of the product of the case, then each other product with its version, such as "Microsoft Edge WebView2 Runtime 149.0.4022.80". The product that explains the state comes first.
- **Fixed version** gives the fix of that first product only. It stays empty when no fix is known for it.
- The tip of the state also gives each other product, with its **Product**, **Version seen**, **Fixed version** and **Finding state**. The one that makes the asset exposed comes first, before the sources of the product of the case. The others follow them, those still reported open first.
- The panel lists them under **Other products on this device**.

Above the table, "What closes this case:" says what is left, counted from the rows. An example is "Closes when 3 devices reach 10.2.9 or later and the sources stop reporting it on 2 devices." When every device is fixed, not affected or accepted, the line says the case closes at its next check. A device with no known fix or no data keeps the case open until a person decides. "Decision needed:" then names the decision, such as "Set the fixed version of the product, or accept the risk on those devices." On an accepted case, the line gives the day the case reopens, unless the devices are fixed.

Other lines can follow:

- A count of the signals that name devices by a raw ID only, such as a GUID, as in "3 signals from Microsoft Defender XDR name devices by their IDs only". These devices are never rows.
- A source the case could not read, such as "OpenAEV could not be read: its findings are missing from the rows".

The table lists at most 500 assets, and **Assets not listed** counts the others. A signal that names a machine by its MAC address or by an external reference, as an OpenAEV asset does, ties it to the inventory asset with that MAC address or external ID, whatever its name.

### Read the work on the case

**Opened by** counts the signals of the case per source, such as "6 signals from Microsoft Defender XDR". **Show the signals** lists them by signal type, each with its source.

When nothing works the case yet, a card offers three ways. The first two rely on agents, which need the Enterprise Edition. The third works in every edition:

- **Use the built-in CTEM loop** :ee[]: an admin gets **Set up the CTEM loop**. Anyone else gets **Open the CTEM loop fleet**, which opens the loop in [fleets](/xtm-one/build/fleets/), or the list of fleets when there is no loop.
- **Use your own fleet or agent** :ee[]: **Add a case automation** hands the case to them.
- **Work it yourself**: **Start** makes you the owner and moves the case to **Remediating**.

Once the loop works the case, the **Waits for a decision** row of this card shows the step that waits on a person. A decision of another kind reads "Waiting for:" and its name. When no step waits but decision cards of the case do, the row names the oldest one, such as "Waiting for: Deploy rule 7 and 2 more", and the card reads **Waits for a person**. A hunt card of the PIR desk counts as such a wait, so the case is not taken as stalled. **Answer on this page** leads to the section that holds the decision, and **Open the decision** opens it over the case. Once you answer, the row reads "Decision recorded. The loop is applying it." While no run has taken the case, a line counts the asks, such as "Asked 2 times, no run yet".

An answer is always applied. When no automation of the fleet takes it, for example after a factory reset, XTM One starts a run of the agent that owns the decision, as you. That run can claim, read, note and complete this decision, whatever tool groups the agent has. It tries up to 3 times, 10 minutes apart. No further run starts after the third try, or once the case records a change applied for that decision: the change is never made twice. The decision then gets a note that starts with "ANSWER NEEDS A CHECK:". Check the case, then complete the decision or hand it to another agent.

Your answer waits only when the agent that owns the decision cannot run for it. XTM One then warns **Answer recorded, not applied yet**, with the reason:

- The agent is disabled, such as "Loop Orchestrator is disabled. Your answer is applied once it is enabled or the work item goes to another agent."
- The account that owns the agent is deactivated.
- The denied tools of the agent block the tools that claim, read or complete a work item. A change of its denied tools applies the answers that wait.
- A personal agent owns a decision that the company manages: it may only read it, until the decision goes to a company-managed agent.

A step of the CTEM loop can also wait on another work item instead of a person: a hold, a decision of another member of the fleet, or a gate. When that item ends, the automation "Work item released" of the **Loop Orchestrator** or the **Vuln Orchestrator** takes the step up again, with no answer from you. Its run carries out the step, or completes it with why it no longer applies, such as a case already closed. A step that cannot finish yet stays blocked, with its reason. See [Set up the CTEM loop](/xtm-one/build/fleets/#set-up-the-ctem-loop).

The sections of the CTEM loop follow, in its order: **How it would be exploited**, **Attack path and blast radius**, **Analyst review**, **Validation**, **Risk**, **Remediation** and **Decisions**. A section fills in as the loop works the case, and stays hidden while empty. A section that needs OpenCTI, OpenAEV or OpenCRQ says so when that product is not connected.

- **Validation** numbers its steps, **Exposure proof**, **Validation decision** and **Re-test**: see [Read the validation of a case](#read-the-validation-of-a-case). It says where each run validated the case, such as "Validated on 4 assets (case assets)". A case of at most 50 assets is validated on its own assets, or on the validation sample group of each platform they run. The decision suggests the sample when it covers every one of those platforms, else the case's own assets. It recommends the sample when the agent recommends no option, and over any other run when the gate runs without a person. Otherwise, the agent's recommendation stands. For a broader case, see [Choose where a broad case is validated](/xtm-one/use/ctem-inventory/#choose-where-a-broad-case-is-validated). An older run reads "Scope not recorded", with its groups. A validation decision targets the assets of the case only: one that names another host is refused.
- **Risk** gives the treatment plan, then what OpenCRQ prices for the risk scenarios of the case: **Before the fix**, **After the plan (simulated)**, and the **Loss avoided** between the two. Once the re-test passes and the scenarios are priced again, **After the re-test** replaces the simulation, with "Re-priced on" and the date. **Open the scenario in OpenCRQ** opens it. The CTEM loop agents record these figures. Without access to OpenCRQ, the section reads "Expected loss figures exist in OpenCRQ: restricted to OpenCRQ readers".
- **Remediation** numbers its steps: **Fix chosen**, **Ticket**, **Production change** and **Re-test**. Each step shows only once it has content.
- **Decisions** holds the decisions that no other section owns: those of scoping, such as **Close at scoping as not relevant**, and the decisions to close at the end of the loop. **Close at scoping as not relevant** is for a threat case whose relevance is below the **Threat relevance minimum** of the [prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy), 50 by default. Its **Evidence requests** list the evidence asked on the assets, **Evidence requested** then **Evidence received**.

The **Fix chosen** step of **Remediation** shows the options of the remediation decision as cards, except while you can answer it, when the decision card lists them. Each card has the option as its title, then its facts, such as **Residual risk**, **Time to apply**, **Pre-approved runbook**, **Not priced** or **Before applying**. A chip warns when an option **Applies beyond this case** or is **Not undone by reopening the case**. Once the decision is answered, the chosen card reads **Chosen** and the others are dimmed. A free-text answer dims them all: its record reads **Answered in free text** in **Option chosen**, and quotes the **Answer given**. Every decision of the case then reads **Being applied** while a run applies it, or **Not applied** when that run failed.

Other open decision cards of the case sit in the step of **Remediation** that they block:

- **Fix chosen** holds the hunt card of the PIR desk, which asks whether the hunt package of the threat goes to the live graph.
- **Production change** holds the production change of a detection rule and the cards on a detection gap.
- **Re-test** holds the others, such as a failed execution to fix or accept before the next re-run.

The step counts them, such as "2 decisions in this step, 1 waiting for you". Several cards read as tabs, each with the title of its decision or "Decision 1", and a dot marks a tab that waits. Each card gives its status, **Waiting** or **Being applied**, then what it asks, such as "How to close the detection gap the case found". Answer it in place. Without the right to, the card reads "Only an administrator or a member of a group whose role carries Decide on CTEM cases can answer this decision." When the card cannot be answered there, **Open card** opens it. Once answered, it reads "Decision recorded. The loop is applying it." until the loop has applied or cancelled it.

The filing cards of the PIR desk are listed apart, under **Related intelligence**: "Intelligence drafts linked to this case. They are not decisions of the case." Each one gives its title, else "Intelligence draft", with **Open card**. They never make the case wait.

### Read the validation of a case

The **Validation** section of the case page numbers its steps: **Exposure proof**, **Validation decision** and **Re-test**. A step with nothing to show is left out. Every person who reads the case reads it, in every edition.

Each check of a step gives who ran it, or "Recorded by a person", its result, its date, its scope, its note and its **Run order**. The result reads, for example, **Exposure confirmed**, **Passed**, **Not exposed**, **Failed**, **Pending**, **Inconclusive**, **Passed, not conclusive** or **Start not confirmed**. A step shows its 3 newest checks, and a button such as "Show 2 older checks" lists the others. **Hide older checks** folds them again.

A check opens what proves it, one button each:

- **Open in** and the platform, such as OpenAEV, opens the record of the check itself.
- **Open scenario in** and the platform opens the scenario that the check ran.
- **Open device** opens the device that the check read.
- **Read by an agent** opens the run of the agent that read it.

A check with no reliable page has no button. When you cannot read the platform of a check, it reads "You cannot read OpenAEV, so the record of this check is not shown." The **Validation decision** step opens with **Open scenario in** and the platform, for the scenario of the case, unless a check already gives that button.

When the case was reopened, the checks made before sit under **Earlier checks**, with their count: "Made before the case was last reopened." **Hide earlier checks** folds them again. The newest conclusive check that proves the exposure stays among the current checks, and so does a check that proved it while the case was closed.

When a newer check proves the exposure, the validation decision it contradicts reads **No longer current**, with the date of that check. **Show the earlier decision** reads it again, and **Hide the earlier decision** folds it.

A check that does not prove its point says why:

- A passing check of a patch or upgrade case that does not read the running version: "To make it conclusive, run a check that reads the running version on the asset: an authenticated scan or an agent."
- A check that a port is closed when no control host answered: "No control host is recorded as answering, so this check does not prove that the port is closed."
- A passing test that a person recorded: "A passing test does not show that the fix is installed."

A check that an agent records opens its record only when the agent names that record in its source. Agents need the Enterprise Edition.

:::example[Julien Bernard reads why a gateway case stays open]
On the case "Upgrade Example Networks Example Edge Gateway to a fixed version", Julien Bernard opens **Validation**. Under **Exposure proof**, an OpenAEV check of 2 Apr reads **Exposure confirmed** on the Paris data center edge gateway. Under **Re-test**, a check of 14 Apr reads **Passed, not conclusive**, with "To make it conclusive, run a check that reads the running version on the asset: an authenticated scan or an agent." He clicks **Open in** OpenAEV to read the run, then asks for an authenticated scan of the gateway.
:::

### Check a case now :ee[]

This requires the Enterprise Edition with AI switched on. Without it, XTM One still reads the issues of the case every 15 minutes, and you record a validation by hand: see [Work a case without agents](#work-a-case-without-agents).

On an open case, **Check now** asks the fleet that runs the case to read its source again at once, for a person who decides on CTEM cases. On hover, it reads "Read the source again for this case now. The planned next check stays." The button is greyed out, with the reason on hover, when:

- AI is turned off on this platform.
- "A check of this case is running".
- The case was asked to run less than 10 minutes ago. The tip gives the time you can check it again.
- "No active fleet runs this case. An administrator can turn one on in Fleets."
- The fleet that runs the case has no active automation for checks, "Case check requested". An administrator turns it on in [fleets](/xtm-one/build/fleets/).

While it runs, the case page reads "Checking this case: reading its source again". It then reads "Checked", the date and the source read, with the devices still open, such as "2 devices are still open.", or the open devices that were not read. A failed check reads "Check of", the date, and why, such as "OpenAEV could not be read." A check that gives no result within 30 minutes reads as failed. A check never moves the planned next check of the case.

### Chat with the fleet about a case :ee[]

The chat needs the Enterprise Edition. Without it, the case page and its **History** give you the same facts to read yourself. When an active fleet runs the case, **Chat**, on the case page, opens a new conversation with the orchestrator of that fleet. The conversation is bound to the case, so each of your questions carries it, and nothing is sent until you write. Hover **Chat** to read the name of the agent, such as "Chat about this case with Loop Orchestrator".

The button is hidden when no fleet runs the case. It is disabled, with the reason on hover, when AI is turned off, when the fleet has no orchestrator, or when you cannot chat with its agent. An agent built for automations only cannot chat either. See [Ask the agents](/xtm-one/use/chat/).

### Read a post-quantum case

XTM One opens one post-quantum readiness case per asset group whose endpoints a quantum computer would break. The attack surface reading finds them: a classical-only key exchange, a protocol below TLS 1.2, or certificate debt such as an RSA key below 3072 bits. The case reads, for example, "Post-quantum readiness of Paris data center: migrate 3 endpoints", and its fix family is **Migrate cryptography**.

**Cryptographic components** lists the components that the discovery sources found on the assets of the case, the quantum-vulnerable first. Each one gives its **Asset**, whether a quantum computer breaks it in **Quantum**, its **Kind** and its **Source**. The card counts the components a quantum computer would break, or reads "No component on these assets is known to be quantum-vulnerable."

**Data context** sets how long the data behind each asset group must stay confidential, which prices the case in OpenCRQ:

:::steps
1. Set the **Sensitivity lifetime (years)** and the **Decryption horizon (years)** of each group, from 0 to 100. The horizon is 8 years by default. A group with an empty lifetime is left out. Under a group, the link to the data stores behind it lists their labels.
2. Click **Confirm and price in OpenCRQ**. XTM One writes the longest lifetime and the shortest horizon to the harvest-now, decrypt-later risk scenario of the case in OpenCRQ.
:::

Nothing reaches OpenCRQ before you confirm. When the case links no single harvest-now, decrypt-later scenario, link one in OpenCRQ, then confirm again. Without a data-security platform, the card says so, and the lifetime stays as entered in OpenCRQ. The **History** records "Recorded the data context".

### Check the version match before you decide

On an upgrade case, the remediation decision and the mobilization decision start with a version match line, such as "Version match: running 10.2.1 on 3 asset(s); affected unknown: OpenCTI holds no affected versions; fixed 10.2.9." The line gives the versions your assets run, the affected range OpenCTI holds, and the fixed version. When no inventory source reports the product, XTM One reads the version that the signals of the case report, else the versions that a conclusive validation read on the hosts.

When OpenCTI holds no affected range, the fixed version decides:

- "Vulnerable by version:" counts the assets below the fixed version, per the asset inventory.
- "Not below the fixed version:" says that every asset compared runs the fixed version or later.

"Exposure proven:" names the conclusive exposure validations of the case, by product and day, such as "by OpenAEV on 30 Nov 2026". When nothing decides, the card says "Proposed without version matching:" with what is unknown, and asks you to verify the running version before acting, unless an exposure validation proves the exposure.

When an upgrade case moves to a higher fixed version, for example on an alert of the same package that names one, the **History** records "Changed the target version". Each open decision of the case filed for the old version gets a note, such as "Case retargeted from 4.17.20 to 4.17.21: this decision was filed for 4.17.20, which no longer closes the case." The note asks to cancel the decision and file it again for the new version. An answer to such a decision is recorded but never applied while the case holds the other version: the decision keeps waiting.

The **History** groups every change by CTEM phase, with its actor: **System**, a person, or **Agent**. It records the creation, the signals and issues, the changes of status, owner and due date, the splits, the merges, the expected loss and the notes. An event about an issue or a signal names it, such as by its CVE. A note reads as formatted text, and its **References** list names the runs, work items, decisions and cases it cites. Other events include:

- "Asked the loop to run again", when a person or a supervising run asks the CTEM loop to work the case again, such as after an approved re-scope.
- "Asked for evidence", "Evidence received" and "Evidence request closed", with "Case closed by the platform" when the case closing ended the request. The **Evidence requests** of **Decisions** read the same.
- On a post-quantum case, "Compliance deadline at risk" or "Compliance deadline overdue", with the requirement, its deadline and the endpoints that still owe it.

If a link opens **Case not found**, the case does not exist, or none of its issues or signals is visible to you.

## Replace a ticket that no longer exists

The ticket of a case shows next to its owner, on the case page: the ticketing system and the key, which opens the ticket, its status, such as **Ticket done**, and the state of the sync: **Linked**, **In sync**, **Description outdated**, **Read overdue**, **Read failed** or **Sync error**. Hover the state to read since when, and what to fix:

- **In sync** gives the last read and the status in the ticketing system, such as "Last read 5 minutes ago, status in the ticketing system: In Progress."
- **Description outdated** means the ticket was read, but its text no longer says what the case says. It gives why: the text holds words XTM One does not replace, to check and correct in the ticketing system, an update waits for an upcoming sync, the ticketing system refused the new text, or the case lists no affected asset now. See [Choose where tickets open](/xtm-one/use/ctem-cases-configuration/#choose-where-tickets-open).
- **Read overdue** means the sync has not read the ticket in a full cycle, and gives its last read.
- **Read failed** gives the day the last read failed, with the fix. The **Tickets behaviors** of the **Response** tab, behind the **Configuration** button of :menu[CTEM > Cases], set where tickets go.

When someone deletes the ticket in Jira or ServiceNow, the sync can no longer update it. The case page then shows **The case's ticket no longer exists**: "The ticket no longer exists in the ticketing system: relink the case to an existing ticket or create a new one." In Jira, XTM One reads the ticketing project again first: when the project itself does not exist or cannot be read, the state asks you to fix the ticketing project in the settings instead.

Replacing the ticket needs **Decide on CTEM cases** or the admin role:

:::steps
1. To follow a ticket that already exists, type its key in **Existing ticket key**, then click **Relink**. XTM One reads the ticket first, then syncs the case with it.
2. To have XTM One open a new ticket instead, click **Create a new ticket**. Only an open case gets a new ticket: on a closed one, link an existing ticket.
:::

XTM One keeps the reference of the old ticket on the case, but no longer syncs it. When nothing changed, the field says why, such as "This key could not be read in the ticketing system. Check the key and try again." or "The case is already linked to this ticket.". A new ticket that the ticketing system refuses to create is retried by the sync, and the state says when it tries next.

A ticket that XTM One did not create, such as an existing ticket you relink, keeps its title, fields, description and status. XTM One only adds comments to it, the approved steps of the plan included. When the case closes or opens again, one comment says so: "This ticket was not created by XTM One: its text, its fields and its status are left to its owner."

On a ticket it created, XTM One rewrites the description only while it still reads what the sync last wrote. When someone changed it, XTM One keeps it and adds a comment with the steps of the plan: "XTM One left the description of this ticket as it is".

## Let agents update cases :ee[]

This requires the Enterprise Edition with AI switched on. Without it, you update the cases yourself: see [Work a case without agents](#work-a-case-without-agents). The built-in agents **Loop Orchestrator**, **Vuln Orchestrator**, **Remediation Coordinator** and **CTEM Mobilization Analyst** work on cases from the [chat](/xtm-one/use/chat/) or in their runs. They list and read cases, split, merge and update several at once. They change the owner, the due date, a note or the status, record tickets and validations, and decide the remediation.

An agent note that says the case waits for a person is refused until the decision card of that wait exists.

An agent that updates a case or records a validation passes, in `signals_read`, the signals it read. Its own close of the case is refused when signals joined the case since that read. Its answer then names the signals that joined, with the count of signals and how the case would have closed, so the agent reads them before it closes. A close that a person answered on a decision is never refused this way. The answer to a merge names the signals that each case brought.

An agent can withdraw its own remediation card while nobody has answered it, in a run that no person started or spoke in. Unlike the cancel of a person, this withdrawal does not hold back the next card: the corrected card of the agent is filed. Past a limit of withdrawals with no new fact, the agent corrects the card in place instead. A case has one open remediation decision at a time.

On a validation card, an agent reads the security system collector check of OpenAEV on the steps that the launch plays. When a running collector answers their detection and prevention, the launch is scored: the card says nothing against the run, and the agent is warned when an option waits for a collector repair that the launch does not need. An expectation on logs that no collector answers is not scored, and calls for no repair. The health check answer that the agent reads gives the reason the collector check fails.

A case that an agent reads gives the newest 20 entries of its **History**, their total and where the next page starts. The agent pages the rest with `history_offset` and `history_limit`, from 1 to 100 entries. It keeps one kind of entry with `history_kind`, such as `applied_change`, or reads one entry by its `id` with `history_id`. A page of the history alone also counts the entries of each kind.

A time later than the write, in the evidence, note or reason of an agent, is named to the agent in its answer only. The **History** never records it: only the agent knows a plan from something it saw.

An agent can record an evidence request that no connected source reads, with the remediation it proposes instead. When the scoping finds the exposure unproven and below the relevance bar, the request is still recorded. The answer warns the agent that the exposure is not confirmed, so that it says so to the person who reads it.

An agent that asks for evidence on a case names the assets to check by their host names, such as `web-01.example.com`, separated by commas, semicolons, new lines or "and". XTM One never reads a part with words, such as "all developer laptops", as a host, and never guesses hosts from it. It answers the agent with the parts it did not read. The case that agents read lists up to 10 such parts of its open evidence requests, so the agent can name the hosts instead.

An agent that maps a vendor advisory ID, such as a `GHSA-` or `AIKIDO-` ID, to its CVEs records those CVEs on the case, CVE IDs only. The signals that name that advisory then read the facts of those CVEs from OpenCTI.

An agent can also rename a case whose title no longer fits, such as a patch title that names one device of many. The new title holds at most 200 characters and comes with a reason, and the **History** records the change with that reason. The open decisions of the case take the new title.

A ticket an agent records on a case, in the ticketing integration of the CTEM case sync, joins the sync: XTM One then follows its status as it follows the tickets it opens. A ticket of another integration stays a reference that the sync does not manage. An agent can also replace a ticket that no longer exists, by relinking an existing ticket or opening a new one. An agent that links an existing ticket without replacing the current one keeps a live current ticket: XTM One reads its status beside the new one, until it is gone or cancelled.

An agent that finds a detection gap in a simulation records it on the case that the simulation validates, and files a decision for you, such as "Deploy the drafted detection rule?". The simulation must be one the case records, as a validation or on its attack path: a copy of the validation scenario run outside the case is recorded on the case as a validation first. The gaps of one asset that share a root cause and a fix make one card. Its title names their techniques and root cause before the case, such as "Detection gap T1087.002 + T1041 no rule on case:" and the case title. A technique that joins the card updates its title.

The options of a gap card are:

- **Done**, which applies nothing: it confirms the fix is in place, and the detection desk then re-tests the techniques. Its effect names the control and its scope, such as "Confirms Attack surface reduction rules (tenant-wide) is in place; the desk then re-tests T1059.001." A technique that came with another control is named apart, such as "Done does not cover T1041: another control is needed."
- **Accept as residual risk**, when controls are missing: the case records them, without a re-test.
- **Declined**: the gap stays open on the case.

A rule that fired without a response action is a production change on that rule instead, one decision per detection rule, such as "Apply the response action "isolate the device" to the detection rule …?". Its options are **Apply the change**, **Accept as residual risk** when controls are missing, and **Declined**. The decision goes through the `ctem.production_change` gate: when the gate does not wait for a person, the agent applies the change without a card. A miss of the collector, proven by a direct read of the source, is recorded as detected, with a product defect on the case and no card.

An agent that records a detection change it applied reads, in its answer, the other live changes of the case on the same technique and scope. These are facts, not a verdict: two rules on one technique do not always detect the same thing. The agent compares the rules, then asks a person or leaves them. XTM One files no decision to remove a rule on its own.

The decision card describes the case and its remediation in whole sentences. A sentence that holds the identifier of a simulation, an inject or a rule reads "(Detail with its id in the item description.)". The whole text stays under **Full context**.

An agent acts as the person of the conversation or the run, and sees only the cases that person sees. It accepts a risk only to apply the acceptance a person answered on a decision of the case. It resolves a case only with evidence or once a person chose to reject and close it, and deletes one only for an admin. It reads the same **Assets** table as the case page, up to 50 rows. The **History** records each of its changes as **Agent**.

:::example[Grand Meridian closes an exploited gateway flaw]
On Monday 13 April 2026, Hélène Marchetti, the CISO of Grand Meridian, opens :menu[CTEM > Cases]. **Open** holds "Upgrade Example Networks Example Edge Gateway to a fixed version", **Critical**. A signal on the Paris data center edge gateway opened it: its CVE-2024-3400 is in KEV with a CVSS score of 10.

She selects it, assigns it to Julien Bernard of the security operations center (SOC), a member of `CTEM Operators`, and sets the due date to 20 April. Julien opens the case and clicks **Start**: it moves to **Remediating**. On 17 April, he resolves it with the evidence "Change CHG-2026-0414: every Example Edge Gateway upgraded; OpenAEV validation run passed".
:::

## What's next

- [Follow the funnel and the cases](/xtm-one/use/dashboard/#follow-the-funnel-and-the-cases) on the dashboard.
- [Set the prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy) that sets the scope minimum and the SLA.
- [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- [Ask the agents](/xtm-one/use/chat/) to prepare the fixes, in the Enterprise Edition.
- [Review what the agents did](/xtm-one/use/work-history/).
