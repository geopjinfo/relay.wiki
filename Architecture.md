The full design is [docs/architecture/SAD.md](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md). This is the short version.

**Context.** Relay sits between the people and callers who start and approve work, and the two outside systems it calls: the mock world (email, chat, orders, shipments) and an AI provider.

```mermaid
flowchart LR
  author[Workflow author] -->|REST + Bearer| relay
  caller[Webhook caller] -->|POST /hooks + X-Relay-Secret| relay
  approver[Approver / operator] -->|browser| relay
  relay[Relay<br/>api, worker, console, Postgres]
  relay -->|Idempotency-Key, timeout| world[Mock world :9210]
  relay -->|chat completions, timeout| ai[AI provider<br/>mock LLM :9001, real model,<br/>or Prism-lite :8090]
```

**Containers.** Two processes and one database. The api never runs a step; the worker never serves the public API.

```mermaid
flowchart TB
  console[apps/console<br/>Vite + React] -->|HTTP JSON + Bearer| api[apps/api<br/>Fastify]
  api --> pg[(Postgres 16<br/>store + queue)]
  worker[apps/worker<br/>claim, lease, run loop] --> pg
  api -.-> engine[[packages/engine]]
  worker --> engine
  worker -->|side effects| world[Mock world]
  worker -->|ai nodes| ai[AI provider]
```

**The five decisions that matter most.** The full list is under [Design decisions](Design-decisions).

1. Postgres is the store and the queue (D-002). A step's result and the job's next state commit together.
2. Persist the step and its key `{run_id}:{step_seq}` before the call, and reuse the key on every re-send (D-004).
3. Every write checks the lease's fencing token, `lease_version` (D-003), so a stalled worker can't overwrite progress.
4. The approval gate is a database check, not a prompt (D-006).
5. Every behaviour reproduces offline on the mocks and an in-process fake model (D-010).

Where to read more: engine internals in SAD section 6, data model and data governance in section 7, crash windows in sections 9 and 10, security in 11 and 13.1.7, observability in 12, quality targets in 2, risks in 18.


## Deployment view
Local Docker Compose. Ports are published on `127.0.0.1` only, and every image is pinned by digest.

| Service | Profile | Port | Role |
|---|---|---|---|
| `postgres` | core | 5432 | Store and queue, volume `pgdata` |
| `mock-world` | core | 9210 | Provided side-effect target with an idempotency ledger |
| `mock-llm` | core | 9001 | Provided OpenAI-compatible mock (answers in prose, never JSON) |
| `migrate` | core | none | One-shot: migrations and seeds, before the api and worker start |
| `api` | core | 8080 | REST, webhook, console under `/console/`, `/docs` |
| `worker` | core | internal metrics only | Runs the steps; scale with `--scale worker=2` |
| `site` | site | 8085 | The landing page, static files behind Caddy (`--profile site`) |
| `jaeger` | addons | 16686, 4318 | Tracing UI and OTLP, with `OTEL_ENABLED=true`; a captured trace and the worker's metrics are in the [verification report](https://github.com/geopjinfo/relay/blob/main/docs/verification-report.md#observability-snapshot) |
| `prometheus`, `grafana`, `loki`, `alloy` | observability | 9090, 3000 | SLOs, burn-rate alerts, the "Relay overview" dashboard and 7 days of shipped logs; set `GRAFANA_ADMIN_PASSWORD` first ([RUNBOOK](Runbook#slos-and-alerts)) |

The full diagram and which env each container gets are in [SAD.md section 13](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#deployment-view).

### Tenancy

One build serves one org or many. `RELAY_TENANCY=single`, the default, is the install described above: one org (`org_default`) with one workspace (`ws_default`), and the `graded` profile only ever runs this way. `RELAY_TENANCY=multi` serves many orgs from the same api, workers and Postgres: the org is the account, plan and billing boundary, the workspace is the isolation boundary that row-level security enforces, an API key acts in its own workspace, a signed-in request names its workspace in `X-Relay-Workspace`, and another tenant's resources answer 404 ([ADR-0012](https://github.com/geopjinfo/relay/blob/main/docs/adr/0012-tenancy-model.md)).

Multi mode needs the production profile and refuses to start without an api database login that RLS holds, the SSRF guard on with no allowlist, and an email sender, or with the demo token or the hosted trial on. Turn it on with `docker compose -f compose.yaml -f compose.multi.yaml up -d --wait`, or `deploy/helm/relay/values-multi.yaml` on Kubernetes, after setting what [RUNBOOK, Multi mode](Runbook#multi-mode) lists. People sign up into a personal org or join from an invite, org owners add workspaces and members, plan limits apply per org, and a platform operator can override an org's limits or suspend it. How it is built: [SAD, Tenancy in multi mode](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#tenancy-in-multi-mode-v3-adr-0012). Running it, limits, troubleshooting and upgrading: [RUNBOOK, Multi-mode operations](Runbook#multi-mode-operations). Per-tenant numbers: [CAPACITY.md](Throughput-and-capacity#per-tenant-numbers).

## Design document map

The full software architecture document is [SAD.md](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md). Where to find each topic:

| Section | Covers |
|---|---|
| [1. Purpose, scope and how to read this](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#1-purpose-scope-and-how-to-read-this) | Scope and quality targets |
| [2. Context](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#2-context) | Actors, outside systems and quality attributes |
| [3. Constraints](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#3-constraints) | What the pack and the brief fix |
| [4. Containers and components](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#4-containers-and-components) | api, worker, console, engine, db and clients, and how they talk |
| [5. Console (frontend)](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#5-console-frontend) | Screens, polling, token handling and the CSP |
| [6. Engine internals](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#6-engine-internals) | Node catalog, template resolution, the AI node and its repair retry |
| [7. Data model](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#7-data-model) | Tables, keys, indexes and data governance |
| [8. Run state machine](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#8-run-state-machine) | States and transitions |
| [9. Key flows](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#9-key-flows) | Trigger, claim, step, approval, cancel and each crash window |
| [10. Concurrency and durability](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#10-concurrency-and-durability) | SKIP LOCKED claim, leases, fencing and lock order |
| [11. Security](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#11-security) | Auth, webhook secrets, untrusted payloads and model output |
| [12. Observability](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#12-observability) | Logs, traces and metrics |
| [13. Configuration and deployment](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#13-configuration-and-deployment) | Env schema, compose and the container baseline |
| [14. Add-ons](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#14-add-ons) | Support triage, NL compiler and Prism-lite |
| [15. Technology and dependencies (full scope)](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#15-technology-and-dependencies-full-scope) | Every dependency, its version and why |
| [16. Architecture decisions](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#16-architecture-decisions) | Index of the ADRs |
| [17. Open decisions (each needs a D-entry)](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#17-open-decisions-each-needs-a-d-entry) | Choices still open or decided, each with its D-entry |
| [18. Risks and known limitations](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#18-risks-and-known-limitations) | What can go wrong and what's deferred |
