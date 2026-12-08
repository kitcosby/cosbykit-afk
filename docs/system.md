Living document — last reviewed 2026-12-08 (Level-1 DFD added in this revision) — update these diagrams when adding features.

# cosbykit-afk — System-wide architecture

Profile-level view of the 19-repository `kitcosby` ecosystem as inventoried on 2026-11-04 and re-checked 2026-11-14: how research, applications, infrastructure, and external services relate. Repository roles are not interchangeable: mirrors, historical snapshots, distinct deployment targets, and separate proof corpora remain identified as such.

Repo families: **Bible corpus** (Bible, bible-project), **Bible applications** (BibleApp, BibleApp-pwa), **R Theory** (r-theory-rewrite, R-Theory, rtheory-), **Lampy** (lampy-installer, lampy-admin, lampy-single, lampy-deps, lampy-temp-backup), **QA** (qa-ceg), **Orchestration** (rad-pipeline), and **Research/ops** (euclid-proofs, genealogy, gwen-training, geometry-first). `cosbykit-afk` holds this ecosystem documentation.

**2026-12-08 revision:** Level-1 data flow diagram added as section 2 (section 1 context diagram and the database/ERD documentation, now section 3, are unchanged in content). The DFD is built bottom-up from the data stores inventoried in section 3a and uses the context diagram's external entities.

**2026-12-05 revision:** (1) **bible-project MCP gateway grew from 14 to 19 tools** (LAMPY-CR-001, PR #37 merged 2026-12-04): five dedicated inbox tools (`inbox_status`, `inbox_read`, `inbox_diagnostics` read-only; `inbox_ack`, `inbox_send` write) serve the Muse→GPT channel held in the deployment's gpt-queue (inbox message files + acknowledgement directory, accessed through pinned no-follow descriptors) — the gateway is now also the plugin-side endpoint of the Muse↔GPT queue channel. Hidden-verse suppression in the bible-project website was retired the same day (PR #38, Kit ruling); the `verses.hidden` column is retained inert. (2) **qa-ceg production set** (PRs #3/#4, 2026-12-04): the CEG model grew from 16 to **22 graphs** — bible-project splits now include api and greek (8 graphs), and a new target area models the gateway's PR #33 surface (4 graphs) — and two previously Lampy-local components gained a canonical home in qa-ceg: `ceg_api.py` (dependency-free HTTP API serving suite lists and run XML from the graphs) and `qa-nightly.sh` (preflight-by-default nightly orchestrator gated on the GPT queue's paradigm-cleanup status line, writing evidence reports into the queue). (3) Account re-check 2026-12-05: still 19 repositories (17 maintained + `rtheory-` archive + rad-pipeline pending Kit's decision).

**2026-11-14 revision:** (1) **NEW repository `rad-pipeline`** (created 2026-11-13, public, main) — the architecture-led RAD pipeline: a structured stage pipe (intake, contracts, evidence, scheduling, adapter work, reconciliation, acceptance) for evidence-first task orchestration, built by the Kit/GPT/Muse/Gwen team; its design authority lives in its own `docs/` (ARCHITECTURE, CONTRACTS, STATE-MACHINE, IMPLEMENTATION-PLAN WP0–WP7, INTEGRATION-MAP, DECISIONS) and its on-demand, unprivileged runner lives in the Lampy distro under the MCP gateway's projects root (`/home/mcpgw/projects/rad-pipeline/`, user `radpipe`, no daemon); pilot project is BibleApp QA. It is inventoried here; whether it joins this cron's maintained-diagram set is Kit's decision (flagged in the 2026-11-14 diagram-maintenance run) — its own `docs/ARCHITECTURE.md` is maintained by the RAD work packages. The account now lists 19 repositories: 17 maintained + the excluded `rtheory-` archive + rad-pipeline pending decision. (2) **bible-project gained the MCP gateway** (`mcp-gateway/`, 2026-11-12): an MCP server + OAuth 2.1 authorization server on the Lampy node (public via Tailscale Funnel) giving ChatGPT plugin access to the estate — 11 read-only tools (filesystem, git, SELECT-only PostgreSQL as `mcp_ro`, service probes) at Phase 4, plus Phase 5 write/execution tools (`fs_write`, `fs_edit`, `exec_run`, setuid root helper) — and the **Flask identity services** (JSON auth endpoints, HS256 identity-token issuer, translation-ownership enforcement, `no-store` word-ID phrase-options endpoint) that the BibleApp authoring flow runs on. Its Hebrew spelling-variant search was promoted to production 2026-11-12 in the separate database `bible_search_prod_20261111`. (3) **BibleApp's identity/authoring chain merged** (2026-11-09/12): the Express API now verifies Flask-issued tokens and enforces per-user translation ownership with an explicit CORS allowlist and private/no-store responses; its Hebrew vowel-variant routes were verified live against the shadow database 2026-11-12 (45/45). BibleApp is in the maintained set (Kit approved 2026-11-07 — the contrary note in the 2026-11-07 revision block below is superseded). (4) **BibleApp-pwa reached its production deployment** (2026-11-11): Vercel-hosted static client, single deployment-configured corpus API base (`config.js`), three independently configured service bases (corpus/auth Flask, authoring Express, static host), shell cache `byot-v20` / API cache `byot-api-v3` with network-only bypass for auth, authoring, word-options, and variant-search requests; its in-repo architecture doc is current at its HEAD. (5) **qa-ceg doctrine and model updates** (Kit, 2026-11-12): root one-and-only-one graph splits, success-never-unconstrained, stubs rotated per regression, a standing paradigm-cleanup hold on new graph generation, and the bible-project model split into 6 graphs (16 .ceg files total).

**2026-11-07 revision:** (1) bible-project completed its Greek extension — NT corpus (TR Greek + KJV NT + YLT NT, 66 books), the LXX witness layer with its MT crosswalk, the Byzantine and SBLGNT variant traditions, three gated alignment bridges (the SBLGNT bridge loaded into PostgreSQL 2026-11-06), the completed Phase 3 JSON API (`/api/verse`, `/api/chapter`, `/api/word`, `/api/search`), and semantic search over the pgvector verse-embedding store via the local Ollama service. (2) BibleApp-pwa — the PWA client of that API — gained its own `docs/architecture.md` in this run (its first). (3) lampy-installer's v2 flow gained the optional pre-sign-in boot tasks (`LampyStackBoot`, `LampyNetRebind`), the flock-guarded boot script (BOOT_VERSION 3), and the split pgai workers (`pgai-worker-rtheory`, `pgai-worker-bible`). (4) geometry-first absorbed the local proof pile (proofs/ now 243 files; E6 campaign, so(11)/so(16) ladder, blending, Clifford gluing among the new working areas) — its `docs/architecture.md` has existed and been maintained since 2026-10-24, correcting the stale note in the 2026-10-24 revision block below. (5) The account listing still totals 18 repositories; `BibleApp` (created 2026-11-03) is among them and is documented in the inventory below. **[Superseded 2026-11-07 the same day: Kit approved adding BibleApp to the maintained set; its `docs/architecture.md` was created and pushed that day (commit df6ec60c). The 2026-11-14 revision above records its current state.]**

**2026-10-24 revision:** geometry-first is a NEW repository (created 2026-10-08) — the geometry-first unification corpus (only PROVED/CHECKED results, a clean break from E8), added to the Research family below; it has no `docs/architecture.md` yet, and whether it joins the maintained-diagram set is Kit's decision (flagged in the 2026-10-24 run). **[Superseded 2026-11-07: Kit approved it the same day; `docs/architecture.md` was created 2026-10-24 and geometry-first is maintained.]** Also updated: the bible-project website's PostgreSQL migration and variants campaign, the lampy-admin Windows dashboard, and lampy-installer v2 (including its new installer → bible-project Bible-website fetch).

## 1. System-wide context diagram

The repository subsystems, with external entities and the data flows between them. Dotted flows are intended or not-directly-observed links (see Grounding notes).

```mermaid
flowchart TB
    Kit["Kit - developer and researcher"]
    Readers["End users and readers"]
    GH["GitHub"]
    DH["Docker Hub and GHCR"]
    SRC["Public data sources"]
    OLL["Ollama model distribution"]
    GPT["ChatGPT - architecture, testing, and evidence-review partner"]

    subgraph BIBLEFAM["Bible corpus"]
        bible["Bible (historical copy)"]
        bibleproj["bible-project"]
    end

    subgraph BIBLEAPPS["Bible applications"]
        bibleapp["BibleApp (React/API workspace)"]
        byotpwa["BibleApp-pwa (static offline PWA)"]
    end

    subgraph RTFAM["R Theory family"]
        rtrewrite["r-theory-rewrite"]
        rtheory["R-Theory"]
    end

    subgraph LAMPYFAM["Lampy family"]
        installer["lampy-installer"]
        admin["lampy-admin"]
        single["lampy-single"]
        deps["lampy-deps"]
        tempbackup["lampy-temp-backup"]
    end

    subgraph QAFAM["QA"]
        qaceg["qa-ceg"]
    end

    subgraph RADFAM["Orchestration"]
        radpipe["rad-pipeline"]
    end

    subgraph RESFAM["Research and ops"]
        euclid["euclid-proofs"]
        genealogy["genealogy"]
        gwentrain["gwen-training"]
        geofirst["geometry-first"]
    end

    Kit -->|"maintains"| BIBLEFAM
    Kit -->|"maintains"| RTFAM
    Kit -->|"maintains"| LAMPYFAM
    Kit -->|"maintains"| QAFAM
    Kit -->|"maintains"| RESFAM
    Kit -->|"approvals"| RADFAM

    SRC -->|"OSHB KJV YLT source texts"| bibleproj
    SRC -->|"Greek sources (TR, LXX, Byzantine, SBLGNT)"| bibleproj
    SRC -->|"public source material"| genealogy

    bible -->|"superseded by - corpus lineage"| bibleproj
    bibleproj -->|"translation website"| Readers
    bibleapp -->|"workspace application and API"| Readers
    byotpwa -->|"static/offline translation client"| Readers
    byotpwa -->|"read-only JSON API GETs (/bible/api/...)"| bibleproj
    byotpwa -->|"account sign-in and identity token exchange"| bibleproj
    byotpwa -->|"owner-scoped authoring API calls"| bibleapp
    bibleproj -->|"MCP gateway tools with OAuth authorization"| GPT
    GPT -->|"queue tasks, reviews, and merges"| radpipe
    radpipe -->|"pilot cycles: BibleApp QA"| bibleapp
    radpipe -.->|"CEG generation gate (paradigm cleanup)"| qaceg
    installer -->|"Bible website files on fresh install (v2)"| bibleproj

    geofirst -->|"proved theorems, tables, and proof scripts"| GH

    rtrewrite -->|"research pages mirror"| rtheory
    rtrewrite -->|"site-dist branch for deploy"| admin
    admin -->|"deployed theory site"| Readers
    admin -->|"forum read and write"| Readers

    GH -->|"release chunks"| installer
    installer -->|"WSL distro, boot task, and optional pre-sign-in boot tasks"| admin
    single -->|"container image"| DH
    deps -->|"wheelhouse and ollama-donor release assets"| single
    OLL -.->|"model distribution mirror - intended"| deps
    tempbackup -.->|"snapshot of forum-stack tree"| admin

    qaceg -->|"qa-labeled issues"| GH
    qaceg -->|"QA report with repro steps"| Kit
    rtrewrite -.->|"commits and behavior under test"| qaceg
    bibleproj -.->|"commits and behavior under test"| qaceg
    admin -.->|"commits and behavior under test"| qaceg
    installer -.->|"commits and behavior under test"| qaceg

    euclid -->|"proof archive"| GH
    genealogy -->|"public GEDCOM"| GH
    GH -->|"serves public repos"| Readers
```

## 2. Level-1 data flow diagram

Decomposition of the context diagram (section 1) into the estate's major subsystems. External entities are named exactly as in the context diagram; data stores D1–D19 correspond to the stores inventoried in section 3a. Every process has at least one input and one output, and every flow is labeled with the data it carries.

```mermaid
flowchart TB
    Kit["Kit - developer and researcher"]
    Readers["End users and readers"]
    GH["GitHub"]
    DH["Docker Hub and GHCR"]
    SRC["Public data sources"]
    OLL["Ollama model distribution"]
    GPT["ChatGPT - architecture, testing, and evidence-review partner"]

    P1["1.0 Build and maintain the Bible corpus"]
    P2["2.0 Serve the Bible website and JSON API"]
    P3["3.0 Provide Bible application authoring"]
    P4["4.0 Publish and deploy R Theory research"]
    P5["5.0 Install and administer the Lampy stack"]
    P6["6.0 Provide MCP gateway access to the estate"]
    P7["7.0 Model and test systems with CEG QA"]
    P8["8.0 Orchestrate evidence-first work"]
    P9["9.0 Maintain research and operations corpora"]

    D1[("D1 bible.db - frozen v1 corpus")]
    D2[("D2 bible_v2.db - Bible build corpus")]
    D3[("D3 bible - live Bible corpus, PostgreSQL")]
    D4[("D4 bible_app - Bible application data, PostgreSQL")]
    D5[("D5 Spelling-variant search database")]
    D6[("D6 Hebrew variant shadow database")]
    D7[("D7 Forum database")]
    D8[("D8 Euclid vectors and claim ledger files")]
    D9[("D9 Public GEDCOM and genealogy change ledger")]
    D10[("D10 Installer manifest and release assets")]
    D11[("D11 R Theory document tree and research mirror files")]
    D12[("D12 Theorem and table files")]
    D13[("D13 CEG model files and generated test suites")]
    D14[("D14 Bug database and ledger")]
    D15[("D15 MCP gateway runtime stores")]
    D16[("D16 RAD pipeline contracts and evidence")]
    D17[("D17 BibleApp workspace and PWA browser-local stores")]
    D18[("D18 Lampy build and snapshot files")]
    D19[("D19 Gwen-training curriculum documents")]

    SRC -->|"OSHB, KJV, and YLT source texts and Greek source texts"| P1
    Kit -->|"corpus maintenance instructions"| P1
    D1 -->|"frozen v1 corpus lineage data"| P1
    P1 -->|"normalized corpus records"| D2
    D2 -->|"synced corpus, variant, and Greek data"| P1
    P1 -->|"live corpus data"| D3
    P1 -->|"spelling-variant embeddings and search copies"| D5
    P1 -->|"Hebrew variant snapshot data"| D6
    P1 -->|"verse embedding data"| D3

    Readers -->|"corpus read and search requests"| P2
    D3 -->|"corpus verses, words, and search results"| P2
    D4 -->|"user accounts, translations, and word choices"| P2
    D5 -->|"spelling-variant search results"| P2
    P2 -->|"translation website pages and JSON API responses"| Readers
    P2 -->|"user translations, word choices, and reading positions"| D4
    P2 -->|"Flask identity tokens"| P3

    Readers -->|"sign-in and authoring requests"| P3
    D6 -->|"Hebrew vowel-variant data"| P3
    D17 -->|"workspace application and browser-local rendering choices"| P3
    P3 -->|"owner-scoped authored translations"| Readers
    P3 -->|"owner-scoped translation data"| D4
    P3 -->|"workspace and client state updates"| D17

    Kit -->|"research manuscripts and site updates"| P4
    D11 -->|"document tree, sections, figures, and mirror pages"| P4
    P4 -->|"revised document tree and research mirror files"| D11
    P4 -->|"published research pages and site-dist deployment files"| GH
    P4 -->|"deployed theory site and forum content"| P5

    Kit -->|"installation and administration instructions"| P5
    GH -->|"release chunks and repository files"| P5
    OLL -->|"model distribution assets"| P5
    D10 -->|"installer manifest and chunk metadata"| P5
    D18 -->|"build context, dependency assets, and snapshot files"| P5
    D7 -->|"forum users, threads, and posts"| P5
    P5 -->|"install log records"| D10
    P5 -->|"forum account and content records"| D7
    P5 -->|"revised build and snapshot files"| D18
    P5 -->|"container image"| DH
    P5 -->|"forum, console, and deployed theory site services"| Readers
    P5 -->|"installation and administration status"| Kit

    GPT -->|"MCP tool calls and inbox messages"| P6
    D15 -->|"hashed access tokens and OAuth client records"| P6
    D3 -->|"SELECT-only corpus query results"| P6
    P6 -->|"gateway tool results and inbox acknowledgements"| GPT
    P6 -->|"token, OAuth, and inbox acknowledgement records"| D15
    P6 -->|"authorized filesystem, git, and service-probe results"| Kit

    P2 -->|"commits and behavior under test"| P7
    P4 -->|"commits and behavior under test"| P7
    P5 -->|"commits and behavior under test"| P7
    D13 -->|"CEG graphs and generated test suites"| P7
    D14 -->|"bug records and ledger entries"| P7
    P7 -->|"revised CEG graphs and generated test suites"| D13
    P7 -->|"revised bug records and ledger entries"| D14
    P7 -->|"qa-labeled issues"| GH
    P7 -->|"QA report with repro steps"| Kit

    Kit -->|"approvals"| P8
    GPT -->|"queue tasks, reviews, and merges"| P8
    D16 -->|"stage contracts, schemas, and evidence records"| P8
    P8 -->|"revised contracts and appended evidence records"| D16
    P8 -->|"pilot QA work assignments"| P3
    P8 -->|"CEG generation gate requests"| P7
    P8 -->|"acceptance evidence"| GPT

    Kit -->|"research and source material"| P9
    SRC -->|"public source material"| P9
    D8 -->|"Euclid chunks and claim status records"| P9
    D9 -->|"GEDCOM persons, families, and change ledger entries"| P9
    D12 -->|"theorems, validated tables, and proof scripts"| P9
    D19 -->|"lessons, lesson plans, and prompts"| P9
    P9 -->|"revised Euclid chunks and claim ledger files"| D8
    P9 -->|"verified GEDCOM and change ledger updates"| D9
    P9 -->|"proved theorems, tables, and proof scripts"| D12
    P9 -->|"revised curriculum documents"| D19
    P9 -->|"proof archives and public GEDCOM"| GH
    GH -->|"served public repository content"| Readers
```

## 3. Systemwide database documentation

### 3a. Data store inventory

| Store | Owning repo(s) | Key entities | Notes |
|---|---|---|---|
| bible.db (SQLite, read-only) | bible | 11 corpus tables, 264217 words | Frozen v1 corpus; superseded by bible-project |
| bible_v2.db (SQLite, build corpus) | bible-project | 24 normalized tables, 264217 words, plus witness_verses and verse_notes; Greek build tables (gnt_, gntb_, gnts_ sets, lxx_ tables) added 2026-11-04 | v2 schema: books, verses, words, strongs (+components, sources), morph patterns/segments, root tiers, lexicon + 4 child tables, glosses, kjv_words, kjv_renderings, ylt_verses, ylt_renderings, word_alignment, word_variants, morph_variants. The variant and Greek builders write this file; the website no longer reads it directly (see the PostgreSQL rows) |
| bible (PostgreSQL) | bible-project website | corpus tables, word_variants (textual), witness_verses, verse_notes, gnt_verses/gnt_words, gnt_alignment, gnt_ylt_renderings, gntb_/gnts_ tradition sets and bridges, gnt_variants, lxx_books/lxx_verses/lxx_words/lxx_crosswalk, ylt_verses_embedding_store | Live corpus since the 2026-10-09 PostgreSQL migration; variants and verse-scale witness data synced from bible_v2.db by export_sync.py, Greek data by export_sync_gnt.py (SBLGNT bridge PG-loaded 2026-11-06). Corpus is now 66 books: OT Hebrew track + NT Greek track (TR primary; Byzantine and SBLGNT as variant traditions) + LXX witness layer. The embedding store (pgvector, 31,102 verses) backs /api/search via the local Ollama embedding service |
| bible_app (PostgreSQL) | bible-project website | app_user, translation (with owner_id), other_option, user_accounts, lemma_default, word_choice, reading_position | Website writes; corpus stays read-only. word_choice (2026-10-09) replaced the user_data choice byte files |
| Derived alignment/variant rows | bible-project | word_alignment, word_variants (spelling + textual: MT Kethiv/Qere, SP, DSS witnesses), morph_variants 28 rows; Greek bridges: gnt_alignment + gnt_ylt_renderings (TR), gntb_ bridge (Byzantine), gnts_ bridge (SBLGNT) | Derived-data stage output; textual variants added by the Oct 14–17 campaign (Kethiv/Qere, Samaritan, Dead Sea Scrolls; Syriac is verse-scale only); Greek bridges built and gated Nov 3–6 (Byzantine 100% same-verse consistency; SBLGNT counts verified PG == SQLite on load) |
| Forum database | lampy-admin (forum app) | users, categories, threads, posts, forum_events, docs, forum_daily, mail_user_roles | Console borrows forum users table for auth |
| Euclid vectors SQLite | euclid-proofs | 606 Elements chunks, FTS5 index | Embedded via Ollama for lookup |
| Claim ledger files | euclid-proofs | 493 proved, 79 checked, 209 asserted, 32 incomplete | Per-book claim files under trig_proof |
| Public GEDCOM | genealogy | persons, families | Verified-only copy; private working file not published |
| Change ledger | genealogy | applied research proposals | Two-track admission rulebook in verified/VERIFIED.md |
| Installer manifest | lampy-installer | manifest.json v2.0.0, 14 chunks (file key, derived tarball), install log | No persistent runtime data model; v2 installer also builds PostgreSQL from source, sets up the forum database (including the split pgai-worker-rtheory / pgai-worker-bible supervisor programs), and fetches the Bible website from bible-project. Optional pre-sign-in boot tasks (LampyStackBoot, LampyNetRebind; -WithBootTasks or interactive yes) and the flock-guarded lampy-boot.sh (BOOT_VERSION 3) are Windows/WSL runtime state, not repo data |
| Windows dashboard state | lampy-admin | none (in-memory HTTP serving) | lampy-admin-win.ps1 (2026-10-13): Windows-side dashboard on 127.0.0.1:8899, commands via wsl.exe, psql via the distro; owns no database |
| Theorem and table files | geometry-first | 27 PROVED theorems + separately counted Lie campaign (theorems/INDEX.md), validated tables, Sage proof scripts, Pascal layer | No database; only PROVED/CHECKED content, clean break from E8 (created 2026-10-08). proofs/ grew to 243 files in the 2026-11 syncs (E6 campaign, so(11)/so(16) ladder, blending, Clifford gluing, Kostant-Dirac, pure spinor, fermion miniature working areas, not yet indexed theorems); docs/architecture.md maintained since 2026-10-24 |
| BibleApp workspace | BibleApp | React/Vite translation client (prototype), Express API server, generated API client, mockup sandbox | pnpm monorepo. Since 2026-11-12 the Express API on main verifies Flask-issued HS256 identity tokens and enforces per-user translation ownership (CORS allowlist, private/no-store responses); deployed on Lampy under Supervisor (`bible-app-api`, port 8799, Apache `/api/` proxy) from a repo checkout that can lag main. Hebrew vowel-variant routes serve the shadow database (below) read-only, verified live 2026-11-12 (45/45). Drizzle schema still has no application tables. In the maintained-diagram set since 2026-11-07 (Kit's approval) |
| BibleApp static PWA | BibleApp-pwa | Browser-local rendering choices (localStorage); service-worker caches for app shell (byot-v20) and public JSON API responses (byot-api-v3) | Static/offline client in production on Vercel (2026-11-11); three deployment-configured service bases in `config.js` (corpus API, Flask auth, Express authoring); auth, authoring, word-options, and variant-search requests bypass the shared API cache (network-only, no-store honored). Account-backed authoring documented in its own docs/architecture.md (current at HEAD f6515c12). Falls back to a labeled built-in Genesis 1:1–5 sample when the API is unreachable |
| Document tree | r-theory-rewrite | books, sections, figures, claims | Static site source; structure modeled, no database |
| Research mirror files | R-Theory | research pages (HTML), BRANCHING.md Lie branching library, tables/ diagonal CSVs | Backup mirror of r-theory-rewrite research pages; the Fourier / IO-word operator diagonal tables and the 55-branching Lie census were added 2026-11-03 |
| Build context | lampy-single | Dockerfile, supervisord conf, forum source | Produces container image; no runtime data |
| Dependency release assets | lampy-deps | build-deps-v1 release: 7 assets (~7.8 GiB) | wheelhouse.tar.part00-02 + ollama-donor.tar.part00-03; git tree holds only README + docs |
| Code snapshot | lampy-temp-backup | 108 tracked files on 2026-11-04, including control-plane, DB-console, payments, installer, and legacy modules | Historical snapshot; substantial unique material remains to be reviewed before any archival decision |
| Curriculum docs | gwen-training | lesson plan, lessons, prompts | No persistent data model |
| CEG model files | qa-ceg | ceg/*.ceg graphs: inputs, constraints (root O split), effects, requirements, stub paths | 22 graphs (2026-12-04 production set): bible-project x8 (monolith + account, api, greek, interlinear, variants, verse, word), mcp-gateway-pr33 x4, forum x3, lampy-installer x5, profile, r-theory-rewrite. qa-ceg also hosts `ceg_api.py` (HTTP suite/XML service) and `qa-nightly.sh` (nightly orchestrator) since 2026-12-04. Doctrine updated 2026-11-12 (Kit): root one-and-only-one split, success never unconstrained, stubs rotated each regression; standing paradigm-cleanup hold on new generation |
| Generated test suites | qa-ceg | suites/*.tests.md (published), *.tests.json (private) | ceg.py enumerates all combos; exit code = uncovered requirement count |
| Bug database and ledger | qa-ceg | bugs.db (private), PRIVATE_LEDGER.md (private export) | Two-way sync with GitHub qa-labeled issues |
| MCP gateway runtime stores | bible-project (deployment) | hashed access tokens, OAuth clients, authorization codes, refresh tokens; mcp_ro PostgreSQL role | File-backed in the Lampy deployment's `/home/mcpgw/secrets/` (mode 0600), never committed; gateway (`mcp-gateway/`) serves ChatGPT plugin tool calls — filesystem, git, SELECT-only PG, service probes, plus Phase 5 write/exec tools via a setuid root helper |
| Spelling-variant search database | bible-project | bible_search_prod_20261111 (PostgreSQL): word_variant_embeddings 528,565 rows, search copies of word_variants/words/verses/books, rollback snapshot words_merge_rollback_20261112 | Production since 2026-11-12; Flask reads it as `bible_search_prod_ro` (SELECT-only) via `BIBLE_VARIANT_SEARCH_DATABASE_URL`; backs `GET /api/search/variants` |
| Hebrew variant shadow database | bible-project / BibleApp | bible_hebrew_variant_shadow_20261107 (PostgreSQL): variant group/member tables | Frozen 2026-11-07 snapshot estate, excluded from synchronization by design; backs BibleApp's read-only Hebrew vowel-variant routes |
| RAD pipeline contracts and evidence | rad-pipeline | schemas/ (versioned JSON schemas), radpipe/ stage modules (intake, contracts, evidence, scheduler, adapters, reconciliation, acceptance) | Repo holds contracts, schemas, and docs; the runner executes on demand in the Lampy distro under `/home/mcpgw/projects/rad-pipeline/` (unprivileged user `radpipe`, no daemon). Evidence is append-only and content-hashed per the repo README |

### 3b. Cross-system entity relationships

Key entities per database and how they relate within and across systems.

```mermaid
erDiagram
    BOOKS ||--o{ VERSES : contains
    VERSES ||--o{ WORDS : contains
    WORDS ||--o{ WORD_ALIGNMENT : aligns
    WORDS }o--|o STRONGS : tagged_with
    STRONGS ||--o{ GLOSSES : glossed_by
    VERSES ||--o| GNT_VERSES : has_tr_text
    GNT_VERSES ||--o{ GNT_WORDS : contains
    VERSES ||--o{ GNT_VARIANTS : variant_status_in
    VERSES ||--o{ LXX_CROSSWALK : mt_side
    LXX_VERSES ||--o{ LXX_CROSSWALK : lxx_side
    VERSES ||--|| VERSE_EMBEDDING : embedded_as
    APP_USER ||--o{ TRANSLATION : owns
    USER_ACCOUNTS ||--o{ TRANSLATION : owns_as
    TRANSLATION }o--o{ WORDS : targets
    TRANSLATION ||--o{ OTHER_OPTION : adds
    FORUM_USER ||--o{ FORUM_POST : writes
    FORUM_THREAD ||--o{ FORUM_POST : contains
    FORUM_USER ||--o{ FORUM_EVENT : generates
    EUCLID_BOOK ||--o{ CLAIM : contains
    VECTOR_CHUNK }o--|| EUCLID_BOOK : indexes
    PERSON ||--o{ FAMILY : member_of
    MANIFEST ||--o{ CHUNK : contains
    RTHEORY_BOOK ||--o{ RTHEORY_SECTION : contains
    RTHEORY_SECTION ||--o{ RTHEORY_CLAIM : states
    PRODUCT ||--|| CEG_FILE : modeled_by
    CEG_FILE ||--|| TEST_SUITE : generates
    TEST_SUITE ||--o{ TEST_CASE : contains
    TEST_CASE ||--o{ BUG_REPORT : fails_as
    BUG_REPORT }o--|| GITHUB_ISSUE : files_as

    BOOKS {
        int book_id PK
        string name_en
        string name_he
    }
    VERSES {
        int verse_id PK
        int book_id FK
        int chapter
        int verse
    }
    WORDS {
        int word_id PK
        int verse_id FK
        string pointed
        string strongs FK
    }
    STRONGS {
        string strongs PK
        string language
    }
    GLOSSES {
        string strongs FK
        string source
        string gloss
    }
    WORD_ALIGNMENT {
        int alignment_id PK
        int hebrew_word_id FK
        int kjv_word_id FK
        int ylt_rendering_id FK
        string syntactic_role
    }
    GNT_VERSES {
        int gnt_verse_id PK
        int corpus_verse_id FK
        string text
    }
    GNT_WORDS {
        int gnt_verse_id FK
        int position
        string surface
        string strongs FK
        string morph
    }
    GNT_VARIANTS {
        int corpus_verse_id FK
        string tradition
        string status
        string detail
    }
    LXX_VERSES {
        int verse_id PK
        string text
    }
    LXX_CROSSWALK {
        int mt_verse_id FK
        int lxx_verse_id FK
        string osis FK
        string relation
    }
    VERSE_EMBEDDING {
        int verse_id PK_FK
        string chunk
        vector embedding
    }
    APP_USER {
        int user_id PK
        string name
    }
    TRANSLATION {
        int translation_id PK
        int user_id FK
        string name
    }
    OTHER_OPTION {
        int option_id PK
        int translation_id FK
        string text
    }
    FORUM_USER {
        int id PK
        string name
    }
    FORUM_THREAD {
        int id PK
        string title
    }
    FORUM_POST {
        int id PK
        int thread_id FK
        int user_id FK
        string body
    }
    FORUM_EVENT {
        int id PK
        string kind
    }
    EUCLID_BOOK {
        string book_id PK
    }
    CLAIM {
        string claim_id PK
        string status
    }
    VECTOR_CHUNK {
        int id PK
        string text
    }
    PERSON {
        string indi_id PK
        string name
        string verified_note
    }
    FAMILY {
        string fam_id PK
    }
    MANIFEST {
        string tag PK
        string url
    }
    CHUNK {
        string name PK
        string sha256
    }
    RTHEORY_BOOK {
        string book_id PK
        string title
    }
    RTHEORY_SECTION {
        string section_id PK
    }
    RTHEORY_CLAIM {
        string claim_id PK
        string status
    }
    PRODUCT {
        string name PK
    }
    CEG_FILE {
        string name PK
    }
    TEST_SUITE {
        string ceg_name PK
        int combo_count
    }
    TEST_CASE {
        string case_id PK
        string verdict
    }
    BUG_REPORT {
        int bug_id PK
        string title
        string repro
    }
    GITHUB_ISSUE {
        int number PK
        string repo
    }
```

The bible-project corpus entities above are schema-exact (v2, `schema_v2.sql`); the Greek extension entities (GNT_VERSES, GNT_WORDS, GNT_VARIANTS, LXX_VERSES, LXX_CROSSWALK, VERSE_EMBEDDING) are grounded in `website/app_v2.py`'s queries at HEAD (see bible-project's own Grounding notes). Remaining entities are representative except where a repo draft documents them (bible-project website tables, forum tables, genealogy GEDCOM entities, qa-ceg model entities).

Cross-database links (by design, not by foreign key):

- `TRANSLATION.targets -> WORDS`: the bible-project website writes user translations against the read-only corpus. Since 2026-10-09 the corpus lives in the PostgreSQL `bible` database and website data in the PostgreSQL `bible_app` database; per-word choices are `word_choice` rows (sparse, absent = choice 0), not byte files.
- `BibleApp-pwa -> bible-project`: the PWA is a client of the bible-project JSON API through a single deployment-configured base (`config.js`; the old public-funnel/tailnet probing was removed 2026-11-08). Public corpus reads are GET-only; account flows use the Flask JSON auth endpoints (session cookie + CSRF, then a five-minute HS256 identity token held in memory only). It holds no server-side state of its own; reader choices live in the browser's localStorage, with account-backed choices served by the Express authoring API. Its architecture is documented in BibleApp-pwa's own `docs/architecture.md` (created 2026-11-07, current at HEAD).
- `BibleApp -> bible-project`: the Express authoring API verifies the identity tokens the bible-project Flask service issues and derives translation ownership from the verified subject; the two repos share the `bible_app` authoring estate's contract, not a database connection of BibleApp's own (its Drizzle schema has no application tables).
- `bible-project -> ChatGPT (MCP gateway)`: the gateway subsystem exposes the Lampy estate (corpus PostgreSQL as SELECT-only `mcp_ro`, gateway-owned git clones, fixed file roots, service probes; Phase 5 adds scoped write/exec) to the ChatGPT plugin client under OAuth 2.1 with out-of-band owner approval (`gw_admin.py`). This is the channel through which GPT's queue and review work reaches Lampy. Since 2026-12-04 (LAMPY-CR-001) the gateway also carries the Muse→GPT inbox channel: five dedicated inbox tools over the gpt-queue inbox/acks store, so GPT reads and acknowledges Muse's queue messages through the same plugin connection.
- `rad-pipeline -> the estate`: the RAD pipeline orchestrates work across repos through declared stage contracts; its runner sits under the MCP gateway's projects root so the Lampy plugin can reach it, its pilot is BibleApp QA, and its CEG generation stays gated on qa-ceg's paradigm-cleanup hold. Kit holds approvals; GPT reviews; Muse builds/verifies; Gwen assists inside her trust boundary.
- `lampy-installer -> bible-project`: since installer v2.0.0 (2026-10-07/10), a fresh install fetches the current Bible website files (`app_v2.py`, `papyrus-tile.png`) from `kitcosby/bible-project` (master, website/) into the distro — the installer now depends on bible-project, not only on its own release chunks.
- `lampy-installer -> Lampy stack configuration`: the installer's forum setup (setup-forum-v2.py) now installs the split pgai workers — `pgai-worker-rtheory` embeds the R Theory corpus and `pgai-worker-bible` embeds the Bible corpus, separately — so the embedding pipelines for two other families are configured from this repo. Its optional pre-sign-in tasks (LampyStackBoot, LampyNetRebind) start that same stack before user sign-in.
- `geometry-first` stands apart from the R Theory family by design: it is the clean-break, proved-only corpus (native operators, no E8) and does not feed r-theory-rewrite; the trigonometry/manuscript audit continues in r-theory-rewrite separately.
- `bible.bible.db -> bible-project.bible_v2.db`: lineage only. The bible copy is the frozen v1 corpus and superseded; bible-project rebuilt it, extended it (U-8/U-9 repairs, YLT alignment, Flask website), and normalized it to the v2 schema. The v1 `bible.db` is retained as a frozen baseline; the live website serves v2 since the 2026-09-28 cutover (verified live then).
- `FORUM_USER` is shared: lampy-admin's console authenticates against the forum's users table rather than keeping its own account store.
- `r-theory-rewrite -> lampy-admin`: the console pulls the site-dist branch and deploys the static theory site; no shared database involved.
- `qa-ceg -> GitHub issues`: the QA system files `qa`-labeled bug reports on r-theory-rewrite, lampy-installer, bible-project, and qa-ceg itself (forum/profile are ledger-only, no repo); a private `bugs.db` stays synced two-way with GitHub.

## Grounding notes

- OBSERVED: every repo's purpose, file tree, and README-derived flows come from the per-repo drafts in ~/workspace/sad-docs/drafts/, each researched via the GitHub API (README + recursive tree + key files).
- OBSERVED: installer release chunks from GitHub; installer creates the WSL distro that lampy-admin runs inside; admin pulls r-theory-rewrite site-dist; R-Theory is a declared backup mirror of r-theory-rewrite research pages; bible is declared superseded by bible-project.
- OBSERVED (2026-09-28): lampy-deps now carries the `build-deps-v1` release (7 assets, ~7.8 GiB: wheelhouse.tar.part00-02 + ollama-donor.tar.part00-03, created 2026-09-27) that supplies the lampy-single build — the deps→single flow is drawn solid. The Ollama distribution→deps mirror flow remains INFERRED (wheels/binaries reached the release via staging scripts, not a direct upstream transfer); no files are committed to the lampy-deps git tree itself (README + docs only).
- INFERRED: the tempbackup -> admin restore direction. The repo is a verified snapshot of the forum-stack tree; no restore procedure was observed.
- INFERRED: exact table and key names in the systemwide ERD are representative, not schema-exact, except where a repo draft documents them (bible-project corpus and website tables, forum tables, genealogy GEDCOM entities, qa-ceg model entities). See each repo's Grounding notes for the precise level of certainty.
- OBSERVED: `qa-ceg` (created 2026-09-28) is the 14th repository and a new QA family. Its repo tree (16 files), README, `ceg/profile.ceg` format, and `qa_daily.py` phases (detect → regen → test → issues → sync) were read via the GitHub API; measured suite sizes (bible-project v2: 13,824 combos; lampy-installer: 2,880 combos) are 2026-09-28 recorded results.
- OBSERVED: bible-project v2 normalization (`schema_v2.sql`, 24 tables, `schema_v2.md`): migration verification 2026-09-28 — 66.9 s over 264,217 words, 0 FK violations, lexicon round-trips 0 mismatches on 126,869 rows; live cutover DONE 2026-09-28 ~17:15 PDT on Kit's authorization — `app_v2.py` serves `/bible` live (verified 200); the pre-cutover `/bible-v2` staging copy on port 5058 was observed 2026-09-28, its post-cutover role not re-verified.
- OBSERVED (bible-project commits 7b7b03e8 + f323dfca, 2026-10-06): the website schema gained `user_accounts` (real logins: `/signup`, `/login`, `/logout`) and `lemma_default` (sticky lemma-default choices); `translation.owner_id` → user_accounts (NULL = legacy/anonymous). `/variants` now serves only academic/textual variants (Kit 2026-10-01, implemented — the 2026-10-03 revision's PENDING item).
- OBSERVED (2026-10-24 run, bible-project HEAD 18ef982a): website migrated to PostgreSQL (`bible` corpus + `bible_app` app data, psycopg2, Kit 2026-10-09, administrable via the Lampy admin tool); `word_choice` normalized table replaced the choice byte files; `reading_position` and the two-doors `/read` redesign landed; the variants campaign added MT/SP/DSS textual rows to `word_variants` and the Syriac verse-scale tables `witness_verses`/`verse_notes`, synced to PostgreSQL by `export_sync.py`. The 2026-10-10 architecture-docs commit for the login system was lost in the 2026-10-18 lineage merge; the per-repo doc was restored and extended in the same 2026-10-24 run.
- OBSERVED (2026-10-24 run): lampy-admin gained `lampy-admin-win.ps1` (Windows dashboard, 127.0.0.1:8899, 12-concurrent runspace pool, wsl.exe + psql administration, 2026-10-13); lampy-installer v2.0.0 is the production installer (14 chunks, client-side PostgreSQL build, forum setup, Bible-website fetch from bible-project).
- OBSERVED (2026-10-24 run): `geometry-first` (created 2026-10-08, public, "Geometry-first unification: only proven theorems, tables, and documents. Clean break from E8.") is a new repository on the kitcosby account — the account now lists 16 repos, of which 15 are maintained and `rtheory-` remains the excluded archive. geometry-first has no `docs/architecture.md` (GET returned 404); adding it to the maintained diagram set needs Kit's decision. **[Superseded the same day and confirmed 2026-11-07: Kit approved; `docs/architecture.md` was created and pushed 2026-10-24 (commit fb03a48a) and geometry-first is in the maintained set.]**
- OBSERVED (2026-11-07 run, GitHub account listing): the account lists 18 repositories — the 16 maintained repos plus the excluded `rtheory-` archive and `BibleApp` (created 2026-11-03T18:25:56Z, main, no description). BibleApp is inventoried in this document (2026-11-04 audit) as a private React/API workspace, and bible-project's commit a83a319c (2026-11-03) records "BibleApp-pwa canonical at aff8289; BibleApp off-limits". It has no per-repo architecture doc in the maintained set; whether it joins the set or is formally excluded is flagged for Kit's decision in the 2026-11-07 run.
- OBSERVED (2026-11-07 run, bible-project commits 2026-11-03…07 and `website/app_v2.py` at HEAD a3cd9e9d): the Greek extension described in the header — NT extension (097c7f11), LXX witness layer (ac68d110, DanTh primary per Kit's ruling), GNT variant witnesses (fb6fd32d), the three alignment bridges (5b8d40c5 Byzantine PG-synced; a9ad64d3 SBLGNT gated in SQLite; 9abd3bfa SBLGNT loaded into PostgreSQL 2026-11-06 with counts verified PG == SQLite), variant-tradition phrases served per word (a3cd9e9d), the completed Phase 3 API with CORS and the 404 contract (e35c20c7, 9be8af4f, b02867ab), and `/api/search` over `ylt_verses_embedding_store` via the local Ollama `nomic-embed-text` service (79cfaaba; store at 31,102 verses). Detail in bible-project's own `docs/architecture.md` (2026-11-07 revision).
- OBSERVED (2026-11-07 run, BibleApp-pwa at HEAD d915f4ac): the PWA's README documents the read-only GET-only `/bible/api` integration, the Genesis 1:1–5 labeled sample fallback, and localStorage-held rendering choices; `sw.js` at HEAD uses shell cache `byot-v16` (cache-first app shell) and API cache `byot-api-v2` (stale-while-revalidate, successful JSON only, 503 offline with no cache). Its `docs/architecture.md` was created in this run.
- OBSERVED (2026-11-07 run, lampy-installer commits 2026-11-03 and files at HEAD 52df03a9): the optional pre-sign-in boot tasks (`install-v2.ps1` step 10: LampyStackBoot S4U at startup running `lampy-stack-start.sh` via run-hidden.vbs — PostgreSQL first, stand-down if already running, then supervisord keepalive; LampyNetRebind at startup +2 min re-applying the Tailscale-to-WSL portproxy rule from the current tailnet IP; `-WithBootTasks` or interactive yes only; uninstall removes both), the flock-guarded boot script (`wsl-envfix.py` BOOT_VERSION 3, commit 52df03a9), and the split pgai workers in `setup-forum-v2.py` (commit 42d76ce3: legacy `pgai-worker` replaced by `pgai-worker-rtheory` + `pgai-worker-bible`).
- OBSERVED (2026-11-07 run, geometry-first commits 2026-11-02/05 and listings at HEAD 83c10989): INDEX status fixes and the Lie campaign section landed 2026-11-02 with the current Pascal sources; 96 proof scripts/notes landed 2026-11-05 (E6 campaign, so(11)/so(16) ladder, blending, Clifford gluing, Kostant-Dirac, pure spinor, fermion miniature) with E104 narrowed to its five tested patterns; `proofs/` lists 243 entries, `theorems/INDEX.md` still carries 27 PROVED pre-Lie theorems plus the separately counted Lie campaign.
- OBSERVED (2026-11-07 run, R-Theory commits 2026-11-03): the mirror gained the Lie branching library (BRANCHING.md: the 2026-11-03 census of 55 branchings, the E6 → SU(5) chain, hand-built restriction matrices) and 12 Fourier / IO-word operator diagonal tables (tables/ catalog updated) — content additions to the mirror; its declared backup-mirror role is unchanged (commit 12b840f3, 2026-11-05, clarifies scope and sync status).
- OBSERVED (2026-11-14 run, GitHub account listing via search): the account lists 19 repositories — the 17 maintained repos, the excluded `rtheory-` archive, and NEW `rad-pipeline` (created 2026-11-13T00:18:55Z, public, main). rad-pipeline's README and `docs/` listing were read at HEAD (README-WP2/WP3/WP4, docs/ARCHITECTURE.md 15,160 B, CONTRACTS, STATE-MACHINE, IMPLEMENTATION-PLAN, INTEGRATION-MAP, DECISIONS; `radpipe/` stage modules; `schemas/`). It is inventoried in this revision but NOT added to the maintained-diagram set — that is Kit's decision, flagged this run (same treatment as geometry-first 2026-10-24 and BibleApp 2026-11-07 before their approvals).
- OBSERVED (2026-11-14 run, commit review since the 2026-11-07 watermarks): bible-project 274 commits on master (MCP gateway Phases 4–5, Flask JSON auth + identity-token issuer + ownership enforcement, word-ID phrase endpoint, schema governance to 46 tables, hidden-verse repair, Hebrew variant search production promotion — detail in bible-project's own doc, updated this run); BibleApp 55 commits (identity/authoring merges PRs #10–#12, shadow-API verification 45/45 — its doc updated this run); BibleApp-pwa 58 commits (account-backed authoring, Hebrew spelling search mode, Vercel production deployment — its in-repo doc was updated by those same commits and is current at HEAD f6515c12, verified against `sw.js` byot-v20/byot-api-v3 and `config.js` bases; no diagram push needed); qa-ceg 5 commits (doctrine + graph split — its doc updated this run); r-theory-rewrite 3 commits (site snapshot, search repoint, works-cited reference — content only, no diagram change). All other maintained repos: 0 commits since their watermarks.
- OMITTED deliberately: the Facebook R Theory group, Tailscale, and Toetop host details are deployment/operations context, not repository architecture, and were not observed in the repos themselves. (The LampyNetRebind task's Tailscale IP query is in scope because it is implemented in lampy-installer's own scripts.)
