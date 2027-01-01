# MedEquinox — Technical Documentation
**Version 1.0.0 | Sachet Sandeep Utekar**
[Live demo](https://medequinox.onrender.com) · [Public repository](https://github.com/sachetutekar/MedEquinox)
## Contents
- 01. Executive technical overview
- 02. Architecture and execution paths
- 03. Source inventory and lineage
- 04. Engineering pipeline and data model
- 05. Analytical methods and definitions
- 06. Applied ML and model evaluation
- 07. Application modules and interface
- 08. Snowflake-native engineering design
- 09. Security, deployment and operations
- 10. Validated results and demonstration
- 11. Limitations, roadmap and references

## 01. Executive technical overview
A reproducible decision-support workbench for healthcare economics, with a deliberately separated public demo and optional authenticated warehouse.

> **Scope:** MedEquinox analyzes provider-level public data; it does not ingest patient records, calculate individual bills, make clinical recommendations or represent payer contract terms.

### The engineering problem

Claims reimbursement, hospital list and cash charges, utilization, hospital quality and financial reporting use different definitions, grains and time periods. Directly comparing them can create misleading conclusions. MedEquinox harmonizes identifiers and reporting windows while retaining these semantic differences.

### Capabilities and audiences

| User | Analytical value |
| --- | --- |
| Hospital finance teams | Investigate service-level payment differences and facility financial reporting. |
| Benefits and contracting teams | Explore comparable reference payments and transparent sensitivity scenarios. |
| Consultants and analysts | Examine state-level utilization, payment dispersion and data coverage. |
| Data / AI engineers | Review reproducible ingestion, warehouse modeling, temporal validation and lineage. |

### Execution status

| Component | Evidence |
| --- | --- |
| Public dashboard + DuckDB | Live on Render free plan; API and data checks passed. |
| Snowflake integration | Provisioning, loading, SQL marts and Snowpark code implemented; live trial not yet authenticated. |
| Epic interoperability | R4 sandbox adapter implemented; authenticated test call pending. |
| Machine learning | Historical holdout metrics saved; prior-provider baseline has lower MAE. |

Public app: https://medequinox.onrender.com | Documentation: https://github.com/sachetutekar/MedEquinox

## 02. Architecture and execution paths
A single read-only analytics interface supports local reproducible queries or an explicitly configured Snowflake session.

```mermaid
flowchart TD
 A[CMS public extracts] --> N[Normalize, hash and validate]
 B[Hospital disclosures] --> N
 N --> D[DuckDB read-only demo]
 N -. optional warehouse path .-> W[Snowflake GOLD]
 D --> API[Read-only API]
 W -. authenticated mode .-> API
 API --> UI[Interactive dashboard]
```


### Ingestion / analytical separation

The build downloads official source files and paginated hospital records, normalizes them in DuckDB and materializes a read-only snapshot. The optional loader transfers the same normalized public records to an internal Snowflake stage and publishes validated batches. The public build does not need a Snowflake account.

### Request lifecycle

A browser supplies region, year, service setting and optional code. The API validates the filter values, binds query parameters, reads the selected engine, normalizes JSON-compatible values and returns data with elapsed query time. The dashboard renders charts, comparisons and contextual notes. A connection failure in Snowflake mode returns an error; no silent fallback occurs.

> **Boundary:** The browser assets are necessarily visible to public visitors. Server logic, source transformations and warehouse scripts stay in the private source repository.

## 03. Source inventory and lineage
The reproduced reference snapshot includes 501,566 Medicare provider-service observations. All counts are record counts at their own grain, not unique patients.

| Source / scope | Records | Meaning |
| --- | --- | --- |
| CMS inpatient IPPS 2022–2024 + outpatient C-APC 2024 | 501,566 | Provider-service-year aggregate rows |
| CMS hospital information snapshot | 5,435 | Facility information and current hospital-wide quality |
| CMS cost report 2024 extract | 6,026 | One selected report per CCN; fiscal dates vary |
| Corewell disclosed cash charges | 6,679 | Grouped facility CPT/HCPCS rows from 3 Michigan hospitals |
| Derived service peers | 44,310 | State × year × setting × code groups |

### Provenance contract

The manifest records dataset name, source URL, source byte count and SHA-256 digest; the database provenance table also records build/retrieval context. The public repository retains the reference manifest, state benchmark extract, Michigan DRG 470 extract and historical model artifact. A fresh ingestion can change counts where upstream records change.

### Important source boundaries

CMS data represents published Original Medicare aggregates. Suppressed or absent cells are not zero. Hospital quality is current at retrieval, not a procedure-specific historical outcome. The financial extract includes variable fiscal end dates. Cash disclosures cover Watervliet, Reed City and Pennock hospitals only; no nationwide cash price coverage is claimed.

> **Source references:** See data/snapshot_manifest.json in the public repository for the exact official URLs and SHA-256 hashes.

## 04. Engineering pipeline and data model
Data normalization is designed around comparable grains and defensible joins, retaining nulls and explicit missing coverage.

```mermaid
flowchart LR
 A[Fetch public data] --> B[Normalize types and keys] --> C[Validate counts and fields] --> D[Peer views and marts] --> E[Publish snapshot]
```


| Entity | Key / grain | Notes |
| --- | --- | --- |
| hospitals | CCN | Six-character CMS facility identifier; rating may be null. |
| services | year + kind + CCN + code | Positive volume and payment; charge, Medicare portion and descriptions. |
| finance | CCN | Latest fiscal end date, then report record number. |
| cash_prices | hospital / date / code / type / description / setting / URL | Positive facility cash values; grouped min/max and records; no CCN equivalence. |
| service_peers | year + kind + state + code | Count, median, quartiles. |
| provenance | dataset | Source URL, bytes, digest and retrieval context. |

Cash parsing retains CPT/HCPCS codes with five alphanumeric characters and explicit facility billing class and setting, excludes modifier and drug-unit records, and aggregates positive amounts. Do not join cash prices to Medicare DRG/APC claims using code similarity or hospital name alone. The build stages a temporary DuckDB file and replaces the final snapshot after completion.

## 05. Analytical methods and definitions
Payment benchmarks are descriptive, contextual signals, not estimates of a patient's out-of-pocket cost.

### Volume-weighted reimbursement

**Weighted payment = Σ(volume × payment) / Σ(volume)**

Here payment is the published average total payment for inpatient services or average allowed amount for outpatient services; the separately reported Medicare portion is not interchangeable. The aggregate volume × average amount is indicative expenditure for the covered observations.

### Robust peer dispersion

**Gap score = (provider payment − peer median) / (Q3 − Q1)**

Peers share reporting year, care setting, state and code. A gap is undefined if fewer than five records are present or Q3 equals Q1. The Snowpark scoring path flags absolute gap greater than 1.5 as REVIEW; this is a triage rule, not evidence of fraud. It includes the focal provider in the peer distribution and does not adjust for unmeasured case mix.

### Quality and financial analysis

The benchmark joins hospital-wide ratings by CCN, keeping missing matches and missing ratings visible. Financial data reflects facility-level reported amounts (net patient revenue, expense, income, beds, costs and uncompensated care); it is not a service-line margin model. Aggregate finance is not an audited comparative statement.

### Scenario sensitivity

**Net difference = V × s × (P_reference − P_alternative) − C**

V is eligible volume, s is shifted share (fraction), and C is implementation cost. The calculator is a deterministic sensitivity illustration, not a validated savings projection, authorization to redirect care, or medical suitability assessment.

## 06. Applied ML and model evaluation
A temporal regression benchmark tests whether gradient boosting improves a simple historical payment reference.

```mermaid
flowchart LR
 A[2022 lagged features] --> B[2023 training target]
 C[2023 lagged features] --> D[2024 holdout target]
 B --> E[Gradient boosting]
 E --> F[Holdout MAE comparison]
 D --> F
```


| Experiment | Observed result |
| --- | --- |
| Training / test records | 145,770 / 145,349 |
| Gradient boosting MAE | $2,388.47 |
| Previous-provider fallback MAE | $2,342.99 |
| Gradient boosting median absolute error | $849.28 |
| MAE difference | $45.48 higher for boosting (+1.94%) |

Features: log-transformed prior-year national and state-service median payments, prior provider-service payment, peer count and missing-provider indicator. Absent provider values fall back to state, then national service medians; rows lacking a prior national code are excluded. HistGradientBoostingRegressor uses log1p targets and expm1 predictions (100 iterations, 20 leaf nodes, L2 regularization 2, seed 42).

> **Selection decision:** The simpler lagged provider/peer reference outperformed the model by MAE. The report does not claim model superiority, causal estimation or prospective forecasting validation. The UI displays the historical evaluation artifact, not a live trained-model prediction service.

## 07. Application modules and interface
Eight browser workspaces expose read-only analytics and explicit interpretation boundaries.

| Module | Primary behavior / service |
| --- | --- |
| Executive overview | Filtered utilization, payment KPIs, volume trend, top codes and regional context. |
| Price intelligence | Code selector, state/service benchmarks, quality overlay, separate posted-cash search. |
| Quality intelligence | Hospital-wide stars, ownership and safety, mortality and readmission indicators. |
| Market intelligence | State tiles, reported utilization and weighted reimbursement. |
| Financial analytics | Latest selected cost reports; revenue, expense and income aggregates. |
| Scenario simulator | User-controlled volume/share/reference/alternative/cost, calculated in browser. |
| Epic interoperability | R4 sandbox status and eligible code workflow; no production connection. |
| Snowflake observatory | Engine mode, table counts, data quality, provenance, holdout metrics and optional live query history. |

### API surface

/health; /api/catalog; /api/overview; /api/codes; /api/benchmark; /api/quality; /api/market; /api/finance; /api/cashcodes; /api/cash; /api/warehouse; /api/model; /api/epic. Filters: state (ALL or two-character state), year 2022–2024, kind inpatient or outpatient (2024 only), code and optional search. Tables generally use bounded response sizes; not every result is returned by the UI.

### Response semantics

Read-only JSON endpoints return data and elapsed milliseconds. Invalid filters return 400; unknown API routes return 404; storage/query exceptions return sanitized 503 responses. Static HTML/CSS/JS are served from allowlisted paths, with CSP and no inline script. The site includes CSV table export.

## 08. Snowflake-native engineering design
A separate authenticated migration path preserves the local demonstration and enables genuine native warehouse analytics when provisioned.

```mermaid
flowchart LR
 A[Normalized public data] --> B[BRONZE stage + committed batch ledger]
 B --> C[SILVER typed views] --> D[GOLD marts and robust UDF]
 B --> E[Stream and suspended audit task]
 D --> F[Optional Snowpark review signals]
```


| Warehouse object | Purpose |
| --- | --- |
| MEDEQUINOX_WH | X-Small, 60-second auto-suspend, initially suspended; 120-second warehouse statement timeout. |
| BRONZE | Internal NDJSON stage; raw VARIANT rows with dataset, batch ID, file and loaded-at metadata; commit ledger. |
| SILVER | Typed dataset views restricted to most recent committed batch per dataset. |
| GOLD | Service peers, robust-gap UDF, benchmark and market mart, optional Snowpark review-signal table. |
| Stream / task | Append-only arrivals stream; scheduled warehouse audit task initially suspended. |
| MEDEQUINOX_GUARD | 20-credit monthly warehouse resource monitor; notifications / suspension thresholds. Not an all-cost cap. |

The loader writes normalized rows as stage NDJSON, runs COPY with abort-on-error, validates per-dataset counts and inserts a committed-batch marker only after validation. Incomplete raw rows are not published. The latest committed batch is selected per dataset, so skipped empty datasets can leave earlier data active; validate completeness before relying on a refresh.

> **Native status:** The warehouse SQL, stored procedure, Snowpark script, optional native Streamlit view and private export are implemented, but not authenticated/executed on a live Snowflake account.

## 09. Security, deployment and operations
The public service is a free research demo, while live data-warehouse credentials and usage remain explicit and private.

| Control | Implementation / boundary |
| --- | --- |
| Data privacy | Public aggregate/provider-level datasets only; no patient identifiers or clinical notes. |
| Access separation | Public repo documents data/algorithms; private repo maintains executable server and warehouse source. |
| SQL safety | Parameterized query filters; fixed table list and supported route set. |
| Service readiness | Render build installs requirements, reconstructs snapshot, runs nine tests; /health confirms demo service table is queryable. |
| Warehouse least privilege | Dedicated loader role writes pipeline objects; reader role can select GOLD only. Key-pair authentication; no public credentials. |
| Cost containment | DuckDB demo needs no Snowflake account. Optional trial credits and warehouse monitor are finite; do not expose a billable warehouse anonymously. |
| Failure visibility | No fake history or query IDs in demo mode; explicit connection errors in native mode. |

### Operational risk and mitigation

Render free services can sleep and have shared usage limits. The local database is built with the deployment artifact, read-only during requests; no persistent user state is required. The free service is not an institutional production SLA. Concurrent heavy queries and large data refreshes warrant load testing before scaling.

Production readiness would require authentication/authorization, separate environments, structured logs, observability, alerting, resource governance, privacy review and stronger availability guarantees. Snowflake trial setup should be private and use an authorized dedicated account.

## 10. Validated results and demonstration
The reference snapshot was rebuilt and verified, and the hosted deployment was checked after Render reported it live.

| Validation item | Result |
| --- | --- |
| Python + JavaScript syntax | Passed |
| Automated API/data tests (local + Render build) | 9/9 each |
| Local HTTP smoke test | 17 routes returned HTTP 200 |
| Deployment health and live API checks | HTTP 200, matching table counts |
| Duplicate service keys | 0 |
| Nonpositive service payments | 0 |
| Unrated hospitals | 2,269; retained |
| Unmatched service-to-quality rows | 3,603; retained |

### Michigan example: DRG 470, 2024 inpatient

| Minimum | Median | Maximum |
|---:|---:|---:|
| $12,710.74 | $16,099.43 | $23,498.23 |


37 facility observations and 1,129 reported discharges. The median is the unweighted median of facility average payments. The range describes historical published average total payments, not an individual's bill or a clinical quality ranking.

> **Scenario illustration:** For 100 hypothetical eligible discharges, 20% shifted, a $2,000 assumed payment difference and $10,000 implementation expense: gross difference $40,000; net $30,000. These inputs are illustrative and not an observed savings result.

## 11. Limitations, roadmap and references
MedEquinox is intentionally evidence-bounded. Future work is defined as separate validation and engineering milestones, not current capabilities.

### Known limitations

Historical and suppressed CMS data do not represent the entire healthcare market. Three Michigan disclosure files do not cover national posted prices. Hospital ratings are current overall ratings, not procedure-specific outcomes. Unadjusted payment comparisons cannot establish causal value, and financial totals are not directly comparable across all fiscal periods. Historic model performance is not prospective performance; the model does not serve predictions to public users.

### Expansion roadmap

| Stage | Acceptance evidence |
| --- | --- |
| 1. Authenticate Snowflake trial | Verified key-pair session, correct account/role and dedicated warehouse. |
| 2. Validate warehouse pipeline | Compare loaded row counts, GOLD peer results, SQL checks and source checksums with local data; capture actual query IDs. |
| 3. Snowpark and native UI | Review scores and validate equivalent results in native Streamlit; monitor credits. |
| 4. Authorized Epic sandbox | Test metadata and explicitly permitted Procedure code context without patient data. |
| 5. Production evaluation | Load/security testing, access policies, lineage controls, independent analytics validation and governance. |

### Project and platform references

Public repository: https://github.com/sachetutekar/MedEquinox | Live demo: https://medequinox.onrender.com | Source manifest, architecture, methodology and holdout metrics: public repository documentation and data folders.

Snowflake trial: https://docs.snowflake.com/en/user-guide/admin-trial-account | Key-pair auth: https://docs.snowflake.com/en/user-guide/key-pair-auth | Python connector: https://docs.snowflake.com/en/developer-guide/python-connector/python-connector-connect | Account identifiers: https://docs.snowflake.com/en/user-guide/admin-account-identifier
