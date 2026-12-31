---
title: Give agents built-in and custom tools
description: Know the built-in tools an agent can use, then write a JavaScript or Python tool of your own, declare its tests, sync tools from a GitHub or GitLab repository, and give them to an agent.
doc_type: how-to
products: [xtm-one]
personas: [ai-builder, developer, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-20
edition: ee
ee_adds: "Your agents do more than write text: they run Python, generate files, browse, and call the functions you write."
migrated_from:
  - xtm-one:/usage/resources/tools/
---

A tool is an action an agent can take beyond writing text: fetch a web page, run Python, generate a file, open a signed-in browser. XTM One ships built-in tools, and lets you write custom tools: a short JavaScript or Python function with declared inputs, which an agent calls like any other tool and which runs in a sandbox. This page shows what the built-in tools give an agent, then writes, tests and attaches a custom tool, and syncs custom tools from a Git repository. Integrations and MCP servers bring the tools of whole external services: see [Connect agents to your tools with integrations](/xtm-one/build/integrations/) and [Connect an MCP server](/xtm-one/build/mcp-servers/).

::diagram{id=xtm-one-build-tools-call}

## The built-in tools

:menu[Tools & Integrations > Tools] opens on **Built-in Tools**: one card per tool the platform offers, with its category and the number of functions it grants on this platform. A built-in tool is a set of related functions: **Web**, for example, reads pages, saves images and drives a browser. Opening a card shows the **Agents Using This Tool** and its runs. Search the list by a tool's name or description; the view switch shows it as cards or as a table, with its **Category** column. You turn a built-in tool on for an agent in its **Configuration**, **Tooling** section, **Built-in Tools** card, or in the **Tools** step of the creation wizard.

| Tool | What it gives the agent |
| --- | --- |
| **Platform** | Manage the platform from a conversation: create and configure agents, assignments, knowledge bases, skills, variables, integrations, MCP servers, custom tools and fleets. It acts as the person the agent works for, and offers only what that person may do. |
| **Inventory and findings** | Query the [inventory](/xtm-one/use/ctem-inventory/) of what your organization runs: assets, asset groups, software, primary assets, tracked organizations and their changes. It also reads the inventory's summary and the exposure findings. Its asset search can keep only the stale assets, those no source has reported for the number of days set in :menu[CTEM > Inventory > Configuration], or leave them out. An agent queries the inventory only through this tool. For an administrator, it also adds, updates and removes assets, asset groups and software. It runs the import of a connected platform, and reads, schedules, changes or runs its syncs. Each write is previewed first and never touches a row a person wrote. It is refused unless the person the agent acts for is an administrator. Once an organization profile is saved, an agent that carries the tool starts each chat and run with one line: how many assets, software, asset groups and primary assets the inventory holds, and the functions that query them. Its **Organization context** setting neither adds nor removes that line. Offered only on a platform in its XTM One mode. |
| **Web** | Read public web pages and documents, such as a link a user shares, save a public image to the conversation, and drive a headless browser to navigate, click, fill forms and take screenshots; with [browser profiles](/xtm-one/build/browser-profiles/), signed in to your applications. |
| **Files** | Generate downloadable files, read and edit the conversation's files, render HTML to an image, and generate images from a text prompt. It also deletes a file that the agent's own runs or conversations stored, with `delete_conversation_file`, when the person it acts for may delete that file or owns the agent: see [Act on a file](/xtm-one/use/files/#act-on-a-file). The image model is a platform-wide setting an administrator changes in **Image Generation Model**, on the tool's **Configuration** tab. While none is chosen, **Current Model**, on its **Overview** tab, names the model images run on, such as the AI Gateway's default. |
| **Report Generation**, **Presentation Generation** | Executive reports and slide decks, branded by [templates](/xtm-one/build/templates/). **Presentation Generation** also saves the template and theme a person says they always use: see [How decks use a template](/xtm-one/build/templates/#how-decks-use-a-template). |
| **Design** | Find a [template](/xtm-one/build/templates/) and read its layouts and assets, write one from a conversation, and read the exact palette and typefaces of a PDF, a PowerPoint file or an HTML page. |
| **Code Interpreter** | Run Python in a sandbox for calculations and charts. Off by default on XTM One: an administrator turns off **Disable the code interpreter** in :menu[Administration > Settings > Access and security > Security options]. |
| **Threat Intelligence** | Check the structure and references of a STIX 2.1 bundle before it is imported, compare two bundles, analyse a timeline, and run statistical tests and FIMI metrics, each result with its formula. |
| **STIX Extraction** | Turn threat reports, attached or pasted, into one STIX 2.1 bundle in OpenCTI's ontology. Each entity, relationship, indicator and ATT&CK technique is tied to the sentence that states it. Off by default, and not part of **Threat Intelligence**. |
| **Signals** | List, record and triage [CTEM signals](/xtm-one/use/ctem-signals/) (dismiss, restore, check again), and count and evaluate them. Run and read the passes: attack surface, evidence health, inventory staleness. It also purges, repairs or resyncs signals, and reads the signal settings, such as the signal sources and the owned domains. Each administration function is refused unless the person the agent acts for may run it on :menu[CTEM > Signals]. |
| **CTEM** | Open, read and manage [CTEM cases](/xtm-one/use/ctem-cases/): CTEM owner, due date, notes, state, validation, tickets and remediation decisions. It also assesses a stage, reads ticket priorities, and reads the case settings behind the **Configuration** button of :menu[CTEM > Cases]. It lists, reads, records and corrects the accepted risks too. A change that accepts less, such as an earlier end date, is made on the agent's reason; one that accepts more, such as a new entry or a later end date, applies only the decision a person answered. |
| **Coordination** | Coordinate agents across runs: a shared work queue, a key-value store, a large working corpus. |
| **Traces** | Read the agent's own traces, to review how its runs went. It also reads other agents' traces: for an administrator, those of any agent they can see; for anyone else, those of the agents listed in its **Trace supervision allow-list**, which shows under the card while you edit it. |
| **User Administration** | Administer accounts and groups as :menu[Administration > Users and groups] does: list and read accounts, disable them and enable them again, add and remove group members, and work the deactivation review. It also cleans up what an unwanted run left on any agent, private ones included: memory entries, work items and scheduled actions. Only an administrator adds it to an agent, and its functions are offered only when the agent acts for an administrator. |
| **Platform Insights** | Answer questions about the platform's AI usage and cost, its objects and its audit trail, with charts: see [Get answers about the platform's own activity](/xtm-one/use/platform-insights/). For an administrator's agent, it also charges the cost of an agent or a fleet to a person, and, when asked, the quota of the runs nobody starts. It puts people in a main department, and sets a person's quota. It lists the platform's OAuth clients and removes MCP clients, whether they registered themselves or an administrator registered them in :menu[Administration > Settings > Access and security > MCP clients]. It also tightens a security option, never loosening one. |
| **Computer Use (Runners)** | Drive a computer enrolled with XTM One Desktop: see [Let agents act on a computer with XTM One Desktop](/xtm-one/build/runners/). |

The list also shows **Platform Health**, the tools of the platform's built-in supervisor: they read its signals, cycles and digests and ask it to improve an agent or a flow. The tools of Platform Health's own agents (diagnosis, experiments and evaluations on sandbox copies, the Flow Lab, memory consolidation, module checks and improvement proposals) are internal: the Tools page, an agent's configuration and a chat never offer them, and their writes refuse any caller but Platform Health. See [Let Platform Health improve it](/xtm-one/build/agents/#let-platform-health-improve-it).

On a platform started outside its XTM One mode, for example with `PLATFORM_MODE=copilot`, **Inventory and findings**, **Signals** and **CTEM** grant no function. The list leaves them out, and so do an agent's **Built-in Tools** card and the chat. An upgrade sends no notification about their new functions. An agent that already carries one of them shows it marked **Unavailable**, and it stays inactive: in edit mode, a click on its card removes it.

Give an agent only the tools its job needs: every tool is something it can act through. When the wizard's **Tools** step is left empty, the agent starts with the platform's default tool set, which you can change on its page afterwards.

**STIX Extraction** reads each report passage by passage with the agent's own model, so one report costs many model calls and a long one takes minutes. These calls count in the run's budget: when it runs out, the bundle comes back marked incomplete. One call stops after 30 minutes, or sooner when the run has less time left, and names the reports it could not finish. The tool never runs on the General Assistant: switch it on only for an agent that extracts. The built-in agent **CTI STIX Extractor (Grounded)** carries it alone and answers with the bundle the tool returns. That agent takes no chat and is bound to no intent, so OpenCTI's imports still go to the harvester agents. See [Choose which agent answers each AI feature](/xtm-one/administer/intents/).

**User Administration** disables an account through the same steps as **Disable** on the person's page: see [What disabling an account does](/xtm-one/concepts/access/#what-disabling-an-account-does). It previews what a deactivation would do, and acts only when the agent explicitly asks it to. It refuses your own account, the bootstrap account, the last active administrator, and an account protected as a break-glass or service account. No screen sets that protection. A group your identity provider manages through SCIM stays read-only. Each change is recorded in **Audit logs** as the administrator's, with the agent and the run.

**User Administration** also cleans up after a run that went wrong, on any agent, whoever owns it:

- `list_agent_memory_entries` reads an agent's memory, in every person's scope, and `change_agent_memory_entries` retires, restores or deletes 1 to 200 of its entries.
- `list_agent_work_items` lists the work items and scheduled actions of an agent or a person, and `delete_work_items` deletes 1 to 100 work items. A scheduled action still waiting or running is not deleted: the agent cancels it first.
- A change previews by default, and needs a reason, kept in **Audit logs** with the administrator, the agent and the run. Each read of an agent's memory is recorded there too.
- These functions act only for an active administrator, in the web chat, an assignment run or a scheduled one-off action. In an embedded chat, a channel, an API call or a partner's task they refuse and change nothing, and so they do while **Strict admin access for agent tools** is on.

**Signals** and **CTEM** act with the CTEM capabilities of the person the agent works for, checked at each call. A role of one of that person's groups grants them.

- An administrator, or a person with **Decide on CTEM cases**, acts on every signal and case.
- **View CTEM signals** or **View CTEM cases** alone reads them, and every change is refused: "Your CTEM access is read only: the capability ctem.cases.decide is needed to change this."
- A person with none of these capabilities gets none of their functions, and nobody gets them on a platform outside its XTM One mode.
- With **Strict admin access for agent tools** on, in the security options, an administrator's agent lists and triages only the signals that administrator recorded.

See [Choose who reads and acts on CTEM](/xtm-one/concepts/access/#choose-who-reads-and-acts-on-ctem).

**Signals** matches a recorded signal to the inventory by exact names, never by a name written in a sentence. When it matches nothing, its answer tells the agent what to do next. With no asset named, the agent records the signal again with the same `dedupe_key` and the exact names in its evidence, as assets or primary assets, and the same signal is decided again. With names the inventory does not hold, the answer lists them, and the agent does not record them again. An account is matched by its full sign-in name, such as `paul.garnier@grand-meridian.example`.

**Inventory and findings** answers "which assets run this software?" with `find_assets_running`, in a version range when asked. A name matches the software as the inventory shows it, with or without its publisher: `Google Chrome` or `Chrome`. It also matches the name followed by a platform, such as `Google Chrome for Linux`, and the form Microsoft Defender writes, such as `.net_framework` for `.NET Framework`. A name that matches nothing answers the software whose name contains it, so a misspelling never reads as "nobody runs it".

**Inventory and findings** also counts assets per value of one field with `aggregate_inventory`: category, criticality, operating system family, source or days since last seen, for example. The asset owner (`asset_owner`) and the device user (`device_user`) are two fields, counted apart, so "how many laptops does each person use?" and "how many assets is each team accountable for?" get different answers. Neither is the CTEM owner, who routes the cases: see [Track the fixes that close your exposures](/xtm-one/use/ctem-cases/).

The organization profile has no tool of its own. An agent reads it with `get_organization` and updates it with `update_organization`, refused unless the person the agent acts for is an administrator. Every agent gets both, unless its **Organization context**, or that of the assignment it runs for, is set to **Off**. See [Let an agent maintain the profile](/xtm-one/administer/organization-profile/#let-an-agent-maintain-the-profile).

An agent or an assignment set up on an earlier version keeps exactly what it reached, and gains nothing: the upgrade rewrote its built-in tools.

- With **CTEM**, it also got **Signals** and **Inventory and findings**, limited to the functions **CTEM** gave it.
- With **Organization Profile Editing**, it got **Inventory and findings** instead.
- With the organization context on, it got **Inventory and findings**, limited to querying the inventory.

When an MCP server bound to the agent offers a tool with the same name as a built-in, integration or custom tool, the platform's tool keeps the name. The server's tool is offered under its name followed by `__` and the server's name in lower case, such as `get_agent__xtm_one_paris`, and its description says which server it belongs to. A server that is another XTM One, for example, offers its own agent and skill tools: they never take the place of this platform's, and the agent can still reach them under their longer names. An agent that calls another tool of that server the same way, its name followed by `__` and the server's name, reaches that server's tool too. When two bound servers have names that read alike, or another tool already has that longer name, such a call is refused rather than sent to a server the agent may not mean.

### Keep only some functions of a tool

An agent can carry a built-in tool without all of its functions: an agent that only reads web pages has no use for the browser.

:::steps
1. Open the agent, its **Configuration** tab, then **Tooling**.
2. In the **Built-in Tools** card, click **Edit**. Each enabled tool with more than one function shows **All functions** under its name.
3. Click it. The **Function Scope** dialog lists the tool's functions: tick only the ones the agent needs (the search, **All functions** and **None** help), then click **Apply**.
4. Click **Save**. The button now reads how many functions the agent keeps, for example "2 of 3 functions selected", and outside edit mode the tool shows the same count next to its name.
:::

::screenshot{id=xtm-one-build-tools-function-scope alt="The Function Scope dialog of Traces for the Crisis briefer agent: Inspect my traces and Get trace payload checked, Inspect agent traces unchecked, 2 of 3 functions selected, with the search, the All functions and None buttons, and Apply."}

An agent set up with one of the earlier, narrower tools, such as **Browser** or **Inspect My Traces**, keeps exactly what it had: it shows the tool that includes it now (**Web**, **Traces**), limited to those functions. Open the scope to give it the rest. The API and an agent import refuse those earlier names, and list the valid ones.

An assignment can narrow the functions further for its own runs, never beyond the agent's: on its **Prompt & Bindings** tab, the **Built-in Tool Scope** card lists the agent's tools that keep more than one function. Click **Edit**, then a tool's button, choose in the same dialog, and click **Save**.

A run that XTM One starts for one work item, to apply a person's answer or a **Re-check** or **Do it**, is the one exception. That run gets the **Coordination** functions to claim, read, note and complete that item, even when the agent lacks **Coordination** or its scope leaves them out. They refuse every other item, and the agent's configuration is not changed. An agent whose `tool_deny_list`, set through the API, names `claim_work_item`, `get_work_item` or `complete_work_item` gets no such run: an answer waits, and **Re-check** or **Do it** is refused, each saying why. So does a personal agent on a company-managed item, which it may only read. See [Read a work item](/xtm-one/use/work-history/#read-a-work-item).

A function that a release adds to a tool is not given to an agent that a person narrowed to some of its functions: nothing is granted on its own. After the upgrade, the agent's owner gets one notification, under **Built-in tools**, naming the new functions and the agents left without them. It opens the first agent's **Tooling** section, where a notice reads, for example, "1 new built-in tool is outside this agent's allowlist" and lists each function by its identifier:

- **Add** gives the function to the agent, and **Dismiss** leaves it out. With several functions, **Add all** and **Dismiss all** act on every one. Both need AI switched on.
- A dismissed function is never listed again for that agent. The tool's **Function Scope** dialog still offers it.
- The notification is marked read once nothing it names is left to add or dismiss. For the other agents it names, open their **Function Scope** dialog.

A list of functions that XTM One wrote itself, and no person chose, is not held back. That is the case when a fleet role gives a member some functions of a tool it lacked, and for a built-in agent that carries some functions of a tool. It is also the case for the tool a new agent starts with when none is chosen: **Traces**, limited to reading its own traces. A release adds its new functions to such a list on its own, with no notification. The list becomes a person's choice once someone saves a different one for that tool.

## Before you write a custom tool

- Creating a custom tool requires the Enterprise Edition. Custom tools are not an AI feature: authoring them keeps working with AI switched off.
- Creating, importing or syncing a custom tool requires the **Create integrations and tools** capability, which one of your groups' roles grants: see [Choose what each person may create](/xtm-one/concepts/access/#choose-what-each-person-may-create). The built-in **Default** role holds it, and administrators hold every capability.
- Custom tools are off by default on XTM One. An administrator turns off **Disable custom tools** in :menu[Administration > Settings > Access and security > Security options], or sets `DISABLE_CUSTOM_TOOLS` to `false`. While they are off, the **Custom Tools** and **Repositories** tabs and **Add Tool** are hidden, and an agent never calls one.
- Tools run in a sandbox that a platform engineer chooses with `CUSTOM_TOOL_SANDBOX`. With `auto`, the default, a tool runs in a hardened Docker container with no network when the platform can start one, otherwise in a restricted process that reaches the network. With `opensandbox`, each run gets a container of its own, which reaches only the domains `OPENSANDBOX_NETWORK_ALLOW` lists. On Kubernetes, a run on a pre-started pod of a pool bound to its language (`OPENSANDBOX_K8S_POOL_NAMES`) reaches instead what the cluster's network policy on that pool allows. The Docker Compose deployment runs tools in a restricted process until OpenSandbox is set up: see [Run code in OpenSandbox](/deploy/configure/xtm-one/#run-code-in-opensandbox).

## Write and test a custom tool

:::steps
1. Open :menu[Tools & Integrations > Tools], select **Custom Tools**, and click **Add Tool**. The **Create Custom Tool** page opens.
2. Fill **Tool Name** (required), the name the model calls the tool by (for example `booking_lookup`). Optionally add **Icon URL (optional)** and **Tags**.
3. Write **Description** for the model: what the tool does and when to call it. The model decides to call a tool from this text alone.
4. Under **Input Parameters**, click **Add Parameter** for each input: **Name**, **Type** (`string`, `number`, `boolean` or `integer`), **Description** and **Required**. The model fills them when it calls the tool.
5. Choose the **Language** and write the function:
   - **JavaScript Function**: read a parameter as `$param_name`, call web services with `fetch` where the sandbox lets the tool reach them (see [Before you write a custom tool](#before-you-write-a-custom-tool)), and write the result to the standard output (`console.log`).
   - **Python Function**: read a parameter as a plain variable (`param_name`) and `print()` the result. Network libraries are blocked unless an administrator re-enables them in **Custom tools: re-enabled Python modules**, in :menu[Administration > Settings > Access and security > Security options]. Even then, the sandbox decides what the tool reaches (see [Before you write a custom tool](#before-you-write-a-custom-tool)). Otherwise, keep Python tools for processing and formatting data.

   To reuse a stored value such as an API key, click **Variable** and pick it rather than typing it in the code: see [Store values agents reuse in variables](/xtm-one/build/variables/). **Generate with AI** writes the code from the name, the description and the parameters you declared; on existing code it reads **Improve with AI**. Nothing is saved until you save the tool.
6. Set **Execution Timeout (seconds)**, from 1 to 3600: the platform stops a run still going after that time. The default is 300 seconds.
7. As an administrator, turn on **Company-managed tool** to offer it to every user (only administrators edit it then).
8. Click **Create Tool**. The tool's page opens.
9. Click **Test Tool**, write the **Arguments (JSON)** and click **Run**. The dialog shows **Success** or **Failed** with the output, exactly what an agent would read. Turn on **Dry run** first to run it with `dry_run` set to true: see [Declare the tests a tool must pass](#declare-the-tests-a-tool-must-pass).
:::

::screenshot{id=xtm-one-build-tools-create alt="The booking_lookup tool in edit mode, with the same fields as the creation page: its description for the model, the required reference parameter, the JavaScript function that reads $reference and sends the BOOKING_API_TOKEN variable by its reference, and a 30-second timeout."}

The tool's page has five tabs:

- **Overview**: its description, language, timeout, parameters and **Agents Using**.
- **Configuration**: everything above, plus the sharing and **Hide from chat**, which keeps the tool out of the chat's tool picker while agents can still use it. In edit mode, **Commit message (optional)** names the version your change records.
- **Tests**: the tests the tool declares, and their last run (see [Declare the tests a tool must pass](#declare-the-tests-a-tool-must-pass)).
- **Versioning**: every version of the tool, to compare and roll back (see [Compare and restore versions of a tool](#compare-and-restore-versions-of-a-tool)).
- **Activity**: the runs of the agents that use it, in a table (**Run**, **Status**, **Type**, **Agent**, **Started**, **Duration**). Filter them by status on the toolbar or search them, and click a row to open the run.

### Declare the tests a tool must pass

A tool can declare its own tests, which run it in its sandbox and check what it prints: data cases, written in JSON, and test code in the tool's language. Run them after each change, before an agent calls the new version. A tool synced from a repository declares them in the repository, and a new version is activated only when they pass, or when it declares none.

:::steps
1. On the tool's page, open the **Tests** tab.
2. In the **Declared tests** card, click **Edit**.
3. In **Data cases (JSON)**, write a list of cases. Each case runs the tool once with its inputs and checks the output (keys below).
4. Optionally, in **Test code (JavaScript)** or **Test code (Python)**, write test functions that call the tool themselves.
5. Click **Save**.
6. In the **Tests** card, click **Run all tests**. A case's own button runs that case alone, and **Dry run only** runs only the dry-run cases.
:::

::screenshot{id=xtm-one-build-tools-tests alt="The Tests tab of the booking_lookup tool before any run: the Tests card reads Not run yet, 2 data cases and no test code, with Dry run only, Run all tests and one button per case, known booking and unknown booking, above the Declared tests card and its dry-run note."}

The card shows the outcome, **Tests passed**, **Tests failed** or **Tests errored**, then how many tests passed, failed, errored or were skipped, and one row per case or test with its time. A failed row shows why it failed. **Run tests**, at the top of the tool's page, runs them all too and says **Tests passed** or **Some tests did not pass**.

| Key of a data case | What it does |
| --- | --- |
| `name` | Required, unique among the tool's cases, up to 200 characters. It names the case's button. |
| `inputs` | The parameters of the run, as an agent sends them. |
| `dry_run` | `true` runs the case with `dry_run` set to true. `false` by default. |
| `expect` | What the output must hold, every check given: `equals` (the whole output), `contains` and `not_contains` (a text or a list of texts), `regex` (a regular expression), `json_subset` (values the JSON output must contain). |
| `expect_error` | `true`: the case passes only when the tool fails. `error_contains` also checks the error message, and sets `expect_error`. |

A tool declares at most 50 data cases and 200,000 characters of test code. Test code has the standard library only:

- In Python, write `test_*` functions or `unittest` classes that call `run_tool(inputs, dry_run=True)`.
- In JavaScript, write `test(name, fn)` or `it(name, fn)` with `assert` (from `node:assert`), and call `await runTool(inputs, { dryRun: true })`.

Both return what the tool printed, and raise or throw `ToolError` when the tool fails.

Every run of a tool receives `dry_run` (`$dry_run` in JavaScript): false when an agent calls it, true for a dry-run case or a **Test Tool** run with **Dry run** on. A tool that writes, for example one that disables an account or opens a ticket, must check it and skip its changes: the sandbox cannot do it for the tool. **Dry run only** skips the cases that are not dry runs, and sets `dry_run` on every call of the test code.

The **Custom Tools** tab lists the tools you can see, as cards or as a table with their **Language**, **Parameters**, **Timeout**, **Calls**, **Tags** and **Updated** date. Search them, narrow them with **Mine**, **Company**, **Shared** or **All**, and filter them by tag; **Clear all filters** resets the search and the tags. **Columns** hides the columns you do not need. Drag the right edge of a column's header to widen or narrow the column; a double click on that edge puts it back to its default width, and **Reset column widths**, in **Columns**, puts back every column. Your browser keeps the hidden columns, the column widths and the page size for your next visit.

### Compare and restore versions of a tool

XTM One keeps every version of a custom tool, so a change that breaks an agent can be compared with the version before and undone. A version records what the tool does: its description, parameters, language, code, timeout and declared tests. A change of its name, icon, tags or sharing records none.

- Creating the tool records version 1, **Initial version**. Importing one records **Imported**, and each sync of a [repository](#sync-tools-from-a-github-or-gitlab-repository) records "Synced from" the repository's name and the commit read.
- Each save that changes a recorded field adds a version, with your **Commit message (optional)**, up to 500 characters, and you as its author.
- A tool created before versions existed gets its history at its first change: what the change replaces is kept as a version with no author.

The **Versioning** tab lists the versions, newest first, with their **Commit message**, **Author** and **Created** date. The newest one reads **Active**: it is the tool agents call. Anyone who sees the tool reads its history, and the search covers the number, the message and the author.

:::steps
1. On the tool's page, open the **Versioning** tab.
2. To see what changed, tick two versions and click **Compare**. The **Tool diff** dialog shows the lines that differ, **Side by side** or **Unified**. Ticking a third version drops the first one you ticked.
3. To go back, click the rollback button of a version (**Rollback to v2**, for example). The **Rollback tool** dialog reads "Restore the tool to v2. The current state stays in the history."
4. Optionally, write a **Commit message (optional)**, then click **Rollback**. Without one, the new version reads "Rollback to version 2".
:::

::screenshot{id=xtm-one-build-tools-versioning alt="The Versioning tab of the booking_lookup tool: three versions by Sophie Laurent, the newest marked Active, the first one Locked and read Initial version, each with its commit message and date, under Select up to 2 versions to compare."}

A rollback never erases anything: it copies the earlier version into a new one, which becomes active. The tool's last test report is cleared, because it was about the replaced code: run the tests again. As when you save a shared tool, a confirmation may first list the credentials the restored code would lend to the people the tool is shared with.

The rollback button shows to the people who can edit the tool, on any version but the active one. A tool synced from a repository or installed by a skill package has none: its content changes where it comes from.

An administrator also sees, on each version, **Lock version** (or **Unlock version**) and **Delete version**. A locked version cannot be deleted, and the active version never can. By default XTM One keeps every version. A platform engineer bounds the history with `PROMPT_VERSION_RETENTION_COUNT`, the same limit as for prompts, personas and skills: past that number of unlocked versions per tool, the oldest unlocked ones are deleted. Locked versions do not count toward the limit and are always kept.

:::example[Undo a change that broke the booking lookup]
On a Monday morning, the **Night shift triage** agent answers that every booking named in an alert is unknown. Sophie Laurent opens `booking_lookup`, then **Versioning**. Version 3, saved on Friday by a colleague with the message `Read the new bookings endpoint`, is **Active**. She ticks versions 2 and 3 and clicks **Compare**: the **Tool diff** shows that the address of the booking API changed to one that does not exist.

She clicks **Rollback to v2**, types `Back to the bookings endpoint that answers` in **Commit message (optional)**, and clicks **Rollback**. Version 4, a copy of version 2, becomes **Active**, and version 3 stays in the history for the colleague to fix. She clicks **Run tests**: **Tests passed**, and the next alert gets its booking back.
:::

## Give it to an agent

On the agent's page, open **Configuration**, then the **Tooling** section. In the **Custom Tools** card, click **Edit**, select the tool and **Save**. The agent can call it from its next message or run. To change who may reuse the tool, see [Share agents and resources](/xtm-one/build/sharing/).

:::example[Look up a guest booking for the night shift]
Paul Garnier, SOC analyst on the night shift at Grand Meridian Hotels, often needs to know whether a booking named in a phishing email exists. Sophie Laurent, the AI engineer, writes a tool for the **Night shift triage** agent against the booking platform's internal API:

| Field | Value |
| --- | --- |
| **Tool Name** | `booking_lookup` |
| **Description** | `Checks whether a booking reference exists in the Grand Meridian booking platform and returns the hotel, the arrival date and the booking channel. Call it when an email or an alert names a booking reference.` |
| **Input Parameters** | `reference`, `string`, `The booking reference, for example GM-2026-118734`, **Required** on |
| **Language** | JavaScript |
| **Execution Timeout (seconds)** | `30` |

```javascript
const response = await fetch(`https://booking.grand-meridian.example/api/bookings/${encodeURIComponent($reference)}`, {
  headers: { Authorization: `Bearer {{var_id.7f3c2a10-5b8e-4d21-9a64-0c1e8b2f4d75}}` }
});
if (response.status === 404) {
  console.log(JSON.stringify({ found: false }));
} else {
  const booking = await response.json();
  console.log(JSON.stringify({ found: true, hotel: booking.hotel, arrival: booking.arrival, channel: booking.channel }));
}
```

The reference in the header is the secret variable `BOOKING_API_TOKEN`, inserted with **Variable**: the token never appears in the code, and traces show `[secret]`. She tests it with `{"reference": "GM-2026-118734"}`. On the **Tests** tab, she declares two data cases, a booking that exists and one that does not, so that every later change is checked. The tool only reads, so neither case needs a dry run:

```json
[
  {"name": "known booking", "inputs": {"reference": "GM-2026-118734"}, "expect": {"json_subset": {"found": true}}},
  {"name": "unknown booking", "inputs": {"reference": "GM-2026-000000"}, "expect": {"json_subset": {"found": false}}}
]
```

**Run all tests** reads **Tests passed**, and she adds the tool to **Night shift triage**. When an alert quotes a fake summit booking like the one Velvet Harbor sent on 9 January 2026, the agent answers that no such booking exists.
:::

:::xtm-one[Packaged skills bring their own tools]
A skill package can carry scripts: importing it turns them into custom tools, which follow the skill onto every agent it is attached to. See [Teach agents a procedure with skills](/xtm-one/build/skills/).
:::

## Sync tools from a GitHub or GitLab repository

Keep your custom tools in a Git repository, reviewed like the rest of your code, and let XTM One sync them. Each directory of the repository that holds a `tool.yaml` becomes a custom tool. A new or changed tool is activated only when its declared tests pass, or when it declares none. Synced tools are read-only in XTM One: you change them in the repository.

A public repository needs nothing more. A private one, or a project on a self-managed GitLab, is read through a connected GitHub or GitLab integration: see [Connect agents to your tools with integrations](/xtm-one/build/integrations/). The sync runs unattended, so the integration must use one shared account: one whose members each connect their own account is refused.

:::steps
1. Open :menu[Tools & Integrations > Tools], select **Repositories**, and click **Add a repository**.
2. Fill **Name**, choose the **Host**, **GitHub** or **GitLab**, and type the **Repository**: `owner/repository` on GitHub, `group/project` on GitLab, or its URL.
3. Optionally, set the **Branch, tag or commit** to read (the default branch otherwise), and a **Sub-directory** (the whole repository otherwise).
4. Choose the **Credential**: **None: a public repository**, or a connected integration of the same host.
5. Choose the **Automatic sync**: **Manual only**, **Every 6 hours**, **Every 12 hours**, **Daily** (the default) or **Weekly**.
6. As an administrator, turn on **Company-managed** to make its tools company-managed: visible to everyone, edited by administrators only. It cannot be changed later.
7. Click **Add and sync**. The first sync starts at once.
:::

A repository you add is yours: you alone see and manage it, and its tools are yours. Administrators see every repository, and only they manage a company-managed one. **Edit** changes everything but the host and **Company-managed**.

**Repository layout**, in the dialog, shows an example. In each tool's directory, next to `tool.yaml` (or `tool.yml`), sits the code, `main.py`, `main.js` or `index.js`, and optionally the test code, `test_main.py`, `main.test.js` or `test.js`. A file larger than 512 KB cannot be read, and a repository that declares more than 200 tools fails to sync.

| Key of `tool.yaml` | What it sets |
| --- | --- |
| `name` | Required: the tool's name, as the model calls it. |
| `description` | What the tool does and when to call it, for the model. |
| `input_schema` | The parameters, as a JSON Schema of type `object`. |
| `timeout` | From 1 to 3600 seconds, 300 by default. |
| `language` | `python` or `javascript`. Without it, the code file's extension decides. |
| `entry`, `test_file` | The code and the test code, when their names are not the default ones. |
| `tests` | The data cases, as in [Declare the tests a tool must pass](#declare-the-tests-a-tool-must-pass). |
| `tags`, `icon_url`, `hide_from_chat` | As on the tool's page. |

Each sync reads the latest commit of the branch, tag or commit you set:

- An unchanged tool is left as it is.
- A new or changed tool runs its tests first. It is activated when they pass, or when it declares none, and then reads **No tests**.
- A version whose tests fail is rejected: the active version stays, and a new tool is not created.
- A tool gone from the repository is disabled, never deleted. It is enabled again when it comes back.
- A created or updated tool gets a version in its **Versioning** tab, which names the repository and the commit.

Each repository's card shows its status, **Never synced**, **Synced**, **Partly synced** (a tool was rejected or could not be read) or **Sync failed** with the error. It shows the reference, the sub-directory, the interval, the number of tools and the last commit read. **Sync now** syncs it at once. **Last sync report** counts what the sync did, for example "1 created · 2 updated · 4 unchanged · 1 rejected by their tests · 0 disabled", and lists the tools of each kind, with the tests a rejected one failed.

A synced tool's page reads **Synced from** and the repository's name, which links to the repository. Its name, code, parameters and tests change in the repository: its **Configuration** keeps only the sharing and **Hide from chat**. To edit the tool in XTM One, click **Detach** and confirm: it becomes an ordinary tool, which the repository no longer updates. A synced tool cannot be deleted before it is detached. **Sync it again**, next to a detached directory in the report, lets the next sync read that directory again.

To delete a repository, click its delete button and confirm. Its tools stay, detached and editable, unless you turn on **Also delete its tools**: then agents lose them.

## Check that it works

The tool's **Overview** counts the agent under **Agents Using**, and its **Tests** tab reads **Tests passed** after the last run. In a chat with the agent, ask the question the tool answers: the answer shows the tool call and its result. A tool that times out or fails returns its error to the agent, which says so.

## What's next

- [Connect agents to your tools with integrations](/xtm-one/build/integrations/), for services XTM One already knows.
- [Connect an MCP server](/xtm-one/build/mcp-servers/), for a whole set of tools served by another system.
- [Create an agent](/xtm-one/build/agents/).
