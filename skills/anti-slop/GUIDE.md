# The antislop guide

antislop is a set of rules and optional skills for the AI assistant you already use, preventing generic UI, copy, and code comments. Use this guide to choose an installation route and follow its install, update, or removal steps; per-agent plugin commands, skill pattern lists, and folder-collision rules are in the detail files at the end.

## What is antislop?

A rulebook the assistant reads when a task touches UI, web pages, user-facing copy, or code comments, plus optional skills that go deeper into one kind of work.

- **40 rules in three tiers.** Hard Gate rules are absolute. The other two ask whether a choice has a purpose, and reject technique that has none.
- **A Delivery Gate.** Before anything ships, the assistant runs a mandatory PASS/FAIL report you can check.
- **A Liveliness Toolkit.** Three dials and a Design Read, so the result comes out alive rather than merely clean.
- **Seven skills** (one core, six on demand) and **two usage modes** (During, After), detailed under Skills and Reference below.

It is a filter, not a style guide: it never picks your colors, fonts, or layout. Direction stays yours, in a `DESIGN.md` you write or in what you tell the assistant.

Slop is the default AI look and sound: the same color-fading banner, rounded cards, and "Unlock the power of..." headline; excited text that says nothing; pages fine in a screenshot but failing real people (text blending into its background, keyboard-only users locked out). Use antislop to build a page or app, write or rewrite copy, keep a page usable (contrast, keyboard, focus, button states), clean code comments, or check existing work. The core covers all of it; skills go deeper.

### What antislop does not do

It never beautifies on its own or invents direction. Put a specific look in `DESIGN.md` and the AI builds toward it; without one, the AI labels its work "draft without direction" instead of passing it off as finished, and a sterile result means missing direction, not a failed filter. If `DESIGN.md` asks for something antislop counts as slop, it names the element and the rule and asks whether to keep it. Bold or unusual direction is not slop, and stays.

## Skills

A skill is an optional folder (with a `SKILL.md` inside) that goes deeper into one concern. The core works alone and is a complete filter; skills reference the core rules by number and never duplicate them, so adding one does not change the core. Pick by the work — several if more than one kind, or none:

- **antislop** — the core, loaded for UI, copy, or code comment work. All 40 rules and the Delivery Gate live here.
- **antislop-ui** — build or restyle anything visible: color, layout, cards, buttons, motion. Sized media and load priority are built in.
- **antislop-copywriting** — write or edit text: headlines, buttons, emails, prose. Removes the excited, empty voice and the made-up numbers.
- **antislop-human** — real people have to use the result: readable colors, keyboard use, visible focus, button states, pointer affordances, WCAG 2.2 references, the contrast checker.
- **antislop-layoutmobile** — the same page on phone and desktop: reflow, breakpoints, overflow, tap targets, mobile navigation.
- **antislop-code** — write or review code comments: remove the ones an AI adds out of habit, keep the ones that carry information.
- **antislop-pixel** — reproduce a page from a reference, or a measured design spec from one: a screenshot, live link, or recording returns HTML and CSS, or `design.md`.

These names are what you pick in the installer and what the single-file wizard asks for. The pattern names each skill checks are in `GUIDE-SKILLS.md`.

## Install, update, and remove

Pick one route, to avoid maintaining duplicate installations. Unless a route says otherwise, updates are manual. After installing or updating, start a new agent session: skills load when a session starts, so an open session keeps the version it already loaded.

| Route | What it does | Works on |
|-------|--------------|----------|
| The installer | Copies the skill folders into your project or home folder; the only route that detects installed agents | Seventeen agents, no setup beyond a terminal |
| The skills directory | Copies the same folders using the skills.sh tool, with no session pointer | The agents that directory supports |
| Ten plugin doors | Loads antislop straight from this repository through the agent's own manager, nothing copied | Claude Code, Antigravity, Codex, Cursor, Qoder, Kimi Code, Cline, Oh My Pi, DeepSeek Harness, Muse Code |
| The Pi package | Loads antislop through Pi's own package manager, nothing copied | Pi |
| The single file | One Markdown file you hand to any AI | Anything that reads text, including a phone |

Choose: project/global with agent detection → installer; skills.sh folders → skills directory; agent's plugin manager → a plugin door (`GUIDE-PLUGINS.md`); Pi-managed → Pi package; chat app or phone → single file.

### Before you start

Most routes need a terminal (Windows: Start, type `powershell`; macOS: Cmd+Space, type `terminal`; Linux: open your terminal). Without one, or if you cannot install software, go straight to the single file. The installer and skills directory need Node.js 20.12 or newer: check `node -v` (`v20.12.0`+ is ready); older stops the installer, so update first, and on an error install Node from [nodejs.org](https://nodejs.org) and reopen the terminal.

### The installer

Copies the skill folders into the folder you choose, and writes the pointer that reloads antislop every session. It covers seventeen agents — including OpenCode, Amp, Gemini CLI, Hermes, GitHub Copilot, Kilo Code, Qoder, and Qwen Code — and detects which ones you have.

**Install.** Go to your project folder (`cd ~/projects/my-site` with your real path, or type `cd ` and drag the folder in; check with `ls` or Windows `dir`). Then run:

```bash
npx antislop-ai
```

The first run downloads antislop, so give it a few seconds. Answer four questions (arrow keys to move, Space to select, Enter to confirm):

- Extra skills to install. The core is always included. Pick the extras that match your work, or none.
- Install location. `This project` writes into the folder you are standing in and adds the session pointer; `Everywhere` writes into your home folder, covers all projects, and adds no pointer. Choose `This project` the first time.
- Which agent(s). It pre-checks the agents it found in your project. Pick yours; if it is not pre-checked, pick it anyway and the installer creates the folder.
- Install N skill(s) now? Yes.

Success prints, for example:

```
◇ Pointer written to AGENTS.md
└ Installed 2 skill(s) into 1 agent folder(s).
antislop is ready. The next agent session loads it.
```

Start a new session, then confirm it loaded by asking something only the rules would answer, such as "what does antislop's R-02 say?"

**Update.** The installer copies files, so your project holds a snapshot. `npx antislop-ai --update` looks in the current project and your home directory, replaces every antislop folder it finds, keeps the skill selection each folder was installed with, and prints the release it replaced next to the one it wrote. It asks nothing, so it suits scripts. It also covers the skills directory route, because both write the same folders into the same places and nothing on disk records which one you used. `npx antislop-ai --version` shows which version the installer would fetch before you run it.

Or rerun `npx antislop-ai` with the same answers. At existing folders it prints what it found (e.g. `▲ Already here: antislop 3.2.29. This installer carries 4.1.1.`), then asks: `Overwrite them` is the update; `Keep what is there` installs nothing. Only its own skill folders are written and the pointer block is replaced in place (ten runs, one block), so picking Keep by mistake breaks nothing — you stay on the old version, and it says so.

**Remove.** Two things to delete: (1) the skill folders it copied — each looks like `antislop` or `antislop-something`, inside your agent's skills folder (`.claude/skills/`, `.agents/skills/`, and so on; see `GUIDE-AGENT-FOLDERS.md`) — delete only those folders; (2) the pointer block in `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, or `QWEN.md`, from `<!-- antislop:start -->` to `<!-- antislop:end -->` including both marker lines, or the whole file if it holds nothing else. Nothing else was added to your project.

### The skills directory

[skills.sh](https://skills.sh/miqdadbadjuber/anti-slop) is an open directory of agent skills, and antislop is listed there. This route copies the same folders the installer writes, with no questions and no session pointer.

```bash
npx skills add miqdadbadjuber/anti-slop
```

Add `-g` for a global install, `--skill <name>` for one skill, or `--skill '*'` for every skill; run `--list` first to see what is available. For the pointer as well, run `npx antislop-ai` afterwards, pick the same skills and agent, and choose `Keep what is there` when it says the folders already exist: that keeps your copies and adds only the pointer.

Update with `npx skills update` (`-p` this project, `-g` global, `-y` skip the scope question); `npx antislop-ai --update` covers this route too. Remove with `npx skills remove` (selection menu with no names, `--all` for every skill it installed, `-g` for the global copies), or delete the folders by hand as under the installer — there is no pointer block to remove.

### Agent plugins

Use the plugin route for the agent you run; each of the ten has its own install, update, and removal commands in `GUIDE-PLUGINS.md`, and none copies antislop into your project. Two warnings worth knowing before you choose: Cline's plugin door is for the Cline CLI only, not its VS Code and JetBrains extensions (use the installer there), and Muse Code's plugin system is experimental behind the `MUSE_EXPERIMENTAL_PLUGINS=1` flag.

### The Pi package

Pi fetches and installs the skills itself, from the `pi` key in this repository's root `package.json`. It is the one route that is not a plugin and not a folder copy.

```bash
pi install git:github.com/miqdadbadjuber/anti-slop
```

That writes the package declaration to `~/.pi/agent/settings.json`, covering every project; add `-l` to write this project's `.pi/settings.json` instead, covering this repository only. Pi gates everything it loads out of a project, including the skills, behind a trust decision, and it has no command for granting it: Pi asks on the first run, `/trust` saves your answer, and `--approve` answers it once for an automated run. Context files are the exception, so `AGENTS.md` loads either way. Pi also reads the shared `.agents/skills/` folder at both scopes, so the installer reaches it too if you would rather not have Pi hold a package declaration.

Update with `pi update --extensions`, which reconciles everything you added, or run the install command again; nothing is copied, so there is no folder to replace and no pointer to refresh, and a `-l` install loads after project trust is granted. Remove with `pi remove git:github.com/miqdadbadjuber/anti-slop`, which deletes the entry from Pi's `packages` list (`~/.pi/agent/settings.json`, or `.pi/settings.json` for `-l`); `pi list` shows what Pi still has configured. That is the whole removal.

### The single file

One Markdown file you hand to any AI: no terminal needed, nothing installed. Use it when you have no terminal, or your AI is a chat window you cannot run commands in. `antislop.md` is plain text, so any AI can read it.

Download it once, either from the [repository page](https://github.com/miqdadbadjuber/anti-slop) (open `antislop.md`, click Download) or from the terminal:

```bash
curl -o antislop.md https://raw.githubusercontent.com/miqdadbadjuber/anti-slop/main/antislop.md
```

Give the file to your AI. File-working AIs (Claude Code, Codex, Cursor): save it beside your work, asking the AI which folder if unsure. Chat windows: copy the whole file and paste it in. Then say: "Read `antislop.md` and follow its install instructions. I want the UI and copywriting skill" (pasted: "Follow the install instructions I pasted…"). Say "core only" to skip skills.

Answer the wizard's questions: it confirms which skills you want and asks when antislop should apply — during (while the AI works) or after (to check finished work). Pick during for new work. The skill announces the active mode and its source; saving a preference so it stops asking is under Usage modes below.

Update by downloading the file again and replacing your copy; nothing else updates, since this route installs no folders. Remove by deleting your `antislop.md`, or removing it from the chat project's reference material if you attached it there.

### On a phone

The single file route, plus how to hand the file to the app: the installer, skills directory, and plugin doors all need a terminal, so none runs on a phone. Updating and removing are the same as the single file.

- Claude Projects, ChatGPT Projects, and Gemini Gems accept a file as reference material on a phone: attach `antislop.md` and add a short instruction to follow it. Simplest route; the file is far below every published limit.
- Claude Skills behaves most like a real install and runs in the Claude apps, but upload is on the web, so use a computer: enable code execution (Settings > Capabilities), then Customize > add a skill, uploading each skill folder zipped with the folder at top level. Upload the core too; other skills reference its rules by number.
- Honest difference: in a coding agent antislop is a skill the agent is built to follow; in a chat app it is reference context, not a gate, and no chat app runs the Delivery Gate. The rules still help tone and structure, but nothing enforces them.
- Do not try to install it from a terminal on a phone. Android has Termux and it can run Node, but it is officially experimental; on iOS there is no supported way at all.

## Reference

### Which version do I have?

Nothing notifies you of a new version; the current one is on the [releases page](https://github.com/miqdadbadjuber/anti-slop/releases) and the [README](README.md) badge. Yours is in the installed `antislop` folder's `VERSION` file, or ask your agent "which antislop version is installed?" No `VERSION` file means it predates that file — update without checking further. The installer prints both versions itself.

### Usage modes

antislop runs one of two ways, and by default the agent asks which on the first UI task in a session; tasks with no UI, copy, or interface surface do not trigger the question. **During** guides the work as it is built and closes with the Delivery Gate report. **After** audits work you already have and lists what to fix.

To stop that question, save a preference once: `npx antislop-ai --mode during`. `--mode after` saves the other mode, `--mode ask` restores the question in every session, and `--mode` on its own prints the setting. The preference is shared, so one command covers every agent and every project. It lives in `~/.config/antislop/settings.json` on Linux and macOS and in `%APPDATA%\antislop\settings.json` on Windows, falling back to `~/.config` if `%APPDATA%` is unset. A mode you ask for in the current chat still wins for that session and never changes the saved one. If your agent can write files, asking it to remember a mode works too.

### Where each agent reads antislop from

The installer writes into the folder your agent reads — for example `.claude/skills/` for Claude Code, `.agents/skills/` shared by eight agents, `.pi/skills/` for Pi. Global installs differ for six agents, nine agents read more than one folder (so the same skill names can land in two folders one agent reads, with only some agents settling which copy wins), the pointer file differs by agent (`AGENTS.md` for most, `CLAUDE.md`, `GEMINI.md`, `QWEN.md`), and Hermes, Pi, and Muse Code each gate project skills behind a trust step. The full table, those rules, and Gemini CLI's legacy status are in `GUIDE-AGENT-FOLDERS.md`; open it when a folder, collision, pointer, or trust question is the problem.

## Something is wrong

Most first-run problems are one of three things: the skills are not loading (they load when a session starts, so start a new one after installing); your agent needed an extra step (Hermes wants `hermes skills trust` in the project, and Pi and Muse Code ask a trust question the first time they run); or the folder is not where your agent looks (see `GUIDE-AGENT-FOLDERS.md`).

If none of those is it, open a [bug report](https://github.com/miqdadbadjuber/anti-slop/issues/new?template=bug_report.yml). Name your agent and its version, and say what you expected instead; the template also asks for the route you installed by, your operating system, and the output you saw, so a report that uses it can be acted on in one round instead of two.

## Where is this going?

antislop is packaged four ways at once: standard skill folders; native plugins for Claude Code, Antigravity, Codex, Cursor, Kimi Code, Cline, Oh My Pi, DeepSeek Harness, Muse Code, and Qoder; a Pi package read from the root `package.json`; and the single-file core that works anywhere. Agent support grows over time. For the current release and what comes next, see the [roadmap](ROADMAP.md); for the product at a glance, the [README](README.md).

## Contributing

No permission is needed to open an issue; a missed slop pattern is worth a [rule gap report](https://github.com/miqdadbadjuber/anti-slop/issues/new?template=rule_gap.yml), where a paste of what got through beats a description. Before a pull request read [CONTRIBUTING.md](CONTRIBUTING.md) (checks, where the version is written, what moves with it; the [PR template](.github/PULL_REQUEST_TEMPLATE.md) is the same list). Releases are planned one agent per version, so ask in the issue which slot your change takes. Anything from a typo to a new skill is welcome; see [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md) (third-party audit findings and why each behavior is deliberate).

## Detail Files

- `~/workspace/custom-skills/anti-slop/GUIDE-PLUGINS.md` — install, update, and removal for all ten agent plugin doors, with each agent's quirks (Cline CLI-only, Muse Code experimental flag, DeepSeek pnpm 24-hour hold, Qoder local-folder import). Open with `muse.read` when installing, updating, or removing via a plugin.
- `~/workspace/custom-skills/anti-slop/GUIDE-SKILLS.md` — what each of the seven skills covers and the full pattern names it checks, grouped by concern. Open with `muse.read` when choosing skills or checking whether a pattern is covered.
- `~/workspace/custom-skills/anti-slop/GUIDE-AGENT-FOLDERS.md` — the 17-agent folder table, six global-install exceptions, shared-folder and multi-folder collisions and who wins them, pointer files, Claude Code reading `AGENTS.md`, and the Hermes, Pi, and Muse Code trust steps. Open with `muse.read` when skills are not loading, a copy may be colliding, or removing an install by hand.
