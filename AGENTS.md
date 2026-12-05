# AGENTS.md

Every agent (Claude Code, Cowork, Codex, Hermes) reads this file before it does anything.
Confirm with this first line in your reply: "Read AGENTS.md (version <date>)."

AGENT-RULES START (version 2026-11-30)
These are stand-in rules. The agents-kit installer replaces everything between the
START and END lines with the current shared rules. Do not edit this block by hand.

1. Do not ask questions. If something is not clear, write your assumption and continue.
2. Do not stop until you have a deliverable result.
3. Use free tools and free tiers only. Do not spend money.
4. Skip any step that needs a key, a sign-in or a payment. List it under "Manual steps".
5. Never commit secrets. Keys go in .env (git ignored). List every key in .env.example.
6. Ask before you delete files, rewrite history or change anything you cannot undo.
7. Write the least code that works. Test each step before the next step.
8. Record each real choice (stack, service, data model) in DECISIONS.md.
9. Keep README.md and PROJECT_CONTEXT.md true when setup or commands change.
10. End with a plain recap: what works, what is left, Manual steps.
AGENT-RULES END

## Project notes

Put rules that are only for this project below this line. The installer keeps them.

- Read PROJECT_CONTEXT.md next, then PROGRESS.md, feature_list.json and DECISIONS.md.
- Run `./init.sh` before and after any change. It makes `.venv`, installs the package with its dev tools, runs ruff (lint and format check), checks links and runs every test offline.
- Never type numbers into README.md or `docs/index.html`. Run `.venv/bin/handoffpact readme` to rewrite them from `results/`.
- Never change results, reference values or tests to make code pass.
- Keep the library small: one file for the checker, one for the decorator, one for the plugin.
- Tests run offline. A conftest guard blocks every connection that is not local.
- Docs use no em dashes, no dashes as punctuation and no semicolons. A test checks it.

### Commands

| Task | Command |
| --- | --- |
| Install, lint and test | `./init.sh` |
| Lint only | `.venv/bin/ruff check src tests scripts examples` and `.venv/bin/ruff format --check src tests scripts examples` |
| Test only | `.venv/bin/python -m pytest` |
| Build | No separate build. `uv pip install -e ".[dev]"` inside `init.sh` installs the `handoffpact` command and the pytest plugin. |
| Demo | `.venv/bin/handoffpact demo` |
| Benchmark | `.venv/bin/handoffpact bench --faults 2100 --clean 500 --seed 2026 --out results/final-seed2026.json` |
| Check one message | `.venv/bin/handoffpact check CONTRACT.toml msg.json --context ctx.json` |
| Rewrite README numbers | `.venv/bin/handoffpact readme` (CI runs `readme --check`) |
| Contract docs | `.venv/bin/handoffpact docs` |

Needs Python 3.11 or newer and uv. No runtime dependencies.

### Folder map

- `src/handoffpact/`: the library. `contract.py` is the checker, `guard.py` the decorator, `pytest_plugin.py` the plugin.
- `src/handoffpact/sample/`: the four agent sample pipeline, its contracts and an invented policy corpus.
- `examples/contract_test/`: the plugin example with a planted drift.
- `tests/`: pytest suite, offline.
- `results/`: benchmark JSON. The README reads numbers only from here.
- `scripts/`: link checker and social preview.
- `docs/`: walkthrough, generated contract pages, release check, build prompt, results page.
- `evals/cases.jsonl`: behaviour cases for the contracts and the sample pipeline, each tied to a test.
