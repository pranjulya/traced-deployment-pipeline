<!-- agent-context-pack:v1 -->
# AGENTS.md

Entry point for AI agents and contributors. Read this first; open other files only when a branch below applies.

## Identity

- **Project:** traced-deployment-pipeline
- Observable reference deployment for a bounded agent with durable usage accounting, payload-free telemetry, dashboards, alerts, and failure drills.
- Source roots: `app/`, `deploy/`, `scripts/`.
- Tests and committed evidence are the behavioral contract; planned paths are not treated as implemented.

## Working Rule

Treat `docs/architecture.md` as the current map. Open source only for the specific change; use the module map before broader discovery.

## Read by Branch

| Branch | Read |
|---|---|
| Any implementation or status change | `docs/agent-rules.md` first |
| Changing a flow, state model, or invariant | `docs/architecture.md` |
| New capability or changed requirement | `docs/requirements.md` and its change protocol |
| Why a constraint exists | `docs/decisions.md` |

## Module Map

| Path | Owns |
|---|---|
| `app/accounting.py`, `app/agent.py`, `app/api.py`, `app/config.py` | app responsibilities: accounting, agent, api |
| `app/main.py`, `app/money.py`, `app/pricing.py`, `app/providers.py` | app responsibilities: main, money, pricing |
| `app/telemetry.py`, `app/tools.py`, `deploy/fixtures/load_ledger_fixture.py`, `deploy/sink/notify_sink.py` | related source areas responsibilities: telemetry, tools, load-ledger-fixture |
| `scripts/check_docs.py` | Context-pack drift check used by `make docs-check` and CI |

## Conventions (Non-Obvious Only)

- Write the failing behavior check before non-trivial implementation.
- Preserve project status gates and evidence rules in `docs/agent-rules.md`.
- Keep dependencies minimal; record hard-to-reverse additions in `docs/decisions.md`.
- Update code and its affected context docs together.

## Verify Ladder

```bash
python -m pytest tests/ -q
make docs-check
```
