# Where each agent reads antislop from — detail

Installer folder table, global-install exceptions, shared-folder collisions and who wins them, pointer files, and the Hermes, Pi, and Muse Code trust steps. Main guide: `GUIDE.md`.

The installer writes into the folder your agent reads. This is what it writes and where:

| Agent | Reads antislop from |
|-------|---------------------|
| Claude Code | `.claude/skills/` |
| Codex | `.codex/skills/` |
| Antigravity | `.agents/skills/` |
| OpenCode | `.opencode/skills/` |
| Cursor | `.cursor/skills/` |
| Cline | `.cline/skills/` |
| Amp | `.agents/skills/` |
| Gemini CLI | `.gemini/skills/` |
| Hermes | `.hermes/skills/` |
| GitHub Copilot | `.agents/skills/` |
| Kimi Code | `.agents/skills/` |
| DeepSeek Harness | `.agents/skills/` |
| Muse Code | `.agents/skills/` |
| Kilo Code | `.agents/skills/` |
| Qoder | `.qoder/skills/` |
| Pi | `.pi/skills/` |
| Qwen Code | `.qwen/skills/` |

### Global installs differ for six agents

A global install writes the same folder under your home directory, with six exceptions.

- OpenCode documents its global skills folder as `~/.config/opencode/skills/`, so the installer writes there rather than to `~/.opencode/skills/`, which OpenCode still reads but does not document.
- Antigravity reads a project's `.agents/skills/`, but under your home directory it reads `~/.gemini/config/skills/` and not `~/.agents/skills/`, so the installer writes there on a global install.
- Codex goes the other way: it marks its own `~/.codex/skills/` as the deprecated user location and documents `~/.agents/skills/` in its place, so a global Codex install writes the shared folder.
- Amp documents `~/.config/agents/skills/` as its user-level folder, so a global install writes there and not to `~/.agents/skills/`, which Amp still reads at a lower rank.
- Pi is the fifth: a project install writes `.pi/skills/`, and `~/.pi/agent/skills/` at user level, which is not the shared folder either.
- Qwen Code is the sixth: a project install writes `.qwen/skills/`, and a global install writes the shared `~/.agents/skills/`, which Qwen reads at both scopes without configuration.

Copilot, OpenCode, Kimi Code, Pi, DeepSeek Harness, Muse Code, Kilo Code, and Qwen Code read that home-level folder too, so a global install reaches them through the folder name a project install uses.

### Eight agents share one folder

Antigravity, Copilot, Kimi Code, Amp, DeepSeek Harness, Muse Code, Kilo Code, and Qwen Code all read `.agents/skills/`. Copilot also reads `.github/skills/` and `.claude/skills/`, and Kimi Code also reads `.kimi-code/skills/`, but there is no reason to write a second copy, so picking them together installs once.

Kilo Code also documents a `.kilo/skills/` folder of its own, and it loads `.claude/skills/` when Claude Code Compatibility is enabled, which is off by default. The installer writes only the shared folder, which Kilo loads by default. If you already keep skills in `.kilo/skills/`, do not copy antislop there as well: Kilo does not document which copy wins.

Cline is the exception to the pattern: its own folder is `.cline/skills/`, and it reads `.claude/skills/` beside it, so there is a real second copy to worry about. Amp sits in both groups, because it shares the folder above and also reads `.claude/skills/`. Pi belongs to the second group only: its own folder is `.pi/skills/`, and it reads `.agents/skills/` beside it. Qwen Code sits in both groups as well: its own folder is `.qwen/skills/`, and it reads `.agents/skills/` beside it.

### Nine agents read more than one folder, and that is a problem

OpenCode loads skills from `.opencode/skills/`, `.claude/skills/`, and `.agents/skills/`, and its documentation asks that skill names be unique across every location while never saying which copy wins if they are not. Codex walks `.agents/skills/` up from the working directory, Hermes reads both `.hermes/skills/` and `.agents/skills/`, Cline and Amp each load `.claude/skills/` beside their own folder, Copilot loads `.claude/skills/` beside the shared `.agents/skills/`, Muse Code loads both that folder and `.codex/skills/` beside the shared one, Pi loads `.agents/skills/` beside its own, and Qwen Code loads `.agents/skills/` beside `.qwen/skills/`.

So a collision takes two selections: OpenCode, Cline, Amp, Copilot, or Muse Code beside Claude Code; Muse Code beside Codex; or Codex, Hermes, Pi, or Qwen Code beside any of Antigravity, Copilot, Kimi Code, Amp, DeepSeek Harness, Muse Code, or Kilo Code; or OpenCode beside any of those. The same skill names then land in two folders that one agent reads. The installer names that when it happens, and the fix is to remove the copy you do not need, usually the `.opencode/skills/` one, since OpenCode reads the other folder by its own documentation.

Two of the nine also resolve a collision that comes from scope rather than from two folders, and they resolve it the unusual way round: Cline and Amp both let a global skill outrank a project skill of the same name, so a stale global install silently wins over a fresh project one. Their own documentation is the source for that. Pi settles a collision of its own, in the opposite direction: project `.pi/skills/` outranks both the shared `.agents/skills/` and the user-level `~/.pi/agent/skills/`, which its own loader was read for. Muse Code settles one the same way round: it reads `.agents/skills/` first, then `.codex/skills/`, then `.claude/skills/`, so the shared copy wins. The other agents here do not settle it.

### The pointer file each agent reads

On a project install the installer also writes the pointer that reloads antislop every session: into the project's `AGENTS.md` for Codex, Antigravity, OpenCode, Cursor, Cline, Amp, Hermes, Copilot, Kimi Code, Pi, DeepSeek Harness, Muse Code, Kilo Code, and Qoder, into `CLAUDE.md` for Claude Code, into `GEMINI.md` for Gemini CLI, and into `QWEN.md` for Qwen Code.

Qwen Code loads `QWEN.md` and `AGENTS.md` together, so its pointer goes into `QWEN.md`: one block per file, even when another agent's install also writes `AGENTS.md` in the same project.

For OpenCode that is the whole mechanism: it loads the skill folders from `.opencode/skills/` and reads the pointer from `AGENTS.md`, which was verified against the opencode CLI.

### Claude Code reads AGENTS.md too, since v2.1.277

antislop still writes `CLAUDE.md` for it, because the two are not equal: Claude reads `AGENTS.md` only when no `CLAUDE.md` or `CLAUDE.local.md` exists in the working directory or any directory above it. In a project that has one, an `AGENTS.md`-only pointer would be ignored without an error. The setting under Project instructions in `/config` can change that, and `AGENTS.md` is not read at all on Bedrock, Vertex, or Foundry.

### Hermes needs one more step

Hermes reads a project's `.hermes/skills/`, and a project's skills outrank your global ones, but it will not load skills out of a cloned repository until you say that repository is yours. After a project install, run this once in that project:

```bash
hermes skills trust
```

It prints the folder it trusted and how many skills will now load. Hermes tells you this itself, with a banner naming the command, so a forgotten step is loud rather than silent. Run `hermes skills untrust` to take it back.

> **One caveat on versions.** Project skills are a newer Hermes feature. The official installer tracks the newest code and has it. The `hermes-agent` package on PyPI is older and does not, so if `hermes skills trust` is not a command your Hermes knows, either update Hermes or install antislop globally instead.

### Pi needs one more step, and it is not the same one

Pi's trust gate (see The Pi package in `GUIDE.md`) covers `.pi/skills/` and the shared `.agents/skills/` alike, and unlike Hermes it has no command for granting trust. The setting `defaultProjectTrust` decides what happens when Pi cannot ask, in print, JSON, or RPC mode. Context files are not gated, so the `AGENTS.md` pointer loads either way: the skills stay dark until you answer, while the pointer already says antislop is installed.

### Muse Code asks before it loads project skills

Muse Code gates project skills behind a trust decision, `.agents/skills/` included. The first time `muse` runs in a project it asks whether to trust the workspace and remembers the answer. Until then the skills stay dark, and `muse skills list` reports `project-skills-untrusted`. The `--trust-workspace` flag trusts the folder for a single run without saving the answer.

A global install and the plugin door are not gated, because neither reads the project.

### Gemini CLI is legacy support

Consumer access ended on 18 June 2026 and Antigravity replaced it, but it was not a total shutdown: enterprise Code Assist licenses and paid API keys still work, and the repository is still maintained. The installer still writes into `.gemini/skills/` for existing Gemini CLI setups.
