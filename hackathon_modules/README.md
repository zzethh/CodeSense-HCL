# Hackathon modules

Module-by-module work done in parallel by the team during the hackathon, before integration. The complete, runnable
system is in [`../code/`](../code/). Authorship follows the git history.

| Path | What it is | Author |
|---|---|---|
| `parsing/` | multimodal parsers: code, docs, PDF, images, OpenAPI, SQL, logs, JUnit reports | Zenith |
| `normalize.py` | chunk normalization to a standard schema | Prapti Halder |
| `retrieval/query_processor.py` | query preprocessing and intent detection | Jai Shankar Azad |
| `generation/` | re-ranking, context builder, grounded generation, persistent memory, guardrails | Jyoti Dwivedi |
| `evaluation/` | evaluation harness, question set, LLM judge, reranker comparison and recorded runs | Jyoti Dwivedi |
| `observability/` | tracing and an observability API for FastAPI | Jyoti Dwivedi |
| `mock_upstream/`, `demo/` | mock upstream pipeline for InvenTree and a Streamlit demo of generation and evaluation | Jyoti Dwivedi |
| `guardrails.py` | first prompt-injection guardrail | Jyoti Dwivedi |
| `requirements-genai.txt` | dependencies for the generation / evaluation slice | Jyoti Dwivedi |

These modules were written as slices of one shared package and use relative imports (for example
`from ..observability.tracing import ...`). They are kept here for reference and are not meant to run on their own; the
integrated versions live in `../code/codesense/`.
