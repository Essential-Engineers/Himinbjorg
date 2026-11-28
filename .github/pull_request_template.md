## What and why

<!-- What does this change, and what problem does it solve? Link the issue: Fixes #123 -->

## How it was tested

<!-- make test, a new case in bench/test_*.py, a manual run -->

## Tokens and cost

<!-- If this changes what is sent to the model: measured effect, model, runs per arm, evidence pack.
     Write "no change" if it does not touch prompts, tools or the context. -->

## Checklist

- [ ] `make test` passes
- [ ] A behaviour change comes with a test; a security fix with a case in `bench/test_security.py`
- [ ] Docs and `CHANGELOG.md` (under Unreleased) updated if users will notice
- [ ] No keys, `.env` contents or private paths in the diff
