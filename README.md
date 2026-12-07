# Workboard QA Agent

A Codex plugin for independently checking completed work, recommendations, and QA processes against original evidence. Use it when you need a second reviewer before handing off work or acting on a finding.

You need a [Codex CLI](https://learn.chatgpt.com/docs/developer-commands#codex-plugin) that supports `codex plugin`, a working Codex session, and read access to the target and its evidence. Workboard is optional.

## Quickstart

```sh
codex plugin marketplace add jtcchan/workboard-qa-agent
codex plugin add workboard-qa-agent@workboard-qa-agent
codex plugin list --marketplace workboard-qa-agent
```

The list should show the plugin as `installed, enabled`. To install from a local clone instead, run `codex plugin marketplace add "$(pwd)"` from the clone root in place of the first command.

Start a fresh Codex session that did not produce or change the target. Ask for `$independent-verification` and give it the goal, what a pass should allow next, the exact revision or snapshot of the target and evidence, the required checks, what it may run, and where to save the report. Say whether it may post results and where.

```text
Use $independent-verification to check the changes at <commit SHA> against
<acceptance criteria>. Inspect the diff and run <test command>. Keep the
target read-only. Write qa-report.md under qa/review and do not post results.
```

## What to expect

- **Good fit:** checking a deliverable, testing whether evidence supports a recommendation, or evaluating whether a QA process catches real failures.
- **Not a fit:** fixing the target, approving a change, or verifying work from the same task that produced it. A builder summary is a lead, not proof.

The verifier returns one verdict. `PASS` means all required checks passed and the evidence is saved. `FAIL` means a required criterion was not met. `BLOCKED` means the verifier could not safely establish whether the requirements were met, for example because evidence or access was missing. A `PASS` on a recommendation means it is ready for human review. It does not authorize action.

The verifier summarizes the outcome and next step in chat and records the target, checks, findings, and limitations in `qa-report.md` when local writes are allowed. It posts results only to destinations explicitly authorized for the task. See the [skill and reporting contract](plugins/workboard-qa-agent/skills/independent-verification/SKILL.md) for details.

## License

[MIT](LICENSE)
