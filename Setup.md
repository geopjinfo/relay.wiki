You need Docker with Compose. For the checks and host runs, also Node 26.15.0 (`.node-version`), pnpm 9.15 (through Corepack 0.37.0, which Node 26 no longer bundles: `npm install --global --ignore-scripts corepack@0.37.0 && corepack enable`) and Python 3.

```bash
cp .env.example .env
# set a strong token: the api runs NODE_ENV=production in compose and refuses a weak one
sed -i "s|^RELAY_DEMO_TOKEN=.*|RELAY_DEMO_TOKEN=$(openssl rand -base64 32)|" .env
docker compose up -d --build --wait
set -a; . ./.env; set +a          # export RELAY_DEMO_TOKEN for the next command
pnpm verify:smoke                 # the pack's smoke test against the api on 8080
```

`docker compose up` starts Postgres, the mock world (9210), the mock LLM (9001), a one-shot `migrate` service that applies the migrations and inserts the four seeds, then the api on `127.0.0.1:8080` and the worker. Everything runs offline on the mocks. A fresh clone to a green smoke test (28 passed) took 87 s on a 4 vCPU Linux machine with the base images already pulled ([verification report](https://github.com/geopjinfo/relay/blob/main/docs/verification-report.md#run-details)).

Then open the console at `http://localhost:8080/console/` and paste the token. The page itself needs no auth; every data call it makes does.

| Task | Command |
|---|---|
| Install for host runs | `pnpm install --frozen-lockfile` |
| Test (unit, integration, e2e; integration and e2e start Postgres with Docker) | `pnpm test`, or `pnpm test:unit`, `test:int`, `test:e2e` |
| Lint, typecheck, build | `pnpm lint`, `pnpm typecheck`, `pnpm build` |
| The whole CI gate locally | `pnpm ci:local` (needs Docker: it ends with the gate) |
| Smoke test, duplication check | `pnpm verify:smoke`, `pnpm verify:dup` (reset the mock world with `POST /admin/reset` before a drill, as `verify:stack` does) |
| Build, start and verify the stack in one go | `pnpm verify:stack` (`--down` cleans up after) |
| Kill-and-resume drill | `curl -X POST localhost:9210/admin/reset` first (the duplication check groups by action and payload, so smoke-test effects would read as duplicates), trigger `wf_slow_fulfillment`, `docker kill --signal=KILL relay-worker-1`, `docker compose up -d worker`, `pnpm verify:dup` ([procedure](https://github.com/geopjinfo/relay/blob/main/docs/PLAYBOOK.md#kill--9-drill-req-008-req-009-req-026)) |
| Mock world and mock LLM without compose | `pnpm mock:world`, `pnpm mock:llm` |
| Migrate and seed a host database | `pnpm db:migrate`, `pnpm db:seed` |
| Back up and restore the compose database | `pnpm db:backup`, `pnpm db:restore <file> --yes` (RUNBOOK, Backup and restore) |
| Point-in-time recovery and restore drills | `pnpm db:pitr base\|wal\|restore\|drill` (RUNBOOK, Point-in-time recovery) |

Behind a TLS-intercepting proxy, the image build's `pnpm install` needs the proxy's CA: build each image with `docker build --secret id=extra_ca,src=<ca.pem> -f apps/<api|worker>/Dockerfile -t relay-<api|worker>:local .`, then `docker compose up -d --wait`.

Config comes from env, validated at startup: a bad value stops the process and names the variable. The schema is [SAD.md section 13](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md#13-configuration-and-deployment); [.env.example](https://github.com/geopjinfo/relay/blob/main/.env.example) lists every variable for host runs, and compose sets the container URLs itself. Ports, stack and owners are in [PROJECT_PROFILE.md](https://github.com/geopjinfo/relay/blob/main/PROJECT_PROFILE.md). The scripted demo is [docs/DEMO.md](https://github.com/geopjinfo/relay/blob/main/docs/DEMO.md), and what to do when something breaks is [docs/RUNBOOK.md](Runbook).


## Console
The console is served by the api at `/console/`. It lists workflows and runs, shows each run's step trace with every send attempt, and lets an approver decide pending approvals.

In the signed-in console, open **Settings** for workspace roles, API keys, secrets, webhooks and schedules. Owners and admins manage these settings in production. **System health**, the settings landing, shows the version, migrations, workers, queue depth and last backup over the health checks in production, then the workspace name and ID. Production owners and admins can use **Limits** to see quota values and their sources, edit database-backed quotas, and create overrides for defaults. **Sign-in and security** uses the same editor for session idle timeout, maximum lifetime, and Relay TOTP enrolment for admins and owners. The API reports inherited values as organization settings. Environment overrides show the variable to change. The profile and rate limit window are read-only, and **System** shows the boot profile and the API's feature flags. In production, open **Features** under Data and control to see the full flag registry, each boot environment variable, the profile default and availability, and the current values and sources the API reports. When run retention is enabled, **Data and retention** lets production owners and admins set how long finished runs are kept and erase runs by ID or subject.

The screenshots below come from the console running the seeds against the mock world, signed in as an admin. The shots test records them (`RELAY_RECORD_DOC_SHOTS=1`), so they follow the console.

| A run parked on its approval gate | Deciding the approval |
|---|---|
| [![Run page for wf_support_triage waiting at refund_gate](https://raw.githubusercontent.com/geopjinfo/relay/main/docs/images/console-run-waiting.png)](https://github.com/geopjinfo/relay/blob/main/docs/images/console-run-waiting.png) | [![Approvals inbox open on the oldest waiting approval](https://raw.githubusercontent.com/geopjinfo/relay/main/docs/images/console-approvals.png)](https://github.com/geopjinfo/relay/blob/main/docs/images/console-approvals.png) |
| **A step that ran out of retries** | **Runs and the builder** |
| [![Run page for wf_runaway failed after six attempts of check_order on one step key](https://raw.githubusercontent.com/geopjinfo/relay/main/docs/images/console-run-failed.png)](https://github.com/geopjinfo/relay/blob/main/docs/images/console-run-failed.png) | [![Runs list](https://raw.githubusercontent.com/geopjinfo/relay/main/docs/images/console-runs.png)](https://github.com/geopjinfo/relay/blob/main/docs/images/console-runs.png) [![Builder open on wf_support_triage](https://raw.githubusercontent.com/geopjinfo/relay/main/docs/images/console-builder.png)](https://github.com/geopjinfo/relay/blob/main/docs/images/console-builder.png) |

The failed run shows the recovery model at work: `wf_runaway` polls an order service that isn't there, so `check_order` tries six times, every try with the same step key, and then fails the run. A service that honours the key acts on it at most once, however many tries reach it.


## Demo workflows
The four seeds from the pack load on first start, published, with their ids unchanged. Reproduce each one against the mock world with [docs/DEMO.md](https://github.com/geopjinfo/relay/blob/main/docs/DEMO.md), which has the commands and the output from a dry run.

| Workflow | Trigger | Shows |
|---|---|---|
| `wf_support_triage` | webhook | AI classification, branching, the refund approval gate and injection payloads (needs a real model for the happy path) |
| `wf_expense_approval` | webhook | A condition that sends large expenses to a human approval |
| `wf_slow_fulfillment` | manual | Three side effects around a 20 s delay: the kill-and-resume drill |
| `wf_runaway` | manual | A loop that the step cap (12) stops with `max_steps_exceeded` |
