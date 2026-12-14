Start from the work your team already does.

- **Finance.** Money moves only after the checks you set, and each payout or refund carries its key. Templates: Refund with AI risk check, Stripe dispute review, Invoice approval with AI extraction.
- **Support.** Tickets get read and sorted, the AI answers inside its limits, and a person takes anything risky. Templates: Support triage with injection defence, AI support agent with guardrails, Wait for the customer's photo.
- **IT and platform.** New hires, deploys and incidents follow one path, with an approval where it counts. Templates: Onboarding with sub-workflows, Deploy approval gate, Incident to rollback.

All 26 templates: [relay.georgepj.me/templates.html](https://relay.georgepj.me/templates.html)


## Built for both sides
The people who run the work and the people who build it, on the same workflows and runs.

**For ops teams** (Simple view)

- The Simple view shows plain words, like "Waiting for approval" and "Retrying in 30 s", with ids and JSON tucked under Technical details.
- Approve or reject from one inbox, and every decision is recorded with who made it.
- When a run fails, the page says what happened, what is safe and what to do next.

[Proof](https://relay.georgepj.me/proof.html#claim-audience-ops)

**For developers** (Developer view)

- A REST API with an OpenAPI document, and a typed TypeScript client for the production profile.
- A CLI to validate, publish and trigger workflows and tail their runs.
- Webhook triggers with a shared secret, or, under the production profile, signed with HMAC-SHA256 to the Standard Webhooks format.
- OpenTelemetry traces and Prometheus metrics for every run and step.
- Postgres is the only thing it needs: the queue, the locks and every run live there.

[Proof](https://relay.georgepj.me/proof.html#claim-audience-dev)
