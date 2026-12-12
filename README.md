# Svatantra for macOS

**Svatantra** is a multi-agent coding orchestrator for macOS. Point it at any project folder, describe a goal, and Svatantra coordinates frontier coding agents (**Claude Code**, **Codex**, and optionally **Gemini**) to plan, design, implement, test, evaluate, and review changes directly in your workspace, using **your own accounts and credentials**.

---

## What's new in 1.7.0

This maintenance build keeps the 1.6.0 workflows and settings. It separates provider integrations, task checks and app screens, improves cleanup after commands, and keeps the app and engine version numbers in sync.

### Earlier in 1.6.0

- **Command Palette (`⌘K`) and full keyboard navigation.** Jump across screens (`⌘1`–`⌘7`), projects, active and recent runs, project files, and actions from anywhere. Navigate back and forward (`⌘[` / `⌘]`), cycle or close Workspace tabs (`⇧⌘[` / `⇧⌘]`, `⌘W`), toggle the sidebar (`⌘\`), toggle the run inspector (`⌥⌘I`), and focus sidebar search (`⌘/`).
- **Upgraded Run supervision.** Pending decision cards pin above the composer so approvals and countdowns never scroll out of reach. Search the live stream, collapse or expand all tool calls at once, switch between concurrent project runs from the top bar, stop an individual agent directly from the Run screen, and see a visual token budget bar in the run header.
- **Smarter Composer.** Switch clearly between steering a live run and queueing a follow-up goal, attach project files with the `@file` picker or drag-and-drop, and start faster from quick-start templates on the empty Run screen.
- **Unified & split diffs, syntax highlighting, and interactive Change Story.** Inspect code and per-task diffs with syntax highlighting, line numbers, Unified or Side-by-Side Split mode, and hunk jumping. Compare before/after screenshots with a draggable Slider curtain or Split view. Expand **Docs** (BRD, Plan, Architecture, Report) into a wide reader and approve plans directly from the Docs tab.
- **Dashboard, History, Analytics, and Settings polish.** First-run onboarding checklist and quick actions on project cards, drag-and-drop folders to add projects, resizable sidebar and automations panels, collapsible sidebar plan usage, sortable **Run history** with a Tokens column and context menu, **Swift Charts** in Analytics (runs by day, token and cache trends, pass rate by task kind), scannable **QR code** for Phone view, visual role pipeline in Settings, and consistent theming across terminals, diffs, and panels.

Earlier in 1.5.0:
- **Checks verified before coding.** The planner writes acceptance checks and criteria before any code exists, and sometimes gets an expected value wrong (a miscounted average, an off-by-one). A second agent, not the planner, now recomputes every expected value step by step and corrects wrong ones before a coder starts.
- **Token limit per run** (Settings › Providers › Limits per run): you are warned at 80%. At the limit a run at full autonomy stops and keeps its accepted work; below that you are asked whether to raise the limit by half.
- **Live token use** in the run header: tokens so far, the estimate from this project's earlier runs, and the limit. It turns orange past 80% of the limit or well over the estimate.
- **Readable run reports.** Tables in the **Docs** tab (time and tokens, each agent, each task, the checks) are drawn as tables instead of raw Markdown.
- **Settings in the app's theme.** The Settings window uses the same background, accent colour and muted notes as the rest of the app.

Earlier in 1.4.0:
- **Tests before code.** Before each task is coded, the tester writes its tests from the approved BRD and the task's criteria. The coder makes them pass and may not weaken them (Settings › Lessons › Tests first, on by default).
- **Wrong checks are caught.** When the tests pass but the same acceptance check keeps failing, an evaluator works out the right answer from the requirements. A check that was itself wrong is corrected or dropped, instead of throwing away correct code.
- **Visual check.** Before and after screenshots are compared for broken layouts, overlaps, missing content and error screens. Problems show on the change story, and below full autonomy you are asked whether to fix them.
- **Smarter use of coders.** Each task goes to the coder that does that kind of work best in the project (UI, tests, refactors and so on), and with a single coder, independent tasks are coded while others are being checked.
- **Run report.** Every run ends with a report in the **Docs** tab: time and tokens against the estimate, each agent's share, each task's attempts, what the checks found, and which savings came into play.
- **Measured, not guessed.** A fixed benchmark covers 10 goals with hidden acceptance tests.

Earlier in 1.3.0: questions plus a BRD, implementation plan and architecture before coding, a cached repo map, lighter starts and evaluations, a security gate, flaky-test handling, memory of similar tasks, and the MCP server. In 1.2.0: pull requests after pushing, stopping a single agent, several runs at once, ACP agents, model lists read from the CLIs, rewinding and compacting Codex conversations on retries, and a read-only phone view. In 1.1.0: notes you send during a run reach the agent in its current turn, plan usage is read without spending a model call, and agent sessions no longer load your own MCP servers and settings.

---

## Features at a glance

**Plan before code**
- The planner can ask up to three product questions, then writes a **BRD**, an **implementation plan** and an **architecture** note into the run's **Docs** tab. At L1–L3 the run waits for **Approve and start**, **Revise with comment** or **Stop run**; at L4 they are shared up front and the run keeps going.
- Each task's tests are written from the approved requirements before it is coded, and the expected values in the acceptance checks are verified by a second agent before anyone codes against them.

**Each role on the agent that suits it**
- By default Claude Code plans and evaluates, Codex codes, Gemini reviews by reading only, and the tester is always the agent that did not write the code. Every role's agent, model and effort can be changed, and any ACP agent (OpenCode, Goose, Kiro, Gemini CLI) can take roles you assign.
- When an agent is signed out or at its 5-hour or weekly limit, its roles move to another signed-in agent, or the run waits for the earliest reset. Live plan usage for each agent sits in the sidebar.

**Building**
- Independent tasks run in parallel git worktrees that reuse your installed dependencies; on hard tasks Codex and Claude Code can both code and the better passing version is kept.
- Tasks go to the coder that does that kind of work best in the project, and with a single coder the next independent task is coded while the current one is checked.
- A cached repo map, low-effort starts for small tasks, light evaluation from the diff and related tests first keep token use down. A token limit per run and a live token meter keep it visible.

**Proof before acceptance**
- New tests must fail on the code from before the task, or they are sent back.
- Deterministic gates: the build and tests, protected test scripts and dependencies, a deletion gate against rewrites that drop code, a removed-call gate, linters and a security gate on added lines. Flaky tests are rerun, and failures that already happened before the task don't count against it.
- A hands-on evaluator checks every acceptance criterion with commands or a headless browser (Playwright), with evidence for each. An independent reviewer follows, and review comments are reproduced as failing tests before a coder has to act on them.
- Before and after screenshots are compared for broken layouts, and a check that keeps failing while the tests pass is audited against the requirements.

**Steering and reviewing**
- Every agent streams live. Notes you send reach the working agent in its current turn; you can stop one agent or a whole run, queue goals, or dictate a goal by voice.
- Each run ends with a **Change Story** (before/after screenshots), a **run report**, and **Review changes**, **Continue with a new instruction** and **Undo run**. Built-in terminal tabs and a diff view are there when you want to look closer.

**Safe by construction**
- Runs edit your working copy and leave changes uncommitted; a snapshot taken before the run makes **Undo run** clean. At full autonomy a run can push a `svatantra/*` branch and open a pull request, but never merges.
- Agent commands run in a macOS sandbox that blocks credentials (`~/.ssh`, `~/.aws`, keychains) behind a local proxy that allows only package registries and the project's git host. Each run has limits on time, agents and, optionally, tokens.

**Beyond a single run**
- **Lessons** learned from rejected work are given to later runs on the same project.
- **Run history** and **Analytics** (pass rates, run time, tokens and prompt-cache use per agent).
- **Automations**: scheduled web-only tasks with no access to your projects, which notify you only when something changes.
- An **MCP server** so Claude Code or Codex can start and steer runs, several runs at once across projects, and a read-only **phone view**.

---

## Requirements

- **macOS 15 (Sequoia) or later** on **Apple Silicon** (M1 / M2 / M3 / M4)
- **Git** (Xcode Command Line Tools: `xcode-select --install`)
- **At least one frontier coding agent CLI** signed in with your own subscription or API key:
  - **Claude Code** (Claude Pro / Max subscription or Anthropic API key)
  - **Codex CLI** (ChatGPT Plus / Pro subscription or OpenAI API key)
  - **Gemini / Antigravity CLI** *(optional, used for independent read-only code review)*
- *Optional:* the **GitHub CLI** (`gh`, signed in) for pull requests after pushing, and **Node** with **Chrome** for browser checks on web apps.

> You do **not** need Python, `uv`, or any external runtime, Svatantra ships as a self-contained macOS app.

---

## Install

1. Download **`Svatantra-1.7.0.dmg`** from this repository (or Releases).
2. Open `Svatantra-1.7.0.dmg` and drag **Svatantra.app** into **Applications**.
3. **First launch (macOS Gatekeeper):** Because this preview build is not notarized with an Apple Developer certificate yet, macOS may say the app cannot be verified on first launch. Clear the quarantine flag once in Terminal:
   ```bash
   xattr -dr com.apple.quarantine /Applications/Svatantra.app
   ```
   Or right-click **Svatantra.app** in Applications → **Open** (or **System Settings → Privacy & Security → Open Anyway**).

---

## Connect Your Own Credentials

Svatantra **never asks for, reads, or stores your passwords or API keys**. It runs the official provider CLIs locally using your own sign-in sessions and plan allowances.

Install and sign in to at least one provider (having both **Claude Code** and **Codex** enables independent evaluation/review and automatic fallback when one hits a rate limit):

### 1. Claude Code (Anthropic)
```bash
curl -fsSL https://claude.ai/install.sh | bash
claude
# Inside Claude Code, run: /login
```

### 2. Codex (OpenAI)
```bash
npm install -g @openai/codex
codex login
```
*(If you already have the ChatGPT macOS app installed, Svatantra also detects its bundled Codex CLI automatically.)*

### 3. Gemini via Antigravity CLI *(optional)*
If you have the `agy` CLI installed and signed in with your Google AI plan, Svatantra automatically detects it for independent read-only reviews.

> **Tip:** You can also open **Svatantra → Settings (`⌘,`) → Providers** to check detected CLIs, install missing ones in the built-in terminal, sign in, and pick default models and reasoning effort per role.

---

## Quick Start

1. Open **Svatantra** from Applications.
2. Click **Add project** (`⌘O`) and select any local project folder.
3. Describe your goal in the composer and press **Run** (`⌘↩`).
4. Watch agents plan, code, test, evaluate, and review live:
   - Changes are written directly to your working copy (uncommitted) so you can inspect every diff.
   - A safety snapshot is taken before every run, click **Undo run** anytime to revert cleanly.
   - Switch between **Light** and **Dark** appearance with `⇧⌘L`.
5. At L1–L3, read the BRD, plan and architecture in the **Docs** tab and choose **Approve and start** (L4, the default, shares them and keeps going).
6. When the run finishes, read its report in the **Docs** tab, then **Review changes**, **Continue with a new instruction**, or **Undo run**.

---

## Settings

Open **Svatantra → Settings** (`⌘,`). Settings are saved automatically and apply to the next run. There are five tabs.

### Providers

| Option | What it does |
|---|---|
| **Online coding agents** | Lists each agent CLI Svatantra found (Claude Code, Codex, Gemini), where it is, and whether it is ready, signed out, or at its plan limit. **Install in terminal** and **Open terminal to sign in** open the built-in terminal with the right command; **I've signed in** clears a sign-in warning. |
| **Default models** | The model and reasoning effort each agent uses unless a role picks its own. **Set in CLI** leaves the choice to the agent's own settings. Codex's model list comes from the Codex CLI, so new models appear without an app update. Higher effort thinks longer and uses more of your plan. |
| **Other agent (ACP)** | Adds one more agent that speaks the Agent Client Protocol, for example OpenCode (`opencode acp`), Kiro (`kiro-cli acp`), Goose (`goose acp`), Gemini CLI (`gemini --acp`) or Antigravity (`agy acp`). Pick one from **Known agents** or type the command, give it a name, and **Save**. It then appears under **Agents**, where you can give it roles; it never takes a role on its own. It may always read files, may edit only in coding roles, and at L1 its commands and edits come to you for approval. |
| **Phone view** | **Serve a read-only view of the runs** shows each run's progress, working agents, tasks and the decisions waiting for you, live, in any browser. It cannot change anything; answer decisions on the Mac. Prompts and tool output are not sent. By default it is reachable from this Mac only; **Reachable from other devices** opens it to your Wi-Fi or Tailscale network (plain HTTP, so prefer Tailscale on shared networks). **Copy link** copies a link that contains a secret; **New link** makes earlier links stop working. |
| **Limits per run** | **Run time limit**: 1–24 hours (default 8). **Agents at once**: 1–3, at most one per agent. **Token limit**: none (default) or 0.5M–20M tokens per run; a warning at 80%, and at the limit the run stops (L4) or asks whether to raise it by half (L1–L3). Spending stays within your plans; there is no dollar cap. |
| **Check again** | Looks for the CLIs again, for example after installing one. |

### Agents

Each role in a run can be given its own agent, model and effort. Under each role you can see which agent it falls back to when its own is not installed, signed out, or at its plan limit.

| Role | Default agent | Falls back to | Notes |
|---|---|---|---|
| **Planner** | Claude Code | Codex | Reads only while planning. |
| **Designer** | Claude Code | Codex | |
| **Coder** | Codex | Claude Code | A coder that keeps failing a task hands it to the other coder for one attempt; on hard tasks both may code and the better version is kept. |
| **Tester** | Codex | Claude Code | Always runs on the agent that did not write the code. |
| **Evaluator** | Claude Code | Codex | Builds and runs the app to check each task. |
| **Reviewer** | Gemini | Codex, then Claude Code | Gemini reviews by reading only, so the hands-on final review runs on Codex. Gemini is skipped when under 15% of its plan is left. |
| **Commit message** | Claude Code | Codex | |

- A role's own model applies only on its own agent; on a fallback agent it uses that agent's default model from **Providers**.
- **Pick the coder from each project's history**: uses whichever agent has clearly passed tasks on the first try more often in that project (at least 5 tasks each and 15 points apart). Otherwise the coder above is used.
- **Reset to approved mapping** restores the defaults in the table.

### Autonomy

How much Svatantra does without asking you. The default is **L4**.

| Level | What happens |
|---|---|
| **L1 Supervised** | You answer the planner's questions and approve the BRD, implementation plan and architecture before any code is written. After that you approve every decision and every command an agent wants to run (shown as Allow/Deny cards; the agent waits, and its time limit pauses). File edits inside the project are not asked about. |
| **L2 Guarded** | You answer the planner's questions and approve the BRD, plan and architecture before coding, then the decisions; agents run commands on their own within the guards below. |
| **L3 Autonomous** | You answer the planner's questions and approve the BRD, plan and architecture before coding. After that everything runs on its own except the steps that always need you (for example a broken environment or open review comments). Nothing is pushed. |
| **L4 Fully autonomous** | No prompts: the planner's questions take its recommended answers, and the BRD, plan and architecture are shared up front (Docs tab) without waiting for review. Then from the goal to a pushed branch; questions that would wait at lower levels take their default after a short countdown. |

- **Before coding, at every level**, the planner writes three documents, saved in the run's folder (`.svatantra/runs/<run>/`) and shown in the run's **Docs** tab: **BRD.md** (goal, scope, testable requirements, success criteria, assumptions and risks), **IMPLEMENTATION_PLAN.md** (the tasks, files, design notes, done-when criteria and checks) and **ARCHITECTURE.md** (components, data flow, key decisions with the alternatives rejected, dependencies). It may also ask up to three questions about product decisions the code cannot settle; at L1–L3 you can choose another answer and it re-plans. At L1–L3 the run waits until you choose **Approve and start**, **Revise with comment** or **Stop run**.
- **Open a pull request after pushing** (on by default): at L4, once a run's branch is pushed, Svatantra opens a pull request against the branch the run started from, using the GitHub CLI (`gh`) if it is installed and signed in. The description lists the goal, each task, the checks run and the review.
- **Guards in fully autonomous mode**, enforced by the engine:
  - Blocked outright: `sudo`, deleting outside the project, disk and system tools, credential files.
  - Pushes only `svatantra/*` branches; no force-push or merge.
  - Pushes only when tests, the evaluator and the reviewer all pass.
  - Agent shell commands reach package registries and the project's git host only.
  - Per-run limits on time and number of agents.

### Lessons

Pick a project to see the lessons Svatantra wrote down after runs in which something was rejected. Every agent gets them in later runs on that project (up to 30).

- Edit, delete, or **Add lesson**, then **Save** (`⌘S`). One sentence each works best.
- **Keep lessons in the repository (LESSONS.md)**: on, the file sits at the project root so it can be committed and shared; off, it stays in `.svatantra/`, which git ignores.
- **Commit the BRD, plan and architecture with the run**: once approved, they are also saved under `docs/svatantra/<date>-<goal>/` and committed before the first task, so the branch and its pull request carry them. Off by default (they stay in `.svatantra/runs/<run>/` and the run's **Docs** tab).
- **Write each task's tests from the requirements before coding**: before a task is coded, the tester writes its tests from the approved BRD and the task's criteria, through the interface the plan names. They fail at first; the coder makes them pass and is told not to weaken them, and the evaluator sees any change it made to them. Needs a test command. On by default.

### About

Shows the app's version and build.

### Use Svatantra from other tools (MCP)

In **Settings › Providers**, copy the command for Claude Code or Codex and run it in Terminal once. That agent can then hand goals to Svatantra:
- `svatantra_start_run` (goal, project, autonomy, plan only), `svatantra_wait` (until the run needs an answer or finishes), `svatantra_status`, `svatantra_list_runs`, `svatantra_documents` (BRD, plan, architecture), `svatantra_answer` (a decision the run is waiting for), `svatantra_send_note` and `svatantra_stop_run`.
- Runs are started by the app, with your own agents and settings, and show in the app like any other run. The app must be open.

### What Svatantra does on its own to save tokens and time

- **Repo map**: the planner, coders and reviewers get a map of the project (every file, and the functions, classes and types the relevant ones define), so they open only the files they need. It is cached in `.svatantra/repomap.json`; only changed files are read again.
- **Lighter start for small tasks**: a task of one or two files starts at low effort (and on Sonnet with Claude Code), unless you chose a model or effort for the coder. A retry goes back to the full model at high effort. If small tasks in a project often fail at the first try, that project stops starting them light. To turn this off for a project, add `"light_start": false` to its `.svatantra/project.json`.
- **Lighter evaluation**: when the tests and the task's acceptance checks already passed and no UI file changed, the evaluator judges from the diff at a lower effort instead of starting the app.
- **Security gate**: lines a run adds are checked for secrets (keys, tokens, private keys, passwords in code) and near-certain vulnerabilities (shell or SQL built from variables, `eval` of input, TLS checks turned off, unsafe YAML or pickle, unescaped HTML). Findings fail the check and go back to the coder. A line can opt out with a `nosec` comment that says why. If Semgrep is installed and the project has a `.semgrep.yml`, its findings on added lines count too.
- **Flaky and old test failures**: a failing suite is run once more. If it passes, the test is reported as flaky and not held against the change. If the failing tests also fail on the code from before the task, they are not counted against it.
- **Related tests first**: on pytest, Jest, Vitest and Go projects, the tests related to the change (or those that failed last time) run first. If they fail, the full suite is skipped for that attempt; a task is accepted only on the full suite.
- **Memory of similar tasks**: each task's problems are kept in `.svatantra/task_memory.jsonl`. A new task that resembles one that was rejected before gets told what went wrong then.
- **Coder by kind of task**: with "Pick the coder from history" on, each task is also classed as UI, tests, refactor, docs, config or code. When one coder clearly does better on that kind in this project (at least 4 tasks each, 20 points apart), it codes that task.
- **Coding while checking**: with a single coder, independent tasks that share no files are coded in their own worktree while the other tasks are being tested, evaluated and reviewed.
- **Visual check**: when the run takes before and after screenshots, an evaluator compares each pair and lists what looks broken (overlaps, cut-off or missing content, error screens, or the change not showing). Problems appear on the change story, and below full autonomy you are asked whether a coder should fix them.
- **Checks verified before coding**: right after planning, a second agent (not the planner) recomputes every expected value in the acceptance checks and criteria, step by step, and corrects wrong ones before anyone codes against them. It costs one short session and only runs when a check or criterion states an expected value.
- **Check audit**: when the tests pass but an acceptance check fails the same way twice, an evaluator works the expected result out from the requirements. If the check itself was wrong (the planner wrote it before any code existed), it is corrected or dropped and the same code is checked again, and the lessons from that run leave it out.
- **Run report**: at the end of each run, `REPORT.md` (in the run's **Docs** tab and through MCP) shows minutes and tokens against the estimate, the cache share, each agent's sessions and tokens, each task's kind, attempts and coder, what the checks found, and which of the savings above came into play.

A fixed benchmark (`bench/` in the source) runs 10 goals on two sample projects against hidden acceptance tests, so changes like these are measured rather than guessed.

### Choices made on the Run screen

A few things are chosen per run rather than in Settings:
- **Stop agent**, on a working agent's transcript, stops that one agent; the run carries on.
- **Stop** stops the selected project's run; **Stop All** (`⌘.`) stops every run.
- You can run goals in different projects at the same time; each project runs one goal at a time, and queued goals run one after another.
- The run header shows elapsed time against the time limit, and **tokens used** so far against the estimate and the token limit (orange past 80% of the limit).
- The message box under the stream sends a **note** to the run; it reaches the working agent in its current turn and every agent started after it.

---

## Safety & Privacy

- **Your credentials stay yours:** Svatantra delegates authentication entirely to each provider's official CLI.
- **No telemetry:** Svatantra does not phone home or collect analytics. Your code is only sent to the AI providers you sign in to.
- **Built-in guards:** Agent shell commands run in a macOS sandbox with a local filtering proxy (blocking access to `~/.ssh`, `~/.aws`, keychains, and arbitrary network hosts), protected tests, and automatic rollback on failed attempts.
- **Logs:** Engine logs are stored locally at `~/Library/Logs/Svatantra/engine.log`, and per-run logs live under `<your-project>/.svatantra/runs/`.

---

## Troubleshooting

- **App says a CLI is not found after installing it:** Click **Check again** in **Settings → Providers** (or restart Svatantra).
- **Rate limit hit mid-run:** Svatantra automatically moves roles to your other signed-in provider until the limit resets.
- **A run stopped "by budget":** it reached its token limit in **Settings → Providers → Limits per run**. Work already accepted is kept; raise the limit or choose **No limit** and continue the run.
- **No pull request after a push:** install the GitHub CLI and sign in (`gh auth login`), and check that **Open a pull request after pushing** is on in **Settings → Autonomy**.
- **Uninstall:** Drag **Svatantra.app** from Applications to Trash. Optional cleanup: `rm -rf ~/Library/Logs/Svatantra`.
