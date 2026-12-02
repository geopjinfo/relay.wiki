<p align="center">
  <img alt="Relay: durable AI workflows that survive kill -9" src="https://raw.githubusercontent.com/geopjinfo/relay-capstone/main/docs/assets/banner.svg" width="100%">
</p>

<p align="center">
  <a href="https://github.com/geopjinfo/relay-capstone/actions/workflows/ci.yml"><img alt="CI status" src="https://github.com/geopjinfo/relay-capstone/actions/workflows/ci.yml/badge.svg?event=pull_request"></a>
  <a href="https://github.com/geopjinfo/relay-capstone/blob/main/LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-7a4ecf?style=flat-square&labelColor=16171a"></a>
  <img alt="TypeScript 6.0 strict" src="https://img.shields.io/badge/TypeScript-6.0%20strict-3e4043?style=flat-square&labelColor=16171a&logo=typescript&logoColor=white">
  <img alt="Node.js 22.23" src="https://img.shields.io/badge/Node.js-22.23-3e4043?style=flat-square&labelColor=16171a&logo=nodedotjs&logoColor=white">
  <img alt="pnpm 9.15" src="https://img.shields.io/badge/pnpm-9.15-3e4043?style=flat-square&labelColor=16171a&logo=pnpm&logoColor=white">
  <img alt="PostgreSQL 16" src="https://img.shields.io/badge/PostgreSQL-16-3e4043?style=flat-square&labelColor=16171a&logo=postgresql&logoColor=white">
  <img alt="Fastify 5" src="https://img.shields.io/badge/Fastify-5-3e4043?style=flat-square&labelColor=16171a&logo=fastify&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-3e4043?style=flat-square&labelColor=16171a&logo=react&logoColor=white">
  <img alt="Vitest 5" src="https://img.shields.io/badge/Vitest-5-3e4043?style=flat-square&labelColor=16171a&logo=vitest&logoColor=white">
  <a href="API"><img alt="OpenAPI 3.1" src="https://img.shields.io/badge/OpenAPI-3.1-3e4043?style=flat-square&labelColor=16171a&logo=openapiinitiative&logoColor=white"></a>
  <a href="Setup"><img alt="Docker Compose with offline mocks" src="https://img.shields.io/badge/Docker%20Compose-offline%20mocks-3e4043?style=flat-square&labelColor=16171a&logo=docker&logoColor=white"></a>
</p>

<p align="center">
  <a href="Setup"><b>Quickstart</b></a> ·
  <a href="API"><b>API</b></a> ·
  <a href="Architecture"><b>Architecture</b></a> ·
  <a href="Run-state-machine-and-recovery"><b>State machine</b></a> ·
  <a href="Run-state-machine-and-recovery#exactly-once-recovery-approach"><b>Recovery</b></a> ·
  <a href="Verification-and-limitations#known-limitations"><b>Limitations</b></a> ·
  <a href="Home#docs-in-the-repo"><b>Docs</b></a>
</p>


Relay is a durable workflow engine with AI decision nodes. You define a workflow as typed nodes, start it from a webhook or the API, and a worker runs it step by step. Every step is saved, so a killed worker resumes without repeating side effects. AI steps must return schema-valid JSON, and sensitive actions wait for a human approval that the engine enforces.

It's a pnpm TypeScript monorepo: `apps/api` (Fastify), `apps/worker`, `apps/console` (React), `packages/engine`, `packages/db`, `packages/contract` and `packages/clients`, on Postgres 16. The provided pack (contract, seeds, mock world, mock LLM, smoke test) is in [pack/](https://github.com/geopjinfo/relay-capstone/tree/main/pack/), unedited.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/geopjinfo/relay-capstone/main/docs/assets/stats-dark.svg">
  <img alt="0 duplicate effects after a live kill -9 drill, 28 of 28 pack smoke checks, 53 of 53 Must Have requirements with a test, 87 s from a fresh clone to a green smoke test" src="https://raw.githubusercontent.com/geopjinfo/relay-capstone/main/docs/assets/stats-light.svg" width="100%">
</picture>

The numbers come from the [verification report](Verification-report), recorded on core compose for the `v1.0-graded` tag.

## What it does

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/geopjinfo/relay-capstone/main/docs/assets/features-dark.svg">
  <img alt="Six capabilities: Postgres queue with leased workers, effectively-once side effects, approval gates in the database, schema-checked AI steps, loops with a step cap, and stored run traces" src="https://raw.githubusercontent.com/geopjinfo/relay-capstone/main/docs/assets/features-light.svg" width="100%">
</picture>

## How a run moves

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/geopjinfo/relay-capstone/main/docs/assets/flow-dark.svg">
  <img alt="Define typed nodes with POST /workflows, trigger with POST /hooks/{id}, a worker claims the job with FOR UPDATE SKIP LOCKED, and after kill -9 another worker reclaims it and the receiver replays the reused Idempotency-Key" src="https://raw.githubusercontent.com/geopjinfo/relay-capstone/main/docs/assets/flow-light.svg" width="100%">
</picture>

Each step has a detailed section below: [API documentation](API) for the routes, [Architecture](Architecture) for the processes, [Run state machine](Run-state-machine-and-recovery) for the statuses and [Exactly-once recovery approach](Run-state-machine-and-recovery#exactly-once-recovery-approach) for the crash window.

## Wiki pages

| Page | What's in it |
|---|---|
| [Setup](Setup) | Install, run, the checks, the console and the seeded demo workflows |
| [API](API) | Routes, auth and a first request |
| [Architecture](Architecture) | Context, containers, deployment and a map of the design document |
| [Design decisions](Design-decisions) | The decisions that shape the engine |
| [Run state machine and recovery](Run-state-machine-and-recovery) | Run states, and the exactly-once recovery approach |
| [Verification and limitations](Verification-and-limitations) | What's been proved, and what Relay doesn't do yet |
| [Glossary](Glossary) | Terms used across the docs |
| [Runbook](Runbook) | What to check and do when something misbehaves |
| [Demo](Demo) | The scripted demo, scene by scene |
| [Verification report](Verification-report) | Every check and drill with its numbers |
| [Throughput and capacity](Throughput-and-capacity) | What one deployment sustains, daily capacity and how to size workers |

## Docs in the repo

The wiki is a reading copy, rebuilt from main at each gate exit. The repo docs are the source of truth.

| Doc | For |
|---|---|
| [docs/architecture/SAD.md](https://github.com/geopjinfo/relay-capstone/blob/main/docs/architecture/SAD.md) | How it's built, with open decisions and risks |
| [docs/architecture/addons.md](https://github.com/geopjinfo/relay-capstone/blob/main/docs/architecture/addons.md) | The four add-ons |
| [specs/requirements.md](https://github.com/geopjinfo/relay-capstone/blob/main/specs/requirements.md) and [docs/traceability.md](https://github.com/geopjinfo/relay-capstone/blob/main/docs/traceability.md) | Requirements and which test proves each |
| [DECISIONS.md](https://github.com/geopjinfo/relay-capstone/blob/main/DECISIONS.md) | Why we chose what we chose |
| [docs/CODING_STANDARDS.md](https://github.com/geopjinfo/relay-capstone/blob/main/docs/CODING_STANDARDS.md) and [docs/PLAYBOOK.md](https://github.com/geopjinfo/relay-capstone/blob/main/docs/PLAYBOOK.md) | How code is written, and how we work |
| [docs/RUNBOOK.md](Runbook) | What to do when something goes wrong |
| [docs/CAPACITY.md](Throughput-and-capacity) | Throughput, daily capacity and how to size workers |
| [EXPERIMENTS.md](https://github.com/geopjinfo/relay-capstone/blob/main/EXPERIMENTS.md) and [CHANGELOG.md](https://github.com/geopjinfo/relay-capstone/blob/main/CHANGELOG.md) | Measurements, and what changed |
| [pack/](https://github.com/geopjinfo/relay-capstone/tree/main/pack/) | The provided contract, data and scripts, never edited |

## License

Apache License 2.0, see [LICENSE](https://github.com/geopjinfo/relay-capstone/blob/main/LICENSE) and [NOTICE](https://github.com/geopjinfo/relay-capstone/blob/main/NOTICE). `pack/` is third-party course material, copied unchanged, and isn't covered by it. Dependencies and their licences are in [THIRD_PARTY_NOTICES.md](https://github.com/geopjinfo/relay-capstone/blob/main/THIRD_PARTY_NOTICES.md), and [CONTRIBUTING.md](https://github.com/geopjinfo/relay-capstone/blob/main/CONTRIBUTING.md) covers sign-off (DCO). `relay --version` prints the licence too.

<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/geopjinfo/relay-capstone/main/docs/assets/logo-dark.svg">
    <img alt="Relay" src="https://raw.githubusercontent.com/geopjinfo/relay-capstone/main/docs/assets/logo-light.svg" width="40">
  </picture>
  <br>
  <sub>Relay, by George Joseph</sub>
</p>
