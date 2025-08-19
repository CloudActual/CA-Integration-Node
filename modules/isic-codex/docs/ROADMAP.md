# ISIC Codex — 90-Day Roadmap

## Phase 1 — Stabilize (Week 1–2)
- ✅ Lock top-level ISIC export (A–U).
- ✅ CI artifacts enabled (workflow scoped to `modules/isic-codex/**`).
- Add tests: header/schema validation.

## Phase 2 — Enrich (Week 3–6)
- Add ISIC Divisions (2nd level) CSV/XLSX.
- Add CLI flags: `--levels top|divisions|all`.
- Publish data schema JSON for downstream ETL.

## Phase 3 — Crosswalks (Week 7–10)
- Optional module: `taxonomy-crosswalks` (ISIC↔NAICS/GICS/ICB).
- Contract tests for column mapping integrity.

## Phase 4 — Integrate (Week 11–12)
- Data warehouse load scripts (BQ/Snowflake).
- Sample dashboard (read-only) consuming artifacts.
