<div align="center">

<img src="assets/banner.svg" width="100%" alt="Yuvaraj Murkunde. Backend engineer: payments, ledgers and reliable webhooks.">

**Final-year B.E. Information Science · KLS Gogte Institute of Technology, Belagavi · Class of 2027**

Open to paid 2027 backend / SDE internships and fresher roles.

[Email](mailto:yuvarajbmbm@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yuvaraj-murkunde-46a828378) · [LeetCode](https://leetcode.com/u/Yuvaraj1718/)

</div>

## What I build

I build the backend parts of payment systems: ledgers that always balance, webhook delivery that retries safely, and tests that try to break both.

| Correct money | Reliable delivery | Safe by default |
|---|---|---|
| Amounts stored as integer paise, never floats. Database rules reject unbalanced ledger entries. | Transactional outbox, retries with backoff, and dead-letter replay, so events are not lost. | Signed requests (HMAC), blocked unsafe target addresses, code scanning and pinned CI actions in every repo. |

## Start here: Rayspay

**A test-mode payment simulator (fake money) that runs end to end with three commands.** It connects my own ledger and webhook gateway through a Java payments service, a bank simulator that can fail on purpose, and a live dashboard.

<a href="https://github.com/Yuvaraj-ui132/RaysPay"><img src="https://raw.githubusercontent.com/Yuvaraj-ui132/RaysPay/main/docs/img/dashboard-overview.png" width="760" alt="Rayspay live dashboard showing payments, ledger balances and verified webhooks"></a>

- Create, capture and refund payments with idempotency keys, integer paise fees and database-enforced state changes.
- Pick a failure scenario (declined, timeout, late or duplicate callback) and watch the payment recover or fail.
- Webhooks arrive with verified signatures, delivered through an outbox relay.
- 149 tests passing across its services in CI.

<img src="https://skillicons.dev/icons?i=java,spring,nodejs,react,postgres,docker&theme=dark" height="36" alt="Java, Spring Boot, Node.js, React, PostgreSQL, Docker">

[Code](https://github.com/Yuvaraj-ui132/RaysPay) · [Design doc](https://github.com/Yuvaraj-ui132/RaysPay/blob/main/docs/DESIGN.md)

## More projects

### [LedgerGuard](https://github.com/Yuvaraj-ui132/Ledgerguard) · double-entry ledger service
*Why it matters: payment systems fail when money entries drift or two requests race.*

- Balanced, append-only entries enforced by PostgreSQL triggers, with locked row updates.
- Adjustments and reversals need approval from a second identity; changes go into an HMAC-signed audit chain.
- Reconciles settlement CSV files in three passes. Release `v1.0.1`, 161 tests passing in CI.

<img src="https://skillicons.dev/icons?i=java,spring,postgres,kafka,docker&theme=dark" height="32" alt="Java, Spring Boot, PostgreSQL, Kafka, Docker">

[Code](https://github.com/Yuvaraj-ui132/Ledgerguard) · [Architecture](https://github.com/Yuvaraj-ui132/Ledgerguard/blob/main/docs/ARCHITECTURE.md)

### [Hookmend](https://github.com/Yuvaraj-ui132/hookmend) · webhook gateway
*Why it matters: receivers go down, and a lost webhook can mean a lost payment.*

- Verifies signatures over the raw request bytes, with a timestamp check and de-duplication.
- Retries with exponential backoff, keeps failed events for replay, and blocks unsafe target addresses (SSRF).
- Has a React operator dashboard. Release `v1.0.0`, 472 tests passing across 36 files in CI.

<img src="https://skillicons.dev/icons?i=nodejs,express,mongodb,redis,react,docker&theme=dark" height="32" alt="Node.js, Express, MongoDB, Redis, React, Docker">

[Code](https://github.com/Yuvaraj-ui132/hookmend) · [Architecture](https://github.com/Yuvaraj-ui132/hookmend/blob/master/docs/ARCHITECTURE.md) · [Release](https://github.com/Yuvaraj-ui132/hookmend/releases/tag/v1.0.0)

### [AlgoQuest](https://github.com/Yuvaraj-ui132/AlgoQuest) · asynchronous code-execution backend
*Why it matters: running other people's code has to be sandboxed and must not block requests.*

- Submissions return `202` right away and run in Judge0 sandboxes in the background.
- A PostgreSQL job queue (`SKIP LOCKED`) with lease heartbeats recovers jobs from crashed workers.
- 215 tests passing in CI (30 skipped).

<img src="https://skillicons.dev/icons?i=python,fastapi,postgres,docker,js&theme=dark" height="32" alt="Python, FastAPI, PostgreSQL, Docker, JavaScript">

[Code](https://github.com/Yuvaraj-ui132/AlgoQuest) · [Live demo](https://algoquest-9aab0.web.app)

## Skills

| | |
|---|---|
| **Languages** | <img src="https://skillicons.dev/icons?i=java,python,js&theme=dark" height="32" alt="Java, Python, JavaScript"> SQL |
| **Backend** | <img src="https://skillicons.dev/icons?i=spring,nodejs,express,fastapi&theme=dark" height="32" alt="Spring Boot, Node.js, Express, FastAPI"> REST APIs |
| **Data and queues** | <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,kafka&theme=dark" height="32" alt="PostgreSQL, MongoDB, Redis, Kafka"> BullMQ |
| **Testing and delivery** | <img src="https://skillicons.dev/icons?i=docker,githubactions,git,linux&theme=dark" height="32" alt="Docker, GitHub Actions, Git, Linux"> JUnit, Testcontainers, Vitest, pytest |
| **Frontend** | <img src="https://skillicons.dev/icons?i=react&theme=dark" height="32" alt="React"> Vite |

## How I work

- **Small changes, reviewed before merge.** Every repo uses pull requests with required checks.
- **Security checks run on every push.** CodeQL, Dependabot, secret scanning, and GitHub Actions pinned to commit SHAs.
- **Honest limits.** Rayspay's README has a "Limits" section that says what it does not do.
- **Numbers come from CI.** Test counts above are from real CI runs, not estimates.

## Other projects

- [Belagavi Smart Tourism](https://github.com/Yuvaraj-ui132/Belagavi_Tourism): Android app and web PWA with a grounded RAG guide ([live app](https://belagavi-tourism-planner.web.app), [APK](https://github.com/Yuvaraj-ui132/Belagavi_Tourism/releases/tag/v1.0.0)).
- [KeyCockpit](https://github.com/Yuvaraj-ui132/KeyCockpit): offline Ed25519 digital car key with an attack simulator.
- [SoilAI](https://github.com/Yuvaraj-ui132/SoilAi): soil compaction and screening web app ([live app](https://soilai-691b5.web.app/soil-test)).

<div align="center">

**Currently:** adding measured load-test results to Rayspay.

[yuvarajbmbm@gmail.com](mailto:yuvarajbmbm@gmail.com)

</div>
