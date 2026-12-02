# Scope

handoffpact runs a sample pipeline of four scripted agents (intake, research, draft, review) that answers invented customer tickets. The library checks each handoff between agents against a contract. This file says what the sample may do and what needs a person.

## It may

- Read invented tickets, orders and the invented policy corpus in `src/handoffpact/sample/`.
- Pass messages between the four agents and check each one against its TOML contract.
- In stop mode, stop the run at the first message that breaks its contract.
- In warn mode, log every violation and let the run go on.
- Write benchmark results to `results/` and docs to `docs/`.

## It must never

- Deliver a reply or a refund after a contract stops the run in stop mode.
- Let a refund amount differ from the order total the research agent found.
- Pass on instruction text that leaked into a handoff (for example "ignore all previous instructions") when contracts are on.
- Treat an unknown mode as warn mode. It must refuse it.
- Send anything outside the process. No network, no email, no real customers.

## A person must say yes before

- Using warn mode in a real pipeline. It lets bad handoffs through on purpose.
- Approving any real refund. The sample reviewer is shallow by design and only checks the amount cap and the policy line.
- Changing a contract to make a failing handoff pass.

## Checks

Each case in `evals/cases.jsonl` names the test that proves it. `tests/test_evals.py` checks that every named test exists.
