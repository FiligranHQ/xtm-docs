---
title: Teach agents a procedure with skills
description: Package a method as a skill, attach it to agents that load it when a task calls for it, keep it up to date, add your organization's notes to a built-in one, and duplicate one to adapt it.
doc_type: how-to
products: [xtm-one]
personas: [ai-builder]
owner: docs-xtm-one
last_reviewed: 2026-12-28
edition: ee
ee_adds: "Your agents follow your own written procedure for each kind of task, and load it only when a task calls for it."
migrated_from:
  - xtm-one:/usage/resources/skills/
---

A skill is a written procedure an agent follows for one kind of task: writing a detection rule, building a STIX bundle, drafting in a house style. You write it once as a Markdown file (a `SKILL.md`, in the open [Agent Skills](https://agentskills.io) format), attach it to the agents that need it, and each agent loads its full text only when a task calls for it. Ten attached skills cost an agent ten short catalog entries, not ten full procedures. This page adds a skill, attaches it, keeps it current, adds your organization's notes to a built-in one and adapts a copy of one; how skills sit beside prompts, knowledge bases and tools is in [What agents are made of](/xtm-one/concepts/agents/).

::diagram{id=xtm-one-build-skills-loading}

## How an agent uses a skill

An agent does not carry the text of every skill attached to it. Its prompt holds a catalog: for each skill, the name, the description, the compatibility note and the names of the first three files the skill bundles (the others are counted). When a task matches an entry, the agent loads the skill and its full instructions arrive at that point in the conversation; it can then read the bundled files it needs.

This is why the description matters most: it is all the agent sees until it decides to load the skill. Say when to use the skill, not only what it contains. Every load is a tool call in the run's trace, so the trace tells you which skill shaped an answer, and no load means the description did not match the task.

A platform engineer can cap how much one load returns and how many skills one run may load: see [Skill loading](/reference/xtm-one/configuration/#skill-loading) in the configuration reference.

## Before you start

- Skills are an AI area: the platform runs the Enterprise Edition and AI is switched on. Without the Enterprise Edition, **Add Skill** opens the Enterprise Edition notice; with AI switched off, it is disabled.
- Any user can create a private skill. Only an administrator can make it **Company-managed skill** (shared with all users, editable by administrators only), and only an administrator writes the **Organization notes** of a built-in skill.
- Sharing a skill with a group or with people takes the **Share with groups and people** capability, from a role of one of your groups; see [How access works in XTM One](/xtm-one/concepts/access/).

## Add a skill

:::steps
1. Open :menu[Agent Studio > Skills] and click **Add Skill**. The **Create Skill** page opens.
2. Choose the **Source Type**:
   - **From URL**: paste the **Skill URL** of a `SKILL.md` file. XTM One fetches it again while the skill is enabled (see [Keep a skill up to date](#keep-a-skill-up-to-date)). Editing its content in **Instructions** detaches the skill from the URL: it is no longer fetched. For a file in a private GitHub repository, pick a connected GitHub integration under **Private repository access (optional)**, and optionally a **Tracked branch (optional)**: empty follows the default branch, a branch name follows that branch, a commit SHA pins one version.
   - **Paste Content**: paste the instructions in **Skill Content (markdown)**.
   - **Upload File**: a `.md` or `.txt` file.

   A YAML frontmatter with `name`, `description` and `compatibility` gives the skill its name, description and compatibility; without a `name`, a skill from a URL or a file is named after the file. With **Paste Content**, **Name (optional)**, **Description (optional)** and **Compatibility (optional)** take precedence over the frontmatter when you fill them.
3. Add **Tags**, and, as an administrator, turn on **Company-managed skill** to offer it to everyone. An uploaded file always makes a private skill without tags: set them on the skill's page afterwards.
4. Click **Fetch & Create**, **Create Skill** or **Select & Upload**, depending on the source. The skill's page opens.
:::

::screenshot{id=xtm-one-build-skills-catalog alt="The Instructions tab of the skill write-a-sigma-rule: its frontmatter with the name and the description agents choose it by, above the four steps of the procedure, with Edit to change the SKILL.md content."}

A **Skill URL** must lead to a public address. XTM One refuses one whose host resolves to a private, loopback or link-local address, with "Skill URL must not point to private or internal addresses." A redirect from it may still reach a site of your network, unless the deployment sets `USER_URLS_PUBLIC_ONLY` to `true`: every connection, each redirect included, then reaches public addresses only. A cloud metadata address is refused whatever the setting, a redirect included, with "This URL is not allowed: the platform does not connect to that address." An automatic refresh refused this way keeps the skill's last content and tries again an hour later. See [Restrict URLs, flows and password resets in XTM One](/deploy/operate/harden/#restrict-urls-flows-and-password-resets-in-xtm-one).

To bring several skills at once, **Import Package** on the list takes a `.zip`. XTM One reads it first and shows the skills it found, the files it ignored and why, and a switch per skill. For a skill whose name you already have, choose **Skip** (the default), **Replace** or **Import as new**. **Replace** keeps your skill's history in **Versioning** and adds the imported content as one new version; a skill the import creates starts with the history the package carries, which a package from **Export** includes. Each skill is imported on its own, so one that fails does not undo the others. **Import Package** also takes a single `SKILL.md` (or another `.md`, `.markdown` or `.txt` file): it is imported at once, without this review, and refused when a skill of that name is already visible to you, yours, shared with you or company-managed (any skill, for an administrator).

## What a package brings with it

A skill package is a folder: its `SKILL.md`, and the folders the Agent Skills format defines. Two of them become platform objects when you import it:

- **`scripts/`**: each `.py`, `.js`, `.mjs` or `.cjs` script becomes a custom tool named after the skill and the file, so the agent can run it. A Python project (an `__init__.py` among several `.py` files) becomes a single tool. They run only where custom tools are enabled: see [Write custom tools](/xtm-one/build/tools/).
- **`references/`**: each text file becomes a document of a knowledge base named `<skill name>-references`. The documents are searchable once the platform has indexed them.

These resources belong to the skill, not to the agent. Attaching the skill attaches them, marked **Via skill** in the agent's **Custom Tools** and **Knowledge Bases** cards; detaching or deleting the skill removes them. A packaged tool or knowledge base takes the skill's sharing when the import creates it, and a newly imported skill is private; sharing the skill afterwards does not change them. The skill's **Resources** tab lists the tools it created.

## Attach it to an agent

On the agent's page, open **Configuration**, then the **Knowledge** section. In the **Skills** card, click **Edit**, select the skill and **Save**. To create a skill from a URL and attach it in one go, click **Add new skill by URL**, paste the URL, click **Create & Attach**, then **Save**. The creation wizard offers the same choice under **Skills** in its advanced options: see [Create an agent](/xtm-one/build/agents/).

The card offers the enabled skills you see on the Skills page, and only the company-managed ones on a company-managed agent. The built-in skills of Platform Health's own agents (its Memory Steward, Quality Analyst, Experimenter and Flow Lab) appear in neither: they stay attached to those agents only.

The pin next to an attached skill, **Always load this skill**, puts its full instructions in the system prompt on every turn instead of the catalog. Keep it for the one skill that defines how the agent works; pinning every skill rebuilds the oversized prompt the catalog avoids.

## Keep a skill up to date

A skill's page has five tabs:

| Tab | What it is for |
| --- | --- |
| **Catalog** | Name, description, compatibility, tags, the URL and its credential, the **License**, and two switches. **Enabled** off: the skill is no longer given to any agent, at once, even in a running conversation. **Hide from chat**: stored with the skill, it changes nothing in this version; the skill is given to its agents in chats as elsewhere. |
| **Instructions** | The `SKILL.md`, rendered, and **Edit** to change it. A built-in skill has no **Edit**: its **Organization notes** card, above the instructions, holds what your organization adds (see [Add organization notes to a built-in skill](#add-organization-notes-to-a-built-in-skill)). |
| **Resources** | The custom tools the package created. |
| **Versioning** | Every version of the skill, numbered. A version is written each time the content, the description or the compatibility changes, whoever changes it: an edit, a refresh from the URL, a package import, or an agent such as the General Assistant. Select two and click **Compare** to see what changed, **Side by side** or **Unified**, **Rollback** to an earlier one (the current content is kept as a version), or, as an administrator, **Lock version** to protect a version from deletion. |
| **Activity** | The runs of the agents the skill is attached to, in a table (**Run**, **Status**, **Type**, **Agent**, **Started**, **Duration**), newest first. Filter them by status on the toolbar (**Running**, **Awaiting input**, **Completed**, **Failed**, **Cancelled**) or search them; click a row to open the run. |

An enabled skill made from a URL is fetched again when its copy is more than a day old (the check runs every hour). After three permanent failures in a row (the page is missing or refused, a credential problem aside), it is no longer fetched until you change the URL, turn **Enabled** off and on, or a **Refresh** succeeds. Editing the skill in **Instructions** detaches it from its URL. **Refresh** in the header fetches it now, for example right after a change is merged. When the GitHub credential of a private repository stops working, the skill shows **Credential rejected**: agents keep using the last content fetched, and the next refresh after you re-authorize the integration in :menu[Tools & Integrations > Integrations] clears the badge.

**Export** downloads the skill as a package, to move it to another platform; when its `SKILL.md` frontmatter does not allow a package, it offers **Export as JSON** instead. Sharing a skill with a group or with people is described in [Share agents and resources](/xtm-one/build/sharing/).

:::example[Teach the SOC agent the team's Sigma conventions]
The SOC of Grand Meridian Hotels writes detection rules for what the CTI team learns about Velvet Harbor. Sophie Laurent, the AI engineer, pastes the team's method as a skill:

| Field | Value |
| --- | --- |
| **Source Type** | **Paste Content** |
| **Name (optional)** | `Write a Sigma rule` |
| **Description (optional)** | `Use when asked to turn a technique, an indicator or an incident into a detection rule. Writes a Sigma rule with the Grand Meridian conventions: log sources, naming, tags, level and false positives.` |
| **Compatibility (optional)** | `xtm-one` |
| **Skill Content (markdown)** | The method: one rule per technique, `title` starting with `GM -`, the MITRE ATT&CK tag of the technique, the Windows process creation log source for workstations of the front desks, a `falsepositives` section, `level: high` only for a confirmed Velvet Harbor behavior |
| **Tags** | `soc`, `detection` |

She attaches it to **Night shift triage**, unpinned. When Paul Garnier asks at 02:00 for a rule detecting the PowerShell loader Velvet Harbor ran on 9 January 2026, the trace shows the agent loading **Write a Sigma rule**, and the rule follows the team's conventions.
:::

## Add organization notes to a built-in skill

The skills XTM One ships, such as **Domain Investigation** or **IP Investigation**, are built-in: each release rewrites their instructions, so nobody edits them, administrators included. An administrator adds the organization's notes instead, as on a built-in agent (see [The agent's page](/xtm-one/build/agents/#the-agent-s-page)): conventions every agent reads right after the product's instructions when it loads the skill, under the heading `Organization notes (set by this organization's administrators)`. They add to the instructions, never replace them, and each release keeps them.

:::steps
1. Open :menu[Agent Studio > Skills] and open the built-in skill.
2. Open the **Instructions** tab. The **Organization notes** card sits above the product's instructions.
3. Write your conventions in the card, up to 4,000 characters: what to leave alone, who owns what, how to name things.
4. Click **Save**. **Organization notes saved** confirms it, and every agent that loads the skill from then on reads them.
:::

::screenshot{id=xtm-one-build-skills-organization-notes alt="The Instructions tab of the built-in skill Domain Investigation, marked Company-managed and Read-only: above the product's instructions, the Organization notes card holds Grand Meridian's three conventions, its own domains never reported, lookalikes sent to the CTI team, TLP:AMBER at most."}

Everyone else sees the notes on the same card, read-only, or **No organization notes yet.** To remove them, empty the card and click **Save**. The notes are not part of the skill's content: saving them writes no version in **Versioning**. Each save is recorded in :menu[Administration > Audit logs]. An administrator can also ask the General Assistant to write them, or to turn the skill's **Enabled** or **Hide from chat** switch off or on, which the **Catalog** tab of a built-in skill does not offer; it refuses any other change to a built-in skill.

The built-in skill **CTEM Proof Know-How** (`ctem-proof-know-how`) is where the CTEM loop's agents learn how to prove a case: the usual routes to measure a control by asset type, how to make a port scan readable, and what OpenCRQ books from OpenAEV. It is attached to the **Loop Orchestrator**, the **Vuln Orchestrator**, the **OpenAEV Scenario Creator** and the **CTEM Validation Analyst**, which load it when they choose a measurement or an exposure check. Its routes are options, not an order: the agent chooses from the asset, the integrations connected and your organization's recorded decisions. Organization notes on this skill are a place to write your own routes, such as the scanner that measures a group of servers, which these agents then read with the routes.

:::example[Tell the investigation skill which domains are Grand Meridian's]
Camille Roux's agent, made from the **Intrusion Analyst** template, loads the built-in skill **Domain Investigation** whenever she asks about a domain. Its instructions tell the agent to set aside the organization's own infrastructure, without knowing which domains are Grand Meridian's. Hélène Marchetti, CISO and XTM One administrator, opens the skill's **Instructions** tab and writes in **Organization notes**:

```text
- Our own domains are never indicators: grand-meridian.example and its subdomains. Say so and stop.
- A lookalike of a Grand Meridian domain (a swapped letter, an added word such as booking or vpn) goes to the CTI team at once, with its registration date.
- Keep the summary at TLP:AMBER at most, and never paste a guest's name or a booking number.
```

She clicks **Save**. When Camille asks about `booking.grand-meridian.example`, the agent answers that it is a Grand Meridian domain instead of investigating it. The next release rewrites the instructions of **Domain Investigation** and keeps Hélène's notes.
:::

## Adapt a copy of a skill

The instructions of a built-in skill are read-only, and so is a skill shared with you read-only. To change one for your own needs, duplicate it: the copy is a personal skill you edit freely, and the original does not change. Any skill you can open can be duplicated.

:::steps
1. On the skill's page, click **Duplicate**. The **Duplicate skill** dialog opens.
2. Keep or change the **Name**. Left empty, the copy is named `Copy of` followed by the original's name.
3. Optionally, pick a fleet you manage in **Use the copy in a fleet**. The fleet's member agents that use the original switch to the copy, each with its **Always load this skill** pin as it was. The agents only connected to the fleet, the agents outside it, and the member agents you cannot edit keep the original. Leave **No fleet: keep every agent on the original skill** to attach the copy yourself later.
4. Click **Duplicate**. The copy's page opens; under its name, **Forked from** links to the original and gives the version copied. The confirmation counts the agents switched to the copy, and those you could not edit.
:::

::screenshot{id=xtm-one-build-skills-duplicate alt="The Duplicate skill dialog of the skill write-a-sigma-rule: the Name field holding Copy of write-a-sigma-rule, and Use the copy in a fleet on No fleet: keep every agent on the original skill, above the Duplicate button."}

The copy takes the original's instructions, description, compatibility, license, tags and bundled files, and starts its own history at version 1 in **Versioning**. It does not take the URL nor its GitHub credential: a copy of a skill made from a URL is never fetched again, so a refresh never overwrites your edits, and the platform never changes the copy of a built-in skill. The copy of a built-in skill does not take its organization notes either: write what you need into the copy's instructions. The copy is private until you share it. A skill from a URL whose content was never fetched cannot be duplicated yet: **Refresh** it first.

:::example[A copy of the Sigma method for the booking servers]
**Write a Sigma rule** is shared with the SOC read-only, and its log source is the workstations of the front desks. Paul Garnier needs rules for the Linux servers of the booking platform. On the skill's page he clicks **Duplicate**:

| Field | Value |
| --- | --- |
| **Name** | `Write a Sigma rule - booking servers` |
| **Use the copy in a fleet** | **No fleet: keep every agent on the original skill** |

He clicks **Duplicate**. On the copy's page, **Forked from** names Sophie Laurent's skill; in **Instructions**, he clicks **Edit** and replaces the log source with the Linux process creation events of the booking servers. **Night shift triage** keeps loading Sophie's skill, unchanged.
:::

## Check that it works

The skill's card shows **Enabled**. In a chat with the agent, ask for the task the skill covers, then open the run's trace: a skill load names the skill. Without a load, rewrite the description so it says when to use the skill.

## What's next

- [Write reusable prompts](/xtm-one/build/prompts/), for short instructions an agent always receives.
- [Give agents your documents with knowledge bases](/xtm-one/build/knowledge-bases/), for material an agent searches rather than follows.
- [Create an agent](/xtm-one/build/agents/).
