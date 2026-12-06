---
name: sdlc-intent
description: "Stage 1 Plan: interview the originator and write intent.md"
argument-hint: [idea or problem in your own words]
---
Stage 1, Plan. Capture intent as `intent/<date>-<slug>/intent.md`. Idea or problem: {{ARGS}}

1. Interview the originator, a few questions at a time: what they cannot do today, who is affected, what better looks like, what is out of scope, constraints, how success is measured. Ask what an analyst would ask. No formal language needed.
2. Brainstorm until the idea is concrete.
3. Write intent.md in the originator's own terms with these sections: Problem, Proposed outcome, Affected users and systems, Constraints, Out of scope, Open questions. Header: Author, Status: draft.
4. Show it and ask the originator to correct anything misunderstood. Apply corrections.
5. Commit intent.md. Do not start the spec until the product owner accepts it. Next: `sdlc-spec`.
