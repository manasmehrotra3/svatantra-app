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

1. Download **`Svatantra-1.0.0.dmg`** from this repository (or Releases).
2. Open `Svatantra-1.0.0.dmg` and drag **Svatantra.app** into **Applications**.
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
