# Lampy — ecosystem and deployment notes

**Lampy** is a self-hosted forum and service stack comprising PostgreSQL 16,
TimescaleDB, pgvector, Apache, Ollama (local LLM), Apache James (mail),
code-server, and a Flask forum app.

## Repositories

| Repo | What it is |
|---|---|
| [lampy-single](https://github.com/kitcosby/lampy-single) | The stack itself: Dockerfile, build scripts, forum app |
| [lampy-installer](https://github.com/kitcosby/lampy-installer) | Windows installer (WSL2-based, downloads the system image) |
| [lampy-deps](https://github.com/kitcosby/lampy-deps) | Build dependencies: Python wheelhouse + Ollama mirror |

The [repository inventory](docs/repository-inventory.md) maps all 19
repositories owned by `kitcosby`, identifies canonical sources and mirrors,
and records current documentation and preservation boundaries.

## Assembling the pieces

Large files are split into parts on GitHub Releases (2 GB per-file
limit). Download **all** parts for the archive you need, then
concatenate them **in order** before extracting.

### Build dependencies ([lampy-deps](https://github.com/kitcosby/lampy-deps), release `build-deps-v1`)

**Python wheelhouse** (3.3 GB, 3 parts):

```bash
cat wheelhouse.tar.part00 wheelhouse.tar.part01 wheelhouse.tar.part02 > wheelhouse.tar
tar -xf wheelhouse.tar        # produces wheelhouse/
mv wheelhouse wheelhouse      # place beside the Dockerfile
```

**Ollama distribution mirror** (5 GB, 4 parts — `/usr/bin/ollama` and
`/usr/lib/ollama` from the pinned `ollama/ollama:latest` image):

```bash
cat ollama-donor.tar.part00 ollama-donor.tar.part01 \
    ollama-donor.tar.part02 ollama-donor.tar.part03 > ollama-donor.tar
tar -xf ollama-donor.tar      # produces ollama-donor/
```

### Current Windows/WSL2 installer ([lampy-installer](https://github.com/kitcosby/lampy-installer))

The current documented installer is `install-v2.ps1`, release `v2.0.0`.
It downloads the 13 GB system image in 14 chunks, verifies each chunk against
the manifest, imports the `lampy` WSL2 distro, builds the database components
from staged sources, configures services, and registers startup behavior.
Follow the [installer's current README](https://github.com/kitcosby/lampy-installer#install)
and [BUILD.md](https://github.com/kitcosby/lampy-installer/blob/main/BUILD.md)
for authoritative steps. The older `install.ps1` / seven-chunk instructions
are legacy and are not the current v2 procedure.

## License notes

- [Terms of Use](https://www.facebook.com/permalink.php?story_fbid=pfbid0EYdC7t3nnkshMjssisYwyix5p8JLyD3Ns7EvEkRP4ugNtB8z8dKcrBwdJKSqLKaPl&id=61594635330402)
- This account's original code is public domain ([The Unlicense](https://unlicense.org)).
- The stack bundles third-party components under their own licenses;
  see `COMPONENT_LICENSES.md` in lampy-single.
- **TimescaleDB**: the Timescale License permits free self-hosted use
  at any scale, but you may not offer TimescaleDB itself as a hosted
  database service. See `FEES.md` in lampy-single for the commercial
  breakdown (spoiler: license fees are $0 across the stack).

## System architecture

Text-based SAD documentation (Mermaid) for the ecosystem:

- [System-wide context diagram and database documentation](docs/system.md) —
  architecture-level subsystems, external entities, data flows, data stores,
  and cross-system entity relationships.
- [Complete repository inventory and preservation map](docs/repository-inventory.md) —
  all repositories returned by the `kitcosby` account listing, checked
  2026-12-06, with canonical-source and archival boundaries.
- [Current functionality map](docs/current-functionality-map.md) —
  source-oriented summary of each repository's current role, key modules,
  implementation boundaries, evidence basis, and documentation priorities.
- Per-repo architecture documents, where present:
  - [Bible](https://github.com/kitcosby/Bible/blob/main/docs/architecture.md)
  - [R-Theory](https://github.com/kitcosby/R-Theory/blob/main/docs/architecture.md)
  - [bible-project](https://github.com/kitcosby/bible-project/blob/master/docs/architecture.md)
  - [BibleApp](https://github.com/kitcosby/BibleApp/blob/main/docs/architecture.md)
  - [BibleApp-pwa](https://github.com/kitcosby/BibleApp-pwa/blob/main/docs/architecture.md)
  - [euclid-proofs](https://github.com/kitcosby/euclid-proofs) — proof archive and claim ledgers
  - [genealogy](https://github.com/kitcosby/genealogy/blob/main/docs/architecture.md)
  - [gwen-training](https://github.com/kitcosby/gwen-training/blob/main/docs/architecture.md)
  - [lampy-admin](https://github.com/kitcosby/lampy-admin/blob/main/docs/architecture.md)
  - [lampy-deps](https://github.com/kitcosby/lampy-deps/blob/main/docs/architecture.md)
  - [lampy-installer](https://github.com/kitcosby/lampy-installer/blob/main/docs/architecture.md)
  - [lampy-single](https://github.com/kitcosby/lampy-single/blob/main/docs/architecture.md)
  - [lampy-temp-backup](https://github.com/kitcosby/lampy-temp-backup/blob/main/docs/architecture.md)
  - [r-theory-rewrite](https://github.com/kitcosby/r-theory-rewrite/blob/main/docs/architecture.md)
  - [rad-pipeline](https://github.com/kitcosby/rad-pipeline/blob/main/docs/ARCHITECTURE.md)
