# screen shoot

![alt text](image.png)

![alt text](image-1.png)

![alt text](image-2.png)

![alt text](image-3.png)

![alt text](image-4.png)

![alt text](image-5.png)

![alt text](image-6.png)

![alt text](image-7.png)

![alt text](image-8.png)

![alt text](image-9.png)

![alt text](image-10.png)




# VIDEO

## Demo Video

[![Demo MedDoc AI](https://img.youtube.com/vi/vF3jJhrV39U/maxresdefault.jpg)](https://www.youtube.com/watch?v=vF3jJhrV39U)



# ===============================================================================================================

# ENGLISH LANGUAGE

# RAG-AI-Application — Document Assistant

RAG-AI-Application : upload documents (PDF/images), OCR + PII masking (UU PDP),
**Chat RAG with page citations (LLM-only)**, claim extraction + arithmetic verification
(human-in-the-loop), and an LLM metrics dashboard.

> © 2026 **Hendy, S.Kom.** 

---

## Table of Contents

1. [Features](#features)
2. [Architecture](#architecture)
3. [Project Structure](#project-structure)
4. [Tech Stack](#tech-stack)
5. [Prerequisites](#prerequisites)
6. [Running (Docker — full stack)](#running-docker--full-stack)
7. [Running (dev, no Docker)](#running-dev-no-docker)
8. [LLM Configuration](#llm-configuration)
9. [Demo Accounts & Roles](#demo-accounts--roles)
10. [Document Types](#document-types)
11. [API Endpoints](#api-endpoints)
12. [Main Workflows](#main-workflows)
13. [Testing](#testing)
14. [Troubleshooting](#troubleshooting)

---

## Features

| Module | Description |
|---|---|
| **Auth & Roles** | JWT access + refresh, per-role route guards (`admin`, `staff`, `auditor`), rate limit & body limit. |
| **Documents** | Drag-drop upload (PDF/images), automatic ingestion queue, status `PENDING → PROCESSING → READY / FAILED`, detail + page preview, reprocess, delete. |
| **OCR + PII Masking** | Digital PDFs read directly via PyMuPDF; scans/images use Tesseract (RapidOCR ONNX fallback). NIK, MRN, names, phones, emails, policy numbers are masked. |
| **Chat RAG** | Q&A over document content. Hybrid retrieval (semantic cosine + BM25-like keyword, pgvector HNSW on Postgres) → **LLM required** → answers with `[Hal. N]` citations + source PDF page viewer. **SSE** streaming (`meta → token → citations → done`). |
| **Claims** | Claim item extraction (deterministic regex), arithmetic validation (`total = Σ items`), HITL review (`VERIFY` / `REJECT`), Excel export. |
| **Metrics** | Latency, token usage, provider distribution (cloud vs Ollama), cache hits, audit history (Recharts). |
| **Document Types Master** | CRUD for document types (`admin` only), supports custom codes without migrations. |
| **Audit Log** | Every meaningful action is recorded for UU PDP compliance. |
| **GraphQL (optional)** | `/graphql` endpoint (Strawberry) when `GRAPHQL_ENABLED=true`. |

---

## Architecture

```
Browser ─► Nginx (frontend container)
             ├─ /            → React static build (Vite + TS + Bootstrap 5)
             └─ /api/*       → FastAPI backend
                                  ├─ PostgreSQL 16 + pgvector (HNSW) + full-text hybrid search
                                  ├─ Redis 7 (cache + Celery broker)
                                  ├─ MinIO (private bucket, object storage; dev: local disk)
                                  ├─ Celery worker: OCR → PII masking → chunk → embedding
                                  └─ LLM router: cloud (Gemini/OpenAI) or local Ollama
                                       Policy Gate: `confidential` documents → Ollama only
```

- **Chat RAG has no extractive fallback.** Answers come only from the LLM. If no LLM is
  configured, `POST /chat` returns `503` and `/chat/stream` emits an `error` SSE event with:
  `LLM belum terkonfigurasi. Isi salah satu di backend/.env lalu restart backend: OLLAMA_BASE_URL (lokal), GEMINI_API_KEY, atau OPENAI_API_KEY.`
- The backend also runs **without Docker** (fallback: SQLite, ThreadPoolExecutor, in-memory
  cache, local disk storage) for dev & test.

---

## Project Structure

```
MedDoc AI/
├─ backend/
│  ├─ app/
│  │  ├─ api/v1/        auth, documents, document_types, chat (SSE stream), claims (+Excel export), metrics, health
│  │  ├─ api/graphql/   optional GraphQL (Strawberry, GRAPHQL_ENABLED=true)
│  │  ├─ core/          config, security (JWT + Argon2), middleware (rate limit, body limit, audit)
│  │  ├─ services/      ai_agent (LangGraph + function calling), rag_service, retriever, embeddings,
│  │  │                 llm_router (retry + circuit breaker), claim_service, pii_masker (regex+Presidio),
│  │  │                 ingest, ocr_engine (PyMuPDF → Tesseract → RapidOCR), storage (local/MinIO),
│  │  │                 pg (pgvector), cache, jobs, audit_service, doc_types, lab_extract
│  │  ├─ workers/       celery_app.py (task `process_document_pipeline`)
│  │  └─ static/        inline fallback UI at `/`
│  ├─ tests/            41 tests (pytest, offline; in-process fake LLM)
│  ├─ Dockerfile
│  ├─ .env.example
│  └─ requirements.txt
├─ frontend/
│  ├─ src/
│  │  ├─ app/           App.tsx (router, QueryClient), layout/AppShell (sidebar)
│  │  ├─ features/
│  │  │  ├─ auth/       LoginPage, AuthContext, guards (RequireAuth, RequireRole)
│  │  │  ├─ documents/  drag-drop upload, list, OCR status badge, detail + page preview
│  │  │  ├─ document-types/  Document types master (admin)
│  │  │  ├─ chat-rag/   SSE streaming chat + PdfCitationViewer (renders source page)
│  │  │  ├─ claims/     HITL review/approve, edit line items, Excel export
│  │  │  └─ metrics/    latency, token usage, cloud vs Ollama ratio, cache hits
│  │  ├─ shared/        api/client.ts (JWT refresh interceptor), endpoints.ts, sse.ts, ui/
│  │  └─ types/api.ts   TS types kept in sync with Pydantic schemas
│  ├─ nginx.conf        static + /api reverse proxy
│  └─ Dockerfile
├─ docker-compose.yml
└─ .env.example
```

---

## Tech Stack

**Backend** — FastAPI 0.115, SQLAlchemy 2.0, Pydantic v2, PyJWT, Argon2, PostgreSQL 16 + pgvector,
Redis 7, Celery 5.4, MinIO, PyMuPDF, Tesseract / RapidOCR, openpyxl, httpx, pytest.
Optional: Strawberry GraphQL, Presidio.

**Frontend** — React 19, TypeScript, Vite, **Bootstrap 5 + Bootstrap Icons** (blue & white theme,
sidebar, no Tailwind), React Router 7, TanStack Query, Recharts.

---

## Prerequisites

- **Docker Desktop** (for the full stack), or
- **Python 3.11+**, **Node.js 20+**, and (optional) **Tesseract OCR** for local dev.
- **Ollama** if you want local Chat RAG: `https://ollama.com`, then `ollama pull qwen2.5-coder:7b`.

Copy the example env files and adjust:

```bash
# root (docker compose) — optional, every value has a default
cp .env.example .env

# backend (local dev)
cp backend/.env.example backend/.env
```

**Required in production:** change `JWT_SECRET` (min. 32 random characters).

---

## Running (Docker — full stack)

```bash
docker compose up -d --build
```

| Service | URL |
|---|---|
| UI (Nginx) | http://localhost:8080 |
| Swagger API | http://localhost:8000/docs |
| MinIO Console | http://localhost:9001 (`minioadmin` / `minioadmin`) |
| PostgreSQL | `localhost:5432` (`meddoc` / `meddoc`) |

In Docker, backend & worker share a disk volume (`appstorage`) so the worker can read files
uploaded through the API. Ollama on the Windows host is reachable via
`host.docker.internal:11434`.

Check status & logs:

```bash
docker compose ps
docker compose logs -f backend worker
```

> **Important:** after changing backend code, rebuild **both** services — `backend` and `worker`.
> The worker runs the ingestion pipeline (OCR → masking → chunk → embedding), so a worker still
> running an old image can make documents end up `FAILED` even when the API is already updated:
> ```bash
> docker compose build backend worker
> docker compose up -d backend worker
> ```

---

## Running (dev, no Docker)

The backend runs without Redis/Postgres/MinIO (SQLite, ThreadPoolExecutor, in-memory cache,
local storage fallbacks).

### Backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
# edit .env → DATABASE_URL=sqlite:///./meddoc.db, REDIS_URL=, STORAGE_BACKEND=local
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

- API: http://127.0.0.1:8000/api/v1
- Swagger: http://127.0.0.1:8000/docs
- Health: http://127.0.0.1:8000/api/v1/health (shows active `llm_providers`)

### Frontend

```bash
cd frontend
npm install
npm run dev
```

- UI: http://127.0.0.1:5173 (Vite proxies `/api` to `http://127.0.0.1:8000`)
- Production build: `npm run build` (output in `frontend/dist`)

---

## LLM Configuration

Fill in **one** of the following in `backend/.env` (dev) or the root `.env` (Docker), then restart
the backend:

| Provider | Variables | Notes |
|---|---|---|
| **Ollama (local)** | `OLLAMA_BASE_URL=http://127.0.0.1:11434`<br>`OLLAMA_MODEL=qwen2.5-coder:7b` | No API key; required for `confidential` documents (Policy Gate). |
| **Gemini** | `GEMINI_API_KEY=...`<br>`GEMINI_MODEL=gemini-1.5-flash` | Cloud, for non-confidential documents (text already masked). |
| **OpenAI** | `OPENAI_API_KEY=...`<br>`OPENAI_MODEL=gpt-4o-mini`<br>`OPENAI_BASE_URL=https://api.openai.com/v1` | Cloud. |

Key notes:

- **Recommended local model: `qwen2.5-coder:7b`.** With Ollama, `qwen3:4b` still emits long
  chain-of-thought (even with `think:false`), so answers get truncated (`done_reason=length`)
  before the list is complete.
- **Policy Gate:** documents marked confidential are always answered by Ollama (data never leaves
  to the cloud).
- **Circuit breaker & retry** per provider are tuned via `LLM_TIMEOUT_SECONDS`,
  `LLM_MAX_RETRIES`, `LLM_CIRCUIT_FAILURES`, `LLM_CIRCUIT_COOLDOWN_SECONDS`.
- **Optional semantic embeddings:** set `OLLAMA_EMBED_MODEL=bge-m3` if the embedding model is
  available in Ollama; empty = hashed bag-of-words (fast).
- With no active provider: Chat RAG returns `503` / SSE `error`; claims & documents still work.

---

## Demo Accounts & Roles

Seeded automatically when `ENVIRONMENT` ≠ `test`:

| Email | Password | Role |
|---|---|---|
| `admin@meddoc.dev` | `admin12345` | `admin` |
| `staff@meddoc.dev` | `staff12345` | `staff` |
| `auditor@meddoc.dev` | `auditor12345` | `auditor` |

Permissions:

- `admin` — everything, including Document Types Master & user list.
- `staff` — upload documents, chat, extract & verify claims.
- `auditor` — read metrics & audit log (read-only).

---

## Document Types

Default seeds (can be added/edited via Document Types Master, `admin` only):

| Label | Code | Description |
|---|---|---|
| Rekam medis | `medical_record` | Patient medical record summary |
| Invoice / klaim | `claim` | Invoice or insurance claim |
| Hasil laboratorium | `lab_result` | Laboratory test report |
| Resep obat | `prescription` | Prescription / medication list |
| Mutasi rekening | `bank_statement` | Bank statement / account mutation |
| Lainnya | `other` | Other documents outside the categories above |

---

## API Endpoints

Prefix: `/api/v1`

### Auth — `/auth`
| Method | Path | Description |
|---|---|---|
| POST | `/auth/login` | Login (JSON) → `access_token` + `refresh_token` |
| POST | `/auth/refresh` | Renew tokens |
| GET | `/auth/me` | Current user profile |
| POST | `/auth/register` | Register a user |
| GET | `/auth/users` | List users (`admin`, `auditor`) |

### Documents — `/documents`
| Method | Path | Description |
|---|---|---|
| POST | `/documents` | Upload document (multipart, `202`) → async ingestion |
| GET | `/documents` | List documents |
| GET | `/documents/{id}` | Document detail |
| GET | `/documents/{id}/chunks` | Extracted chunks + embeddings |
| POST | `/documents/{id}/reprocess` | Re-run the pipeline |
| GET | `/documents/{id}/file` | Original file (PDF) |
| GET | `/documents/{id}/pages/{n}` | Render a page as an image |
| DELETE | `/documents/{id}` | Delete document |

### Document Types — `/document-types`
| Method | Path | Description |
|---|---|---|
| GET | `/document-types` | List types (any logged-in user) |
| POST | `/document-types` | Create (`admin`) |
| PATCH | `/document-types/{id}` | Update (`admin`) |
| DELETE | `/document-types/{id}` | Delete (`admin`) |

### Chat RAG — `/chat`
| Method | Path | Description |
|---|---|---|
| POST | `/chat` | JSON Q&A → `answer`, `citations[]`, `provider`, `cached` |
| POST | `/chat/stream` | SSE: `event: meta \| token \| citations \| done \| error` |

### Claims — `/claims`
| Method | Path | Description |
|---|---|---|
| POST | `/claims/extract` | Extract claim from document (`201`, `DRAFT`) |
| GET | `/claims` | List claims |
| GET | `/claims/{id}` | Claim detail + items |
| POST | `/claims/{id}/verify` | HITL: `{"action": "VERIFY" \| "REJECT"}` |
| GET | `/claims/export/excel` | Export claims to `.xlsx` |

### Metrics & Health
| Method | Path | Description |
|---|---|---|
| GET | `/metrics/summary` | Latency, token, provider, cache-hit summary |
| GET | `/audit` | Audit log (`admin`, `auditor`) |
| GET | `/health` | Service status + active `llm_providers` |

---

## Main Workflows

1. **Upload** — drag-drop a PDF/image on the *Documents* page → document is created as `PENDING`
   and an ingestion job is dispatched (Celery in Docker, ThreadPoolExecutor in dev).
2. **Ingestion** — `extract_pages` (PyMuPDF first; if no text → Tesseract → RapidOCR) →
   `mask_text` (PII) → `chunk_text` (700 / overlap 100) → `embed_text` → `DocumentChunk`.
   Status becomes `READY` (or `FAILED` + error message).
3. **Chat RAG** — question → cache → hybrid `retrieve` (`top_k=8`) → prompt with numbered
   `<document_context>` `[Hal. N]` → LLM → answer + citations → `LlmUsageLog`.
   The UI streams the answer and can open the source PDF page for each citation.
4. **Claims** — `POST /claims/extract` → items + `computed_total` + `arithmetic_ok` → reviewer
   `VERIFY`/`REJECT` → Excel export.
5. **Metrics** — LLM usage summary & audit log for monitoring.

---

## Testing

```powershell
cd backend
.\.venv\Scripts\python.exe -X utf8 -m pytest -q
```

- **41 tests** (offline, no LLM/Redis/Postgres/MinIO).
- `tests/conftest.py` installs an **in-process fake LLM** (`tests/fake_llm.py`, mocks Ollama
  `/api/chat` & `/api/tags`) so tests never touch a real Ollama.
- Coverage: auth, upload + ingestion, chat JSON & SSE, `503` when LLM is not configured,
  claims + Excel export, metrics, rate limit `429`, body limit `413`, PII masker, hybrid search
  SQLite fallback, agent tool-calling + Policy Gate, optional GraphQL.
- Frontend: `npm run lint` (oxlint), `npm run build` (tsc + vite).

```bash
cd frontend
npm run build
```

---

## Troubleshooting

| Symptom | Cause & Fix |
|---|---|
| Document `FAILED` with `could not convert string to float: '[0.14...]'` | Worker is running an old image (embedding sent as string to pgvector). Rebuild & recreate the worker: `docker compose build worker && docker compose up -d worker`, then `POST /documents/{id}/reprocess`. |
| Chat `503` "LLM belum terkonfigurasi" | No provider configured. Set `OLLAMA_BASE_URL` (and run `ollama serve` + `ollama pull qwen2.5-coder:7b`) or `GEMINI_API_KEY` / `OPENAI_API_KEY` in `.env`, restart the backend. Check `GET /api/v1/health` → `llm_providers`. |
| Answer truncated / contains thinking process | `qwen3:4b` produces long chain-of-thought. Switch to `OLLAMA_MODEL=qwen2.5-coder:7b`. |
| Lab list incomplete | Retrieval lacking context; ensure `top_k=8` in `rag_service.answer_question` and the document is `READY`. |
| Scanned OCR empty | Tesseract not installed → automatically falls back to RapidOCR (ONNX). Set `OCR_LANGUAGES=eng+ind` if the Indonesian language pack is installed. |
| Upload `413` | Exceeds `MAX_UPLOAD_MB` (default 25) / `MAX_REQUEST_BYTES` (default 40 MiB). |
| Upload `429` | Per-IP rate limit (`RATE_LIMIT_REQUESTS` / `RATE_LIMIT_WINDOW_SECONDS`). |
| Repeated `401` | Token expired; the frontend client refreshes automatically via `/auth/refresh`. Make sure `JWT_SECRET` is consistent. |
| `ollama` unreachable from Docker | On Docker Desktop use `OLLAMA_BASE_URL=http://host.docker.internal:11434` (compose default) and ensure Ollama listens on `0.0.0.0` / `OLLAMA_HOST`. |

---

*RAG-AI-Application — built by Hendy, S.Kom.*

---
---


# ===========================================================================================================================

# BAHASA INDONESIA

# RAG-AI-Application — Asisten Dokumen

RAG-AI-Application : upload dokumen (PDF/gambar), OCR + masking PII (UU PDP),
**Chat RAG dengan sitasi halaman (LLM-only)**, ekstraksi klaim + verifikasi aritmatika
(human-in-the-loop), dan dashboard metrik LLM.

> © 2026 **Hendy, S.Kom.**

---

## Daftar Isi

1. [Fitur](#fitur)
2. [Arsitektur](#arsitektur)
3. [Struktur Proyek](#struktur-proyek)
4. [Teknologi](#teknologi)
5. [Persiapan](#persiapan)
6. [Menjalankan (Docker — full stack)](#menjalankan-docker--full-stack)
7. [Menjalankan (dev, tanpa Docker)](#menjalankan-dev-tanpa-docker)
8. [Konfigurasi LLM](#konfigurasi-llm)
9. [Akun Demo & Role](#akun-demo--role)
10. [Jenis Dokumen](#jenis-dokumen)
11. [Daftar Endpoint API](#daftar-endpoint-api)
12. [Alur Kerja Utama](#alur-kerja-utama)
13. [Testing](#testing)
14. [Troubleshooting](#troubleshooting)

---

## Fitur

| Modul | Deskripsi |
|---|---|
| **Auth & Role** | JWT access + refresh, guard route per role (`admin`, `staff`, `auditor`), rate limit & body limit. |
| **Dokumen** | Upload drag-drop (PDF/gambar), antrean ingestion otomatis, status `PENDING → PROCESSING → READY / FAILED`, detail + preview halaman, reprocess, hapus. |
| **OCR + PII Masking** | PDF digital dibaca langsung via PyMuPDF; scan/gambar memakai Tesseract (fallback RapidOCR ONNX). NIK, MRN, nama, telepon, email, nomor polis dimasking. |
| **Chat RAG** | Tanya-jawab atas isi dokumen. Hybrid retrieval (semantic cosine + BM25-like keyword, pgvector HNSW di Postgres) → **wajib LLM** → jawaban dengan sitasi `[Hal. N]` + viewer halaman PDF sumber. Streaming **SSE** (`meta → token → citations → done`). |
| **Klaim** | Ekstraksi item klaim (regex deterministik), validasi aritmatika (`total = Σ item`), review HITL (`VERIFY` / `REJECT`), export Excel. |
| **Metrik** | Latency, pemakaian token, distribusi provider (cloud vs Ollama), cache hit, riwayat audit (Recharts). |
| **Master Jenis Dokumen** | CRUD jenis dokumen (khusus `admin`), mendukung kode kustom tanpa migrasi. |
| **Audit Log** | Semua aksi penting dicatat untuk kepatuhan UU PDP. |
| **GraphQL (opsional)** | Endpoint `/graphql` (Strawberry) bila `GRAPHQL_ENABLED=true`. |

---

## Arsitektur

```
Browser ─► Nginx (frontend container)
             ├─ /            → React static build (Vite + TS + Bootstrap 5)
             └─ /api/*       → FastAPI backend
                                  ├─ PostgreSQL 16 + pgvector (HNSW) + full-text hybrid search
                                  ├─ Redis 7 (cache + Celery broker)
                                  ├─ MinIO (private bucket, object storage; dev: disk lokal)
                                  ├─ Celery worker: OCR → PII masking → chunk → embedding
                                  └─ LLM router: cloud (Gemini/OpenAI) atau Ollama lokal
                                       Policy Gate: dokumen `confidential` → Ollama saja
```

- **Chat RAG tidak punya fallback ekstraktif.** Jawaban hanya berasal dari LLM. Jika tidak ada
  LLM terkonfigurasi, `POST /chat` mengembalikan `503` dan `/chat/stream` mengirim event
  `error` dengan pesan:
  `LLM belum terkonfigurasi. Isi salah satu di backend/.env lalu restart backend: OLLAMA_BASE_URL (lokal), GEMINI_API_KEY, atau OPENAI_API_KEY.`
- Backend tetap jalan **tanpa Docker** (fallback: SQLite, ThreadPoolExecutor, cache memori,
  storage disk lokal) untuk dev & test.

---

## Struktur Proyek

```
MedDoc AI/
├─ backend/
│  ├─ app/
│  │  ├─ api/v1/        auth, documents, document_types, chat (SSE stream), claims (+export Excel), metrics, health
│  │  ├─ api/graphql/   GraphQL opsional (Strawberry, GRAPHQL_ENABLED=true)
│  │  ├─ core/          config, security (JWT + Argon2), middleware (rate limit, body limit, audit)
│  │  ├─ services/      ai_agent (LangGraph + function calling), rag_service, retriever, embeddings,
│  │  │                 llm_router (retry + circuit breaker), claim_service, pii_masker (regex+Presidio),
│  │  │                 ingest, ocr_engine (PyMuPDF → Tesseract → RapidOCR), storage (local/MinIO),
│  │  │                 pg (pgvector), cache, jobs, audit_service, doc_types, lab_extract
│  │  ├─ workers/       celery_app.py (task `process_document_pipeline`)
│  │  └─ static/        UI fallback inline di `/`
│  ├─ tests/            41 test (pytest, offline; fake LLM in-process)
│  ├─ Dockerfile
│  ├─ .env.example
│  └─ requirements.txt
├─ frontend/
│  ├─ src/
│  │  ├─ app/           App.tsx (router, QueryClient), layout/AppShell (sidebar)
│  │  ├─ features/
│  │  │  ├─ auth/       LoginPage, AuthContext, guards (RequireAuth, RequireRole)
│  │  │  ├─ documents/  drag-drop upload, list, status badge OCR, detail + preview halaman
│  │  │  ├─ document-types/  Master jenis dokumen (admin)
│  │  │  ├─ chat-rag/   SSE streaming chat + PdfCitationViewer (render halaman sumber)
│  │  │  ├─ claims/     HITL review/approve, edit line item, export Excel
│  │  │  └─ metrics/    latency, token usage, rasio cloud vs Ollama, cache hit
│  │  ├─ shared/        api/client.ts (JWT refresh interceptor), endpoints.ts, sse.ts, ui/
│  │  └─ types/api.ts   tipe TS sinkron dengan schema Pydantic
│  ├─ nginx.conf        static + reverse proxy /api
│  └─ Dockerfile
├─ docker-compose.yml
└─ .env.example
```

---

## Teknologi

**Backend** — FastAPI 0.115, SQLAlchemy 2.0, Pydantic v2, PyJWT, Argon2, PostgreSQL 16 + pgvector,
Redis 7, Celery 5.4, MinIO, PyMuPDF, Tesseract / RapidOCR, openpyxl, httpx, pytest.
Opsional: Strawberry GraphQL, Presidio.

**Frontend** — React 19, TypeScript, Vite, **Bootstrap 5 + Bootstrap Icons** (tema biru & putih,
sidebar, tanpa Tailwind), React Router 7, TanStack Query, Recharts.

---

## Persiapan

- **Docker Desktop** (untuk stack penuh), atau
- **Python 3.11+**, **Node.js 20+**, dan (opsional) **Tesseract OCR** untuk dev lokal.
- **Ollama** bila ingin Chat RAG lokal: `https://ollama.com`, lalu `ollama pull qwen2.5-coder:7b`.

Salin contoh env lalu sesuaikan:

```bash
# root (docker compose) — opsional, semua nilai punya default
cp .env.example .env

# backend (dev lokal)
cp backend/.env.example backend/.env
```

**Wajib di production:** ganti `JWT_SECRET` (min. 32 karakter acak).

---

## Menjalankan (Docker — full stack)

```bash
docker compose up -d --build
```

| Layanan | URL |
|---|---|
| UI (Nginx) | http://localhost:8080 |
| Swagger API | http://localhost:8000/docs |
| MinIO Console | http://localhost:9001 (`minioadmin` / `minioadmin`) |
| PostgreSQL | `localhost:5432` (`meddoc` / `meddoc`) |

Di Docker, backend & worker memakai volume disk bersama (`appstorage`) agar worker bisa
membaca file yang diupload lewat API. Ollama di host Windows dijangkau via
`host.docker.internal:11434`.

Cek status & log:

```bash
docker compose ps
docker compose logs -f backend worker
```

> **Penting:** setelah mengubah kode backend, rebuild **kedua** service — `backend` dan `worker`.
> Worker menjalankan pipeline ingestion (OCR → masking → chunk → embedding), jadi worker yang
> masih memakai image lama bisa membuat dokumen `FAILED` walaupun API-nya sudah baru:
> ```bash
> docker compose build backend worker
> docker compose up -d backend worker
> ```

---

## Menjalankan (dev, tanpa Docker)

Backend bisa jalan tanpa Redis/Postgres/MinIO (fallback SQLite, ThreadPoolExecutor, cache memori,
storage lokal).

### Backend

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
# edit .env → DATABASE_URL=sqlite:///./meddoc.db, REDIS_URL=, STORAGE_BACKEND=local
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

- API: http://127.0.0.1:8000/api/v1
- Swagger: http://127.0.0.1:8000/docs
- Health: http://127.0.0.1:8000/api/v1/health (menampilkan `llm_providers` yang aktif)

### Frontend

```bash
cd frontend
npm install
npm run dev
```

- UI: http://127.0.0.1:5173 (Vite mem-proxy `/api` ke `http://127.0.0.1:8000`)
- Build produksi: `npm run build` (output di `frontend/dist`)

---

## Konfigurasi LLM

Isi **salah satu** di `backend/.env` (dev) atau `.env` root (Docker), lalu restart backend:

| Provider | Variabel | Catatan |
|---|---|---|
| **Ollama (lokal)** | `OLLAMA_BASE_URL=http://127.0.0.1:11434`<br>`OLLAMA_MODEL=qwen2.5-coder:7b` | Tanpa API key; wajib untuk dokumen `confidential` (Policy Gate). |
| **Gemini** | `GEMINI_API_KEY=...`<br>`GEMINI_MODEL=gemini-1.5-flash` | Cloud, untuk dokumen non-rahasia (teks sudah dimasking). |
| **OpenAI** | `OPENAI_API_KEY=...`<br>`OPENAI_MODEL=gpt-4o-mini`<br>`OPENAI_BASE_URL=https://api.openai.com/v1` | Cloud. |

Catatan penting:

- **Model rekomendasi lokal: `qwen2.5-coder:7b`.** Model `qwen3:4b` dengan Ollama masih
  mengeluarkan *chain-of-thought* panjang (walau `think:false`) sehingga jawaban terpotong
  (`done_reason=length`) sebelum daftar selesai.
- **Policy Gate:** dokumen berlabel rahasia selalu dijawab Ollama (data tidak keluar ke cloud).
- **Circuit breaker & retry** per provider diatur oleh `LLM_TIMEOUT_SECONDS`,
  `LLM_MAX_RETRIES`, `LLM_CIRCUIT_FAILURES`, `LLM_CIRCUIT_COOLDOWN_SECONDS`.
- **Embedding semantik opsional:** `OLLAMA_EMBED_MODEL=bge-m3` diisi bila model embedding
  tersedia di Ollama; kosong = hashed bag-of-words (cepat).
- Tanpa provider aktif: Chat RAG mengembalikan `503` / SSE `error`; klaim & dokumen tetap jalan.

---

## Akun Demo & Role

Seed otomatis saat `ENVIRONMENT` ≠ `test`:

| Email | Password | Role |
|---|---|---|
| `admin@meddoc.dev` | `admin12345` | `admin` |
| `staff@meddoc.dev` | `staff12345` | `staff` |
| `auditor@meddoc.dev` | `auditor12345` | `auditor` |

Hak akses:

- `admin` — semua fitur, termasuk Master Jenis Dokumen & daftar user.
- `staff` — upload dokumen, chat, ekstraksi & verifikasi klaim.
- `auditor` — baca metrik & audit log (read-only).

---

## Jenis Dokumen

Seed default (bisa ditambah/diubah lewat Master Jenis Dokumen, khusus `admin`):

| Label | Kode | Deskripsi |
|---|---|---|
| Rekam medis | `medical_record` | Rekap rekam medis pasien |
| Invoice / klaim | `claim` | Invoice atau klaim asuransi |
| Hasil laboratorium | `lab_result` | Laporan hasil pemeriksaan laboratorium |
| Resep obat | `prescription` | Resep / daftar obat pasien |
| Mutasi rekening | `bank_statement` | Rekening koran / mutasi rekening bank |
| Lainnya | `other` | Dokumen lain di luar kategori |

---

## Daftar Endpoint API

Prefix: `/api/v1`

### Auth — `/auth`
| Method | Path | Keterangan |
|---|---|---|
| POST | `/auth/login` | Login (JSON), dapat `access_token` + `refresh_token` |
| POST | `/auth/refresh` | Perpanjang token |
| GET | `/auth/me` | Profil user saat ini |
| POST | `/auth/register` | Registrasi user |
| GET | `/auth/users` | Daftar user (`admin`, `auditor`) |

### Dokumen — `/documents`
| Method | Path | Keterangan |
|---|---|---|
| POST | `/documents` | Upload dokumen (multipart, `202`) → ingestion async |
| GET | `/documents` | Daftar dokumen |
| GET | `/documents/{id}` | Detail dokumen |
| GET | `/documents/{id}/chunks` | Chunk hasil ekstraksi + embedding |
| POST | `/documents/{id}/reprocess` | Jalankan ulang pipeline |
| GET | `/documents/{id}/file` | File asli (PDF) |
| GET | `/documents/{id}/pages/{n}` | Render halaman ke gambar |
| DELETE | `/documents/{id}` | Hapus dokumen |

### Jenis Dokumen — `/document-types`
| Method | Path | Keterangan |
|---|---|---|
| GET | `/document-types` | Daftar jenis (semua user login) |
| POST | `/document-types` | Tambah (`admin`) |
| PATCH | `/document-types/{id}` | Ubah (`admin`) |
| DELETE | `/document-types/{id}` | Hapus (`admin`) |

### Chat RAG — `/chat`
| Method | Path | Keterangan |
|---|---|---|
| POST | `/chat` | Tanya jawab JSON → `answer`, `citations[]`, `provider`, `cached` |
| POST | `/chat/stream` | SSE: `event: meta \| token \| citations \| done \| error` |

### Klaim — `/claims`
| Method | Path | Keterangan |
|---|---|---|
| POST | `/claims/extract` | Ekstrak klaim dari dokumen (`201`, `DRAFT`) |
| GET | `/claims` | Daftar klaim |
| GET | `/claims/{id}` | Detail klaim + item |
| POST | `/claims/{id}/verify` | HITL: `{"action": "VERIFY" \| "REJECT"}` |
| GET | `/claims/export/excel` | Export klaim ke `.xlsx` |

### Metrik & Health
| Method | Path | Keterangan |
|---|---|---|
| GET | `/metrics/summary` | Ringkasan latency, token, provider, cache hit |
| GET | `/audit` | Audit log (`admin`, `auditor`) |
| GET | `/health` | Status layanan + `llm_providers` aktif |

---

## Alur Kerja Utama

1. **Upload** — drag-drop PDF/gambar di halaman *Dokumen* → dokumen dibuat `PENDING` dan job
   ingestion dijalankan (Celery di Docker, ThreadPoolExecutor di dev).
2. **Ingestion** — `extract_pages` (PyMuPDF dulu; bila teks kosong → Tesseract → RapidOCR) →
   `mask_text` (PII) → `chunk_text` (700 / overlap 100) → `embed_text` → `DocumentChunk`.
   Status menjadi `READY` (atau `FAILED` + pesan error).
3. **Chat RAG** — pertanyaan → cache → `retrieve` hybrid (`top_k=8`) → prompt berisi
   `<document_context>` bernomor `[Hal. N]` → LLM → jawaban + sitasi → `LlmUsageLog`.
   UI menampilkan jawaban streaming dan bisa membuka halaman PDF sumber tiap sitasi.
4. **Klaim** — `POST /claims/extract` → item + `computed_total` + `arithmetic_ok` → reviewer
   `VERIFY`/`REJECT` → export Excel.
5. **Metrik** — ringkasan pemakaian LLM & audit log untuk pemantauan.

---

## Testing

```powershell
cd backend
.\.venv\Scripts\python.exe -X utf8 -m pytest -q
```

- **41 test** (offline, tanpa LLM/Redis/Postgres/MinIO).
- `tests/conftest.py` memasang **fake LLM in-process** (`tests/fake_llm.py`, mock Ollama
  `/api/chat` & `/api/tags`) sehingga test tidak menyentuh Ollama sungguhan.
- Cakupan: auth, upload + ingestion, chat JSON & SSE, `503` saat LLM belum dikonfigurasi,
  klaim + export Excel, metrik, rate limit `429`, body limit `413`, PII masker, hybrid search
  fallback SQLite, agent tool-calling + Policy Gate, GraphQL opsional.
- Frontend: `npm run lint` (oxlint), `npm run build` (tsc + vite).

```bash
cd frontend
npm run build
```

---

## Troubleshooting

| Gejala | Penyebab & Solusi |
|---|---|
| Dokumen `FAILED` dengan `could not convert string to float: '[0.14...]'` | Worker memakai image lama (embedding dikirim sebagai string ke pgvector). Rebuild & recreate worker: `docker compose build worker && docker compose up -d worker`, lalu `POST /documents/{id}/reprocess`. |
| Chat `503` "LLM belum terkonfigurasi" | Belum ada provider. Isi `OLLAMA_BASE_URL` (dan jalankan `ollama serve` + `ollama pull qwen2.5-coder:7b`) atau `GEMINI_API_KEY` / `OPENAI_API_KEY` di `.env`, restart backend. Cek `GET /api/v1/health` → `llm_providers`. |
| Jawaban terpotong / berisi proses berpikir | Model `qwen3:4b` menghasilkan *chain-of-thought* panjang. Ganti `OLLAMA_MODEL=qwen2.5-coder:7b`. |
| Daftar lab tidak lengkap | Retrieval kurang konteks; pastikan `top_k=8` di `rag_service.answer_question` dan dokumen sudah `READY`. |
| OCR scan kosong | Tesseract belum terpasang → otomatis fallback ke RapidOCR (ONNX). Set `OCR_LANGUAGES=eng+ind` bila paket bahasa Indonesia terpasang. |
| Upload `413` | Melebihi `MAX_UPLOAD_MB` (default 25) / `MAX_REQUEST_BYTES` (default 40 MiB). |
| Upload `429` | Rate limit per IP (`RATE_LIMIT_REQUESTS` / `RATE_LIMIT_WINDOW_SECONDS`). |
| `401` berulang | Token kedaluwarsa; client frontend otomatis refresh via `/auth/refresh`. Pastikan `JWT_SECRET` konsisten. |
| `ollama` tidak terjangkau dari Docker | Di Docker Desktop gunakan `OLLAMA_BASE_URL=http://host.docker.internal:11434` (sudah default di compose) dan pastikan Ollama listen di `0.0.0.0` / `OLLAMA_HOST`. |

---

*RAG-AI-Application — dibuat oleh Hendy, S.Kom.*
