<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Yuvaraj%20Murkunde&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=Backend%2C%20Distributed%20Systems%20%26%20Applied%20AI&descAlignY=58&descSize=19" alt="Yuvaraj Murkunde, Backend, Distributed Systems and Applied AI Engineer" width="100%">

**Final-year B.E. Information Science · KLS Gogte Institute of Technology, Belagavi · Class of 2027**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Starlette](https://img.shields.io/badge/Starlette-2F4F4F?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>

> [!NOTE]
> 🎯 **Open to work:** 2026–27 Backend, Full-Stack & Applied AI Internships / SDE roles (India or remote)
> 📧 [yuvarajbmbm@gmail.com](mailto:yuvarajbmbm@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/yuvaraj-murkunde-46a828378) · 💻 [LeetCode](https://leetcode.com/u/Yuvaraj1718/)

<div align="center">

[**About**](#-about) · [**Featured Projects**](#-featured-projects) · [**Skills**](#-skills) · [**Contact**](#-contact)

</div>

---

## 👋 About

Hi, I'm Yuvaraj. I'm a final-year Information Science student in Belagavi focused on the parts of software that run behind the screen: async job queues, resilient APIs, databases, cryptographic verification, and automated tests that catch failures before users do.

I build backend systems and applied-AI pipelines in **Python (FastAPI / Starlette)** and **Node.js (Express / BullMQ)** backed by **PostgreSQL (`pgvector`)**, **MongoDB**, and **Redis**, and ship them with integration suites, chaos tests, CI, and Docker.

<div align="center">

| 371 tests + 7/7 chaos | 239 tests | 102 tests | 62 security tests | 774 |
|:---:|:---:|:---:|:---:|:---:|
| Hookmend resilience suite | AlgoQuest API & DB tests | Belagavi RAG backend | KeyCockpit Ed25519 suite | automated tests shipped |

</div>

| Engineering Focus | How I apply it |
|---|---|
| ⚙️ **Reliability & Queues** | durable job queues (`BullMQ`, PostgreSQL `FOR UPDATE SKIP LOCKED`), lease recovery, chaos testing |
| 🔐 **Security & Defense** | timing-safe `HMAC-SHA256`, offline `Ed25519` certs, connect-time DNS pinning (`SSRF`), rate limits |
| 🧪 **Testing & CI** | unit, ASGI/Express integration, and Docker fault-injection suites via GitHub Actions |
| 🤖 **Applied AI** | hybrid RAG (`pgvector`), factual DB grounding, and zero-PII redacted LLM schema proposals |

---

## 🚀 Featured Projects

### 1. Hookmend: self-healing webhook gateway with chaos & SSRF hardening

[![Source](https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/hookmend)
[![CI](https://github.com/Yuvaraj-ui132/hookmend/actions/workflows/ci.yml/badge.svg)](https://github.com/Yuvaraj-ui132/hookmend/actions/workflows/ci.yml)

**The problem:** webhook providers change payload schemas without warning, silently breaking consumers and dropping events under incident pressure. Hookmend absorbs webhooks durably, quarantines drifted payloads, and helps operators repair and replay them safely.

**What I built**
- **Reliable ingestion & queues:** raw-body `HMAC-SHA256` verification (`crypto.timingSafeEqual`), replay window checks, MongoDB compound unique deduplication before HTTP `200`, and fail-fast **BullMQ + Redis** dispatch with orphan-event reconciliation
- **Drift quarantine & safe AI repair:** Ajv Draft-07 validation isolates drifted payloads by deterministic `driftFingerprint`, synthesizes backward-compatible baseline schemas, and optionally requests **Google Gemini** proposals using **structural diffs only** (zero payload values or PII leave the boundary)
- **Human-in-the-loop replay & UI:** React 18 operator dashboard with live **MongoDB ChangeStream SSE** updates, an interactive 4-step **Guided Demo**, in-memory candidate validation replay, and atomic schema promotion + redelivery
- **Downstream SSRF & DNS-rebinding defense:** custom `undici.Agent` connect-time DNS pinning (`isBlockedAddress`) rejects loopback/private/link-local/metadata IPs at socket connect time and blocks HTTP 3xx redirects (`DOWNSTREAM_REDIRECT` / `DOWNSTREAM_BLOCKED`)
- **Verified resilience:** **371 Vitest tests** (`34` files), **7/7 Docker chaos scenarios** (worker `SIGKILL` recovery, Redis downtime/flush recovery, concurrent dedup, downstream 503 retries, AI 429 fallback), and **7,045/7,045 events delivered (0 dead)** in local staged load benchmarks up to 100 RPS

<details>
<summary><b>How Hookmend heals schema drift</b></summary>

1. Ingest API verifies raw-body HMAC signature + timestamp window and inserts event (`E11000` dedup) before returning `200`
2. Worker validates payload against the active JSON Schema; mismatches transition to `quarantined` and enqueue drift analysis
3. Drift analyzer computes structural diff (field paths/types only), builds a deterministic baseline schema, and invokes redacted Gemini synthesis if enabled
4. Operator inspects the diff, tests candidate schema replay against quarantined events in memory, and approves promotion
5. MongoDB transaction swaps the active schema and marks quarantined events `requeue_pending` for at-least-once delivery

</details>

`Node.js` `Express 5` `MongoDB` `Redis` `BullMQ` `Ajv` `Google Gemini` `React 18` `Docker` `Vitest` `GitHub Actions`

---

### 2. AlgoQuest: a DSA practice platform with its own async code judge

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open-2ea44f?style=for-the-badge&logo=googlechrome&logoColor=white)](https://algoquest-9aab0.web.app)
[![Source](https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/AlgoQuest)
[![CI](https://github.com/Yuvaraj-ui132/AlgoQuest/actions/workflows/ci.yml/badge.svg)](https://github.com/Yuvaraj-ui132/AlgoQuest/actions/workflows/ci.yml)

**The problem:** interview preparation splits across problem sheets, local editors, and tracking spreadsheets. AlgoQuest unifies curated problems, an in-browser IDE, sandboxed judging, and analytics in one workflow.

**What I built**
- **Practice workspace:** 174 curated problems across 14 topics with a Monaco editor supporting C, C++17, Java 17, Python 3, and JavaScript
- **Async submission pipeline:** fast **Run** on sample cases plus asynchronous **Submit** (`HTTP 202` + polling) executing hidden server-side suites inside **Judge0 CE** sandboxes
- **Durable PostgreSQL queue:** supports in-memory `asyncio` workers or persistent PostgreSQL queueing using `FOR UPDATE SKIP LOCKED`, lease heartbeats, and crashed-worker orphan recovery
- **Security & quality:** server-side Firebase ID-token verification, token-bucket rate limiting (`10/min`), **239 pytest tests** across 13 modules (including PostgreSQL integration), Ruff linting, Docker Compose, and GitHub Actions CI

<details>
<summary><b>How a submission flows</b></summary>

1. Browser submits code with a Firebase ID token; FastAPI verifies auth and rate limit
2. Job enters the queue and API responds immediately with `202` + `job_id`
3. Worker acquires a leased job (`FOR UPDATE SKIP LOCKED`), invokes Judge0 CE against hidden test cases, and records verdicts/runtime/memory
4. Client polls `GET /api/submissions/{job_id}` and updates progress metrics

</details>

`Python` `FastAPI` `PostgreSQL` `Firebase Auth` `Judge0 CE` `Docker` `GitHub Actions` `Vanilla JS`

---

### 3. Belagavi Smart Tourism: Android app & PWA with a grounded RAG guide

[![Live Web App](https://img.shields.io/badge/Live_Web_App-Open-2ea44f?style=for-the-badge&logo=googlechrome&logoColor=white)](https://belagavi-tourism-planner.web.app)
[![Android APK](https://img.shields.io/badge/Android_APK-v1.0.0-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Yuvaraj-ui132/Belagavi_Tourism/releases/tag/v1.0.0)
[![Source](https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/Belagavi_Tourism)

**The problem:** generic AI chatbots hallucinate travel fees, coordinates, and seasonal accessibility. This platform pairs verified PostgreSQL data with hybrid semantic + live web retrieval.

**What I built**
- **Two clients, one FastAPI backend:** native Android client (`Kotlin`, Jetpack Compose, Material 3, MVVM, Hilt, Retrofit) plus an offline-capable PWA with Leaflet GIS maps across 31 curated destinations
- **Hybrid RAG with factual grounding:** routes queries concurrently between **pgvector** cosine search (768-dim Gemini embeddings) and **Tavily** live web research (5s timeout fallback), then deterministically re-inserts verified database fees, coordinates, and durations
- **Security, sync & quality:** Firestore real-time trip/budget/wishlist sync, server-side Firebase auth, PostgreSQL row-lock rate limiting (`20 req/min`), signed R8-minified APK (`v1.0.0`), and **102 backend tests**

<details>
<summary><b>How the AI guide grounds answers</b></summary>

1. Verifies Firebase ID token and PostgreSQL rate limit (greetings fast-path skips LLM calls)
2. Routes between 768-dim `pgvector` semantic lookup and Tavily live web search
3. Prompts Gemini under strict grounding instructions, then overlays verified DB attributes before returning JSON

</details>

`Kotlin` `Jetpack Compose` `FastAPI` `PostgreSQL + pgvector` `Google Gemini` `Tavily` `Firestore` `Vercel`

---

### 4. KeyCockpit: offline digital car key & cryptographic attack simulator

[![Source](https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Yuvaraj-ui132/KeyCockpit)
[![Tests](https://github.com/Yuvaraj-ui132/KeyCockpit/actions/workflows/tests.yml/badge.svg)](https://github.com/Yuvaraj-ui132/KeyCockpit/actions/workflows/tests.yml)

**The problem:** digital vehicle keys must authenticate commands and enforce permissions even when a car has zero cellular connectivity (e.g., underground garages), while defending against replay, relay, forged certs, and stale revocations.

**What I built**
- **Offline Ed25519 ECU verification:** simulated Car ECU (`car.py`) holds **only the issuer public key** and runs an ordered **11-step verification pipeline** locally without calling any backend server
- **Cryptographic protocol & RBAC:** one-time challenge/response nonces, 150ms response-time relay defense, signed role-scoped certificates (`owner`, `guest`, `valet` with enforced expiry caps), and monotonically versioned signed revocation lists (`online`/`offline` sync simulation)
- **Interactive Attack Lab & Cockpit:** Starlette ASGI backend + SQLite + single-file HTML/CSS/JS dashboard simulating 12 real security failure modes (`unknown_challenge`, `too_slow`, `bad_certificate`, `bad_signature`, `revoked`, `in_use`, session hijack)
- **Clean & tested:** **62 tests** (`38` unit/security tests in `test_car.py` + `24` ASGI end-to-end tests in `test_api.py`) passing in GitHub Actions CI with only 3 Python dependencies

<details>
<summary><b>How offline key verification works</b></summary>

1. Owner enrolls a phone's Ed25519 public key and issues a signed short-lived role certificate (`issuer.py`)
2. Phone requests a one-time `{ challenge_id, nonce }` from the Car ECU and signs `{ v, vehicle_id, challenge_id, nonce, key_id, command }`
3. ECU verifies timing (<150ms), issuer signature, vehicle binding, validity window, monotonic revocation list, phone signature, role permissions, and active engine lock

</details>

`Python` `Starlette` `Uvicorn` `Ed25519` `SQLite` `Vanilla JS` `pytest / unittest` `GitHub Actions`

---

## 🛠️ Skills

| Area | Technologies |
|---|---|
| **Languages** | Python, JavaScript, SQL, Kotlin, Java, C++, C |
| **Backend & Queues** | FastAPI, Node.js, Express 5, Starlette, Flask, BullMQ, asyncio, REST APIs, SSE |
| **Databases & Search** | PostgreSQL (`pgvector`), MongoDB (Replica Set / ChangeStreams), Redis, SQLite, Cloud Firestore |
| **Security & Reliability** | `HMAC-SHA256`, `Ed25519`, Firebase Auth, Rate Limiting, SSRF DNS Pinning, Chaos & Load Testing |
| **Applied AI** | RAG, Semantic Vector Search, Google Gemini (Structured Output), Zero-PII Prompt Redaction |
| **Frontend & Mobile** | React 18, Vite, Android (Jetpack Compose / MVVM / Hilt), PWA, HTML/CSS |
| **DevOps & Testing** | Docker & Compose, GitHub Actions CI, Pytest, Vitest, Git, Linux |
| **CS Core** | Data Structures & Algorithms, OOP, DBMS, Operating Systems, Computer Networks |

<details>
<summary><b>Other live apps & ML experiments</b></summary>

- **[SoilAI Cloud Lab](https://github.com/Yuvaraj-ui132/SoilAi)** ([Live Demo](https://soilai-691b5.web.app/soil-test)) — Geotechnical Proctor compaction & soil screening web app (`Python`, `Flask`, `NumPy`, `Pydantic`, `Chart.js`, `Firebase`, `Docker`)
- **[Customer Segmentation Dashboard](https://github.com/Yuvaraj-ui132/SCT_ML_2)** — K-Means clustering with PCA, Streamlit
- **[Home Vision](https://github.com/Yuvaraj-ui132/SCT_ML_1)** — Real estate price regression, Streamlit
- **[Hand Gesture Recognition](https://github.com/Yuvaraj-ui132/Hand-Gesture-Recognition)** — OpenCV landmark detection

</details>

---

## 📬 Contact

<div align="center">

[![Email](https://img.shields.io/badge/Email-yuvarajbmbm@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yuvarajbmbm@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yuvaraj-murkunde-46a828378)
[![LeetCode](https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/Yuvaraj1718/)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=100&section=footer" width="100%" alt="">

</div>
