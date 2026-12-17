# Delta Harvest Distributors: Automated Sales, Inventory & Supplier Reporting

An automated data pipeline and Power BI dashboard that replaces Delta Harvest's manual Monday reporting process. Data from the three regional warehouses and the procurement workbook is collected, cleaned, validated, and loaded every night, so management sees fresh sales performance, stock levels, and stockout risk each morning.

> **Status:** Planning / design. This README is based on the project brief. Sections marked **(Proposed)** are recommended design choices that should be confirmed with the client. Items in [Assumptions & Open Questions](#assumptions--open-questions) need answers before build.

---

## Table of Contents

1. [Background](#background)
2. [The Problem](#the-problem)
3. [Goals & Success Criteria](#goals--success-criteria)
4. [Scope](#scope)
5. [Solution Overview (Proposed)](#solution-overview-proposed)
6. [Data Sources](#data-sources)
7. [Data Cleaning & Standardization Rules](#data-cleaning--standardization-rules)
8. [Data Model (Proposed)](#data-model-proposed)
9. [Pipeline Stages (Proposed)](#pipeline-stages-proposed)
10. [Dashboard Design (Proposed)](#dashboard-design-proposed)
11. [Key Metrics & Definitions](#key-metrics--definitions)
12. [Data Quality Checks](#data-quality-checks)
13. [Scheduling & Refresh](#scheduling--refresh)
14. [Repository Structure (Planned)](#repository-structure-planned)
15. [Getting Started](#getting-started)
16. [Configuration](#configuration)
17. [Testing](#testing)
18. [Monitoring & Error Handling](#monitoring--error-handling)
19. [Security & Access](#security--access)
20. [Roadmap](#roadmap)
21. [Assumptions & Open Questions](#assumptions--open-questions)
22. [Glossary](#glossary)

---

## Background

**Delta Harvest Distributors Ltd** is a fast-moving consumer goods (FMCG) distributor based in Asaba, Delta State, Nigeria. It supplies supermarkets, mini-marts, and open-market retailers across **Delta, Edo, and Anambra** states, distributing packaged foods, beverages, and household items.

| Item | Detail |
|---|---|
| Headquarters | Asaba, Delta State |
| Regional warehouses | 3 |
| Retail outlets served | ~150 |
| Product categories | Packaged foods, beverages, household items |
| Coverage | Delta, Edo, Anambra |

## The Problem

Operations currently tracks sales, inventory, and supplier performance through disconnected Excel exports:

- Each of the **3 warehouses** exports a daily sales/inventory **CSV** from its POS system.
- **Supplier delivery records** are logged separately in an Excel workbook by the procurement officer.
- Every **Monday**, an analyst manually collects all files, copy-pastes them into one master workbook, cleans inconsistent product names and formats, and rebuilds a Power BI report. This takes **1–2 full days**.
- The report reaches management on **Wednesday**, so the data is already **3–4 days stale**.
- Manual handling has caused real errors:
  - Duplicated entries
  - Mismatched SKU codes across warehouses
  - Inconsistent regional labels (e.g., `"Asaba"` vs `"asaba "` vs `"ASB"`)

## Goals & Success Criteria

Management asked for three things: cut the reporting cycle from days to minutes, eliminate manual errors, and get a dashboard that refreshes automatically each morning.

| Goal | Target | How we'll verify |
|---|---|---|
| Cut reporting cycle | From 1–2 days of analyst work to minutes, with no manual steps | Time from file arrival to refreshed report; analyst hours per week |
| Reduce data staleness | From 3–4 days old to available each morning (previous day's data) | "Data as of" timestamp on the dashboard |
| Eliminate manual errors | No duplicates, no unmapped SKUs, no inconsistent region labels in reporting tables | Automated data quality checks pass; reconciliation against source totals |
| Automatic refresh | Dashboard refreshes every morning with no human intervention | Scheduled refresh history; alerting on failures |
| Decision-ready insight | Sales performance, stock levels, and stockout risk by warehouse and product | Stakeholder sign-off on dashboard pages |

## Scope

### In scope

- Automated ingestion of daily warehouse sales/inventory CSVs (3 warehouses)
- Automated ingestion of the supplier delivery workbook
- Cleaning and standardization of product names, SKU codes, and region/warehouse labels
- Deduplication and validation of incoming records
- A central, queryable reporting dataset
- A Power BI dashboard with scheduled morning refresh covering:
  - Sales performance
  - Stock levels
  - Stockout risk, by warehouse and product
- Failure alerting and basic run logging
- Documentation and handover

### Out of scope (for the initial release)

- Replacing the warehouse POS systems
- Changing how procurement records deliveries (beyond agreeing on a consistent file format)
- Demand forecasting and automated reorder placement (see [Roadmap](#roadmap))
- Retail outlet-level credit or collections analysis

## Solution Overview (Proposed)

Move from "people copy files into a workbook" to a scheduled pipeline: files land in a known location, a script cleans and validates them, loads a central database, and Power BI reads from that database on a morning schedule.

```mermaid
flowchart LR
    subgraph Sources
        W1[Warehouse 1<br/>POS CSV export]
        W2[Warehouse 2<br/>POS CSV export]
        W3[Warehouse 3<br/>POS CSV export]
        P[Procurement<br/>supplier deliveries .xlsx]
    end

    W1 --> L[Landing folder]
    W2 --> L
    W3 --> L
    P --> L

    L --> I[Ingest]
    I --> C[Clean & standardize]
    C --> V[Validate & dedupe]
    V --> D[(Reporting database<br/>staging + star schema)]
    V -. rejected rows .-> Q[Quarantine + data quality report]
    D --> PBI[Power BI dataset<br/>scheduled morning refresh]
    PBI --> M[Management dashboard]
    I -. run status .-> A[Alerts / logs]
```

**Proposed technology (to be confirmed):**

| Layer | Proposed choice | Notes |
|---|---|---|
| Pipeline language | Python 3.11+ with `pandas` | Simple to maintain; easy file handling and cleaning |
| Storage | A relational database (e.g., PostgreSQL or Azure SQL) | Gives Power BI a single, stable source |
| Scheduling | Cron / Windows Task Scheduler, or a hosted scheduler | Runs before the Power BI refresh |
| Reporting | Power BI Desktop + Power BI Service | Scheduled refresh through an on-premises data gateway if the database is not in the cloud |
| Alerts | Email (or Teams/WhatsApp webhook) | On pipeline failure or failed data quality checks |

## Data Sources

| Source | Format | Frequency | Owner | Key contents |
|---|---|---|---|---|
| Warehouse 1 POS export | CSV | Daily | Warehouse 1 | Sales transactions, stock on hand |
| Warehouse 2 POS export | CSV | Daily | Warehouse 2 | Sales transactions, stock on hand |
| Warehouse 3 POS export | CSV | Daily | Warehouse 3 | Sales transactions, stock on hand |
| Supplier delivery log | Excel workbook | Updated by procurement officer | Procurement | Supplier, product, ordered vs. delivered quantity, dates |

> Exact column names, file naming conventions, and delivery times are to be documented once sample files are reviewed. See [Open Questions](#assumptions--open-questions).

**Expected landing layout (Proposed):**

```
data/landing/
├── warehouse_<code>/
│   └── sales_inventory_YYYYMMDD.csv
└── procurement/
    └── supplier_deliveries.xlsx
```

## Data Cleaning & Standardization Rules

These rules target the errors described in the brief. Every rule is applied in code, logged, and testable.

| Issue | Rule |
|---|---|
| Inconsistent region/warehouse labels (`Asaba`, `asaba `, `ASB`) | Trim whitespace, normalize case, then map all variants to one canonical name through a maintained **mapping table** (`config/region_mapping.csv`) |
| Mismatched SKU codes across warehouses | Maintain a **master product table** with one canonical SKU per product and a lookup from each warehouse's local code/name to the master SKU |
| Inconsistent product names | Standardize casing, whitespace, and punctuation; match to the master product table; unmatched names go to quarantine for review |
| Duplicated entries | Define a natural key (e.g., warehouse + date + transaction ID + SKU) and drop exact duplicates; flag near-duplicates for review |
| Mixed date/number formats | Parse to ISO dates and numeric types; reject values that cannot be parsed |
| Missing or negative quantities | Flag as data quality exceptions rather than silently correcting |

**Principle:** nothing is silently dropped. Rows that fail a rule are written to a quarantine table with the reason, and the morning data quality summary reports their count.

## Data Model (Proposed)

A star schema keeps Power BI fast and the logic simple.

**Dimensions**

| Table | Description |
|---|---|
| `dim_date` | Calendar attributes (day, week, month, quarter, weekday) |
| `dim_product` | Canonical SKU, product name, category, unit size, supplier |
| `dim_warehouse` | Warehouse code, name, state/region |
| `dim_supplier` | Supplier ID, name |
| `dim_outlet` *(optional)* | Retail outlet, type (supermarket, mini-mart, open-market), state |

**Facts**

| Table | Grain | Key measures |
|---|---|---|
| `fact_sales` | One row per warehouse, product, outlet (if available), and day | Quantity sold, sales value |
| `fact_inventory_snapshot` | One row per warehouse, product, and day | Closing stock on hand |
| `fact_supplier_delivery` | One row per supplier delivery line | Quantity ordered, quantity delivered, promised date, actual date |

**Supporting tables:** `stg_*` (raw staging), `quarantine_*` (rejected rows), `etl_run_log` (run history).

## Pipeline Stages (Proposed)

1. **Detect & ingest:** pick up new files from the landing folder; skip files already processed (tracked by file name + checksum).
2. **Stage:** load raw data unchanged into staging tables for traceability.
3. **Clean & standardize:** apply the [cleaning rules](#data-cleaning--standardization-rules).
4. **Validate:** run [data quality checks](#data-quality-checks); route failures to quarantine.
5. **Deduplicate:** enforce natural keys.
6. **Load:** upsert into dimension and fact tables (idempotent, so re-running a day never double-counts).
7. **Compute derived metrics:** days of cover, stockout risk flags, supplier on-time rates.
8. **Publish:** write the run summary, trigger or allow the scheduled Power BI refresh, and send alerts if anything failed.
9. **Archive:** move processed files to `data/archive/` with a date stamp.

## Dashboard Design (Proposed)

The Power BI report refreshes automatically every morning and shows a clear **"Data as of"** timestamp. All pages share slicers for **date range, warehouse, state, product category, and product**.

| Page | Purpose | Example visuals |
|---|---|---|
| **1. Executive Summary** | One-screen health check | KPI cards (sales, units, stockout-risk SKUs, supplier on-time %), trend line, warehouse comparison |
| **2. Sales Performance** | Understand what is selling and where | Sales trend vs. prior period, top/bottom products, sales by warehouse and state, category mix |
| **3. Stock Levels** | See what is on hand | Stock by warehouse and product, days of cover, overstock list |
| **4. Stockout Risk** | Act before shelves run empty | Ranked list of products at risk by warehouse, days-of-cover heatmap, risk status (Critical / Warning / Healthy) |
| **5. Supplier Performance** | Hold suppliers accountable | On-time delivery %, fill rate, average delay by supplier |
| **6. Data Quality** | Build trust in the numbers | Rows loaded vs. quarantined, last successful run, open exceptions |

## Key Metrics & Definitions

Definitions below are **proposed** and should be agreed with management so everyone reads the numbers the same way.

| Metric | Definition |
|---|---|
| **Sales value** | Sum of quantity × selling price for the selected period |
| **Units sold** | Sum of quantity sold |
| **Stock on hand** | Closing quantity per warehouse and product for the day |
| **Average daily sales (ADS)** | Units sold over the trailing *N* days ÷ *N* (default *N* = 14, configurable) |
| **Days of cover** | Stock on hand ÷ ADS |
| **Stockout risk status** | **Critical** if days of cover < `critical_days` (default 3); **Warning** if < `warning_days` (default 7); otherwise **Healthy**. Thresholds are configurable per category |
| **Stockout** | Stock on hand = 0 for a product that had sales in the trailing window |
| **Supplier on-time rate** | Deliveries received on or before the promised date ÷ total deliveries |
| **Supplier fill rate** | Quantity delivered ÷ quantity ordered |

## Data Quality Checks

Run on every load; results appear on the Data Quality page.

- **Completeness:** all 3 warehouse files received for the business date; expected columns present
- **Uniqueness:** no duplicate natural keys in fact tables
- **Validity:** quantities are numeric and non-negative; dates parse and are not in the future
- **Referential integrity:** every SKU, warehouse, and supplier in a fact row exists in its dimension
- **Reconciliation:** loaded row counts and totals match the source file totals
- **Freshness:** latest data date is yesterday (or the last trading day)
- **Anomaly flag:** daily sales or stock change beyond a configurable threshold versus recent averages

Failures at the **file** level (missing or unreadable file) alert the team. Failures at the **row** level quarantine only the affected rows, so a few bad records never block the whole report.

## Scheduling & Refresh

| Step | Proposed time (WAT) | Notes |
|---|---|---|
| Warehouses export previous day's CSV | By end of day / early morning | Needs agreement with each warehouse (ideally an automatic drop to a shared folder) |
| Pipeline run | ~05:00 | Ingest, clean, validate, load |
| Power BI scheduled refresh | ~06:00 | After the pipeline's success flag |
| Dashboard available to management | Before start of business | |

If the pipeline fails, the dashboard keeps showing the last good data with a visible warning, and the team is alerted.

## Repository Structure (Planned)

```
delta-harvest-reporting/
├── README.md
├── config/
│   ├── settings.yaml            # paths, thresholds, schedule, DB settings (no secrets)
│   ├── region_mapping.csv       # "Asaba", "asaba ", "ASB" -> "Asaba"
│   └── sku_mapping.csv          # warehouse local code/name -> master SKU
├── data/
│   ├── landing/                 # incoming files (git-ignored)
│   ├── archive/                 # processed files (git-ignored)
│   └── quarantine/              # rejected rows for review (git-ignored)
├── src/
│   ├── ingest/                  # file detection and reading
│   ├── transform/               # cleaning and standardization
│   ├── validate/                # data quality checks
│   ├── load/                    # database upserts
│   ├── metrics/                 # days of cover, stockout risk, supplier KPIs
│   └── main.py                  # pipeline entry point
├── sql/
│   ├── schema.sql               # tables and indexes
│   └── views.sql                # reporting views for Power BI
├── powerbi/
│   └── DeltaHarvest.pbix        # dashboard (or a .pbip project)
├── tests/
│   ├── fixtures/                # small sample files, including deliberately messy ones
│   └── test_*.py
├── docs/
│   ├── data_dictionary.md
│   ├── runbook.md
│   └── user_guide.md
├── .env.example
├── requirements.txt
└── .gitignore
```

## Getting Started

> These steps describe the intended workflow and will be finalized as the code is built.

### Prerequisites

- Python 3.11+
- Access to the reporting database (PostgreSQL or Azure SQL, per final decision)
- Power BI Desktop (to edit the report) and a Power BI Service workspace (to publish and schedule refresh)
- An on-premises data gateway, if the database is not cloud-hosted

### Setup

```bash
# 1. Clone the repository
git clone <repo-url> delta-harvest-reporting
cd delta-harvest-reporting

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment
cp .env.example .env             # then fill in database credentials
# Review config/settings.yaml, region_mapping.csv, and sku_mapping.csv

# 5. Create the database schema
psql -f sql/schema.sql           # or the equivalent for your database
```

### Run the pipeline manually

```bash
python -m src.main --date 2026-01-15      # process a specific business date
python -m src.main                         # process yesterday (default)
python -m src.main --dry-run               # validate only; load nothing
```

### Publish the dashboard

1. Open `powerbi/DeltaHarvest.pbix` in Power BI Desktop.
2. Point the data source at the reporting database.
3. Publish to the Power BI Service workspace.
4. Configure the data gateway (if needed) and set the scheduled refresh to run after the pipeline.

## Configuration

Settings live in `config/settings.yaml`; secrets live in `.env` and are never committed.

```yaml
paths:
  landing: data/landing
  archive: data/archive
  quarantine: data/quarantine

warehouses:
  - code: WH1        # replace with real warehouse codes/names
  - code: WH2
  - code: WH3

stockout_risk:
  trailing_days: 14
  critical_days: 3
  warning_days: 7

validation:
  max_daily_sales_change_pct: 300    # anomaly threshold
  fail_on_missing_warehouse_file: true

alerts:
  email_to: ["operations@example.com"]
```

## Testing

- **Unit tests:** each cleaning rule (region mapping, SKU matching, whitespace/case handling, deduplication)
- **Fixture tests:** run the full pipeline on small sample files that deliberately include the known error types (`"Asaba"` / `"asaba "` / `"ASB"`, duplicate rows, mismatched SKUs)
- **Idempotency test:** running the same day twice produces identical results
- **Reconciliation test:** loaded totals equal source file totals
- **Parallel run (UAT):** run the pipeline alongside the manual Monday process for 2–4 weeks and compare outputs before retiring the manual process

```bash
pytest -q
```

## Monitoring & Error Handling

- Every run writes to `etl_run_log` (start/end time, files processed, rows loaded, rows quarantined, status).
- Alerts are sent on: missing warehouse file, failed run, failed reconciliation, or an unusually high quarantine rate.
- Retries handle transient failures (e.g., a locked file or brief network drop).
- The dashboard's **Data Quality** page and "Data as of" label make freshness visible to non-technical users.
- A short **runbook** (`docs/runbook.md`) will cover how to re-run a day, add a new SKU mapping, and onboard a new warehouse.

## Security & Access

- Store credentials in environment variables or a secrets manager, never in the repository.
- Give the pipeline a database account with only the permissions it needs; give Power BI a read-only account.
- Control dashboard access through Power BI workspace roles; consider **row-level security** if warehouse managers should see only their own warehouse.
- Sales and supplier data is commercially sensitive: restrict file shares and backups accordingly.

## Roadmap

| Phase | Deliverable |
|---|---|
| **1. Discovery** | Review sample files from all 3 warehouses and procurement; agree on metric definitions and thresholds; build the master SKU and region mapping |
| **2. Foundation** | Database schema, ingestion, cleaning and validation, automated tests |
| **3. Dashboard** | Power BI model and report pages; stakeholder review |
| **4. Automation** | Scheduling, alerting, gateway and refresh setup |
| **5. Parallel run & handover** | Run alongside the manual process, reconcile, train users, finalize runbook |
| **Future ideas** | Demand forecasting, suggested reorder quantities, outlet-level analysis, direct POS integration to replace CSV exports, mobile-friendly executive view |

## Assumptions & Open Questions

**Assumptions made in this README**

- Warehouse CSVs and the supplier workbook can be delivered automatically (or semi-automatically) to a shared location each day.
- Daily reporting on the previous day's data satisfies "refreshes automatically each morning."
- A relational database can be hosted or provided for the reporting layer.

**To confirm with Delta Harvest**

1. What are the **names/codes of the 3 warehouses**, and where is each located?
2. Can the POS systems **export automatically** to a shared folder or SFTP, or does someone trigger the export?
3. What are the **exact columns and file naming patterns** of the CSV exports and the supplier workbook? Can we get a few sample files, including messy ones?
4. Is there an **existing master product list**, or must one be built from the warehouse data?
5. Do the sales data include **outlet IDs and selling prices**, or only quantities?
6. What **stockout thresholds** (days of cover) does management consider critical and warning, and do they differ by category?
7. Who needs to **see which data** (e.g., should warehouse managers see only their own warehouse)?
8. Where should the database and pipeline **run** (on-premises server, cloud, or both), and is a Power BI Pro/Premium license in place?
9. Who is the **owner** of the pipeline after handover, and who receives failure alerts?

## Glossary

| Term | Meaning |
|---|---|
| **FMCG** | Fast-moving consumer goods: everyday packaged products that sell quickly |
| **SKU** | Stock keeping unit: the unique code for a product variant |
| **POS** | Point of sale: the system that records sales |
| **ETL** | Extract, transform, load: the process of moving and cleaning data |
| **Stockout** | A product is unavailable because stock has run out |
| **Days of cover** | How many days current stock will last at the recent sales rate |
| **Star schema** | A reporting data model of fact tables surrounded by dimension tables |
| **Data gateway** | A Power BI component that lets the cloud service refresh data from on-premises sources |
| **Quarantine** | A holding area for rows that failed validation, kept for review instead of being deleted |
