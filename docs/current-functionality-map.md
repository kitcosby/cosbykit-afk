# Current Functionality Map — kitcosby GitHub

**Checked:** 2026-12-06  
**Account:** [`kitcosby`](https://github.com/kitcosby)  
**Repository count:** 19  
**Purpose:** A source-oriented guide to what each repository currently contains and where its main functionality lives.

## Evidence and limits

This map is based on the connected account's repository listing, recursive Git tree listings for all 19 repositories, current README/architecture documents, and targeted source reads in the repositories identified below as source-inspected.

- **SOURCE-INSPECTED** means one or more implementation files were read directly. It does not mean the entire repository was audited or the code was executed.
- **README/TREE** means the description is based on the repository's current README and file tree; implementation behavior has not been independently checked in this pass.
- No runtime tests, deployments, database mutations, mathematical proofs, or external service checks were performed.
- A README statement is not treated as proof that a feature is currently deployed or operational.
- Branch defaults observed in the account listing: `bible-project` uses `master`; the other 18 repositories use `main`.

## R Theory and mathematical research

### `r-theory-rewrite` — canonical rewrite and site
**Evidence: SOURCE-INSPECTED**

A book-by-book static website and research corpus with generated series navigation, a claim-status registry, page-level validation scripts, supporting databases/tables, and a Works Cited collection.

Key implementation locations:
- `build_series_index.py` scans content pages, inserts missing `h3` anchors, and generates the alphabetical series index at `index/index.html`. Running it can rewrite source book pages as well as the generated index.
- `sync_status.py` coordinates the research ledger, `status_registry.json`, the public ledger page, tag links, and claim-tag synchronization. Its documented command modes include refresh, render, link, sync-claims, check, and all.
- `validation/` contains per-book verification scripts; `database/`, `pipeline/`, `scanner/`, `research/`, and `works-cited/` hold supporting data and research systems.

Research status labels must retain their distinctions; a successful computation or a manuscript assertion must not be silently upgraded to a proof.

### `euclid-proofs` — proof and claim audit archive
**Evidence: README/TREE**

A distinct archive of Euclid/extension-proof material, book-level proof files and ledgers, cumulative trigonometric proof records, source extracts, Wolfram sessions, and vector-based corpus search tooling.

Key locations include `books/`, `ledger/`, `trig_proof/`, `vectors/`, `text/`, and `guide/`. Its README uses separate claim labels (PROVED, CHECKED, ASSERTED, INCOMPLETE). These records are not interchangeable with the page-level validation scripts in `r-theory-rewrite`.

### `geometry-first` — separate geometry-first proof corpus
**Evidence: README/TREE**

A large SageMath/Python proof and computation corpus with theorem statements, proof scripts, method notes, dependency graphs, and research documents. Its README defines a stricter inclusion policy than the other R Theory repositories.

**Documentation item to reconcile:** the README says the repository contains only proven results, but its T4* entry explicitly describes strong computational evidence with a proof of emptiness still pending. That entry should remain visibly qualified and should not be described as a completed proof unless the underlying theorem index and proof record support that promotion.

### `R-Theory` — selected backup mirror
**Evidence: README/TREE**

A manually maintained, selected mirror of supporting research, tables, and appendix materials from `r-theory-rewrite`. Its README explicitly makes no current byte-level synchronization claim. Treat it as a mirror, not the canonical rewrite or a verified complete backup.

### `rtheory-` — Projection Craft frontier package
**Evidence: README/TREE**

A separate Project/Book-16 frontier package with structured JSON research records, schema files, TeX/PDF material, worksheets, and reproducibility artifacts. Its README describes it as an extension layer around a certified E8/Chevalley engine, not a replacement for that engine. The current tree is primarily structured research/document artifacts; this pass did not establish a separately runnable software package.

## Bible research and applications

### `bible-project` — canonical Bible corpus and build/research tooling
**Evidence: SOURCE-INSPECTED**

The main Bible data/research repository. Its source tree includes Python pipelines for canonical ingestion, corpus assembly, Hebrew/Greek alignment, lexicons, roots, morphology, variants, and validation, plus a database directory, documentation, evaluation scripts, and an MCP gateway.

Key source observations:
- `assemble_bible.py` builds a local SQLite corpus from canonical and worker-output files. The current script executes at module import, deletes an existing database at its hard-coded output path, and overwrites report files. It is not an import-safe library module.
- `build_alignment.py` rebuilds only the `word_alignment` table and documents its deterministic morphology/marker heuristic; it is not a syntactic parser.
- `build_variants.py` rebuilds only `word_variants` and records spelling variation rather than adjudicating lexical identity or meaning.
- `mcp-gateway/` contains the gateway, OAuth support, administration helpers, and tests.

The repository contains many dated research/validation records. Their dates and scope must be retained; older SQLite build descriptions should not be conflated with current PostgreSQL deployment state.

### `Bible` — historical Bible project copy
**Evidence: README/TREE**

An earlier partial copy of Bible corpus/build scripts, diagrams, and notation records. Its README identifies `bible-project` as the current project. Preserve its unique files and history; do not assume it is synchronized or safe to archive.

### `BibleApp` — application workspace and Express API
**Evidence: SOURCE-INSPECTED**

A pnpm workspace containing an Express API, a React/Vite translation frontend artifact, shared API-spec/client/validation packages, and a separate mockup sandbox.

Key source observations:
- `artifacts/api-server/src/app.ts` applies request logging, exact-origin allowlisting through `BIBLEAPP_ALLOWED_ORIGINS`, and mounts the router under `/api`.
- `routes/index.ts` applies Flask-issued user identity to the translation-authoring route family and keeps Hebrew vowel-variant reads behind a separate server-side sandbox-token boundary.
- `routes/hebrew-vowel-variants.ts` exposes read-only candidate-group and occurrence endpoints, validates a pinned source snapshot, and states that the relation is orthographic only—not a lexical, morphological, or semantic adjudication.
- `lib/hebrew-variant-db.ts` configures a dedicated PostgreSQL pool with `default_transaction_read_only=on`.
- The README and architecture document distinguish the frontend scaffold from the separately operated Express API. A successful frontend build is not proof of a complete or publicly usable BibleApp experience.

### `BibleApp-pwa` — static/offline reader PWA
**Evidence: README/TREE**

A static installable PWA centered on `index.html`, `manifest.webmanifest`, `config.js`, and `sw.js`. Its README/architecture describe Home, Study, Read, Word, Search, and About views; local rendering/variant preferences; an offline app shell; and API-backed corpus reads. Account-backed authoring and live corpus access require network services. The PWA is a distinct delivery target from the `BibleApp` workspace frontend.

## Lampy and operations

### `lampy-admin` — administration console
**Evidence: SOURCE-INSPECTED**

A Flask web console with an embedded SSH administration service, plus a separate Windows-side administration utility. The console source documents service control and probes, forum operations, database browsing, mail, Ollama/Gwen, HTTPD, R Theory site functions, and administration actions. Authentication uses forum accounts; administrative functions check the forum admin flag. `security.py` documents secret-key requirements, session-cookie settings, CSRF tokens, and in-process login rate limiting.

The README's module/status table and `docs/HOW_TO_RUN.md` should remain aligned with current code and actual deployment evidence.

### `lampy-installer` — Windows/WSL2 installer
**Evidence: SOURCE-INSPECTED**

The current README directs users to `install-v2.ps1` and release `v2.0.0`. The v2 script header describes secure password prompting, chunk download/hash verification, WSL2 distro import, a from-source PostgreSQL/extension build, forum setup, secret storage, service configuration, and scheduled startup. The repository also contains the legacy `install.ps1`; documentation must distinguish v1 from v2 rather than treating both as the current path.

### `lampy-single` — Docker-based single-container stack
**Evidence: SOURCE-INSPECTED**

Contains the Docker build and service-start scripts, supervisor configuration, a Flask forum application, PostgreSQL schema/configuration, a pgAI worker launcher, and pressure-test tooling. The forum application source uses Flask, psycopg, and session-backed accounts. This deployment target is distinct from the Windows/WSL2 installer path.

### `lampy-deps` — offline build dependencies
**Evidence: README/TREE**

Holds large release assets for the offline Python wheelhouse and vendored Ollama distribution used by the Lampy build. The repository's function is build-input distribution rather than a runtime service.

### `lampy-temp-backup` — preserved historical snapshot
**Evidence: README/TREE**

A historical Lampy snapshot containing more than a simple copy of the current component repositories: control-plane scripts, DB console, payments modules, forum/application code, installer material, and operational history. Keep intact until its unique functionality and restoration value have been reviewed.

### `cosbykit-afk` — ecosystem documentation
**Evidence: SOURCE-INSPECTED (documentation)**

Holds account-level repository inventory, Lampy deployment assembly notes, and system-wide architecture diagrams. It is documentation for the ecosystem, not a profile README and not a substitute for per-repository source documentation.

## QA, orchestration, and other projects

### `qa-ceg` — cause-effect graph QA engine
**Evidence: SOURCE-INSPECTED**

Contains the CEG format and graph corpus, parser/evaluator, exhaustive Cartesian input-state enumerator, suite generator, daily QA runner, drivers, stub harness, API, and generated Markdown/JSON suites.

The evaluator applies O (exactly one), I (at least one), and R (implication) constraints; masks are applied during graph evaluation. Markdown suites group combinations by outcome signature while JSON retains the full surviving combination set. Requirements without a covering case contribute to a nonzero exit result.

### `rad-pipeline` — evidence-first RAD orchestration
**Evidence: SOURCE-INSPECTED**

Contains versioned JSON schemas, contracts, architecture and implementation plans, adapters, evidence storage, policy checks, scheduling, redaction, validation, subprocess execution, and a guarded cycle state machine.

The executor uses structured argv with `shell=False`, an executable allowlist, timeouts, process-group termination, and bounded output capture. The state machine records accepted transitions as evidence and requires explicit authorization to reach RELEASED. The project README and its `docs/` directory are the design authority.

### `genealogy` — verified public genealogy build
**Evidence: README/TREE**

Contains a public-safe GEDCOM, a verified build script, source/change ledgers, and methodology documentation. Its README states that living-person records are withheld from the public copy and that changes to the verified tree require explicit owner approval.

### `gwen-training` — training curriculum and runner helper
**Evidence: README/TREE**

Contains Gwen's workflow/administration training curriculum, lesson prompts, approved-reference rules, and a small Python helper that sends prompts to a local runner. The README distinguishes completed/paused training from planned lessons and requires evidence labels rather than unsupported completion claims.

## Documentation priorities emerging from this pass

1. Continue function/class annotations in code-heavy repositories, prioritizing entry points, stateful workflows, data transformations, security boundaries, and destructive side effects.
2. Add source maps where a README describes a project but does not explain how the implementation is divided among modules.
3. Reconcile documentation that mixes historical baselines with current source state; preserve historical records rather than silently rewriting their dates.
4. Keep canonical/mirror/archive boundaries explicit across R Theory, Bible, and Lampy projects.
5. Document what commands write, overwrite, migrate, or deploy before documenting them as routine workflows.
6. Keep the proof/evidence taxonomy visible in mathematical, Bible-data, QA, and operational documentation.

This map is a documentation baseline, not an approval to consolidate repositories or a claim that every described capability was runtime-tested on 2026-12-06.
