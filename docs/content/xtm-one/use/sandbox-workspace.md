---
title: Let an agent run code in a sandbox
description: Let an XTM One agent run Python with the code interpreter, keep its files in the sandbox workspace across calls and turns, work on a repository checkout and run its checks.
doc_type: how-to
products: [xtm-one]
personas: [ai-builder, developer, admin]
owner: docs-xtm-one
last_reviewed: 2026-12-30
edition: ee
ee_adds: "An agent parses a log export, computes statistics or tests a detection rule, and keeps its files from one step to the next."
migrated_from:
  - xtm-one:/usage/sandbox-workspace/
---

The code interpreter runs Python for an AI agent: parse a log export, compute statistics on indicators, convert a file, test a detection rule. Every conversation, and every assignment run, has a **sandbox workspace**: a directory that keeps its files from one call to the next, across the turns of the conversation and across a turn that was interrupted and resumed. An agent can bring in a repository once, then read it, fix it and test it over as many calls as it needs, instead of redoing everything in one giant call. This page turns the code interpreter on, and explains what persists, how content gets in and out, how an agent works on a checkout, and the limits.

::diagram{id=xtm-one-sandbox-workspace-calls}

## Before you start

- On XTM One, the code interpreter is off by default. An administrator turns it on in :menu[Administration > Settings > Access and security], under **Security options**, by switching off **Disable the code interpreter**. The variable `DISABLE_CODE_INTERPRETER`, when set, wins and locks the switch: see the **Security switches** section of the [configuration reference](/reference/xtm-one/configuration/).
- The agent carries the **Code Interpreter** built-in tool, chosen in the **Built-in Tools** card of its configuration. With the General Assistant, switch it on for the conversation in **Session tools**.
- When the sandbox runs on OpenSandbox, each code run that completes, and each check or service the agent starts, counts toward an agentic quota, unless an administrator set `DISABLE_SANDBOX_QUOTA_USAGE=true`. A run you start (a chat turn, a manual run, an API call) counts toward your quota, whoever owns the agent, and so does the work it hands to other agents. A run nobody starts (a schedule, a webhook, an event) counts toward the agent owner's quota, or toward the quota of the person an administrator charged the agent or its fleet to, when that charge also moves the quota. A built-in agent has no owner: a run of it nobody starts counts toward the person it acts for, unless an administrator charged it to someone with its quota. When the quota a run counts toward is spent and it is not yours, the call is refused with "The agentic execution quota this agent is charged to is spent for the current period.", never the other person's figures: see [Whose quota a run counts against](/xtm-one/use/run-budgets/#whose-quota-a-run-counts-against).
- To run a repository's checks and start its services, see [Run the repository's checks](#run-the-repository-s-checks): the sandbox must run on OpenSandbox, with `CUSTOM_TOOL_SANDBOX=opensandbox` ([Run code in OpenSandbox](/deploy/configure/xtm-one/#run-code-in-opensandbox)).

## What persists, and what does not

| | Kept between calls | Note |
| --- | --- | --- |
| Files under `workspace/` | Yes | The directory `workspace/` of the code's working directory; its absolute path is in the `WORKSPACE_DIR` variable of the sandbox |
| Packages installed into `workspace/.venv` | Yes | Only when an administrator allowed them: see [Packages](#packages) |
| Variables and imports, by default | No | Every call runs in a fresh, isolated process |
| Variables and imports, with `session=true` | While the kernel lives | See [Keep variables between calls](#keep-variables-between-calls) |
| Files written elsewhere in the working directory | No | They become downloadable files of the conversation |
| `attachments/` | No | The conversation's files, copied in for the call |

::screenshot{id=xtm-one-sandbox-workspace-code-run alt="Night shift triage answering Paul Garnier after running code in its sandbox: 2 of the 4 events match the Sigma rule, on FD-PAR-01 and FD-PAR-03, and the rule velvet_harbor_loader.yml handed back from the workspace as a file card."}

Every call stays isolated: by default, the sandbox has no network access and holds no credential, and the workspace only ever holds the files of its own conversation or run. An administrator can open the network to the code: some domains with `OPENSANDBOX_NETWORK_ALLOW` or the internet with `CODE_INTERPRETER_OPEN_EGRESS` on OpenSandbox, or network modules with `CODE_INTERPRETER_EXTRA_ALLOWED_MODULES`. Each result starts with a line saying how the call ran, whether the workspace was mounted, and which files were added, changed or removed; the agent also sees what the workspace holds before each call.

Another agent it consults begins with its own empty workspace: a `workspace/` path of the conversation means nothing there. A background task the agent starts with `spawn_background_task` also begins with its own workspace, empty except for the files and directories the agent names in `workspace_paths`: they are copied into the task's workspace at the same paths before it starts, and the task's writes stay in its copy. The agent names at most 50 paths, and a copy brings at most 2,000 files and 200 MB; it never replaces a file the task's workspace already holds, so a task that resumes keeps what it wrote. The task is told which files it received, which paths were not found, and which files were left out past the limit. A copy that fails says so to the task, which still runs. A one-off instruction the agent schedules from a chat is the exception: when it runs, it reads and writes that chat's workspace, as long as the chat still exists, and so does a one-off that run schedules in turn. A one-off scheduled with no chat behind it, by an assignment run for example, starts with an empty workspace of its own; see [Schedule work on the files of a chat](/xtm-one/use/work-items/#schedule-work-on-the-files-of-a-chat). To hand a file to a task that has its own workspace, the agent turns it into a file of the conversation with `sandbox_get_file` and passes that file, attaches it to the work item, or puts the text in the task. A tool that reads a path only another of your workspaces holds refuses, and says which one holds it.

## Bring content in, and out

Reading a whole repository through the conversation costs every file twice: once when the tool returns it, once when the agent writes it into code. The agent can send content straight to the workspace instead:

| Tool | What it does |
| --- | --- |
| `to_workspace_path` | An option of the tools that fetch a file or text (reading a file, web fetch, the GitHub file tools, the download tools of integrations, the read operations of an integration connected from an OpenAPI document): the content is written to the workspace on the server, and the agent gets back its path, size and SHA-256 instead of the content. No copy is left among the conversation's files, except a file the conversation already held |
| `sandbox_put_file` | Copies a file of the conversation (an upload, a download, a generated file) into the workspace |
| `materialize_repository` | Checks a repository out into the workspace through a connected integration (GitHub), with that integration's credential and repository scope: a branch, a tag or a commit, and optionally some paths (`sub_paths`). The files are written without any credential, and without a `.git` directory unless the agent asks for the history; see [Work on a checkout](#work-on-a-checkout) |
| `sandbox_get_file` | Turns a workspace file into a file of the conversation, which the agent hands to you or to another tool |
| `workspace_path` | An option of the tools that send a file elsewhere, in place of a file of the conversation: the GitHub commit tools, `upload_google_drive_file`, `upload_microsoft_drive_file` (OneDrive or SharePoint), `send_microsoft_chat_file` and `send_microsoft_channel_file` (Microsoft Teams). The file is read from the workspace on the server and sent, without creating a file of the conversation |
| `sandbox_list_files`, `sandbox_move_files`, `sandbox_remove_files` | List, move and rename, and clean the workspace |

A PDF or an Office document (PDF, DOCX, PPTX, XLSX, XLS) fetched with `to_workspace_path` also lands as its text, in a `.txt` file next to it; with a path that ends in `.txt`, only the text is written. A scan without a text layer lands as the file alone, and the answer says so.

When tool approvals are on for the agent, `materialize_repository`, `sandbox_checkout_diff` and `sandbox_checkout_rebase` ask for approval like the download tools they use. `sandbox_list_files`, `sandbox_put_file`, `sandbox_get_file` and `sandbox_remove_files` run without approval by default, like the code interpreter. Every other `sandbox_*` tool asks for approval of its own: the reading and editing tools, `sandbox_run_command` and the service tools.

## Read and change files without copying them into the conversation

The code interpreter can do anything with a file, but a script that prints a file back costs it in the conversation. The agent reads and changes the workspace with tools that answer only what it asked for:

| Tool | What it does |
| --- | --- |
| `sandbox_outline` | Lists the classes, functions and methods of a source file (the headings of a Markdown file), with their line numbers |
| `sandbox_read_file`, `sandbox_read_symbol` | Read a window of lines, or one definition whole by its name |
| `sandbox_grep` | Searches the workspace and answers the matching lines |
| `sandbox_edit_file` | Replaces exact text, or a range of lines, in one file; all the edits of a call apply or none does, and the answer is the diff |
| `sandbox_write_file` | Writes a new file; it refuses a path that exists, unless the agent asks to overwrite it |
| `sandbox_replace_in_files` | Replaces a regular expression across files, all or nothing, with a dry run to preview |
| `sandbox_apply_patch` | Applies a unified diff to a checkout |
| `sandbox_diff_files` | Compares two files, or merges three, with conflict markers where both sides changed the same lines |
| `sandbox_json_keys` | Sets, renames, removes or reads keys across translation catalogs (JSON), each file kept in its layout |
| `sandbox_codemod` | Runs a transform module of the workspace over the files of a path or of globs, all or nothing, with a dry run to preview. It runs in the checkout's own codemod check, on OpenSandbox only: see [Run a codemod over a checkout](#run-a-codemod-over-a-checkout) |
| `sandbox_playwright_trace` | Reads a Playwright `trace.zip`, such as a CI artifact: the failing action, its call log, console errors and requests |

## Work on a checkout

`materialize_repository` writes a record, `.xtm-checkout`, in the checkout's directory: the repository, the ref, the commit and the hash of every file. From it, the agent works on the checkout as on a clone, even with no `.git` directory:

- `sandbox_checkout_status` lists the files changed, added or removed since the checkout, like `git status`. The agent reads it before a commit, and first after a resumed run.
- `sandbox_checkout_diff` shows those changes as a unified diff, like `git diff`.
- `sandbox_checkout_rebase` moves the checkout onto a new ref, for instance when `main` moved or a pull request conflicts, without losing its edits: lines changed on both sides are written between conflict markers, and the answer lists the files in conflict. A narrow checkout keeps its paths through the rebase: it is never widened to more of the repository.
- `materialize_repository` with `add_paths` grows a narrow checkout with more paths of the same commit, and keeps the edits already made.
- `create_github_commit` with `from_checkout` commits exactly what changed in the checkout, the same set `sandbox_checkout_status` lists.

### Give a checkout its git history

A checkout carries no git history by default, so `git log` or `git merge-base` finds nothing. With `history=true`, `materialize_repository` also writes the repository's history into the checkout, as one file, `.xtm-history.bundle`: every branch as `origin/<branch>`, every tag, and the checked-out commit. The server fetches it with the integration's credential; the sandbox stays offline, and no credential is written.

Every command `sandbox_run_command` runs under that checkout, in an image that has `git`, then sees a git repository: `HEAD` on the checked-out branch, or on the commit for a tag or a commit, with `origin/HEAD` on the default branch. The agent can run `git log`, `git merge-base origin/main HEAD`, `git show <ref>:<path>` or `git switch -c`. The `.git` directory exists in the command's container only: it never becomes a file of the workspace, and the bundle is never a change of the checkout, so `sandbox_checkout_status` and `create_github_commit` ignore both. Git ignores file modes there: a checkout does not keep the executable bit, and a commit from it never changes a mode. A command that runs on an image without `git` gets no `.git`, and its answer says the history was not built, as does the answer of a command whose image could not read the bundle. A command of the agent's own, when an administrator allowed one with `CODE_INTERPRETER_COMMAND_ALLOW_ARGV`, runs on the first configured image that has its program, such as `git` or `mvn`. An image without Python cannot receive the workspace, so it is passed over too. The answer names the image that runs the command, and why each image before it was passed over.

The GitHub integration adds the history. The checkout is written without it, and the answer says why, when the integration cannot add it, when it goes through a relay group, when the fetch fails, or when the bundle would exceed 512 MB. A later checkout at the same path without `history=true` removes the bundle an earlier one left.

## Run the repository's checks

When XTM One runs its sandbox on OpenSandbox, `sandbox_run_command` runs a checkout's checks: its tests, linters and builds. It reads them from the repository's CI workflows (`.github/workflows`), its manifests and its `Makefile`; called without a check, it lists them. Each check runs in a container of its image, with no credential and no network beyond the domains of `OPENSANDBOX_NETWORK_ALLOW` and the package mirror of `SANDBOX_REGISTRY_MIRROR_URL`, when an administrator set them. Through the mirror the module ships, a Java project also installs the libraries Maven Central does not publish, such as `org.opensaml` 5.x, from the Shibboleth repository: see [Install packages in the sandbox through a mirror](/deploy/configure/xtm-one/#install-packages-in-the-sandbox-through-a-mirror). A call can set variables for the check with `env`, such as a placeholder for a secret its CI reads; two calls of one check that differ only by their `env` are two runs, each with its own result. The run's `run.json`, in `.xtm/runs/<run_id>/`, names the variables the call set, never their values. With `affected=true`, it runs only the tests the changes touch. A declared check takes up to 600 seconds unless it sets its own `timeout`, a check read from the repository 600 to 1800 seconds by its kind. No check runs past `CODE_INTERPRETER_COMMAND_MAX_SECONDS`, 30 minutes by default, nor past an hour. A command still running when the call ends answers `running` with a `run_id`, which the agent checks again later, or stops.

A check whose container goes away while it runs (a deploy of the sandbox server, a drained node) is lost, and `sandbox_run_command` starts it again once in a new container when the agent next checks its `run_id`. While a check runs, XTM One copies the end of its output, and the report it has written so far, into its run directory of the workspace, `.xtm/runs/<run_id>/`, every 30 seconds and each time a call answers `running`. The answer about a lost check names the lost run, its cause, and that output. When `OPENSANDBOX_K8S_NAMESPACE` is set, XTM One reads the cause from the check's pod first: Kubernetes restarts a container killed out of memory in place, and only the pod says so, with the container's memory limit and how many times it restarted. Otherwise, the cause is the one the sandbox server gives, when it gives one. A check lost because it ran out of memory is not started again, since a container with the same memory limit would be killed the same way: the answer says so, and the agent runs fewer tests, declares the memory the check needs (`memory`, below), or lets the repository's CI check. A check that was itself started again after a loss, and is lost in turn within an hour of its start, is not started a third time: the answer says so, with its output and the cause, and the agent runs it again later, runs fewer tests, or lets the repository's CI check.

A repository can declare its checks in `.xtm-one/checks.toml`, which then replaces what is read from its files, except the workflow lint (`actions-lint`): it is still added when the repository holds a workflow and declares no check of that name. For example:

```toml
[check.backend-unit]
argv = ["python", "-m", "pytest", "-m", "not integration", "-q", "--junitxml=.xtm/pytest.xml"]
cwd = "backend"
timeout = 1800
image = "python"
memory = "8Gi"
report = "junit"
report_path = ".xtm/pytest.xml"
```

`image` names a key of `OPENSANDBOX_IMAGES`, such as `python` or `nodejs`; `report` is `junit`, `sarif` or `lines`, read from `report_path`, relative to `cwd`. `memory`, a Kubernetes quantity such as `"8Gi"` or `"512Mi"`, is the memory the check's container is created with, in place of the image key's `SANDBOX_RAM`: a container the workspace already holds with less is replaced by a new one, unless a run still uses it. A check's command gets three quarters of its container's memory, when that comes to at least 256 MiB: a Node.js program as its heap (`--max-old-space-size`, added to `NODE_OPTIONS`), a Go program as its soft memory limit (`GOMEMLIMIT`). A check whose `env` table already names a heap size in `NODE_OPTIONS`, or sets `GOMEMLIMIT`, keeps its own value. The pre-started pods of a pool bound to the image key (`OPENSANDBOX_K8S_POOL_NAMES`) keep the pool's own size: when it is smaller, the check is refused before it starts, and the answer names both figures. XTM One reads the pool's size in the namespace of `OPENSANDBOX_K8S_NAMESPACE`; when it cannot, the check starts. An agent runs only the checks listed this way, declared or read from the repository, and the built-in `script` check, which runs one workspace file (`.py`, `.js`, `.mjs`, `.cjs`, `.ts`, `.mts`) with the interpreter its extension names. A command of its own is refused unless an administrator allowed it with `CODE_INTERPRETER_COMMAND_ALLOW_ARGV`.

The same file declares the services the repository can start, under `[service.<name>]`, such as a development server. `sandbox_start_service` starts one, waits until it is ready, and answers a `preview_url` the agent opens with the browser tool or `web_fetch`; `sandbox_service_status`, `sandbox_service_logs` and `sandbox_stop_service` follow it. A service stops an hour after the agent last followed it, by default: each `sandbox_service_status` or `sandbox_service_logs` call renews that lifetime, and a service can ask for at most 4 hours.

## Run the repository's hooks on every edit

A repository can run its own checks around every edit an agent makes to a checkout: a formatter, a linter, a rule that refuses changes to a generated file. These edit hooks run when XTM One runs its sandbox on OpenSandbox, around the writes of `sandbox_write_file`, `sandbox_edit_file`, `sandbox_replace_in_files` and `sandbox_apply_patch`:

- A `pre_edit` hook runs before the write. When it refuses, nothing is written, and the answer gives the hook's reason.
- A `post_edit` hook runs after the write. What it reports comes back in the tool's answer, so the agent fixes it at the next call.

A repository declares its hooks in `.xtm-one/checks.toml`, under `[hook.<name>]`: `event` (`pre_edit` or `post_edit`), `argv`, and optionally `cwd`, `image`, `timeout`, `globs` (the repository paths it applies to), `matcher` (a regular expression on the edit's kind, `Write` or `Edit`) and `env`. `image` names a key of `OPENSANDBOX_IMAGES`. A hook without `image` runs on the first image `OPENSANDBOX_IMAGES` holds for the program its command starts with:

| The command starts with | Images tried, in order |
| --- | --- |
| `python`, `python3`, `uv`, `uvx`, `pip`, `pytest` | `toolchain-python`, `python-dev`, `python` |
| `node`, `npx`, `npm`, `yarn`, `pnpm` | `toolchain-node`, `nodejs-dev`, `nodejs` |
| `java`, `mvn`, `gradle` | `toolchain-jvm` |
| `cargo` | `toolchain-rust` |
| `dbt` | `toolchain-dbt`, `toolchain-python` |
| Any other program, such as `bash`, `sh` or a script path | `toolchain-python`, `toolchain-node`, `python-dev`, `nodejs-dev`, `nodejs`: images with a full shell |

With none of them configured, the hook runs on `python`. For example, a hook that refuses edits to generated files:

```toml
[hook.protect-generated]
event = "pre_edit"
argv = ["python", "tools/refuse_generated.py"]
globs = ["frontend/src/generated/*"]
timeout = 30
```

XTM One also reads the Claude Code hooks a repository carries: the `PreToolUse` and `PostToolUse` command hooks of `.claude/settings.json`, and those of the local plugins its `.claude-plugin/marketplace.json` names and the settings enable. `[hooks]` with `claude = false` in `.xtm-one/checks.toml` turns that reading off. A hook follows the Claude Code protocol: it reads the edit as JSON on its standard input; an exit code of 2, or a `deny` or `block` decision, refuses a `pre_edit` edit; an exit code of 2 or a `block` decision reports the findings of a `post_edit` one.

A hook takes 60 seconds unless it sets its own `timeout`, at most 300 seconds, and never more than `CODE_INTERPRETER_COMMAND_MAX_SECONDS`. `.xtm-one/checks.toml` declares at most 16 hooks, and one call runs hooks on 20 of its files at most: the answer names the files left unchecked. A hook that cannot decide (it fails to start, runs past its timeout, exits with another code, or names an image the platform does not have) never stops the edit: the edit goes on, and the answer says which hook did not decide.

## Run a codemod over a checkout

`sandbox_codemod` applies one change to many files of a checkout when a regular expression cannot express it: an import list, an enclosing element, a ternary rewritten. The agent writes a transform module in the workspace, and the tool runs it in a codemod check the checkout declares in `.xtm-one/checks.toml`: a check whose name ends with `codemod`, which runs the repository's own runner on its image, with its parser. Like every check, it runs on OpenSandbox only.

- A JavaScript transform's default export takes `{path, source, parse}`. A Python transform defines `transform(path, source, parse)`. Both return the new text, or `null` (`None` in Python) to leave a file unchanged.
- The agent names the files with a `path_prefix` or `include_globs`: at most 2,000 files selected, and 500 changed in one call.
- The write is all or nothing. When the transform throws, or a changed file no longer parses, nothing is written and the answer names each file. Otherwise, the answer gives a diffstat per file and the diffs; `dry_run=true` previews them.

A checkout with a single codemod check needs nothing more. A repository with several runners says in each codemod check which transforms it takes, by extension, and which files it parses; the tool then picks the check by the transform's extension, or the agent names one with `check`. When a code interpreter call writes at least 5 files of a checkout that a codemod check parses, its answer points the agent to `sandbox_codemod`.

```toml
[check.backend-codemod]
argv = ["python", "tools/codemod_runner.py"]
cwd = "backend"
image = "python"
codemod = { transforms = [".py"], files = ["**/*.py"] }
```

## Keep variables between calls

With `session=true`, the code runs in the conversation's kernel, a long-lived Python process where variables and imports persist from one such call to the next; `reset=true` starts a new kernel. The kernel ends, and its variables with it, after 15 minutes without use by default, when a cell runs past the call's timeout, or when the call reaches another server process. Without OpenSandbox, a server process also keeps at most 8 kernels by default, and stops the least recently used to start another. Files under `workspace/` stay in every case: keep in a file what a later step must not lose.

On OpenSandbox, a cell that cannot be handed to the kernel's container is answered at once and never sent again, since it may have effects. The answer says that the code did not run, or, when the cell was written but could not be announced to the kernel, that it most likely did not run and that its effects need checking before it runs again.

## Packages

When an administrator has set a package allow-list (`CODE_INTERPRETER_PACKAGE_ALLOWLIST`), the agent can ask for packages with `packages=["name==version"]`. The server downloads them from the configured index, checks each one against the index's SHA-256, and installs them into `workspace/.venv`, where they stay. The sandbox itself stays offline. Only listed packages and their listed dependencies are installed; the result names what was installed and what was not, and why.

## Limits and clean-up

- A workspace holds at most 2 GB and 20,000 files by default. A call that would go past either keeps nothing it wrote under `workspace/` that time, and says so: remove files and run it again.
- When a checkout would go past these limits, the clean checkouts of a deleted branch, of an earlier run that ended, or untouched for 24 hours are removed first; with `prune_clean_checkouts`, every other clean checkout too. A checkout with a change is never removed.
- A conversation's workspace is deleted when the conversation is archived or deleted, and after 7 days without use.
- An assignment run's workspace is deleted as soon as the run ends (completed, failed, skipped or cancelled) or is deleted, unless the run worked on a work item still open: the next run of that work item, by the same agent for the same person, then takes over the workspace and goes on from its files. It is deleted once the work item is done, cancelled or deleted, or after 24 hours without use.
- A run that is not over loses its workspace after 24 hours without use, or after 7 days while it waits for a person.

An administrator changes these limits, the idle times, the kernel timeout and the allow-list in the **Code interpreter sandbox workspace** section of the [configuration reference](/reference/xtm-one/configuration/).

## When a turn is interrupted

A restart, an update or a recycled worker can stop the server while an agent works. The tool calls the turn completed are kept, and the workspace stays as the turn left it. Once XTM One is back, the turn resumes by itself: it receives those calls and their results, with a note naming the last completed call and what the workspace holds, and the agent goes on from there. The resumed turn counts toward the same quota as the turn it continues. It stops resuming by itself after 3 cuts in a row without progress, 12 hours after the first cut, or 100 cuts in all. A turn stopped for another reason, such as a crash, waits for you: **Resume**, or any message, goes on the same way. See [Get answers from an agent in the chat](/xtm-one/use/chat/#when-an-answer-takes-long-or-stops).

:::example[Test a Sigma rule against the night's logs]
Hélène Marchetti has switched off **Disable the code interpreter** for Grand Meridian Hotels. Sophie Laurent gives **Night shift triage** the **Code Interpreter** built-in tool and the skill **Write a Sigma rule**. On 12 April 2026, Paul Garnier attaches the EDR export `edr-PAR-FD-03-night.jsonl` (180 MB) and asks:

> Write a Sigma rule for the PowerShell loader Velvet Harbor used, then test it against this export and tell me how many events match.

The agent copies the export into the workspace with `sandbox_put_file`, writes the rule to `workspace/velvet_harbor_loader.yml`, and runs three calls: one to parse the export into `workspace/events.parquet`, one to apply the rule, one to count the matches per host. The second call fails on a field name; the third reuses the parsed file instead of parsing 180 MB again. The agent then hands the rule back with `sandbox_get_file`: `velvet_harbor_loader.yml` appears as a card under its answer, and in :menu[Work > Files].
:::

## What's next

- [Find the files agents created and received](/xtm-one/use/files/), where the files an agent hands back are listed.
- [Teach agents a procedure with skills](/xtm-one/build/skills/), to give an agent the procedure behind its code.
- [Connect agents to your tools with integrations](/xtm-one/build/integrations/), to connect the GitHub integration a checkout comes from.
- [Set what one agent run may spend](/xtm-one/use/run-budgets/), to bound a run that runs a lot of code.
