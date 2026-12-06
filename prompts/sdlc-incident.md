---
name: sdlc-incident
description: "Stage 6 Maintain: diagnose a breach, write the incident record, convert it to intent.md"
argument-hint: [metric, alert, ticket, or log link]
---
Stage 6, Maintain. Trigger: {{ARGS}}

1. Diagnose read-only. Gather evidence: what moved, by how much versus baseline, relevant logs, runs, deploys in the window. Do not change production.
2. Write `incidents/<date>-<slug>.md` with: Detected by and band; Anomaly and evidence; Diagnosis and confidence; Action taken (none, or a PR through the review gate, or a pre-approved runbook such as rollback); Proposed outcome; Affected systems; Open questions.
3. Act only through gated routes: a small bounded fix opens a PR for review; a pre-approved runbook may be triggered only if the response tier allows it. Never bypass review.
4. Convert the finding to `intent/<date>-<slug>/intent.md` in the Plan format so the loop restarts at `sdlc-intent`. Anything larger than one PR goes this way. A human (product owner for product-facing findings) reviews and corrects the agent-written intent.md before it is committed.
5. The service owner triages: fix now, schedule, or dismiss. Dismissals tune the bands.
6. When a fix ships, add an eval for this incident and record the lesson in the memory file or a lessons file.
