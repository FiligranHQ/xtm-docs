---
title: Follow the signals that start the CTEM loop
description: Read the CTEM signals of XTM One and why the loop opened a case or stopped each one, triage them, and choose the sources that record each trigger path.
doc_type: how-to
products: [xtm-one]
personas: [soc-manager, soc-analyst, admin]
owner: docs-xtm-one
last_reviewed: 2026-11-26
---

A signal is a change in your exposure: a new vulnerability on a software you run, a leaked credential, a host newly seen from the internet. The **Signals** page lists every signal your sources recorded, where it came from, and what the CTEM loop decided for it. You see which signals opened a case, which wait and why, and you triage the ones the loop set aside. Administrators choose the sources that record each kind of signal.

XTM One sees your exposure through three lenses: **Inside**, what your own tools see in your environment; **Outside**, what an attacker sees of you from the internet; and **World**, what happens in the threat landscape that may concern you. Each signal has one of twelve signal types, or trigger paths, spread across the three lenses. A source delivers its signals live, as a **Live listener**, a **PIR playbook** or a **Signed webhook**, or on a schedule, as a **Scheduled pass**. Some live sources are objects XTM One installs inside a module, such as the OpenCTI live trigger and the OpenCTI PIR playbooks.

:::warning
Two controls of these pages change data, not only the view: the **Case opening** switch of **Signal sources** decides whether confirmed signals open cases, and the trash icon **Purge all signals** of **Signals** deletes every signal and the cases they opened. To show the pages to someone, read them; turn the switch or open the purge only when you mean it.
:::

::screenshot{id=xtm-one-ctem-signals-list alt="The Signals page of Hélène Marchetti: Sources and the purge icon at the top right, the four summary cards, the state filter from All to Case opened, then the table with the signal CVE-2024-3400 from OpenCTI on the trigger path New vulnerability on a running version, Case opened, with its case Upgrade Example Networks Example Edge Gateway to a fixed version."}

## Before you start

- The **CTEM** menu shows in XTM One mode, to administrators and to members of a group with **View signals and cases** or **View and decide**. Anyone else who opens `/ctem/signals` lands on the home page. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- Any CTEM right reads every signal. To dismiss, restore or check signals again, you need **View and decide** or the admin role.
- Only administrators add signals to the inventory, purge the signals, turn case opening on or off, and change the sources.
- Most trigger paths need a source: [connect OpenCTI, OpenAEV or OpenCRQ](/xtm-one/build/integrations/) to XTM One first.

## Read the signals

Open :menu[CTEM > Signals]. The **Sources** button, at the top right, counts the trigger paths with a source on, such as 4/12. Four cards sum up the signals. The first three open the list on their signals:

| Card | What it counts |
| --- | --- |
| **Signals in 30 days** | The signals of the last 30 days. Below, the count of all signals |
| **Unmatched** | The signals your inventory does not hold. Below, the count of new signals |
| **Signals with a case** | The signals that opened or joined a case. Below, the count of open cases |
| **Trigger paths connected** | The trigger paths with a source on, with the logos of their sources. **Sources** opens their page |

Above the table, the state filter gives each state with its count:

| State | Meaning |
| --- | --- |
| **New** | The loop has not decided yet: the reason reads "Waiting for reconcile" |
| **Confirmed** | The signal passed the scope gate and waits to open its case, for example while case opening is off |
| **Unmatched** | The signal names nothing your inventory holds: "Not in your inventory" |
| **Discarded** | Someone dismissed it, its source contradicted it, or the policy excludes it |
| **Watchlist** | The signal is below a threshold of the policy, such as the scope minimum or a CVSS minimum |
| **Case opened** | The signal opened or joined a case |

Each row gives the **Signal**, its **Trigger path**, its **Source**, its state with the reason under **State and why**, when it was **First seen**, and its **Case**. On a narrow screen, the **Case** column is hidden. The rows are sorted newest first, 25 per page. Type in **Search signal, path or source** to find one, filter the **Trigger path** and the **Source**, and export the rows as CSV.

The reason says why the loop stopped the signal, such as "Criticality Medium below the scope threshold High", or "Dismissed by" with a name. The thresholds come from the [prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy). With no source connected, the table reads "No signal yet: no source is connected."

### Follow a signal through the loop

Click a row to open **Loop trace**, the path of the signal through the loop. Its address ends with `?signal=` and the signal's identifier, so you can share it. The panel gives:

- **Initial event**: the trigger path and its lens, the subject, the state with its reason, the **CVSS**, **EPSS**, **Criticality** and **Confidence**, how many times it was **Seen**, and the evidence of its source.
- **Loop progress**: each gate with its **Decision**, its **Reason** and its **Next step**, such as "It stays here until your inventory holds it" or "Becomes a case if criticality rises to High". A signal with a case offers **Open case**.
- **Policy funnel**: each rule of the policy the signal passed or failed.
- **Scope and criticality**: the **Matched assets**, the **Criticality** and the **Scope threshold**, with the risk scenarios read.
- **Primary assets reached**: the primary assets the signal touches.

On a case page, a signal under **Opened by** opens the same panel, with **Open in Signals**. See [how cases are built](/xtm-one/use/ctem-cases/#how-cases-are-built).

### How signals are recorded

A source records a signal once. When it sees the same thing again, the signal moves its last sighting and counts one more under **Seen**: its state, its decision and its case stay. Signals come from the live listeners of your integrations, from scheduled passes, from signed webhooks, from agents with the [CTEM tools](/xtm-one/build/tools/), and from the API, `POST /api/v1/ctem-signals`. Recording a signal calls no model, and neither does the first decision on it: the reconcile and the scope gate apply the rules of your policy, and the state they give carries its reason under **State and why**.

## Triage the signals

Select signals, then click an action above the table. **Dismiss signals**, **Restore** and **Check again** answer with the number of signals changed, such as "3 signals dismissed", or "No signal changed". **Add to inventory** answers with the number of entries it added to the inventory:

| Action | What it does |
| --- | --- |
| **Dismiss signals** | Moves the signals to **Discarded**, with "Dismissed by" and your name |
| **Restore** | Sends dismissed signals through the loop again: the loop decides each one anew |
| **Check again** | Runs the signals through the loop again. A dismissed signal stays dismissed |
| **Add to inventory** | For administrators, on **Unmatched** signals: adds a host as an asset, a software as a software product, and an identity's email domain as an owned domain. The loop then decides the signals again |

A signal in **Case opened** cannot be selected: "This signal opened a case: the case owns it now." When you filter one state, at most one trigger path, no source and no search, the "select all" link with the count takes every signal of the filter, not only the page. An action takes 2,000 signals at most. A signal confirmed when it is recorded opens or joins its case at once. One that your action confirms does so at the next case sweep, hourly by default. Neither does while case opening is off.

When a member with only **View signals and cases** tries, XTM One answers "The signals could not be updated".

## Choose the sources of each trigger path

A trigger path is a kind of change that starts the loop, such as **New vulnerability on a running version** or **Credential or secret leak**. Click **Sources** to open the **Signal sources** page, `/ctem/signals/sources`. **Back to Signals** returns to the list.

::screenshot{id=xtm-one-ctem-signal-sources alt="The Signal sources page of Hélène Marchetti: Back to Signals, the title with the Case opening switch at the top right, then the trigger paths of the Inside lens, What your own tools see in your environment, each with its sources, how many are on, its status, its signals of the last 30 days and its actions."}

The page groups the 12 trigger paths by lens:

| Lens | What it sees | Trigger paths |
| --- | --- | --- |
| **Inside** | "What your own tools see in your environment" | **Code or dependency flaw before production**, **Proven exploitable to a primary asset**, **Mitigation regression**, **Control or evidence decay**, **Blind spot or coverage gap** |
| **Outside** | "What an attacker sees of you from the internet" | **New exposure**, **Stale or orphaned asset**, **Attack-surface drift** |
| **World** | "What happens in the threat landscape that may concern you" | **New vulnerability on a running version**, **Relevant new threat or actor**, **Credential or secret leak**, **Third-party or sub-processor event** |

Each row gives the **Trigger path** and its description, its **Sources** with their kind, and **Sources on**, such as "1 of 3". It also gives the **Status**, the **Signals (30 days)** with the **New**, **Unmatched**, **Watchlist** and **Case opened** counts on hover, and the **Last signal**. A source is a **Live listener**, a **Scheduled pass**, a **PIR playbook** or a **Signed webhook**. Filter the rows by **Status** and **Lens**.

| Status | Meaning |
| --- | --- |
| **Enabled** | Every source used on the path is on |
| **Partly enabled** | Some sources are on, others are off or not set up |
| **Error** | A source of the path failed |
| **Not set up** | No source is on, and one waits for an administrator to set it up |
| **Off** | No source is on, and one is turned off |
| **Not connected** | No integration of the path is connected to this platform, or every source of a connected one is off the path |
| **Agents and API only** | The path has no integration source: agents and the API record it |

A path with no source on reads "No source on: nothing records this path", with **Open its sources**.

**Actions** offers **Connect** or **Turn on** for a source of the path that is not connected or is off, and **Set up** to administrators for a source to set up. When nothing is left to connect, it offers **Open signals** with the number of signals of the path.

### Turn a source on or off

Click a row to open **Sources of this trigger path**. The table lists each **Source**, its **Kind**, its **Integration**, who it runs as (**Run as**), its **Status**, its **Signals (30 days)** and its **Last signal**. Other users read it, with "Only an administrator can change the sources of a trigger path." Administrators click a source, or its **Configure** icon, to set it:

- **Use on this path** takes the source off this path only, or puts it back: "Source taken off this path", "Source used on this path".
- A live listener runs while its integration is connected, unless it needs **Set up**, below. Some are off by default, such as **Live listener · Code scanning** of GitHub: they record nothing until you turn **Use on this path** on.
- A scheduled pass has its **Scheduled pass on** switch. The switch is organization-wide, and the panel names the other paths the pass also feeds. A pass with no owned domain or address range has nothing to look up: **Open its settings** opens the [exposure policy](/xtm-one/use/ctem-inventory/#business-and-exposure-policy).
- A source that XTM One delivers through objects in OpenCTI or OpenAEV, such as the OpenCTI live listener or PIR playbook, needs **Set up**.

To set up such a source:

:::steps
1. Click **Set up**, or turn its switch on. **Turn on** and the name of the source opens: XTM One creates the objects that deliver the source in the integration, as the user you pick.
2. In **Run as**, pick a user with a connected integration to this platform and the rights to create its triggers.
3. Click **Turn on**. XTM One confirms with "Source turned on".
:::

The objects stay until you turn the source off. When the integration is not connected, **Connect** opens it.

### Receive signals from a signed webhook

Any tool that posts JSON can record signals on a path through a signed webhook:

:::steps
1. In **Sources of this trigger path**, click **Add a signed webhook**.
2. Enter the **Name**, then the **Path of the event id**, `event.id` by default. The id names the signal and drops a repeated delivery.
3. Enter the **Path of the label**, `event.host` by default, and the **Path of the severity**, `event.severity` by default.
4. Click **Create, off**. Copy the secret: it is shown this once.
5. Give the sender the **Receiver** URL. The sender signs each request with the HMAC-SHA256 of the raw body, keyed with the secret, as `sha256=` and the hexadecimal digest in the header the dialog names.
6. Click **Test the mapping on a sample**, paste a sample and click **Test**. The result reads the id, the label and the severity: nothing is recorded.
7. Turn the webhook on with its switch: "Webhook source on".
:::

**Rotate the secret** makes a new secret, and the old one is refused from then on. When the last delivery recorded nothing, **Configure and test** says why.

### Pause case opening

The **Case opening** switch, at the top right of **Signal sources**, is on by default: "Open a case for each confirmed signal". While it is off, the confirmed signals wait, and the switch counts them, such as "Off: 3 confirmed signals are waiting". When you turn it on with signals waiting, confirm with **Turn on** in **Turn case opening on?**: the signals open or join their cases at once. The same switch sits on the [Cases](/xtm-one/use/ctem-cases/#pause-case-opening-or-delete-cases) page.

## Purge all signals

Administrators remove every signal at once, for example after a test. This also deletes every case a signal opened or joined, with its history, and cancels its open work items and armed timers. The sources, their settings and the case opening switch stay.

What the purge leaves outside XTM One stays where it is: the Jira tickets, the detection rules pushed to Microsoft Defender XDR, the OpenAEV payloads, injects and simulations, the OpenCTI reports, the OpenCRQ data and the GitHub pull requests the loop opened. The changes the loop applied are recorded on the cases, so their records go with the cases: the rollback of a detection rule is then done in its tool.

The OpenCTI threat packages and the OpenAEV validation scenarios the cases created stay too, by default. A purge started through the API or the `purge_ctem_signals` agent tool with `module_artifacts` set to `remove` also deletes, with the administrator's own access, the objects each deleted case recorded: its OpenCTI draft, grouping and security coverage, and its OpenAEV validation scenario. An object the case did not create, or that a person changed since, is kept and named in the result of the purge.

:::steps
1. Click the trash icon **Purge all signals**, at the top right of **Signals**.
2. Read **Purge all signals?** and the counts. Signal intake is paused while the purge runs: what the sources push meanwhile is not recorded.
3. To read the signals the sources still hold afterwards, turn on **Resync signals from sources after the purge**.
4. Type the code the dialog shows, then click **Purge**. This cannot be undone.
:::

**Purging all signals** follows its steps: **Pause signal intake**, **Delete the signals and their cases**, **Resync from the sources** and **Resume signal intake**. You can close the dialog: the purge goes on. It ends on **Purge finished**, **Purge failed** or **Purge interrupted**. One purge runs at a time.

:::example[Hélène follows the edge gateway signal]
Grand Meridian Hotels runs Example Edge Gateway on its Paris data center edge gateway. Hélène Marchetti, its CISO, opens :menu[CTEM > Signals]. OpenCTI recorded CVE-2024-3400 on **New vulnerability on a running version**, and its state is **Case opened**.

She clicks the row. **Loop trace** shows that the signal reached the Paris data center edge gateway, of criticality **Very high**, above the scope threshold **High**. **Open case** leads her to "Upgrade Example Networks Example Edge Gateway to a fixed version". On **Signal sources**, she checks the **Status** of each path of the World lens, and opens the sources of the paths that record nothing yet.
:::

## What's next

- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/) in the cases.
- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/), so fewer signals stay unmatched.
- [Set the prioritization policy](/xtm-one/administer/organization-profile/#set-the-prioritization-policy) that weighs the signals.
- [Give an agent recurring work with an assignment](/xtm-one/build/agents/#give-it-recurring-work-with-an-assignment) that starts on a CTEM signal.
- [Follow the funnel and the cases](/xtm-one/use/dashboard/#follow-the-funnel-and-the-cases) on the dashboard.
