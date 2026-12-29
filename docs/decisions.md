# Architectural Decisions & Rationale Index

Decisions here are binding constraints. Create a full ADR only for a hard-to-reverse, surprising decision with a material trade-off.

## Decision Index

| Decision | Status | Rationale / Context | Consequence / Trade-off |
|---|---|---|---|
| Diagnostic traces plus durable ledger | Accepted | Telemetry loss must not erase billable usage. | Operators reconcile the two planes explicitly. |
| Single-host reference deployment | Accepted | Keep the learning topology reproducible. | It is not presented as high availability. |
| Allowlisted telemetry | Accepted | Prevent observability from leaking content. | Adding attributes requires privacy review. |
