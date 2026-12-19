# Minimal testing

The goal is useful evidence, not the largest possible test suite. For low-risk, reversible changes, a mistake that is quick to detect and undo is acceptable. Make the smallest change, check the most likely failure, and move on.

## Choose a check and a stopping point

1. Name the changed behavior and the failure worth catching. Pick the cheapest existing check that could actually catch it, preferably through the entry point people use. Decide in advance what result is enough and what would justify another check.
2. Run that check once. For docs, a focused diff and relevant link checks usually suffice. For a small UI change, check the affected view and state. For a bug fix, use a focused reproduction or regression check. Do not automatically stack a unit test, integration test, and full suite for the same risk.
3. **Stop when the evidence is sufficient and required gates are satisfied.** Before adding a check, be able to say what distinct failure it catches and what you would do differently if it failed. If you cannot, skip it. Prefer one decisive check over several indirect ones; do not build a harness or test your tests for a one-off check. Add or test shared verification tooling only when its own behavior changed or a demonstrated failure could make its results wrong.
4. Reuse passing evidence for the same candidate, dependencies, configuration, environment, and behavior. Agent handoffs, resumed turns, and status requests do not invalidate that evidence. Leave required CI to its normal gate rather than duplicating it locally unless a local result will change the next action.

## For routine work, run the command

Not every action needs a separate test. For a known, authorized, reversible update, use the tool's normal update command directly. A successful command with output that already establishes the requested result is enough. If it does not, make one cheap readback (for example, check the installed version). Do not build a parallel migration, bit-for-bit comparison, custom test harness, or automatic rollback just because a routine update might fail.

If it fails, stop that command, keep the useful error, and check what actually changed. Fix the specific problem and continue from the failed step once the state is known. Do not blanket-revert partial progress. Use the existing recovery path if recovery is needed. Use a more careful procedure only for a concrete risk such as an irreversible migration, material downtime, required integrity verification, or a required approval or recovery step.

## Fail fast, then recover

On failure, capture the first useful error and distinguish a problem in the change from a broken test, fixture, or environment. Fix the specific cause or roll back the reversible change; rerun the affected check, not everything. Do not repeat the same unexplained failure or add speculative checks around it. Broaden coverage only if the failure reveals wider impact, a shared contract changed, the prior evidence no longer applies, or the project requires it.

## Keep the checks that matter

This is not permission to bypass required CI, hide a failure, or be casual with credentials, security boundaries, migrations, production data, or difficult-to-reverse changes. Run the required or risk-justified checks for those cases. A build does not prove deployment; when a live outcome is required, verify that outcome. At handoff, say what passed, what remains unverified, and why that matters. Do not claim a check you did not run.
