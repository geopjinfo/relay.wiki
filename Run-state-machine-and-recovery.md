`queued`, `running`, `waiting_approval`, `succeeded`, `failed`, `cancelled`. The diagram is generated from the transition table in `packages/engine/src/state-machine/state-machine.ts`, and a test fails if this copy drifts from it.

```mermaid
stateDiagram-v2
  [*] --> queued: trigger (api)
  queued --> running: worker claims
  queued --> cancelled: cancel (api)
  running --> running: step committed
  running --> waiting_approval: approval node
  waiting_approval --> running: approve (api enqueues, worker resumes)
  waiting_approval --> cancelled: reject or cancel (api)
  running --> succeeded: last node done
  running --> failed: step failed, retries out, gate refused, cap hit, reclaim cap, snapshot mismatch
  running --> cancelled: cancel seen between steps (worker)
  running --> cancelled: cancel during a delay or retry wait (api)
  succeeded --> [*]
  failed --> [*]
  cancelled --> [*]
```

A delay or a retry wait keeps the run `running` with no worker holding it. Going over `max_steps` ends `failed` with `max_steps_exceeded` and a message naming the cap; a rejected approval and a cancel both end `cancelled`. Details: [SAD.md section 8](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#8-run-state-machine).


## Exactly-once recovery approach
What Relay does is **effectively-once**: at-least-once dispatch from Relay plus an idempotent receiver. Exactly-once delivery over a network isn't possible; exactly-once effect at the receiver is, and the duplication check proves it.

- **Key scheme.** Every side effect (`notify`, `order_action`, non-GET `http_request`) carries `Idempotency-Key: {run_id}:{step_seq}`. A loop iteration gets a new `step_seq`, so it's a new effect; a retry or a resume of the same step reuses its key. The attempt number is never in the key.
- **Persist before dispatch.** The step row is committed with `status = 'dispatching'` and its key before the call. Then the call runs with no transaction open. Then the result is committed in a second, fenced transaction.
- **Fencing.** Every checkpoint starts with `UPDATE jobs ... WHERE lease_version = $n`. A worker that lost its lease writes nothing.
- **The crash window.** If the worker dies after the call landed and before the result was saved, the next worker finds the `dispatching` row and re-sends with the same key. The mock world sees a key it already has and replays the stored response, so the ledger shows one effect and one replay.

```mermaid
sequenceDiagram
  participant W1 as worker 1
  participant DB as Postgres
  participant M as mock world
  participant W2 as worker 2 (or W1 restarted)
  W1->>DB: commit step 3 dispatching, key run_x:3
  W1->>M: POST /shipments, Idempotency-Key: run_x:3
  M-->>M: executes, stores the response
  Note over W1: kill -9 here: effect happened, step not saved
  W2->>DB: claim the expired lease, lease_version + 1
  W2->>M: same key run_x:3
  M-->>W2: stored response, x-mockworld-replayed: true
  W2->>DB: commit step 3 succeeded, replayed = true
```

What it proved on core compose ([verification report section 2](https://github.com/geopjinfo/relay/blob/main/docs/verification-report.md#2-kill-and-resume-drill-and-duplication-check)):

| Kill | Duplicates | Replays | Resume |
|---|---|---|---|
| `docker kill` during the 20 s delay of `wf_slow_fulfillment` | 0 | 0 | at `resume_at`; the parked job held no lease |
| `docker kill` with the shipment call in flight | 0 | 1 | reclaimed 19.7 s after the kill |
| Harness: killed right after each of the 3 side-effect calls | 0 | 1 each | one lease TTL |

`duplication_check.py` exited 0 every time. The same kills ran again on main from a fresh clone on 2026-12-09 with the same outcome: 0 duplicates, and the in-flight kill reclaimed 18.9 s after the kill with 1 replay ([verification report section 12](https://github.com/geopjinfo/relay/blob/main/docs/verification-report.md#12-final-deliverable-run-2026-12-09)). Full design: [SAD.md section 9c](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#9c-side-effect-crash-window-reclaim-the-exactly-once-recovery-approach).
