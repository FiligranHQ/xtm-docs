---
title: Follow the signals that start the CTEM loop
description: Read the CTEM signals of XTM One and why the loop opened a case or stopped each one, triage them, add the sources that feed each signal type, and push their findings to the other modules.
doc_type: how-to
products: [xtm-one]
personas: [soc-manager, soc-analyst, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-31
---

A signal is a change in your exposure: a new vulnerability on a software you run, a leaked credential, a host newly seen from the internet. The **Signals** page lists every signal your sources recorded, where it came from, and what the CTEM loop decided for it. You see which signals opened a case, which wait and why, and you triage the ones the loop set aside. Administrators add the integrations XTM One reads findings from, route them to the signal types they feed, and push their findings to the other modules of the XTM platform.

XTM One sees your exposure through three lenses: **Inside**, what your own tools see in your environment; **Outside**, what an attacker sees of you from the internet; and **World**, what happens in the threat landscape that may concern you. Each signal has one of twelve signal types, or trigger paths, spread across the three lenses. A source delivers its signals live, as a **Live listener**, a **PIR playbook** or a **Signed webhook**, on a schedule, as a **Scheduled pass** or a **Cases recompute**, or with the syncs of an integration, as an **Asset sync**. Some live sources are objects XTM One installs inside a module, such as the OpenCTI live trigger and the OpenCTI PIR playbooks.

:::warning
Some controls of these pages change data, not only the view:

- The **Case opening** switch of **Signals configuration** decides whether confirmed signals open cases.
- **Pause** and **Remove** on a source decide whether XTM One reads its integration at all.
- **Disable** and **Purge a source** on a destination withdraw from a module what XTM One pushed to it.
- The trash icon **Purge all signals** of **Signals** deletes every signal and the cases they opened; by default it keeps the cases made by hand and the signals they hold.

To show the pages to someone, read them; turn a switch or open the purge only when you mean it.
:::

::screenshot{id=xtm-one-ctem-signals-list alt="The Signals page of Hélène Marchetti: Configuration and the purge icon at the top right, the four summary cards, the state filter from All to Case closed, then the table with the signal CVE-2024-3400 from OpenCTI on the signal type New vulnerability on a running version, Case opened, with its case Upgrade Example Networks Example Edge Gateway to a fixed version."}

## Before you start

- The **CTEM** menu shows in XTM One mode, to administrators and to users whose role carries a CTEM capability, such as **View CTEM signals**. Every new account joins the `CTEM Viewers` group. Anyone else who opens `/ctem/signals` lands on the home page. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- Any CTEM right reads every signal and every tab of **Signals configuration**. To dismiss, restore or check signals again, or to open a case from them, you need **Decide on CTEM cases** or the admin role.
- Only administrators add signals to the inventory, purge the signals, and turn case opening on or off. They alone add, pause, route and remove the sources, and turn the destinations on.
- Signals call no model: the sources, the scope gate and the triage work in every edition, and with AI switched off. Only the agents that record or read signals need the Enterprise Edition.
- Most signal types need a source: [connect OpenCTI, OpenAEV or OpenCRQ](/xtm-one/build/integrations/) to XTM One first.

## Read the signals

Open :menu[CTEM > Signals]. Each signal has a signal type, also called a trigger path: the kind of change it records, such as **New vulnerability on a running version**. The **Configuration** button, at the top right, opens **Signals configuration**. A red dot on it reads "A source or a trigger path is in error", and an amber dot "A webhook waits for its secret". Four cards sum up the signals. **Unmatched** and **Signals with a case** open the list on their state; **Signals in 30 days** opens the list of every signal:

| Card | What it counts |
| --- | --- |
| **Signals in 30 days** | The signals of the last 30 days. Below, the count of all signals |
| **Unmatched** | The signals the loop set aside: what they name is not in your inventory, no running version is proven, or they wait for a case to join. Below, the count of new signals |
| **Signals with a case** | The signals that opened or joined a case still open. Below, the count of open cases |
| **Signal types connected** | The signal types with a source on, such as "4 of 12 signal types connected", with the logos of their sources. **Sources** opens the trigger paths of **Signals configuration** |

A figure written short on a card, such as 1.2K, gives its exact value, one line per figure, when you point at the card or reach it with the Tab key.

Above the table, the state filter gives each state with its count:

| State | Meaning |
| --- | --- |
| **New** | The loop has not decided yet: the reason reads "Waiting for reconcile". A signal also stays there while OpenCTI does not answer the read it needs. An asset OpenAEV listed waits there as **Waiting for a port scan**, until a port scan answers on it. A signal waits there too when several assets of your inventory carry the name it gives, and it does not say if it is the one linked to a primary asset |
| **Confirmed** | The signal passed the scope gate and waits to open its case, for example while case opening is off |
| **Unmatched** | The signal names nothing your inventory holds: "Not in your inventory". Or no running version is proven: it matched a software by name only, or an agent recorded it on hosts without their version: "Version not verified". Or it waits for a case to join, and its state reads **Waiting for a case**. It hits a threat hunted for a priority intelligence requirement (PIR) that has no open case yet. Or none of its assets runs the product of the open upgrade case of its fix |
| **Discarded** | Someone dismissed it, its source or other signals contradicted it, its account is disabled, or the policy excludes it. Also a vulnerability whose assets all run the product at or above its fix, a host no source of your inventory saw within the stale threshold, an asset OpenAEV listed on which a port scan found no port open, and an alert on a temporary private fork GitHub opens for a security advisory |
| **Watchlist** | The policy holds the signal: below a threshold such as the scope minimum or a CVSS minimum, an accepted risk, a third party none of your primary assets depends on, a missing score the policy holds, no internet exposure where the policy requires it, no risk scenario, or an unknown criticality. Also a mitigation regression of an OpenAEV scenario whose targets are not in your inventory, a device a person accepted as a risk for the same CVE or fix, and a signal seen again with nothing new since its case was resolved: a host a passive lookup still lists, the devices of a case closed as not relevant to your organization or by a person's decision, or a computer not seen active since its stale asset case was closed |
| **Case opened** | The signal opened or joined a case that is still open |
| **Case closed** | The signal opened or joined a case that is now closed: its **Case** reads "Case closed" |

**All** counts every signal, the signals of closed cases with them.

When OpenCTI does not answer, the signals that need an OpenCTI read wait in **New**. A warning above the table, **OpenCTI is not answering**, says since when and how many signals wait. XTM One reads them again after 5 minutes, then less and less often, up to every 80 minutes, until OpenCTI answers.

XTM One reads the signals of OpenCTI with an OpenCTI account that can read its knowledge. When OpenCTI answers but no account can read it, the signals that need that read wait in **New** with the reason "No OpenCTI account": they are "Decided again once an account can read OpenCTI". A warning above the table, **No account can read OpenCTI**, says since when and how many signals wait. Administrators read "Give the Run as user of the OpenCTI source an OpenCTI account that can read its knowledge, or choose another user.", with **View sources**, which opens the **Sources** tab of **Signals configuration**. The others read "Ask an administrator to give XTM One an account that can read OpenCTI." This is no outage of OpenCTI: see [Turn a source on or off](#turn-a-source-on-or-off) to change who the source runs as.

Each row gives the **Signal**, its **Signal type**, its **Lens**, its **Source**, its state with the reason under **State and why**, when it was **First seen**, and its **Case**. On a narrow screen, the **Lens**, **First seen** and **Case** columns are hidden, and the lens shows as an icon in the **Signal** cell.

A CVE from OpenCTI gives two signals: one for the vulnerability published, and one for the software OpenCTI says has it. The second is one signal per CVE: every product OpenCTI names, with its versions, goes into its evidence. The loop decides it on these products only. Its lens is **Inside** once one of them is in your inventory, and **World** while it reads "Not in your inventory". The **Signal** cell of an Inside signal reads the CVE, a dot, then its first product family. Both signals read **New vulnerability on a running version** under **Signal type**, whatever their lens and state: **State and why** gives what the loop found.

The rows are sorted by **First seen**, newest first: click a column header to sort them by that column. Choose 10, 25, 50 or 100 **Rows per page**, 25 by default: your browser keeps your choice. Type in **Search signal, type or source** to find a signal by its subject, its source or its signal type. Filter the **Signal type** and the **Source**. **Export CSV** downloads every signal the state, the filters and the search keep, not only the page.

The counts of the filters cover every signal, not only the page. Each option of the **Signal type** and **Source** filters shows its icon and how many signals it keeps under the other filters and the search. An option that keeps none is dimmed, and the **Source** options list the most frequent first. A source you picked stays listed even when it keeps none, so you can clear it. The counts of the state filter leave out the signal type, the source and the search. Beside the logos of your integrations, the **Source** column reads **Manual** for the provider `manual`, a signal a person recorded, and **API** for the provider `api`. A signal posted through the API shows the provider its caller named. A signal an agent records with the [CTEM tools](/xtm-one/build/tools/) shows the integration whose data the agent read, else "XTM One". The source the agent wrote stays in the evidence of the signal. When that source feeds nothing on the signal type, a later sighting by an agent tool that names a connected integration moves the signal under that integration. Its state, its decision and its case stay. This never applies to **Blind spot or coverage gap** and **Stale or orphaned asset**. A provider named after its vendor or product, such as `microsoft_defender_tvm`, `mde` or `ms-defender`, reads as its integration, Microsoft Defender XDR, with its logo. The **Source** filter then gives one option per integration, the older spellings counted under it. A provider XTM One does not know shows a plain sources icon. A signal that several providers saw in one attack surface pass names each of them with its logo, such as "Shodan, Censys", and the **Source** filter keeps it under each provider.

A link from the exposure funnel of the [dashboard](/xtm-one/use/dashboard/) opens the list on a stage of the funnel, with a line above the table such as "Exposure funnel stage: In scope", "Exposure funnel stage: Validated" or "Recorded since" and a time. **In scope** keeps the **Unmatched**, **Watchlist**, **Confirmed**, **Case opened** and **Case closed** signals, and **Validated** the last three. No state of the filter is selected then. **Clear** lifts the stage and the time, and keeps your other filters.

The reason says why the loop stopped the signal, such as "Asset criticality Medium, below High. No primary asset linked.", or "Dismissed by" with a name. A signal held for its criticality names both sides of the rule of the prioritization policy: the level of its asset against **Minimum asset criticality**, and that of its primary asset against **Minimum primary asset criticality**. Its next step says what lets it in, such as "Becomes a case if its asset reaches High, or supports a primary asset at High or above". A signal decided by an earlier version keeps its sentence, such as "Criticality Medium below the scope threshold High". A signal matched on a software name only gives the number of assets it matched, and waits: "Becomes a case once an asset reports the affected product with its version". An asset sync that reads the software of devices with their running versions, such as the Microsoft Defender XDR one, decides these signals again, whatever source recorded them, oldest first. It also decides again the signals of any source left "Not in your inventory" that name a product it read, with a version or not. An open vulnerability finding of an endpoint source, on the same CVE and the same asset, also proves the running version. A vulnerability discarded because your assets run a fixed version reads "Not affected", with the number of assets: it "Becomes a case if an asset reports a version below the fix". A vulnerability joins the open upgrade case of its fix only when one of its assets runs the product of that case. Otherwise it reads "Not joined: none of its assets runs the product of the open upgrade case covering its fix". It "Joins the upgrade case once one of its assets is seen running the product". This never holds back a package of a repository, nor a signal that names no asset. The thresholds come from the [prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy). With no source connected, the table reads "No signal yet: no source is connected."

A vulnerability that an agent records with the [CTEM tools](/xtm-one/build/tools/) on hosts, with no running version, waits as "Version not verified" too, even for a CVE on the CISA KEV list: the hosts it names are proven, not their version. A **New vulnerability on a running version** signal with no proof, whose primary asset is inferred only, opens its case at P2 at most, never P1: see [how cases are built](/xtm-one/use/ctem-cases/#how-cases-are-built).

Other reasons say what the loop could not read:

- A CVE that no source scored with a CVSS is weighed on the severity its source gives, such as "Severity Medium, with no CVSS read: below the policy minimum of High".
- When the policy requires a risk scenario and OpenCRQ is not connected, the signal reads "A risk scenario is required and OpenCRQ is not connected". It "Becomes a case once OpenCRQ is connected and a risk scenario holds it".
- OpenCTI can name a vulnerability in another catalogue than CVE. Such a vulnerability is decided as its CVE when OpenCTI gives one, and matched on its software when OpenCTI names some. With neither, it goes to **Watchlist**: "No CVE and no affected product known for this vulnerability yet". It is "Decided again once OpenCTI names a CVE or an affected product for it". When another signal already follows its CVE, it reads "Same vulnerability as" that CVE, "which another signal follows", and is "Decided with the signal of" that CVE.

A signal about a host closes as not relevant when every source of your inventory last saw that host before the stale threshold. That threshold is **Stale after (days)**, 30 days by default, on the **Stale and removed assets** card of the inventory's **Configuration**: see [When the asset is stale](/xtm-one/use/ctem-asset/#when-the-asset-is-stale). The reason names the host, the source and the days, such as "Not relevant: LYO-KIOSK-07 not seen by Microsoft Intune for 45 days (threshold 30 days)". A source XTM One does not know reads "its inventory source", and a host with no source recorded reads "any inventory source". The same device seen within the threshold, under another name or by another source, keeps the signal live. A new sighting of the host, or the next check after your inventory changes, decides the signal again: "Decided again once an inventory source sees this host". The **Blind spot or coverage gap**, **Stale or orphaned asset** and **Control or evidence decay** signals never close this way.

The daily check of the inventory raises a **Stale or orphaned asset** signal only on the assets of an inventory sync that recently looked for them: see [Feed the inventory from your platforms](/xtm-one/use/ctem-inventory/#feed-the-inventory-from-your-platforms). When it records nothing because of a sync, its source says why: "An inventory sync is off: its assets are not judged stale until it reads again", "An inventory sync has no recent run: its assets are not judged stale until it reads again", or "An inventory sync runs once: its assets are not judged stale until it repeats".

A computer whose newest case of this kind was resolved opens no new case while no source has seen it active since the close. Its new **Stale or orphaned asset** signal goes to **Watchlist**: "Not seen active since its case was closed". It "Becomes a case if it is seen active again, then goes silent", and the resolved case records the sighting in its history. A case closed by decision or as an accepted risk keeps its own rule, and a computer with no last-seen date opens its case as before.

XTM One also looks for the blind spots of your EDR fleet in the inventory. On **Blind spot or coverage gap**, its source "The inventory evaluation finds a device that no EDR sensor reports" is off by default: it records nothing until an administrator turns it on in **Path settings**. It runs with the daily evaluation of the inventory, once a Microsoft Defender, CrowdStrike Falcon, SentinelOne or Tanium source holds devices. It records one signal per host, named after the host and its cause:

- "no EDR sensor reports this device".
- "its EDR sensor has not reported for 45 days (threshold 30)", past **Stale after (days)**, or "the EDR still sees this device check in, but its sensor sends no activity".
- "an EDR sensor reports a possible duplicate of this device (same hostname), kept apart by the inventory: merge or split the two records", for a host with no sensor of its own whose possible match in the inventory has a sensor active within the threshold. The host is not uncovered: the inventory holds it twice.

The evaluation records no signal on a host a person retired, with a lifecycle tag or by excluding its EDR record from its sync. Nor does it on a host whose last case was closed as not relevant and that no source has seen since. A host with no sensor that every other source stopped seeing past the threshold is a stale asset, not a blind spot. These signals roll up into one case per cause: see [how cases are built](/xtm-one/use/ctem-cases/#how-cases-are-built).

### Follow a signal through the loop

Click a row to open **Loop trace**, the path of the signal through the loop. Its address ends with `?signal=` and the signal's identifier, so you can share it. The panel gives:

- **Initial event**: the signal type and its lens, the subject, the state with its reason, the **CVSS**, **EPSS**, **Criticality** and **Confidence**, how many times it was **Seen**, and the evidence of its source. A **Blind spot or coverage gap** signal on a device whose EDR sensor checks in but sends no activity, such as a Defender sensor without data, adds **Sensor coverage** and the **Last check-in**. An asset OpenAEV listed adds **Port scans read**.
- **Loop progress**: each gate with its **Decision**, its **Reason** and its **Next step**, such as "Becomes a case if criticality rises to High". A signal with a case offers **Open case**, and the stages after **Case opened** follow the case: each stage it passed with its time, **Skipped** for a stage the case skipped, and **Waiting** for the stage it is at. The last stage says how a closed case closed. A signal that joined an older case reads **Joined the case** at its own time, with "Case opened" and the date of the case. The stages the case finished before the join read "Case step, before this signal", dimmed. A signal that waits for a case reads **Parked** at **Case opened**, with its **Decision**, its **Reason** and its **Next step**.
- **Policy funnel**: each rule of the policy the signal passed or failed, such as **Vulnerability severity minimum**, **Development dependency** or **OpenAEV finding type**. A rule the loop could not check reads **Not checked**. The **Criticality** rule gives each side, such as "Asset: Medium < High" and "Primary asset: none linked". The last line gives the result of the scope gate, such as "Scope gate: In scope" for a signal that waits for a case.
- **Scope and criticality**: the **Matched assets**, the **Criticality** and the **Scope threshold**, with the risk scenarios read.
- **Primary assets reached**: the primary assets the signal touches. When several assets of your inventory carry the name the signal gives, and only one of them is linked to a primary asset, it reads "None counted: several assets share this name". The signal waits in **New**, and is "Decided again once your inventory or a new sighting tells these assets apart".

On a case page, a signal under **Opened by** opens the same panel, with **Open in Signals**. See [how cases are built](/xtm-one/use/ctem-cases/#how-cases-are-built).

### How signals are recorded

A source records a signal once. When it sees the same thing again, the signal moves its last sighting and counts one more under **Seen**. An **Unmatched** or **Watchlist** signal is then decided again; any other keeps its state, its decision and its case. A signal its source gives no identifier of its own is told apart by its subject and the CVEs it names. One device seen for two CVEs gives two signals, and a later sighting never drops a CVE an earlier one named. Such a signal that names no CVE is told apart by what it found: the ATT&CK techniques its evidence names, such as T1003, else its title. A credential dump and a blocked connection on one host are then two signals, and a finding recorded before version 1.261221.0 stays the same signal. OpenCTI relates a CVE to one software per affected version, and some vendors to one software per hardware model. XTM One records one signal per CVE, and merges the products and their versions into its evidence. The product family leaves out a build tag and a version repeated in brackets: `ggml llama.cpp b3309 (b3309)` counts as `ggml llama.cpp`. Signals come from the live listeners of your integrations, from scheduled passes, from signed webhooks, from agents with the [CTEM tools](/xtm-one/build/tools/), and from the API, `POST /api/v1/ctem-signals`. Recording a signal calls no model, and neither does the first decision on it: the reconcile and the scope gate apply the rules of your policy, and the state they give carries its reason under **State and why**.

A finding that an agent records with the CTEM tools, or that a caller posts to the API, with no identifier of its source, keeps the summary of its first sighting. A later sighting with another summary adds it to the evidence beside the first one, and the 5 newest are kept. When the signal is in an open case, the **History** of the case records the new summary: "signal re-seen with changed evidence: check whether a different finding joined this case". When its case is closed, the signal leaves it and goes back to the scope gate, which decides it again: it opens a case, or is held by the rules of the resolved or accepted case below.

A GitHub Dependabot alert names its signal by its advisory, its package and its repository, such as `CVE-2024-4068: braces in booking-engine`. The advisory is the CVE identifier when the alert has one, else its GitHub advisory identifier (GHSA), and the repository goes without its owner. Two alerts on one package, in two repositories or for two advisories, never read the same. A Dependabot signal named by its package alone, by an earlier version, takes this name at its next sighting. Administrators rename them all at once with `POST /api/v1/ctem-signals/dependabot/rename`: it answers how many it would rename, with up to 20 examples, and renames them only with `dry_run` set to `false`. Only the name changes: the state, the case and the dates stay.

An Aikido webhook can name an issue by its identifier alone, and its repository by Aikido's own identifier. XTM One then reads the issue and the repository from Aikido, with the access of the integration that received the delivery. The signal reads its rule, its CVE or its package, and matches the repository of your inventory by its `owner/name`. When Aikido does not answer, the signal is still recorded, with the identifier only. A repository named without its owner matches the one repository of your inventory with that name that is not a fork. A name that two repositories carry matches neither.

An OpenAEV signal about a new asset, on **Attack-surface drift**, is matched to your inventory by the asset's name, its hostname, its MAC addresses and its external reference in OpenAEV. Its IP addresses are never used: an address is shared and reused. An asset matched by its MAC address or its external reference is in your inventory, whatever its name. When an inventory sync brings in the assets of a source, the signals of that source left **Unmatched** with "Not in your inventory" are decided again.

An asset that OpenAEV lists says that the asset exists, not that a port answers on it. Its **Attack-surface drift** signal opens no case before a port scan of OpenAEV reads it. It stays in **New** as **Waiting for a port scan**: "Exposure not confirmed: OpenAEV listed this asset, no conclusive port scan read yet". It "Becomes a case once OpenAEV finds a port open on it". XTM One reads the port scans of the asset once they finish, and matches the asset by its OpenAEV identifier only, never by its name or address:

- A port found open decides the signal again, and the open ports join its subject, such as "open on 443/tcp".
- A scan that found a port open that OpenAEV has not named yet reads **Waiting for port name**. The signal "Becomes a case at the next read of this scan, even if the port has no name by then".
- A scan wide enough that found no port open discards the signal, such as "Not exposed: 65.5K ports scanned over TCP, none open". XTM One still reads the asset, less often, and the signal "Becomes a case if OpenAEV finds a port open on it".
- A host that did not respond, or a scan cut short, decides nothing.

In **Loop trace**, the **Port scans read** block of **Initial event** gives each scan read with its date, such as "Port open" or "No conclusive answer: the host did not respond or was not scanned". A figure written short, such as 65.5K, gives its exact value when you point at it, and **Export CSV** writes the exact value.

An inventory sync also decides again the **Watchlist** signals held for scope, and confirms 50 of them at most to open or join a case. The others stay held for the next sync. `CTEM_RECHECK_HELD_OPEN_CAP` sets that number, and 0 removes the cap: see the [configuration reference](/reference/xtm-one/configuration/).

A vulnerability held on **Watchlist** for a missing score has its scores read again once it has been held for a day, since EPSS scores are published once a day. XTM One reads them in bulk from OpenCTI, the CVSS v4 score first, then v3, then v2, and asks OpenCRQ for the scores OpenCTI leaves empty. A signal now scored goes through the scope gate again, on today's policy, so a CVE that OpenCTI scores later can leave **Watchlist**. A signal still unscored stays held, and its scores are read again a day later.

One attack surface pass sends at most 100 drift and new exposure signals to the scope gate, so that a burst, such as a provider added, does not open one case per host. The others go to **Watchlist**, held for review, and open no case. `CTEM_SURFACE_PASS_SIGNAL_CAP` sets the cap, and 0 removes it: see the [configuration reference](/reference/xtm-one/configuration/). Administrators send the held signals to the gate with `POST /api/v1/ctem-signals/attack-surface/release-pass-held` and `dry_run` set to `false`: the default dry run only counts them.

A passive lookup, such as Shodan, Censys or the Google Threat Intelligence attack surface lookup, can keep listing a port for weeks after it closed. When its **New exposure** or **Attack-surface drift** signal falls on a case resolved as not exposed, fixed or closed by decision, it opens no new case if nothing is new. The signal goes to **Watchlist**: "Seen again by a passive lookup with nothing new since its case was resolved". It "Becomes a case on a new port, service or CVE, an active read showing it open, or a sighting past the quiet period". The quiet period lasts 90 days by default from the proof that resolved the case: `resolved_sighting_window_days`, in the attack surface pass of the organization profile, sets it. The resolved case records the sighting in its history, without changing its state.

Whatever its source, a signal with nothing new opens no case either on the CVE or fix of a case closed as not relevant or by decision. It goes to **Watchlist**:

- "Seen again with nothing new since its case was closed as not relevant to your organization", when the relevance of its threat stayed below the **Threat relevance minimum** of the [prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy).
- "Seen again on the same devices with nothing new since its case was closed as not relevant to your organization", when a fact nobody read yet could still raise that relevance. The close then holds only the devices its case covered.
- "Seen again with nothing new since its cases were closed as not relevant to your organization", for a signal whose CVEs several such cases hold.
- "Seen again on the same devices with nothing new since a person closed its case by decision", for a decision about a flaw or its fix: it holds only the devices its case covered.
- "Seen again with nothing new since a person closed its case by decision", for a decision about another subject, such as a threat, that the case already holds.

Something new opens a case: the signal "Becomes a case if it is reported on another device, is known exploited, matches a PIR, is proven exploitable, its CVSS rises by 1.0 or more, or its EPSS rises by 0.1 or more", over the highest scores of the case. A device that no close covered gets a case of its own. A hold that compares no device leaves "is reported on another device" out of its next step. A score the case never recorded counts as new, and so does, after a decision, a fixed version the case never named. For a flaw already known exploited, the next step leaves out "is known exploited": that fact is no longer new. The resolved case records the sighting in its history, without changing its state.

On a case closed as not relevant, a score rises only over the highest score of the case from the same source: two sources that rate one flaw differently bring nothing new. A score counts as new there only when the case recorded none, from any source. When the relevance of the threat stayed below the minimum, another device brings nothing new, unless the flaw is known exploited and an affected version is verified on that device. A signal about a device that names several CVEs is held only when each of its CVEs was closed as not relevant, by its own case or by a case whose signals name it. One CVE that no such case weighed, or that an open case works on, opens a case. Each case that holds the signal records the sighting.

A risk a person accepted on a case covers only the flaws and the devices accepted. While the acceptance lasts, a signal on those devices joins no other case for the same CVE or fix. It goes to **Watchlist** with the owner and the end date, such as "Accepted risk on the same devices, owned by Hélène Marchetti until Mar 31, 2027", and the accepted case records the sighting. An acceptance with no end date reads "with no end date" instead. When no device could be compared, the reason starts with "Accepted risk owned by". The signal becomes a case when the accepted risk ends, or before if it is reported on another device or brings something new: a known exploitation, a PIR match, a proof that it is exploitable, or a CVSS or EPSS rise. With no end date, it "Becomes a case if the accepted risk is ended". A fixed version that the case never named is not new there: the risk was accepted with its fix known.

A delivery of a source that XTM One cannot record within its retries is kept apart, never deleted. Administrators list these deliveries with `GET /api/v1/ctem-signals/signal-inbox/dead-letters`, and record them again with `POST /api/v1/ctem-signals/signal-inbox/dead-letters/replay`, with `dry_run` set to `false` and the `ids` to replay, or none for all of them.

The discarded and watchlist signals that no source reports again are deleted after a while, 30 and 90 days by default. Administrators set these windows under **Coordination retention**, in the [settings](/xtm-one/administer/settings/). A signal in a case, or one a person dismissed, stays. An **Unmatched** signal stays too, whatever its age: each change of your organization profile decides it again, so it can open its case once your inventory holds what it names.

## Triage the signals

Select signals, then click an action above the table. **Dismiss signals**, **Restore** and **Check again** answer with the number of signals changed, such as "3 signals dismissed", or "No signal changed". **Add to inventory** answers with the number of entries it added to the inventory:

| Action | What it does |
| --- | --- |
| **Dismiss signals** | Moves the signals to **Discarded**, with "Dismissed by" and your name |
| **Restore** | Sends dismissed signals through the loop again: the loop decides each one anew |
| **Check again** | Runs the signals through the loop again. A dismissed signal stays dismissed |
| **Add to inventory** | For administrators, on **Unmatched** signals: adds a host as an asset, a software as a software product, and an identity's email domain as an owned domain. The loop then decides the signals again |
| **Open a case** | For **Decide on CTEM cases** or the admin role, on the rows you picked: opens a case for the signals, or adds them to an open case. See [Open a case from signals](#open-a-case-from-signals) |

A signal in **Case opened** or **Case closed** cannot be selected: "This signal opened a case: the case owns it now." When you filter one state, at most one signal type, no source and no search, the "select all" link with the count takes every signal of the filter, not only the page. An action takes 2,000 signals at most. A signal confirmed when it is recorded opens or joins its case at once. One that your action confirms does so within about a minute. Neither does while case opening is off. XTM One opens at most 10 new cases a minute by default: the signals past this number open their cases in the next minutes. See [Pause case opening or delete cases](/xtm-one/use/ctem-cases/#pause-case-opening-or-delete-cases).

When a user whose role has only **View CTEM signals** tries, XTM One answers "The signals could not be updated".

### Open a case from signals

You open a case yourself when the loop holds signals that you know need work. It works in every edition, with AI switched off too.

:::steps
1. On :menu[CTEM > Signals], tick the signals, up to 100, then click **Open a case**. The "select all" link of a filter does not offer it: pick the rows. From the **Loop trace** of one signal, **Open a case** opens the same dialog.
2. Read the dialog: "Signals with the same fix share one case." It lists what your signals do: "Opens 1 case", "Joins 1 open case", or the signals that open no case, with why.
3. In **Reason**, say why: it is "Kept in the history of the case."
4. Click the button, such as **Open 2 cases**, or **Join 1 case** when the signals only join open cases.
:::

XTM One confirms with the count, such as "2 cases opened" or "1 open case joined". When there is only one case, **Open case** opens it. The reason of each signal then reads "Case opened by" or "Added to an open case by", with your name and your reason. While an administrator keeps case opening off, the dialog reads "An administrator turned case opening off. No case can be opened until it is on again." A signal on a risk already accepted opens no case: "This risk is already accepted. Withdraw it in Accepted risks to open a case." To open a case for an exposure no source reported, see [Open a case by hand](/xtm-one/use/ctem-cases/#open-a-case-by-hand).

## Watch the sources at a glance

The **Signals configuration** page of XTM One sets where the findings come from, which trigger paths route them to the CTEM loop, and which modules they are pushed to. Click **Configuration**, at the top right of **Signals**, to open it at `/ctem/signals/configuration`. **Back to Signals** returns to the list. The page has four tabs: **Overview**, open first, **Sources**, **Paths** and **Destinations**.

The **Overview** tab sums up the sources. Each tile opens its tab or its list:

| Tile | What it gives |
| --- | --- |
| **Sources** | The added sources: how many read signals, wait, are in error or are paused. A source waits when it is not connected, its pass is not set up, it monitors no tracked organization, or it feeds no path |
| **Trigger paths fed** | The trigger paths with a source, and how many have none |
| **Signals, 30 days** | The events your trigger paths recorded in the last 30 days, against the 30 days before. It opens **Signals** on these signals |
| **Findings, 30 days** | The open findings your sources read in the last 30 days, as the **Sources** tab counts them. Below, how many were first seen and how many of those are closed since |
| **Destinations on** | The modules XTM One pushes findings to, and when it last pushed |

A signal and a finding are not the same count. A finding is what a source read, counted once however often it reads it again. A signal is an event a trigger path recorded: a finding seen again can record a new one, and a finding no path takes records none. A CVE or a threat whose evidence names no asset, such as a vulnerability from OpenCTI, records a signal and no finding. So does an OpenAEV finding that is no weakness, such as a note, a passive observation or a finding on no asset. The title of each tile explains its count on hover.

The chart card switches between **Signals** and **Findings**. **Signals per day by lens** stacks the signals of each of the last 30 days, in UTC, by **Inside**, **Outside** and **World**. **New findings per day by kind** stacks the findings your sources read for the first time each day, by **Vulnerabilities**, **Code flaws**, **Secrets**, **Misconfigurations** and **Exposures**. With none, it reads "No new finding in the last 30 days."

**Top sources, 30 days** gives the five sources that recorded the most signals. Its share is of the distinct signals: a signal two providers saw is on both rows, and counts once in the total. Its own switch, on **Findings**, ranks them by the open findings they read. **Top trigger paths, 30 days** gives the five paths that recorded the most signals. **View all** opens the **Sources** tab, sorted on the same count, or the **Paths** tab.

Administrators also read **Needs action**: the sources in error, the webhooks waiting for their secret, the trigger paths with no source and the failing destinations, each with **Review**. With no source added, administrators get **Add your first source**, and the others read "No signal source added yet."

## Choose the integrations XTM One reads findings from

A finding is what an integration reports on your environment, such as a vulnerability on a device or a leaked secret. In XTM One, connecting an integration and adding it as a source are two acts. Only the sources you add feed the trigger paths, and a source feeds a path only once it is routed there. An integration you connect records nothing until an administrator adds it.

At the upgrade to 1.261214.0, XTM One added once the sources and routes in effect. Their pages read "Upgrade from the former routes" under **Added by**. An integration whose intake was off was added **Paused**.

GitLab is a source you add, as GitHub is. Its **Asset sync** records "The GitLab findings read finds a vulnerable dependency in one of your projects" on **Code or dependency flaw before production**. At the upgrade to 1.261231.0, XTM One added the GitLab integrations it already read, routed to that path, in each organization that had chosen its sources. One whose intake was off was added **Paused**.

The **Sources** tab of **Signals configuration** lists the added sources:

::screenshot{id=xtm-one-ctem-signals-configuration-sources alt="The Sources tab of Signals configuration for Hélène Marchetti: Back to Signals, the title, the Overview, Sources, Paths and Destinations tabs, the Table and Routing matrix views with Add source, then the table of the added sources, each with what it produces, its signals and findings of the last 30 days, its paths and its state."}

| Column | What it gives |
| --- | --- |
| **Source** | The name of the integration and its provider. XTM One's own records read "XTM One" |
| **Produces** | One icon per item it produces, named on hover: the signals it records, such as **Vulnerabilities**, **Leaked accounts** or **Stale assets**, then what it brings to the inventory, such as **Assets** or **Software and packages**. An item it can feed but feeds on none of its paths is greyed out |
| **Signals (30 days)** | The signals it recorded on a trigger path in the last 30 days, as on the **Overview**. A signal several sources saw counts for each, so the rows can add up to more than the total. A dash when they could not be read |
| **Last signal** | When it last recorded a signal, or a dash for none in 30 days |
| **Findings (30 days)** | The open findings it read in the last 30 days, each counted once however often it is read again |
| **Last finding** | When it last read an open finding, or a dash for none in 30 days |
| **Last read** | Hidden by default. When its findings reader last ran: "Not read yet" before the first read, **Error** with the error on hover when the last read failed, and a dash for a source with no reader |
| **Paths** | How many trigger paths it feeds, with their names on hover, or **None** |
| **State** | **Reading signals**, **Paused**, **Error**, **Not connected**, **Pass not set up**, **No organization monitored** or **Feeds no path** |
| **Added** | When it was added |

A source in **Error** says why on hover: the error of its last read, or since when its calls are refused, such as "Its calls have been refused since Dec 28, 9:00 AM: their signature does not match the webhook secret." See [Read the page of a source](#read-the-page-of-a-source).

On a narrow screen, **Produces**, **Last signal**, **Last finding** and **Added** are hidden. The columns menu shows a hidden column again, and the export keeps every column, with the names of the items under **Produces**. Type in **Search sources**, and filter the rows by **Provider**, **Produces** and **State**. The **Produces** filter lists every item, from **Vulnerabilities** to **Cryptography**. With no source added, administrators read "No signal source added. Add the integrations you want signals from, then route them to trigger paths." Click a row to open the page of the source: see [Read the page of a source](#read-the-page-of-a-source).

To add a source:

:::steps
1. Click **Add source**, at the top of the **Sources** tab.
2. Pick a provider that produces signals. Each gives the icons of what it can produce, named on hover, and the number of trigger paths it can feed, such as "3 compatible paths". The search also finds a provider by what it produces, such as "Leaked accounts". **Connected** marks a provider with a connected integration, "2 of 3 added" one whose integrations are partly added, and **All added** one whose integrations are all added. A provider that needs no integration and is already added reads **Already added**: it opens the page of its source.
3. Tick the integrations to add. An integration already added is ticked and greyed out, with **Already added** and **Open the source**. To add one not connected yet, follow the link that connects a new integration: XTM One brings you back.
4. Tick the trigger paths the source feeds, the suggested ones ticked already, then click **Add source**. XTM One confirms with "Source added".
:::

When every integration of the provider is added already, the dialog reads "Every GitHub integration is already added. Connect a new one to add it as a source.", with GitHub replaced by the provider. When someone added one of your integrations meanwhile, XTM One adds the others and says "1 source was already added: its paths were not changed." When the source is added but its routes could not be saved, a warning reads "The trigger paths were not set. Set them on the source page." When XTM One cannot read the sources already added, the dialog reads "The signal sources could not be read. Try again in a moment.", with **Retry**.

Administrators select sources, or open the menu of a row, to **Pause**, **Resume** or **Remove** them. XTM One reads no paused source: its routes and destinations are kept for when it resumes. **Remove this source?** asks first: its routes go with it, and the signals already recorded stay.

**Routing matrix**, beside **Table**, crosses the added sources with the trigger paths, lens by lens, then with the OpenCRQ, OpenCTI and OpenAEV destinations. Administrators tick a box to route a source to a path, and a dash marks a path its provider cannot feed. A destination box is ticked when the module is on and the source is not purged from it: untick it to purge the source, tick it to restore it. The others read the matrix.

A finding that no trigger path and no destination used for 30 days, and that no integration reported for 30 days, is deleted, unless it sits on an asset of your inventory. `EXPOSURE_FINDINGS_UNUSED_RETENTION_DAYS` sets these days, and 0 keeps every finding: see the [configuration reference](/reference/xtm-one/configuration/). Through the API, administrators page the findings with `GET /api/v1/exposure-findings`, and every CTEM right reads those of one source with `GET /api/v1/exposure-findings/by-source`. The added sources and their routes sit under `/api/v1/ctem-signals/added-sources` and `/api/v1/ctem-signals/routes`. Administrators use a source on a path, or take it off, with `POST /api/v1/ctem-signals/routes/use`, its `trigger_path`, its `source_key` and `used`. In the counts of `GET /api/v1/ctem-signals/counts` by source, each row names its `providers`.

### Read the page of a source

Click a row of the **Sources** tab of **Signals configuration** to open the page of a source. **Back to Sources** returns to the tab. Its header gives the logo, the name, the provider and the state of the source, and administrators **Pause**, **Resume** or **Remove** it there. Its cards:

- **Overview**: the **Provider**, when it was **Added on** and who **Added by**.
- **Produces**: one tile per item the source produces, with its count of signals and the inventory it feeds.
- **Trigger paths it feeds**: each **Trigger path** with the **Signals (30 days)** this source recorded on it, its **State** and the **Last signal** of this source there. The state reads **No organization monitored** on a path where the source has nothing to watch yet. Administrators click **Add paths** to route the source to more of the paths it can feed, and **Remove** on a row to stop one: the signals already recorded stay. Click a row to open the page of the path.
- **Destinations**: the OpenCRQ, OpenCTI and OpenAEV destinations, each with its state, or **Purged** when the source is purged from it.
- **Connection**: **Open the integration**, or **Connect** when none is connected. A webhook source gives its **Receiver URL**, when its **Secret rotated** and its **Last delivery**, with **Webhook setup, secret and test**. A source that XTM One delivers through objects in OpenCTI or OpenAEV lists them, each with its **State** and its **Run as**.
- **Activity**: its **Signals (30 days)**, its **Last signal**, its **Findings (30 days)** and its **Last finding**, counted as on the **Sources** tab. A source that delivers its findings one by one, such as Aikido or OpenAEV, says how they close: "Each finding is checked at the source every hour: one fixed, ignored or deleted there closes here, one open again reopens." It gives the **Last check**, or "Last check failed:" with the error. A source with no closed state to read, such as OpenCTI, says "The findings of this source never close by themselves: it has no closed state to read." A source whose cryptographic inventory XTM One reads each day, such as OpenAEV, gives the **Last read of the cryptographic inventory**. When that read failed, it gives the **Last attempt to read the cryptographic inventory**, with why, such as "Not read: this source accepts no account or credential of XTM One.", or that the version of the platform "does not share the test results XTM One needs". Administrators also read what to do, such as "Update OpenAEV."; the others read "An administrator can fix it."
- **Findings reader**, for a source whose findings XTM One reads on their own schedule, whatever inventory sync is set: its **Last read**, then the **Findings read**, **Findings kept**, **Findings skipped**, **Matched on an asset**, **On no asset**, **Assets created** and **Assets removed** of that read.
- **Findings**: the findings of the source, newest **Last seen** first.

The **Produces** card gives, under **Signals (30 days)**, one tile per kind of signal the source produces, such as **Vulnerabilities** or **Leaked accounts**. Each tile counts the signals of this source on the paths of that item, and opens **Signals** on them. An item the source can feed but feeds on none of its paths reads **Off**. An item it cannot feed, whose signals came all the same, reads **Recorded by an agent** when an agent tool recorded each of them, else **Recorded another way**. Under **Inventory**, **Assets** and **Software and packages** open the lists of the inventory, filtered on the source. **Cryptography** has no link: each asset lists [its cryptographic components](/xtm-one/use/ctem-asset/#its-cryptographic-components). A source that produces nothing reads **None**. When the signals cannot be read, the counts read a dash, with "The signals of this source could not be read. Try again in a moment." and **Retry**.

A source that receives signed calls, such as a webhook, goes into **Error** when its calls keep being refused. XTM One counts only the calls from a network that already sent this source an accepted call. Three such refused calls since the last accepted one raise the error. A source that never accepted a call keeps its state. An alert then opens the page, such as "Its calls have been refused since Dec 28, 9:00 AM: their signature does not match the webhook secret.", with the last refused call:

- Administrators read "Set the same webhook secret here and at the sender. The next accepted call clears this error." They get **Webhook setup, secret and test** on a custom webhook, else **Open the integration**.
- The others read "Ask an administrator to set the same webhook secret here and at the sender."

A paused source shows no alert. The same error shows on the **Sources** tab and in **Path settings**.

**Assets from findings**, in **Findings reader**, says what XTM One does with a finding on no asset of your inventory. **Match only**, the default, keeps and pushes the finding, without an asset. **Create in inventory** creates its asset from the identity of the finding, owned by the source. That asset leaves once no open finding of the source sits on it. Administrators change the option: "Option saved", applied at the next read.

The **Findings** card gives each **Finding**, its **Software**, its **Finding state**, its **Type**, its **Trigger path**, its **Severity**, its **Asset**, named as in your inventory, its **Case** with the state of the case, and its **Last seen**. **CVE or indicator** and **First seen** are hidden by default. Type in **Search findings by title, key or asset**, filter by **Finding state**, **Type** and **Severity**, and export every finding the filters keep.

A cloud configuration finding of Wiz or Prisma Cloud, routed to **Code or dependency flaw before production**, is a **Misconfiguration**, unless it names a CVE. A destination filtered on **Code flaws** still pushes it.

A finding is one flaw on one asset, even when its source tracks it under several issues, such as one CVE in two products of a device. It is fixed only when each of its issues is. A finding its source stops listing is fixed only when its device sent data after the finding was last listed. Microsoft Defender drops the findings of a device that went silent after up to 30 days: they stay open until the device is heard from again.

Click a row to open the page of the finding, at `/ctem/findings/` and its identifier, a link you can share. As for the [findings of an asset](/xtm-one/use/ctem-asset/#its-findings), it gives the finding with its state, then its software, its risk, its detection, its asset and every case its signals joined. When OpenCRQ or OpenAEV holds the same finding, an icon beside the title opens it there. An arrow next to its source opens it in that source, such as GitHub or Wiz: see [Open the finding in its source](/xtm-one/use/ctem-finding/#open-the-finding-in-its-source). A finding its source no longer reports reads "Finding not found". Every CTEM right reads it through `GET /api/v1/exposure-findings/` and the identifier of the finding.

## Choose the sources of each signal type

A signal type, or trigger path, is a kind of change that starts the loop, such as **New vulnerability on a running version** or **Credential or secret leak**. The **Paths** tab of **Signals configuration**, `/ctem/signals/configuration/paths`, lists each one with the integrations routed to it. **Sources**, on the **Signal types connected** card of **Signals**, opens it too, and so does an older link to `/ctem/signals/sources`.

::screenshot{id=xtm-one-ctem-signal-sources alt="The Paths tab of Signals configuration for Hélène Marchetti: Back to Signals, the title with the Case opening switch at the top right, the Overview, Sources, Paths and Destinations tabs, then the signal types of the Inside lens, What your own tools see in your environment, each with its integrations, its signals of the last 30 days, its last signal and its status."}

The tab groups the 12 signal types by lens:

| Lens | What it sees | Signal types |
| --- | --- | --- |
| **Inside** | "What your own tools see in your environment" | **Code or dependency flaw before production**, **Proven exploitable to a primary asset**, **Mitigation regression**, **Control or evidence decay**, **Blind spot or coverage gap** |
| **Outside** | "What an attacker sees of you from the internet" | **New exposure**, **Stale or orphaned asset**, **Attack-surface drift** |
| **World** | "What happens in the threat landscape that may concern you" | **New vulnerability on a running version**, **Relevant new threat or actor**, **Credential or secret leak**, **Third-party or sub-processor event** |

Each row gives the **Trigger path** and its description, then its **Integrations**: the logos and the number of the integrations routed to it, their names on hover, or **None**. It also gives the **Signals (30 days)**, the **Last signal** and the **Status** of the path. Search the paths, and filter the rows by **Status** and **Lens**. Click a row to open the page of the path, at `/ctem/signals/configuration/paths/` and the identifier of the path: see [Open the page of a trigger path](#open-the-page-of-a-trigger-path).

A source is a **Live listener**, a **Scheduled pass**, a **PIR playbook**, a **Cases recompute**, a **Signed webhook** or an **Asset sync**. An asset sync reads the findings of an integration at each of its syncs, such as the Defender asset sync or the Tenable scanner sync.

| Status | Meaning |
| --- | --- |
| **Enabled** | Every source used on the path is on |
| **Partly enabled** | Some sources are on, others are off or not set up |
| **Error** | A source of the path failed |
| **Not set up** | No source is on, and one waits for an administrator to set it up |
| **Off** | No source is on, and one is turned off |
| **Not connected** | No integration of the path is connected to this platform, or every source of a connected one is off the path |
| **Agents and API only** | The path has no integration source. The API records its signals in every edition, and so do agents :ee[] |

A GitHub or Aikido listener counts as on only when one of its integrations can deliver a signed webhook. Until then it reads **Waiting for webhook**, and the path is never **Enabled** through it.

### Open the page of a trigger path

Click a row of the **Paths** tab of **Signals configuration** to open the page of a trigger path. **Back to Paths** returns to the tab. Its header gives the icon, the title, the description and the status of the path, with **Open signals** and the number of its signals. Administrators also find the **Case opening** switch there: see [Pause case opening](#pause-case-opening).

**Integrations routed to this path** lists each **Source**, with its provider or **Built in**, its **Signals (30 days)**, its **Last signal**, its **Findings (30 days)**, its **Last finding** and its **State**. The state is **Reading signals**, **Waiting for webhook**, **No organization monitored**, **Not used here**, **Paused**, **Error**, **Not connected** or **Pass not set up**. Its signals read a dash when they could not be read. Filter the rows by **Provider**, and click one to open the page of the source. With no source routed, the card reads "No source routes signals to this path yet."

To route more sources to a path, administrators click **Add integrations**, tick the added sources, the **Suggested** ones first, then click **Add**. XTM One confirms with "Integration added". **Add a new source** opens **Add source** with the path ticked. **Remove**, on a row that is not built in, stops the signals of that source on the path: the signals already recorded stay.

### Turn a source on or off

The **Path settings** card of the page of a trigger path lists every source that can feed the path: its intake, its run-as user, its webhooks and its schedule. Its header sums up what is missing, such as "1 source waiting for its webhook, 1 not connected". Administrators get a **Start with {source}** link, which names the first source still waiting for its webhook or its first delivery and opens its settings. The table lists each **Source** with the event it records, its **Integrations**, who it runs as (**Run as**), its **Status**, its **Signals (30 days)** and its **Last signal**. **Kind** is hidden by default: add it from the columns menu. Type in **Search the sources of this path**, and filter the sources by **Provider** and **Status**. A source not connected offers **Connect** in its **Status**.

**Integrations** names the integrations a scheduled pass or an asset sync runs on, such as the Shodan and Censys integrations of the attack surface pass. An empty cell reads "Pass not set up" for a connected pass that runs on no integration yet, "Its own receiver" for a signed webhook, and "No integration" otherwise.

A source whose last read of its findings failed, such as a read its integration refused, reads **Error**, even when its integration is connected. Its settings give the error, "Last read failed:" and what the integration answered, then the fix: "Check the integration's connection and permissions. The next successful read clears this error." When only an administrator can fix it, the fix reads "Ask an administrator to check the integration's connection and permissions." A listener whose signed calls are refused reads **Error** too, with since when and the fix: see [Read the page of a source](#read-the-page-of-a-source). Its settings then give this error before any older one.

Other users read the table, with "Only an administrator can change the sources of a trigger path." Administrators click a source, or its **Configure** icon, to open its settings in place. They say what the source does, then give its **Integrations**, the objects it owns in its platform and the **Paths** it feeds:

- **Use on this path** takes the source off this path only, or puts it back: "Source taken off this path", "Source used on this path". It never asks: off here, the source still feeds the other paths. Its note names them, such as "Other paths using it: Stale or orphaned asset.", or reads "No other path uses it." A source taken off the path reads "Not used on this path: it records nothing here." When the change fails, XTM One says "The source was not changed on this path".
- A live listener runs while its integration is connected, unless it needs **Set up**, below. Some are off by default, such as **Live listener · Code scanning** of GitHub, or its **Live listener · Secret scanning** on **Credential or secret leak**: they record nothing until you turn **Use on this path** on.
- A scheduled pass has its **Scheduled pass on** switch. The switch is organization-wide: when the pass feeds several paths, **Turn off the scheduled pass?** asks you to confirm. A pass with no owned domain or address range has nothing to look up: **Open its settings** opens the [exposure policy](/xtm-one/use/ctem-inventory/#business-and-exposure-policy). Administrators can **Dismiss** this line.
- A source that XTM One delivers through objects in OpenCTI or OpenAEV, such as the OpenCTI live listener or PIR playbook, needs **Set up**. Its **Provisioned** switch, one per integration, stops every path the source feeds. When it feeds several, XTM One asks you to confirm.
- **Paths** names the paths the switch feeds. Click another one to open the page of that path, with the same source open.

To set up such a source:

:::steps
1. Click **Set up**, or turn its switch on. **Turn on** and the name of the source opens: XTM One creates the objects that deliver the source in the integration, as the user you pick.
2. In **Act in OpenCTI as** or **Act in OpenAEV as**, you by default, pick a user with the platform connected and the rights to create its triggers. Users without it connected are listed but cannot be picked.
3. Click **Turn on**. XTM One confirms with "Source turned on".
:::

The objects stay until you turn the source off. To change who the source runs as, click **Change** beside **Runs as** in its settings, pick the user, then click **Save**. When the integration is not connected, **Connect** opens it.

On **Third-party or sub-processor event**, the OpenCTI live listener "A report or incident names one of your tracked organizations" watches only the [tracked organizations](/xtm-one/administer/tracked-organizations/) whose monitoring is on. It can be on with nothing to watch. Until an organization is monitored, its status reads **No organization monitored**, which is no error. Its line reads "The source is on, but no tracked organization is monitored yet: it has nothing to watch." Administrators also read "Turn on the monitoring of a tracked organization.", with **Open tracked organizations**. The header of **Path settings** adds "No organization monitored". When this source is the first to fix, the header gives **Open tracked organizations** instead of **Start with {source}**. The path says why it records nothing: "No tracked organization is monitored yet: this path has nothing to watch". When its trigger was deleted in OpenCTI, the source reads **Error** and "The trigger was deleted in OpenCTI.". To create it again, turn the monitoring off and save, then turn it on again.

### Read the findings of NodeZero, Picus and AttackIQ

Horizon3 NodeZero, Picus Security and AttackIQ test your defenses, and their findings can feed the loop. Their sources are an **Asset sync**, off by default. Add the integration as a source, then turn **Use on this path** on for each path you want. XTM One then reads each connected integration every 6 hours, with the credentials of the integration:

| Integration | Trigger path | What the read records |
| --- | --- | --- |
| Horizon3 NodeZero | **Proven exploitable to a primary asset** | A weakness with proof of exploitation on an asset |
| Horizon3 NodeZero | **New vulnerability on a running version** | A weakness without proof of exploitation on an asset |
| Horizon3 NodeZero | **Credential or secret leak** | A credential a pentest captured and used: the signal names the account, never its secret |
| Picus Security | **Proven exploitable to a primary asset** | A simulated attack that reached its objective on an asset |
| Picus Security | **Mitigation regression** | An attack that was stopped before and no longer is, or a prevention score that dropped |
| AttackIQ | **Proven exploitable to a primary asset** | An assessment whose attack was not prevented on an asset |
| AttackIQ | **Mitigation regression** | An attack that was prevented before and no longer is |

A read that fails, or that stops before its end, records nothing and closes nothing. On Picus and AttackIQ, a control that holds is a note on the case, and closes nothing. On NodeZero, only a completed 1-Click Verify that names the weakness closes its finding. A weakness NodeZero reads as mitigated or no longer found is a note on the case, and the status a person gave it in NodeZero decides nothing.

### Receive GitHub and Aikido alerts through their webhooks

The GitHub and Aikido live listeners record what the signed webhooks of their integrations deliver: XTM One provisions nothing in these tools. Under **Integrations**, the settings of such a source list each integration with its state and its last delivery. The state is **Connected**, **Waiting for webhook** or **Disconnected**. **Use on this source** takes an integration off the source, or puts it back. **Add an integration** creates another one, then brings you back to this source.

Each alert is recorded once, even when two integrations receive the same organization or repository. XTM One then warns that one of the two webhooks can be removed.

To create the webhook of a GitHub integration from XTM One:

:::steps
1. In the settings of the GitHub source, find the integration that no signed webhook reaches yet.
2. In **Where**, choose **Organization** or **Repository**, then enter the **Organization login** or the **Repository (owner/name)**.
3. Click **Create the webhook on GitHub**. The webhook sends every alert event the GitHub sources read: Dependabot, code scanning and secret scanning alerts. XTM One generates the secret if the integration has none.
4. Click **Send a test delivery** on the new webhook, then **Check again**.
:::

When the integration already receives deliveries with no secret, XTM One warns you first, and the button reads **Sign and create the webhook**.

To set the webhook up yourself, click **Set it up by hand**. Copy the **Payload URL**, and the **Secret** from **Generate the secret**: it is shown once. Set the **Content type** to `application/json` and tick the **Events to tick**. **Open the webhook settings on GitHub** takes you there, and **Check delivery** looks for the first delivery.

The settings list each webhook by organization or repository, with its last delivery. A webhook deleted on GitHub reads "Not found on GitHub", and a failed delivery gives its date and HTTP code. **Add an organization or repository** adds another webhook. **Remove** deletes one webhook on GitHub once you confirm with **Remove the webhook**: the other organizations and repositories keep delivering.

A new webhook secret saved on the GitHub integration is sent to each webhook XTM One created. Each webhook then reads "Secret updated" with when, or "Secret not updated". An alert above the list names the webhooks that do not sign with the current secret, such as "1 webhook does not sign with the current secret: its calls are refused". It says why for each, such as "GitHub's rate limit is reached. Wait a few minutes, then send the secret." **Send the secret** sends it to one webhook, and **Send to all** to each of them. A webhook made by hand keeps its secret on GitHub: change it there.

A delivery of another event never proves that a source works, so each source checks the webhooks of its integrations for the events it reads. Under the integration row, a webhook XTM One made that leaves out one of them reads, for example, "The webhook on acme does not send secret_scanning_alert, so this source receives nothing from it." The source reads **Webhook incomplete**, and its header reads "On, but a webhook of its integrations does not send the event it reads." The header of **Path settings** counts them, such as "1 source with an incomplete webhook". Administrators click **Update the webhook**: XTM One adds the event and keeps its URL, its secret and its other events, then confirms with "Webhook updated on acme." Other users read "An administrator can update it." For a webhook made by hand, XTM One cannot read the events, and names the one to tick in its settings on GitHub.

The GitHub sources also read the alerts already open on GitHub once a day. When the read misses some repositories, the integration row names them, with why, such as "Open alerts were not read on 4 repositories (acme/a, acme/b, acme/c, ...): the integration needs the permission Secret scanning alerts: read." Other causes are a feature off on the repository, the rate limit of GitHub, a list too long, or a failed read: the next daily read tries again.

### Receive signals from a signed webhook

Any tool that posts JSON can record signals on a path through a signed webhook:

:::steps
1. On the page of the trigger path, in **Path settings**, click **Add a custom webhook source**.
2. Enter the **Name**, then the **Path of the event id**, `event.id` by default. The id names the signal and drops a repeated delivery.
3. Enter the **Path of the label**, `event.host` by default, and the **Path of the severity**, `event.severity` by default.
4. Click **Create, off**. Copy the secret: it is shown this once.
5. Give the sender the **Receiver** URL. The sender signs each request with the HMAC-SHA256 of the raw body, keyed with the secret, as `sha256=` and the hexadecimal digest in the header the dialog names.
6. Click **Test the mapping on a sample**, paste a sample and click **Test**. The result reads the id, the label and the severity: nothing is recorded.
7. Turn the webhook on with its switch: "Webhook source on".
:::

**Rotate the secret** makes a new secret, and the old one is refused from then on. When the last delivery recorded nothing, **Configure and test** says why.

### Pause case opening

The **Case opening** switch, at the top right of the **Paths** tab of **Signals configuration** and of the page of each trigger path, is on by default: "Open a case for each confirmed signal". While it is off, the confirmed signals wait, and the switch counts them, such as "Off: 3 confirmed signals are waiting". When you turn it on with signals waiting, confirm with **Turn on** in **Turn case opening on?**: the signals open or join their cases at once, up to 10 new cases a minute by default: the others open theirs in the next minutes. The same switch sits on the [Cases](/xtm-one/use/ctem-cases/#pause-case-opening-or-delete-cases) page.

## Push the findings to the other modules

The **Destinations** tab of **Signals configuration** pushes the findings of your sources to the other modules of the XTM platform: OpenCRQ, OpenCTI and OpenAEV. Every destination is off by default. OpenCRQ receives findings and assets for the risk quantification of each scenario. OpenCTI receives vulnerabilities and observables on the assets of your inventory. OpenAEV receives the CVEs found on your assets and adds them to its findings, beside those its simulations found.

::screenshot{id=xtm-one-ctem-signals-configuration-destinations alt="The Destinations tab of Signals configuration for Hélène Marchetti: the line that says every destination is off by default, then the OpenCRQ, OpenCTI and OpenAEV cards, each with what it receives and its state."}

Each module has its card, with its state:

| State | Meaning |
| --- | --- |
| **Not connected** | The module is not connected in Integrations |
| **Unreachable** | The module did not answer: check its Base URL and token in Integrations. **Retry** asks again |
| **Not supported** | The module does not take this push yet, such as an OpenCRQ without evidence procedures, or an OpenAEV too old to take external findings. XTM One checks OpenAEV again at each run, with no error |
| **Off** | The push is not on |
| **On** | XTM One pushes the findings every day |
| **Paused** | Nothing is pushed or withdrawn until you resume the push |

To push findings to a module:

:::steps
1. Open the **Destinations** tab of **Signals configuration**, then click **Enable** on the card of the module.
2. Pick the user the push runs as.
3. Narrow the findings by **Sources**, **Kinds of finding**, **Severity**, **Minimum CVSS score**, from 0 to 10, or **Only the findings on the CISA KEV list**. A filter left empty takes everything. Secrets never leave XTM One.
4. In **Which findings**, keep **Findings on the assets of the inventory**, the default, or pick **All findings** or **Findings on the assets of the inventory that opened a case**.
5. For OpenCTI, pick the **Markings** set on every object pushed: with none, the objects stay unmarked.
6. Click **Preview** to read how many findings the next run pushes and withdraws, then click **Enable**.
:::

A destination turned on pushes once a day, and its first run starts within minutes. **Sync now** queues a run at once: "Sync queued: it starts within a minute." The destinations run one after another: while another module's run goes on, the card reads "Sync queued: waiting for the OpenCRQ run to finish", for example. **Edit filters** changes the filters, and saving them queues a run. The menu of the card offers **Pause**, **Resume**, **Purge a source** and **Disable**. **Disable the push to {module}?** asks first: the findings XTM One pushed are withdrawn at the next run.

Once a destination ran, its card gives the **Findings in scope**, **Findings pushed**, **Findings rejected**, **Skipped findings** and **Findings withdrawn** of its runs. OpenCRQ receives every finding again at each run, OpenCTI only those it does not hold, and OpenAEV's count leaves out those it refused. **Findings skipped, by reason** says why, such as a finding not on an asset of the inventory, or with no CVE. A failed run shows **Last run failed**: click it to read the cause. The counts stay those of the last finished run. A push to OpenCRQ that gets no answer, or a 502, 503 or 504 from a gateway in front of it, tries again after 2, 10 and 30 seconds. If those tries fail, the run stops at that page, no finding counts as rejected, and the next run starts again from that page.

A run reads every finding in scope, page by page. Only 10 minutes spent reading stop it early: the card then says how many findings wait, such as "12.4K findings wait for the next run; nothing is withdrawn until all are read." The next run goes on from where the read stopped. A run that a restart of the platform cut reads "Interrupted at" with the time, and the time of its next try when one is set. Its counts stay those of the last run that finished. A run cut before its end, by a restart or a failure, keeps where it stopped: the next run goes on after the last page the module accepted, instead of the first finding.

OpenAEV takes only the findings with a CVE, on an asset with a hostname, an IP or MAC address, or a cloud identifier. The others are skipped as **No CVE, not accepted by the module** or **Asset without an identifier**. OpenAEV finds the endpoint from these keys, or creates it, and adds each CVE as an occurrence whose source ends with "via XTM One". A CVE pushed again adds nothing, and a CVE withdrawn closes its occurrence. See [How OpenAEV recognizes what it already has](/openaev/concepts/deduplication/#findings-one-per-value-and-place).

**Purge a source** withdraws the findings of one source from the module at its next run. The purged sources are listed with **Restore**. Users who are not administrators read the cards without their controls.

## Purge all signals

Administrators remove every signal at once, for example after a test. This also deletes every case the loop opened for the signals, with its history, and cancels its open work items and armed timers. A card that asks a person to approve an OpenCTI draft for a PIR is never cancelled, since the draft lives in OpenCTI. Serving only a deleted case, it gets a discard answer from the platform; serving another case too, it stays open. The sources, their settings and the case opening switch stay.

By default, the purge keeps the cases made by hand: the cases [split](/xtm-one/use/ctem-cases/#split-or-merge-cases) with **Split into a new case**, and those a person or an agent created. They keep their id, ticket, validations, owner, due date, SLA, history and the signals they hold. The counts of the dialog leave them out.

What the purge leaves outside XTM One stays where it is: the Jira tickets, the detection rules pushed to Microsoft Defender XDR, the OpenAEV payloads, injects and simulations, the OpenCTI reports, the OpenCRQ data and the GitHub pull requests the loop opened. The changes the loop applied are recorded on the cases, so their records go with the cases: the rollback of a detection rule is then done in its tool.

The OpenCTI threat packages and the OpenAEV validation scenarios the cases created stay too, by default. A purge started through the API or the `purge_ctem_signals` agent tool with `module_artifacts` set to `remove` also deletes, with the administrator's own access, the objects each deleted case recorded: its OpenCTI draft, grouping and security coverage, and its OpenAEV validation scenario. An object the case did not create, or that a person changed since, is kept and named in the result of the purge.

A demo copy of a case, which administrators make through the API, is never purged. The OpenCTI and OpenAEV objects it records stay too, named in the result as "kept: a demo case still records it".

:::steps
1. Click the trash icon **Purge all signals**, at the top right of **Signals**.
2. Read **Purge all signals?** and the counts. Signal intake is paused while the signals are deleted: what the sources push meanwhile is kept, and recorded once the deletion ends.
3. To read the signals the sources still hold afterwards, tick **Resync signals from sources after the purge**. Untick a source to leave it out, and set how far back each one reads, in **hours** or **days**.
4. Type the code the dialog shows, then click **Purge**. This cannot be undone.
:::

The resync groups its sources under **Outside world (OpenCTI)**, **Inside state** and **Scheduled passes**. The scheduled passes are the **Attack surface pass**, the **Evidence health pass** and the **Inventory staleness pass**. A window takes a whole number of hours or days, up to 365 days. Leave an inside-state window empty to read every open item. A scheduled pass has no window: it runs once. Without a resync, the cases recompute waits one interval: the signals list stays empty until you resync or run a recompute.

The resync reads its sources side by side. The GitHub, Aikido and OpenAEV sources read with the access of the administrator who starts it. GitHub reads the organizations and repositories of the webhooks created from XTM One, or else those its integration reaches. How many items the resync records at once is set by `CTEM_SIGNAL_RESYNC_CONCURRENCY`: see [Advanced tuning](/reference/xtm-one/configuration/#advanced-tuning).

The signals a person recorded, which no source reads again, are recorded again once the deletion ends. Through the API, `keep_manual` set to `false` deletes them for good, with the cases made by hand.

**Purging all signals** follows its steps: **Pause signal intake**, **Delete the signals and their cases**, **Resync from the sources** and **Resume signal intake**. You can close the dialog: the purge goes on. It ends on **Purge finished**, **Purge failed** or **Purge interrupted**. One purge runs at a time. **Resync by source** then gives, for each source, how many items it read and how many signals it recorded. It also flags the sources you left out and those stopped at the read limit.

A purge whose process stopped, for example when the platform restarted, reads **Purge interrupted** within 90 seconds: "The purge stopped before its end because its process restarted. You can start a new purge."

### Read the sources again through the API

Administrators read chosen sources again through the API, without a purge: nothing is deleted. `GET /api/v1/ctem-signals/purge` lists the routes under `resync_routes`. Post them to `POST /api/v1/ctem-signals/resync` as `routes`, with `confirm` set to `RESYNC`, and a window per route in `sources` if you want one. Each item read counts as one more sighting of its signal: its evidence merges and its label is refreshed. The **Unmatched** and **Watchlist** signals are decided again. Agents start the same resync with the `resume_ctem_signal_resync` tool and its `routes`. A resync is refused while a purge or another resync runs.

When the resync step of a purge failed before its end, `POST /api/v1/ctem-signals/purge/resume-resync` reads the routes it did not finish. It takes the `job_id` of the purge and `confirm` set to `RESYNC`. A resync of chosen routes that a restart stopped resumes the same way: only its chosen routes not finished are read again, with the windows you gave. A route that read nothing by design, such as one you left out or whose listener is off, counts as skipped, not as done.

A purge stopped by a restart can leave signal intake paused. `POST /api/v1/ctem-signals/purge/clear-lock`, with `confirm` set to `UNLOCK`, lifts the pause and frees the purge. The purge then reads interrupted. The API refuses while a running purge holds it.

:::example[Hélène follows the edge gateway signal]
Grand Meridian Hotels runs Example Edge Gateway on its Paris data center edge gateway. Hélène Marchetti, its CISO, opens :menu[CTEM > Signals]. OpenCTI recorded CVE-2024-3400 on **New vulnerability on a running version**, and its state is **Case opened**.

She clicks the row. **Loop trace** shows that the signal reached the Paris data center edge gateway, of criticality **Very high**, above the scope threshold **High**. **Open case** leads her to "Upgrade Example Networks Example Edge Gateway to a fixed version". She clicks **Configuration**: on the **Sources** tab, she checks that the OpenCTI source reads **Reading signals** and feeds its paths. On the **Paths** tab, she checks the **Status** of each path of the World lens. She opens the page of each path that records nothing yet, and reads its **Integrations routed to this path**.
:::

## What's next

- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/) in the cases.
- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/), so fewer signals stay unmatched.
- [Set the prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy) that weighs the signals.
- [Give an agent recurring work with an assignment](/xtm-one/build/agents/#give-it-recurring-work-with-an-assignment) that starts on a CTEM signal. :ee[]
- [Follow the funnel and the cases](/xtm-one/use/dashboard/#follow-the-funnel-and-the-cases) on the dashboard.
