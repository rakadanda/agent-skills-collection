# antislop agent plugins — detail

Install, update, and removal for the ten plugin doors. Plugin routes load antislop from the repository through the agent's own manager; nothing is copied into your project unless a section says otherwise. Pick one route per agent. Main guide: `GUIDE.md`.

## Claude Code plugin

### Install

In a Claude Code session, run these two:

```text
/plugin marketplace add https://github.com/miqdadbadjuber/anti-slop
/plugin install antislop@anti-slop
```

### Update

Claude Code switches automatic updates off for third-party marketplaces, so this one is manual:

```bash
claude plugin update antislop@anti-slop
```

If you would rather it updated itself, open `/plugin`, go to Marketplaces, select `anti-slop`, and enable auto-update. Either way, Claude Code keeps its own copy of the plugin under `~/.claude/plugins/cache/`, so restart it or run `/reload-plugins` for the new version to take effect.

### Remove

```text
/plugin uninstall antislop@anti-slop
```

Adding the marketplace and installing the plugin are two separate steps, so removing the plugin leaves the marketplace behind. `/plugin marketplace remove anti-slop` removes that too, and it also uninstalls any plugin that came from it.

## Antigravity plugin

### Install

```bash
agy plugin install https://github.com/miqdadbadjuber/anti-slop
```

Its `rules/` component loads antislop in every session, so there is no pointer to write and nothing else to do.

### Update

Antigravity has no plugin update command, so run the same install command again. It clones fresh and replaces the plugin folder:

```bash
agy plugin install https://github.com/miqdadbadjuber/anti-slop
```

### Remove

```bash
agy plugin uninstall antislop
```

`agy plugin disable antislop` switches it off without deleting it. The plugin lives in `~/.gemini/config/plugins/antislop/`.

## Codex plugin

### Install

```bash
codex plugin marketplace add miqdadbadjuber/anti-slop
codex plugin add antislop@anti-slop
```

### Update

```bash
codex plugin marketplace upgrade anti-slop
```

That one command is both the marketplace refresh and the plugin update, because the plugin installs from a folder inside the same repository. There is no `codex plugin update`.

### Remove

```bash
codex plugin remove antislop@anti-slop
```

## Cursor plugin

### Install

Add the repository as a plugin marketplace with the Cursor Agent CLI:

```bash
agent plugin marketplace add https://github.com/miqdadbadjuber/anti-slop
```

Then, inside Cursor, open Customize in the sidebar, find antislop, and select Install, choosing project or user scope. From the dashboard, Dashboard → Plugins → Add Marketplace → Import from Repo does the same.

### Update

Cursor indexes the marketplace on its own side, so a new version arrives when that index refreshes:

```bash
agent plugin marketplace update https://github.com/miqdadbadjuber/anti-slop
```

In the dashboard you can also enable Auto Refresh for the marketplace, or press Refresh by hand. Cursor re-indexes a marketplace at most once every ten minutes. If new plugins were added to the repo, re-importing the repository URL is what picks them up.

### Remove

Cursor documents no plugin uninstall command, so remove the plugin from the Customize panel. To drop the marketplace as well:

```bash
agent plugin marketplace remove anti-slop
```

## Kimi Code plugin

### Install

In a Kimi Code session:

```text
/plugins install https://github.com/miqdadbadjuber/anti-slop
```

The URL resolves to the latest release. Plugin changes do not reach the session you ran the command in, so run `/reload` or `/new` afterwards. Kimi Code installs plugins per user, and has no project scope for them, so one install covers every project. Its `systemPromptPath` loads the antislop pointer in every session, so there is nothing else to do.

### Update

Kimi Code has no plugin update command, so run the same install command again:

```text
/plugins install https://github.com/miqdadbadjuber/anti-slop
```

`/plugins` then Enter on the antislop row in the Installed tab does the same. Either way, run `/reload` or `/new` after it.

### Remove

```text
/plugins remove antislop
```

It asks for confirmation. `/plugins disable antislop` switches it off without removing it. Removing only deletes the installation record, so the copy under `$KIMI_CODE_HOME/plugins/managed/antislop/` (default `~/.kimi-code/plugins/managed/antislop/`) stays on disk until you delete it.

## Cline plugin

### Install

```bash
cline plugin install https://github.com/miqdadbadjuber/anti-slop.git
```

The plugin registers no tools and no hooks. Its whole payload is the `skills/` folder it bundles, which Cline discovers when the plugin is installed, so there is no pointer to write and nothing is copied into your project.

> **Before you pick this one.** Cline's own documentation limits plugins to the SDK, the CLI, and Kanban, and states that the feature does not apply to the VS Code and JetBrains extensions. So this door is for a Cline CLI install. If you run Cline inside an editor, use [The installer](GUIDE.md#the-installer) instead: it writes the same skills into `.cline/skills/`, which both the CLI and the extensions read.

### Update

Cline replaces an existing install only when you say so, so the update carries `--force`:

```bash
cline plugin install https://github.com/miqdadbadjuber/anti-slop.git --force
```

Without it, Cline keeps what is installed and tells you so.

### Remove

Cline's documentation page covers only `cline plugin install`, but the CLI ships the other half:

```bash
cline plugin uninstall antislop
```

`remove` and `rm` are aliases, and `--cwd .` makes Cline search the project's `.cline/plugins/` before the global one. If your CLI does not have the command yet, delete the folder that holds antislop's `skills/` under `~/.cline/plugins/_installed/` instead; the folder name carries a source hash, so open it and check before deleting. Nothing was copied into your project, so either way that is the whole removal.

## Oh My Pi plugin

### Install

Oh My Pi reads the catalog this repository keeps at `.omp-plugin/marketplace.json`, and it resolves the plugin's manifest from there: `.claude-plugin/plugin.json`, the same file the Claude Code door uses, is what points at the `skills/` folder. Add the marketplace once, then install the plugin:

```bash
omp plugin marketplace add miqdadbadjuber/anti-slop
omp plugin install antislop@anti-slop
```

Or from inside an active Oh My Pi session:

```text
/marketplace add miqdadbadjuber/anti-slop
/marketplace install antislop@anti-slop
```

### Update

```bash
omp plugin marketplace update anti-slop
omp plugin upgrade antislop@anti-slop
```

### Remove

```bash
omp plugin uninstall antislop@anti-slop
```

To drop the marketplace as well:

```bash
omp plugin marketplace remove anti-slop
```

## DeepSeek Harness plugin

### Install

Open **Plugins**, choose **Add plugin**, paste this package name, and select **Install**:

```text
antislop-ai
```

That is the desktop route, and the desktop app carries its own package manager, so there is nothing to install first.

From a terminal instead, name the profile you use. A CLI install needs pnpm on your PATH:

```bash
dsh plugin --profile desktop add antislop-ai
```

pnpm holds back a package published in the last 24 hours, so an install made on release day can land on the previous version. Name the version to take the newest one, for example `antislop-ai@4.1.1`.

The plugin registers all seven skills as bundled skills. A folder install of the same skill outranks it, so pick one route per agent.

### Update

DeepSeek Harness lists an update when a newer `antislop-ai` is on npm, and the same 24-hour hold applies. If the button is not there, remove the plugin and add it again, naming the version:

```bash
dsh plugin --profile desktop remove antislop-ai
dsh plugin --profile desktop add antislop-ai@4.1.1
```

### Remove

```bash
dsh plugin --profile desktop remove antislop-ai
```

In the desktop app, use the plugin menu on the Plugins page. Removing the bundle leaves a folder-based install alone.

## Muse Code plugin

### Install

Muse Code keeps its plugin system behind an opt-in flag, so set it first in the shell you use. Every command below needs that same shell. On macOS, Linux, or Git Bash:

```bash
export MUSE_EXPERIMENTAL_PLUGINS=1
```

On Windows, in PowerShell:

```powershell
$env:MUSE_EXPERIMENTAL_PLUGINS = "1"
```

Then add the marketplace and install the plugin:

```bash
muse plugins marketplace add anti-slop miqdadbadjuber/anti-slop
muse plugins install antislop@anti-slop
```

Skills load without another step. The contrast MCP server does not, so approve the plugin to enable it:

```bash
muse plugins approve antislop
```

The repository becomes a marketplace named `anti-slop`, and the plugin inside it is `antislop`. Muse Code labels this plugin system experimental, so a later release may change the flag or the commands.

### Update

```bash
muse plugins marketplace update anti-slop
muse plugins update antislop
muse plugins approve antislop
```

A changed package resets the approval, so the last line is needed again after every update.

### Remove

```bash
muse plugins remove antislop
```

To drop the marketplace as well:

```bash
muse plugins marketplace remove anti-slop
```

## Qoder plugin

### Install

Qoder imports a plugin from a local folder, so clone this repository first:

```bash
git clone https://github.com/miqdadbadjuber/anti-slop.git
```

Then open **Settings > Plugins** in Qoder, click **+ Create Plugin**, and choose the import-from-local-folder option. Point it at the folder you cloned. Qoder reads `.qoder-plugin/plugin.json`, which declares `skills/`, so all seven skills load from the plugin.

The plugin keeps its own copy under `~/.qoder/plugins/cache/`, so nothing is added to your project and there is no pointer to write.

Qoder's documentation also names the skills.sh tool as an install route for it:

```bash
npx skills add miqdadbadjuber/anti-slop -a qoder
```

Pick one route per agent. If you want the folders in your project or home directory instead, [The installer](GUIDE.md#the-installer) writes `.qoder/skills/` and `~/.qoder/skills/`.

### Update

Import the newer release over the installed plugin: pull the clone, then import the same folder again in **Settings > Plugins**. `npx antislop-ai --update` names the plugin copy it finds and prints this route's update line, but the plugin store is Qoder's to replace. Start a new session afterwards.

### Remove

Open **Settings > Plugins**, find antislop, and remove it. That deletes the store copy. A folder install made with [The installer](GUIDE.md#the-installer) is separate and stays until you delete `.qoder/skills/` or `~/.qoder/skills/`.
