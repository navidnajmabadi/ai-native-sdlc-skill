---
name: ai-native-sdlc
description: Bootstrap and run any coding project with the AI-native SDLC (Anthropic playbook) - intent.md, spec.md, plan.md, build, test, PR review, deploy, incident. Use when starting a project or feature, setting up repo structure, CLAUDE.md or AGENTS.md, plan-first workflow, hooks, review rules, or when asked to "write intent/spec/plan", "run the SDLC", "set up the workflow" or "handle this incident".
---

# AI-native SDLC

Every stage ends by committing one artifact; the next stage starts by reading it. The chain of commits is the audit trail. Humans decide at the gates; the agent does the work between them.

Source: Anthropic, "The AI-native SDLC playbook" (unofficial adaptation). Details: `references/`. Copy-ready files: `templates/`.

## Dispatch

If the user names a stage (`intent`, `spec`, `plan`, `build`, `test`, `review`, `deploy`, `incident`) or `start`, jump to it. Otherwise ask which stage the work is in, or infer it from which artifact exists (see Where things live). Stages are modular (the playbook: adopt plays in any order that fits); the one hard rule is that nothing is implemented without an accepted plan.

**Lite mode** (adapted; for small, low-risk, well-covered changes such as a bug fix, copy change or dependency-free refactor): skip `intent` and `spec`, keep a short `plan.md` (or the PR description: files, proof), then build, test, review. Escalate to the full chain if the change touches auth, data, migrations, public APIs, or more than a few files. Playbook basis: plan mode needs the intent artifact only "if one exists"; auto mode suits "a small blast radius, and code the tests already cover".

**Auto mode** (adapted; `sdlc-auto`): when the human chooses it, run the chain in one go on a branch. Invoking it counts as accepting each artifact; assumptions are written into intent.md with their evidence from the code, and the run stops once only if one is high-impact (data model, money, auth, public API, new dependency or project-wide config, product decision without evidence). It adds a baseline run of the checks, a sibling-pattern check in the plan, mechanical git self-checks and a fresh-context review. Merge and every deploy stay human gates. Basis: the playbook's end state, where each accepted artifact fires the next stage.

**Fresh context per stage** (adapted): the artifact is the handoff, so start `spec`, `plan` and `review` in a new session that reads only the previous artifact, `CLAUDE.md`/`AGENTS.md` and `CODEMAP.md`. Plan, build and test may share one session. The playbook does not discuss token cost; it supports the handoff ("an engineer who has never seen the conversation could implement the change from the plan alone", verifier in a fresh context).

## Where things live

Project definition lives **in the repo, next to the code**, not in chat or a wiki.

```
CLAUDE.md          short project memory (AGENTS.md for non-Claude tools)
CODEMAP.md         (adapted) stack + one line per module; linked from CLAUDE.md, read on demand
REVIEW.md          review policy for PR review passes
Makefile           one-command build / test / lint / run
intent/<change>/   intent.md -> spec.md -> plan.md   (one folder per change)
incidents/         incident records; each yields a new intent.md
evals/             agent-config regression cases
.claude/           skills/  agents/  hooks/  settings.json
```

Full tree: `templates/project-tree.md`. Monorepo: `intent/` is just a directory. A separate intent repo only when intent spans many repos. If Jira or similar already holds the record, name ONE source of truth per artifact and link the other (record ID in the file, commit SHA in the ticket).

## Stages

| Stage | Artifact committed | Approved by | Template |
|---|---|---|---|
| Plan | `intent.md`: what is wanted, why, constraints | product owner / originator | `templates/intent.md` |
| Design | `spec.md`: numbered requirements, flagged concerns | product owner (+ policy owners) | `templates/spec.md` |
| Build | `plan.md` (files, order, risks, proof), then diff + tests | engineer | `templates/plan.md` |
| Test | passing build/tests/screenshot, pasted as evidence | code owner via PR | - |
| Deploy | PR + review findings; release behind a gate | code owner / release manager | `templates/review-checklist.md` |
| Maintain | incident record, then a new `intent.md` | service owner / on-call | `templates/incident.md` |

## How to run each stage

1. **intent** - Interview the originator (problem, who is affected, what better looks like, out of scope, constraints, open questions). Write `intent/<change>/intent.md` in their words. Ask them to correct it before commit.
2. **spec** - Read `intent.md` plus project skills (brand, security, compliance, UX). Write `spec.md` with numbered requirements (R1, R2...) and flagged concerns, especially contradicting policies. Resolve concerns with their policy owner before build. Human accepts the spec.
3. **plan** - Start in **plan mode** (read-only). Read `intent.md`, `spec.md`, `CLAUDE.md`. Produce files that change, order of work, risks, proof (tests). Cite spec items. Then interrogate: what could break, riskiest step, options not chosen. Iterate until someone who never saw the chat could implement it. Commit `plan.md`.
4. **build** - Implement the accepted plan, usually in one pass. If the work departs from the plan, update `plan.md` in the same commit.
5. **test** - Give yourself a feedback loop and run it until green: one command each for build/test/lint that exits non-zero on failure; UI work gets screenshot-vs-mock. Bug fix: write the failing test first, commit it, then make it pass without editing the test. Paste real output as evidence.
6. **review** - Review the diff against `REVIEW.md`, `spec.md`, `plan.md`: bugs, security, compliance. Tag each finding with its pass and severity (Important vs Nit, nit cap). Findings never approve or block alone; a human code owner approves. The author agent never approves its own PR.
7. **deploy** - Agent acts up to the production gate and not past it. Everything arrives as a PR; no direct push to main. Production release needs a named human authorization, enforced by a hook.
8. **incident** - Deterministic detection (no model) watches a metric band. On breach write `incidents/<id>.md`, then convert it to `intent/<change>/intent.md` for the Plan stage. When the fix ships, add an eval for it.

## Always

- **CLAUDE.md** under one page: commands, conventions, architecture, "things the agent gets wrong". Cut stale lines. A mistake made twice goes in. Review findings flagged twice go in.
- **Skills** for institutional knowledge that must be applied consistently (long procedures, policies). Not for things that belong in CLAUDE.md or a prompt. A skill is advisory.
- **Hooks** for what must always hold: block protected paths, format/lint after edit, no secrets in the diff, block test edits during a fix, production gate. A hook can allow, ask, or block (exit code 2 blocks; message goes to the agent).
- **Feedback loop first**: no task is "done" without pasted build/test/lint output.
- Humans stay accountable for judgment calls: accepting intent, spec, plan, risk, merge, release.
- **CODEMAP.md** (adapted): stack, then one line per module: purpose, entry point, key files, dependencies, tests. `plan` reads the relevant lines instead of searching the repo. `build` updates it in the same commit when structure changes; `review` flags drift (same idea as the playbook's "review also flags when a change has made CLAUDE.md outdated"). Keep it to one line per module; a stale map costs more than none.
- Prefer subagents (`.claude/agents/`) for repeated jobs such as a verifier; run parallel sessions in separate git worktrees only while review keeps up.

## Bootstrap (`start`, adapted)

1. Inspect the repo (stack, existing docs, test/build commands). Do not overwrite existing files; propose diffs.
2. Create `CLAUDE.md` (or `AGENTS.md`), `REVIEW.md`, `intent/`, `incidents/`, `Makefile` targets, from `templates/`. Generate `CODEMAP.md` from the code (`templates/codemap.md`) and link it from the memory file.
3. Verify the one-command loop runs and note healthy output in CLAUDE.md.
4. Propose (do not silently add) hooks: protected paths, formatter, test-edit block, production gate.
5. Tell the user the next step: `intent`.

## Other tools

Plan mode, skills, subagents and hooks are Claude Code features; elsewhere use the nearest equivalent. See `references/other-tools.md`.

## Adoption order

The playbook's dependency graph: start at any entry point (capture intent, CLAUDE.md, plan mode, feedback loop, hooks). Hooks and PR review come before CI/CD automation; CLAUDE.md and a feedback loop come before evals; the intent.md format comes before closing the loop. First run each step by hand; the end state is a loop where each accepted artifact fires the next stage (accepted intent -> spec job, approved spec -> plan mode, merged PR -> pipeline, breached band -> new intent.md).
