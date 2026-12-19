# Commit guide

Follow the repository’s commit-message and testing rules when they are stricter. Make each commit one coherent change: stage and review only the files needed for it.

## Title

Start with the change type and an imperative subject: [docs] Clarify the commit guide. Say what changes; avoid vague titles like [fix] Fix bug. Use the repository’s required tags or, by default, one of [feat], [fix], [perf], [refactor], [docs], [test], [build], [ci], [chore], or [revert].

If repository policy explicitly permits skipping CI, put [skip ci] immediately after the type tag. Do not use [skip ci] in the Agent Cookbook or as a substitute for required checks.

## Description

A straightforward change needs no body if the title tells the whole story. Otherwise add a blank line after the title, then explain why the change was needed and any behavior, compatibility, or tradeoff a reviewer should know. Add a short Testing note if the checks or limitations are not obvious. Use actual line breaks. Never include secrets or unrelated private details.

## Testing

Use [minimal testing](testing.md) to choose checks and decide when to stop.

- Run the smallest checks that exercise the changed behavior and its realistic risks. For documentation, check the diff, formatting, and referenced links. For behavior changes, run the focused tests that cover the normal use and relevant regression. Expand to integration tests or broader suites when the change crosses boundaries, alters a shared contract, or the project requires them.
- Make sure the tested code matches what will be committed. If unstaged or generated files can change the result, validate the staged snapshot. Reuse passing evidence only when the relevant inputs and environment are unchanged.
- Complete applicable pre-commit checks before committing. Do not bypass repository gates or present a failure, skipped check, or unavailable environment as a pass. Record what you ran and what could not be verified; follow the repository’s rules for a work-in-progress commit.
