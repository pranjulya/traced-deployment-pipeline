# Detailed Agent Rules

Preserved from the pre-rollout root instructions. These rules remain authoritative for implementation and status changes.

# Coding-agent workflow
Planning package only. Do not implement until user approves phase 00. Implementation.md controls scope and state. Read PRD → HLD → evaluation → LLD → ADRs → active phase; state assumptions and stop only for genuinely blocking ambiguity. Implement one approved phase at a time, smallest change; do not alter other projects.

Before changes, inspect existing repository and callers; use graph tools and coverage if available, otherwise disclose absence and inspect source directly. Never claim graph coverage without evidence. Write meaningful fixture checks before nontrivial implementation. Keep telemetry payload-free and accounting independent of traces. Never replace unknown cost with zero.

Review gate requires requirement mapping, actual test evidence, failure handling, rollback impact, security/privacy check and learner explanation. Mark COMPLETE only after review; record commands/results in the active phase. Changes to contracts update master and affected docs/ADRs together. No deployment, paid calls, external notification or publication without authorization. No .claude specialists or commands: seven explicit phase files already provide the necessary workflow; add only when a repeated task justifies them.

## Former Claude-Specific Context

# Project operating instructions
Read AGENTS.md and Implementation.md first. They define the same workflow for every coding agent. This is PLANNING_ONLY; no implementation files are present or requested. All future source paths in phase files are proposals. Maintain one active phase and evidence-driven gates. Never invent benchmark results or call a local single-host reference high availability. No separate agent-specific policies or duplicate source of truth.
