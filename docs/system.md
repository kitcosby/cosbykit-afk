Living document — last reviewed 2026-12-19 (diagram-audit rebuild: documentation-home identity corrected to the `kitcosby` account, gateway drawn at its live 35-tool state with the write/admin tier, admin dashboard port corrected to 8900, Apache James mail drawn in sections 1 and 2 closing R13, R-Theory mirror content propagated to sections 1/1b, repo-count inconsistency made explicit as finding R14 with its lead left UNCONFIRMED) — update these diagrams when adding features.

# cosbykit-afk — System-wide architecture

> Identity note: this document lives in the **`kitcosby/cosbykit-afk` repository on the active `kitcosby` GitHub account** — that repository is this estate's documentation home. The separate **`cosbykit-afk` GitHub account** is locked out — FINAL (2026-11-06), its 14 repositories dormant — and is not this document's home; it is drawn in section 1 only as a locked-out marker so the two are not confused.

Profile-level view of the `kitcosby` ecosystem as inventoried on 2026-11-04 and re-checked 2026-12-08: the account lists 21 repositories — 19 in the maintained-diagram set, plus the excluded `rtheory-` archive (not drawn), plus the new `kitcosby` profile-README repository (first commit 2026-12-09; whether it joins the maintained set is Kit's decision, flagged in the 2026-12-12 diagram-maintenance run). How research, applications, infrastructure, and external services relate. Repository roles are not interchangeable: mirrors, historical snapshots, distinct deployment targets, and separate proof corpora remain identified as such.

Repo families: **Bible platform** (bible-platform — the consolidation monorepo — with the standalone Bible, bible-project, BibleApp, BibleApp-pwa), **Lampy** (lampy-installer, lampy-admin, lampy-single, lampy-deps, lampy-temp-backup), **R Theory** (r-theory-rewrite, R-Theory), **QA and orchestration** (qa-ceg, rad-pipeline), **Research and ops** (euclid-proofs, geometry-first, gwen-training), and **Genealogy** (genealogy). This repository (`kitcosby/cosbykit-afk`, on the active `kitcosby` account) holds this ecosystem documentation.

**2026-12-19 revision (diagram-audit rebuild, closing the six gaps of the 2026-12-18 context-diagram audit, Appendix C §7):** (1) **Documentation-home identity corrected** — section 1's Profile node previously presented `cosbykit-afk` as the estate's living documentation home; the node now names the `kitcosby/cosbykit-afk` repository on the active `kitcosby` account, and the locked-out `cosbykit-afk` account (FINAL 2026-11-06, 14 dormant repositories) is drawn only as a locked-out marker (a dotted annotation link, carrying no data flows). (2) **Gateway drawn at its live state** — v2.1.0, **35 tools** (2026-12-18; `inbox_send_status` the 35th), Full / Data / Read-only tiers, `pg_query` across all 32 non-template databases, and the write/admin tier (`pg_write`, full admin) drawn in sections 1, 1a row 26, 1b, 2, 3a, and 3b; the 2026-12-12 revision's 34-tool state is superseded. (3) **Admin dashboard port corrected** — lampy-admin Windows admin v2 runs on **127.0.0.1:8900**; 8899 is held by artifact-catalog-web. Sections 1c and 3a corrected (section 2's grounding carried no port in this file; the dated 2026-10-24 grounding note below records the v1-era 8899 dashboard as history). (4) **Apache James mail drawn at system level, closing R13** — James (live since 2026-12-07, `lampy.taila7a335.ts.net`, tailnet-only per Kit's 2026-12-09 ruling, seven accounts: kit, muse, gpt, gwen, gemini, grok, claude) is now an external entity in sections 1 and 2 with the lanes' direct mail flows and the gateway's row-28 mail flows; mail is the primary inter-agent channel under the unified mail-first prompt. (5) **R-Theory mirror content propagated** — sections 1 and 1b now carry what section 3a already recorded: BRANCHING.md and the 12 IO-word operator tables (2026-11-03), and mirror content through Book 24 and the IO-word campaign (runs through 2317, PROVED). (6) **Repo-count framing made explicit, not reconciled** — a repo-count note in section 1 states the current header framing (21 total: 19 maintained + `rtheory-` archive + `kitcosby` profile-README, the last drawn dotted outside the boundary as pending Kit's decision) against the earlier dated counts, which stand as history; finding R14 records the inconsistency and the UNCONFIRMED reconciliation lead without applying it. The artifact catalog's database-section row remains as-is by Kit's ruling (pinned; not touched in this revision).

**2026-12-12 revision:** (1) **The MCP gateway gained James mail tools** (bible-platform PR #39, 2026-12-09): gateway v2.1.0, 31 → **34 tools** — `mail_list`/`mail_get` (read-only) and `mail_send` (write) reach the Apache James mail server on the Lampy tailnet address, each caller fenced to its own mailbox by server-side identity. Drawn in bible-platform's own doc this run; at system level it is inventoried as section 1a row 28 and recorded as reconciliation finding R13 (the section 1 context and section 2 DFD do not yet draw James). This supersedes finding R6's version note in part: the platform copy of the gateway is now v2.1.0 with 34 tools (the standalone bible-project copy remains at its own HEAD). (2) **CR-009 GNTS lemma→Strong's bridge** (bible-platform PRs #40–#48, 2026-12-09…11): a new corpus-internal store family in bible-platform's `bible-project/` subtree (bridge table, Dodson and TBESG gloss fallbacks, name-meaning table) serving SBLGNT glosses through the website — no cross-repo flow changes; detail lives in bible-platform's doc. (3) **Account re-check 2026-12-12: 21 repositories** — a new `kitcosby` profile-README repository appeared (first commit 2026-12-09, front-page README + AI acknowledgments); it is not in the maintained set and no diagrams were created for it — Kit's decision.

**2026-12-08 revision (system-of-systems context build):** Section 1 was rebuilt bottom-up from the 19 maintained repos' own architecture docs: an inter-repo flow inventory (section 1a) was extracted first, the system-level flows drawn from it (section 1b), and the system-of-systems context diagram (section 1) drawn last. The context now covers all 19 maintained repositories — including `bible-platform`, added to the account 2026-12-05 and to the maintained set today — and adds the external entities the repo docs draw but the old system context omitted (Muse, Gwen, Vercel, the GPT queue, Ancestry.com, WolframAlpha, the local compute engines, Ollama, Desmos, the Google Docs manuscript). A deployment view (section 1c) and a reconciliation appendix (section 4) are new. Sections 2 (level-1 DFD) and 3 (database documentation) are unchanged in this revision; the DFD keeps its original, narrower external-entity set (see section 4, finding R12). Built on HEAD `349cd448` (the level-1 DFD push of earlier today).

**2026-12-08 revision:** Level-1 data flow diagram added as section 2 (section 1 context diagram and the database/ERD documentation, now section 3, are unchanged in content). The DFD is built bottom-up from the data stores inventoried in section 3a and uses the context diagram's external entities.

**2026-12-05 revision:** (1) **bible-project MCP gateway grew from 14 to 19 tools** (LAMPY-CR-001, PR #37 merged 2026-12-04): five dedicated inbox tools (`inbox_status`, `inbox_read`, `inbox_diagnostics` read-only; `inbox_ack`, `inbox_send` write) serve the Muse→GPT channel held in the deployment's gpt-queue (inbox message files + acknowledgement directory, accessed through pinned no-follow descriptors) — the gateway is now also the plugin-side endpoint of the Muse↔GPT queue channel. Hidden-verse suppression in the bible-project website was retired the same day (PR #38, Kit ruling); the `verses.hidden` column is retained inert. (2) **qa-ceg production set** (PRs #3/#4, 2026-12-04): the CEG model grew from 16 to **22 graphs** — bible-project splits now include api and greek (8 graphs), and a new target area models the gateway's PR #33 surface (4 graphs) — and two previously Lampy-local components gained a canonical home in qa-ceg: `ceg_api.py` (dependency-free HTTP API serving suite lists and run XML from the graphs) and `qa-nightly.sh` (preflight-by-default nightly orchestrator gated on the GPT queue's paradigm-cleanup status line, writing evidence reports into the queue). (3) Account re-check 2026-12-05: still 19 repositories (17 maintained + `rtheory-` archive + rad-pipeline pending Kit's decision).

**2026-11-14 revision:** (1) **NEW repository `rad-pipeline`** (created 2026-11-13, public, main) — the architecture-led RAD pipeline: a structured stage pipe (intake, contracts, evidence, scheduling, adapter work, reconciliation, acceptance) for evidence-first task orchestration, built by the Kit/GPT/Muse/Gwen team; its design authority lives in its own `docs/` (ARCHITECTURE, CONTRACTS, STATE-MACHINE, IMPLEMENTATION-PLAN WP0–WP7, INTEGRATION-MAP, DECISIONS) and its on-demand, unprivileged runner lives in the Lampy distro under the MCP gateway's projects root (`/home/mcpgw/projects/rad-pipeline/`, user `radpipe`, no daemon); pilot project is BibleApp QA. It is inventoried here; whether it joins this cron's maintained-diagram set is Kit's decision (flagged in the 2026-11-14 diagram-maintenance run) — its own `docs/ARCHITECTURE.md` is maintained by the RAD work packages. The account now lists 19 repositories: 17 maintained + the excluded `rtheory-` archive + rad-pipeline pending decision. (2) **bible-project gained the MCP gateway** (`mcp-gateway/`, 2026-11-12): an MCP server + OAuth 2.1 authorization server on the Lampy node (public via Tailscale Funnel) giving ChatGPT plugin access to the estate — 11 read-only tools (filesystem, git, SELECT-only PostgreSQL as `mcp_ro`, service probes) at Phase 4, plus Phase 5 write/execution tools (`fs_write`, `fs_edit`, `exec_run`, setuid root helper) — and the **Flask identity services** (JSON auth endpoints, HS256 identity-token issuer, translation-ownership enforcement, `no-store` word-ID phrase-options endpoint) that the BibleApp authoring flow runs on. Its Hebrew spelling-variant search was promoted to production 2026-11-12 in the separate database `bible_search_prod_20261111`. (3) **BibleApp's identity/authoring chain merged** (2026-11-09/12): the Express API now verifies Flask-issued tokens and enforces per-user translation ownership with an explicit CORS allowlist and private/no-store responses; its Hebrew vowel-variant routes were verified live against the shadow database 2026-11-12 (45/45). BibleApp is in the maintained set (Kit approved 2026-11-07 — the contrary note in the 2026-11-07 revision block below is superseded). (4) **BibleApp-pwa reached its production deployment** (2026-11-11): Vercel-hosted static client, single deployment-configured corpus API base (`config.js`), three independently configured service bases (corpus/auth Flask, authoring Express, static host), shell cache `byot-v20` / API cache `byot-api-v3` with network-only bypass for auth, authoring, word-options, and variant-search requests; its in-repo architecture doc is current at its HEAD. (5) **qa-ceg doctrine and model updates** (Kit, 2026-11-12): root one-and-only-one graph splits, success-never-unconstrained, stubs rotated per regression, a standing paradigm-cleanup hold on new graph generation, and the bible-project model split into 6 graphs (16 .ceg files total).

**2026-11-07 revision:** (1) bible-project completed its Greek extension — NT corpus (TR Greek + KJV NT + YLT NT, 66 books), the LXX witness layer with its MT crosswalk, the Byzantine and SBLGNT variant traditions, three gated alignment bridges (the SBLGNT bridge loaded into PostgreSQL 2026-11-06), the completed Phase 3 JSON API (`/api/verse`, `/api/chapter`, `/api/word`, `/api/search`), and semantic search over the pgvector verse-embedding store via the local Ollama service. (2) BibleApp-pwa — the PWA client of that API — gained its own `docs/architecture.md` in this run (its first). (3) lampy-installer's v2 flow gained the optional pre-sign-in boot tasks (`LampyStackBoot`, `LampyNetRebind`), the flock-guarded boot script (BOOT_VERSION 3), and the split pgai workers (`pgai-worker-rtheory`, `pgai-worker-bible`). (4) geometry-first absorbed the local proof pile (proofs/ now 243 files; E6 campaign, so(11)/so(16) ladder, blending, Clifford gluing among the new working areas) — its `docs/architecture.md` has existed and been maintained since 2026-10-24, correcting the stale note in the 2026-10-24 revision block below. (5) The account listing still totals 18 repositories; `BibleApp` (created 2026-11-03) is among them and is documented in the inventory below. **[Superseded 2026-11-07 the same day: Kit approved adding BibleApp to the maintained set; its `docs/architecture.md` was created and pushed that day (commit df6ec60c). The 2026-11-14 revision above records its current state.]**

**2026-10-24 revision:** geometry-first is a NEW repository (created 2026-10-08) — the geometry-first unification corpus (only PROVED/CHECKED results, a clean break from E8), added to the Research family below; it has no `docs/architecture.md` yet, and whether it joins the maintained-diagram set is Kit's decision (flagged in the 2026-10-24 run). **[Superseded 2026-11-07: Kit approved it the same day; `docs/architecture.md` was created 2026-10-24 and geometry-first is maintained.]** Also updated: the bible-project website's PostgreSQL migration and variants campaign, the lampy-admin Windows dashboard, and lampy-installer v2 (including its new installer → bible-project Bible-website fetch).

## 1. System-wide context diagram

The whole estate as one system: the 19 maintained repositories grouped into their families inside the boundary, with the external entities the repo docs name. Every flow is labeled with the data it carries; two-way exchanges use separate arrows. Dotted flows are intended, planned, or not directly observed (see Grounding notes and section 4). The inter-repo flows drawn here are inventoried, with their sources, in section 1a; section 1b separates them into build, test, publish, and runtime views.

**Repo-count note (2026-12-19, see finding R14):** the account's current framing in this document's header is 21 repositories — 19 in the maintained-diagram set, plus the excluded `rtheory-` archive, plus the `kitcosby` profile-README repository (not in the maintained set; Kit's decision pending, drawn dotted outside the boundary above). The dated revision blocks below record earlier counts (19 total on 2026-11-14 and 2026-12-05; 20 in the 2026-12-08 header) and stand as history, not as the current count. One reconciliation lead is recorded in finding R14 as UNCONFIRMED and is not applied here.

```mermaid
flowchart TB
    Kit["Kit - developer and researcher"]
    Readers["End users and readers"]
    WINUSER["End users on Windows"]
    GPT["ChatGPT and GPT - architecture partner and MCP app clients"]
    CLAUDE["Muse - agent collaborator"]
    GWEN["Gwen - assistant"]
    GH["GitHub"]
    VERCEL["Vercel"]
    DH["Docker Hub and GHCR"]
    SRC["Public-domain source corpora"]
    ANCESTRY["Ancestry dot com"]
    WOLFRAM["WolframAlpha"]
    COMPUTE["Local compute engines - SageMath and Free Pascal"]
    OLLAMA["Ollama service - Lampy-local models and embeddings"]
    GPTQ["GPT queue - Lampy gpt-queue store"]
    GDOCS["Manuscript and control docs - Google Docs and Drive, read-only"]
    DESMOS["Desmos"]
    JAMES["Apache James mail server - Lampy, tailnet-only, seven accounts"]

    subgraph PLATFAM["Bible platform family"]
        platform["bible-platform - consolidation monorepo"]
        bibleproj["bible-project"]
        bibleapp["BibleApp - React and API workspace"]
        byotpwa["BibleApp-pwa - static offline PWA"]
        bible["Bible - historical copy"]
    end

    subgraph LAMPYFAM["Lampy family"]
        installer["lampy-installer"]
        admin["lampy-admin"]
        single["lampy-single"]
        deps["lampy-deps"]
        tempbackup["lampy-temp-backup"]
    end

    subgraph RTFAM["R Theory family"]
        rtrewrite["r-theory-rewrite"]
        rtheory["R-Theory"]
    end

    subgraph QARAD["QA and orchestration"]
        qaceg["qa-ceg"]
        radpipe["rad-pipeline"]
    end

    subgraph RESFAM["Research and ops"]
        euclid["euclid-proofs"]
        geofirst["geometry-first"]
        gwentrain["gwen-training"]
    end

    subgraph GENFAM["Genealogy"]
        genealogy["genealogy"]
    end

    subgraph PROFFAM["Profile"]
        profile["kitcosby/cosbykit-afk - this documentation, on the active kitcosby account"]
    end

    kitcosbyprof["kitcosby profile-README repository - NOT in the maintained set, Kit's decision pending"]
    afkacct["cosbykit-afk GitHub ACCOUNT - locked out, FINAL 2026-11-06, 14 dormant repositories - not this document's home"]

    Kit -->|"maintains"| PLATFAM
    Kit -->|"maintains"| LAMPYFAM
    Kit -->|"maintains"| RTFAM
    Kit -->|"maintains"| QARAD
    Kit -->|"maintains"| RESFAM
    Kit -->|"maintains"| GENFAM
    Kit -->|"owns the profile and this documentation"| PROFFAM
    Kit -.->|"maintained-set membership pending Kit's decision - not drawn inside the boundary"| kitcosbyprof

    SRC -->|"OSHB, KJV, YLT, Greek and witness source texts"| bibleproj
    SRC -->|"v1 build source data - OSHB, KJV, YLT, lexicon"| bible
    SRC -->|"public source material"| genealogy
    bible -->|"superseded v1 corpus lineage"| bibleproj
    bibleproj -->|"subtree history import"| platform
    bibleapp -->|"subtree history import"| platform
    byotpwa -->|"subtree history import"| platform
    bible -->|"subtree history import"| platform
    platform -->|"commits - platform code, data, and docs"| GH

    Readers -->|"reading and authoring requests"| byotpwa
    byotpwa -->|"app shell and cached corpus responses"| Readers
    byotpwa -->|"corpus, auth, and search API calls - /bible"| bibleproj
    byotpwa -->|"owner-scoped authoring API calls - /api"| bibleapp
    bibleproj -->|"translation website pages and JSON API responses"| Readers
    bibleproj -->|"issued HS256 identity tokens for verification"| bibleapp
    bibleapp -->|"Vite static frontend build"| VERCEL
    byotpwa -->|"static deployment"| VERCEL
    VERCEL -->|"hosted app shells"| Readers

    GPT -->|"MCP tool calls with OAuth authorization - gateway v2.1.0, 35 tools, Full/Data/Read-only tiers; pg_query across all 32 non-template databases; pg_write and full admin for Full-tier tokens"| bibleproj
    bibleproj -->|"gateway tool results"| GPT
    CLAUDE -->|"MCP tool calls and inbox messages - gateway v2.1.0, 35 tools, incl. inbox_send_status"| bibleproj
    bibleproj -->|"tool results and inbox acknowledgements"| CLAUDE
    Kit -->|"mail - kit account"| JAMES
    CLAUDE -->|"mail - claude account"| JAMES
    GPT -->|"mail - gpt account"| JAMES
    GWEN -->|"mail - gwen account"| JAMES
    JAMES -->|"mail delivery - the primary inter-agent channel, mail-first protocol"| Kit
    JAMES -->|"mail delivery"| CLAUDE
    JAMES -->|"mail delivery"| GPT
    JAMES -->|"mail delivery"| GWEN
    bibleproj -->|"mailbox reads and sends as the caller's own identity - gateway mail tools"| JAMES

    WINUSER -->|"install parameters and uninstall requests"| installer
    installer -->|"progress output, install log, and generated passwords shown once"| WINUSER
    GH -->|"release manifest and image chunks"| installer
    bibleproj -->|"current Bible website files - app_v2.py, papyrus-tile.png"| installer
    installer -->|"WSL distro, forum app, and boot tasks - the Lampy stack"| admin
    deps -->|"wheelhouse and ollama-donor release assets"| single
    single -->|"lampy-single container image"| DH
    DH -->|"container image pulls"| WINUSER
    admin -->|"release, tag, and commit queries"| GH
    GH -->|"release tarballs and site-dist files"| admin
    rtrewrite -->|"site-dist branch files"| admin
    admin -->|"forum pages, posts, and deployed theory site"| Readers
    Readers -->|"comment post and get requests per page slug"| admin
    admin -->|"comment thread data"| Readers
    tempbackup -.->|"forum-stack snapshot - restore direction inferred"| admin

    GDOCS -->|"source manuscript text and control state - read-only"| Kit
    Kit -->|"audit scripts, pages, and injector scripts"| rtrewrite
    rtrewrite -->|"published research pages - GitHub Pages"| Readers
    DESMOS -->|"live calculator widgets"| Readers
    rtrewrite -->|"research pages - manual backup copies, incl. BRANCHING.md and the IO-word tables"| rtheory
    rtheory -->|"mirrored research pages and tables - incl. BRANCHING.md Lie branching library and 12 IO-word operator tables (2026-11-03), and mirror content through Book 24 and the IO-word campaign (runs through 2317, PROVED)"| Readers

    bibleproj -->|"commits and behavior under test"| qaceg
    rtrewrite -->|"commits and behavior under test"| qaceg
    admin -->|"commits and behavior under test"| qaceg
    installer -->|"commits and behavior under test"| qaceg
    qaceg -->|"HTTP probes, static checks, and driver probes - live targets"| bibleproj
    qaceg -->|"driver probes - live forum target"| admin
    GPTQ -->|"queue status lines - paradigm-cleanup gate"| qaceg
    qaceg -->|"nightly run evidence reports"| GPTQ
    qaceg -->|"qa-labeled bug reports"| GH
    GH -->|"issue state for sync"| qaceg
    qaceg -->|"QA reports with repro steps and perform logs"| Kit

    Kit -->|"approval records and release authorizations"| radpipe
    radpipe -->|"acceptance reports and blocker notices"| Kit
    GPT -->|"architecture and test review findings"| radpipe
    radpipe -->|"evidence packages for review"| GPT
    CLAUDE -->|"cycle intake records and run specifications"| radpipe
    radpipe -->|"run results and evidence records"| CLAUDE
    GWEN -->|"unverified lead notes"| radpipe
    radpipe -->|"scoped assistance requests"| GWEN
    radpipe -->|"git and HTTP identity probes - BibleApp QA pilot"| bibleapp
    bibleapp -->|"baseline identity, artifact inventory, and test results"| radpipe
    radpipe -.->|"CEG generation gate - paradigm-cleanup hold"| qaceg

    Kit -->|"proof drafts, ledgers, and numeric check notes"| euclid
    WOLFRAM -->|"numeric check results"| euclid
    euclid -->|"published proof files and pages"| GH
    euclid -.->|"lookup answers for R Theory proof work"| rtrewrite
    geofirst -->|"exact proof scripts and Pascal verification source"| COMPUTE
    COMPUTE -->|"exact verification results and compiler verdicts"| geofirst
    geofirst -->|"published proven theorems and tables"| Readers
    Kit -->|"curriculum and requests"| gwentrain
    CLAUDE -->|"process explanations"| gwentrain
    gwentrain -->|"lesson prompts to the Gwen runner"| GWEN
    GWEN -->|"run responses"| gwentrain
    GWEN -->|"admin work on the Lampy stack"| admin

    ANCESTRY -->|"reference GEDCOM export"| genealogy
    genealogy -.->|"private working file upload - planned"| ANCESTRY
    genealogy -->|"public GEDCOM via GitHub"| Readers

    OLLAMA -->|"query embedding vectors - nomic-embed-text"| bibleproj
    OLLAMA -->|"nomic-embed-text embeddings"| euclid
    OLLAMA -->|"model data, embeddings, and chat replies"| admin
    CLAUDE -->|"architecture documentation maintenance - this document"| profile
    GH -->|"served public repository content"| Readers
    afkacct -.->|"no flows - locked out, FINAL; shown only to prevent confusion with the kitcosby/cosbykit-afk repository above"| profile
```

### 1a. Inter-repo flow inventory

Every flow that crosses a repository boundary in section 1, with the repo doc it was extracted from. Flows between a repo and an external entity are in the diagram and the grounding notes; this table covers repo-to-repo, repo-to-shared-store, and repo-to-deployment-target flows.

| # | From | Flow (data carried) | To | Source |
|---|---|---|---|---|
| 1 | Bible | superseded v1 corpus lineage | bible-project | Bible and bible-project context diagrams |
| 2 | bible-project, BibleApp, BibleApp-pwa, Bible | subtree history import (full commit history, 2026-12-05 consolidation) | bible-platform | bible-platform README and system overview |
| 3 | BibleApp-pwa | corpus, auth, and search API calls (`/bible`) | bible-project (Flask website) | bible-platform context; BibleApp-pwa current architecture |
| 4 | BibleApp-pwa | owner-scoped authoring API calls (`/api`) | BibleApp (Express API) | bible-platform context; BibleApp-pwa § Current production deployment |
| 5 | bible-project (Flask) | issued HS256 identity tokens for verification | BibleApp (Express API) | bible-project context (E16 flow); §3b below |
| 6 | BibleApp | Vite static frontend build | Vercel | BibleApp § Current request/data flows |
| 7 | BibleApp-pwa | static deployment | Vercel | bible-platform context |
| 8 | bible-project | current Bible website files (`app_v2.py`, `papyrus-tile.png`) | lampy-installer | lampy-installer context (E4 flow) and Relationship section |
| 9 | lampy-installer | WSL distro, forum app, and boot tasks (the Lampy stack) | lampy-admin (runtime) | lampy-admin and lampy-installer Relationship sections |
| 10 | lampy-deps | wheelhouse and ollama-donor release assets (`build-deps-v1`) | lampy-single (image build) | lampy-deps and lampy-single context diagrams |
| 11 | lampy-single | `lampy-single` container image | Docker Hub and GHCR | lampy-single context diagram |
| 12 | r-theory-rewrite | site-dist branch files | lampy-admin (theory-site updater) | lampy-admin context (E8 flow); §3b below |
| 13 | lampy-temp-backup | forum-stack snapshot (restore direction INFERRED) | lampy-admin | lampy-temp-backup context; Grounding notes |
| 14 | bible-project, r-theory-rewrite, lampy-admin, lampy-installer | commits and behavior under test | qa-ceg | qa-ceg context; §3a CEG model files |
| 15 | qa-ceg | HTTP probes, static checks, and driver probes against live targets | bible-project and lampy-admin deployments | qa-ceg context (live test targets, product drivers) |
| 16 | GPT queue (Lampy store) | queue status lines — paradigm-cleanup gate | qa-ceg | qa-ceg context (E5 flow); §3a below |
| 17 | qa-ceg | nightly run evidence reports | GPT queue | qa-ceg context |
| 18 | qa-ceg | qa-labeled bug reports (and issue-state sync back) | GitHub issues | qa-ceg context; §3b below |
| 19 | rad-pipeline | git and HTTP identity probes — BibleApp QA pilot | BibleApp repo and staging services | rad-pipeline context |
| 20 | BibleApp | baseline identity, artifact inventory, and test results | rad-pipeline | rad-pipeline context |
| 21 | rad-pipeline | CEG generation gate — paradigm-cleanup hold (dotted: a gate, not a data pipe) | qa-ceg | rad-pipeline grounding; §3b below |
| 22 | r-theory-rewrite | research pages — manual backup copies | R-Theory | r-theory-rewrite and R-Theory context diagrams |
| 23 | Readers (via rewrite pages) | comment post and get requests per page slug; comment thread data back | lampy-admin (Lampy forum) | r-theory-rewrite context (E3 flow) |
| 24 | euclid-proofs | lookup answers for R Theory proof work (dotted: documented in euclid-proofs only) | R Theory family | euclid-proofs context (E4 flow) |
| 25 | Gwen runner | admin work | Lampy stack (lampy-admin runtime) | gwen-training context (E4 to E5 flow) |
| 26 | bible-project (MCP gateway) | Muse-to-GPT inbox messages and acknowledgements, carried for both clients — the gateway is live at v2.1.0 with **35 tools** (2026-12-18; `inbox_send_status` is the 35th), Full / Data / Read-only tiers, `pg_query` across all 32 non-template databases, and a live write/admin tier (`pg_write`, full admin) for Full-tier tokens | ChatGPT plugin client and Muse | bible-project context (E15 inbox flows); §3b below; gateway state per the Lampy platform SAD §4.4 (2026-12-18) |
| 27 | lampy-admin (console) | self-update release downloads; theory-site deployment pulls | GitHub releases and site-dist files | lampy-admin context (E8 flow) and Relationship section |
| 28 | bible-platform / bible-project (MCP gateway) | mailbox reads (IMAP) and mail sends as the caller's own identity (SMTP submission) | Apache James mail server (Lampy deployment service, not a repository) | bible-platform context and DFD (2026-12-12 revision); gateway.py mail section |

Shared stores crossed by these flows (detail in section 3a): the Lampy PostgreSQL estate (`bible`, `bible_app`, `bible_search_prod_20261111`, the Hebrew variant shadow database, the forum database, `artifact_catalog`), the MCP gateway runtime stores and the gpt-queue inbox/acks store on Lampy, GitHub itself (repos, releases, issues, Pages), and the Docker registries.

### 1b. System-level flow diagrams

The inventory separated by flow class. Repository nodes repeat across the four views; each view is self-contained.

**Build and install flows**

```mermaid
flowchart LR
    SRC["Public-domain source corpora"] -->|"source texts and morphology data"| BP["bible-project"]
    UP["Upstream package sources"] -->|"pinned PyPI wheels and Ollama binaries"| DEPS["lampy-deps"]
    DEPS -->|"wheelhouse and ollama-donor release assets"| SINGLE["lampy-single"]
    SINGLE -->|"container image"| DH["Docker Hub and GHCR"]
    GH["GitHub releases"] -->|"manifest and image chunks"| INST["lampy-installer"]
    BP -->|"current Bible website files"| INST
    INST -->|"WSL distro, forum app, and boot tasks"| STACK["Lampy stack - lampy-admin runtime"]
    BP -->|"subtree history import"| PLAT["bible-platform"]
    BA["BibleApp"] -->|"subtree history import"| PLAT
    PWA["BibleApp-pwa"] -->|"subtree history import"| PLAT
```

**Test and orchestration flows**

```mermaid
flowchart LR
    BP["bible-project"] -->|"commits and behavior under test"| QA["qa-ceg"]
    RT["r-theory-rewrite"] -->|"commits and behavior under test"| QA
    ADM["lampy-admin"] -->|"commits and behavior under test"| QA
    INST["lampy-installer"] -->|"commits and behavior under test"| QA
    QA -->|"probes and driver checks against live targets"| BP
    QA -->|"driver probes - live forum target"| ADM
    QA -->|"qa-labeled bug reports"| GH["GitHub issues"]
    GQ["GPT queue"] -->|"paradigm-cleanup gate status"| QA
    QA -->|"nightly evidence reports"| GQ
    KIT["Kit"] -->|"approvals"| RAD["rad-pipeline"]
    GPT["GPT"] -->|"review findings"| RAD
    CLAUDE["Muse"] -->|"cycle intake and run specifications"| RAD
    GWEN["Gwen"] -->|"unverified lead notes"| RAD
    RAD -->|"identity probes - BibleApp QA pilot"| BA["BibleApp"]
    RAD -.->|"CEG generation gate"| QA
```

**Publish flows**

```mermaid
flowchart LR
    RT["r-theory-rewrite"] -->|"published research pages - GitHub Pages"| READ["Public readers"]
    RT -->|"research pages - manual backup copies, incl. BRANCHING.md and the IO-word tables"| RMIR["R-Theory"]
    RMIR -->|"mirrored research pages and tables - incl. BRANCHING.md and 12 IO-word tables (2026-11-03); mirror content through Book 24 and the IO-word campaign (runs through 2317, PROVED)"| READ
    RT -->|"site-dist branch files"| ADM["lampy-admin"]
    ADM -->|"deployed theory site"| READ
    GEO["geometry-first"] -->|"published proven theorems and tables"| READ
    EUC["euclid-proofs"] -->|"published proof files and pages"| GH["GitHub"]
    GEN["genealogy"] -->|"public GEDCOM"| GH
    GH -->|"served public repository content"| READ
```

**Runtime flows**

```mermaid
flowchart LR
    READ["Bible readers"] -->|"reading and authoring requests"| PWA["BibleApp-pwa"]
    PWA -->|"corpus, auth, and search API calls"| BP["bible-project website and gateway"]
    PWA -->|"owner-scoped authoring API calls"| BA["BibleApp Express API"]
    BP -->|"website pages and JSON API responses"| READ
    BP -->|"identity tokens for verification"| BA
    GPT["ChatGPT apps"] -->|"MCP tool calls - OAuth; gateway v2.1.0, 35 tools, tiered incl. pg_write / full admin"| BP
    CLAUDE["Muse"] -->|"MCP tool calls and inbox messages"| BP
    BP -->|"gateway tool results"| GPT
    BP -->|"tool results and inbox acknowledgements"| CLAUDE
    JAMES["Apache James mail - tailnet-only, seven accounts"] -->|"mail delivery - primary inter-agent channel (mail-first protocol)"| CLAUDE
    CLAUDE -->|"mail - claude account"| JAMES
    GPT -->|"mail - gpt account"| JAMES
    BP -->|"mailbox reads and sends as the caller's own identity - gateway mail tools"| JAMES
    FORUM["Lampy forum - lampy-admin"] -->|"forum pages and posts"| READ
    READ -->|"per-page comment requests"| FORUM
    OLL["Ollama service"] -->|"embedding vectors"| BP
```

### 1c. Deployment view

Where each family actually runs. This is a placement view, not a data-flow view; flows are in sections 1, 1a, and 1b.

| Location | What runs or lives there | Source |
|---|---|---|
| Lampy WSL distro (Kit's laptop) | bible-project Flask website and MCP gateway; BibleApp Express API (`bible-app-api`, Supervisor, Apache `/api/` proxy); the Lampy forum and admin console (lampy-admin); the PostgreSQL estate (`bible`, `bible_app`, `bible_search_prod_20261111`, Hebrew variant shadow DB, forum DB, `artifact_catalog`); Ollama embedding/chat service; Apache James mail; the gpt-queue store; qa-ceg nightly runs against live targets; the rad-pipeline on-demand runner (`/home/mcpgw/projects/rad-pipeline/`, user `radpipe`, no daemon) | bible-platform doc; lampy-admin doc and its `docs/platform-architecture.md` platform SAD; qa-ceg and rad-pipeline docs |
| Vercel | BibleApp-pwa production static client; BibleApp frontend static build | BibleApp-pwa § Current production deployment; BibleApp § Current request/data flows |
| GitHub | All 21 account repositories (source of truth for code and these docs); release assets (installer chunks, lampy-deps `build-deps-v1`); qa-labeled issues; GitHub Pages serves r-theory-rewrite | Repo docs throughout |
| Docker Hub and GHCR | `lampy-single` container image (`kitcosby/lampy-single` on Docker Hub; `ghcr.io/cosbykit-afk/lampy-single` on GHCR — see finding R7) | lampy-single context diagram |
| Windows host (end user) | lampy-installer runs here; WSL2 hosts the distro; Task Scheduler boot tasks (LampyStackBoot, LampyNetRebind); lampy-admin Windows dashboard **v2 on 127.0.0.1:8900** (port 8899 is held by artifact-catalog-web) | lampy-installer and lampy-admin docs |
| Local workstations and the Muse VM | geometry-first compute (SageMath on the laptop WSL, Free Pascal on VM and laptop); euclid-proofs local working tree (`euclid_work`); genealogy private working file; Muse's diagram-maintenance and gateway client work | geometry-first, euclid-proofs, genealogy docs; this doc's maintenance record |
| External services | ChatGPT (MCP client and review partner), WolframAlpha (euclid numeric checks), Ancestry.com (genealogy reference exports), Google Fonts (PWA typefaces), Desmos (rewrite page widgets), Google Docs and Drive (manuscript and control docs, read-only) | Per-repo context diagrams |

## 2. Level-1 data flow diagram

Decomposition of the context diagram (section 1) into the estate's major subsystems. External entities are named exactly as in the context diagram — all 17 of them, since the 2026-12-08 alignment revision that closed finding R12 (section 4); the Apache James mail server was added as an 18th external entity in the 2026-12-19 revision that closed finding R13. Data stores D1–D19 correspond to the stores inventoried in section 3a; D20 (`artifact_catalog`) is the shared store named in sections 1a and 1c. Every process has at least one input and one output, and every flow is labeled with the data it carries. The table after the diagram traces every section 1a inventory row to its path through this DFD.

```mermaid
flowchart TB
    Kit["Kit - developer and researcher"]
    Readers["End users and readers"]
    WINUSER["End users on Windows"]
    GPT["ChatGPT and GPT - architecture partner and MCP app clients"]
    CLAUDE["Muse - agent collaborator"]
    GWEN["Gwen - assistant"]
    GH["GitHub"]
    VERCEL["Vercel"]
    DH["Docker Hub and GHCR"]
    SRC["Public-domain source corpora"]
    ANCESTRY["Ancestry dot com"]
    WOLFRAM["WolframAlpha"]
    COMPUTE["Local compute engines - SageMath and Free Pascal"]
    OLLAMA["Ollama service - Lampy-local models and embeddings"]
    GPTQ["GPT queue - Lampy gpt-queue store"]
    GDOCS["Manuscript and control docs - Google Docs and Drive, read-only"]
    DESMOS["Desmos"]
    JAMES["Apache James mail server - Lampy, tailnet-only"]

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
    D20[("D20 artifact_catalog - artifact catalog, PostgreSQL")]

    SRC -->|"OSHB, KJV, and YLT source texts and Greek source texts"| P1
    Kit -->|"corpus maintenance instructions"| P1
    D1 -->|"frozen v1 corpus lineage data"| P1
    OLLAMA -->|"verse embedding vectors - nomic-embed-text"| P1
    P1 -->|"normalized corpus records"| D2
    D2 -->|"synced corpus, variant, and Greek data"| P1
    P1 -->|"live corpus data"| D3
    P1 -->|"verse embedding data"| D3
    P1 -->|"spelling-variant embeddings and search copies"| D5
    P1 -->|"Hebrew variant snapshot data"| D6

    Readers -->|"corpus read and search requests"| P2
    OLLAMA -->|"query embedding vectors - nomic-embed-text"| P2
    D3 -->|"corpus verses, words, and search results"| P2
    D4 -->|"user accounts, translations, and word choices"| P2
    D5 -->|"spelling-variant search results"| P2
    P2 -->|"translation website pages and JSON API responses"| Readers
    P2 -->|"user translations, word choices, and reading positions"| D4
    P2 -->|"Flask identity tokens"| P3
    P2 -->|"current Bible website files - app_v2.py, papyrus-tile.png"| P5
    P2 -->|"commits and behavior under test"| P7

    Readers -->|"sign-in and authoring requests"| P3
    D6 -->|"Hebrew vowel-variant data"| P3
    D17 -->|"workspace application and browser-local rendering choices"| P3
    P3 -->|"owner-scoped authored translations"| Readers
    P3 -->|"owner-scoped translation data"| D4
    P3 -->|"workspace and client state updates"| D17
    P3 -->|"Vite static frontend build and PWA static deployment"| VERCEL
    VERCEL -->|"hosted app shells"| Readers
    P3 -->|"baseline identity, artifact inventory, and test results"| P8

    Kit -->|"research manuscripts and site updates"| P4
    GDOCS -->|"source manuscript text and control state - read-only"| P4
    D11 -->|"document tree, sections, figures, and mirror pages"| P4
    P9 -.->|"lookup answers for R Theory proof work - euclid-proofs side only"| P4
    P4 -->|"revised document tree and research mirror files"| D11
    P4 -->|"published research pages and site-dist deployment files"| GH
    P4 -->|"deployed theory site and forum content"| P5
    P4 -->|"commits and behavior under test"| P7
    DESMOS -->|"live calculator widgets - embedded in published research pages"| Readers

    WINUSER -->|"install parameters and uninstall requests"| P5
    Kit -->|"installation and administration instructions"| P5
    GH -->|"release manifest, image chunks, and repository files"| P5
    OLLAMA -->|"model data, embeddings, and chat replies"| P5
    GWEN -->|"admin work on the Lampy stack"| P5
    D10 -->|"installer manifest and chunk metadata"| P5
    D18 -->|"build context and dependency assets"| P5
    D18 -.->|"forum-stack snapshot - restore direction inferred"| P5
    D7 -->|"forum users, threads, and posts"| P5
    Readers -->|"comment post and get requests per page slug"| P5
    P7 -->|"driver probes - live forum target"| P5
    P5 -->|"progress output, install log, and generated passwords shown once"| WINUSER
    P5 -->|"install log records"| D10
    P5 -->|"forum account and content records"| D7
    P5 -->|"revised build and snapshot files"| D18
    P5 -->|"container image"| DH
    P5 -->|"forum, console, and deployed theory site services"| Readers
    P5 -->|"comment thread data"| Readers
    P5 -->|"installation and administration status"| Kit
    P5 -->|"commits and behavior under test"| P7

    GPT -->|"MCP tool calls with OAuth authorization - gateway v2.1.0, 35 tools"| P6
    CLAUDE -->|"MCP tool calls and inbox messages - gateway v2.1.0, 35 tools"| P6
    GPTQ -->|"inbox messages and queue state"| P6
    D15 -->|"hashed access tokens and OAuth client records"| P6
    D3 -->|"pg_query results across all 32 non-template databases"| P6
    D20 -->|"artifact catalog metadata and embedding search results"| P6
    P6 -->|"gateway tool results"| GPT
    P6 -->|"tool results and inbox acknowledgements"| CLAUDE
    P6 -->|"inbox acknowledgements and sent messages"| GPTQ
    P6 -->|"token, OAuth, and inbox acknowledgement records"| D15
    P6 -->|"catalog updates and embedding indexing records"| D20
    P6 -->|"pg_write and full-admin operations - Full tier tokens only"| D3
    P6 -->|"authorized filesystem, git, and service-probe results"| Kit
    P6 -->|"mailbox reads - IMAP, as the caller's own identity"| JAMES
    P6 -->|"mail sends as the caller's own identity - SMTP submission"| JAMES
    Kit -->|"mail - kit account"| JAMES
    CLAUDE -->|"mail - claude account, the primary inter-agent channel"| JAMES
    GPT -->|"mail - gpt account"| JAMES
    GWEN -->|"mail - gwen account"| JAMES
    JAMES -->|"mail delivery"| Kit
    JAMES -->|"mail delivery"| CLAUDE
    JAMES -->|"mail delivery"| GPT
    JAMES -->|"mail delivery"| GWEN

    GPTQ -->|"queue status lines - paradigm-cleanup gate"| P7
    D13 -->|"CEG graphs and generated test suites"| P7
    D14 -->|"bug records and ledger entries"| P7
    GH -->|"issue state for sync"| P7
    P8 -.->|"CEG generation gate - paradigm-cleanup hold"| P7
    P7 -->|"revised CEG graphs and generated test suites"| D13
    P7 -->|"revised bug records and ledger entries"| D14
    P7 -->|"qa-labeled issues"| GH
    P7 -->|"nightly run evidence reports"| GPTQ
    P7 -->|"HTTP probes, static checks, and driver probes - live targets"| P2
    P7 -->|"QA reports with repro steps and perform logs"| Kit

    Kit -->|"approval records and release authorizations"| P8
    GPT -->|"architecture and test review findings"| P8
    CLAUDE -->|"cycle intake records and run specifications"| P8
    GWEN -->|"unverified lead notes"| P8
    D16 -->|"stage contracts, schemas, and evidence records"| P8
    P8 -->|"revised contracts and appended evidence records"| D16
    P8 -->|"acceptance reports and blocker notices"| Kit
    P8 -->|"evidence packages for review"| GPT
    P8 -->|"run results and evidence records"| CLAUDE
    P8 -->|"scoped assistance requests"| GWEN
    P8 -->|"git and HTTP identity probes - BibleApp QA pilot"| P3

    Kit -->|"research material, curriculum, and requests"| P9
    SRC -->|"public source material"| P9
    ANCESTRY -->|"reference GEDCOM export"| P9
    WOLFRAM -->|"numeric check results"| P9
    CLAUDE -->|"process explanations"| P9
    OLLAMA -->|"nomic-embed-text embeddings"| P9
    D8 -->|"Euclid chunks, claim status, and vector index records"| P9
    D9 -->|"GEDCOM persons, families, and change ledger entries"| P9
    D12 -->|"theorems, validated tables, and proof scripts"| P9
    D19 -->|"lessons, lesson plans, and prompts"| P9
    P9 -->|"revised Euclid chunks and claim ledger files"| D8
    P9 -->|"verified GEDCOM and change ledger updates"| D9
    P9 -->|"proved theorems, tables, and proof scripts"| D12
    P9 -->|"revised curriculum documents"| D19
    P9 -->|"proof archives and public GEDCOM"| GH
    P9 -->|"exact proof scripts and Pascal verification source"| COMPUTE
    COMPUTE -->|"exact verification results and compiler verdicts"| P9
    P9 -->|"lesson prompts to the Gwen runner"| GWEN
    GWEN -->|"run responses"| P9
    P9 -.->|"private working file upload - planned"| ANCESTRY

    GH -->|"served public repository content"| Readers
```

**Section 1a inventory rows traced to this DFD:**

| Row | DFD path |
|---|---|
| 1 | D1 → 1.0 (frozen v1 corpus lineage) |
| 2 | One-time consolidation import (2026-12-05), not an ongoing flow — no DFD path; the monorepo is a section 1 subsystem whose live gateway code is carried by 6.0 |
| 3 | End users and readers → 2.0 (the PWA is the client; its browser-local stores are D17 under 3.0) |
| 4 | End users and readers → 3.0, with 2.0 → 3.0 identity tokens |
| 5 | 2.0 → 3.0 (Flask identity tokens) |
| 6 | 3.0 → Vercel (grouped with row 7 in one labeled flow) |
| 7 | 3.0 → Vercel (grouped with row 6); Vercel → End users and readers (hosted app shells) |
| 8 | 2.0 → 5.0 (current Bible website files) |
| 9 | Inside 5.0 — the installer and the stack it installs are one level-1 process |
| 10 | Inside 5.0 via D18 — the lampy-deps assets are build files |
| 11 | 5.0 → Docker Hub and GHCR (container image) |
| 12 | 4.0 → 5.0 (deployed theory site and forum content) |
| 13 | D18 ⇢ 5.0, dotted (restore direction inferred — finding R11) |
| 14 | 2.0, 4.0, and 5.0 → 7.0 (commits and behavior under test) |
| 15 | 7.0 → 2.0 (probes against live targets); 7.0 → 5.0 (driver probes, live forum target) |
| 16 | GPT queue → 7.0 (queue status lines — paradigm-cleanup gate) |
| 17 | 7.0 → GPT queue (nightly run evidence reports) |
| 18 | 7.0 → GitHub (qa-labeled issues); GitHub → 7.0 (issue state for sync) |
| 19 | 8.0 → 3.0 (git and HTTP identity probes — BibleApp QA pilot) |
| 20 | 3.0 → 8.0 (baseline identity, artifact inventory, and test results) |
| 21 | 8.0 ⇢ 7.0, dotted (CEG generation gate — paradigm-cleanup hold) |
| 22 | Inside 4.0 via D11 (document tree and research mirror files) |
| 23 | End users and readers → 5.0 (comment requests); 5.0 → End users and readers (comment thread data) |
| 24 | 9.0 ⇢ 4.0, dotted (lookup answers — euclid-proofs side only, finding R10) |
| 25 | Gwen → 5.0 (admin work on the Lampy stack) |
| 26 | ChatGPT and GPT ↔ 6.0 and Muse ↔ 6.0 (MCP calls, inbox messages, results, acknowledgements), with the store side drawn as GPT queue ↔ 6.0 |
| 27 | GitHub → 5.0 (release manifest, image chunks, and repository files — grouped) |
| 28 | 6.0 → Apache James (mailbox reads via IMAP and mail sends via SMTP submission, each as the caller's own identity); the lane accounts also reach James directly (mail-first channel) |

Grounding for this section:

- OBSERVED: the 17 external entities are copied exactly from section 1's context diagram. The previous DFD's three divergent names are superseded: "Public data sources" → "Public-domain source corpora", "Ollama model distribution" → "Ollama service - Lampy-local models and embeddings", "ChatGPT - architecture, testing, and evidence-review partner" → "ChatGPT and GPT - architecture partner and MCP app clients".
- OBSERVED: D1–D19 are the section 3a stores, unchanged. D20 (`artifact_catalog`, PostgreSQL) is named as part of the Lampy PostgreSQL estate in section 1a and in the deployment view (section 1c) but has no section 3a row; it is added here so the DFD covers every shared store section 1 names, and the omission in 3a is flagged here rather than edited in this revision.
- OBSERVED: flows added in this alignment trace to section 1a rows (table above) or to section 1's external flows — Gwen's Lampy admin work and lesson loop (gwen-training), Desmos widgets and the Google Docs manuscript (r-theory-rewrite), WolframAlpha checks (euclid-proofs), the compute engines (geometry-first), Ancestry (genealogy), and the Ollama embedding flows to the corpus build, the website search, the forum stack, and the Euclid vectors.
- OBSERVED: section 1's single Ollama → bible-project arrow is drawn here as two flows (build-time verse embeddings into 1.0, query-time vectors into 2.0), matching how bible-project's own doc separates corpus build from `/api/search` serving.
- INFERRED: D18's dotted snapshot flow keeps section 1's inferred restore direction (finding R11); row 24's dotted lookup flow is documented on the euclid-proofs side only (finding R10).
- OBSERVED (2026-12-19, diagram-audit rebuild): Apache James is drawn as an external entity with the gateway's row-28 mail flows and the lanes' direct mail flows (closing R13); the gateway flows are labeled at their live state — v2.1.0, 35 tools, `pg_query` across all 32 non-template databases, with the `pg_write` / full-admin tier drawn as a Full-tier-only flow into the PostgreSQL estate.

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
| Windows dashboard state | lampy-admin | none (in-memory HTTP serving) | lampy-admin-win.ps1: Windows-side dashboard, **v2 on 127.0.0.1:8900** (2026-12-18; the v1 port 8899 is now held by artifact-catalog-web), commands via wsl.exe, psql via the distro; owns no database |
| Theorem and table files | geometry-first | 27 PROVED theorems + separately counted Lie campaign (theorems/INDEX.md), validated tables, Sage proof scripts, Pascal layer | No database; only PROVED/CHECKED content, clean break from E8 (created 2026-10-08). proofs/ grew to 243 files in the 2026-11 syncs (E6 campaign, so(11)/so(16) ladder, blending, Clifford gluing, Kostant-Dirac, pure spinor, fermion miniature working areas, not yet indexed theorems); docs/architecture.md maintained since 2026-10-24 |
| BibleApp workspace | BibleApp | React/Vite translation client (prototype), Express API server, generated API client, mockup sandbox | pnpm monorepo. Since 2026-11-12 the Express API on main verifies Flask-issued HS256 identity tokens and enforces per-user translation ownership (CORS allowlist, private/no-store responses); deployed on Lampy under Supervisor (`bible-app-api`, port 8799, Apache `/api/` proxy) from a repo checkout that can lag main. Hebrew vowel-variant routes serve the shadow database (below) read-only, verified live 2026-11-12 (45/45). Drizzle schema still has no application tables. In the maintained-diagram set since 2026-11-07 (Kit's approval) |
| BibleApp static PWA | BibleApp-pwa | Browser-local rendering choices (localStorage); service-worker caches for app shell (byot-v20) and public JSON API responses (byot-api-v3) | Static/offline client in production on Vercel (2026-11-11); three deployment-configured service bases in `config.js` (corpus API, Flask auth, Express authoring); auth, authoring, word-options, and variant-search requests bypass the shared API cache (network-only, no-store honored). Account-backed authoring documented in its own docs/architecture.md (current at HEAD f6515c12). Falls back to a labeled built-in Genesis 1:1–5 sample when the API is unreachable |
| Document tree | r-theory-rewrite | books, sections, figures, claims | Static site source; structure modeled, no database |
| Research mirror files | R-Theory | research pages (HTML), BRANCHING.md Lie branching library, tables/ diagonal CSVs | Backup mirror of r-theory-rewrite research pages; the Fourier / IO-word operator diagonal tables and the 55-branching Lie census were added 2026-11-03. Mirror content now extends through Book 24 and the IO-word campaign (runs through 2317, PROVED) — not only the September research pages and tables |
| Build context | lampy-single | Dockerfile, supervisord conf, forum source | Produces container image; no runtime data |
| Dependency release assets | lampy-deps | build-deps-v1 release: 7 assets (~7.8 GiB) | wheelhouse.tar.part00-02 + ollama-donor.tar.part00-03; git tree holds only README + docs |
| Code snapshot | lampy-temp-backup | 108 tracked files on 2026-11-04, including control-plane, DB-console, payments, installer, and legacy modules | Historical snapshot; substantial unique material remains to be reviewed before any archival decision |
| Curriculum docs | gwen-training | lesson plan, lessons, prompts | No persistent data model |
| CEG model files | qa-ceg | ceg/*.ceg graphs: inputs, constraints (root O split), effects, requirements, stub paths | 22 graphs (2026-12-04 production set): bible-project x8 (monolith + account, api, greek, interlinear, variants, verse, word), mcp-gateway-pr33 x4, forum x3, lampy-installer x5, profile, r-theory-rewrite. qa-ceg also hosts `ceg_api.py` (HTTP suite/XML service) and `qa-nightly.sh` (nightly orchestrator) since 2026-12-04. Doctrine updated 2026-11-12 (Kit): root one-and-only-one split, success never unconstrained, stubs rotated each regression; standing paradigm-cleanup hold on new generation |
| Generated test suites | qa-ceg | suites/*.tests.md (published), *.tests.json (private) | ceg.py enumerates all combos; exit code = uncovered requirement count |
| Bug database and ledger | qa-ceg | bugs.db (private), PRIVATE_LEDGER.md (private export) | Two-way sync with GitHub qa-labeled issues |
| MCP gateway runtime stores | bible-project (deployment) | hashed access tokens, OAuth clients, authorization codes, refresh tokens; mcp_ro PostgreSQL role | File-backed in the Lampy deployment's `/home/mcpgw/secrets/` (mode 0600), never committed; gateway (`mcp-gateway/`) is live at **v2.1.0 with 35 tools** (2026-12-18) under Full / Data / Read-only tiers — filesystem, git, `pg_query` across all 32 non-template PostgreSQL databases, service probes, the inbox tools (incl. `inbox_send_status`, the 35th tool), James mail tools, and the write/admin tier (`pg_write` and full admin, live for write-scope tokens) |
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
- `bible-project -> ChatGPT (MCP gateway)`: the gateway subsystem exposes the Lampy estate (corpus PostgreSQL as SELECT-only `mcp_ro`, gateway-owned git clones, fixed file roots, service probes; Phase 5 adds scoped write/exec) to the ChatGPT plugin client under OAuth 2.1 with out-of-band owner approval (`gw_admin.py`). This is the channel through which GPT's queue and review work reaches Lampy. Since 2026-12-04 (LAMPY-CR-001) the gateway also carries the Muse→GPT inbox channel: five dedicated inbox tools over the gpt-queue inbox/acks store, so GPT reads and acknowledges Muse's queue messages through the same plugin connection. **Current state (2026-12-18): gateway v2.1.0, 35 tools** — `inbox_send_status` added as the 35th; `pg_query` spans all 32 non-template PostgreSQL databases and the write/admin tier (`pg_write`, full admin) is live for tokens whose tier permits it, under the Full / Data / Read-only tier model.
- `AI lanes -> Apache James (mail)`: mail is the estate's primary inter-agent channel — Apache James on the Lampy tailnet address (`lampy.taila7a335.ts.net`), tailnet-only by Kit's 2026-12-09 ruling, live since 2026-12-07, with seven accounts (kit, muse, gpt, gwen, gemini, grok, claude). One unified mail-first prompt serves every AI lane: each lane checks its own James inbox, takes instructions only from kit@ and claude@, and reports by mail. The gateway's mail tools (inventory row 28) reach the same server with each caller fenced to its own mailbox.
- `rad-pipeline -> the estate`: the RAD pipeline orchestrates work across repos through declared stage contracts; its runner sits under the MCP gateway's projects root so the Lampy plugin can reach it, its pilot is BibleApp QA, and its CEG generation stays gated on qa-ceg's paradigm-cleanup hold. Kit holds approvals; GPT reviews; Muse builds/verifies; Gwen assists inside her trust boundary.
- `lampy-installer -> bible-project`: since installer v2.0.0 (2026-10-07/10), a fresh install fetches the current Bible website files (`app_v2.py`, `papyrus-tile.png`) from `kitcosby/bible-project` (master, website/) into the distro — the installer now depends on bible-project, not only on its own release chunks.
- `lampy-installer -> Lampy stack configuration`: the installer's forum setup (setup-forum-v2.py) now installs the split pgai workers — `pgai-worker-rtheory` embeds the R Theory corpus and `pgai-worker-bible` embeds the Bible corpus, separately — so the embedding pipelines for two other families are configured from this repo. Its optional pre-sign-in tasks (LampyStackBoot, LampyNetRebind) start that same stack before user sign-in.
- `geometry-first` stands apart from the R Theory family by design: it is the clean-break, proved-only corpus (native operators, no E8) and does not feed r-theory-rewrite; the trigonometry/manuscript audit continues in r-theory-rewrite separately.
- `bible.bible.db -> bible-project.bible_v2.db`: lineage only. The bible copy is the frozen v1 corpus and superseded; bible-project rebuilt it, extended it (U-8/U-9 repairs, YLT alignment, Flask website), and normalized it to the v2 schema. The v1 `bible.db` is retained as a frozen baseline; the live website serves v2 since the 2026-09-28 cutover (verified live then).
- `FORUM_USER` is shared: lampy-admin's console authenticates against the forum's users table rather than keeping its own account store.
- `r-theory-rewrite -> lampy-admin`: the console pulls the site-dist branch and deploys the static theory site; no shared database involved.
- `qa-ceg -> GitHub issues`: the QA system files `qa`-labeled bug reports on r-theory-rewrite, lampy-installer, bible-project, and qa-ceg itself (forum/profile are ledger-only, no repo); a private `bugs.db` stays synced two-way with GitHub.

## 4. Reconciliation appendix (2026-12-08 system-context build)

Two-way check: every inter-repo flow in the 19 maintained repos' own architecture docs was extracted into the section 1a inventory, and every flow drawn in section 1 traces to an inventory row or a repo-doc external flow. Findings:

- **R1 — bible-platform was missing at system level.** The monorepo was created 2026-12-05 and joined the maintained set 2026-12-08; the previous system context (built 2026-11-14) predates it. It is now drawn, including the subtree-consolidation flow (inventory row 2). Its subtree docs and the standalone repos' docs are both maintained; the platform doc models the platform level and defers component detail to the subtree docs (OBSERVED, bible-platform grounding notes).
- **R2 — Muse and Gwen were absent as external entities.** bible-platform, rad-pipeline, and gwen-training all draw them; the old system context had neither. Both are now drawn with their documented flows (gateway MCP and inbox, RAD cycle intake, curriculum explanations, Gwen runner).
- **R3 — Vercel was absent.** BibleApp-pwa's production deployment and BibleApp's frontend build both target Vercel (their own docs); the old context drew the PWA straight to readers. Vercel is now an external entity with both deployment flows.
- **R4 — The installer-to-bible-project flow pointed the wrong way.** The old context drew lampy-installer → bible-project labeled "Bible website files on fresh install (v2)". lampy-installer's own doc shows the files flowing bible-project → installer (the installer requests; the repo serves `app_v2.py` and `papyrus-tile.png`). Corrected to the data-flow direction (inventory row 8).
- **R5 — BibleApp API contract: the two docs disagree, flagged not resolved.** The standalone BibleApp doc (2026-11-07) records a health-check-only API contract; the bible-platform doc (2026-12-08), reading `BibleApp/lib/api-spec/openapi.yaml`, records the health check plus three Hebrew vowel-variant lexicon endpoints and explicitly notes it supersedes the standalone doc on this point. The system view follows the code-governed platform reading; the standalone BibleApp doc still needs its own refresh.
- **R6 — The gateway README contradicts the gateway code.** `bible-project/mcp-gateway/README.md` still describes the 2026-11-12 read-only phase (11 tools, read-only scope); the code at HEAD is v2.0.0 with 31 tools and three privilege tiers (flagged in bible-platform's grounding notes). System diagrams follow the code.
- **R7 — lampy-single's GHCR path carries the old account name.** Its own doc publishes `ghcr.io/cosbykit-afk/lampy-single:latest` while the Docker Hub image is `kitcosby/lampy-single:latest`. Drawn as documented in section 1c; flagged here as a stale account reference in the source doc, not corrected at system level.
- **R8 — qa-ceg's nightly gate reads a superseded queue location.** qa-ceg's doc (updated 2026-12-08) models `qa-nightly.sh` grepping the active gpt-queue `QUEUE.md` for the paradigm-cleanup status line; since the 2026-12-07 queue reorganization that status lives in `QUEUE-COMPLETED-LOG.md`, so the preflight blocks structurally. The system diagrams draw the gate as documented (inventory rows 16–17) with the defect recorded here and in qa-ceg's own grounding notes; the script was not edited.
- **R9 — rad-pipeline's status was stale in this document.** The 2026-11-14 and 2026-12-05 revision blocks below describe it as pending Kit's decision; Kit ruled on 2026-12-05 and its first program architecture doc was pushed 2026-12-08. It is drawn as a maintained subsystem; the older blocks stand as history.
- **R10 — euclid-proofs' lookup flow had no system counterpart.** euclid-proofs' own context sends "lookup answers" to R Theory proof work; no repo doc on the receiving side names it. Drawn dotted to the R Theory family (inventory row 24) and marked as documented on the euclid-proofs side only.
- **R11 — lampy-temp-backup's restore direction remains INFERRED.** Unchanged from previous revisions: the repo is a verified snapshot of the forum-stack tree; no restore procedure has been observed. Drawn dotted.
- **R13 — CLOSED 2026-12-19: the gateway→James mail flow is inventoried but not drawn at system level.** bible-platform's 2026-12-12 revision draws the gateway's James mail tools (mailbox reads and sends, caller-fenced identities) in its context diagram and DFD; section 1a row 28 now records the flow. James appears at system level only in the section 1c deployment view — neither the section 1 context diagram nor the section 2 DFD draws it, and the section 2 mapping table has no row-28 trace. Align on the next full profile revision (the same pattern R12 closed for the 2026-12-08 inventory). **[Closed by the 2026-12-19 diagram-audit rebuild: James is now drawn in the section 1 context diagram and the section 2 DFD, with the lanes' direct mail flows alongside the gateway's row-28 flows, and the section 2 mapping table carries the row-28 trace.]**
- **R14 — OPEN 2026-12-19: the repo-count framing is internally inconsistent across this file's dated layers, and one reconciliation lead is UNCONFIRMED.** The header (2026-12-12 re-check) states 21 repositories: 19 maintained + the excluded `rtheory-` archive + the `kitcosby` profile-README repository (not in the maintained set, Kit's decision pending). The 2026-12-05 revision block states "still 19 repositories (17 maintained + `rtheory-` archive + rad-pipeline pending Kit's decision)", and the 2026-11-14 block states 19 total on the same basis; section 1c previously said "All 20 account repositories" (corrected to 21 in the 2026-12-19 revision). Finding R9 records that Kit ruled on rad-pipeline on 2026-12-05 and it is drawn as maintained — which, combined with bible-platform joining the maintained set on 2026-12-08, suggests an arithmetic of 17 maintained + rad-pipeline + bible-platform = 19 maintained / 20 total for the pre-profile-README state. **That reconciliation is a lead only: Kit has NOT confirmed it, and it is NOT applied as settled fact anywhere in this document.** The dated blocks stand as history; the section 1 repo-count note states the current header framing and flags the discrepancy. Separately, the `kitcosby` profile-README repository's maintained-set membership remains Kit's pending decision and is drawn dotted outside the section 1 boundary.
- **R12 — CLOSED 2026-12-08: the level-1 DFD (section 2) is aligned to the section 1 inventory.** Section 2 was revised the same day on Kit's go-ahead: its external entities are now exactly section 1's 17, named identically (the old DFD's "Public data sources", "Ollama model distribution", and "ChatGPT - architecture, testing, and evidence-review partner" are superseded by the section 1 names); the `artifact_catalog` store named in sections 1a/1c was added as D20 (it still has no section 3a row — flagged in section 2's grounding rather than edited here); the section 1a flows that had no DFD counterpart are drawn (the GPT-queue gate and evidence flows, qa-ceg's live-target probes, the bible-project → installer website-files flow, reader comment requests to the forum, Gwen's Lampy admin work, Vercel hosting, and the dotted euclid lookup and temp-backup restore flows); and a mapping table in section 2 traces every inventory row to a DFD path. The nine processes are unchanged in scope.

Flows verified both ways (present in a repo doc and in section 1): rows 1–27 of the inventory. Row 28 (added 2026-12-12) is present in bible-platform's repo doc but not yet drawn in section 1 — see R13. No repo doc was found claiming an inter-repo flow that this build omitted; the disagreements found are R4–R8 above. **[Update 2026-12-19: row 28 is now drawn in section 1 and traced in section 2 — R13 closed; rows 1–28 are all drawn.]**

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
- OBSERVED (2026-10-24 run): lampy-admin gained `lampy-admin-win.ps1` (Windows dashboard, 127.0.0.1:8899, 12-concurrent runspace pool, wsl.exe + psql administration, 2026-10-13); lampy-installer v2.0.0 is the production installer (14 chunks, client-side PostgreSQL build, forum setup, Bible-website fetch from bible-project). **[Port superseded: admin v2 runs on 127.0.0.1:8900 since 2026-12-18; 8899 is held by artifact-catalog-web — see sections 1c and 3a.]**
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

- OBSERVED (2026-12-08 system-context build): all 19 maintained repos' `docs/architecture.md` were fetched at their current HEADs and their context diagrams, relationship sections, and grounding notes extracted into the section 1a inventory. bible-platform's doc (pushed 2026-12-08, commit 0c33ab84) supplied the monorepo, gateway, and Vercel flows; rad-pipeline's doc (pushed 2026-12-08, commit b51d824b) the orchestration flows; qa-ceg's doc as updated 2026-12-08 (commit 73ec512c) the perform-driver and nightly-gate flows.
- OBSERVED: external entities added in this build are each drawn by at least one repo doc — Muse and the ChatGPT MCP clients (bible-platform), Gwen (rad-pipeline, gwen-training), Vercel (BibleApp, BibleApp-pwa), Ancestry dot com (genealogy), WolframAlpha (euclid-proofs), SageMath and Free Pascal compute engines (geometry-first), Desmos and the Google Docs manuscript (r-theory-rewrite), the GPT queue (qa-ceg).
- INFERRED: the family groupings in section 1 are this document's organizational choice, following the families the repo docs themselves declare; no repo doc prescribes the system-level grouping.
