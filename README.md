<p align="center">
  <img src="assets/medequinox-logo.svg" alt="MedEquinox — Healthcare Price, Quality & Market Intelligence" width="900"/>
</p>

<p align="center">
  <a href="https://medequinox.onrender.com"><img alt="Open live demo" src="https://img.shields.io/badge/Live_Demo-Render-087F83?style=for-the-badge"/></a>
  <a href="docs/technical-documentation.md"><img alt="Technical documentation" src="https://img.shields.io/badge/Technical_Documentation-Read-101F33?style=for-the-badge"/></a>
  <a href="https://github.com/sachetutekar/MedEquinox/releases"><img alt="Releases" src="https://img.shields.io/github/v/release/sachetutekar/MedEquinox?style=for-the-badge&color=087F83"/></a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white"/>
  <img alt="DuckDB demo" src="https://img.shields.io/badge/DuckDB-Live_Demo-FFF000?logo=duckdb&logoColor=black"/>
  <img alt="Snowflake integration ready" src="https://img.shields.io/badge/Snowflake-Integration_Ready-29B5E8?logo=snowflake&logoColor=white"/>
  <img alt="Automated test results" src="https://img.shields.io/badge/Automated_Tests-9%2F9_Passed-087F83"/>
  <img alt="Public data" src="https://img.shields.io/badge/Data-Public_Aggregates-52687B"/>
</p>

<p align="center"><strong>Designed and developed by Sachet Sandeep Utekar</strong></p>

<p align="center">
  <a href="https://medequinox.onrender.com">Launch MedEquinox</a> ·
  <a href="#explore-the-workbench">Explore features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#documentation-and-evidence">Documentation</a>
</p>

---

## What is MedEquinox?

**MedEquinox is a healthcare market intelligence and reproducible analytics research platform.** It brings together public Medicare utilization and payment observations, hospital quality information, cost reports, and selected cash-price disclosures in one analytical workbench.

Its core purpose is to make heterogeneous healthcare economics data comparable **without conflating the meanings of reimbursement, submitted charges, posted cash prices, quality ratings and hospital finances**.

> **Availability:** The public app is deployed on Render and operates with real public data using DuckDB. A Snowflake-native pipeline, Snowpark scoring, native Streamlit option and Epic FHIR R4 sandbox adapter are implemented but require authenticated setup and validation. No patient records are used.

### Why it matters

| Audience | Potential value |
|---|---|
| Healthcare providers | Identify historical service-level payment variation and examine reported hospital financial indicators. |
| Payers and benefits teams | Compare equivalent service benchmarks and test explicit hypothetical contracting assumptions. |
| Consulting and market analysts | Assess state-level utilization, payment patterns, provider coverage and data limitations. |
| Data and AI teams | Study public-data ingestion, validation, temporal ML evaluation, robust peer analytics and a cloud warehouse migration design. |

## Verified reference data

| Dataset | Record count | Coverage |
|---|---:|---|
| Medicare service observations | **501,566** | 2022–2024 inpatient; 2024 outpatient |
| Hospital quality records | **5,435** | CMS hospital information snapshot |
| Hospital cost reports | **6,026** | 2024 extract; latest selected report per CCN |
| Posted cash-price groups | **6,679** | Three Michigan Corewell hospitals |
| Service-peer benchmark groups | **44,310** | Year, setting, state and service code |

These are published aggregate and provider-level records, not patient counts. Source URLs, SHA-256 digests, file sizes and the reference build timestamp are available in the [snapshot manifest](data/snapshot_manifest.json). A fresh build can change counts when upstream records change.

## Explore the workbench

| Module | Analytical capabilities |
|---|---|
| **Executive overview** | Geographic, year and service-specific payment and utilization summaries. |
| **Price intelligence** | Medicare DRG/APC benchmarks, state peer dispersion, quality overlay and separate posted-cash explorer. |
| **Quality intelligence** | CMS overall ratings, ownership, safety, mortality and readmission indicator counts. |
| **Market intelligence** | State-level tile map, weighted payment, reported volume and estimated aggregate expenditure. |
| **Financial analytics** | Reported revenue, expenses, net income, beds and uncompensated care. |
| **Scenario simulator** | User-controlled hypothetical gross/net payment difference with volume, share and implementation cost. |
| **Epic interoperability** | FHIR R4 sandbox integration design for eligible service-code context; not a production EHR connection. |
| **Snowflake observatory** | Coverage, data-quality checks, lineage, historical ML metrics and authenticated query-history design. |

## Architecture

```mermaid
flowchart TD
    CMS[CMS public datasets] --> ING[Fetch and hash sources]
    MRF[Hospital cash disclosures] --> ING
    ING --> N[Normalize and validate]
    N --> DB[DuckDB read-only public demo]
    N -. optional authenticated load .-> BR[Snowflake BRONZE / NDJSON / VARIANT]
    BR --> SI[SILVER typed active-batch views]
    SI --> GO[GOLD analytics marts and robust-gap UDF]
    GO -. optional scoring .-> SP[Snowpark review signals]
    BR --> AUD[Stream and suspended audit task]
    DB --> API[Read-only Python analytics API]
    GO -. authenticated mode .-> API
    E[Epic FHIR sandbox adapter] -. authorized code context .-> API
    API --> UI[Interactive web dashboard]
```

| Engineering layer | Technology |
|---|---|
| Application | Python HTTP API, JavaScript, HTML, CSS |
| Analytics | DuckDB, SQL, robust peer statistics |
| Data engineering | Source ingestion, typed normalization, SHA-256 lineage, duplicate / missing-data checks |
| Applied ML | Scikit-learn histogram gradient boosting, historical temporal holdout and lagged baseline |
| Target cloud warehouse | Snowflake stages, VARIANT, validated batch ledger, SQL marts, Snowpark and role controls |
| Interoperability | Epic FHIR R4 sandbox adapter |
| Hosting | Render free compute plan; test-gated builds and readiness health check |

[Read the full architecture and engineering documentation](docs/technical-documentation.md).

## Analytics and model evaluation

The service-peer benchmark uses a same-year, same-setting, same-state, same-code median and interquartile range:

```text
Weighted payment = SUM(volume × payment) / SUM(volume)

Robust gap = (payment − peer median) / (Q3 − Q1)

Scenario net difference =
  eligible volume × shifted share × (reference payment − alternative payment)
  − implementation cost
```

A robust score is undefined for peer groups with fewer than five observations or zero IQR. It is a descriptive review signal, not evidence of overpricing or fraud.

### Temporal ML holdout

| Metric | Result |
|---|---:|
| Training target / holdout target | 2023 / 2024 |
| Training observations | 145,770 |
| Held-out observations | 145,349 |
| Gradient boosting MAE | $2,388.47 |
| Prior-provider/peer fallback MAE | **$2,342.99** |
| Gradient boosting median absolute error | $849.28 |

The simple historical baseline achieved lower MAE. The project transparently reports this result rather than claiming that the ML model is superior. The public UI displays the evaluation artifact, not a prospective prediction service.

## Demo walkthrough: Michigan

Select **Michigan example** on the [live dashboard](https://medequinox.onrender.com). It opens 2024 inpatient DRG 470, major hip and knee joint replacement or reattachment of lower extremity without major complication or comorbidity.

| Reference snapshot | Observed value |
|---|---:|
| Facility observations | 37 |
| Reported discharges | 1,129 |
| Minimum average total payment | $12,710.74 |
| Median average total payment | $16,099.43 |
| Maximum average total payment | $23,498.23 |

Use the benchmark to explore geographic peer variation, then the simulator to inspect hypothetical payment differences. These are provider-level historical observations, **not individual cost estimates, clinical recommendations, or validated savings projections**.

## Validation and responsible engineering

| Test / quality check | Result |
|---|---|
| Python and JavaScript syntax | Passed |
| Automated API/data tests | 9/9 passed locally and in Render build |
| Local HTTP smoke tests | 17 successful route checks |
| Live deployment and data checks | Verified HTTP 200; reference data counts reproduced |
| Duplicate service keys | 0 |
| Nonpositive service payments | 0 |
| Unrated hospitals / unmatched service-to-quality rows | 2,269 / 3,603 (retained explicitly) |

Native Snowflake and authenticated Epic execution have **not** yet been validated. The public demo does not pretend to return Snowflake query IDs, credits, or production EHR data.

## Documentation and evidence

| Resource | Description |
|---|---|
| [**Comprehensive technical documentation**](docs/technical-documentation.md) | System design, data engineering, analytical formulas, model evaluation, warehouse design, security, verification and roadmap |
| [Technical architecture](docs/architecture.md) | System boundaries, analytical layers and logical data model |
| [Methodology & limitations](docs/methodology.md) | Data definitions, quality assumptions and interpretation boundaries |
| [Source manifest](data/snapshot_manifest.json) | Upstream official URLs, record counts, digest and build metadata |
| [State benchmark data](data/state_benchmarks.csv) | Derived public-data summary |
| [Michigan example data](data/michigan_drg470_benchmark.csv) | Reference DRG 470 benchmark observations |
| [Model evaluation](data/model_evaluation.json) | Historical temporal holdout and baseline metrics |
| [GitHub releases](https://github.com/sachetutekar/MedEquinox/releases) | Versioned documentation and release notes |

## Future scaling

- Provision an authorized Snowflake trial and validate the real warehouse-native ingestion, query history, Snowpark results and cost controls.
- Expand compatible cash-price source coverage and provenance by region.
- Add new reporting cohorts and temporal ML evaluation as public releases become available.
- Validate Epic sandbox access using authorized test credentials.
- Add production authentication, governance, load testing and operational observability before institutional deployment.

## Governance and copyright

This is an independent public-data research prototype, not a clinical decision system, insurance recommendation, or personalized price estimator. It does not use protected patient information or claim official affiliation with CMS, Snowflake, Epic, or named hospitals.

The application backend, executable transforms and deployment configuration remain in a **private source repository**. The public repository contains technical design, methodology and selected data summaries. Public browser assets are inspectable by visitors. The free hosted demo may experience cold starts and shared usage limits.

---

<p align="center">
  <strong>Made by Sachet Sandeep Utekar</strong><br/>
  © 2027 Sachet Sandeep Utekar. Original source datasets retain their applicable terms.
</p>
