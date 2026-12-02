Interactive docs: Swagger UI at [`/docs`](http://localhost:8080/docs) and the OpenAPI JSON at `/docs/json`, generated from the route schemas and served without auth. The committed snapshot is [apps/api/openapi.json](https://github.com/geopjinfo/relay-capstone/blob/main/apps/api/openapi.json); a test fails when the routes drift from it, and `pnpm openapi:update` rewrites it.

The production profile's document is committed as [apps/api/openapi.production.json](https://github.com/geopjinfo/relay-capstone/blob/main/apps/api/openapi.production.json), and `@relay/sdk` ([packages/sdk](https://github.com/geopjinfo/relay-capstone/blob/main/packages/sdk)) is a typed client generated from it with openapi-typescript and openapi-fetch:

```ts
import { createRelayClient } from '@relay/sdk';

const relay = createRelayClient({ baseUrl: 'http://localhost:8080', token: process.env.RELAY_TOKEN });
const { data, error } = await relay.POST('/workflows/{workflowId}/trigger', {
  params: { path: { workflowId: 'wf_order_fulfillment' } },
  body: { input: { order_id: 'ord_1' } },
});
```

Paths, parameters, bodies and responses are all typed, and an error status comes back as `error` rather than a throw.

The `relay` CLI ([apps/cli](https://github.com/geopjinfo/relay-capstone/blob/main/apps/cli)) runs on the same client. It reads `RELAY_URL` and `RELAY_TOKEN`:

```bash
export RELAY_TOKEN=<demo token or API key>
pnpm relay validate my-workflow.json        # publish's checks, nothing stored
pnpm relay publish wf_order_fulfillment
pnpm relay trigger wf_order_fulfillment --input '{"order_id":"ord_1"}' --tail
pnpm relay tail run_01J...                  # follow a run until it ends
```

Exit codes: 0 success, 1 refused or the run didn't succeed, 2 usage, 3 `tail` timed out. Versioning: the pack routes stay unprefixed and frozen, and v2 only adds routes and optional fields ([D-320](https://github.com/geopjinfo/relay-capstone/blob/main/DECISIONS.md)).

| Route | Does |
|---|---|
| `GET /workflows`, `POST /workflows` | List workflows; create a draft in the seed shape |
| `GET /workflows/{id}`, `PUT /workflows/{id}` | Read one (webhook secret shown as `[Redacted]`); replace its definition. A `PUT` on a published workflow moves it back to `draft` until it's published again; runs already started keep their snapshot (D-024). Under `production` with `RELAY_LIVE_EDIT`, the edit changes only the draft and the published version keeps serving (REQ-220) |
| `POST /workflows/{id}/publish` | Validate and publish; 422 with a distinct code per problem, including a template that names an unknown node or isn't a path. Warnings (a sensitive node with no approval before it, one approval reused by a second sensitive node, a limit that isn't enforced yet, or an AI node in a workflow with `max_ai_tokens: 0`) come back in `warnings` and don't block |
| `POST /workflows/{id}/trigger` | Manual trigger, body `{"input": {...}}`; 202 with `run_id`. Under the production profile an optional `Idempotency-Key` header makes a retry with the same body return the first run (`Idempotent-Replayed: true`) for 24 h; another body with that key is 422 (REQ-229). Under production, while `RELAY_MAX_READY_JOBS` (10,000) runs already wait for a worker, a new run is refused with 503 `queue_full` and `Retry-After` (REQ-261) |
| `POST /hooks/{workflowId}` | Webhook trigger, checked against `X-Relay-Secret`; 401 or 403 without the right one |
| `GET /runs`, `GET /runs/{runId}` | Run history, newest first with a cursor and filters (`status`, `trigger`, `errorCode`, `createdFrom`, `createdTo`, `idPrefix`); one run with its snapshot and full step trace, or `?steps=summary` without step payloads |
| `GET /runs/{runId}/steps/{stepSeq}` | One step of a run in full |
| `GET /stats` | Overview numbers for runs created in a window (default the last 24 hours): counts by status and trigger, success rate, p50/p95 duration, AI tokens, approvals pending, hourly or daily series |
| `POST /runs/{runId}/cancel` | 200 if no worker holds the run, 202 if one does, 409 if it already ended |
| `GET /approvals?status=pending`, `GET /approvals/{id}` | Pending approvals (add `limit` or `cursor` for keyset pages); one approval |
| `POST /approvals/{id}/approve`, `/reject` | Decide once; a second decision gets 409 `approval_already_decided` |
| `GET /health`, `GET /ready` | Liveness; readiness, which checks Postgres |
| `GET /ops/flags` | The api's `RELAY_PROFILE` and every feature flag with its value and source (`default` or `env`); behind the Bearer token, never on `/health` or `/ready` |
| `POST /workflows/validate`, `GET /catalog` | Production profile only (REQ-222): publish's checks on a definition in the body, with nothing stored (`{valid, errors, warnings}`); the node catalogs publish validates against |
| `GET /catalog/workflows` | Production profile only (REQ-621): published workflows a caller or agent can start, from their serving versions, with `usage` (when to use, input schema, examples), the trigger path, and whether a run can wait for approval, has side effects or calls a model; paged with `limit` and `cursor` |
| `GET /workflows/{id}/versions`, `GET /workflows/{id}/versions/{version}`, `GET /workflows/{id}/diff?from&to`, `POST /workflows/{id}/versions/{version}/rollback` | Production profile only (REQ-221): version history newest first, one version (secret redacted), a structural diff between two versions or the draft, and rollback, which publishes an old version as the next one |
| `GET /workflows/{id}/schedule`, `POST /workflows/{id}/schedule/pause`, `POST /workflows/{id}/schedule/resume` | Production profile only (REQ-233): a schedule trigger's cron, zone, policies, next and last fire; pause stops it, resume starts it again from now |
| `POST /runs/{id}/rerun` | Production profile only (REQ-230): body `{"confirm": true, "input"?: {...}, "version"?: "original" \| "current"}`; 202 with the new `run_id`, `rerun_of` and `workflow_version`. Only a finished run; the original never reopens |
| `POST /bulk-actions/cancel`, `POST /bulk-actions/rerun`, `GET /bulk-actions/{id}`, `POST /bulk-actions/{id}/stop` | Production profile only (REQ-232): body `{"confirm": true, "filter": {...}, "expected_count"?: n}` (re-run also `"version"`), the filter taking the `GET /runs` names; 202 with `bulk_action_id` and `total`. The matched runs are frozen and worked in the background, one per transaction at a capped rate; `GET` shows progress, `stop` skips the rest |
| `GET /audit-events`, `GET /audit-events/verify`, `GET /audit-events/export` | Production profile only, owners and admins, never an API key (REQ-215b): the audit trail newest first with a cursor and filters (`from`, `to`, `actorType`, `actorId`, `area`, `action`, `targetType`, `targetId`, `channel`, `outcome`), each event marked `sealed` once hashed; a chain check over a time range that names the first broken seal; the filtered events as JSON Lines or CSV (at most 50,000), an export that is itself audited |
| `GET /settings/retention`, `PUT /settings/retention` | Production profile only, owners and admins, never an API key (REQ-267): `{"run_retention_days": 1..3650 \| null}`, null (the default) keeping every run. The api deletes finished runs older than that, with their steps and approvals, in batches as the purge role; audit events are kept |
| `POST /runs/{id}/erase`, `POST /data/erasure` | Production profile only, owners and admins, never an API key (REQ-267): erase one finished run now (`{"confirm": true}`), or the finished runs whose stored data mentions a person (`{"subject": "lena@example.com", "confirm": true}`, one batch per call, repeat while `more`). Deleted as the purge role; the subject is never stored |

The routes from the provided [API_CONTRACT.md](https://github.com/geopjinfo/relay-capstone/blob/main/pack/docs/API_CONTRACT.md) keep its paths and shapes, unversioned at the root.

- Auth: `Authorization: Bearer <RELAY_DEMO_TOKEN>` on every route except `/hooks`, `/health`, `/ready`, `/docs` and the console's static files.
- Errors: always `{"error": {"code", "message"}}`. The codes are listed in `/docs`.
- Every response carries `x-request-id`; send your own to correlate logs.
- Metrics (`/metrics`) listen on an internal port in each container, never on 8080.

```bash
curl -s -X POST localhost:8080/workflows/wf_slow_fulfillment/trigger \
  -H "Authorization: Bearer $RELAY_DEMO_TOKEN" -H "Content-Type: application/json" \
  -d '{"input": {"order_id": "ord_2003", "customer_email": "lena@example.com"}}'
# {"run_id":"run_…","status":"queued"}
```
