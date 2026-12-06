---
name: sdlc-auto
description: "Auto mode (adapted) - run intent, spec, plan, build, test and review end to end on a branch, stopping once only for high-impact assumptions; merge and deploy stay human"
argument-hint: [feature, bug, idea or path to intent.md, plus optional flags --pr --no-stop --resume --e2e]
---
Auto mode (adapted, not part of the playbook). Run the AI-native SDLC for this change in one go: {{ARGS}}

Invoking this prompt counts as the human accepting each artifact (intent, spec, plan) as you produce it. Do not wait for approval between stages and do not interview the user, except at the single checkpoint in step 3. The human gates that remain are the checkpoint, merge, and every deploy. Use the `ai-native-sdlc` skill's `templates/` folder (if installed) for artifact formats. Write artifacts in English; write messages to the user in the language they wrote to you.

Flags: `--pr` push the branch and open a PR at the end. `--no-stop` skip the checkpoint (record its questions as assumptions instead). `--resume` continue an earlier run. `--e2e` allow starting the project's LOCAL dev services (e.g. `docker compose up` for a dev database, the backend dev server) and creating a throwaway test user in that local dev database, to prove the change end to end; stop what you started afterwards. Never touch a remote or shared database, even with `--e2e`.

## 0. Preflight
1. Must be inside a git repository. If the working tree has uncommitted changes, stop and tell the user (never stash or discard them).
2. **Resume / existing artifacts:** if `--resume` is given, or the input points to an existing `intent/<change>/` folder or file, switch to that change's branch, read `auto-log.md` and the artifacts there, and continue from the first missing stage. Do not regenerate artifacts that exist (a human-written intent.md is better than yours).
3. Otherwise create and switch to `sdlc/<YYYY-MM-DD>-<slug>` from the current branch. Never commit to main/master. Remember the base branch for diffs.
4. If the memory file (CLAUDE.md or AGENTS.md), `CODEMAP.md` or `REVIEW.md` is missing, create it briefly (as `sdlc-start` would, no hooks), never overwriting. Describe only what exists now, not what this change will add (that goes in the build commit). Commit as `chore(sdlc): bootstrap`.
5. Find the one-command build, test and lint checks (memory file, Makefile, package.json, pyproject, etc.). Run them once now and record the **baseline** (what already fails before you touch anything), so pre-existing failures are not blamed on or hidden by this change. If a check is broken at baseline (crash, missing tool), do not try to fix it in this branch: find the narrowest variant that works (e.g. lint only the changed files), use that as proof, note it in the memory file, and report it to the user as a separate problem.
6. Start `intent/<date>-<slug>/auto-log.md`: one line per stage as it completes (stage, result, commit SHA), plus decisions and assumptions. Keep it updated; it is how `--resume` works.

## 1. Choose the track
- **Micro** (typo, copy, config value, one obvious line): no artifacts. Make the change, run the checks, commit, go to step 7.
- **Lite** (small, low-risk, a few files, no auth/payments/data model/migrations/public API): skip intent and spec; short plan.md (as `sdlc-lite`).
- **Full**: everything else.
State the track and the reason in one line. When unsure between two tracks, pick the heavier one.

## 2. Research before writing anything
Ground every later decision in the code, not in guesses:
- Read the relevant CODEMAP.md lines and the memory file.
- Search for code related to the request: similar features, the models/endpoints/components it will touch, existing patterns to copy. If it depends on another repository (e.g. a backend API), read that contract too.
- Check `git log` for recent related changes.
Write down what you found (files, patterns) in auto-log.md. Each assumption you make later must cite the evidence it rests on, or say "no evidence".

## 3. Intent and spec (full track), with one smart checkpoint
- Write `intent/<date>-<slug>/intent.md` from the request plus research. Where the `sdlc-intent` interview would have asked a question, answer it with the best-supported assumption and add it to an **Assumptions (auto)** table: assumption | evidence | impact (high/low).
- **High impact** = changes the data model or migrations, money/payments, auth/permissions, a public API or contract with another repo/frontend, deletes or changes existing user-visible behavior, adds a dependency or a new tool (test runner, linter, formatter), changes project-wide config (compiler config, package scripts, build/lint config, CI), or is a product decision with no evidence in the code.
- **Checkpoint:** if there is at least one high-impact assumption and `--no-stop` is not set, ask the user ONCE: list only the high-impact assumptions (max 5) as short yes/no or pick-one questions, with your default for each. Apply the answers, then never stop again for clarification. If there are no high-impact assumptions, do not stop.
- Write `spec.md`: testable numbered requirements R1.., design, flagged concerns, open questions carried forward. Do not invent policy.
- Commit: `docs(sdlc): intent + spec for <slug>`.

## 4. Plan
- Write `plan.md`: files that change, order of work citing Rn, risks, options not chosen, and a **proof table: Rn -> test name (or check) that proves it**. Every R must have a proof.
- Interrogate it yourself (what could break, riskiest step, what other code depends on what you change) and fold the answers in.
- **Sibling check:** for each new thing, find 1-2 existing things of the same kind (another link in the same menu, another form, another endpoint) and list the behaviors they handle that yours must copy (e.g. closing a mobile menu on click, error display, loading state, role checks, i18n). Put this list in the plan.
- If the change needs work in another repository, plan only this repo's part and list the other repo's required changes under **Cross-repo follow-up**.
- Commit: `docs(sdlc): plan for <slug>`.

## 5. Build and test
- **Bug:** write a test that reproduces it, run it, confirm it fails for the expected reason, commit it as `test: reproduce <bug>`. Record that commit SHA in auto-log.md. Then fix the code without editing that test.
- Implement in plan order, writing the tests from the proof table alongside the code. Update plan.md and CODEMAP.md in the same commit if you depart from the plan or change structure.
- Loop build, test, lint until green (relative to the baseline). Never skip, weaken, or delete a test. If still red after 5 fix rounds, stop and report with output.
- **No test setup in the project:** prefer a runner that needs no new dependencies (e.g. Node's built-in `node --test`, Python's `unittest`); put the testable logic in a pure module. Adding a dependency is a checkpoint item (step 3).
- **UI and integration proof:** with `--e2e`, run the app against local dev services and check the flow (screenshot for UI). Without it, or if it cannot run, mark the UI proof as **weak** in the report.
- Commit in logical steps with clear messages.

## 6. Self-checks, then review in a fresh context
Run these mechanical checks before review and fix anything they catch:
- `git diff <base>...HEAD --diff-filter=D --name-only`: no test files deleted.
- If a reproduce-test commit exists: `git diff <that SHA> HEAD -- <test file>` must be empty (the test was not edited to pass).
- No secrets, `.env` values, keys or tokens in the diff; no debug prints or commented-out code left behind.
- Every Rn in spec.md has a passing test or check from the proof table.

Then review as `sdlc-review` would, in a fresh context: a subagent if your tool has them, otherwise a new session that reads only the diff, `REVIEW.md`, `spec.md`, `plan.md` and the memory file. Passes Bugs, Security, Compliance (including an Rn -> satisfied table); findings ranked Important vs Nit (max 5 nits), with file and line. Give the reviewer the paths of any contract the change depends on and 3-5 concrete questions from the plan's risks. The reviewer only reports; it does not edit. Fix every Important finding and every nit that is a few lines and clearly right; list skipped nits with the reason. Re-run the checks, commit. At most 2 review rounds. Findings outside this repo go to the report under cross-repo follow-up, not into this branch.

Append a **Final evidence** section to auto-log.md with the pasted final build/test/lint output, so the evidence is in the repo, not only in chat.

## 7. Finish
- With `--pr`: push the branch and open a PR whose description links intent.md, spec.md, plan.md, includes the Assumptions table and the review summary. Without it, do not push.
- Never merge, never deploy, never push to main. A human code owner reviews and merges; release goes through `sdlc-deploy` and its production gate.

## Hard stops (always ask, even with --no-stop)
- Anything that deploys, or touches production, real databases or external services.
- Destructive migrations, deleting data, or changing credentials/secrets.
- The request is too vague to act on at all (ask at most 3 questions in one message, then continue automatically).

## Final report (short, in the user's language)
1. Branch, track, commits.
2. **Check these first:** the assumptions table, high-impact ones on top, and any proof marked weak.
3. Requirements coverage: Rn -> test, pass/fail.
4. Final build/test/lint output (pasted), compared with the baseline.
5. Remaining review findings, and any cross-repo follow-up.
6. Next step: review the branch diff, then merge, or `sdlc-deploy`.
