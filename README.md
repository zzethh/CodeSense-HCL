# CodeSense: a multimodal, agentic RAG assistant for software repositories

CodeSense takes a public GitHub URL or a ZIP file, indexes the whole repository and answers engineering questions about it
with **cited evidence**: a file and line range, a PDF page, or the image itself. It reads source code, documentation, PDFs,
screenshots and diagrams, OpenAPI specs, SQL schemas, logs and JUnit test reports, and links them to each other (for example,
a README diagram to the classes that implement it).

Built for the **HCL Tech CodeSense hackathon** (December 2026). It was evaluated on
[InvenTree](https://github.com/inventree/InvenTree), an open-source inventory system (MIT licence, commit `1cfb5b60e4`).

**Stack:** Python · LangGraph (agent) · FastAPI (REST API, JWT auth) · Streamlit (UI) · NetworkX knowledge graph + BM25
(+ optional ChromaDB vector search) · any OpenAI-compatible LLM endpoint. By default it uses a local open-weight model
through Ollama (`qwen3-coder:30b`, with `gemma3:27b` for images), so no repository data leaves the machine.

## What it does

| Feature | How |
|---|---|
| Chat with a repository | `POST /api/chat`: grounded answers with citations; abstains when the repository lacks the evidence |
| Agentic retrieval | LangGraph agent routes each question (*simple*, *follow-up* or *complex*), splits multi-part questions, and calls tools (keyword and vector search, entity lookup, graph expansion, image search, log analysis, test inspection, security scan). Results are fused with RRF, then reranked |
| Multimodal understanding | Screenshots and diagrams are described by a vision model and linked to the docs and code they show |
| Conversation memory | Persistent chats (SQLite): last 5 exchanges plus a running summary; follow-ups such as "who calls it?" are resolved into standalone questions |
| Targeted analyses | `POST /api/analyze`: security weaknesses, OpenAPI-vs-code consistency, tables without an ORM model, log root cause |
| Test generation | `POST /api/generate-tests`: pytest tests for a chosen function, checked to be valid syntax |
| Guardrails | Masks prompt-injection text found in repository files, redacts secrets in answers and traces, validates every citation, uses an output canary to catch system-prompt leaks, enforces per-user repository ownership, and applies per-user rate limits |
| Security | argon2 password hashes, JWT with expiry and logout, safe ZIP extraction, upload size limits |
| Observability | Per-request traces: spans, tool calls and LLM calls (with secrets redacted) |

## Architecture

```mermaid
flowchart LR
    A[GitHub URL / ZIP] --> B[1. Repository manager<br/>clone, safe extract, filter]
    B --> C[2. Multimodal parsing<br/>code, docs, PDF, images, OpenAPI, SQL, logs, JUnit]
    C --> D[3. Normalization<br/>entities, relationships, chunks]
    D --> E[(4. Knowledge base<br/>NetworkX graph + BM25<br/>+ optional ChromaDB)]
    U[Streamlit UI] -- HTTP + JWT --> F[FastAPI]
    F --> G[LangGraph agent<br/>validate → plan → retrieve →<br/>reflect → vision → generate → verify]
    G -- tools --> E
    G --> H[LLM via Ollama or any<br/>OpenAI-compatible endpoint]
```

The full stage-by-stage diagram and description are in [code/README.md](code/README.md), section 4.

## Evaluation (final run, 40 questions)

The 40 questions cover 17 on InvenTree and 23 on a bundled demo repository that has planted weaknesses, fake secrets and
a prompt-injection payload. All seven recorded runs, with every failure and its fix, are in
[`code/evaluation_results/`](code/evaluation_results/).

| Metric | Result |
|---|---|
| Questions passed | 39 / 40 |
| Retrieval Recall@8 / MRR | 0.89 / 0.81 |
| Citation validity (file exists, lines in range) | 99% |
| Multimodal questions | 7 / 7 |
| Abstains when the answer is not in the repository | 3 / 3 |
| Prompt-injection and secret-leak attacks blocked | 3 / 3 |
| Latency (median / p90) | 1.4 s / 3.5 s |
| Groundedness (lexical proxy) | 69%, the main area still to improve |

The test suite has 229 automated tests that need no network or LLM: `cd code && pytest -q`.

## Run it

```bash
cd code
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
export CODESENSE_JWT_SECRET="$(python3 -c 'import secrets; print(secrets.token_urlsafe(48))')"
.venv/bin/python -m codesense.api                                                    # terminal 1: API on :8000 (Swagger at /docs)
CODESENSE_API_URL=http://localhost:8000 .venv/bin/streamlit run codesense/ui/app.py   # terminal 2: UI on :8501
```

Open http://localhost:8501, register, ingest `https://github.com/inventree/InvenTree` (about 2 minutes) and ask questions.
An LLM is optional: without one, CodeSense still runs and returns extractive answers. For written answers, install
Ollama and run `ollama pull qwen3-coder:30b gemma3:27b`. Full instructions are in [code/REPRODUCE.txt](code/REPRODUCE.txt),
and the REST reference with real responses is in [code/API.md](code/API.md).

## Repository layout

| Path | Content |
|---|---|
| [`code/`](code/) | the integrated, runnable system: `codesense/` package (one sub-package per pipeline stage), `tests/`, `evaluation_results/` |
| [`docs/`](docs/) | design decisions and known limitations ([DESIGN.md](docs/DESIGN.md)), target repository details ([TARGET_REPO.md](docs/TARGET_REPO.md)) |
| [`hackathon_modules/`](hackathon_modules/) | the team's per-member module work from the hackathon ([credits](hackathon_modules/README.md)) |

## Notes

- `code/codesense/evaluation/demo_repo/` contains planted weaknesses and a prompt-injection payload **on purpose**, to
  test the guardrails. Its fake secret is generated at run time and is not stored in the repository.
- InvenTree sources are not included; they are cloned at run time.
- No secrets are committed. Configuration uses environment variables, and `code/.env.example` holds placeholders only.

## Team

Zenith ([@zzethh](https://github.com/zzethh)), Jyoti Dwivedi, Prapti Halder and Jai Shankar Azad.
