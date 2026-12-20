# Yuvaraj Murkunde

Final-year B.E. Information Science student at KLS Gogte Institute of Technology, Belagavi (class of 2027). I build backend systems: payment ledgers, reliable webhook delivery, and the tests that prove they work. Looking for a paid 2027 backend / SDE internship or fresher role.

Email: [yuvarajbmbm@gmail.com](mailto:yuvarajbmbm@gmail.com) · LinkedIn: [linkedin.com/in/yuvaraj-murkunde-46a828378](https://www.linkedin.com/in/yuvaraj-murkunde-46a828378)

## Projects

### [LedgerGuard](https://github.com/Yuvaraj-ui132/Ledgerguard)

Java 21, Spring Boot, PostgreSQL double-entry ledger service (`v1.0.1`, 161 tests passing in CI).

- Stores amounts as integer paise (`BIGINT`) and enforces balanced, append-only entries with PostgreSQL triggers and locked row updates.
- Requires approval from a second identity for adjustments and reversals, and records changes in an HMAC-signed audit chain.
- Reconciles settlement CSV files in three passes and publishes events through a transactional outbox (`SKIP LOCKED`) with Kafka or in-memory transport.

Links: [Code](https://github.com/Yuvaraj-ui132/Ledgerguard) · [Architecture](https://github.com/Yuvaraj-ui132/Ledgerguard/blob/main/docs/ARCHITECTURE.md) · [Tag v1.0.1](https://github.com/Yuvaraj-ui132/Ledgerguard/tree/v1.0.1)

### [Hookmend](https://github.com/Yuvaraj-ui132/hookmend)

Node 20, Express, MongoDB, Redis/BullMQ webhook gateway (`v1.0.0`, 472 tests passing across 36 files in CI).

- Verifies incoming HMAC signatures over the raw request bytes with a timestamp check before saving events with deduplication indexes.
- Retries deliveries with exponential backoff via BullMQ, keeps failed events for replay, and quarantines unexpected payload changes for review.
- Blocks unsafe target addresses (SSRF protection), signs outgoing requests, and ships with a React operator dashboard.

Links: [Code](https://github.com/Yuvaraj-ui132/hookmend) · [Architecture](https://github.com/Yuvaraj-ui132/hookmend/blob/master/docs/ARCHITECTURE.md) · [Release v1.0.0](https://github.com/Yuvaraj-ui132/hookmend/releases/tag/v1.0.0)

### [Rayspay](https://github.com/Yuvaraj-ui132/RaysPay)

A test-mode (fake money) payment simulator that connects LedgerGuard (`v1.0.1`) and Hookmend (`v1.0.0`) through a Java payments service, a Node bank simulator, and a live React dashboard (149 tests passing across services in CI).

- Handles payment creation, capture, and two-step refund with idempotency keys, integer paise fees, and PostgreSQL state-transition triggers.
- Sends HMAC-signed callbacks between services and delivers verified webhooks through Hookmend using a `SKIP LOCKED` outbox relay.
- Runs end-to-end in Docker Compose with a live dashboard showing payment states, ledger balances, and verified webhooks.

![Rayspay live dashboard overview](https://raw.githubusercontent.com/Yuvaraj-ui132/RaysPay/main/docs/img/dashboard-overview.png)

Links: [Code](https://github.com/Yuvaraj-ui132/RaysPay) · [Design doc](https://github.com/Yuvaraj-ui132/RaysPay/blob/main/docs/DESIGN.md)

### [AlgoQuest](https://github.com/Yuvaraj-ui132/AlgoQuest)

DSA practice platform with an async code-execution pipeline built with FastAPI, PostgreSQL, and Judge0 (215 tests passed in CI, 30 skipped).

- Returns `HTTP 202` on submit and runs hidden test cases asynchronously in Judge0 sandboxes so long runs do not time out requests.
- Backs jobs with a durable PostgreSQL queue using `FOR UPDATE SKIP LOCKED`, lease heartbeats, and recovery for crashed workers.

Links: [Code](https://github.com/Yuvaraj-ui132/AlgoQuest) · [Live demo](https://algoquest-9aab0.web.app)

## Other projects

- [Belagavi Smart Tourism](https://github.com/Yuvaraj-ui132/Belagavi_Tourism) — Android app and web PWA with a grounded RAG guide ([Live app](https://belagavi-tourism-planner.web.app), [APK v1.0.0](https://github.com/Yuvaraj-ui132/Belagavi_Tourism/releases/tag/v1.0.0)).
- [KeyCockpit](https://github.com/Yuvaraj-ui132/KeyCockpit) — Offline Ed25519 car key and attack simulator using Starlette and SQLite.
- [SoilAI](https://github.com/Yuvaraj-ui132/SoilAi) — Soil compaction and screening web app ([Live app](https://soilai-691b5.web.app/soil-test)).
- Small ML experiments: [Customer Segmentation](https://github.com/Yuvaraj-ui132/SCT_ML_2), [Home Vision](https://github.com/Yuvaraj-ui132/SCT_ML_1), [Hand Gesture Recognition](https://github.com/Yuvaraj-ui132/Hand-Gesture-Recognition).

## Tools I use

- Languages: Java, Python, JavaScript, SQL
- Backend: Spring Boot, Node.js/Express, FastAPI, REST APIs
- Data: PostgreSQL, MongoDB, Redis, BullMQ, Kafka
- Testing and delivery: JUnit, Testcontainers, Vitest, pytest, Docker, GitHub Actions, Git, Linux

## Contact

[yuvarajbmbm@gmail.com](mailto:yuvarajbmbm@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yuvaraj-murkunde-46a828378) · [LeetCode](https://leetcode.com/u/Yuvaraj1718/)
