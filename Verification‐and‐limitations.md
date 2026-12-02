[docs/verification-report.md](https://github.com/geopjinfo/relay-capstone/blob/main/docs/verification-report.md) has the smoke test output, the kill drills, the failure drills, injection testing, the key-scheme answer and the measured quality targets. Requirements and the test that proves each are in [specs/requirements.md](https://github.com/geopjinfo/relay-capstone/blob/main/specs/requirements.md) and [docs/traceability.md](https://github.com/geopjinfo/relay-capstone/blob/main/docs/traceability.md); test names cite their REQ id.


## Throughput and capacity

On one shared 4 vCPU box, Relay sustained 50 runs a second with 3 workers × 4 slots when each run makes one 200 ms outside call, and peaked at 140 to 150 runs a second with instant calls, where the CPU ran out. Every run finished once, with 0 duplicates. The claim stays under 0.5 ms with 50,000 jobs due, so the queue isn't the limit: time spent waiting on outside calls is. Scale by adding worker slots, sized as slots = runs a second × (calls per run × upstream latency + about 30 ms). At 50 runs a second that's about 4.3 million runs a day flat out, or about 860,000 with 5× peak-hour headroom.

[Throughput and capacity](Throughput-and-capacity) has the measurements (EXPERIMENTS.md E-012, E-013), the maths, a users estimate with its assumptions, and what stays unproven above 150 runs a second.

## Known limitations
- One api process, and the console polls instead of getting pushed updates.
- After a `kill -9`, a run waits up to one lease TTL (20 s) before another worker picks it up. A graceful stop releases it at once.
- An `ai` step that was in flight during a crash runs again, so its tokens are spent twice.
- The provided mock world keeps its key cache and ledger in memory: a restart mid-drill can repeat a landed effect and voids the duplication result, so drills use `mode: down`, never a restart.
- The provided mock world checks its key cache before executing and stores the response after. Two requests with the same key in flight at once can both execute; backoff and timeouts make that rare, and the duplication check would show it.
- The provided mock LLM answers in prose, so offline every `ai` step fails its schema and the AI happy path is proved only in tests on the in-process fake. The live AI scenes need a real model, and under compose that takes an override file for the worker ([DEMO.md setup](Demo#setup-before-recording), D-212).
- A model can be talked into echoing injected text in its free-text `summary`. It can't change where a message goes or skip a gate, but the text reaches the channel the definition names.
- With a real model or Prism-lite, payload text, which can include customer emails and messages, is sent to the model provider. The mock keeps everything local.
- Under `fail_rate: 0.3`, about 0.07% of calls exhaust the six attempts and fail their run (E-008).
- Nothing is purged: runs, steps (with the full prompt and model reply of every AI call) and approvals are kept for the life of the database. That suits seeds and synthetic payloads, not real customer data (D-123).
- One shared bearer token; there are no user accounts or roles, so every approver is recorded as `demo-approver`.
- Schedule triggers are accepted at publish but never fire.
- A run that fails after a side effect doesn't undo it: there's no compensation node in the catalog. A sent email stays sent.
- Templated values that land in a URL are percent-encoded (D-059). A templated `order_action.order_id` always is, so `ord_1/../admin` stays one path segment, and a templated value of `.` or `..` fails the step. In an `http_request.url`, a value placed after the host is encoded, while a value that builds the scheme, userinfo, host or port, or that starts right where the host ends, is sent as is: template the whole base URL only from a source you trust. A literal `order_id` in the definition is sent as written.
- `http_request` fails the step on any non-2xx, so a workflow can't branch on the status, and a resolved URL that isn't `http` or `https` fails with `invalid_url`.
- The add-ons (support-triage injection corpus, NL workflow compiler, Prism-lite) aren't built yet; they come after the `v1.0-graded` gate (D-011).
