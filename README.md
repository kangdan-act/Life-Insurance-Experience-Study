# Life Insurance Experience Study Engine

A production-style actuarial analytics project that converts synthetic term-life
policy and claim records into validated mortality and lapse insights,
credibility-aware assumption recommendations, and management-ready reporting.

[![Open Live Dashboard](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://life-insurance-experience-study-cz5ftpqtyssgvudyuu2ctd.streamlit.app/)

**[Launch the interactive experience-study dashboard →](https://life-insurance-experience-study-cz5ftpqtyssgvudyuu2ctd.streamlit.app/)**

![Experience-study executive dashboard](docs/assets/dashboard-overview.jpg)

##### NOTE: No real policyholder information is used.

## Executive result

The 2021–2025 study contains **63,642.64 life-years**.

| Measure | Actual | Expected | A/E | 95% A/E interval | Credibility | Action |
|---|---:|---:|---:|---:|---:|---|
| Mortality count | 127 | 113.91 | 111.5% | 92.9%–132.7% | 57.5% | `MONITOR` |
| Mortality amount | 55.35M | 50.89M | 108.8% | — | — | — |
| Voluntary lapse | 3,006 | 2,969.82 | 101.2% | 97.6%–104.9% | 100.0% | `MAINTAIN` |

Portfolio mortality is moderately adverse but not sufficiently conclusive for
an immediate basis change: credibility-weighted A/E is **106.6%**, and the 95%
interval includes 100%. Two targeted reviews are more decision-useful:

- **TERM10 / 500K–749K mortality:** 16 actual vs. 7.91 expected deaths,
  202.3% A/E, lower 95% bound 115.6%;
- **TERM30 duration-1 lapse:** 221 actual vs. 187.31 expected lapses,
  118.0% A/E, lower 95% bound 102.9%.

See the [assumption recommendation](docs/assumption_recommendation.md) and
[executive memo](docs/executive_memo.md) for interpretation and proposed action.

## What this demonstrates

- reproducible synthetic insurance data with deterministic seeds;
- relational modeling for policies, products, assumptions, claims, and studies;
- fractional calendar-year exposure split at policy anniversaries;
- explicit leap-day and anniversary-date handling;
- mortality count and amount A/E;
- lapse A/E with competing death, lapse, and maturity termination;
- calendar trend, issue cohort, and multidimensional segment diagnostics;
- Poisson uncertainty intervals and limited-fluctuation credibility;
- rule-based, auditable assumption-review flags;
- 19 fail-fast reconciliation controls;
- portable result exports and an interactive Streamlit dashboard.

## Analytical architecture

```mermaid
flowchart LR
    A[Deterministic Python generator] --> B[Policy, claim & assumption CSVs]
    B --> C[(PostgreSQL source model)]
    C --> D[Validated policy-time exposure spine]
    D --> E[Mortality experience mart]
    D --> F[Lapse experience mart]
    E --> G[Intervals, credibility & actions]
    F --> G
    G --> H[19 fail-fast controls]
    H --> I[Portable CSV exports]
    I --> J[Streamlit dashboard]
    G --> K[Executive memo]
```

Every recommendation can be traced to source data, an explicit methodology,
and a stored validation result.

## One-command run

Requirements: Python 3.11+, Docker, and Docker Compose.

```bash
./scripts/run_study.sh
```

The command performs ten steps:

1. generate the deterministic 20,000-policy dataset;
2. start PostgreSQL 16;
3. rebuild the relational schema;
4. load policies, assumptions, and claims;
5. construct mortality exposure;
6. calculate mortality diagnostics and governance results;
7. construct lapse exposure from the validated exposure spine;
8. calculate lapse diagnostics and governance results;
9. run 19 fail-fast controls;
10. export dashboard-ready CSVs.

Override the default volume and seed if needed:

```bash
POLICY_COUNT=50000 STUDY_SEED=12345 ./scripts/run_study.sh
```

## Dashboard

After running the study:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r dashboard/requirements.txt
streamlit run dashboard/app.py
```

The dashboard contains executive summary, mortality trend, segment
investigation, lapse, and data-control views. It reads portable files in
`data/outputs`, so a live database connection is not required.

## Tests

```bash
python3 -m unittest discover -s tests -v
./scripts/test_sql.sh
```

The SQL suite rebuilds the local schema with a small edge-case fixture. Rerun
`./scripts/run_study.sh` afterward to restore the full study.

Coverage includes:

- source reproducibility and claim-policy reconciliation;
- leap-day issue anniversaries;
- deaths exactly on anniversaries;
- one-day and full-leap-year exposure;
- exposure continuity;
- fail-fast behavior for a missing mortality assumption.

## Methodology in brief

For policy segment `i`:

```text
Exposure_i               = active days / calendar-year days
Expected deaths_i        = Exposure_i × mortality qx_i
Expected claim amount_i  = Exposure_i × mortality qx_i × face amount_i
Expected lapses_i        = Exposure_i × lapse q_i
Credibility Z            = min(1, sqrt(actual events / 384.16))
Credibility-weighted A/E = 1 + Z × (raw A/E - 1)
```

The complete conventions, Poisson interval approximation, credibility standard,
and action thresholds are documented in [methodology](docs/methodology.md).

## Repository structure

```text
.
├── dashboard/
│   ├── app.py
│   └── requirements.txt
├── data/
│   ├── generated/              # reproducible source CSVs
│   └── outputs/                # portable result and control CSVs
├── docs/
│   ├── assets/dashboard-overview.jpg
│   ├── assumption_recommendation.md
│   ├── data_dictionary.md
│   ├── executive_memo.md
│   ├── methodology.md
│   ├── model_limitations.md
│   └── validation_controls.md
├── scripts/
│   ├── export_results.sh
│   ├── run_study.sh
│   └── test_sql.sh
├── sql/
│   ├── 01_schema.sql
│   ├── 02_load_data.sql
│   ├── 03_build_exposure.sql
│   ├── 04_mortality_analysis.sql
│   ├── 05_validation.sql
│   ├── 06_build_lapse_exposure.sql
│   └── 07_lapse_analysis.sql
├── src/generate_data.py
├── tests/
└── compose.yaml
```

## Documentation

- [Methodology](docs/methodology.md)
- [Data dictionary](docs/data_dictionary.md)
- [Validation controls](docs/validation_controls.md)
- [Assumption recommendation](docs/assumption_recommendation.md)
- [Executive memo](docs/executive_memo.md)
- [Model limitations](docs/model_limitations.md)

The project is a synthetic portfolio demonstration and not a production
actuarial opinion.
