# KC AI Plugins — One Pack, Two Agents, the Whole Job

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

[中文](README_zh.md)

You know the drill. A colleague asks for "that QA skill you keep talking about", and ten minutes later you're both still on a call going "okay, now copy this folder, no, the other folder, now open your MCP config..." This repo exists so that call never happens again.

<p align="center">
  <img src="image/kc_ai_plugins_hero.png" width="460" alt="An orange Claude-inspired agent and a teal Codex-inspired agent open the same plugin pack, revealing MCP, QA, Docs, and PDF modules">
</p>

<p align="center"><em>One plugin pack, shared by Claude Code and Codex: MCP plus the skills for the whole job.</em></p>

Each plugin here is a **pack**: the skills for one job, plus the MCP servers they need, installed in one step. It works on both **Claude Code** and **Codex**. Codex happens to read Claude's plugin manifests directly, so there is exactly one set of files and nobody has to keep two of them in sync. (We checked. Twice. On a scratch config, because we are not brave.)

Just want one skill and none of the ceremony? The à la carte menu is still open at [kc_ai_skills](https://github.com/KerberosClaw/kc_ai_skills).

## Why we split these out of kc_ai_skills

Short version: a skill folder turned out to be half of what people actually need.

- **Some skills don't work alone.** `qa` drives a real browser through Playwright MCP. Handing someone the skill folder without the MCP config is like handing over a car without the keys: technically complete, practically decorative.
- **Some skills are one job wearing three hats.** `qa` collects success-path screenshots, `project-docs` turns them into a manual, `md2pdf` turns the manual into something you can email. Installing them one by one meant someone always ended up with two out of three.
- **Copying folders doesn't scale, even for one person.** Before this repo, these skills lived as hand-made symlinks, one per agent per machine, and every new machine meant remembering which ones to link. Switching to the plugin covered seven environments: three Claude accounts and Codex on one laptop, Claude and Codex on a second machine, Claude on a third. That's now one install command each, and updates come through the marketplace instead of a small archaeology project.
- **Colleagues use different agents.** Some are on Claude Code, some on Codex. A pack that installs the same way on both means nobody gets left out, and nobody maintains a "Codex edition".

kc_ai_skills keeps doing what it was always good at: a big shelf of individual skills. Skills that moved here are still listed there, with a pointer to their new home.

## Plugins

| Plugin | Skills | Bundled MCP | What it is for |
|---|---|---|---|
| [doc-qa](plugins/doc-qa/) | `project-docs`, `qa`, `md2pdf` | Playwright | Document an existing project, QA it through the real UI, and hand both over as PDF |
| [owl](plugins/owl/) | `brief`, `run`, `accept` | none | Hand agreed work to an unattended agent with tests that look like production, then check what comes back |

### doc-qa

- **project-docs**: reads an existing codebase and writes the documents the next person will wish existed. Maintainers get technical docs (Mermaid diagrams, interfaces, operations). End users and administrators get step-by-step manuals with real screenshots, because nobody has ever found a button from an architecture diagram. Ask for "the full software-engineering docs" once and you get the whole set (architecture, deployment, tech stack, ER, sequence diagrams, API contract, security, testing, operations, known issues) without reciting the list every time. Manuals follow one storyline from start to finish, so chapter three is not about a leave request while chapter four suddenly stars a thermometer. How to take screenshots, and against which environment, is asked once and written into the project's `AGENTS.md`; the next session just reads it.
- **qa**: for that special moment when every unit test and API test is green, and the first real human to touch the UI gets stuck anyway. It compares approved requirements/specs with implementation, derives traceable test cases, and runs Web flows with Playwright MCP or desktop/cross-app flows with computer-use (Codex or Claude Code, as long as that session really has the tool). Evidence remains driver-specific: no invented browser network or console signals for native apps. No "zero defects" from a test run that never ran. Since 0.8.0 it sizes each run to the change: docs-only changes are not exercised, backend-only changes run the repo's registered regression script without a browser, UI changes (new features included) get only their changed screens tested before merge, each release batch gets one bounded, time-boxed pre-release pass, and the full requirement-mining pass is kept for whole-product QA. Only blocking issues get fixed; the rest are recorded as they are.
- **md2pdf**: turns one Markdown file into an A4 PDF. Mermaid, Chinese text, wide tables and page breaks are handled; we already stepped on every one of those rakes so you don't have to.

They chain nicely: during a full acceptance run `qa` quietly collects screenshots for `project-docs`, and `md2pdf` turns either result into something you can attach to an email without apologising.

`project-docs` is optional before QA: use it when technical docs or manuals need to be created, not to generate QA expectations from current behavior. QA derives cases from approved requirements/specs, and its success-path evidence can feed manuals afterwards. For maintaining existing docs after implementation/hotfixes, use [align](https://github.com/KerberosClaw/kc_ai_skills/tree/main/align).

Manuals describe the version's usable behavior and known limitations; approved requirements/AC and optional blind acceptance scripts preserve the intended behavior. Agent execution mode does not change the UI driver: Claude Code bg/headless agents still test Web products with Playwright. QA 0.5.1+ first checks applicability: verified non-UI product scope reports UI QA as not applicable and links the caller's AC/integration evidence, while an existing UI with missing tools remains untested. `BLOCKED` never counts as passed, and producing a report does not mean QA passed. The report contract defines the completion rules for unattended callers.

**QA spanning Web and desktop UI.** Both agents drive the Web part with the bundled Playwright MCP. Desktop parts use computer-use, on Codex or Claude Code, provided that session has the tool and can reach the target. In the Claude Code CLI it needs macOS and an interactive session, so it cannot run unattended. This plugin does not install or bundle a computer-use server. Unsupported targets or missing tools remain `NOT RUN`, not a code-reading substitute for UI testing. See [UI drivers and evidence](plugins/doc-qa/skills/qa/references/ui-driver.md).

### owl

You know the overnight run that reports "all green", and then the first real user asks the first real question and the whole thing falls over? We had one of those. The test box had five documents. A feature production had switched on was marked "optional" in the test plan, so nobody switched it on. And every acceptance question was written by the same agent that wrote the code, which is a bit like letting students set their own exam and then mark it. owl is what we wrote the next morning.

It is for handing agreed work to an agent that runs while you are not watching (asleep, in a meeting, or simply on another machine), and getting it back in a state you can actually trust.

- **brief**: turns agreed work into a dispatch an unattended agent can finish without phoning anyone at 2 a.m. It reads the repo's `owl.md` first; when something is missing, it asks you one question at a time and writes the answer back. Its favourite subject is test fidelity: every way the test environment differs from production goes into a table, and each row is either closed, or explained and moved to a read-only check on production after release. "It was optional" is not an explanation. We tried. When the dispatch includes a release, brief also adds a step by default: run the pre-release QA tier on the test environment before the release PR, and keep staging for what only it can show (reverse proxy, migrations on real data, smoke tests). Stuck on a big call at 2 a.m.? The old version stays.
- **run**: the night-shift rulebook. State and logs live in files, so a crash, a usage limit or another agent taking over halfway loses nothing. New instructions written into the state file win. Shared resources (a production environment, a browser profile, a shared account) get a lock with a heartbeat, and nobody clears somebody else's lock, however dead it looks. Gaps in `owl.md` never stop the run; they get written down for the morning shift. And owl has no opinion on how you hear about any of this: it fires six fixed events, and `owl.md` names the command that delivers them. That can be your team's own notifier, the bundled script (Telegram, Discord, Slack, iMessage), or nothing at all, in which case everything lands in a log file and waits for you like a cat by the door.
- **accept**: the morning shift. It reads the handoff and then refuses to take its word for anything: it checks the claims against the live environment, runs the real-user question set with a read-only production test account, walks you through the gaps the night shift recorded, and adds every new failure to the question set so the next run is tested against it.

The real-user question set is the quiet hero here. Each entry is a question phrased the way people actually ask it, plus the expected *behaviour* ("answers from the meeting notes", "does not ask a clarifying question"), never an expected answer. The wording of an answer changes every run; the behaviour should not.

What owl leaves alone on purpose: lightweight troubleshooting, the "the service looks stuck, go have a look" kind. That needs no written dispatch, and wrapping it in one would be paperwork cosplay. Review effort scales with risk as well, but whether to review and for how many rounds is your call: brief asks with a suggestion, up to three rounds of [review-gate](https://github.com/KerberosClaw/kc_ai_skills/tree/main/review-gate) for anything that touches production, one round or none for everything else. review-gate lives in kc_ai_skills, so install it alongside.

## More packs are coming

doc-qa is the first pack, not the last. Installing one pack turned out to be so much less painful than wiring up skills by hand that we fully intend to keep doing it.

The rule for what becomes a pack: **a few skills that people keep using together for the same job**, especially when they also need an MCP server or have to reach colleagues on different agents. Likely candidates sitting in kc_ai_skills right now include the spec and requirements workflow, and Traditional Chinese writing review. No promises on names or dates; when a pack lands, it shows up in the table above and in `/plugin marketplace update`.

## Install

### Claude Code

```text
/plugin marketplace add KerberosClaw/kc_ai_plugins
/plugin install doc-qa@kc-ai-plugins
/plugin install owl@kc-ai-plugins
```

Skills get the plugin name as a prefix: `/doc-qa:qa`, `/doc-qa:project-docs`, `/doc-qa:md2pdf`, `/owl:brief`, `/owl:run`, `/owl:accept`. Or just ask in plain words ("run a QA pass on this project"); the agent will figure it out.

### Codex

```bash
codex plugin marketplace add KerberosClaw/kc_ai_plugins
codex plugin add doc-qa@kc-ai-plugins
codex plugin add owl@kc-ai-plugins
```

### Update

| | Command |
|---|---|
| Claude Code | `/plugin marketplace update kc-ai-plugins` |
| Codex | `codex plugin marketplace upgrade kc-ai-plugins` |

### owl's two scripts

The lock and notify scripts should live at a fixed path on the machine that holds the lock or runs the dispatch, because the plugin's install directory can move when it updates. Copy them once and name that path in your `owl.md`:

```bash
mkdir -p ~/bin
cp plugins/owl/skills/run/scripts/owl_lock.sh plugins/owl/skills/run/scripts/owl_notify.sh ~/bin/
chmod +x ~/bin/owl_lock.sh ~/bin/owl_notify.sh
```

Run it from a clone of this repository. Repeat after an update if the scripts changed. Test a notify setup with `OWL_NOTIFY_DRY_RUN=1` first, so nothing is actually sent.

## System requirements

A plugin brings the skills and the MCP configuration. It does not bring the tools those skills call, so these need to be on the machine already:

| Needed by | Tool | macOS | Debian / Ubuntu / WSL |
|---|---|---|---|
| Playwright MCP | Node.js (for `npx`) | `brew install node` | `sudo apt install nodejs npm` |
| md2pdf | pandoc | `brew install pandoc` | `sudo apt install pandoc` |
| md2pdf | weasyprint | `brew install weasyprint` | `sudo apt install weasyprint` |
| md2pdf | mermaid-cli | `npm install -g @mermaid-js/mermaid-cli` | same |
| md2pdf | Chinese font | built in | `sudo apt install fonts-noto-cjk` |
| owl | bash (lock and notify scripts) | built in | built in |
| owl | curl, python3 (bundled notify script, optional) | curl is built in; python3 comes with the developer tools (`xcode-select --install`) | `sudo apt install curl python3` |
| owl | review-gate skill | from [kc_ai_skills](https://github.com/KerberosClaw/kc_ai_skills/tree/main/review-gate) | same |

On Windows, use WSL for `md2pdf`: it is a bash script, and native weasyprint needs its own GTK installation. Desktop QA separately requires a session whose computer-use tools can access the target UI; WSL alone does not provide that capability.

## Using a skill without the plugin

Every skill is a self-contained folder under `plugins/<plugin>/skills/`. If you only want one, copy the whole folder into `~/.claude/skills/` or `~/.codex/skills/` like in the old days. You give up the bundled MCP server and automatic updates, but we won't judge. One exception: owl's `accept` reads the `owl.md` template from `brief/templates/`, so copy that file along with it.

## Repository layout

```text
.claude-plugin/marketplace.json    lists every plugin (read by both Claude Code and Codex)
plugins/<plugin>/
  .claude-plugin/plugin.json       plugin name and version
  .mcp.json                        MCP servers the plugin starts
  skills/<skill>/SKILL.md          one folder per skill
  skills/<skill>/agents/openai.yaml  Codex display metadata
```

Packs are named after the job a colleague wants done, not after some technical category nobody searches for. Each skill lives in exactly one pack, so there is never a question of which copy is the real one.

## License

MIT
