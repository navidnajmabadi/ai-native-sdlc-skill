---
name: sdlc-review
description: "Stage 5 Deploy: review a PR or diff against REVIEW.md, spec.md and plan.md"
argument-hint: [PR number, branch, or empty for current diff]
---
Stage 5, review. Target: {{ARGS}} (default: the current branch diff against main).

1. Read REVIEW.md, the project memory file, and the change's intent.md, spec.md and plan.md.
2. Run three passes, tagging each finding with its pass: Bugs (logic, edge cases, regressions); Security (injection, auth gaps, PII or secrets in logs or diff); Compliance (diff satisfies every Rn in spec.md, matches plan.md, follows design principles).
3. Rank findings: Important (breaks behavior, leaks data, breaches policy) vs Nit. Cap nits per REVIEW.md (default 5) and summarize the rest as a count. Skip generated files and anything CI already enforces.
4. Check the evidence: pasted or CI build/test/lint output; no test weakened or deleted. Flag drift if the diff changes structure but not CODEMAP.md.
5. Output the findings by severity with file and line, and a one-line verdict. Do not approve or merge: findings inform the human code owner, who approves. If you wrote this code, you may not approve it.
6. If the same mistake appears for the second time, propose a line for the memory file. If the change makes the memory file outdated, propose the edit.
