# Workboard QA Agent

> **Superseded by [Crosscheck](https://github.com/2xgrowthagency/workboard-verify).** Use Crosscheck when installed, even if a task names `$independent-verification`. Otherwise, follow this plugin's full verification instructions. Get the owner's approval before installing either plugin.

A Codex plugin that independently verifies completed work, recommendations, and QA processes against raw evidence in a read-only session.

Use it when you want a separate reviewer before handing off work or acting on a finding. Requires [Codex CLI](https://learn.chatgpt.com/docs/developer-commands#codex-plugin) with `codex plugin` support, a working Codex session, and read access to the target and its evidence. Workboard is not required.

## Quickstart

```sh
codex plugin marketplace add jtcchan/workboard-qa-agent
codex plugin add workboard-qa-agent@workboard-qa-agent
codex plugin list --marketplace workboard-qa-agent
```

The plugin should appear as `installed, enabled`. From a local clone, replace the first command with `codex plugin marketplace add "$(pwd)"` at the repo root.

Start a fresh Codex session that did not create or edit the target, then invoke `$independent-verification`. Include the goal, what a pass allows next, the exact target and evidence snapshot, required checks, permitted commands, the report path, and whether results may be posted:

```text
Use $independent-verification to check the changes at <commit SHA> against
<acceptance criteria>. Inspect the diff and run <test command>. Keep the
target read-only. Write qa-report.md under qa/review and do not post results.
```

## Good at / Not good at

- **Good at:** checking deliverables (code, UI, docs, data, or operational state), testing whether evidence supports a recommendation, and evaluating whether a QA process catches real failures.
- **Not good at:** fixing issues, approving or shipping changes, or checking work in the same session that produced it. Summaries and screenshots are treated as leads, not proof.

## Verdicts and output

Every run returns one verdict:

- `PASS`: all required checks passed with saved evidence. For a recommendation, `PASS` means ready for human review, not approved to act.
- `FAIL`: a required criterion failed or evidence contradicted the claim.
- `BLOCKED`: missing evidence, access, or session separation prevented a safe verdict.

Each run prints a short summary and next step in chat, writes the full record to `qa-report.md` when local writes are allowed, and posts results only to explicitly authorized destinations. See [SKILL.md](plugins/workboard-qa-agent/skills/independent-verification/SKILL.md) for the full rules.

## License

[MIT](LICENSE)
