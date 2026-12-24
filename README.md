<a id="readme-top"></a>

<!-- PROFILE SHIELDS -->
<div align="center">

[![Open to 2027 Roles][status-shield]][contact-email-url]
[![Primary Stack][stack-shield]][github-url]
[![Location][location-shield]][github-url]
[![LinkedIn][linkedin-shield]][linkedin-url]
[![LeetCode][leetcode-shield]][leetcode-url]
[![Email][email-shield]][contact-email-url]

</div>

<!-- PROFILE HERO -->
<br />
<div align="center">
  <a href="https://github.com/Yuvaraj-ui132">
    <img src="assets/banner.svg" width="100%" alt="Yuvaraj Murkunde. Backend engineer: payments, ledgers and reliable webhooks.">
  </a>

  <p align="center">
    Final-year B.E. Information Science &middot; KLS Gogte Institute of Technology, Belagavi &middot; Class of 2027
    <br />
    Building payment gateways, double-entry ledgers, and replay-safe webhook delivery in Java and Node.js.
    <br />
    <br />
    <a href="#featured-systems"><strong>Featured Systems &raquo;</strong></a>
    &middot;
    <a href="#architecture">Architecture</a>
    &middot;
    <a href="#how-i-work">How I Work</a>
    &middot;
    <a href="#contact">Contact</a>
    &middot;
    <a href="https://www.linkedin.com/in/yuvaraj-murkunde-46a828378">LinkedIn</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-me">About Me</a>
      <ul>
        <li><a href="#achievements--streak">Achievements &amp; Streak</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#featured-systems">Featured Systems</a>
      <ul>
        <li><a href="#architecture">Rayspay Platform Architecture</a></li>
        <li><a href="#the-parts-of-rayspay">The Parts of Rayspay</a></li>
        <li><a href="#other-projects">Other Projects</a></li>
      </ul>
    </li>
    <li><a href="#how-i-work">How I Work</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

<!-- ABOUT ME -->
## About Me

I build the backend parts of payment systems: ledgers that always balance, webhook delivery that retries safely, and tests that try to break both.

| Correct money | Reliable delivery | Safe by default |
|:---|:---|:---|
| Amounts stored as integer paise, never floats. Database rules reject unbalanced ledger entries. | Transactional outbox, retries with backoff, and dead-letter replay, so events are not lost. | Signed requests (HMAC), SSRF blocking, secret-pattern audits in CI, and SHA-pinned GitHub Actions across the payment repos. |

<div align="center">

| 161 | 496 | 155 | 33 |
|:---:|:---:|:---:|:---:|
| **LedgerGuard**<br>tests passing | **Hookmend**<br>tests passing | **Rays**<br>tests passing | **Rayspay**<br>CI checks passing |

<sub>Verified from latest green CI runs (Dec 24, 2026): LedgerGuard (`161`), Hookmend (`496` across `37` files), Rays (`133` payments + `13` simulator + `9` checkout), Rayspay (`17` dashboard + `4` receiver + `12` E2E) = **`845`** green payment-platform tests/checks. AlgoQuest's last green run (`Oct 18, 2026`) was `215 passed, 30 skipped`; its latest run (`Dec 22, 2026`) failed `1` live Judge0 smoke test (`HTTP 502`, `214 passed, 30 skipped`).</sub>

</div>

### Achievements & Streak

<div align="center">

| 22 days | 325 | 49 | 845 |
|:---:|:---:|:---:|:---:|
| **Streak snapshot**<br><sub>Nov 30 – Dec 21, 2026</sub> | **Contributions (past year)**<br><sub>265 commits · 45 active days</sub> | **Pull requests**<br><sub>as of Dec 22, 2026</sub> | **Green payment CI tests**<br><sub>812 core + 33 Rayspay</sub> |

</div>

- **Tagged versions across projects:** `LedgerGuard v1.0.1`, `Hookmend v2.0.0` (latest GitHub Release page: `v1.0.0`), `Rays v0.2.0` (public GHCR images), and `Belagavi_Tourism v1.0.0` (signed Android APK).
- **13 public repositories** (`12` stars as of Dec 22, 2026) spanning Java / Spring Boot, Node.js / Express, Python / FastAPI, Kotlin Android, and PostgreSQL / MongoDB / Redis.
- **Full-stack payment platform built solo:** integrated gateway, bank simulator, hosted checkout, double-entry ledger, webhook service, SSE dashboard, and receiver running end to end via Docker Compose.

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Yuvaraj-ui132&theme=tokyonight&hide_border=true&background=0b1220&ring=0f5f6b&fire=f97316&currStreakLabel=e2e8f0&sideLabels=e2e8f0&dates=94a3b8" alt="GitHub Streak Stats for Yuvaraj-ui132">
</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

| Area | Stack |
| :--- | :--- |
| **Languages & Backend** | [![Java 21][java-shield]][java-url] [![Spring Boot][spring-shield]][spring-url] [![Node.js][node-shield]][node-url] [![Express 5][express-shield]][express-url] [![Python][python-shield]][python-url] [![FastAPI][fastapi-shield]][fastapi-url] |
| **Data, Queues & Frontend** | [![PostgreSQL][postgres-shield]][postgres-url] [![MongoDB][mongo-shield]][mongo-url] [![Redis][redis-shield]][redis-url] [![Kafka][kafka-shield]][kafka-url] [![React 18][react-shield]][react-url] [![Vite 6][vite-shield]][vite-url] |
| **Delivery & Testing** | [![Docker][docker-shield]][docker-url] [![GitHub Actions][gha-shield]][gha-url] [![Linux][linux-shield]][linux-url] [![Git][git-shield]][git-url] &nbsp;·&nbsp; `JUnit`, `Testcontainers`, `Vitest`, `pytest`, `BullMQ` |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- FEATURED SYSTEMS -->
## Featured Systems

### Rayspay — Test-Mode Payment Platform

**A test-mode payment platform (fake money), modelled on Stripe.** It combines my gateway (**Rays**), my ledger (**LedgerGuard**), and my webhook service (**Hookmend**) with a live dashboard. It runs end to end with three commands.

<div align="center">
  <img src="https://raw.githubusercontent.com/Yuvaraj-ui132/RaysPay/main/docs/img/dashboard-overview.png" width="760" alt="Rayspay live dashboard showing payments, ledger balances and verified webhooks">
</div>

### Architecture

```mermaid
flowchart LR
  M["Merchant app"] -->|API key| R["Rays gateway"]
  R <-->|signed callbacks| B["Bank simulator"]
  R -->|balanced journal| L["LedgerGuard"]
  R -->|outbox events| H["Hookmend"]
  H -->|signed webhook| W["Merchant webhook endpoint"]
```

- Create, capture, and refund payments with idempotency keys, integer paise fees, and database-enforced state changes.
- Pick a failure scenario (declined, timeout, late, or duplicate callback) and watch the payment recover or fail.
- Webhooks arrive with verified signatures through an outbox relay.

[![Code][rayspay-code-shield]][rayspay-url]
[![Design doc][rayspay-design-shield]][rayspay-design-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### The Parts of Rayspay

#### 1. Rays gateway & hosted checkout (`v0.2.0` · Rayspay Compose pins `v0.1.0`)
*Stripe-world equivalent: PaymentIntents API + Stripe Checkout*

Built with Java 21, Spring Boot `4.2.1`, PostgreSQL 16, Flyway (`V1`–`V6`), and a React 18 / Vite `6.4.6` hosted checkout page (`services/checkout`).

- Manages `rk_test_` merchant API keys, `Idempotency-Key` protection, a database-enforced state machine, and configurable `fee_payer` (`merchant` or `customer`).
- Ships hosted checkout (strict CSP, zero card-number inputs, sandbox UPI QR page, auto-capture), multi-merchant `/v1/admin/merchants`, and an append-only SHA-256 hash-chained admin audit log.
- Calls **LedgerGuard** on capture (balanced 3-leg journal with 2% integer fee) and full refund (two-step reversal), and commits every state change to a transactional outbox.
- Verified with **155 tests passing in CI** (`133` payments + `13` simulator + `9` checkout). Tag `v0.2.0`.

[![Code][rays-code-shield]][rays-url]
[![API docs][rays-api-shield]][rays-api-url]
[![Checkout docs][rays-checkout-shield]][rays-checkout-url]

#### 2. Rays simulator (`rays-simulator:v0.2.0` · Rayspay Compose pins `v0.1.0`)
*Stripe-world equivalent: test-mode card network / issuing bank*

A fake issuing bank service built with Node.js 20 and Express 5 inside the **Rays** repository. It runs on an internal Docker port and receives HMAC-signed authorization requests from **Rays gateway**.

- Simulates `success`, `insufficient_funds`, `bank_timeout`, `late_callback`, `duplicate_callback`, `out_of_order`, and seeded `random` scenarios.
- Sends HMAC-signed callbacks back to `/internal/processor-events` so the gateway's retry, deduplication, and state-machine guards are exercised for real.

[![Code][rays-code-shield]][rays-url]
[![Simulator docs][rays-sim-shield]][rays-sim-url]

#### 3. LedgerGuard (`ledgerguard:v1.0.1`)
*Stripe-world equivalent: internal double-entry money ledger*

An idempotent double-entry core ledger and 3-pass settlement reconciliation engine structured as 8 Spring Modulith `2.2.0` bounded contexts (Java 21, Spring Boot `4.2.0`, PostgreSQL 16 + `pgvector`, optional Apache Kafka).

- Enforces `SUM(DEBIT) == SUM(CREDIT)`, single-currency postings, and append-only immutability directly with PostgreSQL triggers.
- Requires two distinct identities for adjustments and journal reversals (Maker-Checker / two-step reversal workflow) and seals mutations in a keyed HMAC-SHA256 audit chain.
- Adds PII-redacted `pgvector` RAG break triage behind deterministic policy guardrails (`25/25` red-team eval containment).
- Verified with **161 tests across 52 classes**, including 11 Testcontainers integration suites. Tag `v1.0.1`.

[![Code][ledger-code-shield]][ledger-url]
[![Architecture][ledger-arch-shield]][ledger-arch-url]
[![AI eval][ledger-eval-shield]][ledger-eval-url]

#### 4. Hookmend (`v2.0.0` · Rayspay Compose pins `v1.0.0`)
*Stripe-world equivalent: webhook delivery system*

A replay-safe, self-healing webhook ingestion and delivery gateway built on Node.js 20, Express 5, MongoDB 7 (`rs0` replica set), Redis 7 / BullMQ, and a React 18 + Vite `6.4.6` operator console.

- Verifies HMAC signatures over raw request bytes with timestamp replay checks, MongoDB-first deduplication (`E11000`), and automatic Redis outage recovery (`reconcileOnce`).
- Retries deliveries with exponential backoff, isolates exhausted events for dead-letter replay, blocks unsafe targets with DNS-pinned SSRF protection and `redirect: 'manual'`, and validates schema regexes in linear time (`re2js`).
- Adds optional **per-source AES-256-GCM outgoing signing secrets** (`OUTGOING_SECRETS_KEY`) in `v2.0.0`, plus chaos (`docs/CHAOS.md`) and load benchmark (`docs/PERF.md`) suites.
- Verified with **496 tests across 37 files** in CI. Tag `v2.0.0` (latest published GitHub Release page is `v1.0.0`).

[![Code][hookmend-code-shield]][hookmend-url]
[![Architecture][hookmend-arch-shield]][hookmend-arch-url]
[![Release v1.0.0][hookmend-release-shield]][hookmend-release-url]

#### 5. Dashboard & merchant receiver (`services/dashboard` · `services/merchant-receiver`)
*Stripe-world equivalent: Stripe Dashboard + your app's webhook endpoint*

Built locally inside the **Rayspay** repository so the entire payment loop is visible and verifiable end to end:

- **Dashboard:** live browser UI over Server-Sent Events showing payments, **LedgerGuard** balances, and verified webhooks while keeping the demo merchant API key strictly server-side behind a strict CSP.
- **Merchant receiver:** demo webhook endpoint that verifies outgoing **Hookmend** HMAC signatures over raw request bytes and exposes recent events for the dashboard and demo script.
- Verified in **Rayspay** CI with **17 dashboard tests** (`2` files), **4 receiver tests**, and **12 end-to-end checks** (`33` total).

[![Dashboard][dashboard-code-shield]][dashboard-url]
[![Receiver][receiver-code-shield]][receiver-url]
[![Docs][dashboard-docs-shield]][dashboard-docs-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Other Projects

- **AlgoQuest** — asynchronous code-execution backend (FastAPI, PostgreSQL `SKIP LOCKED` job queue with lease heartbeats, Judge0 sandboxes across 174 DSA problems). Latest CI run (`Dec 22, 2026`) failed `1` live Judge0 smoke test (`HTTP 502`; `214 passed, 30 skipped`); last green run (`Oct 18, 2026`) passed `215` (`30` skipped).
  [![Code][algoquest-code-shield]][algoquest-url] [![Local setup][algoquest-setup-shield]][algoquest-setup-url]
- **Belagavi Smart Tourism** — Android app (`v1.0.0` APK) and web PWA with a FastAPI hybrid RAG guide (`pgvector` + Gemini).
  [![Live app][belagavi-live-shield]][belagavi-live-url] [![APK v1.0.0][belagavi-apk-shield]][belagavi-apk-url] [![Code][belagavi-code-shield]][belagavi-url]
- **KeyCockpit** — offline Ed25519 digital car key with an interactive 12-scenario attack simulator.
  [![Code][keycockpit-code-shield]][keycockpit-url]
- **SoilAI** — soil compaction and screening web app (Flask, NumPy, Chart.js, Docker).
  [![Live app][soilai-live-shield]][soilai-live-url] [![Code][soilai-code-shield]][soilai-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- HOW I WORK -->
## How I Work

- **Small changes, reviewed via PRs.** `RaysPay` enforces a `protect-main` ruleset with required checks and pull requests; core code repos run CI checks on every push and PR.
- **Automated security checks.** `RaysPay`, `Rays`, and `hookmend` run CodeQL, Dependabot, secret-pattern checks, and SHA-pinned GitHub Actions; `LedgerGuard` runs secret-pattern checks and SHA-pinned GitHub Actions.
- **Honest limits.** Each payment repo README includes an explicit "Known Limitations" section explaining what it does not do.
- **Numbers come from CI.** Test counts above come directly from real CI runs, not estimates.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] **Rays `v0.2.0`** — hosted checkout page, `fee_payer` (`merchant`/`customer`), multi-merchant admin API, and append-only SHA-256 hash-chained audit log
- [x] **Hookmend `v2.0.0`** — optional per-source AES-256-GCM outgoing signing secrets and `Vite 6.4.6` upgrade
- [x] **Rayspay branding & screenshots** — theme-aware logo, favicon, social preview, and refreshed `1600×900` dashboard screenshots
- [ ] Wire **Rays `v0.2.0`** (including `rays-checkout`) and **Hookmend `v2.0.0`** into **Rayspay** `infra/docker-compose.yml`
- [ ] Publish GitHub Release notes for `Hookmend v2.0.0`, `Rays v0.2.0`, and `LedgerGuard v1.0.1`
- [ ] Fix **AlgoQuest** live Judge0 CI smoke test (`HTTP 502`) and pin its GitHub Actions to commit SHAs
- [ ] Add `codeql.yml` and `.github/dependabot.yml` to **LedgerGuard**

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Yuvaraj Murkunde · Belagavi, India

* GitHub: [github.com/Yuvaraj-ui132][github-url]
* Email: [yuvarajbmbm@gmail.com][contact-email-url]
* LinkedIn: [linkedin.com/in/yuvaraj-murkunde-46a828378][linkedin-url]
* LeetCode: [leetcode.com/u/Yuvaraj1718][leetcode-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[status-shield]: https://img.shields.io/badge/Open_to-2027_Backend_%2F_SDE_Roles-059669?style=flat-square
[stack-shield]: https://img.shields.io/badge/Stack-Java_%2F_Spring_%2F_Node.js-0f5f6b?style=flat-square
[location-shield]: https://img.shields.io/badge/Location-Belagavi%2C_India-0b1220?style=flat-square
[linkedin-shield]: https://img.shields.io/badge/LinkedIn-0b1220?style=flat-square&logo=linkedin&logoColor=white
[linkedin-url]: https://www.linkedin.com/in/yuvaraj-murkunde-46a828378
[leetcode-shield]: https://img.shields.io/badge/LeetCode-0b1220?style=flat-square&logo=leetcode&logoColor=white
[leetcode-url]: https://leetcode.com/u/Yuvaraj1718/
[email-shield]: https://img.shields.io/badge/Email-0b1220?style=flat-square&logo=gmail&logoColor=white
[contact-email-url]: mailto:yuvarajbmbm@gmail.com
[github-url]: https://github.com/Yuvaraj-ui132

[java-shield]: https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white
[java-url]: https://openjdk.org/
[spring-shield]: https://img.shields.io/badge/Spring_Boot-4.2-6DB33F?style=flat-square&logo=springboot&logoColor=white
[spring-url]: https://spring.io/projects/spring-boot
[node-shield]: https://img.shields.io/badge/Node.js-20%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white
[node-url]: https://nodejs.org/
[express-shield]: https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white
[express-url]: https://expressjs.com/
[python-shield]: https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white
[python-url]: https://www.python.org/
[fastapi-shield]: https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white
[fastapi-url]: https://fastapi.tiangolo.com/
[postgres-shield]: https://img.shields.io/badge/PostgreSQL-16_%2B_pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white
[postgres-url]: https://www.postgresql.org/
[mongo-shield]: https://img.shields.io/badge/MongoDB-7_rs0-47A248?style=flat-square&logo=mongodb&logoColor=white
[mongo-url]: https://www.mongodb.com/
[redis-shield]: https://img.shields.io/badge/Redis-7_%2F_BullMQ-DC382D?style=flat-square&logo=redis&logoColor=white
[redis-url]: https://redis.io/
[kafka-shield]: https://img.shields.io/badge/Apache_Kafka-3.8-231F20?style=flat-square&logo=apachekafka&logoColor=white
[kafka-url]: https://kafka.apache.org/
[react-shield]: https://img.shields.io/badge/React-18-20232A?style=flat-square&logo=react&logoColor=61DAFB
[react-url]: https://react.dev/
[vite-shield]: https://img.shields.io/badge/Vite-6.4.6-646CFF?style=flat-square&logo=vite&logoColor=white
[vite-url]: https://vite.dev/
[docker-shield]: https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white
[docker-url]: https://www.docker.com/
[gha-shield]: https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white
[gha-url]: https://github.com/features/actions
[linux-shield]: https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black
[linux-url]: https://www.kernel.org/
[git-shield]: https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white
[git-url]: https://git-scm.com/

[rayspay-code-shield]: https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white
[rayspay-url]: https://github.com/Yuvaraj-ui132/RaysPay
[rayspay-design-shield]: https://img.shields.io/badge/Design_doc-0f5f6b?style=flat-square
[rayspay-design-url]: https://github.com/Yuvaraj-ui132/RaysPay/blob/main/docs/DESIGN.md

[rays-code-shield]: https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white
[rays-url]: https://github.com/Yuvaraj-ui132/Rays
[rays-api-shield]: https://img.shields.io/badge/API_docs-0f5f6b?style=flat-square
[rays-api-url]: https://github.com/Yuvaraj-ui132/Rays/blob/main/docs/API.md
[rays-checkout-shield]: https://img.shields.io/badge/Checkout_docs-0f5f6b?style=flat-square
[rays-checkout-url]: https://github.com/Yuvaraj-ui132/Rays/blob/main/docs/CHECKOUT.md
[rays-sim-shield]: https://img.shields.io/badge/Simulator_docs-0f5f6b?style=flat-square
[rays-sim-url]: https://github.com/Yuvaraj-ui132/Rays/blob/main/docs/SIMULATOR.md

[ledger-code-shield]: https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white
[ledger-url]: https://github.com/Yuvaraj-ui132/Ledgerguard
[ledger-arch-shield]: https://img.shields.io/badge/Architecture-0f5f6b?style=flat-square
[ledger-arch-url]: https://github.com/Yuvaraj-ui132/Ledgerguard/blob/main/docs/ARCHITECTURE.md
[ledger-eval-shield]: https://img.shields.io/badge/AI_eval-0f5f6b?style=flat-square
[ledger-eval-url]: https://github.com/Yuvaraj-ui132/Ledgerguard/blob/main/docs/AI_EVAL_SCORECARD.md

[hookmend-code-shield]: https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white
[hookmend-url]: https://github.com/Yuvaraj-ui132/hookmend
[hookmend-arch-shield]: https://img.shields.io/badge/Architecture-0f5f6b?style=flat-square
[hookmend-arch-url]: https://github.com/Yuvaraj-ui132/hookmend/blob/master/docs/ARCHITECTURE.md
[hookmend-release-shield]: https://img.shields.io/badge/Release-v1.0.0-7c3aed?style=flat-square
[hookmend-release-url]: https://github.com/Yuvaraj-ui132/hookmend/releases/tag/v1.0.0

[dashboard-code-shield]: https://img.shields.io/badge/Dashboard-0b1220?style=flat-square&logo=github&logoColor=white
[dashboard-url]: https://github.com/Yuvaraj-ui132/RaysPay/tree/main/services/dashboard
[receiver-code-shield]: https://img.shields.io/badge/Merchant_receiver-0b1220?style=flat-square&logo=github&logoColor=white
[receiver-url]: https://github.com/Yuvaraj-ui132/RaysPay/tree/main/services/merchant-receiver
[dashboard-docs-shield]: https://img.shields.io/badge/Dashboard_docs-0f5f6b?style=flat-square
[dashboard-docs-url]: https://github.com/Yuvaraj-ui132/RaysPay/blob/main/docs/DASHBOARD.md

[algoquest-code-shield]: https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white
[algoquest-url]: https://github.com/Yuvaraj-ui132/AlgoQuest
[algoquest-setup-shield]: https://img.shields.io/badge/Run-Localhost_%2F_Docker-0f5f6b?style=flat-square
[algoquest-setup-url]: https://github.com/Yuvaraj-ui132/AlgoQuest#-getting-started

[belagavi-live-shield]: https://img.shields.io/badge/Live_app-059669?style=flat-square
[belagavi-live-url]: https://belagavi-tourism-planner.web.app
[belagavi-apk-shield]: https://img.shields.io/badge/APK-v1.0.0-7c3aed?style=flat-square
[belagavi-apk-url]: https://github.com/Yuvaraj-ui132/Belagavi_Tourism/releases/tag/v1.0.0
[belagavi-code-shield]: https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white
[belagavi-url]: https://github.com/Yuvaraj-ui132/Belagavi_Tourism

[keycockpit-code-shield]: https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white
[keycockpit-url]: https://github.com/Yuvaraj-ui132/KeyCockpit

[soilai-live-shield]: https://img.shields.io/badge/Live_app-059669?style=flat-square
[soilai-live-url]: https://soilai-691b5.web.app/soil-test
[soilai-code-shield]: https://img.shields.io/badge/Code-0b1220?style=flat-square&logo=github&logoColor=white
[soilai-url]: https://github.com/Yuvaraj-ui132/SoilAi
