# Contributing

This guide applies to every CapitalCurve repository that does not have a CONTRIBUTING.md of its own.

## How changes land

Use one pull request per outcome. Check for an existing branch first and include related tests and docs with the fix.
Keep independent releases separate. Validate locally, then push once per review round. Check the exact commit before
retrying CI; preserve running and passing jobs and retry only failed jobs after diagnosis. Stop on billing errors.
Never bypass required checks, independent review or release gates to save minutes.

Every change reaches the default branch through a pull request. The pull request must pass the Lint check before it
can merge. Lint checks only the lines a pull request adds or changes, so existing code never blocks a merge.

Explain a change in its pull request description or in a Markdown document, not in code comments. New comments and
docstrings fail the check.

## When an agent repeats a mistake

If an agent is corrected for the same mistake twice, don't add another instruction to the repository's AGENTS.md or
CLAUDE.md. Make the mistake fail a check instead:

- a lint rule,
- a type that makes the wrong thing fail to type-check, or
- an API change, such as a helper with the safe default built in.

Log each case as an issue with the `agent-mistake` label: what the agent did, the two corrections, and the check that
now stops it. Close the issue when the check merges.
