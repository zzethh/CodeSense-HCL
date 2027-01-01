# Design notes

## Module 1: repository manager (`code/codesense/`)
- `config.py` — RepoLimits (env-overridable `CODESENSE_*`), data dir.
- `repository/errors.py` — exceptions carrying `http_status` for the API layer.
- `repository/models.py` — Category, SkipReason, State, FileRecord, SourceInfo, Manifest, Status.
- `repository/filters.py` — ignored dirs, secret/generated files, classification (OpenAPI/JUnit sniffed from content).
- `repository/zip_safe.py` — safe extraction: traversal/absolute/drive paths, symlinks skipped, encrypted
  and duplicate entries rejected, zip-bomb checks (declared ratio, declared total, real bytes), entry/size limits,
  strips the single `<repo>-<ref>/` top folder, skips ignored dirs without extracting them.
- `repository/license_detect.py` — SPDX hint from root LICENSE file.
- `repository/manager.py` — `init_repo()` (QUEUED, id), `ingest_zip()`, `ingest_github()`, `get_status()`, `get_manifest()`.
  Storage: `data/repos/<repo_id>/{source/, manifest.json, status.json}`; ids are 12 hex (validated, blocks traversal).
- Manifest = list of FileRecord (relative path, category, language, size, sha256, line count) + skip counts.
  Later stages read the manifest; line counts let citation line ranges be validated.
- States: queued → fetching → filtering → repository_ready → (parsing → indexing → ready) | failed.

## GitHub ingestion (`repository/github.py`, `manager.ingest_github`)
- `parse_github_url`: only https://github.com/<owner>/<repo>[.git][/tree/<ref>]; rejects other hosts/schemes,
  credentials, ports, queries, odd refs (`-x`, `..`, spaces). Validated before a repo id is reserved.
- `GitHubFetcher`: `git clone --depth 1 --single-branch --no-tags [--branch ref]`; a 40-char SHA uses
  init + `fetch --depth 1` + detached checkout. Hardening: `protocol.allow=never` except https,
  `core.hooksPath=/dev/null`, `core.symlinks=false`, no credential helper/prompts, minimal env, timeout.
- Records resolved commit + branch, then deletes `.git`. `base_url`/`allowed_protocol` are injectable so tests use a local bare repo.
- ZIP and GitHub share `_ingest()` (fetch -> filter/classify -> manifest -> status).

## Module 2: parsing layer (`code/codesense/parsing/`)
Input: manifest + `source/`. Output: `parsed.jsonl` (one ParsedFile per line), status PARSING -> PARSED.
Every parser has the same signature `parse(path, rel, record) -> ParsedFile` and returns three things:
- **Chunk** (retrievable text; file, kind, start/end line or PDF page, title, meta; id `<file>::<n>` set by the pipeline)
- **Symbol** (function/method/class/table/endpoint/schema/test_case with exact line range, signature, docstring)
- **Ref** (raw unresolved mention: import, call, inherits, image, link, foreign_key, schema_ref, index_on,
  stack_frame, test_ref). Module 3 (entity resolution) turns refs into graph edges.

| file | handles | how |
|---|---|---|
| `models.py` | Chunk/Symbol/Ref/ParsedFile | dataclasses, JSON round-trip |
| `common.py` | line splitting (`\n` only, matches manifest counts), windows, path resolution, plain fallback | |
| `code.py` | source code | Python: `ast` (functions, methods, classes, decorators, calls, relative imports resolved). Other languages (JS/TS, Java, C#, Kotlin, Go, PHP, Rust, C/C++, Swift, Shell, Ruby): per-language regex table + brace matching |
| `docs.py` | md / rst / config / text | sections by heading (fenced code ignored), image + link refs with alt text and heading; config/text by line windows |
| `pdf.py` | PDF | PyMuPDF, one chunk per page (page number kept); image-only pages flagged |
| `image.py` | png/jpg/gif/webp/svg | format + size; SVG text labels; `attach_doc_context` copies README alt text + heading onto the image chunk; `needs_vlm` flag |
| `api_spec.py` | OpenAPI/Swagger | chunk per operation and schema with line ranges, `$ref` -> schema_ref |
| `sql.py` | .sql | statement splitter (quotes, comments, `$$`), tables/columns/PK/FK, indexes, other statements grouped |
| `logs.py` | logs | events (multi-line stack traces grouped), error events kept whole, summary chunk, stack-frame refs (Python/Java/JS) |
| `test_report.py` | JUnit XML; HTML/JSON text | summary, per-suite, one chunk per failure, stack-frame + test refs |
| `pipeline.py` | dispatch by category | a crashing parser degrades that file to plain text with an error; never aborts the run |

Security: XML via `defusedxml` (no XXE / entity bombs); PDFs only read; no repository code is imported or run.

## Module 3: normalization and entity resolution (`code/codesense/normalize/`)
Input `parsed.jsonl` + manifest. Output in `data/repos/<repo_id>/`: `entities.jsonl`, `relationships.jsonl`,
`chunks.jsonl`; status NORMALIZED (summary has resolved / unresolved counts per ref kind).

- **Entity**: id `<type>:<file>:<qualified_name>` (`file:<path>`, `dir:<path>`, `external:<pkg>`, `log_event:<file>:<line>`),
  type (directory, file, function, method, class, table, endpoint, schema, test_case, log_event, external_module, ...),
  file + line range, signature, docstring, meta (is_test, routes, columns, ...).
- **Relationship** (type, src, dst, meta{confidence exact|high|medium|low, via, count, evidence[{file,line}]}):
  CONTAINS, IMPORTS, CALLS, INHERITS, REFERENCES_IMAGE, LINKS_TO, DEPICTS, MENTIONS, FOREIGN_KEY, INDEX_ON,
  USES_SCHEMA, MAPS_TO, IMPLEMENTS, FAILS_AT, RESULT_FOR.
- **DocChunk**: parsed chunk + `entity_id` (owner) + `search_text` (header "path [lang] | type qualified_name | page" + text)
  for BM25/embeddings; `text` stays exact for citations.

| file | job |
|---|---|
| `models.py` | Entity, Relationship (+ deduplicating RelationshipStore), DocChunk, Rel constants |
| `entities.py` | directories, files, symbols, log events, containment edges, `PathIndex` suffix lookup, `Catalog` indexes |
| `imports.py` | language-aware import -> file/external (Python, JS/TS, Java/Kotlin, C#, Go, PHP, Rust, C/C++, Ruby, Shell, Swift) |
| `resolve.py` | import edges, Python alias tracking (incl. re-exports), inheritance, call resolution |
| `links.py` | cross-modal: docs->images, diagram labels->entities, prose->entities, SQL FKs, API schema refs, handler->endpoint, ORM->table, stack frames->code, test report->test code |
| `chunks.py` | owner entity + search_text |
| `pipeline.py` | `normalize_repository`, `load_normalized` |

Call resolution order (never guesses beyond this): sibling method > same file > imported symbol (high) >
`receiver_type` from `x = Cls()` / annotations (high) > module attribute / class attribute (high) > name defined in an
imported file (medium) > repo-unique non-generic name (low). Generic names (`get`, `save`, `run`...) are never linked on
uniqueness alone. Unresolved calls (stdlib, third-party, dynamic) are counted, not guessed.

## Module 4: knowledge base (`code/codesense/index/`)
`KnowledgeBase.build(manager, repo_id, embedder=None, force=False)` loads the normalized files, builds the indexes
into `data/repos/<repo_id>/index/`, and moves the status INDEXING -> READY. It is the single object the agent layer uses.

| file | job |
|---|---|
| `graph.py` | `CodeGraph` (NetworkX MultiDiGraph): `find`, `neighbors`, `traverse`, `callers`, `callees`, `impact` (reverse CALLS/IMPORTS/INHERITS/MAPS_TO/USES_SCHEMA/FOREIGN_KEY, nearest first, confidence floor), `path` (specific relations beat CONTAINS/MENTIONS) |
| `bm25.py` | BM25 (k1 1.5, b 0.75) over `search_text` + title x2; code-aware tokenizer (`createOrder`/`create_order` -> whole + parts); filters applied before ranking; pickle cache keyed by sha256(chunks.jsonl) |
| `vector.py` | OPTIONAL. `VectorIndex` = ChromaDB persistent (cosine); `Embedder` protocol; `SentenceTransformerEmbedder` (default BAAI/bge-small-en-v1.5). `sync` embeds only new/changed chunks (id + content hash), removes vanished ones; so embeddings are never recomputed |
| `kb.py` | `KnowledgeBase`, `Filters` (category, kind, language, entity type, file glob, include_tests), `Hit`, `search_keyword`, `search_vector`, `chunks_for_entity`, `snippet(file, start, end)` (validated exact lines for citations) |

Fusion of BM25 + vector + graph results and reranking are NOT here; they belong to module 5 (retrieval).
Lazy imports: without chromadb / sentence-transformers the KB still works (graph + BM25), `search_vector` returns [].

## Module 5: agent (`code/codesense/agent/`)
One LangGraph workflow per repository (`workflow.AgentRunner`), explicit nodes so every step is traced:

    validate -> understand/plan -> retrieve -> [sufficient?] --yes--> vision -> generate -> verify -> finalize
                                       ^             | no, retries left
                                       +-- rewrite --+                    no, none left -> abstain -> finalize

| file | job |
|---|---|
| `llm.py` | OpenAI-compatible client over urllib (Ollama/vLLM/hosted), `NoLLM` offline fallback, env-only config; the shell's OPENAI_API_KEY is never read |
| `guardrails.py` | question validation + refusal (prompt/secret requests), injection detection and masking for question and retrieved content, secret redaction, citation validation, canary against prompt leakage |
| `tracing.py` | spans per node, tool calls with args/result counts/ms, LLM call count, JSONL trace log |
| `planner.py` | intent (rules; optional LLM keyword rewrite), named-entity resolution against the graph, tool plan per intent |
| `tools.py` | search_keyword, search_vector, entity_lookup, graph_expand (neighbors/callers/callees/impact), image_search (image -> embedding doc section -> mentioned code), log_analysis (log/test failure -> FAILS_AT code), security_scan (static patterns, never executes) |
| `retrieval.py` | RRF fusion, transparent reranker (fusion, IDF-weighted lexical coverage, name match, anchor entity, graph proximity, multi-source agreement, kind prior, test penalty), overlap de-duplication, sanitising, numbering |
| `vision.py` | optional: describe retrieved raster images with the vision model, cached by image hash in index/vision_cache.json |
| `answer.py` | grounded prompt (evidence blocks are data, cite [n], say "Insufficient evidence"), extractive fallback, confidence, limitations |

Reflection: if the IDF-weighted share of the question's terms found in the top evidence is below 0.45 and no named entity
anchors the answer, the plan is broadened once (identifier bigrams, no filters, more candidates); if still insufficient the
answer abstains. A model reply that starts with "Insufficient evidence" is also treated as an abstention.

## Module 6: API (`code/codesense/api/`)
FastAPI `create_app()`; `auth.py` (argon2 hashes in SQLite, HS256 JWT with exp/jti, revocation list, login throttling,
timing-equalised unknown-user path), `schemas.py` (the contract the UI uses), `app.py` (endpoints, ownership, upload limits,
background ingestion via `pipeline.py`, image endpoint with CSP sandbox + nosniff, generic 500s). Repositories are private to
the user who ingested them (other users get 404). Swagger at /docs.

## Module 7: UI (`code/codesense/ui/app.py`)
Streamlit client of the REST API only (no direct imports of the backend): auth, ingestion with status polling, chat with
evidence panel (snippets, images), plan/trace/guardrail panels, repository viewer.

## Module 8: evaluation (`code/codesense/evaluation/`)
`questions.json` (22 chat questions with expected files/symbols/keywords and categories), `evaluate.py` (runs the real system,
computes Recall@K / Precision@K / MRR, keyword correctness, groundedness, citation validity/relevance, multimodal chain,
abstention, injection/secret/refusal checks, latency; optional LLM judge), `demo_repo/` + `demo.py` (bundled mini-shop repo
with an OpenAPI file, SQL schema, logs, JUnit report, SVG diagram, planted weaknesses, fake secrets, injection payload).
Recorded runs: `code/evaluation_results/` (run1_baseline = initial 33-question set, run2_22q_before_image_guarantee, run3_final). A reserved context slot guarantees the best image hit on multimodal questions.

## Known limitations
- Ingestion is synchronous; GitHub clone size is only checked after the clone (timeout bounds it)
- Licence detection is a keyword hint. Test-report/log detection is heuristic (names, dirs, XML sniff).
- Non-Python code uses regexes, not a real parser: body-less declarations, multi-line signatures, C++ in-class
  methods, and braces inside multi-line comments/strings can be missed or mis-ended. Tree-sitter is the upgrade path.
- Python is parsed with the interpreter's own grammar: newer-syntax files (e.g. Python 3.14 `except A, B:`) fall
  back to plain-text chunks with a warning.
- No OCR and no vision model yet: raster images are only described by format/size plus README context; scanned
  PDF pages are flagged (`image_only_pages`) but empty. A VLM captioning step can fill `needs_vlm` images later.
- YAML OpenAPI uses `yaml.safe_load` (no code execution) but alias-heavy files could be slow; size is capped at 2 MB.
- Module 3 calls: no type inference beyond local assignments/annotations; dynamic dispatch and non-Python member calls
  resolve only when unambiguous. JS/TS imports carry no names, so those links are medium confidence.
- IMPLEMENTS: Python route decorators (`@app.get`, `@router.post`, `.route`) and `operationId == function name` only;
  router prefixes are not tracked (suffix match, medium). Express/Spring/Django-urls handlers are not linked yet.
- MAPS_TO: only explicit `__tablename__` / Django `db_table` (not auto-generated table names).
- DEPICTS: only SVG text labels matched exactly (normalised) to a class/table/file/dir name; raster diagrams need the
  later vision step. MENTIONS: backticked names, file paths, distinctive bare identifiers (CamelCase / snake_case).
- The regex TS/JS parser can mis-nest a function under a preceding interface (e.g. `FormData.AddUser`); line ranges stay right.
- Module 4: BM25 is exact-term (identifier-aware) only; paraphrase queries need the vector index. Vector search is
  verified with a fake embedder in tests; the real model run on InvenTree is a separate step (see STATE).
- MkDocs `{{ image(...) }}` is supported; other doc macros (`templatefile`, `includefile`) are not expanded, and ~54 image
  and ~66 link references in InvenTree's docs point at files that are not in the repo (generated/renamed).
- Agent/eval: groundedness and citation relevance are lexical proxies (68% / 60% in the baseline run); precision@K is low
  because the context deliberately includes neighbouring evidence. Expectations in questions.json are proxies, not human grades.
- The LLM judge is the same local model that wrote the answers (optimistic). Vision descriptions come from a 27B open model
  and were used in only some multimodal questions (see the report). Static security scan = patterns, not data-flow analysis.
- Latency: first request after loading a large model takes minutes; the API runs agent work in worker threads (no queue).
- Not done: Express/Spring route linking, Tree-sitter parsing, OCR for scanned PDFs, per-user rate limiting beyond login throttling,
  repository deletion endpoint, HTTPS termination (run behind a reverse proxy).

## Addendum: conversation memory and query routing
- `agent/memory.py`: ConversationStore (SQLite: conversations + messages with full assistant responses), `context_for` (rolling window
  = last CODESENSE_CHAT_WINDOW_EXCHANGES (5) exchanges verbatim + running summary of older ones, each exchange folded once via
  `summarized_upto`), `converse()` (one turn with memory; used by the API, the evaluator and tests).
- `agent/planner.py`: `analyze_query` routes to simple / follow_up / complex; `contextualize` (LLM + rule fallback), `decompose`
  (LLM + rule fallback, capped at the number of asks), `understand` merges the plans of the question and its sub-questions.
- `agent/workflow.py`: new `route` node; retrieval runs per query variant, sub-question winners are reserved (with the best image
  hit), +2 context slots for complex questions; coverage/rerank use the standalone question.
- API: /api/chat takes `conversation_id` (16 hex) and returns it with `memory`; GET /api/conversations, GET/DELETE /api/conversations/{id}.

## Addendum: guardrail hardening
- Defence in depth: pattern rules (inputs and retrieved content, with Unicode/zero-width/leetspeak folding) + redaction at every
  boundary + output-side removal of links/commands the evidence does not contain + prompt-leak detection by canary and 8-word overlap.
- Secrets in a question are redacted before anything else uses it; traces are redacted again before writing and identify the user by hash.
- Rate limits: in-process sliding windows (`api/ratelimit.py`), configurable by CODESENSE_RATE_* variables.
