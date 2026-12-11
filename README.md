# Svatantra for macOS

**Svatantra** is a multi-agent coding orchestrator for macOS. Point it at any project folder, describe a goal, and Svatantra coordinates frontier coding agents (**Claude Code**, **Codex**, and optionally **Gemini**) to plan, design, implement, test, evaluate, and review changes directly in your workspace — using **your own accounts and credentials**.

---

## Requirements

- **macOS 15 (Sequoia) or later** on **Apple Silicon** (M1 / M2 / M3 / M4)
- **Git** (Xcode Command Line Tools: `xcode-select --install`)
- **At least one frontier coding agent CLI** signed in with your own subscription or API key:
  - **Claude Code** (Claude Pro / Max subscription or Anthropic API key)
  - **Codex CLI** (ChatGPT Plus / Pro subscription or OpenAI API key)
  - **Gemini / Antigravity CLI** *(optional, used for independent read-only code review)*

> You do **not** need Python, `uv`, or any external runtime — Svatantra ships as a self-contained macOS app.

---

## Install

1. Download **`Svatantra-1.2.0.dmg`** from this repository (or Releases).
2. Open `Svatantra-1.2.0.dmg` and drag **Svatantra.app** into **Applications**.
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
   - A safety snapshot is taken before every run — click **Undo run** anytime to revert cleanly.
   - Switch between **Light** and **Dark** appearance with `⇧⌘L`.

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
| **Limits per run** | **Run time limit**: 1–24 hours (default 8). **Agents at once**: 1–3, at most one per agent. Spending stays within your plans; there is no dollar cap. |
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
| **L1 Supervised** | You approve the plan, every decision, and every command an agent wants to run (shown as Allow/Deny cards; the agent waits, and its time limit pauses). File edits inside the project are not asked about. |
| **L2 Guarded** | You approve the plan and the decisions; agents run commands on their own within the guards below. |
| **L3 Autonomous** | Everything runs on its own except the steps that always need you (for example a broken environment or open review comments), which wait for your answer. Nothing is pushed. |
| **L4 Fully autonomous** | No prompts: from the goal to a pushed branch. Questions that would wait at lower levels take their default after a short countdown. |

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

### About

Shows the app's version and build.

### Choices made on the Run screen

A few things are chosen per run rather than in Settings:
- **Stop agent**, on a working agent's transcript, stops that one agent; the run carries on.
- **Stop** stops the selected project's run; **Stop All** (`⌘.`) stops every run.
- You can run goals in different projects at the same time; each project runs one goal at a time, and queued goals run one after another.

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
- **Uninstall:** Drag **Svatantra.app** from Applications to Trash. Optional cleanup: `rm -rf ~/Library/Logs/Svatantra`.
