---
title: Give agents your documents with knowledge bases
description: Create a knowledge base, fill it with files or keep it in sync with a source, check what agents will find, lock it as ground truth, and bind it to agents.
doc_type: how-to
products: [xtm-one]
personas: [ai-builder, cti-analyst]
owner: docs-xtm-one
last_reviewed: 2026-12-28
edition: ee
ee_adds: "Your agents quote your own policies and procedures instead of guessing what an organization like yours does."
migrated_from:
  - xtm-one:/usage/resources/knowledge-bases/
---

A knowledge base is a collection of your documents that XTM One splits into passages and indexes, so the AI agents bound to it search it while they answer. An agent with your incident response policy quotes the policy instead of guessing what a hotel chain usually does. This page creates a knowledge base, fills it, checks what a search finds, and binds it to an agent. How knowledge bases fit with the other blocks is in [What agents are made of](/xtm-one/concepts/agents/).

::diagram{id=xtm-one-build-knowledge-bases-retrieval}

## Before you start

- Knowledge bases are an AI area: AI is switched on and the platform runs the Enterprise Edition.
- Creating or importing a knowledge base takes the **Create knowledge bases** capability, which the roles of your groups give: see [How access works in XTM One](/xtm-one/concepts/access/). Until an administrator narrows the roles, everyone holds it. Only an administrator can create a **Company-managed knowledge base**, open to every user and editable by administrators only.
- Search the list first: a collection that already exists can be shared with you instead of copied.

## Create it and add documents

:::steps
1. Open :menu[Agent Studio > Knowledge] and click **New Knowledge Base**.
2. Fill **Name**, **Tags** and **Description (optional)**. Agents and colleagues pick the knowledge base by its name and description, so say what it holds.
3. As an administrator, turn on **Company-managed knowledge base** when every user's agents should reach it.
4. Click **Create Knowledge Base**. Its page opens.
5. Open **Documents** and click **Upload Files**, then drop the files or click to browse. PDF, Word, Excel, Markdown, JSON, CSV and code files are accepted. To add a text you have at hand, click **Paste Text**, fill the filename and the content, and click **Add Document**.
6. Wait until the documents are indexed: **Overview** shows how many are ready and how many are still processing. When documents failed or are stuck, **Reprocess (n)** on **Documents** sends them all again.
:::

::screenshot{id=xtm-one-build-knowledge-bases-documents alt="The knowledge base Grand Meridian security policies open on its Documents tab, with Upload Files and Paste Text, and Export, Test Search and Re-embed at the top."}

To follow the documents of every knowledge base you can see at once, click **View Documents** on the list of knowledge bases. Each row gives the document, its knowledge base, its status and when it was added, and opens the documents of its knowledge base. The time is shown in the time zone of your profile, else your browser's; hover it to read the UTC time. Search by file or knowledge base name, filter with **Status**, and sort by any of these columns: the total then says how many of all your documents match. A document added while AI is switched off or not licensed, such as after a trial ends, reads **Waiting for AI**: it is sent to no model, no notice on the list of knowledge bases counts it as being re-indexed, and it goes back in the queue by itself once AI is usable again. Hover an **Error** badge to read why the document failed, and click **Retry embedding** to send it again. A document that failed on its content, with no text that can ever be embedded, offers a bin icon instead, since a retry would fail the same way: confirm with **Delete** to clear the error. **View Docs** on a warning under the list of knowledge bases opens this view on the knowledge bases concerned. The warning counts such documents apart, and asks you to delete them rather than re-embed them.

XTM One keeps each document's full text, not only its passages: downloading it returns that text (for a PDF, Word or Excel file, the extracted text, not the original file), and an agent that needs the full text reads it. Keep very large documents out of a knowledge base agents should read whole. Above about 200,000 characters, a document is never loaded whole into an agent's context: the agent is steered to search it for passages instead. Splitting it into meaningful documents works better.

From a Word document, XTM One indexes the body with its tables, headers and footers, and the text of its content controls, text boxes and fields. The pictures it holds are not read.

Only the text layer of a PDF is indexed by default: what a diagram, a chart, a screenshot or a scanned page shows is never found by a search. To index it too, open **Configuration**, click **Edit**, turn on **Describe PDF figures**, and click **Save changes** before you upload the PDFs: the switch applies to PDFs uploaded from then on, so a PDF already there is described only if you upload it again. The model XTM One uses for the person who added the PDF, else for the knowledge base's owner, reads each page that carries a figure or has no text layer as an image, and its description is indexed next to the page's text. Each such page costs one model call, up to 30 pages per document. On **Documents**, the PDF shows **Figures pending** until its pages are read, then how many pages had their figures described. **Figures partly described** and **Figures not described** say why when you hover them, for example when no model was available to read the pages.

## Keep it in sync with a source

On **Import Sources**, click **Configure Source**, pick the source type, fill its fields, choose the **Sync Schedule** (**Manual only**, **Every 6 hours**, **Every 12 hours**, **Daily** or **Weekly**), and click **Add Source**. **Sync now** starts a sync at once, and each source shows when it last synced and how many documents it brought.

Scheduled syncs run at most two at a time on the whole platform, the source overdue the longest first. When many sources fall due together, the others wait for a sync to end, so a source may sync some minutes after its schedule. **Sync now** does not wait for that limit, but a sync it starts takes one of the two places while it runs.

| Source | What it imports | Needs |
| --- | --- | --- |
| **Website** | The pages of a public site, from a **Starting URL**, within **Max pages** and **Max depth**. | Nothing |
| **GitHub Repository (Public)** | Code and documentation of a public repository, a branch, a subfolder. | Nothing |
| **GitHub Repository** | The same, from a private repository. | A connected GitHub integration |
| **Notion** | A page, a database, or the result of a search, with sub-pages if you want. | A connected Notion integration |
| **OneDrive / SharePoint**, **Google Drive** | The files of a folder. | A connected Microsoft or Google integration |
| **Drata Policies** | Your compliance policies, in the **Policy statuses** you list (`ACTIVE` when you list none). | A connected Drata integration |

A **Website** source reaches internal sites too, unless the deployment sets `USER_URLS_PUBLIC_ONLY` to `true`. It then reaches public addresses only, a redirect included, and a source on a private network no longer syncs: the pages already synced stay. A cloud metadata address is refused whatever the setting. See [Restrict URLs, flows and password resets in XTM One](/deploy/operate/harden/#restrict-urls-flows-and-password-resets-in-xtm-one).

A document the source still holds but a sync could not read this time stays in the knowledge base: only the documents the source no longer holds are removed. A **Website** source is stricter: a page that answers an error such as 404, 401 or 403, or that the crawl did not reach, is removed too. Only a page that timed out, was rate-limited or met a server error stays, and nothing is removed when the crawl read no page at all.

A source that needs an integration stays visible but disabled until one is connected. You can only choose your own integration or a company-managed one you can see; an administrator can choose any. The source then syncs with it on every run, whoever starts it. When a sync fails, the people who can manage the knowledge base see the full error, which may name internal hosts; everyone else sees a short description.

A Word file synced from OneDrive, SharePoint or Google Drive is checked after its text is read. When far less text came out than the file holds, or almost none from a large file such as a scan, its document is flagged. Agents that list or read it are warned that its text may be incomplete and that they should open the original file.

A source that keeps failing is quarantined: XTM One stops syncing it after 10 consecutive errors, 5 consecutive hangs, or 5 consecutive syncs that no longer find the folder or page it reads. The owner of the knowledge base gets a notification that names it, and so does every administrator when the knowledge base is company-managed. **Activity** records the event as **Sync quarantined**. Fix the source's settings, then click **Force Re-sync**.

:::xtm-one[Rescope a drive source from the chat]
The General Assistant reads a knowledge base's sources: what each one reads, its schedule, its last sync and its error. It also changes what a **OneDrive / SharePoint** source reads: several folders, folders or files left out, subfolders or not. Name what to leave out as a folder or file name at any depth, a path from the top of the drive, or a pattern with `*`: "leave out every `XX. Archives` folder". The documents the new scope leaves out are removed at the next sync.

It starts that sync for one source or for all the enabled ones, or a full re-sync that deletes the source's documents first, like **Force Re-sync**. It acts as you, with the rights **Import Sources** gives you. Once it has set a source's folders, change them from the chat: **Folder path** no longer applies, and the source shows only its first folder.
:::

## Check what agents will find

Click **Test Search** in the page header, type a question the way an agent's user would ask it, and click **Search**. The results are the passages a bound agent receives, sorted by relevance with their match percentage. If the passage you expect is missing, check **Documents** before blaming the agent: the file may be absent, failed, or an old version. **Test Search** stays disabled until the knowledge base has indexed content.

<!-- shot: xtm-one-build-knowledge-bases-test-search -->

## Lock it as ground truth

On **Configuration**, click **Edit**, turn on **Read-only content**, and click **Save changes**. Do it when the collection is the authoritative version of something, such as a policy other work is checked against. It stays fully searchable, but no agent can write to it, whatever its configuration grants, its documents cannot be added, changed or deleted, and the knowledge base cannot be deleted until you turn the switch off. Its import sources keep refreshing it, and **Re-embed** still works: disable the sources too to freeze it completely. The lock lives on the knowledge base, so it holds whatever an agent is given later.

**Index HTML as rendered text** (off by default) indexes HTML documents as the text a reader sees instead of their markup. Turn it on for exported pages whose markup outweighs their text, then click **Re-embed** to apply it to the documents already there.

## Bind it to an agent

In the agent wizard, pick it in **Knowledge bases to search**. On an existing agent, open **Configuration** > **Knowledge**, click **Edit** in **Knowledge Bases**, pick it, and **Save**. Each bound knowledge base reads **Read-only (search only)**: turn on its switch to let the agent store documents in it too. Tell the agent in its persona when to search it. See [Create an agent](/xtm-one/build/agents/).

A company-managed agent accepts only company-managed knowledge bases. Sharing a knowledge base with people and groups, at **Read only** or **Can configure**, works as for every resource: see [Share agents and resources](/xtm-one/build/sharing/).

Sharing an agent also lends it your knowledge bases: it searches and reads them for everyone it serves, and adds to those it may write to. The confirmation shown before you share the agent lists them.

:::xtm-one[Share a knowledge base from the chat]
The General Assistant shares a knowledge base for you: "share Grand Meridian security policies with the SOC group, read-only". It gives people and groups **Read only** or **Can configure**, adds or removes some without touching the others, and names only people who already have an account. Afterwards it says who owns the knowledge base and who it is shared with. A company-managed knowledge base open to every user is not shared with individual people, since everyone can already use it.

For an administrator, it also gives a knowledge base to another person, and the former owner can keep **Can configure** on it. The change is logged as a **Transfer ownership** entry of the [audit log](/xtm-one/administer/audit-logs/). The assistant acts as you, with the rights the **Configuration** tab gives you.
:::

:::example[The security policies the Velvet Harbor watcher quotes]
Sophie Laurent creates the knowledge base the **Velvet Harbor watcher** and the **Crisis briefer** agents search:

| Field | Value |
| --- | --- |
| **Name** | `Grand Meridian security policies` |
| **Tags** | `policy`, `incident-response` |
| **Description (optional)** | `Grand Meridian Hotels' incident response policy and crisis communication playbook: escalation rules, roles, who speaks to guests and press.` |
| **Documents** | `Incident response policy.pdf`, `Crisis communication playbook.pdf`, uploaded with **Upload Files** |
| **Read-only content** | On: the policies change only through Hélène Marchetti, the CISO |
| Sharing | **CTI team**, **SOC** and **Crisis cell**, **Read only** |

In **Test Search**, she asks `When must a guest data breach be escalated to the crisis cell?`: the first passage is the escalation section of the incident response policy. She binds the knowledge base to **Velvet Harbor watcher**, which now quotes that section when a new Velvet Harbor report names a Grand Meridian hotel.
:::

:::xtm-one[Agents can file what they learn]
An agent with write access to a knowledge base stores documents in it and revises them, for example a running list of the indicators seen in Velvet Harbor reports. A revised document is re-indexed and shows **pending** for a moment, and **Activity** records the revision as an agent's update, without naming the agent. A document an agent stores may not show there.

Content with no text to index, under 10 characters once the spaces around it are trimmed, is refused: nothing is stored, and a revision keeps the previous version. The agent can also delete a document, with its passages, such as a placeholder or a document that can never be indexed. **Activity** records it as **Document deleted**. A knowledge base with **Read-only content** on refuses all three.
:::

## Read the page

| Tab | What it is for |
| --- | --- |
| **Overview** | How much is indexed and searched, the recent documents, the agents bound to it, and for an administrator the vector dimensions stored. Start here. |
| **Documents** | The files themselves: add, download, delete, reprocess, and whether the figures of a PDF were described. |
| **Import Sources** | The sources kept in sync, their schedule and last status. Not shown for a system-managed knowledge base. |
| **Configuration** | Name, description, tags, the read-only and indexing switches, sharing, owner. |
| **Activity** | The sync, document and embedding events, with their source and how many documents they concerned; a document an agent stores may leave none. Check it when answers change. |

**Activity** shows one event per row: **When**, **Event**, **Details**, **Source** and **Documents**. Search it, filter it by **Event type** (**Syncs**, **Documents**, **Embeddings**, several at once), sort it by time, and export it. When a search or a filter narrows the list, its total says how many of all the events it keeps.

The badges explain missing actions: **System managed** means the platform fills it, from an assignment's runs; **Content locked** (**Locked** on the list) means **Read-only content** is on; **Company-managed** with **Read-only** means you may read it but not administer it.

A workset keeps its items in a knowledge base of its own, which no list shows, not even to administrators. An old link or an activity entry that leads to one opens **Internal storage of a workset**, which names the workset. Click **View the workset** to find it on the **Worksets** tab of :menu[Work > Operations], described in [Find a run](/xtm-one/use/work-history/#find-a-run). You get this screen only for a workset you can read: yours, a company-managed one, or any as an administrator. Otherwise the knowledge base is not found.

## What's next

- [Create an agent](/xtm-one/build/agents/) that searches it.
- [Share agents and resources](/xtm-one/build/sharing/).
