---
name: sdlc-build
description: "Stage 3 Build: implement the accepted plan.md and keep plan.md in sync"
argument-hint: [path to plan.md or change folder]
---
Stage 3, Build, step two: implement. Input: {{ARGS}} (default: newest change folder with an accepted plan.md).

1. Read plan.md. If none is accepted, stop and run `sdlc-plan` first.
2. Implement in the plan's order, aiming for a single pass. Write tests with the code.
3. If the work departs from the plan, update plan.md in the same commit and say why.
4. If the change adds, moves or removes a module or entry point, update the matching CODEMAP.md line in the same commit.
5. Respect the memory file's conventions and protected paths. Never touch credentials, generated code, or frozen packages.
6. When finished, run `sdlc-test` behavior: build, test, lint, paste the output. Then open a PR whose description links intent.md, spec.md and plan.md.
