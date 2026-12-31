# Methodology and limitations

## Data inventory
See the [snapshot manifest](../data/snapshot_manifest.json) for all original machine-readable URLs and digest fields. The three inpatient files represent original Medicare IPPS provider/service aggregates for 2022–2024; the outpatient dataset is 2024 C-APC provider/service. The cost report extract labeled 2024 includes reports with differing fiscal end dates, including 2025. Hospital quality records were obtained from CMS provider data current at retrieval.

Three Corewell Michigan source files (Watervliet, Reed City, Pennock) were downloaded from the provider's [official pricing page](https://corewellhealth.org/billing/price-estimates). The cash price records carry the source update date, code type and setting. The extraction keeps facility billing records, removes modifiers and drug units, excludes nonpositive and nonnumeric amounts, and aggregates minimum/maximum within a hospital, description, billing code/type and setting. Repeated payer rows may repeat a cash amount. "Both" is the source's setting label, not a separately identified outpatient quote. Confirm units and billing context. The application does not compare negotiated percentages or algorithmic prices, nor estimate individual out-of-pocket costs.

## Analytical definitions
Volume-weighted claims payment and charge use published volume as weights. Medicare payments are not posted cash charges. National sums are only for published records; suppressed or absent cells are not zeros.

Peer group is year, care setting, state and DRG/APC. The robust score is (payment − median) / interquartile range, undefined when the peer group has fewer than five providers or has zero IQR. Score magnitude is a review signal, not proof of overpricing or fraud. Inclusion of the focal provider and unadjusted case-mix factors limit interpretation.

Current hospital overall stars are joined on six-character CCN. Missing ratings and unmatched providers remain missing; no imputation is used. Quality may be measured across different reporting periods and settings. Facility-wide rating is not the outcome of the matched DRG/APC.

Hospital financial data: latest fiscal end date, then largest report record number per provider. Costs, net patient revenue and income are reported hospital-level totals, not service-level margin. Report durations and scope differ; state aggregates are indicative rather than audited statements.

## Model validation
The historical benchmark uses lagged provider-level payment when known, falling back to state/service and national/service medians. The gradient boosting model uses log-transformed prior-year provider/state/national payments and peer count plus a missing-provider indicator, with prior-year features only. Training target 2023, holdout target 2024. Rows without a preceding national code are excluded. This is temporal validation of payment benchmarks, not future forecasting validation or causal estimation. The simpler baseline achieved lower MAE; it remains preferred.

## Scenario boundaries
The simulator takes user-defined eligible annual volume, current and alternative reference amounts, eligible shifted share, and implementation cost. It computes arithmetic expected spend under those assumptions. It does not determine medical suitability, guarantee savings, automatically redirect care, or represent negotiated payer contract terms.

## Validation
Local tests pass for state and code isolation, positive cash values, reporting cohorts, explicit errors for invalid year/setting, warehouse data checks and unconnected Epic status. Browser/end-to-end deployment verification is reported separately when completed. Live Snowflake execution requires a trial account; Epic authenticated calls require registered sandbox access.

## Limitations
- Medicare public-use data is not all-payer or all-provider coverage.
- Data is a historical snapshot rather than a live EHR or real-time price feed.
- Only three Michigan machine-readable files are analyzed in this release; no national price-disclosure coverage is claimed.
- Posted standard charges and average reimbursements cannot establish out-of-pocket costs.
- Hospital-wide ratings and regional market statistics are not causal quality/value ratings.
- Geospatial view uses state tiles (not road routing or exact facility coordinates).
- No patient records, production Epic Clarity or Caboodle data, claim-denial predictions, or negotiated-plan savings validation.
