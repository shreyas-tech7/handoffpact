# Runbook

handoffpact is a Python library, a command line tool and a pytest plugin. Nothing runs as a server and nothing is deployed.

## Start

```bash
./init.sh                         # makes .venv, installs, lints, checks links, runs every test offline
.venv/bin/handoffpact demo        # one clean ticket and one faulted ticket
```

You need Python 3.11 or newer and uv.

## Stop

Press Ctrl+C. Every command runs in the foreground and ends on its own.

## Deploy

There is no deploy. A release is a tag on `main` and a GitHub release, made by the owner. See `docs/HUMAN_STEPS.md`. The package is not on PyPI.

## Roll back

1. Find the merge commit of the change on `main`.
2. Run `git revert -m 1 <merge-sha>` on a new branch.
3. Run `./init.sh`, push the branch and open a pull request.

The rollback point for the December 2026 cleanup is the `main` head before it merged. It is recorded in the cleanup pull request.

## Check health

- `./init.sh` ends with `init.sh: all checks passed`.
- `.venv/bin/handoffpact readme --check` reports no changes.
- `.venv/bin/handoffpact demo` shows the faulted ticket stopped by a contract.
- The CI badge on the README is green.

## Rotate a key

handoffpact uses no keys. Only a future record mode with a real model would read `GROQ_API_KEY` or `OPENROUTER_API_KEY`, and it is not built. If it is built, the owner makes a new key in the provider's console, puts it in a local `.env` file, deletes the old key and never commits either.

## Common errors

| Message | Cause | Fix |
| --- | --- | --- |
| `HandoffBlocked` | A guarded agent produced or received a message that breaks its contract | Read the violation path and rule. Fix the producer, not the contract |
| `mode must be 'stop' or 'warn'` | A typo in the mode | Use `stop` or `warn` |
| Contract file rejected | A TOML contract has an unknown rule or a bad type | Compare it with the files in `src/handoffpact/sample/contracts/` |
| Plugin test fails on drift | The consumer reads a field the contract does not promise | Add the field to the contract or stop reading it |
| `readme --check` fails | Results changed but the README did not | Run `.venv/bin/handoffpact readme` |
