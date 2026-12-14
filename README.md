# Sathwik Golamari

**Data Engineer** with 4+ years of production experience building cloud lakehouses, ETL/ELT pipelines, and analytics platforms on **Microsoft Azure**, **Microsoft Fabric**, **Databricks**, **Snowflake**, **PySpark**, **Delta Lake**, **SQL**, **dbt**, and **Apache Airflow** — extended into applied AI, agentic tooling, and geospatial engineering.

Toronto, Canada &nbsp;·&nbsp; [Portfolio](https://sathwik-pw.vercel.app/) &nbsp;·&nbsp; [Writing](https://sathwikio.github.io/sathwikio/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/sathwik-golamari-data/) &nbsp;·&nbsp; [Email](mailto:sathwik.golamari8@gmail.com)

## Certifications

- **[Microsoft Certified: Fabric Data Engineer Associate (DP-700)](https://learn.microsoft.com/en-us/credentials/certifications/fabric-data-engineer-associate/)** — *Implementing Data Engineering Solutions Using Microsoft Fabric*
- **[Nebius Agentic AI Builder Certification](https://academy.nebius.com/)** — *Nebius Academy (Nebius Agentic AI Builder)*

---

## Technical Capabilities

| Domain | Core Technologies |
|---|---|
| **Data & Lakehouse** | Azure, Microsoft Fabric (OneLake, Dataflows Gen2), Databricks, Delta Lake, PySpark, Snowflake, Azure Data Factory, Airflow, DuckDB, GeoParquet, Terraform |
| **Analytics & Reliability** | SQL, T-SQL, dbt, Dimensional Modeling (SCD), Data Contracts, Quarantine Patterns, Offline SQL Verification (`sqlglot`), Unity Catalog, Power BI |
| **Applied AI & Agents** | Uncertainty-Gated Routing, Bounded AI Triage, Evaluation Harnesses, MCP & WebMCP (`document.modelContext`), PyTorch, LightGBM, Python, TypeScript |
| **Geospatial & Simulation** | Sentinel-2, IBM/ESA TerraMind, `rasterio`, `pyproj`, MapLibre GL JS, PCSE / WOFOST 7.2, NASA POWER |

<p align="left">
  <a href="https://azure.microsoft.com/"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/azure/azure-original.svg" width="32" height="32" alt="Microsoft Azure" title="Microsoft Azure" /></a>&nbsp;&nbsp;
  <a href="https://www.microsoft.com/microsoft-fabric"><img src="https://go-skill-icons.vercel.app/api/icons?i=fabric" width="32" height="32" alt="Microsoft Fabric" title="Microsoft Fabric" /></a>&nbsp;&nbsp;
  <a href="https://www.databricks.com/"><img src="https://cdn.simpleicons.org/databricks/FF3621" width="32" height="32" alt="Databricks" title="Databricks" /></a>&nbsp;&nbsp;
  <a href="https://www.snowflake.com/"><img src="https://cdn.simpleicons.org/snowflake/29B5E8" width="32" height="32" alt="Snowflake" title="Snowflake" /></a>&nbsp;&nbsp;
  <a href="https://spark.apache.org/"><img src="https://cdn.simpleicons.org/apachespark/E25A1C" width="32" height="32" alt="Apache Spark" title="Apache Spark" /></a>&nbsp;&nbsp;
  <a href="https://delta.io/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/delta-io/delta/master/docs/src/assets/delta-lake-logo-dark.svg" /><img src="https://raw.githubusercontent.com/delta-io/delta/master/docs/src/assets/delta-lake-logo-light.svg" height="32" alt="Delta Lake" title="Delta Lake" /></picture></a>&nbsp;&nbsp;
  <a href="https://www.getdbt.com/"><img src="https://api.iconify.design/logos/dbt-icon.svg" width="32" height="32" alt="dbt" title="dbt" /></a>&nbsp;&nbsp;
  <a href="https://airflow.apache.org/"><img src="https://go-skill-icons.vercel.app/api/icons?i=airflow" width="32" height="32" alt="Apache Airflow" title="Apache Airflow" /></a>&nbsp;&nbsp;
  <a href="https://duckdb.org/"><img src="https://cdn.simpleicons.org/duckdb/EAB308" width="32" height="32" alt="DuckDB" title="DuckDB" /></a>&nbsp;&nbsp;
  <a href="https://www.python.org/"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" width="32" height="32" alt="Python" title="Python" /></a>&nbsp;&nbsp;
  <a href="https://www.typescriptlang.org/"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" width="32" height="32" alt="TypeScript" title="TypeScript" /></a>&nbsp;&nbsp;
  <a href="https://pytorch.org/"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pytorch/pytorch-original.svg" width="32" height="32" alt="PyTorch" title="PyTorch" /></a>&nbsp;&nbsp;
  <a href="https://maplibre.org/"><img src="https://cdn.simpleicons.org/maplibre/396CB2" width="32" height="32" alt="MapLibre" title="MapLibre" /></a>&nbsp;&nbsp;
  <a href="https://powerbi.microsoft.com/"><img src="https://raw.githubusercontent.com/microsoft/PowerBI-Icons/main/SVG/Power-BI.svg" width="32" height="32" alt="Power BI" title="Power BI" /></a>&nbsp;&nbsp;
  <a href="https://www.docker.com/"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" width="32" height="32" alt="Docker" title="Docker" /></a>&nbsp;&nbsp;
  <a href="https://www.terraform.io/"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/terraform/terraform-original.svg" width="32" height="32" alt="Terraform" title="Terraform" /></a>
</p>

---

## Flagship Work

### 1. [Grocery Intelligence Index (GII)](https://github.com/sathwikio/GII-Grocery-Intelligence-Index) — Canadian Food Inflation Lakehouse
*Portfolio Project · Data & Analytics Engineering* &nbsp;·&nbsp; [Repository](https://github.com/sathwikio/GII-Grocery-Intelligence-Index)

<a href="https://github.com/sathwikio/GII-Grocery-Intelligence-Index">
  <img src="https://raw.githubusercontent.com/sathwikio/GII-Grocery-Intelligence-Index/main/docs/images/dashboard_macro_trends.png" alt="Grocery Intelligence Index dashboard displaying Canadian cumulative food price inflation and historical eras" width="100%" />
</a>

- **What it does:** Medallion lakehouse (Bronze/Silver/Gold) packaged as a Databricks Asset Bundle to track Canadian grocery inflation from real Statistics Canada data (`18-10-0245-01`), with Silver quarantine routing and a Streamlit analytical UI.
- **Verified:** `138,816` raw records → `28,842` Gold rows across 114 months, 13 regions, and 23 staples; 13 local Spark/Delta tests across Python `3.10–3.12` CI.
- **Stack:** PySpark, Delta Lake, Databricks Asset Bundles, Python, Streamlit, GitHub Actions.

---

### 2. [Insurance Data Reliability Control Room](https://github.com/sathwikio/insurance-data-reliability-control-room) — Lakehouse Observability & Bounded AI Triage
*Portfolio Project · Data & AI Engineering* &nbsp;·&nbsp; [Repository](https://github.com/sathwikio/insurance-data-reliability-control-room) &nbsp;·&nbsp; [Live Dashboard](https://insurance-data-reliability-control.vercel.app)

<a href="https://insurance-data-reliability-control.vercel.app">
  <img src="https://raw.githubusercontent.com/sathwikio/insurance-data-reliability-control-room/main/docs/screenshots/databricks-dashboard.png" alt="Insurance Data Reliability Control Room Databricks dashboard showing pipeline health, freshness delay, and investigation queue" width="100%" />
</a>

- **What it does:** Pipeline reliability system separating deterministic PySpark/Delta health metrics from bounded AI triage (`HEALTHY`, `WATCH`, `INVESTIGATE`, `BLOCK`), with Databricks and Microsoft Fabric notebook mirrors and a Next.js control room.
- **Verified:** `40/40` synthetic runs (seed 42) routed accurately (`23` healthy, `9` degraded, `8` failed) with SHA-256 prompt/input provenance; 56 `pytest` tests, Docker, and CI.
- **Stack:** PySpark, Delta Lake, Databricks / Fabric, Python, Node.js, Next.js, TypeScript, Docker.

---

### 3. [TerraDune](https://github.com/sathwikio/terradune) — Evidence-Grounded Agricultural Digital Twin
*Experimental Research Prototype · Geospatial Data & AI* &nbsp;·&nbsp; [Repository](https://github.com/sathwikio/terradune) &nbsp;·&nbsp; [Live Explorer](https://terradune.vercel.app) &nbsp;·&nbsp; `v1.0.0-agri-terramind`

<a href="https://terradune.vercel.app">
  <img src="https://raw.githubusercontent.com/sathwikio/terradune/main/docs/media/hero-banner.png" alt="TerraDune agricultural digital twin banner showing Sentinel-2 observations, crop classification, and WOFOST simulation" width="100%" />
</a>

- **What it does:** Geospatial AI prototype combining Sentinel-2 imagery, an uncertainty-gated LightGBM + TerraMind crop classifier, DuckDB/GeoParquet memory, deterministic reasoning, and WOFOST crop simulation on NASA POWER weather.
- **Verified:** On a 100-patch PASTIS benchmark, selective abstention raised Test Fold 5 accuracy from `75.15%` to `82.96%` OA (`0.3531 → 0.4358` mIoU at `78.42%` coverage) and rejected `100/100` unsupported claims; 73 tests under CI.
- **Stack:** Python, DuckDB, GeoParquet, PyTorch, TerraMind, LightGBM, `rasterio`, WOFOST, React, TypeScript, MapLibre.

---

## Additional Portfolio & Research Work

### Public Portfolio Projects

| Project | Role Fit | Verified Highlights |
|---|---|---|
| [**RocketTurtle**](https://github.com/sathwikio/rocketturtle) ([Live](https://rocketturtle.vercel.app)) | Agentic AI (WebMCP) | Next.js/TypeScript app exposing 5 native **WebMCP** (`document.modelContext`) repo-context tools; 64+ checks and verified in Chrome 152. |
| [**Diraffe**](https://github.com/sathwikio/diraffe) | Data & Analytics Reliability | Offline Python 3.12 SQL safety CLI (`sqlglot`) generating tamper-evident SHA-256 verification and review receipts; 90 `pytest` tests. |

### Private Experimental R&D *(private repositories; architectural summaries only)*

- **Flatfish:** Browser-local runtime benchmarking on-device OCR, speech, and human-approved tool calling across WebAssembly vs. an in-browser Linux VM (`7.47%` 5-page OCR CER; `11.68 s` WASM vs. `149.26 s` VM).
- **Frenched:** Local-first TypeScript agentic tutor with Mastra tools, dual SQLite persistence, SHA-256 verified curriculum, CI, and Playwright E2E (`87/101` eval cases passing).

---

## Submitted Open-Source Contributions

- **Submitted (Open PR — under review):** [`IBM/terramind#54`](https://github.com/IBM/terramind/pull/54) — fixed missing `datamodule.aug` normalization and `model.eval()` in the multitemporal crop inference notebook; verified on Colab T4 across 250 chips (`0.08735 → 0.15376` Macro mIoU; `0.22071 → 0.34079` Pixel Accuracy).
