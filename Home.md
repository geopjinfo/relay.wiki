<p align="center">
  <img alt="Relay: durable AI workflows that survive kill -9" src="https://raw.githubusercontent.com/geopjinfo/relay/main/docs/assets/banner.svg" width="100%">
</p>

<p align="center">
  <a href="https://github.com/geopjinfo/relay/actions/workflows/ci.yml"><img alt="CI status" src="https://github.com/geopjinfo/relay/actions/workflows/ci.yml/badge.svg?event=pull_request"></a>
  <a href="https://github.com/geopjinfo/relay/blob/main/LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-7a4ecf?style=flat-square&labelColor=16171a"></a>
  <img alt="TypeScript 6.0 strict" src="https://img.shields.io/badge/TypeScript-6.0%20strict-3e4043?style=flat-square&labelColor=16171a&logo=typescript&logoColor=white">
  <img alt="Node.js 26.15" src="https://img.shields.io/badge/Node.js-26.15-3e4043?style=flat-square&labelColor=16171a&logo=nodedotjs&logoColor=white">
  <img alt="pnpm 9.15" src="https://img.shields.io/badge/pnpm-9.15-3e4043?style=flat-square&labelColor=16171a&logo=pnpm&logoColor=white">
  <img alt="PostgreSQL 16" src="https://img.shields.io/badge/PostgreSQL-16-3e4043?style=flat-square&labelColor=16171a&logo=postgresql&logoColor=white">
  <img alt="Fastify 5" src="https://img.shields.io/badge/Fastify-5-3e4043?style=flat-square&labelColor=16171a&logo=fastify&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-3e4043?style=flat-square&labelColor=16171a&logo=react&logoColor=white">
  <img alt="Vitest 5" src="https://img.shields.io/badge/Vitest-5-3e4043?style=flat-square&labelColor=16171a&logo=vitest&logoColor=white">
  <a href="API"><img alt="OpenAPI 3.1" src="https://img.shields.io/badge/OpenAPI-3.1-3e4043?style=flat-square&labelColor=16171a&logo=openapiinitiative&logoColor=white"></a>
  <a href="Setup"><img alt="Docker Compose with offline mocks" src="https://img.shields.io/badge/Docker%20Compose-offline%20mocks-3e4043?style=flat-square&labelColor=16171a&logo=docker&logoColor=white"></a>
</p>

<p align="center">
  <a href="Home#quickstart"><b>Quickstart</b></a> ·
  <a href="Home#features"><b>Features</b></a> ·
  <a href="Home#for-reviewers"><b>For reviewers</b></a> ·
  <a href="API"><b>API</b></a> ·
  <a href="Architecture"><b>Architecture</b></a> ·
  <a href="Run-state-machine-and-recovery#exactly-once-recovery-approach"><b>Recovery</b></a> ·
  <a href="Home#docs-in-the-repo"><b>Docs</b></a>
</p>


**Automate the work that can't go wrong twice.**

<!-- claim: readme-intro -->
Relay runs AI workflows for refunds, payouts, deploys, onboarding and support. You build a workflow from typed steps, start it from a webhook, a schedule or a button, and Relay saves every step as it runs. If a server dies mid-run, another worker picks up where it stopped and sends the same step key, so a service that honours it acts once. People approve what matters, and the engine won't run a gated step without that approval. AI steps can only pick from the options you define, and their answers are checked before anything uses them. [Proof](https://github.com/geopjinfo/relay/blob/main/docs/proof.md#claim-readme-intro)

Relay is open source (Apache-2.0) and free to self-host. It needs Postgres and nothing else: no broker, no separate scheduler. See it at [relay.georgepj.me](https://relay.georgepj.me).

## Quickstart

With Docker running, from a fresh clone:

```bash
cp .env.example .env && sed -i "s|^RELAY_DEMO_TOKEN=.*|RELAY_DEMO_TOKEN=$(openssl rand -base64 32)|" .env
docker compose up -d --build --wait
grep RELAY_DEMO_TOKEN .env        # paste this token at http://localhost:8080/console/
```

That starts Postgres, the api, a worker and offline stand-ins for the outside services and the AI model, with four example workflows loaded. [Setup](Setup) has the full steps, the checks and every command.

## Features

- **Build without code.** A visual builder with a plain-language Simple view and a Developer view, or describe the workflow in English and edit the draft.
- **Test before it's live.** Run a workflow in the simulator on sample data and see every step's input and output before you publish.
- **Approvals where people are.** One inbox, a phone-sized approval card, Slack and Teams buttons, with policies, forms and expiry on each gate.
- **AI that stays in bounds.** Output is checked against your schema and enums, gets one repair try, then fails the step. Injection tests run against the support workflow, and the agent loop has a hard step budget.
- **Your keys, your spend.** An AI gateway with your own provider keys, budgets, routing and the cost of every run.
- **Recovers on its own.** Leased workers, step keys, check-before-send for services without keys, and a recovery preview before you re-run a failed run.
- **Connects to your stack.** Signed vendor webhooks (GitHub, Stripe, Zendesk, Intercom), OAuth2 and signed HTTP calls, OpenAPI import, and an MCP server.
- **Built for teams.** Organizations, workspaces, roles, SSO, an audit log you can verify and encrypted secrets.
- **See every step.** Run replay in the console, JSON logs, OpenTelemetry traces and Prometheus metrics.

The core engine runs fully offline with `docker compose up`. The production profile (`RELAY_PROFILE=production`) turns on the team, integration and AI platform features above. Settings → Features lists every flag with its default.

<!-- claim: readme-features -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/geopjinfo/relay/main/docs/assets/features-dark.svg">
  <img alt="Six capabilities: Postgres queue with leased workers, effectively-once side effects, approval gates in the database, schema-checked AI steps, loops with a step cap, and stored run traces" src="https://raw.githubusercontent.com/geopjinfo/relay/main/docs/assets/features-light.svg" width="100%">
</picture>

[Proof](https://github.com/geopjinfo/relay/blob/main/docs/proof.md#claim-readme-features)

## For reviewers

Every graded section is below, unchanged in substance: [Setup](Setup), [API documentation](API), [Architecture](Architecture), [Design decisions](Design-decisions), [Run state machine](Run-state-machine-and-recovery), [Exactly-once recovery approach](Run-state-machine-and-recovery#exactly-once-recovery-approach) and [Known limitations](Verification-and-limitations#known-limitations). The [verification report](Verification-report) has the smoke output and the duplication count after a live kill-and-resume, and [docs/DEMO.md](Demo) is the scripted demo the video follows. `pnpm gate:graded` reruns the whole graded gate in one command. The hosted demo console is at [relay.georgepj.me/console](https://relay.georgepj.me/console/); its sign-in is provided with the submission.

It's a pnpm TypeScript monorepo on Postgres 16. The graded core is `apps/api` (Fastify), `apps/worker`, `apps/console` (React), `packages/engine`, `packages/db`, `packages/contract` and `packages/clients`; the CLI, the SDK, the add-ons and the other packages sit beside it under `apps/` and `packages/`. The provided pack (contract, seeds, mock world, mock LLM, smoke test) is in [pack/](https://github.com/geopjinfo/relay/tree/main/pack/), unedited.

<!-- claim: readme-stats -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/geopjinfo/relay/main/docs/assets/stats-dark.svg">
  <img alt="0 duplicate effects after a live kill -9 drill, 28 of 28 pack smoke checks, 53 of 53 Must Have requirements with a test, 87 s from a fresh clone to a green smoke test" src="https://raw.githubusercontent.com/geopjinfo/relay/main/docs/assets/stats-light.svg" width="100%">
</picture>

The numbers come from the [verification report](Verification-report), recorded on core compose for the `v1.0-graded` tag. [Proof](https://github.com/geopjinfo/relay/blob/main/docs/proof.md#claim-readme-stats)

## How a run moves

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/geopjinfo/relay/main/docs/assets/flow-dark.svg">
  <img alt="Define typed nodes with POST /workflows, trigger with POST /hooks/{id}, a worker claims the job with FOR UPDATE SKIP LOCKED, and after kill -9 another worker reclaims it and the receiver replays the reused Idempotency-Key" src="https://raw.githubusercontent.com/geopjinfo/relay/main/docs/assets/flow-light.svg" width="100%">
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
| [docs/architecture/SAD.md](https://github.com/geopjinfo/relay/blob/main/docs/architecture/SAD.md) | How it's built, with open decisions and risks |
| [docs/architecture/addons.md](https://github.com/geopjinfo/relay/blob/main/docs/architecture/addons.md) | The add-ons: triage corpus, NL compiler, Prism-lite, MCP server and TrustDesk |
| [specs/requirements.md](https://github.com/geopjinfo/relay/blob/main/specs/requirements.md) and [docs/traceability.md](https://github.com/geopjinfo/relay/blob/main/docs/traceability.md) | Requirements and which test proves each |
| [DECISIONS.md](https://github.com/geopjinfo/relay/blob/main/DECISIONS.md) | Why we chose what we chose |
| [docs/CODING_STANDARDS.md](https://github.com/geopjinfo/relay/blob/main/docs/CODING_STANDARDS.md) and [docs/PLAYBOOK.md](https://github.com/geopjinfo/relay/blob/main/docs/PLAYBOOK.md) | How code is written, and how we work |
| [docs/RUNBOOK.md](Runbook) | What to do when something goes wrong |
| [docs/CAPACITY.md](Throughput-and-capacity) | Throughput, daily capacity and how to size workers |
| [EXPERIMENTS.md](https://github.com/geopjinfo/relay/blob/main/EXPERIMENTS.md) and [CHANGELOG.md](https://github.com/geopjinfo/relay/blob/main/CHANGELOG.md) | Measurements, and what changed |
| [pack/](https://github.com/geopjinfo/relay/tree/main/pack/) | The provided contract, data and scripts, never edited |

## License

Apache License 2.0, see [LICENSE](https://github.com/geopjinfo/relay/blob/main/LICENSE) and [NOTICE](https://github.com/geopjinfo/relay/blob/main/NOTICE). `pack/` is third-party course material, copied unchanged, and isn't covered by it. Dependencies and their licences are in [THIRD_PARTY_NOTICES.md](https://github.com/geopjinfo/relay/blob/main/THIRD_PARTY_NOTICES.md), and [CONTRIBUTING.md](https://github.com/geopjinfo/relay/blob/main/CONTRIBUTING.md) covers how to contribute. `relay --version` prints the licence too.

<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/geopjinfo/relay/main/docs/assets/logo-dark.svg">
    <img alt="Relay" src="https://raw.githubusercontent.com/geopjinfo/relay/main/docs/assets/logo-light.svg" width="40">
  </picture>
  <br>
  <sub>Relay, by George Joseph</sub>
</p>
