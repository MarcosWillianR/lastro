# Lastro

> **Lastro** — Portuguese for "backing", as in a currency backed by gold. Every answer is backed by the exact passage it came from.

Lastro extracts structured data from Brazilian fiscal documents (NF-e, DANFE and similar) and answers questions about them, citing the passage each answer came from. It is built evaluation-first: every change to prompts, models or retrieval is measured against a hand-labeled dataset before it is kept.

**Status:** early development, built in public. Phase 1 (structured extraction and its evaluation) is in progress.

## Why

Most "chat with your PDF" demos answer with confidence and cannot show where an answer came from. In fiscal documents, a wrong CNPJ, tax amount or due date has a real cost. Lastro follows three rules:

- **No answer without a source.** Each answer cites the document and the passage that supports it. When nothing supports an answer, Lastro says so instead of guessing.
- **Measured, not assumed.** An evaluation dataset and metrics come before any prompt tuning, so every change shows whether it helped or hurt.
- **Built from first principles.** The core (retrieval, evaluation and the calls to the model) is written by hand, without LangChain or LlamaIndex, to make every trade-off explicit.

## What it does

| Capability | Description | Status |
| --- | --- | --- |
| Structured extraction | Document in, validated JSON out (Pydantic schema): issuer and recipient CNPJ, issue date, items, totals, taxes | In progress |
| Extraction evaluation | Per-field accuracy against a hand-labeled set of 30–50 documents | Planned |
| Q&A with citations | Questions over a document collection, with hybrid search (Postgres full-text + pgvector) and reranking | Planned |
| Q&A evaluation | Recall@K, MRR, faithfulness, and an LLM-as-judge calibrated against human labels | Planned |
| Production concerns | Tracing, cost and latency per request, caching, model fallback, CI that blocks a merge when evals regress | Planned |

## Architecture (planned)

```
 PDF / XML
     │
     ▼
 Ingestion ──────── parse, clean, chunk
     │
     ├──► Extraction (LLM + Pydantic schema) ──► validated JSON
     │
     ▼
 PostgreSQL (full-text search + pgvector)
     │
     ▼
 Hybrid retrieval ──► rerank ──► answer with citations
     │
     ▼
 Evaluation harness (runs locally and in CI)
```

## Roadmap

- [x] Project setup: FastAPI, Pydantic, pytest
- [ ] Docker setup
- [ ] Extraction v1: direct LLM API call with structured output into Pydantic models
- [ ] Evaluation dataset: 30–50 hand-labeled documents
- [ ] Extraction eval script with per-field accuracy, run on every change
- [ ] Ingestion and chunking
- [ ] Hybrid search (Postgres full-text + pgvector, merged with reciprocal rank fusion)
- [ ] Reranking and answers with citations
- [ ] Q&A evaluation: Recall@K, MRR, faithfulness
- [ ] Published experiment table: chunking strategies, models, cost vs. quality
- [ ] Tracing, cost tracking, caching and a CI gate on eval results

## Evaluation

Results will be published here as experiments run, always with the dataset size, so differences can be read against sampling noise.

- **Extraction:** accuracy per field (exact match for identifiers and dates, tolerance for amounts), plus the share of documents with every field correct.
- **Retrieval:** Recall@K and MRR on questions whose source passage is known.
- **Answers:** faithfulness (is every claim supported by the cited passage?) and correctness, judged by an LLM whose scores are first checked against my own labels.

## Data

Lastro only uses documents I am allowed to use: my own fiscal documents with personal data redacted, public samples and synthetic documents. No client data is ever stored in this repository.

## Tech stack

Python, FastAPI, Pydantic, pytest. Planned: PostgreSQL with pgvector, Docker, GitHub Actions. LLM providers are called directly through their APIs, with no orchestration framework.

## Getting started

Requires Python 3.13 or later, uv and an API key for an LLM provider.

```bash
uv run fastapi dev
```

The API runs at `http://localhost:8000`, with interactive docs at `http://localhost:8000/docs`.

Run the tests:

```bash
uv run pytest
```
