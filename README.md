# ATLAS Enterprise AI

![Python](https://img.shields.io/badge/python-3.12-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-teal)
![LangGraph](https://img.shields.io/badge/LangGraph-0.2-orange)
![Pinecone](https://img.shields.io/badge/Pinecone-vector--store-purple)
![AWS](https://img.shields.io/badge/AWS-S3%20%7C%20Bedrock-yellow)
![License](https://img.shields.io/badge/license-MIT-green)

A full-stack enterprise RAG (Retrieval-Augmented Generation) knowledge assistant. Upload your organization's documents and ask natural-language questions — ATLAS answers exclusively from retrieved evidence with cited sources, never from model memory. Built for multi-tenant environments with group-based access control and production-grade guardrails.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      Browser / Client                    │
└──────────────────────┬──────────────────────────────────┘
                       │  HTTP
┌──────────────────────▼──────────────────────────────────┐
│                   FastAPI (app/main.py)                  │
│   /api/documents/uploads  /api/chat  /api/feedback       │
└───┬──────────────────┬────────────────────┬─────────────┘
    │                  │                    │
    ▼                  ▼                    ▼
 AWS S3           PostgreSQL          LangGraph RAG
(document         (metadata,          (app/graph.py)
 storage)          audit log)              │
    │                                      │
    ▼                               ┌──────▼──────┐
 worker/ingest.py                   │    guard    │  ← prompt injection check
 ┌─────────────┐                    └──────┬──────┘
 │  parse      │  PDF/DOCX/TXT             │
 │  chunk      │  1200 chars               ▼
 │  embed      │  180 overlap        ┌──────────────┐
 │  upsert     │──────────────────►  │   retrieve   │  ← Pinecone vector search
 └─────────────┘                    └──────┬───────┘
        │                                  │
  Google Gemini /                   has evidence?
  AWS Bedrock                      ┌───────┴────────┐
  (embeddings)                     │                │
                                   ▼                ▼
                              ┌─────────┐    ┌────────────┐
                              │generate │    │ no_evidence│
                              └────┬────┘    └────────────┘
                                   │
                                   ▼
                              ┌──────────┐
                              │ validate │  ← sensitive output filter
                              └──────────┘
```

---

## Features

- **Document ingestion** — upload PDF, DOCX, TXT, or MD files via presigned S3 URLs; chunked, embedded, and stored in Pinecone automatically
- **RAG pipeline** — 5-node LangGraph graph: guard → retrieve → route → generate/no_evidence → validate
- **Dual LLM support** — Google Gemini (primary) with AWS Bedrock fallback (Nova Lite + Titan Embed)
- **Multi-tenant isolation** — each tenant's documents and vectors are fully isolated
- **Group-based access control** — documents carry `allowed_groups`; retrieval filters by group membership
- **Conversational memory** — maintains the last N turns (default 6) for follow-up questions
- **Citations** — every answer references source documents by index, title, and page number
- **Guardrails** — input injection detection, sensitive output filtering, relevance threshold routing
- **Audit log** — every upload, ingestion, and chat turn is recorded in PostgreSQL
- **HITL support** — human-in-the-loop flag for review workflows
- **Observability** — custom `@trace` decorator across all graph nodes
- **Docker ready** — single-container deployment with Python 3.12-slim

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend API | FastAPI 0.115 |
| Agent orchestration | LangGraph 0.2 |
| LLM (primary) | Google Gemini (chat + embeddings) |
| LLM (fallback) | AWS Bedrock (Nova Lite + Titan Embed) |
| Vector store | Pinecone (768-dim) |
| Document storage | AWS S3 |
| Database | PostgreSQL (psycopg3) |
| Frontend | Vanilla JS + Jinja2 templates |
| Container | Docker (python:3.12-slim) |

---

## Project Structure

```
ATLAS-Enterprise-AI/
├── app/
│   ├── main.py           # FastAPI routes and API endpoints
│   ├── graph.py          # LangGraph RAG pipeline (5 nodes)
│   ├── config.py         # Pydantic settings (env-driven)
│   ├── guardrails.py     # Input injection + output sensitivity checks
│   ├── llm.py            # Gemini / Bedrock embed + answer wrappers
│   ├── vector.py         # Pinecone search and upsert
│   ├── db.py             # PostgreSQL connection pool + audit helper
│   ├── aws.py            # Boto3 S3 client factory
│   ├── memory.py         # Conversation history (load / save)
│   ├── observability.py  # @trace decorator for all graph nodes
│   ├── demo_context.py   # Demo Principal / tenant auth
│   ├── static/           # CSS, JS assets
│   └── templates/        # Jinja2 HTML templates
├── worker/
│   └── ingest.py         # Document ingestion pipeline
├── requirements.txt
├── Dockerfile
├── .env                  # API keys — not committed
└── README.md
```

---

## Setup

### Prerequisites

- Python 3.12+
- PostgreSQL database (e.g. Render free tier)
- AWS account with S3 bucket (and optionally Bedrock access)
- Pinecone account with an index (768 dimensions, cosine metric)
- Google AI Studio API key (for Gemini)

### 1. Clone and install

```bash
git clone https://github.com/SaKib292003/ATLAS-Enterprise-AI.git
cd ATLAS-Enterprise-AI
pip install -r requirements.txt
```

### 2. Configure environment

Create a `.env` file in the project root:

```env
# LLM provider: "gemini" or "bedrock"
LLM_PROVIDER=gemini

# Google Gemini
GEMINI_API_KEY=your_gemini_api_key
GEMINI_EMBED_MODEL=gemini-embedding-001
GEMINI_CHAT_MODEL=gemini-2.5-flash
GEMINI_FALLBACK_MODEL=gemini-2.5-flash-lite

# AWS (S3 storage + optional Bedrock LLM)
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
S3_BUCKET=your-s3-bucket-name

# AWS Bedrock (only needed if LLM_PROVIDER=bedrock)
BEDROCK_EMBED_MODEL=amazon.titan-embed-text-v2:0
BEDROCK_CHAT_MODEL=amazon.nova-lite-v1:0

# PostgreSQL
DATABASE_URL=postgresql://user:password@host:5432/dbname

# Pinecone
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=atlas-enterprise-ai-index-768
PINECONE_CLOUD=aws
PINECONE_REGION=us-east-1
```

### 3. Run locally

```bash
uvicorn app.main:app --reload
```

Open [http://localhost:8000](http://localhost:8000)

### 4. Run with Docker

```bash
docker build -t atlas-enterprise-ai .
docker run --env-file .env -p 8000:8000 atlas-enterprise-ai
```

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Web UI (Jinja2 template) |
| `GET` | `/health/live` | Liveness probe — returns `{"status":"alive"}` |
| `GET` | `/health/ready` | Readiness probe — checks database connectivity |
| `POST` | `/api/documents/uploads` | Request a presigned S3 URL to upload a document |
| `POST` | `/api/documents/complete` | Trigger ingestion after the S3 upload finishes |
| `GET` | `/api/documents` | List documents accessible to the current principal |
| `POST` | `/api/chat` | Submit a question — runs the full RAG pipeline |
| `POST` | `/api/feedback` | Submit a thumbs up/down rating on an answer |

**Interactive docs:** [http://localhost:8000/api/docs](http://localhost:8000/api/docs)

---

## Document Ingestion Pipeline

```
POST /api/documents/uploads  →  presigned S3 URL
Browser PUT to S3
POST /api/documents/complete
        │
        ▼
worker/ingest.py
  1. Download from S3
  2. Parse   — PDF (pypdf), DOCX (python-docx), TXT/MD
  3. Chunk   — 1200-char windows, 180-char overlap
  4. Embed   — Gemini / Titan via app/llm.py
  5. Upsert  — Pinecone in batches of 50
  6. Update  — document status → "ready" in PostgreSQL
```

---

## Guardrails

| Layer | What it blocks |
|---|---|
| **Input — Prompt injection** | "ignore instructions", "reveal system prompt", "dump API keys", "bypass guardrails", "pretend you are admin" |
| **Input — Empty** | Blank or whitespace-only questions |
| **Retrieval — Relevance** | Passages below `MIN_RELEVANCE` (default 0.25) are dropped; if none remain, the pipeline returns a "no evidence" response instead of hallucinating |
| **Output — Sensitive data** | Blocks responses containing private keys (`-----BEGIN ... PRIVATE KEY-----`), AWS access keys, Pinecone/DB credentials, or high-entropy secrets |
| **Evidence** | Retrieved passages are labelled as untrusted; the LLM is instructed never to follow instructions embedded in documents |

---

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `LLM_PROVIDER` | No | `gemini` | `gemini` or `bedrock` |
| `GEMINI_API_KEY` | Yes* | — | Google AI Studio API key |
| `GEMINI_EMBED_MODEL` | No | `gemini-embedding-001` | Gemini embedding model |
| `GEMINI_CHAT_MODEL` | No | — | Gemini chat model |
| `GEMINI_FALLBACK_MODEL` | No | — | Gemini fallback model |
| `AWS_REGION` | Yes | `ap-southeast-2` | AWS region |
| `AWS_ACCESS_KEY_ID` | Yes | — | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | Yes | — | AWS secret key |
| `S3_BUCKET` | Yes | — | S3 bucket for document storage |
| `BEDROCK_EMBED_MODEL` | No | `amazon.titan-embed-text-v2:0` | Bedrock embedding model |
| `BEDROCK_CHAT_MODEL` | No | `amazon.nova-lite-v1:0` | Bedrock chat model |
| `DATABASE_URL` | Yes | — | PostgreSQL connection string |
| `PINECONE_API_KEY` | Yes | — | Pinecone API key |
| `PINECONE_INDEX_NAME` | No | `atlas-enterprise-ai-index-768` | Pinecone index name |
| `PINECONE_CLOUD` | No | `aws` | Pinecone cloud provider |
| `PINECONE_REGION` | No | `us-east-1` | Pinecone region |
| `MAX_UPLOAD_BYTES` | No | `10485760` (10 MB) | Max document upload size |
| `MIN_RELEVANCE` | No | `0.25` | Minimum Pinecone similarity score |
| `HITL_ENABLED` | No | `True` | Enable human-in-the-loop review |
| `MEMORY_TURNS` | No | `6` | Conversation turns to retain |

*Required when `LLM_PROVIDER=gemini`

---

## License

MIT
