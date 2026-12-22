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

## The parts of Rayspay

### 1. Rays gateway (`rays-payments:v0.1.0`)
*Stripe-world equivalent: PaymentIntents API*

The core payments service built with Java 21, Spring Boot, PostgreSQL 16 and Flyway. It exposes the `/v1` REST API for creating, confirming, capturing and refunding `INR` payments in integer paise.

- Manages `rk_test_` merchant API keys, `Idempotency-Key` protection, and a database-enforced payment state machine.
- Calls **LedgerGuard** on capture (balanced 3-leg journal with 2% integer fee) and full refund (two-step reversal approved by a second service identity).
- Commits every state change to a transactional outbox table so events are relayed safely to **Hookmend**.

<img src="https://skillicons.dev/icons?i=java,spring,postgres,docker&theme=dark" height="28" alt="Java, Spring Boot, PostgreSQL, Docker">

[![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/Rays)
[![API docs](https://img.shields.io/badge/API_docs-0f5f6b?style=flat-square)](https://github.com/Yuvaraj-ui132/Rays/blob/main/docs/API.md)

### 2. Rays simulator (`rays-simulator:v0.1.0`)
*Stripe-world equivalent: test-mode card network / issuing bank*

A fake issuing bank service built with Node.js 20 and Express 5 inside the Rays repository. It runs on an internal Docker port and receives HMAC-signed authorization requests from **Rays gateway**.

- Simulates `success`, `insufficient_funds`, `bank_timeout`, `late_callback`, `duplicate_callback`, `out_of_order` and seeded `random` scenarios.
- Sends HMAC-signed callbacks back to `/internal/processor-events` so the gateway's retry, deduplication and state-machine guards are exercised for real.

<img src="https://skillicons.dev/icons?i=nodejs,express,docker&theme=dark" height="28" alt="Node.js, Express, Docker">

[![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/Rays)
[![Simulator docs](https://img.shields.io/badge/Simulator_docs-0f5f6b?style=flat-square)](https://github.com/Yuvaraj-ui132/Rays/blob/main/docs/SIMULATOR.md)

### 3. LedgerGuard (`ledgerguard:v1.0.1`)
*Stripe-world equivalent: internal double-entry money ledger*

An idempotent double-entry core ledger and 3-pass settlement reconciliation engine structured as 8 Spring Modulith bounded contexts (Java 21, Spring Boot 4.2, PostgreSQL 16 + `pgvector`, optional Apache Kafka).

- Enforces `SUM(DEBIT) == SUM(CREDIT)`, single-currency postings and append-only immutability directly with PostgreSQL triggers.
- Requires two distinct identities for adjustments and journal reversals (Maker-Checker / two-step reversal workflow) and seals mutations in a keyed HMAC-SHA256 audit chain.
- Adds PII-redacted `pgvector` RAG break triage behind deterministic policy guardrails (`25/25` red-team eval containment).
- Verified with **161 tests across 52 classes**, including 11 Testcontainers integration suites. Release `v1.0.1`.

<img src="https://skillicons.dev/icons?i=java,spring,postgres,kafka,docker&theme=dark" height="28" alt="Java, Spring Boot, PostgreSQL, Kafka, Docker">

[![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/Ledgerguard)
[![Architecture](https://img.shields.io/badge/Architecture-0f5f6b?style=flat-square)](https://github.com/Yuvaraj-ui132/Ledgerguard/blob/main/docs/ARCHITECTURE.md)
[![Release](https://img.shields.io/badge/Release-v1.0.1-7c3aed?style=flat-square)](https://github.com/Yuvaraj-ui132/Ledgerguard/releases/tag/v1.0.1)

### 4. Hookmend (`hookmend:v1.0.0`)
*Stripe-world equivalent: webhook delivery system*

A replay-safe, self-healing webhook ingestion and delivery gateway built on Node.js 20, Express 5, MongoDB 7 (`rs0` replica set), Redis 7 / BullMQ and a React 18 operator console.

- Verifies HMAC signatures over raw request bytes with timestamp replay checks, MongoDB-first deduplication (`E11000`), and automatic Redis outage recovery (`reconcileOnce`).
- Retries deliveries with exponential backoff, isolates exhausted events for dead-letter replay, and blocks unsafe target addresses with DNS-pinned SSRF protection and `redirect: 'manual'`.
- Quarantines unexpected payload schema drift, drafts PII-redacted repair proposals, replays quarantined events against candidate schemas, and promotes fixes in a transaction.
- Verified with **472 tests across 36 files**. Release `v1.0.0`.

<img src="https://skillicons.dev/icons?i=nodejs,express,mongodb,redis,react,docker&theme=dark" height="28" alt="Node.js, Express, MongoDB, Redis, React, Docker">

[![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/hookmend)
[![Architecture](https://img.shields.io/badge/Architecture-0f5f6b?style=flat-square)](https://github.com/Yuvaraj-ui132/hookmend/blob/master/docs/ARCHITECTURE.md)
[![Release](https://img.shields.io/badge/Release-v1.0.0-7c3aed?style=flat-square)](https://github.com/Yuvaraj-ui132/hookmend/releases/tag/v1.0.0)

### 5. Dashboard & merchant receiver (`services/dashboard` · `services/merchant-receiver`)
*Stripe-world equivalent: Stripe Dashboard + your app's webhook endpoint*

Built locally inside the **Rayspay** repository so the entire payment loop is visible and verifiable end to end:

- **Dashboard:** live browser UI over Server-Sent Events showing payments, **LedgerGuard** balances, and verified webhooks while keeping the demo merchant API key strictly server-side behind a strict CSP.
- **Merchant receiver:** demo webhook endpoint that verifies outgoing **Hookmend** HMAC signatures over raw request bytes and exposes recent events for the dashboard and demo script.
- Verified in **Rayspay** CI with **16 dashboard tests** (`8` server, `8` client), **4 receiver tests**, and **12 end-to-end checks**.

<img src="https://skillicons.dev/icons?i=nodejs,react,js,docker&theme=dark" height="28" alt="Node.js, React, JavaScript, Docker">

[![Dashboard](https://img.shields.io/badge/Dashboard-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/RaysPay/tree/main/services/dashboard)
[![Receiver](https://img.shields.io/badge/Merchant_receiver-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/RaysPay/tree/main/services/merchant-receiver)
[![Docs](https://img.shields.io/badge/Dashboard_docs-0f5f6b?style=flat-square)](https://github.com/Yuvaraj-ui132/RaysPay/blob/main/docs/DASHBOARD.md)

---

## Also built

**AlgoQuest** · asynchronous code-execution backend

*Running other people's code must be sandboxed and must not block requests.*

- Submissions return `202` right away and run in Judge0 sandboxes in the background across 174 curated DSA problems (C, C++17, Java 17, Python 3, JavaScript).
- A PostgreSQL job queue (`SKIP LOCKED`) with lease heartbeats recovers jobs from crashed workers.
- Runs locally (localhost + FastAPI / Docker Compose).

<img src="https://skillicons.dev/icons?i=python,fastapi,postgres,docker,js&theme=dark" height="28" alt="Python, FastAPI, PostgreSQL, Docker, JavaScript">

[![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/AlgoQuest)
[![Local setup](https://img.shields.io/badge/Run-Localhost_%2F_Docker-0f5f6b?style=flat-square)](https://github.com/Yuvaraj-ui132/AlgoQuest#-getting-started)

---

## Achievements & streak

<div align="center">

| 22 days | 325 | 49 | 1,009 |
|:---:|:---:|:---:|:---:|
| **Current & longest streak**<br><sub>Nov 30 – Dec 21, 2026</sub> | **Contributions (past year)**<br><sub>265 commits · 45 active days</sub> | **Pull requests**<br><sub>reviewed before merge</sub> | **Automated CI tests**<br><sub>977 core + 32 Rayspay</sub> |

</div>

- **Shipped 4 versioned releases/tags:** `LedgerGuard v1.0.1`, `Hookmend v1.0.0`, `Rays v0.1.0` (public container images), and `Belagavi_Tourism v1.0.0` (signed Android APK).
- **Zero-trust CI across repositories:** CodeQL / code scanning, Dependabot, secret scanning, and GitHub Actions pinned to full commit SHAs.
- **13 public repositories** (`12` stars) spanning Java / Spring Boot, Node.js / Express, Python / FastAPI, Kotlin Android, and PostgreSQL / MongoDB / Redis.
- **Full-stack payment platform built solo:** integrated gateway, bank simulator, double-entry ledger, webhook service, SSE dashboard, and receiver running end to end via Docker Compose.

<div align="center">
<img src="https://streak-stats.demolab.com?user=Yuvaraj-ui132&theme=tokyonight&hide_border=true&background=0b1220&ring=0f5f6b&fire=f97316&currStreakLabel=e2e8f0&sideLabels=e2e8f0&dates=94a3b8" alt="GitHub Streak Stats for Yuvaraj-ui132">
</div>

<div align="center">
<sub>Static numbers verified via GitHub GraphQL API on Dec 22, 2026. Test totals: Hookmend 472, AlgoQuest 215 (+30 skipped), LedgerGuard 161, Rays 129, Rayspay 32 (16 dashboard, 4 receiver, 12 E2E).</sub>
</div>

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

- **Belagavi Smart Tourism**: Android app (`v1.0.0` APK) and web PWA with a FastAPI hybrid RAG guide (`pgvector` + Gemini). [![Live app](https://img.shields.io/badge/Live_app-059669?style=flat-square)](https://belagavi-tourism-planner.web.app) [![APK](https://img.shields.io/badge/APK-v1.0.0-7c3aed?style=flat-square)](https://github.com/Yuvaraj-ui132/Belagavi_Tourism/releases/tag/v1.0.0) [![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/Belagavi_Tourism)
- **KeyCockpit**: offline Ed25519 digital car key with an interactive 12-scenario attack simulator. [![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/KeyCockpit)
- **SoilAI**: soil compaction and screening web app (Flask, NumPy, Chart.js, Docker). [![Live app](https://img.shields.io/badge/Live_app-059669?style=flat-square)](https://soilai-691b5.web.app/soil-test) [![Code](https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/SoilAi)

---

<div align="center">

**Currently:** building a hosted checkout page for Rayspay.

Belagavi, India

</div>
