# Architecture

> Verified against `3adca46` (2026-10-14). Update in the same commit as any flow, state, or invariant change.

## 1. Shape

Observable reference deployment for a bounded agent with durable usage accounting, payload-free telemetry, dashboards, alerts, and failure drills.

## 2. Component Map

| Component | Responsibility |
|---|---|
| `app/` | Source area; see `AGENTS.md` for literal files |
| `deploy/` | Source area; see `AGENTS.md` for literal files |
| `scripts/` | Source area; see `AGENTS.md` for literal files |

Detailed project design remains in the existing HLD, LLD, ADR, operations, and evaluation documents. This file is the short routing map, not a duplicate specification.

## 3. Invariants

| ID | Invariant | Enforced in |
|---|---|---|
| I1 | Telemetry contains no prompt, response, or tool payloads. | Source and tests mapped in `AGENTS.md` |
| I2 | Durable accounting is independent of trace delivery and never converts unknown cost to zero. | Source and tests mapped in `AGENTS.md` |
| I3 | The bounded agent invokes only the configured fixture tools. | Source and tests mapped in `AGENTS.md` |

## 4. State & Persistence Models

See the mapped source modules and existing detailed design documents for schemas, stores, and lifecycle state.

## 5. Error Map

| Failure Case | Internal Handling | Client/Operator Result |
|---|---|---|
| Invalid or untrusted input | Validate at the boundary before state mutation | Typed rejection without internal detail |
| Required dependency unavailable | Preserve durable state and fail explicitly | Retryable/unavailable outcome; never fabricated success |
| Invariant violation | Stop the transition and retain evidence | Deterministic failure visible to tests and operators |
