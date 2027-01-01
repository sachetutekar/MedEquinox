# MedEquinox

**Healthcare Price, Quality & Market Intelligence**

*Making fragmented healthcare economics data comparable, interpretable and actionable.*

Designed and developed by **Sachet Sandeep Utekar**.

**[Explore the web application](https://medequinox.onrender.com)** · [Architecture](docs/architecture.md) · [Methodology](docs/methodology.md) · [Data provenance](data/snapshot_manifest.json)

> The public demonstration uses a read-only DuckDB snapshot of real public data. Snowflake ingestion, role-based warehouse provisioning and Snowpark transformations are implemented as a ready-to-connect integration; authenticated execution is pending. Epic FHIR integration is sandbox-only and not authenticated. No patient records are used.

---

## Why MedEquinox?

Healthcare analysts face a fundamental problem: submitted charges, Medicare reimbursements, posted cash prices, provider quality and hospital financial statements describe different things and are reported across disparate systems.

MedEquinox provides one analytical workbench to explore them **without conflating them**. Its goal is to help healthcare organizations make better-informed benchmarking, contracting, market-planning and financial research decisions using traceable public observations.

| Who benefits | What MedEquinox enables |
|---|---|
| Hospitals and health systems | Compare service-level payment patterns and hospital financial indicators with relevant peers |
| Payers and benefits teams | Explore comparable reimbursement benchmarks and model hypothetical contracting scenarios |
| Healthcare consultants | Analyze state-level utilization, payment dispersion and data coverage |
| Data and AI teams | Examine normalization, data lineage, robust peer scoring, temporal ML evaluation and warehouse migration design |

## Explore the product

| Workspace | What you can do |
|---|---|
| **Executive overview** | Examine year, region and service-specific utilization and weighted payment KPIs |
| **Price intelligence** | Compare DRG/APC payment observations, peer dispersion and quality overlays; separately explore posted cash charges |
| **Quality intelligence** | Review CMS overall stars, ownership and reported mortality, safety and readmission measures |
| **Market intelligence** | Compare state-level utilization, reported payment and estimated aggregate expenditure |
| **Financial analytics** | Examine hospital cost-report revenue, expenses, income and uncompensated care |
| **Scenario simulator** | Estimate hypothetical gross and net payment differences using explicit volume, share and implementation-cost assumptions |
| **Epic interoperability** | Inspect the R4 sandbox integration design and code-context workflow |
| **Snowflake observatory** | Review source coverage, data checks, lineage and historical model evaluation; live query telemetry requires an authenticated Snowflake connection |

## Data at a glance

The reference snapshot was reproduced in the deployment review:

| Public-data dataset | Records | Coverage |
|---|---:|---|
| Medicare service observations | **501,566** | Inpatient 2022–2024; outpatient 2024 |
| Hospital quality register | **5,435** | CMS hospital information snapshot |
| Hospital cost reports | **6,026** | 2024 extract; one selected record per CCN |
| Posted cash-price groups | **6,679** | Three Michigan Corewell hospitals; facility CPT/HCPCS disclosure subset |
| Service-peer groups | **44,310** | State, year, service setting and service code |

The [source manifest](data/snapshot_manifest.json) records source URLs, SHA-256 checksums, file sizes and build timestamp. [State benchmark data](data/state_benchmarks.csv) and [Michigan benchmark data](data/michigan_drg470_benchmark.csv) are provided as inspectable derived extracts. Hospital disclosure files are linked rather than re-hosted. Live-source rebuilds may change coverage and counts.

## System architecture

```mermaid
flowchart TD
    A[CMS utilization, quality and cost data] --> C[Public data ingestion]
    B[Hospital cash-price disclosures] --> C
    C --> D[Normalize, validate and hash sources]
    D --> E[DuckDB read-only demo]
    D -. optional authenticated pipeline .-> F[Snowflake stage and raw VARIANT]
    F --> G[Typed SILVER views]
    G --> H[GOLD analytics marts]
    H --> I[Snowpark peer feature scoring]
    F --> J[Streams and opt-in audit task]
    E --> K[Read-only analytics API]
    H -. optional live mode .-> K
    I -. optional live mode .-> K
    L[Epic FHIR sandbox adapter] -. authorized code context .-> K
    K --> M[Interactive web dashboard]
```

| Layer | Technology and design |
|---|---|
| Application | Python HTTP API, JavaScript, HTML and CSS |
| Analytics engine | DuckDB SQL (public demonstration) |
| Data engineering | Source ingestion, typed normalization, deduplication, explicit provenance and checksums |
| Statistical intelligence | Volume-weighted averages, provider/service peer medians and interquartile-range scoring |
| Machine learning | Scikit-learn histogram gradient boosting with temporal holdout and simple baseline |
| Target warehouse | Snowflake stages, VARIANT, SQL views, marts, Snowpark, role controls and opt-in tasks |
| Interoperability | Epic FHIR R4 sandbox adapter, no authenticated production connection |
| Hosting | Render free compute plan; automated build tests and database-readiness health check |

## Analytics and validation

- **Weighted payment:** sum of reported volume × average payment, divided by total reported volume.
- **Peer benchmark:** compare the same service code, region, setting and reporting year using a median and interquartile range. Groups with fewer than five observations or zero IQR are not anomaly-scored.
- **Cash-price comparison:** separate five-character CPT/HCPCS facility disclosures, positive posted cash amounts and explicit settings; exclude modifier and drug-unit records.
- **Quality context:** current overall hospital ratings are not historical procedure-specific outcome measures.
- **Scenario sensitivity:** eligible volume × shifted share × (reference payment − alternative payment), minus implementation cost. A scenario is not a forecast or guarantee.

### Historical ML evaluation

2022 features → 2023 training targets; 2023 features → 2024 holdout targets. Target-year volume and current quality are excluded as predictors.

| Metric | Historical result |
|---|---:|
| Training observations | 145,770 |
| Held-out observations | 145,349 |
| Gradient boosting MAE | $2,388.47 |
| Prior-provider / peer fallback baseline MAE | **$2,342.99** |
| Gradient boosting median absolute error | $849.28 |

The simpler baseline outperformed gradient boosting on MAE. This is a historical comparison, not a prospective or clinical model. See [evaluation artifact](data/model_evaluation.json).

### Deployment review

- All nine automated API/data tests passed on the freshly rebuilt snapshot and Render build.
- Python and JavaScript syntax checks passed; 17 local HTTP routes returned HTTP 200.
- The reference snapshot contained **zero duplicate service keys** and **zero nonpositive service payments**.
- Missing coverage is retained and reported: 2,269 unrated hospitals and 3,603 service rows without a matching quality record in the reproduced reference snapshot.
- The health endpoint verifies that the demo service dataset is queryable before declaring readiness.

## Try a real-data example: Michigan

1. Open the [dashboard](https://medequinox.onrender.com) and select **Michigan example**.
2. Explore **2024 · Inpatient · DRG 470**, major hip and knee joint replacement or reattachment of lower extremity without major complication or comorbidity.
3. Compare published payments, reported volume, current hospital-wide ratings and the Michigan peer benchmark.
4. Explore the scenario simulator using a hypothetical eligible volume and implementation cost.

| Reference snapshot measure | Result |
|---|---:|
| Facility observations | 37 |
| Reported discharges | 1,129 |
| Minimum average total payment | $12,710.74 |
| Median average total payment | $16,099.43 |
| Maximum average total payment | $23,498.23 |

These are provider-level historical Original Medicare observations, not personal quotes, clinical recommendations, or evidence that transferring patients is feasible.

## Scaling roadmap

- Connect an authorized Snowflake account and validate the warehouse-native pipeline, role permissions, query telemetry and cost controls.
- Expand machine-readable cash-price coverage using explicit service and setting compatibility.
- Extend longitudinal model evaluation and monitoring as additional CMS releases become available.
- Validate the Epic sandbox adapter with authorized test credentials before considering any governed clinical integration.

## Technical documentation and evidence

| Resource | Contents |
|---|---|
| [Architecture](docs/architecture.md) | Data flow and application/warehouse design |
| [Methodology](docs/methodology.md) | Definitions, analytics, validation and limitations |
| [Snapshot manifest](data/snapshot_manifest.json) | Source provenance and checksums |
| [State benchmark](data/state_benchmarks.csv) | Derived national/state data extract |
| [Michigan DRG 470 benchmark](data/michigan_drg470_benchmark.csv) | Reproducible example observations |
| [Model evaluation](data/model_evaluation.json) | Historical holdout metrics and baseline |

## Responsible use

MedEquinox is a research prototype, not a clinical decision system, individualized price estimate or insurance recommendation. It uses public aggregate and provider-level records, not patient identifiers or protected health information. There is no official affiliation with CMS, Snowflake, Epic or the named providers.

Public documentation and selected data summaries are available here. Proprietary application source, server-side transformations and deployment configuration are maintained privately; browser-delivered frontend files remain inspectable by web visitors. Credentials are not published.

The free hosted demonstration may take roughly a minute to wake after inactivity and is subject to Render's shared free-instance and usage limits. It is not a production SLA.

---

**Made by Sachet Sandeep Utekar**  
© 2027 Sachet Sandeep Utekar. Original data sources retain their respective terms.
