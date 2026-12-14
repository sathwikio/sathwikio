# Sathwik Golamari

**Data Engineer** building cloud lakehouses, reliable analytics pipelines, and evidence-grounded AI and geospatial systems.

4+ years of production experience across **Microsoft Azure**, **Microsoft Fabric**, **Databricks**, **Snowflake**, **PySpark**, **Delta Lake**, **SQL**, **dbt**, and **Apache Airflow** — extended into applied AI evaluation, agentic tool protocols (MCP / WebMCP), and geospatial foundation models.

Based in Toronto, Canada &nbsp;·&nbsp; [Writing](https://sathwikio.github.io/sathwikio/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/sathwik-golamari-data/) &nbsp;·&nbsp; [Email](mailto:sathwik.golamari8@gmail.com)

---

## Technical Capabilities

| Domain | Core Technologies & Patterns |
|---|---|
| **Data & Lakehouse Engineering** | Microsoft Azure, Microsoft Fabric (OneLake, Dataflows Gen2), Azure Databricks, Delta Lake, PySpark, Apache Spark, Snowflake, Azure Data Factory, Apache Airflow, DuckDB, GeoParquet, Terraform, Azure DevOps |
| **Analytics Engineering & Reliability** | SQL, T-SQL, dbt, Dimensional Modeling (SCD), Data Contracts, Quarantine Patterns, Offline SQL AST Verification (`sqlglot`), Unity Catalog, Power BI (DAX, RLS) |
| **Applied AI & Agentic Systems** | Uncertainty-Gated Routing, Deterministic vs. Probabilistic Decision Separation, Bounded AI Triage, Evaluation Harnesses, MCP & WebMCP (`document.modelContext`), PyTorch, LightGBM, TypeScript, Python |
| **Geospatial & Scientific Computing** | Sentinel-2 Earth Observation, IBM/ESA TerraMind, `rasterio`, `pyproj` (`EPSG:2154` / `WGS84`), MapLibre GL JS, Biophysical Crop Simulation (PCSE / WOFOST 7.2), NASA POWER |

<p align="left">
  <a href="https://azure.microsoft.com/"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/azure/azure-original.svg" width="32" height="32" alt="Microsoft Azure" title="Microsoft Azure" /></a>&nbsp;&nbsp;
  <a href="https://www.microsoft.com/microsoft-fabric"><img src="https://go-skill-icons.vercel.app/api/icons?i=fabric" width="32" height="32" alt="Microsoft Fabric" title="Microsoft Fabric" /></a>&nbsp;&nbsp;
  <a href="https://www.databricks.com/"><img src="https://cdn.simpleicons.org/databricks/FF3621" width="32" height="32" alt="Databricks" title="Databricks" /></a>&nbsp;&nbsp;
  <a href="https://www.snowflake.com/"><img src="https://cdn.simpleicons.org/snowflake/29B5E8" width="32" height="32" alt="Snowflake" title="Snowflake" /></a>&nbsp;&nbsp;
  <a href="https://spark.apache.org/"><img src="https://cdn.simpleicons.org/apachespark/E25A1C" width="32" height="32" alt="Apache Spark" title="Apache Spark" /></a>&nbsp;&nbsp;
  <a href="https://delta.io/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/delta-io/delta/master/docs/src/assets/delta-lake-logo-dark.svg" /><img src="https://raw.githubusercontent.com/delta-io/delta/master/docs/src/assets/delta-lake-logo-light.svg" height="32" alt="Delta Lake" title="Delta Lake" /></picture></a>&nbsp;&nbsp;
  <a href="https://www.getdbt.com/"><img src="https://raw.githubusercontent.com/dbt-labs/dbt-core/fa1ea14ddfb1d5ae319d5141844910dd53ab2834/etc/dbt-core.svg" height="32" alt="dbt" title="dbt" /></a>&nbsp;&nbsp;
  <a href="https://airflow.apache.org/"><img src="https://cdn.simpleicons.org/apacheairflow/017CEE" width="32" height="32" alt="Apache Airflow" title="Apache Airflow" /></a>&nbsp;&nbsp;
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

## Flagship Projects

### 1. [TerraDune](https://github.com/sathwikio/terradune) — Evidence-Grounded Agricultural Digital Twin
[Repository](https://github.com/sathwikio/terradune) &nbsp;·&nbsp; [Live Explorer](https://terradune.vercel.app) &nbsp;·&nbsp; `v1.0.0-agri-terramind`

<a href="https://terradune.vercel.app">
  <img src="https://raw.githubusercontent.com/sathwikio/terradune/main/docs/media/hero-banner.png" alt="TerraDune agricultural digital twin banner showing Sentinel-2 observations, uncertainty-gated crop classification, and WOFOST simulation" width="100%" />
</a>

- **Architecture:** End-to-end geospatial data and AI system combining Sentinel-2 PASTIS ingestion and spatial leakage gates (`EPSG:2154`), an uncertainty-gated LightGBM + fine-tuned IBM/ESA TerraMind 1.0 Small perception router with explicit abstention, DuckDB + GeoParquet spatiotemporal memory, a deterministic rule-based evidence reasoner, and PCSE/WOFOST 7.2 crop simulation coupled to daily NASA POWER weather.
- **Verified Results:** On a 100-patch stratified PASTIS benchmark, selective routing improved Test Fold 5 accuracy from `75.15%` to `82.96%` OA (`0.3531 → 0.4358` macro mIoU at `78.42%` coverage), rejected `100/100` unsupported spectral hypotheses with full citation traceability, and runs 69 Python + 4 TypeScript tests under GitHub Actions CI (`ruff`, `mypy`, `pytest`, `vitest`, `vite build`).
- **Stack:** Python, DuckDB, GeoParquet, PyTorch, TerraMind, LightGBM, `rasterio`, `pyproj`, PCSE/WOFOST, React 19, TypeScript, MapLibre GL JS.

---

### 2. [Grocery Intelligence Index (GII)](https://github.com/sathwikio/GII-Grocery-Intelligence-Index) — Canadian Food Inflation Lakehouse
[Repository](https://github.com/sathwikio/GII-Grocery-Intelligence-Index)

<a href="https://github.com/sathwikio/GII-Grocery-Intelligence-Index">
  <img src="https://raw.githubusercontent.com/sathwikio/GII-Grocery-Intelligence-Index/main/docs/images/dashboard_macro_trends.png" alt="Grocery Intelligence Index dashboard showing cumulative Canadian food price inflation and macroeconomic eras" width="100%" />
</a>

- **Architecture:** Production-style Bronze / Silver / Gold Medallion lakehouse packaged as a Python library and Databricks Asset Bundle (`databricks.yml`) with schema enforcement, Silver quarantine routing, consecutive-calendar-month (`months_between == 1`) inflation analytics, and a Streamlit analytical serving layer.
- **Verified Results:** Processes real Statistics Canada Table `18-10-0245-01` (`138,816` raw survey records → `28,842` Gold rows across 114 monthly periods, 13 geographies, and 23 staples); validated by 13 local Spark + Delta Lake tests across a 3-version Python CI matrix (`3.10–3.12`) with `ruff` lint/format checks.
- **Stack:** PySpark, Delta Lake, Databricks Asset Bundles, Python, Streamlit, Plotly, GitHub Actions.

---

### 3. [Insurance Data Reliability Control Room](https://github.com/sathwikio/insurance-data-reliability-control-room) — Lakehouse Observability & Bounded AI Triage
[Repository](https://github.com/sathwikio/insurance-data-reliability-control-room) &nbsp;·&nbsp; [Live Dashboard](https://insurance-data-reliability-control.vercel.app)

<a href="https://insurance-data-reliability-control.vercel.app">
  <img src="https://raw.githubusercontent.com/sathwikio/insurance-data-reliability-control-room/main/docs/screenshots/databricks-dashboard.png" alt="Insurance Data Reliability Control Room Databricks dashboard showing pipeline health, freshness delay, and investigation queue" width="100%" />
</a>

- **Architecture:** Separates deterministic PySpark + Delta Lake reliability metrics (freshness delay, failure rate, severity) from an isolated Node.js bounded AI triage layer (`typesafe-ai/jev`) that classifies runs into four constrained states (`HEALTHY`, `WATCH`, `INVESTIGATE`, `BLOCK`) with SHA-256 prompt/input provenance, paired with Databricks and Microsoft Fabric notebook mirrors and a Next.js control room UI.
- **Verified Results:** Evaluated on a 40-run synthetic benchmark (seed 42): `23/23` healthy runs classified `HEALTHY`, `9/9` degraded runs routed to `WATCH`/`INVESTIGATE`, `8/8` failed runs routed to `BLOCK`; backed by 56 `pytest` tests, Docker packaging, and GitHub Actions CI.
- **Stack:** PySpark, Delta Lake, Microsoft Fabric / Databricks, Python, Node.js, Next.js, TypeScript, Docker.

---

## Additional Selected Public Projects

| Project | Focus | Verified Engineering Highlights |
|---|---|---|
| [**RocketTurtle**](https://github.com/sathwikio/rocketturtle) ([Live](https://rocketturtle.vercel.app)) | AI & Agentic Engineering (WebMCP) | Next.js 14 / TypeScript repository intelligence app exposing 5 native **WebMCP** (`document.modelContext`) tools with byte-budget enforcement and path-traversal guards; 64+ automated checks and native Chrome 152 WebMCP discovery/execution verification. |
| [**Diraffe**](https://github.com/sathwikio/diraffe) | Data & Analytics Reliability | Offline Python 3.12 SQL static verification CLI (`sqlglot`, Typer) enforcing TOML engineering rules and generating tamper-evident SHA-256 verification and human-review receipts; 90 `pytest` tests across 6 test modules. |

## Selected Private R&D

- **Browser-Local Multimodal AI Runtime (Flatfish):** Built and benchmarked a local-first browser workspace running on-device OCR, ASR, and human-in-the-loop read-only tool calling across WebAssembly and an in-browser ARM64 Linux VM with a POSIX C bridge; achieved `7.47%` document CER on 5-page PDF OCR (`11.68 s` WASM vs. `149.26 s` in-browser VM).
- **Local-First Agentic Tutor Architecture (Frenched):** Built a full-stack TypeScript agentic system using Mastra (`10+` Zod-validated tools), dual SQLite/Drizzle + LibSQL persistence, SHA-256 verified curriculum artifacts, multilingual speech pipelines, GitHub Actions CI, and Playwright E2E tests (`87/101` executable eval cases passing).

---

## Open-Source Contributions

- **Submitted (Open PR — under review):** [`IBM/terramind#54`](https://github.com/IBM/terramind/pull/54) — *fix(notebook): apply `datamodule.aug` normalization and `model.eval()` in multitemporal crop inference cell*. Verified on Google Colab T4 across 250 chips, restoring standalone notebook evaluation parity with Lightning `trainer.test()` (`0.08735 → 0.15376` Macro mIoU; `0.22071 → 0.34079` Overall Pixel Accuracy).

---

## Certifications

- **[Microsoft Certified: Fabric Data Engineer Associate (DP-700)](https://learn.microsoft.com/en-us/credentials/certifications/fabric-data-engineer-associate/)** — *Exam DP-700: Implementing Data Engineering Solutions Using Microsoft Fabric*
- **[Nebius Agentic AI Builder Certification](https://academy.nebius.com/)** — *Nebius Academy (Nebius Agentic AI Builder)*
