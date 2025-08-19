# ISIC Codex — Integration Manifest

**Umbrella:** Platform Architectures, Cybernetic Intelligence Frameworks, & Integrations Corporation (PACIFIC)  
**Module:** modules/isic-codex  
**Purpose:** Provide authoritative ISIC Rev.4 top-level exports (A–U) as CSV/XLSX plus basic visuals for downstream mapping (NAICS/GICS/ICB), pipelines, and dashboards.

---

## Interfaces (Inputs → Process → Outputs)

**Inputs**
- Standard ISIC Section list (baked-in; upgradable to external source later).
- (Optional, future) External taxonomy sources (NAICS/GICS/ICB) for crosswalks.

**Process**
- `scripts/generate_isic_codex.py` builds CSV/XLSX + a simple counts chart.
- CI workflow (`.github/workflows/isic-codex.yml`) regenerates on path changes.

**Outputs**
- `outputs/isic_sections.csv`
- `outputs/isic_sections.xlsx`
- `outputs/isic_counts.png` (artifact only; not committed)

---

## Downstream Integrations (planned)
- **taxonomy-crosswalks**: join ISIC → NAICS/GICS/ICB (module or service).
- **data-viz**: dashboards (e.g., Plotly/Streamlit) consuming CSV/XLSX artifacts.
- **brand-mapping**: align PACIFIC divisions (MAD, GR IND, Tensornetics, etc.) to ISIC sections.
- **ETL**: load to warehouse (BigQuery/Snowflake) for analytics.

---

## Versioning & Ownership
- **Owner:** PACIFIC / Integrations
- **Semver:** start at `0.1.0` (pre GA)
- **Data schema:** stable headers `Section`, `Name`.

---

## Risks & Controls
- **Source drift**: Lock source list and track updates in CHANGELOG.
- **Schema changes**: Require minor version bump, notify dependents.
- **Binary artifacts in git**: Prohibited; use CI artifacts only.

---

## Definition of Done (per change)
- Code change merged → CI green → artifacts published → README/MANIFEST updated if interface changes.
