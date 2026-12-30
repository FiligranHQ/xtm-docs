---
title: Review what your injects discovered
description: Find the vulnerabilities, ports, accounts and credentials your injects extracted, see the asset and the injectors behind each one, read a CVE's context, and delete what you no longer need.
doc_type: how-to
products:
  - openaev
personas: [validation-engineer, soc-analyst]
owner: docs-openaev
last_reviewed: 2026-11-07
migrated_from:
  - openaev:/usage/findings/
---

A finding is one fact an inject discovered on your environment: a CVE on a server, an open port, an account, a password, a share. OpenAEV extracts it from the output of the inject, attaches it to the asset or the person it was found on, and dates every time it is seen again. This page lists the findings, opens one to see where and when it appeared, deletes the ones you no longer need, and explains why some values are partly hidden. Findings come from the output parser of an action: see [Turn an action's output into findings](/openaev/use/threat-arsenal/output-parsers/). XTM One can add the CVEs your scanners report on the same assets.

::diagram{id=openaev-findings-flow}

## Before you start

- Your role has **Access findings**. Without it, :menu[Findings] does not show in the menu.
- An inject whose action has an output parser has run, in a simulation or an atomic test.
- To delete findings, you are in a group with the `Manager` or the `Admin` role of the tenant. The role editor offers no capability for it: see [How access works in OpenAEV](/openaev/concepts/access/).

## How findings are made

When an inject's output arrives, its parser turns each value it recognizes into a finding, with a type. A finding is one value of one type in one place: an asset, a person for what a phishing captures, or no known place when an injector's output names no asset the platform knows. Such a finding, like a person's, has no asset on its line. From an OpenAEV agent's output, a value whose host matches none of the assets the inject targets is not recorded, and OpenAEV writes a warning in its log. When another inject finds it again in that place, in a simulation or an atomic test, or the same inject once launched again, OpenAEV records a new occurrence of the finding and moves its last-seen date, instead of creating a second one. The same inject reporting it twice in one run adds nothing. The :menu[Findings] page shows each finding on its own card or line: the same value found on two assets reads as two findings, one per asset.

A finding's **First seen** and **Last seen** are the dates of the first and the latest inject that found it. An injector that looks a value up in an outside source instead of probing the asset, a passive lookup, can give the time the source observed it: the finding's dates then take that time, never a later one than the inject's date. The occurrence keeps the inject's date as its **Seen** date.

A value longer than 2,048 bytes, once masked, is too long to index: OpenAEV skips that finding, records the other findings of the inject, and writes a warning in its log.

Deleting the inject, the simulation or the atomic test that found a finding keeps the finding, its dates and its occurrences. The occurrence then reads **No longer linked to an inject**. Resetting a simulation or launching an atomic test again unlinks its occurrences the same way. When the next run finds the value again, it adds a new occurrence.

| Kind | Types |
| --- | --- |
| Vulnerabilities | CVE, enriched with the CVSS score and the CISA catalog; Vulnerability, a named vulnerability with its status; Weakness, a weakness that is not a CVE, such as a weak certificate or a weak configuration |
| Network | IPv4, IPv6, Port, Ports scan |
| Accounts and secrets | Credentials, Username, Admin username, Email, SID, Group, Computer |
| Active Directory | Delegation, Password policy, Kerberoastable account, AS-REP roastable account, Account with password not required |
| Files | File, Share |
| Free values | Text, Number, Action output (the raw output of the action) |

A **Weakness** finding is known by its name, whatever its letter case. The action reports a severity with it, but the same weakness found again on the same asset with another severity is a new occurrence, not a second finding. A **Text** value an injector sends with the identifier of the asset it was found on is attached to that asset; without one, it has no known place.

:::xtm-one[Add the CVEs your scanners report]
XTM One pushes to OpenAEV the CVEs its sources, such as your vulnerability scanners, report on the assets of its inventory, once the OpenAEV destination of its signals configuration is on: see [Push the findings to the other modules](/xtm-one/use/ctem-signals/#push-the-findings-to-the-other-modules). It pushes only a finding with a CVE, on an asset it knows by a hostname, an IP address, a MAC address or a cloud identifier. OpenAEV records each one as an occurrence of a **CVE** finding, one finding per asset and CVE: the CVE a simulation found on the same asset stays one finding, with the occurrences of both. The asset is the OpenAEV asset XTM One names, when OpenAEV has it; otherwise the endpoint those identifiers match, or a new endpoint OpenAEV creates, named after the asset in XTM One or, without a name, its hostname or address.

Such an occurrence reads **No longer linked to an inject**, with `-` as its **Context** and `external` as its **Field**. A finding that only XTM One reported shows `-` under **Sources**, which names injectors only. Its **Seen** date is the time of the push; the finding's dates take the time the scanner observed it, never a later one. When the finding is fixed or leaves the filters of XTM One, XTM One withdraws its occurrence: the occurrence stays in the list.
:::

## List the findings

:::steps

1. Open :menu[Findings]. Each card is one value of one type in one place: its type, its value, the **Asset** it was found on and when it was **Last seen**. A **CVE** card adds its CVSS 3.1 score and severity, such as `9.8 Critical`, when the CVE taxonomy of your tenant gives one; a CVE without a score shows none. A finding about a person, such as a password a phishing captured, reads `-` as its asset. The most recently seen come first, and more load as you scroll down; the toolbar counts the results.
2. Narrow it: type part of a value in the search bar, or of the inject, simulation or scenario that found it. Tick one or more types under **Type** in the **Filters** panel: each type gives the number of findings it would show under your other filters, the most found first. Add a filter on **Type**, **Value**, the first or last seen date, **Asset**, **Asset groups** or **Sources**, the injectors that found it. The page keeps your filters.
3. Switch between **Grid view** and **List view** with the buttons of the toolbar. The list view shows one line per finding, with its **Type**, **Value**, **Asset**, **Sources**, **First seen** and **Last seen**; click a column title other than **Asset** and **Sources** to sort on it. The grid view sorts with **Sort by**: **Type**, **Value**, **First seen** or **Last seen**. The page keeps the view you chose.
4. Click a card or a line to open the finding.

:::

The **Type** panel leaves out the raw output of an action and the signatures expectations match on, which you never look for. When the search fails, the page reads **The findings could not be loaded.** instead of an empty list.

A filter on **Asset groups** finds the findings of the assets in the group, whether you added the asset to the group or it matches the filter of a dynamic group, and whatever the inject targeted. **Empty** and **Not empty** only count the groups an asset was added to. In :menu[Findings], the filter offers every asset group of your tenant, even one with no finding yet; in the **Findings** tab of a simulation, a scenario or an inject's result, it offers the groups their injects target.

::screenshot{id=openaev-findings-list alt="The Findings page in grid view: the Filters panel counts the findings of each type, and the cards show the credential ni****** the phishing exercise captured, with no asset, two Ports scan findings, 10.20.8.21:443 (https) and 10.20.8.15:5432 (postgresql), the CVE CVE-2021-42013 with its CVSS score of 9.8 Critical, the Weakness TLS certificate signed with SHA-1 and the masked credential booking_app:Su******, the last five on the asset booking-web-01."}

The **Sources** column shows the icon of each injector whose injects found the finding, in any of its occurrences: hover an icon to read its name. It shows one icon, then a `+` count that lists the other injectors when you hover it. A finding with no occurrence linked to an inject, such as one only XTM One reported, reads `-`. The **Sources** filter offers the injectors by name.

::screenshot{id=openaev-findings-list-view alt="The Findings page in list view: each line gives the type, value and asset of a finding, the Sources column shows the icon of the injector that found it, then its first and last seen dates."}

The same list, limited to its scope, is in the **Findings** tab of a simulation, of a scenario (every simulation of the scenario together) and of an inject's result, and on the page of an endpoint. There it is a list with pages, with the **Sources** column, filtered on **Type**, the dates, **Asset**, **Asset groups** or **Sources**.

## Read a finding

A finding's page describes one value in one place, read by occurrence: each time an inject found it there. Its header counts the **Occurrences**, and, for a CVE, gives the **CVSS score**.

- **Information** gives its **Type**, **Value**, **Target** (the asset or the person it was found on), **First seen**, **Last seen** and **Tags**.
- **Also detected on :** lists every occurrence, the most recent first: the **Inject** that found it, its **Context** (the simulation, or **Atomic testing**), the **Field** of the output it came from and when it was **Seen**. Switch between **List view** and **Timeline view**; the timeline plots the 500 most recent occurrences, and says so when there are more.
- The same value on another asset is another finding: find it in :menu[Findings] with a search on the value.
- The **Explore in graph** button of the header opens :menu[Graph] centered on the finding, with the asset it was found on and the injects that found it. It shows when your role has **Access assets**.
- The **More actions** menu of the header deletes the finding: see [Delete findings](#delete-findings).
- For a CVE, a **Vulnerability** panel adds its **CVSS Version 3.1** score, its **Status**, **Published** date, **Source** and **Description**, its weakness enumeration (CWE), its references, and, when it is in the catalog, the **CISA's Known Exploited Vulnerabilities Catalog** entry with its **Due Date** and **Required Action**. **View on NVD** opens it at the National Vulnerability Database. The **Remediation** guidance of the panel requires the Enterprise Edition.

::screenshot{id=openaev-findings-detail-cve alt="The page of the CVE-2021-42013 finding: its Information with booking-web-01 as its target, the Vulnerability panel with a CVSS score of 9.8 Critical, its listing in CISA's Known Exploited Vulnerabilities catalog, its remediation and references, and the occurrences of the atomic test that found it."}

The vulnerability data comes from the CVE taxonomy of the platform: a CVE it does not know reads **There is no information about this vulnerability yet.** See [Taxonomies](/openaev/administer/taxonomies/).

## Delete findings

Deleting a finding removes it and all its occurrences from every list, the :menu[Findings] page and the **Findings** tabs alike. The injects, simulations, atomic tests and assets it was found on are kept. A finding you delete comes back when an inject, or XTM One, reports the same value in the same place again: it then starts over with a single occurrence.

To delete one finding:

:::steps

1. Open the finding from :menu[Findings].
2. Click **More actions**, the menu at the top right of its page, then **Delete**.
3. Confirm with **Delete**. The dialog reads "Do you want to delete this finding? Its occurrences are deleted with it; the injects, simulations and assets it was found on are kept." OpenAEV goes back to :menu[Findings].

:::

::screenshot{id=openaev-findings-delete alt="The confirmation dialog of a finding's Delete action: it says that the occurrences of the finding are deleted with it and that its injects, simulations and assets are kept, with the Cancel and Delete buttons."}

To delete several findings at once, use the list view of :menu[Findings]: the **Findings** tabs of a simulation, a scenario or an asset have no check boxes.

:::steps

1. Switch :menu[Findings] to **List view**.
2. Tick the check box of each finding to delete. The check box of the header selects every finding loaded so far, or clears the selection. While a finding is selected, the header counts the selected findings.
3. Click the **Delete** button of the header, then confirm with **Delete**. The findings leave the list and the toolbar counts fewer results.

:::

:::example[Clear the findings of a trial run]
On 12 April 2026, the validation engineer of Grand Meridian Hotels tries a new output parser on `booking-web-01` before using it in the Velvet Harbor scenario. Its first version reads every line of the web server's banner as a **Text** finding: a dozen findings that say nothing about the exposure of the booking web front. The engineer opens :menu[Findings], switches to **List view** and ticks **Text** under **Type**: the list keeps the findings of the trial run. The engineer ticks the check box of the header, clicks **Delete** and confirms. The **CVE**, **Ports scan** and **Credentials** findings of the asset stay, with all their occurrences, and so does the atomic test that ran the parser.
:::

## Why some values are partly hidden

A finding whose type holds a password, a hash or a key is sensitive. OpenAEV masks its secret part wherever it shows it: the lists, the finding's page, the results of injects, dashboards, widgets and the reports made from them.

- Only the secret part of a credential an action reports as account and secret is masked: `booking_app:Summit2026!` reads `booking_app:Su******`. The account stays visible, because it tells you which account is exposed. A credential a phishing captured is masked whole, account included, such as `ni******`.
- The mask keeps the first two characters, so you recognize a secret you already know, and has a fixed width, so it does not give away the length. A secret shorter than five characters is masked entirely.
- **Password policy** values are never masked: they name a policy setting, not a secret. Kerberoastable and AS-REP roastable accounts show the account name only.

Search, filters, sorting, notification triggers and dashboards work on the masked value only. A search on `booking_app` or `Su` finds the credential; a search on `Summit` finds nothing. Two passwords that start with the same two characters on the same account show as two cards that read the same. A saved filter or trigger written on a full secret no longer matches: rewrite it on the account name.

The platform keeps the full value in its database, for deduplication and attack paths. Protect the database and its backups like any store of credentials.

:::example[Find out what the booking web front gives away]
On 12 April 2026, the validation engineer of Grand Meridian Hotels runs the atomic test **Booking web front discovery on booking-web-01**. Its action replays what Velvet Harbor learned on the web front of the booking system, and its output parser turns what it prints into findings. The engineer opens :menu[Findings]: five of its cards come from this test, all on the asset `booking-web-01`; the sixth, `ni******`, is the account the phishing exercise of the front desks captured. Ticking **Ports scan** under **Type** keeps the two port findings: one shows that the web front reaches the booking database, `10.20.8.15:5432 (postgresql)`. With the type unticked again, a **Credentials** finding reads `booking_app:Su******`: the database account of the booking application, found in a configuration file. A **Weakness** finding, `TLS certificate signed with SHA-1`, is no CVE but a debt of the web front's configuration, which the next run of the test finds again as an occurrence of the same finding.

The engineer opens the **CVE** finding `CVE-2021-42013`. Its **Vulnerability** panel gives a **CVSS Version 3.1** score of 9.8, shows it in **CISA's Known Exploited Vulnerabilities Catalog** with its **Required Action**, and its remediation asks for Apache HTTP Server 2.4.51 or later. Its **Target** is `booking-web-01`, and **Also detected on :** shows the atomic test that found it, with the date it was seen. The engineer sends the three findings to Hélène Marchetti, the CISO: from the web front, an attacker reaches the booking database with a valid account.
:::

## What's next

- [Read the result of an inject](/openaev/use/injects/results/): the findings of one inject, next to its expectations.
- [Turn an action's output into findings](/openaev/use/threat-arsenal/output-parsers/).
- [Taxonomies](/openaev/administer/taxonomies/): the CVE data behind the vulnerability panel.
- [Custom dashboards](/openaev/use/dashboards/): chart findings over time.
