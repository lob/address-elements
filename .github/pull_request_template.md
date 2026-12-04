<!-- Agent: this template is report-only advice, never a gate. Read the rollback plan first, then the rest.
     Explore: does each section answer from the diff, not from the ticket title? Iterate: ask the author one short question per gap.
     Do not: demand flags, tickets or extra tooling; fail or block the PR; list files or check results as feedback. -->

## Problem

<!-- Agent: look for the problem in one or two sentences and the acceptance criteria this PR satisfies, listed.
     Good: "Slow upstream calls hold workers open. Satisfies: configurable timeout; existing error returned."
     Anti-patterns: a ticket title alone; "reviewed and confirmed"; criteria copied but not mapped to the diff. -->

_What problem does this change solve? Which acceptance criteria does this PR satisfy? (list them)_

## Solution

<!-- Agent: look for how, in a few sentences.
     Anti-patterns: file lists, diff stats, "all checks passed". Do not restate the code. -->

_How does this change solve it?_

## Rollback plan

<!-- Agent: this is the top field. Look for the Revert button, a named flag the PR adds or uses, or manual steps.
     Schema or data change that cannot be undone: the author should say so and describe the tested rollback (for example dual-write validation in staging).
     Anti-patterns: "revert" alone on a data change; "disable the flag" when no flag exists in the diff.
     Do not ask the author to create a flag; suggest the Revert button as the default. -->

_Use the Revert button on the merged PR, turn off a named flag, or give manual undo steps._

## Test plan

<!-- Agent: look for Setup (environment, flag, test data), numbered steps, and the expected result of each.
     No user-facing change: the author names the covering tests.
     Anti-patterns: "tested locally", "should pass", steps without expected results. -->

_Give setup, steps and the expected result so a reviewer can try the change; list the unit, integration or end-to-end tests that cover it._

## Docs

<!-- Agent: optional. Required only when the diff edits a runbook or CHANGELOG; then expect one line on what changed.
     Anti-patterns: asking for docs on ordinary code; flagging a deleted Docs section. -->

_List documentation changes, or write "N/A" and why. Update CHANGELOG for public API or cross-service contract changes, and the runbook when alerts, failure modes or manual recovery steps change._

<details>
<summary>Author attestations</summary>
<!-- Agent: all six lines should be present, each checked or "N/A: <reason>". Sanity-check checked boxes against the diff (for example tests ticked but no test file changed).
     Anti-patterns: a bare N/A, TBD or dash; deleted lines; treating the feature-flag line as a rule to create flags. It is a prompt to say whether a flag applies. -->

Keep every line. Check each line, or write "N/A" and why. Do not delete lines.

- [ ] The acceptance criteria are met.
- [ ] Tests are added or updated, with no drop in coverage.
- [ ] The user-facing change is behind a feature flag, with a removal ticket.
- [ ] The new endpoint or job has logs, metrics and an alert.
- [ ] If the change touches PII, payment data or auth, logs are redacted, encryption is in place and access control is reviewed.
- [ ] The design doc is approved, if needed.

</details>
