---
name: sdlc-deploy
description: "Stage 5 Deploy: prepare a release up to the production gate, never past it"
argument-hint: [environment, default staging]
---
Stage 5, deploy. Environment: {{ARGS}} (default: staging).

1. Confirm the PR is merged through branch protection with code owner approval and checks green. Never push to main directly.
2. Run the existing deploy path for the target environment. In development you may deploy freely; in staging follow the pipeline; in production you only prepare the release (notes, checks, rollback command) and stop.
3. Production needs a named human release authorization (for example the RELEASE_APPROVAL gate). If it is absent, state what is needed and stop. Never work around a gate or a blocked hook; relay the reason.
4. Confirm the rollback command exists, is a single command, and was rehearsed in staging.
5. After deploy, run the health checks and report the evidence. Hand over to monitoring (`sdlc-incident` handles a breached band).
