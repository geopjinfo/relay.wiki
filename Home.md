Relay is a durable workflow engine with AI decision nodes. You define a workflow as typed nodes, start it from a webhook or the API, and a worker runs it step by step. Every step is saved, so a killed worker resumes without repeating side effects. AI steps must return schema-valid JSON, and sensitive actions wait for a human approval that the engine enforces.

It's a pnpm TypeScript monorepo: `apps/api` (Fastify), `apps/worker`, `apps/console` (React), `packages/engine`, `packages/db`, `packages/contract` and `packages/clients`, on Postgres 16. The provided pack (contract, seeds, mock world, mock LLM, smoke test) is in [pack/](https://github.com/geopjinfo/relay-capstone/tree/main/pack/), unedited.

## Wiki pages

| Page | What's in it |
|---|---|
| [Setup](Setup) | Install, run, the checks and the seeded demo workflows |
| [API](API) | Routes, auth and a first request |
| [Architecture](Architecture) | Context, containers, deployment and a map of the design document |
| [Design decisions](Design-decisions) | The decisions that shape the engine |
| [Run state machine and recovery](Run-state-machine-and-recovery) | Run states, and the exactly-once recovery approach |
| [Verification and limitations](Verification-and-limitations) | What's been proved, and what Relay doesn't do yet |
| [Runbook](Runbook) | What to check and do when something misbehaves |
| [Demo](Demo) | The scripted demo, scene by scene |
| [Glossary](Glossary) | Terms used across the docs |

Work in progress is tracked on the [Relay project board](https://github.com/users/geopjinfo/projects/4).

## Docs in the repo

The wiki is a reading copy. The repo docs are the source of truth.

| Doc | For |
|---|---|
| [docs/architecture/SAD.md](https://github.com/geopjinfo/relay-capstone/blob/main/docs/architecture/SAD.md) | How it's built, with open decisions and risks |
| [docs/architecture/addons.md](https://github.com/geopjinfo/relay-capstone/blob/main/docs/architecture/addons.md) | The four add-ons |
| [specs/requirements.md](https://github.com/geopjinfo/relay-capstone/blob/main/specs/requirements.md) and [docs/traceability.md](https://github.com/geopjinfo/relay-capstone/blob/main/docs/traceability.md) | Requirements and which test proves each |
| [DECISIONS.md](https://github.com/geopjinfo/relay-capstone/blob/main/DECISIONS.md) | Why we chose what we chose |
| [docs/CODING_STANDARDS.md](https://github.com/geopjinfo/relay-capstone/blob/main/docs/CODING_STANDARDS.md) and [docs/PLAYBOOK.md](https://github.com/geopjinfo/relay-capstone/blob/main/docs/PLAYBOOK.md) | How code is written, and how we work |
| [docs/RUNBOOK.md](Runbook) | What to do when something goes wrong |
| [EXPERIMENTS.md](https://github.com/geopjinfo/relay-capstone/blob/main/EXPERIMENTS.md) and [CHANGELOG.md](https://github.com/geopjinfo/relay-capstone/blob/main/CHANGELOG.md) | Measurements, and what changed |
| [pack/](https://github.com/geopjinfo/relay-capstone/tree/main/pack/) | The provided contract, data and scripts, never edited |
