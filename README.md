<div align="center">

<img src="assets/banner.svg" width="100%" alt="Yuvaraj Murkunde. Backend engineer: payments, ledgers and reliable webhooks.">

**Final-year B.E. Information Science · KLS Gogte Institute of Technology, Belagavi · Class of 2027**

Open to paid 2027 backend / SDE internships and fresher roles.

[![Email](https://img.shields.io/badge/Email-0b1220?style=flat-square&logo=gmail&logoColor=white)](mailto:yuvarajbmbm@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0b1220?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yuvaraj-murkunde-46a828378)
[![LeetCode](https://img.shields.io/badge/LeetCode-0b1220?style=flat-square&logo=leetcode&logoColor=white)](https://leetcode.com/u/Yuvaraj1718/)

</div>

---

## What I build

I build the backend parts of payment systems: ledgers that always balance, webhook delivery that retries safely, and tests that try to break both.

| Correct money | Reliable delivery | Safe by default |
|:---|:---|:---|
| Amounts stored as integer paise, never floats. Database rules reject unbalanced ledger entries. | Transactional outbox, retries with backoff, and dead-letter replay, so events are not lost. | Signed requests (HMAC), blocked unsafe target addresses, code scanning and pinned CI actions in every repo. |

<div align="center">

| 161 | 472 | 129 | 215 |
|:---:|:---:|:---:|:---:|
| **LedgerGuard**<br>tests passing | **Hookmend**<br>tests passing | **Rays**<br>tests passing | **AlgoQuest**<br>tests passing |

<sub>Counts are from each repo's latest CI run. AlgoQuest has 30 more skipped.</sub>

</div>

---

## Featured: Rayspay

**A test-mode payment platform (fake money), modelled on Stripe.** It combines my gateway (Rays), my ledger (LedgerGuard) and my webhook service (Hookmend) with a live dashboard. It runs end to end with three commands.

<div align="center">
<img src="https://raw.githubusercontent.com/Yuvaraj-ui132/RaysPay/main/docs/img/dashboard-overview.png" width="760" alt="Rayspay live dashboard showing payments, ledger balances and verified webhooks">
</div>

```mermaid
flowchart LR
  M["Merchant app"] -->|API key| R["Rays gateway"]
  R <-->|signed callbacks| B["Bank simulator"]
  R -->|balanced journal| L["LedgerGuard"]
  R -->|outbox events| H["Hookmend"]
  H -->|signed webhook| W["Merchant webhook endpoint"]
```

- Create, capture and refund payments with idempotency keys, integer paise fees and database-enforced state changes.
- Pick a failure scenario (declined, timeout, late or duplicate callback) and watch the payment recover or fail.
- Webhooks arrive with verified signatures through an outbox relay.

<img src="https://skillicons.dev/icons?i=java,spring,nodejs,react,postgres,docker&theme=dark" height="34" alt="Java, Spring Boot, Node.js, React, PostgreSQL, Docker">

[![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/RaysPay)
[![Design doc](https://img.shields.io/badge/Design_doc-0f5f6b?style=flat-square)](https://github.com/Yuvaraj-ui132/RaysPay/blob/main/docs/DESIGN.md)

---

## The parts

<table>
<tr>
<td width="50%" valign="top">

**Rays** · payments gateway and bank simulator

*A Stripe-style API for creating payments, with a fake bank that can fail on purpose.*

- API keys, a payment state machine, idempotency and an outbox relay.
- Simulator scenarios: success, declined, timeout, late, duplicate and out-of-order callbacks.
- Release `v0.1.0` as public container images.

<img src="https://skillicons.dev/icons?i=java,spring,nodejs,express,postgres,docker&theme=dark" height="28" alt="Java, Spring Boot, Node.js, Express, PostgreSQL, Docker">

[![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/Rays)
[![Docs](https://img.shields.io/badge/API_docs-0f5f6b?style=flat-square)](https://github.com/Yuvaraj-ui132/Rays/blob/main/docs/API.md)

</td>
<td width="50%" valign="top">

**LedgerGuard** · double-entry ledger service

*Payment systems fail when money entries drift or two requests race.*

- Balanced, append-only entries enforced by PostgreSQL triggers.
- Adjustments and reversals need approval from a second identity, with an HMAC-signed audit chain.
- Reconciles settlement CSV files in three passes. Release `v1.0.1`.

<img src="https://skillicons.dev/icons?i=java,spring,postgres,kafka,docker&theme=dark" height="28" alt="Java, Spring Boot, PostgreSQL, Kafka, Docker">

[![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/Ledgerguard)
[![Architecture](https://img.shields.io/badge/Architecture-0f5f6b?style=flat-square)](https://github.com/Yuvaraj-ui132/Ledgerguard/blob/main/docs/ARCHITECTURE.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Hookmend** · webhook gateway

*Receivers go down, and a lost webhook can mean a lost payment.*

- Verifies signatures over the raw request bytes, with a timestamp check and de-duplication.
- Retries with exponential backoff, keeps failed events for replay, blocks unsafe target addresses (SSRF).
- Has a React operator dashboard. Release `v1.0.0`.

<img src="https://skillicons.dev/icons?i=nodejs,express,mongodb,redis,react,docker&theme=dark" height="28" alt="Node.js, Express, MongoDB, Redis, React, Docker">

[![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/hookmend)
[![Architecture](https://img.shields.io/badge/Architecture-0f5f6b?style=flat-square)](https://github.com/Yuvaraj-ui132/hookmend/blob/master/docs/ARCHITECTURE.md)
[![Release](https://img.shields.io/badge/Release-v1.0.0-7c3aed?style=flat-square)](https://github.com/Yuvaraj-ui132/hookmend/releases/tag/v1.0.0)

</td>
<td width="50%" valign="top">

**AlgoQuest** · asynchronous code-execution backend

*Running other people's code must be sandboxed and must not block requests.*

- Submissions return `202` right away and run in Judge0 sandboxes in the background.
- A PostgreSQL job queue (`SKIP LOCKED`) with lease heartbeats recovers jobs from crashed workers.
- Live demo available.

<img src="https://skillicons.dev/icons?i=python,fastapi,postgres,docker,js&theme=dark" height="28" alt="Python, FastAPI, PostgreSQL, Docker, JavaScript">

[![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/AlgoQuest)
[![Live demo](https://img.shields.io/badge/Live_demo-059669?style=flat-square)](https://algoquest-9aab0.web.app)

</td>
</tr>
</table>

---

## Skills

| | |
|:---|:---|
| **Languages** | <img src="https://skillicons.dev/icons?i=java,python,js&theme=dark" height="32" alt="Java, Python, JavaScript"> &nbsp;SQL |
| **Backend** | <img src="https://skillicons.dev/icons?i=spring,nodejs,express,fastapi&theme=dark" height="32" alt="Spring Boot, Node.js, Express, FastAPI"> &nbsp;REST APIs |
| **Data and queues** | <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,kafka&theme=dark" height="32" alt="PostgreSQL, MongoDB, Redis, Kafka"> &nbsp;BullMQ |
| **Testing and delivery** | <img src="https://skillicons.dev/icons?i=docker,githubactions,git,linux&theme=dark" height="32" alt="Docker, GitHub Actions, Git, Linux"> &nbsp;JUnit, Testcontainers, Vitest, pytest |
| **Frontend** | <img src="https://skillicons.dev/icons?i=react&theme=dark" height="32" alt="React"> &nbsp;Vite |

## How I work

- **Small changes, reviewed before merge.** Every repo uses pull requests with required checks.
- **Security checks on every push.** CodeQL, Dependabot, secret scanning, and GitHub Actions pinned to commit SHAs.
- **Honest limits.** Rayspay's README has a "Limits" section that says what it does not do.
- **Numbers come from CI.** Test counts above are from real CI runs, not estimates.

## Other projects

- **Belagavi Smart Tourism**: Android app and web PWA with a grounded RAG guide. [![Live app](https://img.shields.io/badge/Live_app-059669?style=flat-square)](https://belagavi-tourism-planner.web.app) [![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/Belagavi_Tourism)
- **KeyCockpit**: offline Ed25519 digital car key with an attack simulator. [![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/KeyCockpit)
- **SoilAI**: soil compaction and screening web app. [![Live app](https://img.shields.io/badge/Live_app-059669?style=flat-square)](https://soilai-691b5.web.app/soil-test) [![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/SoilAi)

---

<div align="center">

**Currently:** building a hosted checkout page for Rayspay.

Belagavi, India

</div>
