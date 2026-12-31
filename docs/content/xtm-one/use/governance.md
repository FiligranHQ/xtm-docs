---
title: Follow your exposure posture against its target
description: Read the Governance & Risk page of XTM One to see how far the exposure posture stands from the target your organization set, which accepted risks expire soon, and set that target.
doc_type: how-to
products: [xtm-one, opencrq]
personas: [executive, risk-manager, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-30
---

The **Governance & Risk** page of XTM One answers the questions a CISO gets from the board: are we where we said we would be, which risks did we accept, and how fast do we close exposures? It draws your exposure posture over the last 90 days against the posture target your organization set, and shades the gap. It lists the CTEM cases waiting for a decision and counts those whose risk was accepted. It holds your TLS endpoints against the dated post-quantum cryptography requirements, with an evidence file for an audit. It places the accepted risks in force by the days left before they end. Last, it measures how long the steps of the CTEM loop take. The page reads the posture history, the organization profile, the signals and the history of the cases, and never calls a model. The posture itself is explained in [Read the home dashboard](/xtm-one/use/dashboard/#read-the-exposure-posture).

::screenshot{id=xtm-one-governance-posture-target alt="The Governance & Risk page of Hélène Marchetti: above the title, the badge that places the posture against the target of 75; the exposure posture with its band, and the posture target of 75; the Posture against target chart on the five band zones with the dashed Target 75 line and a single day, Trend after 2 days of history; the Decisions and accepted risks card with no case yet; the Post-quantum compliance card, waiting for the first post-quantum readiness pass; then the titles of the Accepted risks and SLA adherence cards."}

## Before you start

- XTM One runs as the XTM platform's command center, with OpenCTI or OpenAEV connected: the posture comes from them. See [Read the home dashboard](/xtm-one/use/dashboard/#what-you-see-depends-on-the-platform).
- You are an administrator, or one of your groups carries a role with a CTEM capability: **View CTEM signals**, **View CTEM cases** or **Decide on CTEM cases**. Every new account joins the `CTEM Viewers` group, whose **CTEM Viewer** role holds both view capabilities. Without a CTEM capability, the address of the page sends you to the home page. See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).
- The page works in every edition, and with AI switched off.
- Only an administrator sets the posture target. The accepted risks change on their own page, beside **Configuration** on :menu[CTEM > Cases]: see [Review the accepted risks](/xtm-one/use/ctem-cases/#review-the-accepted-risks).
- The page reads the vertical you chose on the dashboard: **Cyber**, **FIMI** or **Fraud**.

## Open the page

On the home dashboard, the last column of **Exposure lifecycle** is **Governance & Risk**: click it, or its **Open Governance & Risk**. The **Governance & Risk** card, which **Add a widget** offers, has the same button. **Back to Command Center**, above the header of the page, returns to the dashboard.

The header gives two figures:

- **Exposure posture**: the measured score out of 100, and its band, the same as on the dashboard.
- **Posture target**: the score the organization aims for, or `--` while none is set.

Above the title, a badge says where the posture stands: "12 points below the target of 75" in red, or "At or above the target of 75" in green. The info button next to the title, **About Governance & Risk**, says what the page shows.

## Read the posture against its target

**Posture against target** draws one point per day over the last 90 days: your exposure posture, as the dashboard computes it for you. One score is kept per day, the last one computed that day. Hover a point to read its day and score.

Behind the line, five zones give the bands of the score:

| Zone | Scores |
| --- | --- |
| **Critical** | Under 40 |
| **At risk** | From 40 to under 60 |
| **Fair** | From 60 to under 75 |
| **Good** | From 75 to under 90 |
| **Strong** | 90 and above |

The target is a dashed line, labelled "Target 75" for a target of 75. Where the posture is under it, the gap between the two is shaded in red: the wider the band, the further you are from the commitment.

A stage nobody tested used to score 0. It now has no score until an OpenAEV simulation gives a result, and no longer lowers the posture. When this change of scoring moved your scores, a thin dashed vertical line marks the first day under the new scoring. It shows while the 90 days hold that day and at least one day before it. The posture line breaks there, and a caption under the chart reads "Scoring changed on Nov 8 (dashed line): a stage nobody tested no longer counts as 0. The posture before and after that day is not comparable." Compare the gap to the target from that day on only. The stages that wait for a simulation result are explained in [Read the stages](/xtm-one/use/dashboard/#read-the-stages).

Before any day is recorded, the card says "No posture recorded yet: the first day appears after the next sync". With a single day, it shows the point and "Trend after 2 days of history". While no target is set, the card says so instead of the target line: see [Set the posture target](#set-the-posture-target).

## Follow the decisions waiting on cases

**Decisions and accepted risks**, under the chart, reads the CTEM cases you can see, across every phase of the loop. It answers two questions: which cases wait for someone to decide, and which exposures did a person choose not to fix for now?

- A count per status, each a link to the **Cases** list on that status: **Waiting for decision** and **Accepted risk**, such as "Accepted risk: 2 cases".
- "2 decisions waiting", then up to five of these cases, the oldest wait first, each with "waiting since" and how long ago. Click one to open its case; its **Back to Governance & Risk** returns here.
- **Open the decisions waiting** opens the **Cases** list on **Waiting for decision**.

With no decision waiting and no accepted risk, the card says "No decision waiting and no accepted risk." Before any case exists, it says "No case yet: cases appear when a signal matches your scope or several open issues share a fix." To decide on a case or accept its risk, see [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/).

## Check the post-quantum compliance deadlines

The **Post-quantum compliance** card, under **Decisions and accepted risks**, tells an auditor or the board where your TLS endpoints stand against five dated cryptography requirements. It reads what XTM One already stored: the post-quantum readiness of each asset group, found by the attack surface pass, and the TLS probes that OpenAEV measured. It computes nothing new and never calls a model. The info button next to its title sums it up: a requirement is at risk when open debt remains within a year of its deadline.

| Requirement | Authority | Deadline | What the endpoints owe |
| --- | --- | --- | --- |
| TLS 1.2 minimum and TLS 1.3 support on every server | NIST SP 800-52 Rev. 2 (US federal) | 1 January 2024 | A protocol below TLS 1.2 |
| No ECDSA P-256 certificate authority in a presented chain | Google Chrome root program | 15 March 2027 | An ECDSA P-256 authority in the certificate chain |
| Quantum-vulnerable key establishment and signatures deprecated | NIST IR 8547 (US federal) | 31 December 2030 | A classical-only key exchange, or certificate debt |
| Quantum-resistant key exchange used exclusively by web servers and cloud services | NSA CNSA 2.0 | 31 December 2033 | A classical-only key exchange |
| Quantum-vulnerable key establishment and signatures disallowed | NIST IR 8547 (US federal) | 31 December 2035 | A classical-only key exchange, or certificate debt |

Certificate debt is an RSA key below 3072 bits, or an ECDSA P-256 authority in the chain. An endpoint owes a requirement while the readiness case of its asset group is open, or while no case holds its group yet. A resolved case clears the group. A group whose case is an accepted risk is counted apart.

Each row gives:

- **Requirement**: its title, with its authority under it.
- **Deadline**: the date, and under it the days left, "Due today" or the days past the deadline, such as "337 days left" or "12 days past the deadline". A requirement that is ready, or not read yet, shows the date alone.
- **Status**, the most urgent first:

  | Status | Meaning |
  | --- | --- |
  | **Overdue** | Endpoints still owe the requirement, and its deadline has passed |
  | **At risk** | Endpoints still owe it, and its deadline is 365 days away or less |
  | **Migrating** | Endpoints still owe it, and its deadline is more than 365 days away |
  | **Ready** | No endpoint owes it |
  | **Not read yet** | No TLS endpoint was read yet |

  "Partial: read again on the next pass" under the status of the Chrome requirement means that a group was read before XTM One counted the P-256 authorities apart: its next pass completes the count.
- **Open endpoints**: how many endpoints still owe it, with "2 accepted" under the count when accepted risks cover some.
- **Cases**: the asset groups whose readiness case is still open, and "3 open cases", or "None open".

Click a row to open the first open case it lists. Type in **Search requirement** to find a requirement, an authority or an asset group, and filter on **Status**.

When a requirement turns **At risk** or **Overdue**, each open readiness case that covers it records "Compliance deadline at risk" or "Compliance deadline overdue" in its **History**, once per requirement and status. XTM One also raises an event, so that the fleet that runs the case files a decision on it: see [Read a post-quantum case](/xtm-one/use/ctem-cases/#read-a-post-quantum-case).

**Export evidence**, next to the title, downloads a JSON file for an audit, such as `pqc-compliance-evidence-20260412-0900.json`, and "Evidence exported" names it. The file holds the view, the endpoints listed for each asset group, the probes that OpenAEV measured, and the history of every case behind it.

Before the first readiness pass, the card says "No TLS endpoint read yet: the requirements are judged after the first post-quantum readiness pass", with no export. The pass runs when the **Outside lens** switch is on, on the **Exposure policy** tab of the cases configuration, with an attack surface integration such as Shodan or Censys. See [Read the cases configuration](/xtm-one/use/ctem-cases/#read-the-cases-configuration).

## Check the accepted risks

The **Accepted risks** card, under **Post-quantum compliance**, tells the board which decisions not to fix come up for review soon. It reads the accepted risks in force on the **Accepted risks** page of the cases: the risks a person accepted on a CTEM case, and those an administrator added directly. A risk accepted on part of a case, while the case stays open on devices the accept left out, counts as well until its end date. A risk accepted on a case you cannot see is left out. Each risk with an end date is a dot on a strip that runs from **Today** to 90 days:

- orange: ends within 30 days;
- the accent color: ends later. A risk that ends beyond 90 days sits at the end of the strip.

Hover a dot to read the risk and its days. Under the strip, the five risks that end first are listed by their title, such as "Expires today" or "Expires in 18 days". Click one to open its page among the accepted risks. **Open the accepted risks** opens the list. "Open the accepted risks, 3 more" counts the risks in force the card does not list, those with no end date included.

A risk leaves the card once its end date passes: the **Accepted risks** page keeps it under **Ended**. To review a risk before then, open its page with its owner: an administrator, or a person with **Decide on CTEM cases** for a risk accepted on a case and not everywhere, changes its end date or ends it. See [Review the accepted risks](/xtm-one/use/ctem-cases/#review-the-accepted-risks) and [Accept a risk until a date](/xtm-one/administer/organization-profile/#accept-a-risk-until-a-date).

::screenshot{id=xtm-one-governance-accepted-risks alt="The Accepted risks card of the Governance & Risk page: two dots on the strip from Today to 90 days, the orange one of CVE-2024-3094 on the legacy build server, which expires in 18 days, and Front-desk printer firmware 2.1 in Paris, which expires in 79 days; Open the accepted risks under them."}

With no accepted risk in force that has an end date, the card says "No accepted risk with an end date", with **Open the accepted risks**. When the list cannot be read, it says "Failed to load this section", with **Retry**.

## Read the SLA adherence

**SLA adherence** gives no figure yet: the card waits for the remediation service level agreements (SLAs) of OpenCRQ. Without OpenCRQ, the card says "SLA adherence needs OpenCRQ". Once an OpenCRQ instance is registered, it says "OpenCRQ is connected: SLA adherence arrives with its remediation SLAs", with a button that opens OpenCRQ.

## Measure how fast the loop runs

**Loop measures**, at the bottom of the page, tells the board how long exposures take to move through the CTEM loop. Each duration is the median over the cases you can see, read from their history: nothing is estimated.

| Measure | From | To |
| --- | --- | --- |
| **Signal to case** | The earliest signal behind the case that you may read, when it was observed | The case opening |
| **Case to first validation** | The case opening | The first validation recorded on the case |
| **Case to decision** | The case opening | The first move to **Remediating** or **Accepted risk** |
| **Case to passing re-test** | The case opening | The first validation that passes: passed, or not exposed. An inconclusive result never counts |

A duration under one hour reads "Under 1 hour". Under 48 hours it reads in hours, and beyond in days, both to one decimal. "Median of 4 cases" under the figure says how many cases reached that step. A step no case reached yet says "No case yet", never 0.

**Closed on proof** is the share of resolved cases whose latest validation passes, such as "75%" over "3 of 4 resolved cases". A case resolved on written evidence alone does not count as proven. Nor does a case an agent closed at scoping as not relevant, such as a threat that scores under the **Threat relevance minimum** of the prioritization policy: it counts among the resolved cases, with no validation behind it. An agent does not close a case that way while a fact no source could read might still lift its score to that minimum, unless a person answered a decision of the case: see [Follow the CTEM loop](/xtm-one/use/ctem-cases/#follow-the-ctem-loop). Before any case is resolved, it says "No resolved case yet".

Before the first case, the card says "No case yet: the measures start with the first case the loop opens".

## Set the posture target

The posture target is the score the organization commits to, such as 75 for a posture in the **Good** band. An administrator sets it on this page; it is saved in the organization profile.

:::steps
1. Open the **Governance & Risk** page.
2. In **Posture against target**, click **Set a posture target**, or **Change the target** once one is set.
3. In **Posture target**, type a whole number from 0 to 100. Any other value shows "Enter a whole number from 0 to 100", and **Save** stays greyed out.
4. Click **Save**. **Cancel** leaves the target as it was.
:::

"Posture target saved" confirms it. The target line and the gap show at once, and the dashboard's **Governance & Risk** column gives the target too. The audit log records each save, with its author and the fields it changed. The target is not part of the organization summary agents receive.

Only the target is saved: the rest of the profile stays as stored. When someone saved the profile after you opened the page, "The posture target was not saved" says that the profile changed since the revision you read, and nothing is saved: reload the page and set the target again.

Anyone else reads "No posture target yet: an administrator sets it" until one is set.

:::example[Hélène commits Grand Meridian to a Good posture]
On Sunday 12 April 2026, Hélène Marchetti, CISO of Grand Meridian Hotels, prepares the executive committee of Monday. The committee approved a posture in the **Good** band by the summer.

1. On the home dashboard, she clicks **Open Governance & Risk** in the **Governance & Risk** column.
2. She clicks **Set a posture target**, types `75` in **Posture target**, and clicks **Save**.
3. In **Posture against target**, the dashed "Target 75" line sits on the lower edge of the **Good** zone. The red band under it is the gap she presents to the committee.
4. In **Accepted risks**, she reads two risks in force:

   | Accepted risk | Owner | What the card says |
   | --- | --- | --- |
   | `CVE-2024-3094 on the legacy build server` | Marc Dupuis | "Expires in 18 days", its dot orange on the strip |
   | `Front-desk printer firmware 2.1 in Paris` | Hélène Marchetti | "Expires in 79 days" |

5. She clicks **Open the accepted risks**, then picks **Ended**: `CVE-2023-4966 on the Madrid VPN gateway`, owned by Julien Bernard, reads **Expired** since 5 April.
6. In **Decisions and accepted risks**, she reads "No decision waiting and no accepted risk.": no case waits for the committee.

She asks Julien Bernard to patch the Madrid gateway before Monday, and Marc Dupuis to confirm the build server is retired by 30 April. The committee then sees one commitment, one gap, and the accepted risks by end date.
:::

## What's next

- [Read the home dashboard](/xtm-one/use/dashboard/), where the **Governance & Risk** column opens this page.
- [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/), whose **Accepted risks** page keeps every accepted risk, its owner and its end date.
- [XTM One in OpenCRQ](/xtm-one/use/in-opencrq/), for the risk side of exposure.
