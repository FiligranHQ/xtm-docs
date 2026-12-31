---
title: Read everything a source reports about a finding
description: Open an exposure finding in XTM One to read whether its source still reports it, its software, risk, dates, asset and cases, and open it in its source, OpenCRQ or OpenAEV.
doc_type: how-to
products: [xtm-one]
personas: [soc-analyst, soc-manager, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-30
no_screenshot: No source of the capture stack reports a finding, such as a scanner, an EDR, a cloud or a code source, so no finding page opens there.
no_example: A worked example would follow a finding of a scanner, EDR, cloud or code source, which the demonstration platform does not run.
---

An exposure finding is what one of your sources reports on one asset: a vulnerability on a device, a misconfiguration, a code flaw, a leaked secret or a service newly exposed to the internet. The page of a finding gathers what its source says about it: whether the source still reports it, the software it hits, its risk, when it was seen, the asset it sits on and every CTEM case its signals joined. Its address is a link you can share with the team that fixes it.

::diagram{id=xtm-one-ctem-finding}

## Before you start

- Reading a finding needs a role with a CTEM capability, **View CTEM signals**, **View CTEM cases** or **Decide on CTEM cases**, or the admin role. Anyone else who opens a link to a finding lands on the home page. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- Findings come from the sources an administrator adds, such as a scanner, an EDR, a cloud or a code source. Without one, XTM One holds no finding: see [Choose the integrations XTM One reads findings from](/xtm-one/use/ctem-signals/#choose-the-integrations-xtm-one-reads-findings-from).

## Open a finding

Every list of findings opens the page of a finding when you click its row:

- The **Findings** section of [the page of an asset](/xtm-one/use/ctem-asset/#its-findings), and that of [an asset group](/xtm-one/use/ctem-inventory/#asset-groups), which gathers the findings of all its assets. The section opens on the open findings: remove its **Finding state** filter to reach a fixed, ignored or deleted one.
- The **Findings** card of [the page of a source](/xtm-one/use/ctem-signals/#read-the-page-of-a-source), in **Signals configuration**.
- The **Assets** table of [the page of a case](/xtm-one/use/ctem-cases/#read-the-state-of-each-asset): click the state of an asset, then **Open the finding page** in **Finding on this device**. The link shows for each source whose finding XTM One holds.

On the page of a finding, the menu keeps :menu[CTEM > Signals] highlighted. **Back** returns to the page you came from. Opened from a shared link, **Back** goes to the **Paths** tab of **Signals configuration**.

## Read the finding

:::steps
1. Read the name of the finding, beside the bug icon. A vulnerability with a CVE reads the CVE, followed by the installed version when the source names no software. An OpenAEV finding whose title names one CVE reads that CVE too. A secret reads its type and a short fingerprint, never its value. Any other finding reads the words of its source, such as a port and its service.
2. Read the line under the name: the title its source gives, without the asset it ends on. When that title adds nothing to the name, the line gives the kind of the finding instead: **Vulnerability**, **Misconfiguration**, **Code flaw**, **Secret** or **Exposure**. A cloud configuration finding of Wiz or Prisma Cloud is a **Misconfiguration**, unless it names a CVE.
3. Read the state of the finding at its source, beside the name, and hover it for the details.
4. Read the facts below, group by group.
:::

| State | Hover text | Meaning |
| --- | --- | --- |
| **Open**, in orange | "Still reported by its source" | The source still lists the finding. |
| **Ignored**, in grey | "Ignored at the source on" a date ": no fix is proven" | Someone ignored the finding in its source, such as an ignored issue in Aikido. Nothing proves the flaw is gone. |
| **Deleted**, in grey | "Deleted at the source on" a date ": no fix is proven" | The finding no longer exists in its source, such as a finding deleted in OpenAEV. Nothing proves the flaw is gone. |
| **Fixed**, in green | "Fixed at the source on" a date | The source named the finding resolved, or a complete read of its asset no longer listed it. |

A complete read that no longer lists a finding does not always fix it. Microsoft Defender Vulnerability Management stops listing the findings of a device that went silent, while it still lists the device. For a source that tells when each device last sent data, as Defender does, a finding missing from a complete read is fixed only once its device sent data after the finding was last listed. Until then, the finding stays **Open**: a silent device proves no fix. Once fixed this way, the finding stays **Fixed** if its device goes silent later, for example when Defender shows the device inactive. Only a read that lists the finding again opens it again.

An EDR that records a computer again gives it a new record, and keeps the old record with its findings for weeks. The inventory merges both records into one asset: see [Choose how records merge](/xtm-one/use/ctem-inventory/#choose-how-records-merge). A finding of the old record is then judged on the current record. It is stored **Fixed**, even while the EDR still lists it, once the current record does not list it and either:

- The EDR listed at least one finding on the current record, whatever its CVE.
- Since the old record last reported, the inventory reads a version at or above the fix its case names for that release line.

The **Findings** lists of the asset and of its groups leave out the findings of the old record.

A finding that its source reports again is open again, with its first sighting kept.

The facts come in four groups. A fact the source leaves empty is left out, and a group without any fact is hidden.

| Group | What it reads |
| --- | --- |
| **Affected software** | The **Product** the finding hits, its **Ecosystem** and **Package URL** for a package, the **Installed version** and the **Fixed version**. |
| **Risk** | The **Security advisory**, a CVE linked to its record on cve.org or a GitHub advisory linked to GitHub, then the **Kind**, when the line under the name gives a title. The **Severity**, the **CVSS** score and the **EPSS** probability of exploitation, as a percentage. **KEV** reads **Yes** for a vulnerability known to be exploited, and **Fix available** says whether a fix exists. Last, the **Weaknesses (CWE)**. |
| **Detection** | The **Source**, with its logo and its name, and an arrow that opens the finding there: see [Open the finding in its source](#open-the-finding-in-its-source). Then **First seen** and **Last seen**: the dates the source gives for its own detections, or else the times XTM One read the finding. Last, **Fixed on** for a fixed finding, **Ignored on** for an ignored one and **Deleted on** for a deleted one. |
| **Location** | The **Asset** the finding sits on, linked to its page when your inventory holds it, else the name the source gives it, without a link. The **Identity keys**, the other identifiers the source gives for the asset. Then the **Case**, or **Cases**, that its signals joined, each with the state of the case and a link to its page. |

### Open the finding in its source

The arrow next to the **Source** of a finding opens it in that source, in a new tab. Hover the arrow to read where it goes:

- **Open in** and the name of the source opens the page of the finding itself, from the address its source sent with it. Sources such as GitHub, GitLab, Wiz, Horizon3 NodeZero and OpenAEV send one. XTM One keeps only a plain web address that leads past the home page of the source. For OpenAEV, the address must also be on the host of the OpenAEV instance XTM One is connected to.
- **Open the device in** and the name of the source opens the page of the device the finding sits on. Microsoft Defender sends no page for a finding: the arrow opens the device in the Defender portal, **Open the device in Microsoft Defender for Endpoint**.

Without an arrow, XTM One knows no reliable address for the finding, and builds none. A new sighting of the finding that comes without an address keeps the one already known.

### Open the same finding in OpenCRQ or OpenAEV

When another module of the XTM platform holds the same finding, an icon at the top right of the page opens it there, **Open in OpenCRQ** or **Open in OpenAEV**. Without an icon, the module does not hold the finding, or XTM One could not read it: the page shows the same facts.

- **Open in OpenCRQ** shows once a findings destination to OpenCRQ pushed the finding, and OpenCRQ gives back the page of that finding. XTM One asks with the OpenCRQ connection of the user the push runs as. See [Push the findings to the other modules](/xtm-one/use/ctem-signals/#push-the-findings-to-the-other-modules).
- **Open in OpenAEV** shows for a vulnerability with a CVE, on an asset of your inventory, when OpenAEV holds a finding of the same CVE on an asset of the same name. XTM One looks for it with your own OpenAEV access: the icon shows only when your OpenAEV account reads that finding.

XTM One keeps each answer for 5 minutes: a finding pushed a moment ago can take that long to show its icon.

## When a finding is not found

A link to a finding that XTM One no longer holds opens **Finding not found**: "This finding is gone: its source no longer reports it, or it was never read here." **Back** goes to the **Paths** tab of **Signals configuration**.

Of what OpenAEV finds, XTM One keeps only a weakness on a host it names, such as a CVE, a vulnerability or credentials. A note, such as an open port or a text output, and a passive observation stay in OpenAEV. A note that an earlier version kept is deleted at the next hourly check of the OpenAEV findings, unless a case or an accepted risk holds it.

XTM One deletes a finding that no trigger path and no destination used for 30 days, and that its source neither reported nor still listed for 30 days, unless it sits on an asset of your inventory. A platform engineer changes these days with `EXPOSURE_FINDINGS_UNUSED_RETENTION_DAYS`, where 0 keeps every finding: see the [configuration reference](/reference/xtm-one/configuration/).

## What's next

- [Read everything known about an asset](/xtm-one/use/ctem-asset/), with its other findings.
- [Read the page of a source](/xtm-one/use/ctem-signals/#read-the-page-of-a-source) and the findings it reports.
- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/) in the cases.
- [Keep the inventory of what your organization runs](/xtm-one/use/ctem-inventory/).
