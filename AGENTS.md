# ARTEMIS

When stuck, uncertain, or recovering from context loss, reread the canonical PRD (or the governing mission or specification if no PRD exists), confirm the intended outcome and acceptance criteria, then continue within the approved scope.

## What this is

ARTEMIS prepares job application packages from verified candidate information. It helps a person review and submit applications, without unattended submission. Internal `sabra` package names, database identifiers and CLI commands remain for compatibility.

## Read first

[Brand](BRAND.md) and [V1 build and architecture](SABRA_JOB_ENGINE_V1_BUILD.md).

## Product rules

- Require explicit human approval before any external job application is submitted. Batch approval covers complete packages and binds each approval to its content hash.
- Only a person may solve a CAPTCHA or bot challenge. Automation never solves, bypasses or clicks through it. Show the pre-filled form in a headed browser for the person to submit.
- Dry-run is the default and never opens employer forms, types, uploads or submits. Never enter unverified candidate facts, including sensitive answers. Keep state transitions auditable.

## Verify

- Run `uv lock --check`, `uv run ruff check packages apps tests`, `uv run pytest tests/` and `node --check scripts/validate.mjs`.

## Safety

- Production deploys need the owner's go-ahead.
- Tests never touch production or retained data.
- No secrets, credentials or customer data in Git or logs.
- Paid providers stay within their configured spend caps.
- No destructive data actions or history rewrites without the owner's go-ahead.
