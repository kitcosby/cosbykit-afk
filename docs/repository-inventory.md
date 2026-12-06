# GitHub repository inventory

**Owner:** [`kitcosby`](https://github.com/kitcosby)  
**Checked:** 2026-12-06  
**Scope:** All 19 repositories returned by the connected GitHub account's repository listing on this date.

This is an ownership and purpose map, not a claim that every repository is equally active or maintained. Canonical-source and archival decisions are called out explicitly. No repository is deleted, renamed, archived, or merged by this document.

## R Theory and mathematical research

| Repository | Role | Current recommendation |
|---|---|---|
| [r-theory-rewrite](https://github.com/kitcosby/r-theory-rewrite) | Canonical R Theory rewrite, website, page-level validation scripts, database snapshot, research notes, and Works Cited register | **Canonical source** for the rewrite and its website |
| [R-Theory](https://github.com/kitcosby/R-Theory) | Selected backup mirror of supporting rewrite materials | Retain as a mirror; do not develop competing canonical content here |
| [euclid-proofs](https://github.com/kitcosby/euclid-proofs) | Claim-by-claim Euclid/extension-proof archive, ledgers, source extracts, vector/search tooling, and cumulative trigonometric proof | Retain as a distinct audit corpus; its records are not duplicates of the rewrite's page-level scripts |
| [geometry-first](https://github.com/kitcosby/geometry-first) | Separate geometry-first unification corpus with its own proof standard and a large Sage/Python verification suite | Retain separately; do not merge into the E8/R Theory rewrite without an explicit research decision |
| [rtheory-](https://github.com/kitcosby/rtheory-) | Projection Craft modular Book-16 frontier harness and structured research artifacts | Active, distinct computational project; not an archive mirror and not a replacement for the canonical rewrite |

## Bible and translation

| Repository | Role | Current recommendation |
|---|---|---|
| [bible-project](https://github.com/kitcosby/bible-project) | Current Bible corpus, database/build tooling, alignment and variant processing, research, website/API, and MCP gateway | **Canonical current project** |
| [Bible](https://github.com/kitcosby/Bible) | Earlier partial copy of the Bible corpus/build work | Historical copy; preserve until unique files and history have been checked |
| [BibleApp](https://github.com/kitcosby/BibleApp) | Application workspace containing an Express API, React/Vite frontend artifact, shared API packages, and mockup sandbox | Retain as a distinct workspace/API project; its frontend remains a separate implementation from the static PWA |
| [BibleApp-pwa](https://github.com/kitcosby/BibleApp-pwa) | Static, installable PWA with reader/study/search views, browser-local choices, and service-worker caching; consumes the Bible corpus API | Retain as a distinct static/offline delivery target; do not merge into the workspace without a migration plan |

## Lampy and operations

| Repository | Role | Current recommendation |
|---|---|---|
| [lampy-admin](https://github.com/kitcosby/lampy-admin) | Flask web and SSH administration console, Windows-side administration utility, service/database/mail/model controls | Retain |
| [lampy-installer](https://github.com/kitcosby/lampy-installer) | Windows/WSL2 installation, database build, startup configuration, verification, and uninstall tooling | Retain |
| [lampy-single](https://github.com/kitcosby/lampy-single) | Docker-based single-container Lampy stack, forum application, build scripts, and service supervision | Retain as a distinct deployment target |
| [lampy-deps](https://github.com/kitcosby/lampy-deps) | Offline Python wheelhouse and vendored Ollama build inputs distributed as release assets | Retain; release assets are part of its purpose |
| [lampy-temp-backup](https://github.com/kitcosby/lampy-temp-backup) | Historical Lampy snapshot containing control-plane, DB-console, payments, forum, and other legacy modules | Retain intact; contains substantial material not represented by current component repositories |
| [cosbykit-afk](https://github.com/kitcosby/cosbykit-afk) | Ecosystem-level repository inventory, deployment notes, and system-wide architecture documentation | Retain as architecture documentation; it is not the GitHub profile README |

## QA, orchestration, training, and other research

| Repository | Role | Current recommendation |
|---|---|---|
| [qa-ceg](https://github.com/kitcosby/qa-ceg) | Cause-effect graph parser/evaluator, exhaustive input-state enumeration, suite generation, QA drivers, and issue workflow | Retain as shared QA infrastructure |
| [rad-pipeline](https://github.com/kitcosby/rad-pipeline) | Architecture-led RAD stage pipeline with contracts, evidence records, scheduling, execution, reconciliation, and acceptance state machine | Retain as a distinct orchestration project; its own docs define the implementation and approval boundaries |
| [genealogy](https://github.com/kitcosby/genealogy) | Verified genealogy research and public-safe GEDCOM build | Retain separately; preserve its public/private data boundary |
| [gwen-training](https://github.com/kitcosby/gwen-training) | Gwen training curriculum, lesson material, and local runner helper | Retain separately from runtime infrastructure |

## Consolidation and documentation principles

1. One canonical source per actively developed product or research corpus.
2. Mirrors and snapshots must identify their source, synchronization state, and purpose.
3. Preserve Git history and unique research artifacts; archive only after a path-by-path comparison and explicit approval.
4. Keep distinct proof standards, mathematical corpora, deployment targets, and privacy boundaries separate.
5. Document actual source behavior separately from planned work, historical behavior, and deployment claims.
6. Put reproducible verification records beside the existing validation system only when their scope fits. Do not create duplicate repositories or ledgers merely to hold copies of existing scripts.
7. Review branches and deployment dependencies before pruning branches or changing repository names.
8. Prefer focused module/function documentation and architecture maps over duplicating entire READMEs.

## Suggested documentation sequence

1. Document the canonical research/build flows in `r-theory-rewrite` and `bible-project`, including their registries, generators, validators, and evidence/status conventions.
2. Document the BibleApp runtime boundary across `bible-project`, `BibleApp`, and `BibleApp-pwa`; distinguish source code, API contracts, deployment, and verified live behavior.
3. Document Lampy installation, runtime supervision, admin operations, and dependency assembly across the current component repositories; compare the historical backup without modifying it.
4. Document the executable contracts in `qa-ceg` and `rad-pipeline`, including failure behavior, state transitions, and evidence outputs.
5. Add or improve module/function-level comments in source files where behavior, invariants, side effects, or non-obvious algorithms are not already explained.
6. Review the smaller research/training repositories and add concise source maps where their existing README is insufficient.

## Snapshot limitations

This 2026-12-06 refresh is based on the connected account's repository listing, recursive file trees, selected current READMEs, architecture documents, and targeted source-file reads. It confirms repository visibility and source-tree structure at the time of inspection. It is not a full branch-ancestry audit, dependency/security audit, runtime test, deployment verification, or proof that every documented feature is operational. Per-repository documentation must record its own inspected branch/commit and verification basis.
