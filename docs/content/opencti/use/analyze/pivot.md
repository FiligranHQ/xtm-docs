---
title: Pivot and investigate
description: Start an OpenCTI investigation from a few entities, expand it along their relationships, enrich them, roll back an expansion, and turn the findings into a report or a case.
sidebar_position: 2
doc_type: how-to
products:
  - opencti
personas: [soc-analyst, cti-analyst]
owner: docs-opencti
last_reviewed: 2026-11-01
migrated_from:
  - opencti:/usage/pivoting/
---

Start from the domain or the IP address of an alert and see, in a few double-clicks, which infrastructure, malware and threat it connects to. An investigation is a private graph workspace for this: you add a few entities, expand them along their relationships, roll back what leads nowhere, and move what you found into a case or a report. This page walks you through a full investigation; [Work with graphs](/opencti/use/analyze/graphs/) covers the graph controls themselves.

## Before you start

- Your role has the **Access investigations** capability to open investigations, **Create / Update investigations** to create and change them, and **Delete investigations** to delete them.
- An investigation is visible only to its creator until they share it. A user with **Bypass all capabilities** does not find it in :menu[Investigations], but can still open it from its link. To share it, open its menu and choose **Manage access restriction**, as for [dashboards](/opencti/use/dashboards/share/).
- Creating a relationship inside an investigation writes it to the knowledge base, so it also needs **Create / Update knowledge**.

:::only{opencti=">=7.261210"}
Without **Create / Update knowledge**, the graph of the investigation hides **Create a relationship**, **Create a nested relationship** and **Create a sighting**, and dragging from one entity to another draws no relationship. You can still add, expand and remove entities.
:::

:::only{opencti=">=7.261127"}
An investigation shared with you as **can view** opens read-only. So does any investigation when your role has neither **Create / Update investigations** nor **Create / Update dashboards**. The graph then offers no tool to add, expand, link or remove entities, and a double-click does not expand. You can still select, filter and export what it holds. The positions you drag stay in your view and are not saved.
:::

## Start an investigation

:::steps

1. Open :menu[Investigations] and click **Create Investigation**. Give it a name and, optionally, a description.
2. Click **Add an entity to this investigation** and pick the entities to start from, such as a suspicious domain name and the intrusion set it was reported with.

   :::only{opencti=">=7.261117"}
   A new investigation opens on an empty graph that says **Nothing to draw yet**. Its **Add entities** button opens the same **Add entities** panel as **Add an entity to this investigation** in the toolbar.

   ::screenshot{id=opencti-pivot-empty alt="A new investigation with nothing drawn yet: the card in the middle of the graph says to add entities and expand them, with the Read the documentation and Add entities buttons."}
   :::

   ::screenshot{id=opencti-pivot-workspace alt="An investigation graph with a domain name and an intrusion set, each with a counter of relationships not drawn yet, and the side panel showing the details of the selected entity."}

:::

You can also start from the graph of a container. Select entities, right-click one of them and choose **Start an investigation**: the investigation opens with the selected entities. The **Start an investigation** button in the page header starts one with every entity of the container instead, except its notes and tasks.

## Expand along relationships

A counter on a node says how many of its relationships are not drawn yet. The number is an estimate. No counter means there is nothing to expand.

:::steps

1. Select one or more entities, then open the expansion dialog: click **Expand the selected entities** (four-arrow icon) in the toolbar, double-click an entity, or right-click it and choose **Expand this entity**.
2. Choose the target types and relationship types to bring in, for example **Malware** through **uses** relationships, then click **Expand**. Nothing is checked when the dialog opens, and **Expand** stays disabled until you check a type: to bring in everything, click **All** under **All types of target** and under **All types of relationship**.

   ::screenshot{id=opencti-pivot-expand alt="The expansion dialog listing target entity types and relationship types with their counts, and the Expand button."}

   :::only{opencti=">=7.261119"}
   **Reset filters**, on by default, clears the filters of the graph toolbar once the expansion is done, so that no filter hides what it brought in. Turn it off to keep your filters. The **Enrichment Results** dialog of an enrichment has the same switch.
   :::

   :::only{opencti=">=7.261223"}
   The expansion dialog closes as soon as you click **Expand**, and a progress bar runs on the graph toolbar while OpenCTI fetches the relationships. **Expand the selected entities** in the toolbar stays disabled until the expansion ends.
   :::

   :::only{opencti=">=7.261229"}
   An expansion that lasts more than a second also shows a card over the graph that gives how far along the expansion is, in percent, with a progress bar. OpenCTI reads every relationship of the selected entities, page after page, and adds up to 5,000 new entities and relationships in one expansion. It saves them in the investigation before it draws them, so the graph shows what a reload gives back. A message says how the expansion ended:

   - **All neighbors have been added**.
   - **No new neighbors to add**: the graph already holds every neighbor that matches the types you chose.
   - A warning that the neighbors were added up to the limit of 5,000 elements: expand fewer entities, or choose fewer target or relationship types, to bring in the others.
   - **Adding neighbors failed**, followed by the reason when the platform gives one: nothing joins the investigation, and the graph stays as it was.

   Leaving the investigation before the expansion ends stops it.
   :::

3. Repeat on the new entities that look relevant. Click an entity to read its details in the side panel without leaving the graph.

:::

### Roll back an expansion

An expansion can bring in more than you need. Click the roll back button in the toolbar to return the graph to the state before the last expansion. The dialog **Revert to Pre-Expansion State** shows the date of that expansion.

:::warning
Rolling back also undoes every entity you added or removed since that expansion. The history lives in your browser tab and keeps the last 20 operations, so close the tab and it is gone.
:::

::::only{opencti=">=7.261109"}
## Enrich from the investigation

An enrichment connector, such as VirusTotal, adds what an outside source knows about an entity. Run it from the investigation, then choose which of its results join the graph: the rest stays in the knowledge base without cluttering your graph.

Launching an enrichment needs edit access to the investigation, **Create / Update investigations**, **Ask for knowledge enrichment** and **Create / Update knowledge**. The review buttons of a run, and **Review all**, show only when your role also has **Connectors API usage: register, ping, export push ...** or **Manage connector state**: if you do not see them, ask your administrator.

:::only{opencti=">=7.261127"}
**Add all to graph**, **Mark as reviewed**, the deletion of a run and **Refresh the knowledge using this connector** also need edit access to the investigation, **Create / Update investigations** and **Ask for knowledge enrichment**. Without them, these actions are hidden, and the **Expand** button of **Enrichment Results** stays disabled.
:::

:::steps

1. Select the entities to enrich, all of the same type, then click **Enrichment** in the toolbar, or right-click the selection and choose **Enrichment**. Only the connectors that accept that type are listed. A selection mixing types, or a type no connector accepts, shows **No connector available for the selected entities.**
2. In **Start an enrichment**, pick one or more connectors and click **Enrich**. The enrichment starts at once, as a background task. Picking a connector in the **Enrichment** entry of the right-click menu starts it the same way. A selection of more than 1,000 entities first opens **Launch a background task**: click **Launch** to confirm.
3. Follow the runs in the **Enrichment** drawer: **In progress**, then **To review** when the results are ready, then **Done**. A run goes to **To review** only when it created entities or relationships that the investigation does not hold yet. Otherwise it goes straight to **Done**, even when it updated the enriched entity. The **Enrichment** button of the toolbar shows how many enrichments are in progress or have results waiting.
4. In **To review**, choose for each run:
   - **Review results**: the **Enrichment Results** dialog lists only the data the enrichment created or updated. Pick what to bring in and click **Expand**.
   - **Add all to graph**: everything the run found joins the graph, after you confirm.
   - **Mark as reviewed**: nothing joins the graph, and the run moves to **Done**.

:::

::screenshot{id=opencti-pivot-enrichment-drawer alt="The Enrichment drawer of the investigation Velvet Harbor pivot: the Start an enrichment card offers VirusTotal for the selection, and the To review tab holds VirusTotal's run on booking-velvetharbor.example with its Review results, Add all to graph and Mark as reviewed buttons."}

:::only{opencti=">=7.261229"}
The entities a run brings in join the graph with their relationships to the enriched entities. Past 5,000 such relationships, OpenCTI adds the first 5,000 and shows the same warning about the limit as an [expansion along relationships](#expand-along-relationships).
:::

**Review all** opens the results of every run waiting for review. A run whose enrichment found nothing new says **Nothing to add to the graph**. **Refresh the knowledge using this connector**, beside a connector in the drawer, runs it again on the same entity.

In **Done**, hover the date of a run to read whether it changed the enriched entity: **Entity updated** or **No change to the entity**, in bold above the connector's messages. To go on from an enriched entity that is in the graph, click **Expand with knowledge** beside its name: the drawer closes and the expansion dialog opens on that entity.

::screenshot{id=opencti-pivot-enrichment-done alt="The Done tab of the Enrichment drawer of the investigation Velvet Harbor pivot: VirusTotal's completed run on booking-velvetharbor.example, with the Expand with knowledge button beside the domain's name."}

:::example[Enrich the look-alike booking domain with VirusTotal]
Your investigation `Velvet Harbor pivot` holds the domain `booking-velvetharbor.example` and the intrusion set **Velvet Harbor**. Before you search the proxy logs, you want what VirusTotal knows of the domain, without opening every result one by one.

1. Click the domain in the graph, then **Enrichment** in the toolbar. In **Start an enrichment**, pick **VirusTotal**, the only connector that accepts a domain here, click **Enrich**.
2. Once the run is in **To review**, the toolbar button says **1 enrichment has results waiting**. Click **Add all to graph** beside VirusTotal's run, then **Add**.

The graph gains a second address the domain resolves to, `203.0.113.82`, beside `203.0.113.10`. It also gains the domain's indicator, now scored from Google Threat Intelligence's verdict, and the malware Harbor Stealer, the campaign Operation Night Desk and a report that VirusTotal ties to the domain. VirusTotal's two notes on the domain, its external references and VirusTotal itself, their author, join too. The run moves to **Done**, and the new address goes into your log search with the old one.
:::

::screenshot{id=opencti-pivot-enrichment-added alt="The graph of the investigation Velvet Harbor pivot after Add all to graph, in its hierarchical layout: booking-velvetharbor.example now links to 203.0.113.82 and 203.0.113.10, Harbor Stealer, Velvet Harbor and Operation Night Desk, under the domain's indicator, VirusTotal's report and notes, and VirusTotal's external references."}
::::

::::only{opencti=">=7.261119"}
## See the techniques on the ATT&CK matrix

Once the graph holds attack patterns, the **Matrix view** shows them on the MITRE ATT&CK matrix, and its heat map shows which techniques the entities you investigate use, or are linked to, most. Use it to tell your detection team which techniques to hunt for first.

The **Graph view** and **Matrix view** buttons sit in the page header, left of **Update**.

The matrix toolbar, docked under the matrix like the graph toolbar under the graph, holds every control of the matrix. When the row is too narrow, the filters, the security posture and the image export move to its **More actions** menu.

:::steps

1. Click **Matrix view**. The matrix opens on the `mitre-attack` kill chain when it is installed; use the **Kill chain :** list to pick another. The techniques of the investigation are highlighted, labeled with their ATT&CK ID, such as `T1059.001 - PowerShell`.
2. Click **Display only used techniques** (eye icon) to hide the techniques that are not in the investigation. **Expand all**, beside it, opens the sub-techniques of every technique.
3. Click the **Displays heat map of attack pattern use** toggle (fire icon). Each technique is colored by the number of entities of the investigation that use it, from yellow to red, under the legend **Technique usage (low → high)**. A technique whose sub-techniques are used, but not itself, gets a colored border only.
4. Hover a technique to read its **Linked entities**, the entities of the investigation that count for it.
5. To see what your defenses should catch, pick your security platforms in **Compare with my security posture**, as on a threat's matrix (see [Match threats with your security platforms](/opencti/use/explore/entities/#match-threats-with-your-security-platforms)).

:::

::screenshot{id=opencti-pivot-matrix alt="The Matrix view of the investigation Velvet Harbor techniques, with only used techniques shown and the heat map on: PowerShell and Web Protocols in red, used by two entities each, the other techniques in yellow, and the Matrix toolbar under the matrix with the legend Technique usage from 1 to 2."}

An entity counts for a technique when the investigation also holds the relationship between them: a **uses** relationship in either direction, an indicator that **indicates** the technique, or a container that contains it. Each entity counts once, and the colors scale to the most used technique of the selected kill chain. The heat map stays off until at least one technique has such an entity. With the heat map on, a technique of the investigation that no entity counts for is not highlighted.

An attack pattern that has no phase in the selected kill chain is not drawn. A count at the left of the matrix toolbar, such as `1 attack pattern not shown`, says how many; hover it for their names under **Outside the selected kill chain (1)**. With no attack pattern in the investigation, the matrix says **Add attack patterns to the graph view to visualise them here**: expand a threat or a malware with **Attack pattern** as target type, then come back.

### Choose what counts in the heat map

The filters of the matrix toolbar choose which links between a technique and an entity count in the heat map and in **Linked entities**. They are the matrix's own: the filters of the graph toolbar never apply to the matrix, and the matrix filters never change the graph.

A technique of the investigation that the filters leave linked to no entity, or to fewer entities than the minimum of **Filter by frequency**, is drawn as if the investigation did not hold it. It loses its highlight, **Display only used techniques** hides it, and the count at the left of the matrix toolbar includes it: hover the count to read how many the filters hide. A technique that the investigation holds without any link to an entity never counts as hidden.

| Filter | What it keeps |
| --- | --- |
| **Filter by type** | Under **Entities**, the types of the linked entities, such as **Intrusion Set** or **Malware**. Under **Relationships**, the kinds of link: **uses**, **indicates** and **contains** |
| **Filter by linked entity** | The links to the entities you pick, such as one intrusion set and its malware, in a list grouped by entity type. With none picked, every entity counts |
| **Filter by frequency** | The techniques linked to at least the **Minimum frequency** you set with its slider or its number field, counted after the other filters. The slider goes up to the highest count the other filters leave in the kill chain shown |
| **Time range** | The relationships dated within the range you set on the slider it opens under the toolbar |
| **Filter by marking** | The links whose relationship and entity carry none of the markings you clear. A link through a container reads the container's markings only. **None** stands for the data without marking |
| **Filter by author** | The links whose relationship and entity come from the authors you keep. A link through a container reads the container's author only. **None** stands for the data without author |

A badge on a filter counts what it leaves out; on **Filter by linked entity**, it counts the entities you picked. **Clear all filters** removes them all. When the filters leave no technique linked to an entity in the kill chain shown, the heat map turns off and its button says **No attack pattern is left linked to an entity with these filters**.

When no technique is linked to more than one entity, **Filter by frequency** is disabled and says **No technique is linked to more than one entity**. A minimum higher than the highest count the other filters leave applies as that count, and applies in full again once you clear them.

::screenshot{id=opencti-pivot-matrix-frequency alt="The Filter by frequency panel of the Matrix toolbar of the investigation Velvet Harbor techniques, with the Minimum frequency at 2: only PowerShell and Web Protocols stay highlighted on the heat map, and the toolbar says 5 attack patterns not shown."}

OpenCTI keeps the filters of each investigation in your browser: they are still set when you come back to the investigation, after a reload or from another one. The kill chain, **Display only used techniques**, **Expand all**, the heat map and the security platforms last while you switch between **Graph view** and **Matrix view**, until you leave the investigation.

### Export the matrix

In **Matrix view**, **Export to image** in the matrix toolbar saves the matrix as an image, in a theme with or without background, with the heat map legend when the heat map is on. **Export to PDF** in the page header saves it as a PDF. Both files are named after the investigation followed by `Matrix view`, and both require **Can use web interface export functions (PDF, PNG, etc.)**.

:::example[Tell the SOC which Velvet Harbor techniques to hunt first]
Your investigation `Velvet Harbor techniques` holds the intrusion set **Velvet Harbor**, its malware Velvet Loader and Harbor Stealer, and the seven techniques they use. Before the weekly SOC briefing, you want the techniques that come back most.

1. Open the investigation and click **Matrix view**. The `mitre-attack` kill chain shows, with the seven techniques highlighted.
2. Click **Display only used techniques**, then **Displays heat map of attack pattern use**. The legend goes from 1 to 2.
3. Hover `T1059.001 - PowerShell`: **Linked entities (2)** lists Velvet Harbor and Velvet Loader. `T1071.001 - Web Protocols` is used by Velvet Harbor and Harbor Stealer.
4. To check what the malware add to the intrusion set, open **Filter by type** and clear **Intrusion Set**. The legend now goes from 1 to 1, **Linked entities** of PowerShell lists Velvet Loader only, and the techniques only Velvet Harbor uses are hidden: the toolbar says `5 attack patterns not shown`. Click **Clear all filters**.
5. Click **Export to image** in the matrix toolbar, then **Dark (with background)**.
6. To list the techniques that come back, open **Filter by frequency** and set **Minimum frequency** to `2`. Only PowerShell and Web Protocols stay highlighted, and hovering `5 attack patterns not shown` in the toolbar reads **Hidden by filters (5)**.

The image `Velvet Harbor techniques - Matrix view` goes into the briefing, with the two techniques left highlighted at the top of the hunt list: PowerShell and web traffic to the command and control servers come first, ahead of the phishing techniques only Velvet Harbor uses.
:::

::screenshot{id=opencti-pivot-matrix-filters alt="The Filter by type menu of the Matrix toolbar of the investigation Velvet Harbor techniques, listing the Intrusion Set and Malware entity types and the uses relationship type, all checked, over the matrix and its heat map."}
::::

## Capitalize on the investigation

When the graph tells a story worth keeping, keep it:

- **Add it to a container.** Open the investigation menu, choose **Add to a container**, then pick an existing container or create one: a report, a grouping, an incident response, a request for information or a request for takedown. Every entity and relationship of the investigation goes into the container, except its notes and tasks, and OpenCTI opens the container's knowledge graph.
- **Export it.** The page header exports a PDF of the visible area, or a STIX 2.1 bundle in which all objects of the investigation are wrapped in a report. The graph toolbar exports a high-resolution image.

:::only{opencti=">=7.261030"}
You can also **duplicate it** to try another line of inquiry without losing this one: in its menu, choose **Duplicate**, enter a **New name** in **Duplicate the investigation**, and click **Duplicate**.
:::

:::example[Pivot from a look-alike booking domain]
A member hotel's proxy reports visits to `booking-velvetharbor.example`. Before you search the logs, you want every address and malware family tied to that domain, so that one search covers them all.

1. In :menu[Investigations], click **Create Investigation** and name it `Velvet Harbor pivot`, with the description `Pivot from the look-alike booking domain.`
2. Click **Add an entity to this investigation** and add the domain `booking-velvetharbor.example` and the intrusion set **Velvet Harbor**.
3. Double-click the domain. In the expansion dialog, choose **IPv4 address** as target type and click **Expand**: `203.0.113.10` appears through a **resolves to** relationship.
4. Double-click Velvet Harbor, choose **Malware** and **Infrastructure** as target types and **uses** as relationship type, then click **Expand**. Velvet Loader, Harbor Stealer, HarborGate backdoor and the infrastructure Velvet Harbor C2 appear.
5. Open the investigation menu, choose **Add to a container**, and pick the incident response `Sighting of booking-velvetharbor.example`.

The case now holds the domain, the address it resolves to, the intrusion set and its malware, so you search the proxy and EDR logs for `203.0.113.10` and the three malware families at once.
:::

::screenshot{id=opencti-pivot-add-to-container alt="The Add to container dialog of an investigation, with a container type selector and the choice between an existing container and a new one."}

## What's next

- [Work with graphs](/opencti/use/analyze/graphs/), for layouts, filters, selection and shortcuts.
- [Handle incidents and requests in cases](/opencti/use/analyze/cases/), to act on what the investigation found.
- [Containers](/opencti/concepts/containers/), to choose between a report, a grouping and a case.
