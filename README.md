# MedEquinox

**Healthcare Price, Quality & Market Intelligence**  
Enterprise analytics research prototype designed and developed by **Sachet Sandeep Utekar**.

MedEquinox turns fragmented public hospital records into comparable financial and operational intelligence. It combines real Medicare utilization and payment observations, CMS quality ratings, hospital cost reports and selected hospital price-transparency disclosures. The platform helps analysts identify price variation, compare providers, explore market concentration and quantify transparent business scenarios, without confusing reimbursement with a patient's final bill.

> **Current implementation status:** The interactive application and public-data ingestion pipeline are implemented and locally API-tested. The public-data snapshot uses DuckDB. Snowflake-native warehouse, stage, VARIANT, streams, tasks, SQL mart, Snowpark and role provisioning scripts are implemented in the private repository, but have not yet been run against an authenticated Snowflake account. Epic's sandbox adapter is implemented but authenticated integration is pending. No real patient records are used.

## The problem

Healthcare pricing data is reported in heterogeneous formats and payment measures are frequently confused with prices. Hospitals, consulting teams, employers and insurers need reproducible analysis that matches service, period, setting and geography, summarizes reported volumes, and tracks data coverage and quality. MedEquinox makes these distinctions explicit.

## Product

| Module | Decision support |
|---|---|
| Executive overview | Region, service setting and year-specific utilization and payment KPIs |
| Price intelligence | Medicare DRG/APC benchmarking, state peer dispersion, hospital-wide quality overlay; separate Michigan cash-disclosure explorer |
| Quality intelligence | Reported overall hospital stars, ownership, safety, mortality and readmission indicator counts |
| Market intelligence | State utilization tile map, weighted payment and aggregate reported expenditure |
| Financial analytics | 2024 cost-report financial data (one report per CCN, variable fiscal dates) |
| Scenario simulator | User-controlled volume, payment difference, share shifted and implementation cost |
| Epic interoperability | Sandbox-only code-context adapter; no production EHR connection |
| Snowflake observatory | Data coverage, source lineage, quality checks, actual query history when authenticated, ML holdout evaluation |

## Verified snapshot

| Dataset | Records | Scope |
|---|---:|---|
| Medicare service records | 501,566 | 2022–2024 inpatient; 2024 outpatient |
| Hospital quality register | 5,435 | CMS current public hospital information snapshot |
| Hospital cost reports | 6,026 | 2024 release extract; latest selected record per CCN |
| Posted cash-price groups | 6,679 | 3 Michigan Corewell hospitals; May 2026 files, facility CPT/HCPCS records, no modifiers/drug units |
| State/service/year peer groups | 44,310 | Peer median and interquartile range |

Source URLs, retrieval/build timestamp and SHA-256 checksums are in [data provenance](data/snapshot_manifest.json). The [state benchmark extract](data/state_benchmarks.csv) and [Michigan example](data/michigan_drg470_benchmark.csv) are derived from government public data, not synthetic patient records. Price disclosure files are linked rather than re-hosted.

## Architecture

```mermaid
flowchart TD
    A[CMS public datasets] --> B[Download and provenance hash]
    C[Hospital MRF CSV] --> B
    B --> D[Normalize and validate]
    D --> E[DuckDB demo snapshot]
    D --> F[Snowflake NDJSON stage]
    F --> G[BRONZE raw VARIANT + committed batches]
    G --> H[SILVER typed views]
    H --> I[GOLD marts and robust peer benchmarks]
    I --> J[Snowpark feature scoring]
    G --> K[Stream and opt-in audit task]
    E --> L[Read-only analytics API]
    I --> L
    M[Epic FHIR sandbox adapter] -. authorized code mapping .-> L
    L --> N[Interactive editorial analytics UI]
```

The dual-engine design separates a durable no-subscription demo from an explicitly authenticated Snowflake mode. It does not pretend DuckDB queries are Snowflake queries.

## Analytical methods

- Volume-weighted payment: sum of reported volume × average payment divided by total reported volume.
- Service-peer comparison: same reporting year, inpatient DRG or outpatient APC, state and code; median and interquartile range. Peer groups below five are not anomaly-scored.
- Cash price extraction: comparable five-character CPT/HCPCS facility charges, positive cash dollar amounts, explicit code type and setting; no modifier or drug-unit records.
- Quality comparison: hospital-wide current CMS stars are plotted alongside historical service payment; they are not procedure-specific quality scores.
- Scenario analysis: hypothetical eligible volume × shifted share × (reference payment − alternative payment), less implementation cost.
- Temporal ML evaluation: 2022 features predict 2023 targets for training; 2023 features predict 2024 holdout. The model does not use target-year volume or target-year quality to predict payment.

| Temporal evaluation | Result |
|---|---:|
| Training rows | 145,770 |
| Held-out rows | 145,349 |
| Gradient boosting MAE | $2,388.47 |
| Previous-provider/peer fallback baseline MAE | $2,342.99 |
| Gradient boosting median absolute error | $849.28 |

The simpler baseline performed better by MAE; MedEquinox does not promote the model as superior. See [model evaluation](data/model_evaluation.json).

## Example: Michigan

Select Michigan, 2024, inpatient, DRG 470 (major hip and knee joint replacement or reattachment of lower extremity without major complication or comorbidity). Compare published average payment, submitted charge, volume, and current overall hospital rating. Investigate the price gap against the Michigan peer median before interpreting performance. Then use the scenario simulator with a hypothetical share of eligible volume and explicit implementation cost.

The analysis describes published Original Medicare data, not an individual's price estimate, clinical treatment recommendation, or evidence that shifting patients is feasible. Facility rankings are contextual, not prescriptions.

## Documentation

- [Technical architecture](docs/architecture.md)
- [Methodology, data quality and limitations](docs/methodology.md)
- [Snapshot manifest and source URLs](data/snapshot_manifest.json)
- [State benchmark extract](data/state_benchmarks.csv)
- [Michigan DRG 470 benchmark](data/michigan_drg470_benchmark.csv)
- [Model evaluation](data/model_evaluation.json)

## Governance and copyright

The public repository contains documentation and reproducible data summaries. Application source, transformations, server code and deployment configuration are maintained privately. Credentials are not published. Browser-delivered HTML/CSS/JavaScript can naturally be inspected in a working public web app, but proprietary backend source is not in the public repository.

© 2027 Sachet Sandeep Utekar. Source datasets retain their original terms. This independent research project is not affiliated with CMS, Epic, Snowflake or the named hospitals. Not clinical, insurance, or patient-specific financial advice.
