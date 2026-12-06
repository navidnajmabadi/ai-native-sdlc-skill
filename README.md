# AI-native SDLC skill

A drop-in skill and prompt pack that starts and runs any coding project the way Anthropic's **AI-native SDLC playbook** describes: every stage commits one artifact (`intent.md`, `spec.md`, `plan.md`, diff + tests, PR review findings, incident record), and the next stage starts by reading it. Works with **Claude** first, then **OpenAI Codex**, then Cursor, GitHub Copilot, Windsurf, Gemini CLI, or any chat via plain prompts.

> **Unofficial adaptation.** This project is not made or endorsed by Anthropic. The method comes from Anthropic's article [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) and the [Claude Academy course](https://academy.claude.com/courses/ai-native-sdlc-playbook). Credit goes to its author, Louis Claxton (Anthropic Applied AI), and the contributors named there. Where this repo adds something of its own (the `sdlc-*` prompts, folder naming, the non-Claude tool mapping, the test-lock hook) it is labeled "adapted" or "suggested". Read the original for the full reasoning, metrics and governance.

## The idea in 30 seconds

Code is no longer the bottleneck; the human-speed steps around it are. So:

- **Define the project in the repo**, in version-controlled markdown, not in chat or tickets.
- **Plan before code.** Start in plan mode, interrogate the plan, commit `plan.md`.
- **Keep a map of the code** (`CODEMAP.md`, adapted): stack plus one line per module, read on demand, updated in the same commit as structural changes.
- **Keep memory short** (`CLAUDE.md` / `AGENTS.md` under a page). Long procedures become skills.
- **Give the agent a one-command feedback loop** (build, test, lint) and require pasted output before "done".
- **Hooks enforce what must always hold.** Humans approve at the gates; the agent never passes the production gate.
- **Maintenance feeds planning:** a breached metric becomes an incident record, then a new `intent.md`.

```mermaid
flowchart LR
  P["Plan<br/>intent.md"] --> D["Design<br/>spec.md"]
  D --> B["Build<br/>plan.md, then diff + tests"]
  B --> T["Test<br/>feedback loop, evals"]
  T --> R["Deploy<br/>PR + review findings,<br/>hook gates"]
  R --> M["Maintain<br/>monitor, incident record"]
  M -->|"breach writes a new intent.md"| P
  H(("human gate")) -.-> D
  H -.-> B
  H -.-> R
```

| Stage | Artifact committed | Prompt |
|---|---|---|
| (setup) | `CLAUDE.md`/`AGENTS.md`, `REVIEW.md`, `intent/`, one-command checks | `sdlc-start` |
| Plan | `intent/<change>/intent.md` | `sdlc-intent` |
| Design | `intent/<change>/spec.md` (numbered requirements, flagged concerns) | `sdlc-spec` |
| Build | `intent/<change>/plan.md`, then diff + tests | `sdlc-plan`, `sdlc-build` |
| Test | green build/test/lint output, failing-test-first for bugs | `sdlc-test` |
| Deploy | PR + review findings; release stops at the production gate | `sdlc-review`, `sdlc-deploy` |
| Maintain | `incidents/<id>.md`, then a new `intent.md` | `sdlc-incident` |

## Install

Clone once:

```bash
git clone https://github.com/navidnajmabadi/ai-native-sdlc-skill.git
cd ai-native-sdlc-skill
```

`scripts/install.sh <tool> [--global | --project DIR]` copies the right files for each tool (default: current directory as `--project`). It never overwrites: if a file exists and differs it writes `<file>.new` beside it. Or copy files by hand using the paths below.

### 1. Claude (priority 1)

**Claude Code**

```bash
# personal, every project
scripts/install.sh claude --global          # -> ~/.claude/skills/ai-native-sdlc + ~/.claude/commands/sdlc-*.md
# or one project
scripts/install.sh claude --project /path/to/repo   # -> .claude/skills, .claude/commands, .claude/hooks
```

Manual: copy `skills/ai-native-sdlc/` to `~/.claude/skills/` (or `<repo>/.claude/skills/`), and `adapters/claude-code/commands/*.md` to `~/.claude/commands/` (or `<repo>/.claude/commands/`).
Use: ask in plain words ("run the AI-native SDLC on this feature") and the skill loads from its description, or type a slash command (see [Prompts](#prompts-and-how-to-invoke-them)). Start the plan stage with Shift+Tab (plan mode).
Optional gates: `adapters/claude-code/hooks/` has `production-gate.sh` (from the playbook) and `protect-tests.sh` (adapted: locks test files while `SDLC_FIX_TASK=1`). Merge `adapters/claude-code/settings.example.json` into `.claude/settings.json` yourself.

**Claude.ai (web, desktop)**

```bash
scripts/package.sh        # writes release/ai-native-sdlc.zip
```

Upload that zip in Settings, Capabilities, Skills. Then say "use the ai-native-sdlc skill, start with intent". (Check the current Claude.ai skills menu for your plan; paths and names of settings change.) Without skills: paste `adapters/generic/system-prompt.md` into a Project's custom instructions and paste individual stage prompts as needed.

### 2. OpenAI Codex (priority 2)

Verified against OpenAI's Codex docs (Dec 2026): Codex reads `AGENTS.md`, supports Agent Skills (a `SKILL.md` folder), and its custom prompts are **deprecated** in favor of skills.

```bash
scripts/install.sh codex --project /path/to/repo   # -> AGENTS.md + .agents/skills/ai-native-sdlc
scripts/install.sh codex --global                  # -> ~/.codex/AGENTS.md, ~/.agents/skills/..., ~/.codex/prompts/sdlc-*.md
```

- **Skill (recommended):** `.agents/skills/ai-native-sdlc/` in the repo (or `~/.agents/skills/`). Invoke with `$ai-native-sdlc plan the billing change` or `/skills`; Codex can also trigger it from the description.
- **AGENTS.md:** `adapters/codex/AGENTS.md` is the always-on rule set (keep it at the repo root; Codex merges root-down).
- **Custom prompts (deprecated, still loads from `~/.codex/prompts/`, user-level only):** invoke as `/prompts:sdlc-plan <args>`.

### 3. Everything else (priority 3)

| Tool | Install | Always-on rules | Stage prompts |
|---|---|---|---|
| **Cursor** | `scripts/install.sh cursor` | `.cursor/rules/ai-native-sdlc.mdc` | `.cursor/commands/sdlc-*.md`, type `/sdlc-plan`. Cursor also loads skills from `.agents/skills/` and `.claude/skills/`, so the skill itself works too |
| **GitHub Copilot** | `scripts/install.sh copilot` | `.github/copilot-instructions.md` (Copilot also reads `AGENTS.md`) | `.github/prompts/sdlc-*.prompt.md`, run `/sdlc-plan` in chat |
| **Windsurf** | `scripts/install.sh windsurf` | `.windsurf/rules/ai-native-sdlc.md` | `.windsurf/workflows/sdlc-*.md`, run `/sdlc-plan` |
| **Gemini CLI** | `scripts/install.sh gemini` | `GEMINI.md` | `.gemini/commands/sdlc/*.toml`, run `/sdlc:plan`, then `/commands reload` |
| **Any chat or agent** | copy by hand | `adapters/generic/system-prompt.md` as the system prompt | paste `adapters/generic/prompts/sdlc-*.md` (or `all-prompts.md`) |

These adapters are thin: each is the same short rule set (`prompts/_core.md`) and the same eleven prompts, rendered into that tool's file format. Where a tool has no plan mode, hooks or subagents, [`references/other-tools.md`](skills/ai-native-sdlc/references/other-tools.md) maps the playbook mechanism to the closest equivalent (pre-commit hooks, CI required checks, branch protection).

## Prompts and how to invoke them

Names are prefixed `sdlc-` so they never collide with built-in commands such as `/plan` or `/review`. Every prompt takes optional free text; they all work standalone, with or without the skill installed.

| Prompt | What it does | Claude Code | Codex (prompts) | Cursor | Copilot / Windsurf | Gemini CLI |
|---|---|---|---|---|---|---|
| `sdlc-start` | Bootstrap repo: memory file, `REVIEW.md`, `intent/`, one-command checks | `/sdlc-start` | `/prompts:sdlc-start` | `/sdlc-start` | `/sdlc-start` | `/sdlc:start` |
| `sdlc-lite` | (adapted) Small low-risk change: skip intent and spec, short plan, build, test, review | `/sdlc-lite <change>` | `/prompts:sdlc-lite` | `/sdlc-lite` | `/sdlc-lite` | `/sdlc:lite` |
| `sdlc-auto` | (adapted) Whole chain in one run on a branch: research, intent, spec, plan, build, test, fresh-context review. Stops once, only for high-impact assumptions; never merges or deploys. Flags `--pr`, `--no-stop`, `--resume`, `--e2e` | `/sdlc-auto <change>` | `/prompts:sdlc-auto` | `/sdlc-auto` | `/sdlc-auto` | `/sdlc:auto` |
| `sdlc-intent` | Interview the originator, write `intent.md` | `/sdlc-intent <idea>` | `/prompts:sdlc-intent` | `/sdlc-intent` | `/sdlc-intent` | `/sdlc:intent <idea>` |
| `sdlc-spec` | Accepted intent into `spec.md` with R1.. and flagged concerns | `/sdlc-spec` | `/prompts:sdlc-spec` | `/sdlc-spec` | `/sdlc-spec` | `/sdlc:spec` |
| `sdlc-plan` | Plan mode, interrogate, commit `plan.md` | `/sdlc-plan` | `/prompts:sdlc-plan` | `/sdlc-plan` | `/sdlc-plan` | `/sdlc:plan` |
| `sdlc-build` | Implement the accepted plan, keep `plan.md` in sync | `/sdlc-build` | `/prompts:sdlc-build` | `/sdlc-build` | `/sdlc-build` | `/sdlc:build` |
| `sdlc-test` | Feedback loop until green; failing test first for bugs | `/sdlc-test <bug>` | `/prompts:sdlc-test` | `/sdlc-test` | `/sdlc-test` | `/sdlc:test` |
| `sdlc-review` | Three-pass review vs `REVIEW.md`, spec, plan; ranked findings | `/sdlc-review 42` | `/prompts:sdlc-review` | `/sdlc-review` | `/sdlc-review` | `/sdlc:review` |
| `sdlc-deploy` | Prepare a release up to the production gate | `/sdlc-deploy staging` | `/prompts:sdlc-deploy` | `/sdlc-deploy` | `/sdlc-deploy` | `/sdlc:deploy` |
| `sdlc-incident` | Diagnose read-only, write incident record, convert to `intent.md` | `/sdlc-incident <alert>` | `/prompts:sdlc-incident` | `/sdlc-incident` | `/sdlc-incident` | `/sdlc:incident` |

Plain-text copies for pasting anywhere: [`adapters/generic/prompts/`](adapters/generic/prompts) (one file each) and [`adapters/generic/all-prompts.md`](adapters/generic/all-prompts.md). Replace `[PASTE YOUR TASK HERE]` with your task.

### Example prompts (no slash commands needed)

- "Use the ai-native-sdlc skill to set up this repo." (runs `start`)
- "I want customers to see their claim status in the portal. Run the intent stage." (runs `intent`)
- "Write the spec for `intent/2026-06-02-claims-status/intent.md`, and flag any policy conflicts."
- "Plan mode: plan this change from spec.md. Interrogate the plan before I accept it."
- "Fix bug #12: reproduce it as a failing test first, don't edit that test."
- "Run sdlc-auto: let users change their own password from the user menu." (runs the whole chain, then reports its assumptions for you to check)
- "Review PR 42 against REVIEW.md, spec.md and plan.md. Don't approve."
- "CI failure rate breached 3 sigma. Run the incident stage and give me an intent.md."

## What is in the repo

```
skills/ai-native-sdlc/            the skill (single source of truth)
  SKILL.md                        concise core: where things live, 6 stages, rules, dispatch
  references/stages.md            per-stage detail from the playbook
  references/hooks.md             hook, subagent, CI and bands.yaml examples
  references/other-tools.md       Claude Code mechanism -> equivalent in other tools
  templates/                      intent.md, spec.md, plan.md, CLAUDE.md, REVIEW.md,
                                  incident.md, review-checklist.md, project-tree.md, codemap.md
prompts/                          source for all stage prompts and the shared core rules
  _core.md                        always-on rules used by every adapter
  sdlc-{start,lite,auto,intent,spec,plan,build,test,review,deploy,incident}.md
adapters/                         generated; one thin folder per tool (see Install)
  claude-code/                    commands/, hooks/ (production-gate, protect-tests), settings.example.json
  codex/  cursor/  copilot/  windsurf/  gemini/  generic/
scripts/build.py                  regenerates adapters/ from prompts/
scripts/install.sh                per-tool installer (never overwrites)
scripts/package.sh                builds release/ai-native-sdlc.zip for Claude.ai
AGENTS.md                         how to work in this repo
LICENSE                           MIT
```

To change a prompt: edit `prompts/*.md` (or `_core.md`), run `python3 scripts/build.py`, commit.

## Token efficiency

Honest version: the playbook makes no token-saving claim, and this skill costs tokens before it saves any. Idle, only the one-line description loads (~100 tokens). Running a stage costs roughly 2-4k tokens (`SKILL.md` plus a prompt, more if you open `references/`). The saving comes from the handoff: each stage reads one short artifact (and the relevant `CODEMAP.md` lines) instead of a long chat or a repo search. That pays off on medium and large changes with a fresh session per stage (adapted rule), not on one-line fixes: use `sdlc-lite` there. `sdlc-auto` runs all stages in one session, so it trades the fresh-context saving for speed; only its review runs in a fresh context. Not measured; no A/B test has been run.

## Limits

- The playbook targets large, often regulated organizations. For a solo project, run the artifact chain and the feedback loop, and add hooks and evals as the project grows.
- Hooks, plan mode and subagents are Claude Code features. Other tools get the closest equivalent, not identical enforcement.
- Tool UIs and paths change. Codex custom prompts are deprecated by OpenAI; prefer the skill. Check each tool's current docs if something does not load.

## License

MIT, see [LICENSE](LICENSE). Copyright (c) 2026 Navid Najmabadi. The method and the example snippets adapted from the playbook belong to their original author, Anthropic; see the source article.
