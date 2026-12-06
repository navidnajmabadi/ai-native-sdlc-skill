---
name: sdlc-spec
description: "Stage 2 Design: turn an accepted intent.md into spec.md with flagged concerns"
argument-hint: [path to intent.md or change folder]
---
Stage 2, Design. Input: {{ARGS}} (default: the newest intent/<change>/intent.md with Status: accepted).

1. Read intent.md and the project memory file. Load any available policy skills or docs (brand, security, compliance, UX).
2. Produce a requirements and design spec for integrating this into the existing codebase. Write `spec.md` next to intent.md with: numbered Requirements (R1, R2...), each testable; Design; Policies applied; Flagged concerns (numbered; state clearly where policies contradict); Open questions answered or carried forward.
3. Do not invent answers to open questions; carry them forward.
4. Walk the human through flagged concerns first. Each needs a named policy owner and a status before build.
5. Commit spec.md alongside intent.md. A human decides whether it proceeds to build. Next: `sdlc-plan`.
