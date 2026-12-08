Every decision, with its reason and trade-off, is in [DECISIONS.md](https://github.com/geopjinfo/relay-capstone/blob/main/DECISIONS.md); the larger ones are ADRs in [docs/adr/](https://github.com/geopjinfo/relay-capstone/tree/main/docs/adr/). The ones that shape the engine:

| | Decision |
|---|---|
| D-001 | Relay is the graded core; add-ons stay outside the engine and are off by default |
| D-002 | Postgres is the store and the queue (`SELECT ... FOR UPDATE SKIP LOCKED`), no broker |
| D-632 | [ADR-0008](https://github.com/geopjinfo/relay-capstone/blob/main/docs/adr/0008-queue-and-scaling.md) keeps Postgres as the job queue and scales workers on due and leased jobs |
| D-003 | Leases with a fencing token (`lease_version`) |
| D-004 | Idempotency key is `{run_id}:{step_seq}`, persisted before dispatch |
| D-005 | Publish validation is structural; cycles are allowed |
| D-006, D-020, D-021 | The approval gate is a database check. The worker inserts `pending`, only the decision API decides, and a sensitive node runs only if the most recent gate before it was approved |
| D-007 | AI node: one repair retry with the validation errors, then the step fails |
| D-008 | Templates are path lookups only, no expression evaluation |
| D-009 | Run statuses are exactly the contract's six |
| D-010 | One `AiProvider` port: the mock LLM, a real pinned model or Prism-lite by config, and an in-process fake for tests |
| D-012 | Six attempts with exponential backoff and equal jitter, sized to outlast a 20 s outage |
| D-022, D-037 | One fenced transaction per checkpoint, two for a side effect; READ COMMITTED with the lock order jobs, approvals, runs |
| D-025 | Lease 20 s, heartbeat 5 s, both on the database clock |
