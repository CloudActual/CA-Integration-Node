# ISIC Codex — Tracker

## Open Items
- [ ] Add schema test (CSV header = Section, Name).
- [ ] Add CLI flags to generator (`--levels`, `--out`).
- [ ] Draft crosswalk module design note.
- [ ] Warehouse loader POC.

## Decisions (Architectural)
- [ ] Artifacts remain CI-only (no binaries committed) — reaffirm per quarter.
- [ ] Prefer CSV/XLSX as source-of-truth over JSON until warehouse stage.
- [ ] Crosswalks live in separate module to keep codex clean.

## Risks / Mitigations
- Source drift → pin source version; CHANGELOG on updates.
- Schema creep → semver bump; notify dependents via release notes.

## Links
- MANIFEST: `docs/MANIFEST.md`
- MACHINE MANIFEST: `docs/INTEGRATION_MANIFEST.yaml`
- ROADMAP: `docs/ROADMAP.md`
