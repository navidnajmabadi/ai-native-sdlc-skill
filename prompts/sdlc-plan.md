---
name: sdlc-plan
description: "Stage 3 Build: plan mode, interrogate the plan, commit plan.md"
argument-hint: [path to spec.md or change folder]
---
Stage 3, Build, step one: the plan. Input: {{ARGS}} (default: newest change folder).

Work in plan mode: read the code, change nothing, until the human accepts the plan.
1. Read intent.md and spec.md (whichever exist), the project memory file and the relevant CODEMAP.md lines. Interview the human on anything unclear.
2. Draft the plan with: Files that change; Order of work (cite requirement numbers); Risks (cite spec concerns); Options not chosen; Proof (tests that cover each requirement, plus the commands to run).
3. Interrogate it yourself and show the answers: What could this change break? Which step is riskiest? What other options did you decide against?
4. Iterate with the human until an engineer who never saw this conversation could implement it from the plan alone.
5. On acceptance, commit `plan.md` next to spec.md. Next: `sdlc-build`.
