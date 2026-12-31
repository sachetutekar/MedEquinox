# Technical architecture

## Scope and system boundary

MedEquinox is a read-only analytics research application. It ingests public claims summaries and disclosures rather than electronic medical records. A production facility implementation would require a separate privacy, security, interoperability and operational validation process.

## Layers

| Layer | Implementation |
|---|---|
| Ingestion | Official HTTPS files and API pages; SHA-256 provenance, source URLs, row counts and retrieval/build time |
| Normalization | Typed numeric fields; preserve six-character CCN, service codes and source reporting windows; nulls retained |
| Demo engine | DuckDB file with hospitals, services, finance, cash_prices, provenance, peer groups and benchmark view |
| Native Snowflake | Dedicated database and X-Small auto-suspending warehouse, internal NDJSON stage, raw VARIANT, validated committed batches, typed SILVER and GOLD views, warehouse-based Stream/Task audit pattern |
| Warehouse modeling | SQL median/percentile state peers, robust-gap UDF, market mart, reusable Snowpark scoring |
| Application | Python read-only parameterized queries, explicit demo/live mode, browser JS/CSS data visualization, CSV exports and simulator |
| Interoperability | Epic FHIR R4 sandbox adapter; optional test token stored outside application; allowlisted CPT/HCPCS coding system; no patient data returned or persisted |

## Logical entities

```mermaid
erDiagram
 HOSPITALS ||--o{ SERVICES : CCN
 HOSPITALS ||--o| FINANCE : CCN
 SERVICES }o--|| SERVICE_PEERS : "year-kind-state-code"
 CASH_PRICES {
   string hospital
   string code
   string code_type
   string setting
   string updated
   float cash_min
   float cash_max
 }
 PROVENANCE {
   string dataset
   string url
   string sha256
   int bytes
 }
```

Hospital cash records retain hospital names and source URLs. They are separate from CCN-linked claims; no unsafe name join or direct CPT-to-DRG/APC mapping is made. Cost reports are facility-level and not procedure-level profitability.

## Native warehouse readiness

The private project includes provisioning scripts for dedicated roles and warehouse monitoring. In a connected trial, an authorized analyst runs bootstrap, stage load, row-count checks, batch publication, native SQL and Snowpark scoring; the reader role queries GOLD views only. The default audit task is suspended, not serverless. The trial's compute and storage budget must be monitored independently; a warehouse resource monitor is not a cap on all possible charges.

The native mode is deliberately opt-in and never silently substitutes DuckDB on authentication failure. The local build has not exercised Snowflake against a real account. Native data warehouse execution, query IDs, cost and performance numbers remain unverified until a trial account is connected.

## Safety and scalability

- No patient IDs, clinical notes or credentials in the public snapshot.
- Parameterized API filters, explicit setting/year validation, bounded result sizes.
- Separate historical claims and current rating windows.
- Cash prices restricted to positive, explicit facility dollars with code and setting; no guessed negotiated charges.
- Free demonstration mode uses an ephemeral reproducible file built from public sources; monthly platform limits can affect availability.
- User access and secure secrets would require additional authentication, logging and production controls before institutional deployment.
