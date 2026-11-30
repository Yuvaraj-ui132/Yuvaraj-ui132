# Yuvaraj Murkunde

Final-year B.E. Information Science student (Class of 2027, KLS Gogte Institute of Technology, Belagavi) building backend systems in **Node.js** and **Python**, with async job queues, database-backed guarantees, and automated test suites.
Interested in 2026–27 backend and SDE roles focused on reliable APIs, event pipelines, data persistence, and security.

---

## Skills

| Area | Technologies |
| --- | --- |
| **Languages** | Python, JavaScript, Java, C++, C, SQL, Kotlin |
| **Backend & Queues** | Node.js, Express, FastAPI, Flask, BullMQ, Starlette |
| **Databases & Cache** | MongoDB, PostgreSQL (`pgvector`), Redis, Firestore |
| **DevOps, Testing & Tools** | Docker, GitHub Actions, Vitest, Pytest, Git, Linux |

---

## Projects

### [Hookmend](https://github.com/Yuvaraj-ui132/hookmend)
Self-healing webhook gateway that verifies raw-body HMAC signatures, quarantines schema drift, and delivers events at least once.

- **Ingest, dedup & SSRF defense:** Raw-body `HMAC-SHA256` verification (`crypto.timingSafeEqual`), timestamp replay guard, MongoDB compound unique deduplication (`E11000`), BullMQ exponential-backoff retries (`5` attempts), worker reconciliation, and connect-time `undici` DNS pinning with 3xx redirect blocking.
- **Quarantine & schema repair:** Ajv Draft-07 validation isolates schema mismatches into `quarantined`, builds value-free structural diffs (plus optional redacted Gemini synthesis), replays candidates across up to `1,000` quarantined events, and promotes fixes in a MongoDB transaction.
- **Verified checks:** `381` Vitest tests (`34` files) passing locally; `7/7` Docker chaos scenarios passing on commit `dc1bf74` and `7,045/7,045` events delivered (`0` dead) up to `100` RPS on commit `f1a215d`.

**Stack:** `Node.js` · `Express 5` · `MongoDB` · `Redis` · `BullMQ` · `Ajv` · `Undici` · `React 18` · `Vitest` · `Docker`

---

### [AlgoQuest](https://github.com/Yuvaraj-ui132/AlgoQuest)
Full-stack DSA practice platform pairing an in-browser Monaco IDE with a sandboxed async code judge.

- **Practice & execution:** Curated bank of `174` coding problems across `13` DSA topics supporting `5` languages (`C`, `C++17`, `Java`, `Python 3`, `JavaScript`) through Judge0 CE with synchronous sample runs and asynchronous `HTTP 202` hidden-test evaluation.
- **Durable queue & auth:** Dual-mode worker queue (`asyncio.Queue` or PostgreSQL `FOR UPDATE SKIP LOCKED` with leases and orphan recovery), Firebase ID token verification, and `10` req/`60s` per-user token-bucket rate limiting.
- **Tests & CI:** `245` backend pytest cases collected across `14` modules (`5` frontend JS test scripts) plus Ruff linting, `pip-audit`, and Docker build checks in GitHub Actions.

**Stack:** `Python` · `FastAPI` · `PostgreSQL` · `Firestore` · `Firebase Auth` · `Judge0 CE` · `Pytest` · `Docker` · `GitHub Actions`

---

### [Belagavi Tourism](https://github.com/Yuvaraj-ui132/Belagavi_Tourism)
Cross-platform tourism guide (Kotlin Android app and Leaflet PWA) backed by a FastAPI hybrid RAG service.

- **Grounded RAG (`768`-dim):** Combines `pgvector` cosine similarity search over `31` destinations (`gemini-embedding-001`) with a `5s`-timeout Tavily web fallback, then overlays verified database attributes (`place_id`, fees, GPS coordinates) onto Gemini answers.
- **Multi-client API & security:** Shared FastAPI backend serving a Kotlin/Jetpack Compose Android client (`v1.0.0`, `targetSdk 34`) and Cloud Firestore-synced PWA, protected by Firebase JWT verification and PostgreSQL `SELECT ... FOR UPDATE` rate limiting (`20` req/`60s`).
- **Tests:** `102` pytest test functions across `7` backend test modules covering auth, database models, vector search, rate limits, and RAG/web fallback behavior.

**Stack:** `Python` · `FastAPI` · `PostgreSQL` (`pgvector`) · `Firestore` · `Kotlin` · `Jetpack Compose` · `Google Gemini` · `Pytest`

---

Other projects: [KeyCockpit](https://github.com/Yuvaraj-ui132/KeyCockpit) · [SoilAI](https://github.com/Yuvaraj-ui132/SoilAi) · [Customer Segmentation](https://github.com/Yuvaraj-ui132/SCT_ML_2) · [Home Vision](https://github.com/Yuvaraj-ui132/SCT_ML_1) · [Hand Gesture Recognition](https://github.com/Yuvaraj-ui132/Hand-Gesture-Recognition)

---

## Contact

[GitHub](https://github.com/Yuvaraj-ui132) · [LinkedIn](https://www.linkedin.com/in/yuvaraj-murkunde-46a828378) · [yuvarajbmbm@gmail.com](mailto:yuvarajbmbm@gmail.com)
