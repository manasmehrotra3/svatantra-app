# Svatantra for macOS

One frontier model shouldn't have to plan, design, code, test, and review everything on its own. Claude is sharp at architecture and reasoning. Codex grinds through multi-file edits cleanly. Gemini brings a strong eye for UI and independent code review. Relying on a single model to wear every hat means settling for its weak spots, and asking one model to grade its own code is a polite way of missing bugs.

**Svatantra** (Sanskrit for *self-governing*) is a native macOS Agentic Development Environment (ADE) that coordinates the frontier coding CLIs already signed in on your Mac (**Claude Code**, **Codex**, and optionally **Gemini** via `agy`, plus any ACP agent you add). Point it at a local project folder, describe a goal, and Svatantra plans the work, writes requirements and tests, builds in parallel worktrees, verifies changes hands-on, and runs an independent review, all using **your own accounts and plan allowances**.

Everything happens directly in your working copy, nothing is committed or pushed by default, every agent streams live, and **Undo run** puts the repo back to where it started in one click.

For the full story behind Svatantra, screenshots, interactive diagrams, and what got thrown away along the way, read the write-up: [I was cooking, cooking my own ADE!](https://www.manasmehrotra.info/blog/svatantra-my-own-ade).

---

## Why an ADE instead of another chat sidebar

Bolting an agent onto a code editor still leaves you as the scheduler, the model router, the QA engineer, the security boundary, and the retry loop. Every time you juggle single-agent terminals, the same five gaps show up:

| Friction in single-agent tools | What Svatantra owns instead |
|---|---|
| One model plans, designs, codes, tests, and reviews everything | Each role runs on the model suited for it: Claude plans and evaluates hands-on, Codex codes, Gemini reviews by reading only, and the tester always flips to the agent that didn't write the code |
| Approval fatigue: clicking "Allow" until you stop reading | Code-enforced guards: macOS `sandbox-exec`, a localhost registry-only proxy, protected scripts and tests, anti-rewrite checks, and a security scan on added lines |
| Hitting a 5-hour or weekly usage limit stalls the whole session | Plan-allowance routing moves roles to another signed-in provider automatically, or pauses until the earliest reset inside the run time limit |
| Parallel tasks collide in one working tree | Independent tasks run in temporary git worktrees linked to your installed dependencies (`node_modules`, `.venv`, `Pods`, `vendor`), then apply clean patches back |
| Agents repeat the same repo mistakes every session | Rejected checks turn into concise project lessons saved in `.svatantra/lessons.md` and handed to every future run |

Svatantra isn't trying to replace your editor. It includes a file browser, unified and split diff views, and built-in SwiftTerm terminal tabs when you want to inspect or step in, while hand-editing stays in whatever editor you prefer.

---

## System architecture

The design decision that matters most in Svatantra is simple: **the outer loop is deterministic code, not a model.**

An agent decides how to read files, edit code, and debug inside a task, but it never decides whether to skip tests, ignore a failing build, or approve its own diff. The native SwiftUI app (`Svatantra.app`) talks over a localhost WebSocket (`ws://127.0.0.1` with a per-launch token) to a self-contained Python orchestration engine frozen with PyInstaller, so you don't need Python or `uv` installed.

```mermaid
flowchart TB
    subgraph MAC["macOS App (Svatantra.app: SwiftUI + SwiftTerm)"]
        UI["Run Stream, Docs, Diffs & Change Story"]
        NAV["Command Palette (Cmd+K), Queue, History & Analytics"]
        TERM["Built-in SwiftTerm Terminals"]
        AUTO["Scheduled Automations (Web-Only Sandbox)"]
        BRIDGE["EngineClient (WebSocket Bridge)"]
    end

    subgraph EXT["Optional Tool & Remote Clients"]
        MCP["Claude Code / Codex via MCP (svatantra-engine mcp)"]
        PHONE["Read-Only Phone View (HTTP + Secret Token / QR)"]
    end

    subgraph ENG["Bundled Python Engine (Frozen Helper on 127.0.0.1)"]
        WS["Event Bus & Multi-Project Run Manager"]
        ORCH["Deterministic Orchestrator (Prepare, Plan, Build, Verify, Review)"]
        ROUTE["Role Router, Plan Usage Tracker & Failover"]
        GUARD["macOS sandbox-exec, Registry Proxy & Code Gates"]
    end

    subgraph CLI["Your Signed-In Local CLIs (Zero Stored Keys)"]
        CLAUDE["Claude Code (claude)"]
        CODEX["Codex CLI (codex)"]
        GEMINI["Gemini / Antigravity (agy)"]
        ACP["Custom ACP Agent (OpenCode, Goose, Kiro, Gemini CLI)"]
        TOOLS["Playwright MCP + Chrome & GitHub CLI (gh)"]
    end

    subgraph REPO["Project Workspace & Local State"]
        WC["Working Copy + Git Snapshot (refs/svatantra/run/start)"]
        WT["Linked Parallel Worktrees (.svatantra/worktrees/)"]
        META["Cache & Logs (repomap.json, lessons.md, task_memory.jsonl, runs/)"]
    end

    UI --> BRIDGE
    NAV --> BRIDGE
    TERM --> WC
    AUTO --> CLAUDE
    BRIDGE <-->|"ws://127.0.0.1 (per-launch token)"| WS
    MCP <-->|"stdio JSON-RPC to Engine"| WS
    PHONE -.->|"Read-only live status"| WS
    WS --> ORCH
    ORCH <--> ROUTE
    ORCH --> GUARD
    ROUTE --> CLAUDE
    ROUTE --> CODEX
    ROUTE --> GEMINI
    ROUTE --> ACP
    ORCH --> TOOLS
    ORCH --> META
    GUARD -->|"sandbox-exec + localhost proxy"| WC
    GUARD -->|"parallel lanes & duels"| WT
```

A few details worth calling out in that architecture:

- **One app, multiple concurrent projects.** You can run goals in different repositories at the same time (one active run per project, with follow-up goals queued behind it).
- **MCP server built into the same engine.** Claude Code or Codex in your terminal can talk to `svatantra-engine mcp`, kick off runs inside the open app with your configured agents and guards, wait for decisions, read the generated docs and report, send notes, or stop a run.
- **Read-only Phone view stays off by default.** When enabled, it serves live progress, active agents, tasks, and pending approvals over HTTP using a secret link (with a scannable QR code in Settings). Prompts and tool output are never sent, and external LAN/Tailscale access is opt-in.

---

## How a run works (system design)

Every run moves through fixed, engine-controlled stages from pre-run snapshot to final report. Failed attempts are rolled back to the task snapshot and saved as `.patch` files under `.svatantra/runs/<id>/`, while accepted tasks stay intact.

```mermaid
flowchart TD
    START["Goal from Composer, Queue, or MCP"] --> PREP["1. Prepare: Temp-index git snapshot, baseline tests, repo map & project lessons"]
    PREP --> PLAN["2. Plan & Docs: Up to 3 questions; write BRD.md, IMPLEMENTATION_PLAN.md & ARCHITECTURE.md"]
    PLAN --> VCHECK["3. Verify Checks: Second agent recomputes expected values before any code exists"]
    VCHECK --> GATE{"Autonomy Gate"}
    GATE -->|"L1 to L3: Revise"| PLAN
    GATE -->|"L1 to L3: Approve, or L4 auto"| TFIRST["4. Tests First (default on): Tester writes failing tests straight from approved BRD"]
    TFIRST --> BUILD["5. Build: Working copy or linked parallel worktrees (Hard tasks run Codex vs Claude A/B duel)"]
    BUILD --> XTEST["6. Cross-Model Tests: Opposite coding agent writes tests; tests_bite proves they fail on old code"]
    XTEST --> DGATES["7. Deterministic Gates: Build, tests (flaky reruns), acceptance checks, protected scripts/deps, anti-rewrite, removed-call, security & linters"]
    DGATES -->|"Tests pass, same check stuck"| AUDIT["Check Audit: Evaluator checks rubric against BRD and fixes/drops bad check"]
    AUDIT --> DGATES
    DGATES -->|"Failed"| RETRY{"Rollback, Retry or Escalate Coder"}
    RETRY -->|"Clean task snapshot"| BUILD
    DGATES -->|"Passed"| EVAL["8. Hands-On Evaluator: Zero-edit snapshot/restore, shell + Playwright MCP + visual screenshot diff"]
    EVAL -->|"Unmet criterion"| RETRY
    EVAL -->|"Passed"| REV["9. Independent Review: Fresh Gemini (read-only) or Codex (hands-on) audits full diff"]
    REV -->|"Disagrees with Evaluator"| ARB["Test-Backed Arbitration: Prover reproduces comments as failing tests"]
    ARB -->|"Reproduced bug"| RETRY
    ARB -->|"Unreproducible nitpick dismissed"| FINISH
    REV -->|"Approved"| FINISH["10. Finish: Visual Change Story, REPORT.md receipt & up to 4 project lessons"]
    FINISH --> OUT1["Default (L1 to L3): Uncommitted working copy + one-click Undo run"]
    FINISH --> OUT2["Full Autonomy (L4): Push svatantra/* branch + optional gh PR (never merges)"]
```

Six pieces inside that loop do more real work than any prompt tweak:

1. **Blueprint before code.** Before a single file changes, the planner can ask up to three product questions and writes **BRD.md**, **IMPLEMENTATION_PLAN.md**, and **ARCHITECTURE.md** into the run's **Docs** tab. At L1 to L3 the run waits for **Approve and start**, **Revise with comment**, or **Stop run**; at L4 it shares them up front and keeps going.
2. **Catching a wrong rubric before anyone codes against it.** Planners occasionally get arithmetic wrong when writing acceptance checks before code exists. Right after planning, a second agent (never the planner) recomputes every expected value step by step and fixes errors before coding begins. And if tests keep passing while the same acceptance check fails twice identically, a check audit verifies the check against the BRD instead of throwing away good code.
3. **Hard-task A/B duels and parallel worktrees.** Independent tasks run concurrently in temporary linked worktrees (reusing your installed dependencies without reinstalling). When a task is marked hard and both coders are available, Codex and Claude Code race in separate worktrees off the same snapshot; real tests eliminate failures, and an independent judge picks the cleaner passing diff. Even with one coder, independent tasks are coded while earlier tasks are being checked.
4. **Tests that have to bite.** Before a task is coded (on by default), the tester writes tests straight from the approved BRD and task criteria. After coding, the Tester always runs on the *other* coding agent, and `tests_bite` replays the new tests against the pre-task snapshot. If they still pass on the old code, they don't prove anything and are sent back.
5. **Hands-on evaluation with Playwright and visual checks.** The evaluator has zero edit tools, snapshots the tree before running and restores it afterwards, and checks every acceptance criterion with shell commands or headless Chrome via `@playwright/mcp`. When before/after screenshots exist, the evaluator also compares them for broken layouts, overlaps, cut-off content, or error screens.
6. **Test-backed arbitration.** When the evaluator passes a change and the independent reviewer rejects it, Svatantra doesn't let two models argue in prose. A prover tries to reproduce each review comment as a failing test. Unreproducible nitpicks are dismissed and logged; reproduced bugs become failing tests handed straight back to the coder.

---

## Role routing and automatic failover

Each role maps to the provider, model, and reasoning effort that fits it best, and every mapping can be changed in **Settings → Agents**. Because Svatantra tracks the 5-hour and weekly usage windows reported by each CLI, a rate limit or sign-out doesn't kill the run.

```mermaid
flowchart LR
    subgraph ROLES["Pipeline Roles"]
        R_PLAN["Planner (read-only)"]
        R_DES["Designer"]
        R_CODE["Coder (per-project & task-kind history)"]
        R_TEST["Tester (opposite of Coder)"]
        R_EVAL["Evaluator (shell + Playwright)"]
        R_REV["Reviewer (independent)"]
        R_COM["Lessons & Commit"]
    end

    subgraph PROVIDERS["Signed-In Providers"]
        P_CLAUDE["Claude Code"]
        P_CODEX["Codex"]
        P_GEMINI["Gemini / agy (read-only, skips below 15% quota)"]
        P_ACP["Custom ACP Agent (only when explicitly assigned)"]
    end

    subgraph FAILOVER["Quota & Outage Handling"]
        F_MOVE["Reroute role to next available provider"]
        F_WARN["Log same-judge warning if Evaluator == Reviewer"]
        F_WAIT["All out: wait for earliest reset within run limit, or stop keeping accepted work"]
    end

    R_PLAN --> P_CLAUDE
    R_DES --> P_CLAUDE
    R_CODE --> P_CODEX
    R_CODE -.->|"Hard-task duel / escalation"| P_CLAUDE
    R_TEST -->|"When Codex coded"| P_CLAUDE
    R_TEST -.->|"When Claude coded"| P_CODEX
    R_EVAL --> P_CLAUDE
    R_REV --> P_GEMINI
    R_REV -.->|"Hands-on final review / fallback"| P_CODEX
    R_COM --> P_CLAUDE
    R_CODE -.->|"Optional user override"| P_ACP

    P_CLAUDE -.->|"Limit or signed out"| F_MOVE
    P_CODEX -.->|"Limit or signed out"| F_MOVE
    P_GEMINI -.->|"Below 15% or unavailable"| F_MOVE
    F_MOVE --> F_WARN
    F_MOVE --> F_WAIT
```

Two rules in the router prevent silent quality regressions:

- **Gemini backs off early and stays read-only.** When `agy` is signed in, Svatantra uses it for independent read-only review and skips it automatically once its remaining plan drops below 15%. Hands-on final reviews still run on Codex.
- **Same-judge warnings are loud.** If failover forces Evaluator and Reviewer onto the same provider, Svatantra still finishes the run rather than blocking you, and writes an explicit warning into the log so you know to look closer at the diff.

---

## Autonomy through guards, not approval popups

Most agent tools force a bad trade-off: click "Allow" forty times an hour, or switch on "YOLO mode" and hope nothing touches `~/.aws` or rewrites half a file from memory.

Svatantra puts the safety boundary in code across five enforced layers, and gives you four autonomy gears (**L1 Supervised** to **L4 Fully autonomous**) to decide how often you want to step in.

```mermaid
flowchart TD
    CMD["Agent edit or shell command"] --> L1
    L1["Layer 1: Working Copy Snapshot & Git Boundaries<br/>Temp-index snapshot at refs/svatantra/run/start (leaves your index, branch & stash untouched);<br/>uncommitted edits by default + one-click Undo; L4 pushes svatantra/* only and never merges"] --> L2
    L2["Layer 2: macOS sandbox-exec Jail & Process Groups<br/>Blocks ~/.ssh, ~/.aws, ~/.gnupg, ~/.kube, Keychains & CLI auth; blocks writes outside project & caches;<br/>shell blocklist (sudo, dd, piped shell downloads, agent git push); shims swift/xcodebuild; kills whole process group on timeout/Stop"] --> L3
    L3["Layer 3: Registry-Only Local Proxy (netpolicy.py)<br/>Sandbox blocks all outbound network except 127.0.0.1;<br/>proxy permits package registries, the project's git host & localhost test servers only"] --> L4
    L4["Layer 4: Deterministic Pre-Model Code Gates<br/>Real build, tests & acceptance checks; protected package.json scripts & deps; anti-rewrite (over 30% / 50% drop);<br/>removed-call gate; security scan on added lines (+ Semgrep); AST tidiness, linters & loop guard"] --> L5
    L5["Layer 5: Cross-Model Verification & Arbitration<br/>Pre-coding check verification; opposite-model tests_bite; stuck-check audit;<br/>zero-edit Playwright & visual evaluator; independent reviewer + test-backed arbitration"] --> SAFE["Accepted change in working copy"]
```

A few of those guards exist because real runs hit them:

- **Anti-rewrite guard.** Overwriting an existing file is refused when it drops more than 30% of its lines, and a run that strips more than half of an existing file's content fails its check.
- **Protected scripts and dependencies.** Existing `test`, `build`, `lint`, and `typecheck` scripts and existing dependencies in `package.json` cannot be quietly weakened or downgraded to force a green check.
- **Removed-call gate.** If a function was called before the run, is still defined afterwards, and suddenly has zero callers anywhere in the repo, the gate flags it before any model grades the work.
- **Security gate on added lines.** Every added line is checked for leaked secrets (keys, tokens, private keys, hardcoded passwords) and near-certain vulnerabilities (shell or SQL built from variables, `eval` of input, disabled TLS, unsafe YAML or pickle, unescaped HTML), plus `.semgrep.yml` rules if Semgrep is installed. Intentional cases can opt out with a `nosec` comment explaining why.
- **No nested sandbox crashes.** Tools like SwiftPM and `xcodebuild` start their own macOS sandbox, which fails inside `sandbox-exec`. Svatantra automatically shims `swift build`/`test` with `--disable-sandbox` and turns off Xcode's nested package, plugin, script, and macro sandboxes while keeping the outer jail and proxy intact.

---

## Keeping token burn in check

Multi-agent loops can chew through weekly plan allowances fast if every session starts with amnesia, loads personal MCP servers it never uses, and throws top-tier reasoning at a five-line edit. Svatantra builds token discipline directly into the engine:

- **Cached repo map.** Files and the functions, classes, and types they define are mapped once in `.svatantra/repomap.json` and shared across planner, coders, and reviewers; only changed files are re-read.
- **Adaptive light starts.** Small tasks (one or two files) start at low effort (and on Sonnet for Claude Code) unless you set an explicit coder model or effort, escalating to the full model on retry. If a project's small tasks often fail on the first try, Svatantra automatically disables light starts for that project (you can also set `"light_start": false` in `.svatantra/project.json`).
- **Light evaluation when nothing visual moved.** When tests and acceptance checks already pass and no UI file changed, the evaluator grades from the diff at lower effort instead of booting the full app.
- **Fail-fast related tests and flaky reruns.** On pytest, Jest, Vitest, and Go projects, tests related to the change (or that failed last time) run first; acceptance still requires the full suite. Failing tests get one automatic rerun to spot flakes, and pre-existing baseline failures never count against a task.
- **Lean sessions and task memory.** Agent sessions skip loading your personal MCP servers and settings. Problems from rejected tasks are kept in `.svatantra/task_memory.jsonl` so similar future tasks get warned up front.
- **Hard per-run token cap, live meter, and receipt.** Set a token limit (`0.5M` to `20M`) in Settings. The run header tracks live tokens against both the historical estimate and the cap (turning orange past 80%). Every finished run drops a `REPORT.md` in the **Docs** tab showing time and tokens vs estimate, prompt-cache share, per-agent sessions and tokens, each task's kind, attempts, and coder, every check run, and which savings kicked in.

Vibes are a terrible way to tell whether an orchestration change actually helped, so Svatantra is tested against a fixed 10-goal benchmark (`bench/` in the source) with hidden acceptance tests.

---

## What's new in 1.7.1

A rebuild of 1.7.0 with no changes to features, settings, or model defaults. The build now pins the bundled engine's Python version (3.12) so every release is built the same way.

### Earlier releases

- **1.7.0:** Maintenance release with the 1.6.0 workflows, settings, and model defaults intact: provider integrations, task checks, and app screens separated into focused modules; tighter subprocess cleanup after commands; app and bundled engine versions kept in sync.
- **1.6.0:** Command Palette (`⌘K`) and full keyboard navigation (`⌘1` to `⌘7`, `⌘[` / `⌘]`, `⇧⌘[` / `⇧⌘]`, `⌘W`, `⌘\`, `⌥⌘I`, `⌘/`); pinned decision cards above the composer, live stream search, collapse/expand all tool calls, top-bar concurrent run switcher, per-agent stop button, and visual token budget bar; smarter Composer with steer vs queue clarity, `@file` picker, drag-and-drop files, and quick-start templates; syntax-highlighted unified and side-by-side split diffs with hunk jumping, draggable Slider curtain on the Change Story, and wide **Docs** reader with direct plan approval; onboarding checklist, drag-and-drop project adding, resizable panels, sortable **Run history** with Tokens column, **Swift Charts** in Analytics, scannable **QR code** for Phone view, visual role pipeline in Settings, and consistent theming across terminals, diffs, and panels.
- **1.5.0:** Pre-coding verification of expected values in acceptance checks and criteria by a second agent; per-run token limit with 80% warning and live token meter in the run header; rendered Markdown tables in run reports; themed Settings window.
- **1.4.0:** Tests written from the approved BRD before coding; stuck-check auditing against requirements; visual before/after screenshot checks; task-kind coder routing and pipelined coding while checking; end-of-run `REPORT.md`; fixed 10-goal benchmark.
- **1.1.0 to 1.3.0:** Planner questions plus BRD, implementation plan, and architecture docs before coding; cached repo map; lighter starts and evaluation; security gate; flaky-test handling; task memory; MCP server; automatic PRs after L4 push; stopping a single agent; concurrent multi-project runs; ACP agents; dynamic CLI model lists; Codex retry rewind/compaction; read-only phone view; mid-turn user notes; zero-cost plan usage reads; isolated agent sessions.

---

## Requirements

- **macOS 15 (Sequoia) or later** on **Apple Silicon** (M1, M2, M3, or M4)
- **Git** (Xcode Command Line Tools: `xcode-select --install`)
- **At least one frontier coding agent CLI** signed in with your own subscription or API key:
  - **Claude Code** (Claude Pro / Max subscription or Anthropic API key)
  - **Codex CLI** (ChatGPT Plus / Pro subscription or OpenAI API key)
  - **Gemini / Antigravity CLI** *(optional, used for independent read-only code review)*
- *Optional:* **GitHub CLI** (`gh`, signed in) for pull requests after pushing, and **Node** plus **Google Chrome** for Playwright browser evaluation on web apps.

> You do **not** need Python, `uv`, or Docker. Svatantra ships as a self-contained macOS app with its frozen engine bundled inside.

---

## Install

1. Download **`Svatantra-1.7.1.dmg`** from this repository (or Releases).
2. Open `Svatantra-1.7.1.dmg` and drag **Svatantra.app** into **Applications**.
3. **First launch (macOS Gatekeeper):** Preview builds are not notarized with an Apple Developer certificate yet, so macOS may warn that the app cannot be verified. Clear the quarantine flag once in Terminal:
   ```bash
   xattr -dr com.apple.quarantine /Applications/Svatantra.app
   ```
   Or right-click **Svatantra.app** in Applications → **Open** (or **System Settings → Privacy & Security → Open Anyway**).

---

## Connect your own accounts

Svatantra **never asks for, reads, or stores your passwords or API keys**. It invokes the official provider CLIs locally using the sessions and plan allowances you are already signed into.

Sign in to at least one provider. Having both **Claude Code** and **Codex** unlocks parallel lanes, hard-task A/B duels, cross-model testing, and automatic rate-limit failover:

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
*(If you already have the ChatGPT macOS app installed, Svatantra detects its bundled Codex CLI automatically.)*

### 3. Gemini via Antigravity CLI *(optional)*
If `agy` is installed and signed in with your Google AI plan, Svatantra detects it automatically for independent read-only reviews.

> **Tip:** Open **Svatantra → Settings (`⌘,`) → Providers** to see detected CLIs, install missing ones in the built-in terminal, sign in, and pick default models and reasoning effort per role.

---

## Quick start

1. Open **Svatantra** from Applications.
2. Click **Add project** (`⌘O`) or drag a local project folder into the window.
3. Describe your goal in the composer (attach files with `@file` or drag-and-drop, or dictate by voice) and press **Run** (`⌘↩`).
4. Watch agents plan, code, test, evaluate, and review live:
   - Changes land directly in your working copy (uncommitted) so you can inspect every diff in unified or split mode.
   - A safety snapshot is saved before every run, so **Undo run** reverts cleanly anytime.
   - Drop a mid-run note into the composer to steer an active agent during its current turn.
   - Switch between **Light** and **Dark** appearance with `⇧⌘L`.
5. At L1 to L3, read the BRD, implementation plan, and architecture in the **Docs** tab and choose **Approve and start** (L4, the default, shares them and keeps going).
6. When the run finishes, inspect the **Change Story** and `REPORT.md` in the **Docs** tab, then **Review changes**, **Continue with a new instruction**, or **Undo run**.

---

## Settings reference

Open **Svatantra → Settings** (`⌘,`). Changes save automatically and apply to the next run.

### Providers

| Option | What it does |
|---|---|
| **Online coding agents** | Shows each detected CLI (Claude Code, Codex, Gemini), its path, and whether it is ready, signed out, or at its plan limit. **Install in terminal** and **Open terminal to sign in** open the built-in terminal with the exact command; **I've signed in** clears a sign-in warning. |
| **Default models** | Model and reasoning effort each agent uses unless a role picks its own. **Set in CLI** defers to the agent's own config. Codex's model list is read directly from the Codex CLI so new models appear without an app update. |
| **Other agent (ACP)** | Adds an agent that speaks the Agent Client Protocol, such as OpenCode (`opencode acp`), Kiro (`kiro-cli acp`), Goose (`goose acp`), Gemini CLI (`gemini --acp`), or Antigravity (`agy acp`). Pick from **Known agents** or type a command, name it, and **Save**. Assign it roles under **Agents**; it never takes a role on its own. It may read files anytime, edit only in coding roles, and at L1 its commands and edits ask for approval. |
| **Phone view** | **Serve a read-only view of the runs** shows live progress, working agents, tasks, and waiting approvals in any browser (with a scannable QR code). It cannot make changes, and never sends prompts or tool output. Localhost-only by default; **Reachable from other devices** opens it to your Wi-Fi or Tailscale network (plain HTTP, so prefer Tailscale on shared networks). **Copy link** copies a secret URL; **New link** invalidates earlier links. |
| **Limits per run** | **Run time limit:** 1 to 24 hours (default 8). **Agents at once:** 1 to 3, at most one per agent. **Token limit:** none (default) or `0.5M` to `20M` tokens per run; warns at 80%, and at the limit stops cleanly keeping accepted work (L4) or asks whether to raise the limit by half (L1 to L3). |
| **Check again** | Re-scans for installed CLIs after you install or update one. |

### Agents

Every role can use its own provider, model, and reasoning effort, with automatic fallbacks when a CLI is missing, signed out, or out of quota.

| Role | Default agent | Falls back to | Notes |
|---|---|---|---|
| **Planner** | Claude Code | Codex | Read-only while planning. |
| **Designer** | Claude Code | Codex | |
| **Coder** | Codex | Claude Code | Repeated failures hand off to the other coder for a clean-slate attempt; hard tasks duel both and keep the better passing diff. |
| **Tester** | Codex | Claude Code | Always flips to the coding agent that did not write the code. |
| **Evaluator** | Claude Code | Codex | Builds and runs the app (shell + Playwright MCP) with zero edit tools. |
| **Reviewer** | Gemini | Codex, then Claude Code | Gemini reviews read-only (skipped below 15% quota); hands-on final review runs on Codex. |
| **Commit message** | Claude Code | Codex | |

- A role's model override applies only on its assigned agent; fallbacks use that fallback agent's default model from **Providers**.
- **Pick the coder from each project's history:** routes tasks to whichever coder has a clear first-try pass advantage in that project (at least 5 tasks each and 15 points apart overall, or 4 tasks each and 20 points apart for a specific task kind: UI, tests, refactor, docs, config, or code).
- **Reset to approved mapping** restores the defaults above.

### Autonomy

Controls how much Svatantra does without pausing for you. Default is **L4**.

| Level | What happens |
|---|---|
| **L1 Supervised** | Answer planner questions and approve the BRD, plan, and architecture before coding. After that, approve every decision and every shell command (Allow/Deny cards pause the agent and its timer). File edits inside the project are not prompted. |
| **L2 Guarded** | Approve the planning docs and decisions; shell commands run automatically inside the guard layers. |
| **L3 Autonomous** | Approve the planning docs, then everything runs on its own except steps that always require you (such as a broken environment or open review comments). Nothing is pushed. |
| **L4 Fully autonomous** | No prompts: planner questions take recommended answers and docs appear up front in the Docs tab without blocking. Runs from goal to a pushed `svatantra/*` branch; questions that would wait at lower levels take their default after a short countdown. |

- **Open a pull request after pushing** (on by default): at L4, after pushing a `svatantra/*` branch, Svatantra opens a pull request against the starting branch via `gh` (if installed and signed in), listing the goal, tasks, checks, and review. It never merges.

### Lessons

Inspect, edit, add, or delete the lessons Svatantra distilled after runs with rejected checks (up to 30 per project, given to every future run).

- **Keep lessons in the repository (`LESSONS.md`):** puts the file at the project root so your team can commit and share it; off keeps it in `.svatantra/` (git-ignored).
- **Commit the BRD, plan and architecture with the run:** saves approved docs under `docs/svatantra/<date>-<goal>/` and commits them before the first task so the branch and PR carry them (off by default).
- **Write each task's tests from the requirements before coding:** on by default (requires a test command).

### Run screen controls

A few controls live directly on the Run screen instead of Settings:

- **Stop agent** on any active transcript stops just that agent while the run continues.
- **Stop** cancels the selected project's run; **Stop All** (`⌘.`) stops every active run.
- **Steer vs Queue** in the composer lets you send a mid-turn note to the working agent or queue the next goal behind the current run.

---

## Using Svatantra from Claude Code or Codex (MCP)

In **Settings → Providers**, copy the MCP setup command for Claude Code or Codex and run it once in Terminal. From then on, your terminal agent can drive Svatantra directly while the app is open:

- `svatantra_start_run` (goal, project, autonomy, plan-only)
- `svatantra_wait` (blocks until the run needs a decision or finishes)
- `svatantra_status` and `svatantra_list_runs`
- `svatantra_documents` (read the BRD, implementation plan, architecture, and report)
- `svatantra_answer` (answer a pending decision card)
- `svatantra_send_note` and `svatantra_stop_run`

Runs launched over MCP execute inside the app with all your configured providers, sandboxes, and limits, and appear live in the UI like any other run.

---

## Scheduled automations

Outside coding runs, the **Automations** screen lets you schedule recurring web-only tasks on a daily or weekday clock (for example, tracking price drops or release notes across websites).

Each automation runs Claude Code inside an empty sandbox folder with **zero access to any project files**, diffs structured results against the previous run, notifies you only when something actually changed, and respects macOS sleep/wake cycles and active coding runs so it doesn't fight for your plan allowance.

---

## Privacy and what Svatantra doesn't do

- **Your credentials stay yours.** Authentication lives strictly in each provider's official CLI.
- **Zero telemetry.** Svatantra has no backend and collects no analytics. Your code goes only to the AI providers you sign into.
- **Local logs only.** Engine logs live at `~/Library/Logs/Svatantra/engine.log`, and per-run event logs and patches live under `<your-project>/.svatantra/runs/`.
- **Apple Silicon macOS 15+ only.** No Windows, Linux, or Intel Mac builds, because the UI is native SwiftUI/AppKit and the OS jail depends on macOS `sandbox-exec`.
- **No automatic merges or deployments.** Shipping and merging always stay with you.
- **Binary distribution.** This repository publishes the self-contained macOS `.dmg`, checksums, and third-party notices rather than the application source code.

---

## Troubleshooting

- **App says a CLI is not found after installing it:** click **Check again** in **Settings → Providers**, or restart Svatantra.
- **Rate limit hit mid-run:** Svatantra automatically reroutes roles to another signed-in provider until the limit resets, or waits if all providers are out.
- **A run stopped "by budget":** it reached the token limit set in **Settings → Providers → Limits per run**. Accepted tasks are kept; raise the limit or switch to **No limit** and continue.
- **No pull request after an L4 push:** install and sign into GitHub CLI (`gh auth login`), and confirm **Open a pull request after pushing** is enabled in **Settings → Autonomy**.
- **Uninstall:** drag **Svatantra.app** from Applications to Trash. Optional log cleanup: `rm -rf ~/Library/Logs/Svatantra`.
