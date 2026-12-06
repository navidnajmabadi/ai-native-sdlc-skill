---
name: sdlc-test
description: "Stage 4 Test: run the feedback loop until green; failing-test-first for bugs"
argument-hint: [task, bug description, or leave empty]
---
Stage 4, Test. Task: {{ARGS}}

1. Find the one-command checks (build, test, lint) in the memory file. If a check takes several steps, wrap it in one target that exits non-zero on failure and document it with healthy output.
2. State a quantifiable target (for example: "all tests in test_x.py pass", "endpoint returns 200 with the new field", "screenshot matches the mock").
3. If this is a bug: reproduce it as a test, run it, and confirm it fails for the expected reason. Commit that test. Only then fix the code. Do not edit that test to make it pass.
4. UI work: implement, take a screenshot, compare with the mock, adjust. Two or three rounds is normal.
5. Loop until the target passes. Never skip, weaken or delete a test; if one fails, fix the code.
6. Report done only with pasted real output of build, test and lint. If you have a fresh context available, have a verifier run the app and report without fixing.
