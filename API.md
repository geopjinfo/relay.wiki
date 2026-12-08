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

The same package builds definitions in TypeScript (REQ-503). Nodes are keyed by id and edges by the same ids, so an edge to a missing node, or a `condition` without both branches, fails to compile. `ref()` writes a template path. Publish validation stays on the server:

```ts
import { approval, checkDefinition, condition, defineWorkflow, notify, ref, webhook } from '@relay/sdk';

const amount = ref('trigger.body.amount_usd');
const expenses = defineWorkflow({
  id: 'wf_expenses', name: 'Expenses', entry: 'is_large', limits: { max_steps: 20 },
  trigger: webhook({ secret: process.env.EXPENSES_HOOK_SECRET ?? '' }),
  nodes: {
    is_large: condition({ left: amount, op: 'greater_than', right: '100' }),
    finance_gate: approval({ message: `Expense of $${amount}` }),
    notice: notify({ channel: 'email', to: ref('trigger.body.employee_email'), message: `Approved: $${amount}` }),
  },
  edges: { is_large: { on_true: 'finance_gate', on_false: 'notice' }, finance_gate: 'notice' },
});
const { valid, errors } = await checkDefinition(relay, expenses);
```

`/workflows/validate` is served under the production profile only, and `checkDefinition` throws `RelayApiError` on any status other than 200, unlike the client's own calls. To use the SDK in a project outside this repo, `pnpm sdk:pack` writes a tarball to `dist/sdk` that any package manager installs; see [packages/sdk/README.md](https://github.com/geopjinfo/relay-capstone/blob/main/packages/sdk/README.md). [packages/sdk/examples/pack-seeds.ts](https://github.com/geopjinfo/relay-capstone/blob/main/packages/sdk/examples/pack-seeds.ts) writes the four pack seeds this way, and a test holds them equal to the JSON.

In production, owners and admins manage the roster under **Settings → Admin → Access → Members and roles**. Only owners can change ownership. Invitations bind a role to an email for 24 hours and return a token once. The recipient accepts through the API with a session from a verified OIDC sign-in. See [Workspace invitations in the runbook](Runbook#workspace-invitations).

With `RELAY_WORKSPACE_PROJECTS=true` in production, a signed-in session reads `GET /organization`, `GET /workspace` and `GET /projects`, and filters `GET /workflows?project_id=` with or without paging. Workspace owners and admins rename the workspace, create, rename and delete projects, and move a workflow with `PUT /workflows/{workflowId}/project`. Renaming the organization also needs an organization owner or admin. Every workspace has a default project that can't be deleted, and new workflows land in it. Projects nest like folders up to five levels deep (`parent_id` on create and `PATCH /projects/{id}`), and `include_subprojects=true` widens the workflow filter to a whole subtree. Admins can also cap a member below admin inside a project with a project grant (`PUT /projects/{id}/grants/{userId}`). In the console, **Settings → Admin → Projects** shows the tree for admins to create, rename, move and delete projects and to set caps per project, and the workflows list opens a project as a folder. Each write is audited. See [Projects in the runbook](Runbook#projects).

In production, a workspace owner or admin session can view quota values and their sources at `GET /settings/runtime` or `GET /settings/runtime/{key}`. Use `PUT /settings/runtime/{key}` with the observed version to update a quota. The API applies database changes without a restart and gives explicit env overrides precedence. The profile and rate limit window are read-only. Organization owners and admins set inherited values at `PUT /settings/org/{key}`; each setting says whether a workspace may override them, and every read names its source (`env`, `workspace`, `org` or `default`). `GET /settings/export` answers the workspace's own values as a settings document, and `POST /settings/import` diffs one (`apply: false`) or writes every change in one transaction with the observed versions (`apply: true`). `GET /settings/limits` lists every limit the api enforces (the three rate limits, their window, queue admission and the request body size) with its value, source, env variable and whether its flag has it on. See [Runtime quotas in the runbook](Runbook#rate-limits).

The `relay` CLI ([apps/cli](https://github.com/geopjinfo/relay-capstone/blob/main/apps/cli)) runs on the same client. It reads `RELAY_URL` and `RELAY_TOKEN`, or the login `relay login` saved:

```bash
echo "$RELAY_TOKEN" | pnpm relay login --url http://localhost:8080   # saved 0600, for that url only
pnpm relay validate my-workflow.json        # publish's checks, nothing stored
pnpm relay publish wf_order_fulfillment
pnpm relay trigger wf_order_fulfillment --input '{"order_id":"ord_1"}' --tail
pnpm relay tail run_01J...                  # follow a run until it ends
pnpm relay pull wf_order_fulfillment        # serving version to relay/workflows/<id>.json, saved test cases to relay/tests/<id>/
pnpm relay pull --all                       # every workflow, one file each
pnpm relay diff relay/workflows/wf_order_fulfillment.json --exit-code
pnpm relay test relay/workflows/wf_order_fulfillment.json --fixtures fixtures.json   # simulate, no server; an "expect" in the file makes it a test case
pnpm relay preview --base origin/main --out preview.md   # a PR's changed workflows: checks, diff, narration, test cases
pnpm relay deploy-changed                                # deploy workflows changed since Relay last deployed them
pnpm relay deploy relay/workflows/wf_order_fulfillment.json   # validate, update, publish, save changed test cases
pnpm relay run wf_order_fulfillment --input '{"order_id":"ord_1"}'
pnpm relay export --out bundle.json          # every serving workflow and the secret names they use, no values
pnpm relay import bundle.json --map-secrets STRIPE_KEY=PAY_TOKEN --dry-run   # then without --dry-run
pnpm relay discover wf_chat_intake          # when to use a workflow, its input and examples
pnpm relay settings export --out settings.yaml   # the workspace's own runtime settings
pnpm relay settings import settings.yaml --apply # show the diff, then write it in one transaction
```

Exit codes: 0 success, 1 refused or the run didn't succeed, 2 usage, 3 `tail` timed out, 4 `diff --exit-code` or `settings import --exit-code` found changes. Secrets stay `[Redacted]` in pulled files and diffs; a secret-only change needs `deploy --force`. To keep workflows in Git, commit `relay/relay.config.json` (`{"repository": "https://github.com/you/flows"}`) at the repository root: `deploy` of a committed file then sends its commit and links the workflow to the file, so the console shows it as managed in Git and refuses edits ([Workflows kept in Git](Runbook#workflows-kept-in-git)). On pull requests, the `relay-preview` Action comments with what each changed workflow now does, whether publish would accept it, and its simulated test cases, with no server and no secret ([Pull request previews](Runbook#pull-request-previews)). Versioning: the pack routes stay unprefixed and frozen, and v2 only adds routes and optional fields ([D-320](https://github.com/geopjinfo/relay-capstone/blob/main/DECISIONS.md)).

To use the CLI without the repo, build the single-file bundle and run it through `pnpm dlx`:

```bash
pnpm cli:bundle                              # apps/cli/dist/bundle: relay.mjs, package.json, licences
(cd apps/cli/dist/bundle && pnpm pack)       # relay-cli-<version>.tgz
pnpm dlx "file:$PWD/apps/cli/dist/bundle/relay-cli-0.0.0.tgz" test my-workflow.json   # dlx needs an absolute path
```

| Route | Does |
|---|---|
| `GET /workflows`, `POST /workflows` | List workflows; create a draft in the seed shape |
| `GET /workflows/{id}`, `PUT /workflows/{id}` | Read one (webhook secret shown as `[Redacted]`); replace its definition. A `PUT` on a published workflow moves it back to `draft` until it's published again; runs already started keep their snapshot (D-024). Under `production` with `RELAY_LIVE_EDIT`, the edit changes only the draft and the published version keeps serving (REQ-220) |
| `POST /workflows/{id}/publish` | Validate and publish; 422 with a distinct code per problem, including a template that names an unknown node or isn't a path. Warnings (a sensitive node with no approval before it, one approval reused by a second sensitive node, a limit that isn't enforced yet, or an AI node in a workflow with `max_ai_tokens: 0`) come back in `warnings` and don't block |
| `POST /workflows/{id}/trigger` | Manual trigger, body `{"input": {...}}`; 202 with `run_id`. Under the production profile an optional `Idempotency-Key` header makes a retry with the same body return the first run (`Idempotent-Replayed: true`) for 24 h; another body with that key is 422 (REQ-229). Under production, while `RELAY_MAX_READY_JOBS` (10,000) runs already wait for a worker, a new run is refused with 503 `queue_full` and `Retry-After` (REQ-261) |
| `POST /hooks/{workflowId}` | Webhook trigger, checked against `X-Relay-Secret`; 401 or 403 without the right one |
| `GET /runs`, `GET /runs/{runId}` | Run history, newest first with a cursor and filters (`status`, `trigger`, `errorCode`, `createdFrom`, `createdTo`, `idPrefix`; in production also `unacknowledged` and `retrying`, and each row's `retry`); one run with its snapshot and full step trace, or `?steps=summary` without step payloads |
| `GET /runs/{runId}/steps/{stepSeq}` | One step of a run in full |
| `GET /stats` | Overview numbers for runs created in a window (default the last 24 hours): counts by status and trigger, success rate, p50/p95 duration, AI tokens, approvals pending, hourly or daily series |
| `GET /stats/failures` | Dead-letter view with `RELAY_FAILURE_ROUTING` enabled in production (REQ-238). Groups failed runs by error code with counts, most recent failure time, workflow and run ids, and the number that got a handler run. Requires `runs:read` |
| `POST /runs/{runId}/cancel` | 200 if no worker holds the run, 202 if one does, 409 if it already ended |
| `GET /approvals?status=pending`, `GET /approvals/{id}` | Pending approvals (add `limit` or `cursor` for keyset pages); one approval |
| `POST /approvals/{id}/approve`, `/reject` | Decide once; a second decision gets 409 `approval_already_decided` |
| `GET /health`, `GET /ready` | Liveness; readiness, which checks Postgres |
| `GET /ops/flags` | The api's `RELAY_PROFILE` and every feature flag with its value and source (`default` or `env`); behind the Bearer token, never on `/health` or `/ready` |
| `POST /workflows/validate`, `GET /catalog` | Production profile only (REQ-222): publish's checks on a definition in the body, with nothing stored (`{valid, errors, warnings}`); the node catalogs publish validates against, plus a JSON Schema and plain labels per node and trigger for the builder (REQ-311) |
| `GET /catalog/workflows` | Production profile only (REQ-621): published workflows a caller or agent can start, from their serving versions, with `usage` (when to use, input schema, examples), the trigger path, and whether a run can wait for approval, has side effects or calls a model; paged with `limit` and `cursor` |
| `input_invalid` on triggers | Production profile (REQ-622): a manual trigger or hook whose workflow declares `usage.input_schema` answers 422 naming the first bad field as `trigger.body.<field>` and starts nothing |
| `GET /workflows/{id}/versions`, `GET /workflows/{id}/versions/{version}`, `GET /workflows/{id}/diff?from&to`, `POST /workflows/{id}/versions/{version}/rollback` | Production profile only (REQ-221): version history newest first, one version (secret redacted), a structural diff between two versions or the draft, and rollback, which publishes an old version as the next one |
| `GET /workflows/{id}/schedule`, `POST /workflows/{id}/schedule/pause`, `POST /workflows/{id}/schedule/resume` | Production profile only (REQ-233): a schedule trigger's cron, zone, policies, next and last fire; pause stops it, resume starts it again from now |
| `GET /workflows/{id}/builder`, `PUT /workflows/{id}/builder/ui` | Production profile only (REQ-313): the workflow and its builder layout in one read; a save replaces the layout and needs `If-Match: <revision>` from the last read or save (0 for the first), else 409 `revision_conflict`. Never changes the definition, a version or a run |
| `POST /workflows/{id}/builder/draft/compile` | Production profile, `NL_COMPILER_ENABLED` on (REQ-562): compiles a description into the builder draft at `If-Match: <revision>`; the workflow itself doesn't change until commit. A refusal writes nothing |
| `GET`, `POST /workflows/{id}/comments`, `POST /workflows/{id}/comments/{threadId}/resolve`, `…/reopen` | Production with `RELAY_STEP_COMMENTS` (REQ-331): review threads on a workflow's steps, one level of replies, resolve and reopen, and `@email` mentions of workspace members. Takes `workflows:read`; at most 1,000 comments per workflow |
| `GET`, `PUT`, `DELETE /workflows/{id}/builder/draft`, `POST /workflows/{id}/builder/draft/commit` | Production profile only (REQ-314): the builder's autosaved draft, saved with `If-Match: <revision>` (0 to start) and never written to the workflow until commit, which applies it as `PUT /workflows/{id}` would (409 `workflow_changed` if the workflow changed after the draft started) |
| `PUT`, `DELETE /workflows/{id}/builder/presence`, `PUT /workflows/{id}/builder/lock` | Production with `RELAY_BUILDER_PRESENCE` (REQ-330): an open builder tab's heartbeat listing who else has the workflow open, and a 30-second soft edit lock that a second editor can take over; saves never read it |
| `GET`, `PUT`, `DELETE /workflows/{id}/intake-hold` | Production with `RELAY_INTAKE_HOLD` (REQ-385): holds a workflow's intake, so its new and never-started runs wait unclaimed until the release returns them in order; past `RELAY_MAX_HELD_RUNS` a held workflow refuses retryable triggers with 503 `queue_full` |
| `GET`, `POST /workflows/{id}/samples`, `GET`, `PUT`, `DELETE /workflows/{id}/samples/{sampleId}`, `PUT`, `DELETE /workflows/{id}/pins/{nodeId}` | Production profile only (REQ-334): the builder's named trigger samples and per-step pinned outputs, kept 30 days after the last save, at most 50 per workflow. Reading one sample's data takes `runs:read`. Test data only; no run reads them |
| `POST /workflows/{id}/sample-captures`, `GET /workflows/{id}/sample-captures/{captureId}`, `POST /capture/{token}` | Production profile with `RELAY_SAMPLE_CAPTURE` (REQ-336): a single-use, ten-minute capture address whose one JSON request becomes a trigger sample. The token is shown once, kept only as a hash and never logged; the capture starts no run |
| `GET /workflows/{id}/test-cases`, `PUT`, `DELETE /workflows/{id}/test-cases/{name}`, `POST /workflows/{id}/test-cases/run` | Production profile only (REQ-337): saved test cases, each the same JSON as a `relay/tests/<workflowId>/<name>.json` file, at most 20 per workflow, saved by `revision` (0 creates only). Run simulates every case against the stored definition and reports passes and missed expectations; nothing is sent |
| `GET /templates`, `GET /templates/{id}`, `GET /templates/{id}/thumbnail`, `POST /templates/{id}/simulate`, `POST /templates/{id}/instantiate` | Production profile with `RELAY_TEMPLATES` on (REQ-341): the checked-in templates, filtered by `q`, `trigger` or `uses`; one with its definition (secrets as placeholders) and SVG thumbnail; a named sample simulated as JSON Lines; and a draft made through the normal create path (`workflows:write`), moving to `_2`, `_3` on a taken id. A generated webhook secret is returned once. Reads and simulate need `workflows:read` |
| `POST /sandbox/simulate` | Every profile (REQ-333): runs a definition on the engine's own code with fakes (recorded sends, a model that answers from `output_schema`, a virtual clock, scripted approvals) and answers JSON Lines, one event per step and an `end` line. Stores nothing and calls nothing; at most 4 at once per api process (429) |
| `GET /runs/{id}/version` | Production profile only (REQ-374): `runs:read`; the version the run executes and the one its workflow serves now, either null when there is none |
| `GET /runs/{id}/steps/{seq}/retries` | Production profile only (REQ-386): `runs:read`; the retry policy the step ran under and, per attempt, whether it was retried, its wait range and why the last one stopped |
| `GET /runs/{id}/rerun/preview` | Production profile only (REQ-368): requires `runs:trigger` on the source run’s workflow. Returns the finished run’s side-effect lists, approval gates and possible repeat count without queuing work |
| `POST /runs/{id}/acknowledge` | Production profile only (REQ-372): the operator grant cancel takes; marks a finished run as seen with one `acknowledged` audit row and answers `{run_id, acknowledged_at}`, the first time on every call. The run never changes. `GET /runs?unacknowledged=true` leaves acknowledged runs out |
| `POST /runs/{id}/rerun` | Production profile only (REQ-230): body `{"confirm": true, "input"?: {...}, "version"?: "original" \| "current"}`; 202 with the new `run_id`, `rerun_of` and `workflow_version`. Only a finished run; the original never reopens |
| `POST /bulk-actions/cancel`, `POST /bulk-actions/rerun`, `GET /bulk-actions/{id}`, `POST /bulk-actions/{id}/stop` | Production profile only (REQ-232): body `{"confirm": true, "filter": {...}, "expected_count"?: n}` (re-run also `"version"`), the filter taking the `GET /runs` names; 202 with `bulk_action_id` and `total`. The matched runs are frozen and worked in the background, one per transaction at a capped rate; `GET` shows progress, `stop` skips the rest |
| `GET /audit-events`, `GET /audit-events/verify`, `GET /audit-events/export` | Production profile only, owners and admins, never an API key (REQ-215b): the audit trail newest first with a cursor and filters (`from`, `to`, `actorType`, `actorId`, `area`, `action`, `targetType`, `targetId`, `channel`, `outcome`), each event marked `sealed` once hashed; a chain check over a time range that names the first broken seal; the filtered events as JSON Lines or CSV (at most 50,000), an export that is itself audited |
| `GET /approvals/decisions`, `GET /approvals/decisions/export` | Production profile only, `approvals:read` (REQ-371): decided approvals newest first, filtered by `decider`, `workflowId`, `outcome`, `from` and `to`, with a cursor; the export is the same as CSV (at most 10,000 rows, formula cells escaped) and is audited. |
| `GET /runs/{id}/approval-receipts` | Production with `RELAY_APPROVAL_RECEIPTS`, `runs:read` (REQ-383): the run's decisions as a hash chain with a consistency check. Approve and reject then refuse a `Relay-Context-SHA256` header that isn't the approval's `context_sha256` (409). |
| `GET /ai/requests` | Production profile with `RELAY_AI_GATEWAY` on, every workspace role, never an API key (REQ-419): the AI gateway's calls newest first with a cursor and filters (`from`, `to`, `route`, `connection`, `model`, `status`, `fallback`, `trace_id`, `run_id`, `step_seq`). Usage, cost and the step link per call, never prompt or answer text |
| `GET /settings/retention`, `PUT /settings/retention` | Production profile only, owners and admins, never an API key (REQ-267): `{"run_retention_days": 1..3650 \| null}`, null (the default) keeping every run. The api deletes finished runs older than that, with their steps and approvals, in batches as the purge role; audit events are kept |
| `POST /runs/{id}/erase`, `POST /data/erasure` | Production profile only, owners and admins, never an API key (REQ-267): erase one finished run now (`{"confirm": true}`), or the finished runs whose stored data mentions a person (`{"subject": "lena@example.com", "confirm": true}`, one batch per call, repeat while `more`). Deleted as the purge role; the subject is never stored |

The routes from the provided [API_CONTRACT.md](https://github.com/geopjinfo/relay-capstone/blob/main/pack/docs/API_CONTRACT.md) keep its paths and shapes, unversioned at the root.

With `RELAY_WEBHOOKS=true` in production, owners and admins can subscribe an endpoint to run events from Settings → Admin → Outbound webhooks or through `/webhooks`. The Standard Webhooks sender retries delivery with the same `webhook-id` so receivers can deduplicate. See [Outbound webhooks](Runbook#outbound-webhooks).

With `RELAY_FAILURE_ROUTING=true` in production, set `"on_failure": {"workflow_id": "wf_handler"}` on a workflow and publish it. The named workflow uses `"trigger": {"type": "on_failure"}`. Failed runs send their details to the handler once. See [Failure routing](Runbook#failure-routing).

With `RELAY_AI_INPUT_GUARD=true` in production, set `"guards": {"ai_input": "record"}` or `"block"` on a workflow. Its `ai` steps then check the text their templates pull in against fixed injection rules. `block` fails a flagged step as `ai_input_flagged` before the model is called. The run trace shows the verdict as the step's `guard`.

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
