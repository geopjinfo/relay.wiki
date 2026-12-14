<details>
<summary><b>What happens if a server crashes in the middle of a run?</b></summary>

The run picks up where it stopped. Each step is saved before and after it runs, and another worker takes the run over once the first one's lease runs out. A step that was mid-send goes again with the same step key, so a service that honours the key acted on it at most once. [Proof](https://relay.georgepj.me/proof.html#claim-faq-crash)

</details>

<details>
<summary><b>Can the AI go off script?</b></summary>

It can only choose from the options you set. Relay checks each answer against the step's schema; a bad answer gets one more try with the problems listed, and then the step fails rather than acting on it. Text that arrives in a webhook can't add an option or skip an approval step. [Proof](https://relay.georgepj.me/proof.html#claim-faq-ai)

</details>

<details>
<summary><b>Who sees my data?</b></summary>

When you self-host, you do. Relay runs on your own servers and keeps runs, approvals and traces in your own Postgres. It sends data only to the services your steps call and to the AI provider you configure. The hosted trial is a demo org on the project's server, run against stand-in services, so keep real data out of it. [Proof](https://relay.georgepj.me/proof.html#claim-faq-data)

</details>

<details>
<summary><b>How do you host it yourself?</b></summary>

Clone the repository, put a strong `RELAY_DEMO_TOKEN` in `.env` and run `docker compose up`. That starts Postgres, the api, the worker and the console with a mock AI provider, so nothing leaves your machine. [Setup](Setup) has each command. [Proof](https://relay.georgepj.me/proof.html#claim-faq-self-host)

</details>
