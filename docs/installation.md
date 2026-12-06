# Installation

## Requirements

| What | Version | Check |
| :--- | :--- | :--- |
| OpenCode (Desktop, CLI or server) | 2.3.2 or later | `opencode --version` |
| Antigravity CLI (`agy`) | a current release | `agy --version` |
| Node.js | 18 or later, only for the `agy-accounts` command | `node --version` |

Install the Antigravity CLI from [antigravity.google](https://antigravity.google). It installs to `~/.local/bin/agy` on macOS and Linux.

### Sign in to `agy`

For the Google account methods (the default), sign in once before using the plugin:

```bash
agy
```

On a machine without a browser, such as over SSH:

```bash
agy acp --login
```

It prints a Google link; open it on any device, sign in, and paste the code back. The API key and Agent Platform methods need no `agy` login; see [Sign-in methods](./sign-in.md).

### When OpenCode can't find `agy`

OpenCode Desktop started from a desktop menu often has no `~/.local/bin` or `/opt/homebrew/bin` in its `PATH`. The plugin looks in `PATH` and then in these places:

- macOS and Linux: `~/.local/bin/agy`, `~/bin/agy`, `/opt/homebrew/bin/agy`, `/usr/local/bin/agy`, `/opt/Antigravity/bin/agy`, `/usr/bin/agy`
- Windows: `%LOCALAPPDATA%\Programs\Antigravity\bin\agy.exe`, `%USERPROFILE%\.local\bin\agy.exe`

If `agy` is elsewhere, set `AGY_BIN` in the environment OpenCode starts with:

```bash
AGY_BIN=/path/to/agy
```

## Install the plugin

### From GitHub (recommended)

```bash
opencode plugin add github:ishrakr/opencode-antigravity-acp
opencode service restart
```

To pin a commit, add it after `#`:

```bash
opencode plugin add github:ishrakr/opencode-antigravity-acp#26832e1
```

This adds an entry to the `plugins` list of your global `opencode.json`:

```jsonc
{
  "plugins": ["github:ishrakr/opencode-antigravity-acp"]
}
```

To pass options, such as a [sign-in method](./sign-in.md), use the object form instead:

```jsonc
{
  "plugins": [
    {
      "package": "github:ishrakr/opencode-antigravity-acp",
      "options": { "authMethod": "oauth-personal" }
    }
  ]
}
```

### From npm

The package is published as `@ishrakr/opencode-antigravity-acp` when a version tag is released. Once it is on npm:

```bash
opencode plugin add @ishrakr/opencode-antigravity-acp
opencode service restart
```

### From a local clone

OpenCode loads plugins placed in `~/.config/opencode/plugins/`. Nothing needs building: the GUI bundle and the `agy-accounts` command are committed.

```bash
git clone https://github.com/ishrakr/opencode-antigravity-acp ~/.config/opencode/plugins/opencode-antigravity-acp
opencode service restart
```

## Check that it works

1. Restart OpenCode. In OpenCode Desktop, press `Ctrl+R` if it was already open.
2. Open the model picker. **Antigravity (ACP)** lists the models your account may use. The list is read from `agy` in the background after OpenCode starts, so it can take a few seconds the first time.
3. Pick a model. An **ACP** pill appears above the composer and goes from `Standby` to `Starting...` to `Connected`.
4. Send a message.

If the provider doesn't appear, see [Troubleshooting](./troubleshooting.md#no-antigravity-provider-in-the-model-picker).

## The `agy-accounts` command

The plugin ships a small command for [extra accounts](./accounts.md). Run it in any of these ways:

```bash
# Without installing anything
npx --package=github:ishrakr/opencode-antigravity-acp agy-accounts list

# From a clone
node /path/to/opencode-antigravity-acp/bin/agy-accounts.js list

# Installed globally, then just: agy-accounts list
npm install -g github:ishrakr/opencode-antigravity-acp
```

## Updating

Update the plugin:

```bash
opencode plugin update            # npm installs
opencode plugin add github:ishrakr/opencode-antigravity-acp   # GitHub installs: add it again
opencode service restart
```

For a local clone, `git pull` in its folder and restart OpenCode.

Update the Antigravity CLI with `agy update`. Antigravity sessions that are already running keep the old binary until OpenCode restarts them; `/agy-reset` restarts the current session's `agy`.

## Optional: quota in OpenChamber

If you use OpenChamber, add the quota extension to see each account's remaining quota. See [openchamber-quota](../openchamber-quota/README.md).

## Uninstalling

```bash
opencode plugin remove github:ishrakr/opencode-antigravity-acp
opencode service restart
```

The plugin's own files live in `~/.local/state/opencode-antigravity-acp/` (extra accounts, their logins, PDF copies). Remove extra accounts first with `agy-accounts remove <name>`, or delete that folder. Your normal `agy` login in `~/.gemini` is `agy`'s own and is left alone.
