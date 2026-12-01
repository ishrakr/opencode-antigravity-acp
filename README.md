# opencode-antigravity-acp

[![npm](https://img.shields.io/npm/v/@ishrakr/opencode-antigravity-acp.svg)](https://www.npmjs.com/package/@ishrakr/opencode-antigravity-acp)
[![CI](https://github.com/ishrakr/opencode-antigravity-acp/actions/workflows/ci.yml/badge.svg)](https://github.com/ishrakr/opencode-antigravity-acp/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Use **Google Antigravity** as the agent inside **OpenCode Desktop & CLI**, the way T3 Code and Zed run it: OpenCode starts Google's official `agy acp` server and shows its replies, tool calls, diffs and questions. Antigravity owns the conversation, its tools and its sign-in.

![Antigravity ACP running Gemini 4 Hydrogen in OpenCode Desktop](./assets/screenshot.jpg)

---

## How it works

This plugin is an [Agent Client Protocol](https://agentclientprotocol.com) client, like the editors on Google's [Other editors (ACP)](https://antigravity.google/docs/ide/extensions/acp) page. It starts the unmodified `agy acp --stdio --process-per-session` binary and talks to it over stdio. It never reads Antigravity's stored credentials, never calls Google's HTTP endpoints itself and never changes `agy`'s headers.

Like T3 Code's Antigravity provider:

- **Antigravity is the agent.** OpenCode's system prompt, agents, skills and tools never reach `agy`. Antigravity uses its own tools, rules, MCP servers and settings, as it does in the terminal.
- **Only your message is sent.** Each turn sends your latest message and its attachments. Antigravity keeps the conversation itself and resumes it with `session/resume`; earlier turns are never sent again.
- **Rewinds start over.** If you revert, undo or edit messages in OpenCode, Antigravity's copy no longer matches. The next turn starts a new Antigravity session and gives it the conversation you kept, as T3 Code does after a rollback, and says so in the reply.
- **One provider per session.** A session that already has replies from another OpenCode model, or another Antigravity account, stays with it: start a new session instead. Switching between models of the same account keeps the conversation, through `agy`'s own model option.
- **Your sign-in, never another.** The plugin uses the sign-in method you select and never falls back to a different one. Ambient Gemini and Google Cloud credential variables are removed from `agy`'s environment; Agent Platform with Application Default Credentials keeps `GOOGLE_APPLICATION_CREDENTIALS`.
- **OpenCode doesn't add work.** OpenCode's compaction and background requests aren't sent to `agy`. Send `/compact` to have Antigravity compact its own conversation. The only work the plugin starts by itself is reading each signed-in account's model list when OpenCode starts (refreshed every six hours), through `agy`'s own `session/new`.

### Terms of Service

Google's [Antigravity Terms](https://antigravity.google/terms) (section 6) permit "running the unmodified Antigravity harness through its supported interfaces—such as wrapping it with a third-party UI (e.g., via agent client protocol)", calling it as a tool or subagent, and using the CLI in headless mode. That is what this plugin does: OpenCode is a UI around the unmodified `agy acp`, and Antigravity stays the agent.

The same section forbids, and the plugin does not do:

- **Using Antigravity credentials outside its runtime.** The plugin never reads, copies or sends a login; only `agy` touches its own token files.
- **Modifying or bypassing the runtime, or using it as a raw model proxy for another agent loop.** OpenCode's system prompt, agents and tools never reach `agy`, OpenCode's background requests (titles, compaction, generate) are not sent to it, and `agy` runs its own tools.
- **Sharing, pooling or reselling entitlements across users.** It is for your own sessions.

Google's [FAQ](https://antigravity.google/docs/faq#can-i-use-antigravity-cli-headless-mode-in-third-party-coding-agents-or-automate-account-switching) also says automating account rotation is not supported on consumer plans: separate accounts here are picked by you, a session stays on one account, and nothing switches on its own. The FAQ still names OpenCode among third-party tools that may not use an Antigravity login; the Terms above, updated on November 30, 2026, allow ACP wrappers. You are responsible for following Google's terms; every request uses your account and its quota. To avoid the question entirely, use the **Gemini API key** or **Agent Platform** sign-in method.

---

## Sign-in

Set the method in the plugin's options in `opencode.json(c)`:

```jsonc
{
  "plugins": [
    {
      "package": "@ishrakr/opencode-antigravity-acp",
      "options": { "authMethod": "oauth-personal" }
    }
  ]
}
```

| `authMethod` | What it uses | Options |
| :--- | :--- | :--- |
| `oauth-personal` *(default)* | Your personal Google account, signed in with `agy` | none |
| `oauth-business` | Gemini Enterprise, signed in with `agy` | `gcpProject`, `gcpLocation` |
| `gemini-api-key` | A Gemini API key | `apiKey` |
| `agent-platform` | Agent Platform (Vertex AI) | `apiKey`, or `gcpProject` + `gcpLocation` with Application Default Credentials |

The same values can come from `ANTIGRAVITY_ACP_AUTH_METHOD`, `ANTIGRAVITY_ACP_API_KEY`, `ANTIGRAVITY_ACP_GCP_PROJECT` and `ANTIGRAVITY_ACP_GCP_LOCATION`; plugin options win. Keep API keys out of committed config files: use the environment variables. A method missing what it needs stops the plugin from loading with an error, rather than using another method.

For the Google account methods, sign in once with `agy` (or `agy acp --login` over SSH).

---

## Separate accounts

Like T3 Code, the plugin can run more than one Google account side by side. Your normal `agy` login stays the **Antigravity (ACP)** provider. Each extra account becomes its own provider, such as **Antigravity (Work)**, listing only the models Google allows that account, with its own private folder and sign-in. An account appears once it is signed in and its models are read (in the background after OpenCode starts; `/agy-reload` reads them again). You choose the account for a session by picking one of its models. Nothing switches accounts on its own, not even when one runs out of quota.

Add and sign in an account in a terminal:

```bash
node ~/path/to/opencode-antigravity-acp/bin/agy-accounts.js add "Work"
```

(After `npm install -g` or with the package on your `PATH`, it is just `agy-accounts`.) It prints a Google link: open it, sign in with that account, and paste the code back. Then restart OpenCode.

| Command | What it does |
| :--- | :--- |
| `agy-accounts list` | Accounts, their provider ID and whether they are signed in |
| `agy-accounts main off` / `on` | Stop or start offering your normal `agy` login as **Antigravity (ACP)**; the quota section follows |
| `agy-accounts add <name>` | Add an account and sign it in |
| `agy-accounts login <name>` | Sign it in again, or into another Google account |
| `agy-accounts logout <name>` | Delete its saved Google login |
| `agy-accounts rename <name> <new>` | Change the name shown in OpenCode |
| `agy-accounts remove <name>` | Remove it and delete its folder |

- Each account lives in `~/.local/state/opencode-antigravity-acp/accounts/<id>` (set `ANTIGRAVITY_ACP_STATE_DIR` to move it). As in T3 Code, the plugin starts `agy` with that folder as `GEMINI_HOME`, `--gemini_dir` and `--app_data_dir antigravity-acp`, with `agy`'s own `AGY_CLI_FORCE_FILE_TOKEN_STORAGE=1` setting, so the login is kept in a file in that folder instead of the OS keyring entry every account would share. The plugin never reads that file; only `agy` does. Google API keys and Cloud variables are removed from its environment.
- Your `AGENTS.md`, `GEMINI.md` and skills in `~/.gemini` are linked into each folder, so every account follows the same rules. Logins and MCP settings stay separate.
- Extra accounts always use their own Google login, whatever `authMethod` the main provider uses.
- **One account per session.** After an account has replied in a session, another account's models decline to continue it, as they do for another model's replies. To use another account, start a new session. Moving a conversation between accounts would amount to rotating accounts, which Google's terms forbid.
- A signed-out account answers with the command to sign it in.

---

## Features

- **Antigravity's own tools in OpenCode's UI:** agy's tools appear as `antigravity.edit`, `antigravity.write`, `antigravity.shell` (and so on) with OpenCode-style inputs, and its file reads as plain `read`, so OpenChamber shows the folder of each file read (OpenCode never runs these itself); edits come back as unified diffs and commands as their output and exit code, so OpenCode and OpenChamber render file paths, diffs and command output.
- **Questions and approvals:** agy's questions use OpenCode's question tool; its permission requests follow the approval mode you pick and OpenCode's permission rules. When `agy` offers an "always allow" choice for a request, OpenCode's **Allow always** appears with `agy`'s security warning; it saves an OpenCode rule for this project, which is broader than T3 Code's "Allow for this thread". `agy` 1.5.15 offers that choice only for some requests, so most show **Allow once** and **Reject** only.
- **Attachments:** images are sent inline and text files (up to 1 MiB) as embedded files. PDFs are copied to `~/.local/state/opencode-antigravity-acp/attachments/<session>/` (or under `$XDG_STATE_HOME`), which `agy` gets with `--add-dir`, and linked; the copies are removed when the session is reset or deleted. Up to 50 MiB per message. `agy` doesn't accept audio, so audio and other files are named in the message only.
- **Token & context usage:** tracks `usage_update` context size and per-turn token usage.
- **Process & session lifecycle:** process-group teardown, stdio guards, `AbortSignal` cancellation, and cleanup when OpenCode sessions are deleted. If `agy` can't resume a session, the plugin starts a new one and says so instead of resending the conversation.
- **Model & reasoning-effort discovery:** reads models from `agy acp` (`session/new` `configOptions` + `models.availableModels`), caches them for 6 hours, and lists each with its reasoning efforts. Without a reasoning effort selected, a model uses `agy`'s default (currently High). Families T3 Code lists as legacy (Gemini 3.7 Flash, 3.6 Flash, 3.1 Pro, Gemini Pro Agent) are hidden from the model picker while `agy` still offers them. A model or effort `agy` no longer offers ends the turn with an error instead of running a different model.
- **No cost for other models:** `agy acp` starts only when an `antigravity-acp/*` model is used.
- **Desktop controls:** an `ACP` pill above the composer for approval modes, the sign-in method in use, and model refresh. Selecting an Antigravity model starts `agy acp` in the background, so the pill moves `Standby` → `Starting...` → `Connected` before the first message.

---

## Safety Guardrails & Honest Risks

### Built-in Guardrails

1. **No token extraction or spoofing:** never reads Antigravity's credential storage or changes `agy`'s headers or binary.
2. **Nothing from OpenCode's agent:** `input.system = []` and `input.tools` is reduced to OpenCode's `question` tool, used only to show agy's questions. No MCP servers are attached and no `appendSystemPrompt` is passed to `session/new` / `session/resume`.
3. **No replay:** only the latest user message and its attachments are sent. A session with another model's or another account's replies is refused, not handed over. After a rewind, the new `agy` session gets the conversation you kept, once.
4. **Fail-fast circuit breaker:** on a quota error (`RESOURCE_EXHAUSTED`, `code 429`, `API error (attempt N)`) it cancels the turn and pauses that model group (Gemini, or Claude & GPT) for 60 seconds; a permission error (`code 403`, `PERMISSION_DENIED`) stops the `agy` process and pauses every model. Pauses are per account, survive a restart, and an automatic replay after a server restart is skipped. It never retries, and never moves you to another account.
5. **Clean plugin disable / reload:** disposing mid-turn ends the stream without a retryable error, so OpenCode doesn't enter retry loops.

### Honest Risks to Know

- **Not zero-risk:** Every request runs against your real Antigravity account and shares its quota. Google's terms, rate limits and `agy acp` flags can change at any time.
- **Local CLI requirement:** Requires `agy` installed, and signed in for the Google account methods.
- **GUI surface stability:** The Desktop popover uses OpenCode v2's `gui-experimental` API (`@opencode/plugin/gui`), which is marked experimental by OpenCode and may evolve in future OpenCode releases.

---

## Prerequisites

1. **OpenCode** `>= 2.3.2`
2. **Antigravity CLI (`agy`)** installed (`agy --version` should work), and signed in for the Google account methods
   - If OpenCode Desktop launches from a GUI menu without `~/.local/bin` or `/opt/homebrew/bin` in `PATH`, the plugin automatically probes common install paths and also supports setting `AGY_BIN=/path/to/agy`.

---

## Installation

### Option 1: Install via OpenCode CLI (Recommended)

```bash
opencode plugin add @ishrakr/opencode-antigravity-acp
opencode service restart
```

*(You can also install directly from GitHub via `opencode plugin add github:ishrakr/opencode-antigravity-acp`.)*

### Option 2: Clone into OpenCode's Auto-Discovered Plugin Folder

OpenCode v2 automatically discovers local plugins placed under `~/.config/opencode/plugins/` (no build step required — the compiled `dist/gui-experimental.cjs` bundle is included):

```bash
git clone https://github.com/ishrakr/opencode-antigravity-acp ~/.config/opencode/plugins/opencode-antigravity-acp
opencode service restart
```

After restarting the OpenCode service, press `Ctrl+R` in OpenCode Desktop (if already open) and select any model under **Antigravity (ACP)** in the model picker.

---

## Controls & Slash Commands

When a model from any Antigravity provider is active, an **`ACP`** pill appears above the composer:

- **Approval mode:**
  - `Auto` — Approves edits and shell commands automatically.
  - `Accept edits` — Approves file edits; prompts before shell commands.
  - `Ask` — Prompts before file edits and shell commands.
  - `Plan` — Creates a plan before executing changes.
- **Sign-in:** the chip in the popover shows the method in use, such as `Google account`, and the account name for an extra account.
- **Actions & Slash commands:**
  - `/agy-reset` — Disposes and resets the active Antigravity ACP session for the current session.
  - `/agy-reload` — Reads the current account's models and reasoning levels from `agy acp` again and reloads providers.

---

## Quota in OpenChamber

[`openchamber-quota/`](./openchamber-quota) is an OpenChamber extension that shows your Antigravity 5-hour and weekly limits per model group in an **Antigravity** section of Work Status. It reads them from `agy`'s own `/quota` command, for your normal `agy` login and every [separate account](#separate-accounts), and runs no model turn. Add the folder in **Settings → Extensions** and allow its local service.

---

## Development

```bash
bun install
bun run typecheck
bun test
bun run build:gui
```

## Contributing & Security

- See [CONTRIBUTING.md](./CONTRIBUTING.md) for development workflow and safety invariants.
- See [SECURITY.md](./SECURITY.md) for the security model and reporting guidelines.

## License

[MIT](./LICENSE) © system1970
