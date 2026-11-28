Interactive docs: Swagger UI at [`/docs`](http://localhost:8080/docs) and the OpenAPI JSON at `/docs/json`, generated from the route schemas and served without auth. The committed snapshot is [apps/api/openapi.json](https://github.com/geopjinfo/relay-capstone/blob/main/apps/api/openapi.json); a test fails when the routes drift from it, and `pnpm openapi:update` rewrites it.

| Route | Does |
|---|---|
| `GET /workflows`, `POST /workflows` | List workflows; create a draft in the seed shape |
| `GET /workflows/{id}`, `PUT /workflows/{id}` | Read one (webhook secret shown as `[Redacted]`); replace its definition (D-024) |
| `POST /workflows/{id}/publish` | Validate and publish; 422 with a distinct message per problem |
| `POST /workflows/{id}/trigger` | Manual trigger, body `{"input": {...}}`; 202 with `run_id` |
| `POST /hooks/{workflowId}` | Webhook trigger, checked against `X-Relay-Secret`; 401 or 403 without the right one |
| `GET /runs`, `GET /runs/{runId}` | Run history, newest first with a cursor; one run with its snapshot and full step trace |
| `POST /runs/{runId}/cancel` | 200 if no worker holds the run, 202 if one does, 409 if it already ended |
| `GET /approvals?status=pending` | Pending approvals |
| `POST /approvals/{id}/approve`, `/reject` | Decide once; a second decision gets 409 `approval_already_decided` |
| `GET /health`, `GET /ready` | Liveness; readiness, which checks Postgres |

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
