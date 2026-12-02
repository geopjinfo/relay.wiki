<details>
<summary>The terms the engine docs use, from checkpoint to snapshot</summary>

| Term | Means |
|---|---|
| Checkpoint | One fenced transaction that moves a run forward: a step row, the run's position and the job's state commit together. A side-effect step has two |
| Effectively-once | At-least-once sending plus a receiver that dedupes on the key, so each effect happens once |
| Fence | The first statement of every checkpoint: `UPDATE jobs ... WHERE lease_version = $n`. Zero rows means the lease is gone |
| Lease | A worker's time-limited claim on a run's job, renewed by a heartbeat |
| `lease_version` | The fencing token. It goes up by one on every claim |
| Reclaim | A claim that takes a job whose lease expired, after a crash or a stall |
| `step_seq` | A step's 1-based position in a run. Loop repeats get new ones; retries don't |
| Open step row | A step in `dispatching`, `retry_wait` or `waiting`. A resume continues it instead of starting a new one |
| Replay | The receiver returning its stored response for a key it has already seen |
| Gate | The check before a `requires_approval` node: the most recent approval this run passed must be `approved` |
| Parked | A job waiting for an approval decision; no worker holds it |
| Due | A job whose `run_at` has passed, so it may be claimed |
| Transient, permanent | Error classes. Transient errors (timeouts, connection errors, 5xx, 408, 429) are retried; everything else fails the step |
| Snapshot | The copy of the definition a run takes at trigger time and executes, whatever happens to the workflow later |

</details>
