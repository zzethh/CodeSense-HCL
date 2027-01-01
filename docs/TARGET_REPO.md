# Target repository (required by the problem statement)

| | |
|---|---|
| Repository | https://github.com/inventree/InvenTree |
| Licence | MIT (detected from LICENSE; re-check before redistributing anything) |
| Branch / commit analysed | master @ `1cfb5b60e447c551ff46569c1568f67d09167ef6` (cloned 2026-12-07) |
| Technology | Python / Django (REST API, plugin system) backend; React/TypeScript frontend; MkDocs documentation |
| Local copy | `code/data/repos/016a0a6b7834/` (gitignored; do not commit third-party contents) |

## Why it is suitable
Real, medium-size application (2,129 ingestible files: 715 Python, 626 TS/JS, 328 docs/config) with a REST API and
plugin system, extensive MkDocs documentation, and 450 images (UI screenshots, workflow figures) that docs embed with
captions — enough relationships between docs, images and code for cross-modal questions.

## What the pipeline extracts from it (stages 1-3, measured)
2,129 files -> 17,544 chunks; 12,729 entities; ~36k relationships (CALLS 11.9k, IMPORTS 8.4k, INHERITS 1.5k,
LINKS_TO 0.8k, REFERENCES_IMAGE 346, MENTIONS 539). 345 of 450 images carry a doc caption/section.
Docs embed images with the MkDocs macro `{{ image("path", "caption") }}` (381 uses vs 14 Markdown images) — supported.

## Gaps in the repo itself (plan around them)
- No OpenAPI/Swagger file is committed (InvenTree generates its schema) -> API-spec-vs-code questions need a generated
  schema, or limit to the code/docs side.
- No `.sql` schema, no log files, one HTML test report -> log-based investigation and SQL/ER questions need supplied
  sample inputs (e.g. a log captured from running InvenTree/tests, a schema dump) kept in `code/demo_inputs/` with licence noted.
- Images are screenshots/figures: interpreting their *content* needs the vision-model step (not built yet).
