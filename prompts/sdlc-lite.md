---
name: sdlc-lite
description: "Lite mode (adapted): small low-risk change, skip intent and spec, keep a short plan, then build, test, review"
argument-hint: [the small change or bug]
---
Lite mode for a small, low-risk, well-covered change: {{ARGS}}

Escalate to the full chain (`sdlc-intent`) if it touches auth, data, migrations, public APIs, protected paths, or more than a few files.
1. Read the memory file and the relevant CODEMAP.md lines. Write a short plan (files that change, proof) in the PR description or `plan.md`, and get it accepted. Nothing is implemented without a plan.
2. Bug: write the failing test first, commit it, then fix without editing it.
3. Implement, update CODEMAP.md if structure changed, then run build, test and lint and paste the output.
4. Open a PR. Review runs `sdlc-review`; a human code owner approves.
