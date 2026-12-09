# AI coding agent workflow templates (free sample)

Three copy-ready files that stop an AI coding assistant from drifting, losing context, or reporting "done" on work that is not done. They work with any assistant that reads plain files in your repository: Claude Code, Cursor, GitHub Copilot, Codex, Gemini CLI, Windsurf and similar tools.

| File | What it does | Use it when |
|---|---|---|
| [`01-entry-agents.md`](01-entry-agents.md) | A root `AGENTS.md` under 120 lines: workspace boundary, what to read next, stage table, the five rules most often broken, canonical commands | Day 1, in every repository |
| [`16-task-packet.md`](16-task-packet.md) | A seven-part work order for handing a task to a sub-agent, with a machine-checkable header and a time box | Whenever one agent delegates to another |
| [`17-report-contract.md`](17-report-contract.md) | The report a worker must write back: status, evidence with exit codes, changed files with hashes, and "what I did not verify" | Every delegated task, before anyone says "done" |

## How to use them

1. Copy `01-entry-agents.md` to your repository root as `AGENTS.md`.
2. Replace the `orders-api` example paths and commands with your own.
3. Delete any section you do not need. A short file the assistant reads in full beats a long one it skims.
4. When you delegate a task, fill in `16-task-packet.md` and require the answer in the `17-report-contract.md` format. Re-run the listed commands yourself before you accept the result.

The examples use a generic `orders-api` web service. Tool file paths and limits change; check your assistant's current documentation.

## The full kit

These three files come from a set of 28 templates that ship with the **Coding Assistant Rules and AI Agent Workflow Manual**: 112 pages, 14 chapters, 18 architecture diagrams and 30 common problems with cause, fix and prevention. The other 25 templates cover path-scoped rules, memory and resume files, role briefs, action tiers and approval gates, a QC rubric with a two-round review loop, guard hooks and a permissions policy.

Get the manual and all 28 templates: https://whop.com/aivisionx-3a9f/coding-assistant-rules-and-ai-agent-workflow-manual/

## Licence

You may use and adapt these three files in your own projects, including commercial ones. Please do not resell them. This is an independent guide, not affiliated with or endorsed by any tool vendor.
