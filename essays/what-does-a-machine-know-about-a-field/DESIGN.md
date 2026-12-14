# DESIGN.md — *What does a machine know about a field?*

## 1. Editorial Direction & Continuity with Flatfish

This essay is the second entry on `sathwikio.github.io/sathwikio/`, designed as a direct continuation of *Browser tabs as an AI runtime* (`essays/browser-tabs-as-an-ai-runtime/index.html`).

- **Voice:** First-person, plainspoken, concrete. Short paragraphs (1–3 sentences). Explains what was built, why each architectural boundary exists, what was tested, and what failed or surprised — without hype, academic pomposity, or AI-generated phrasing.
- **Visual Grammar (inherited verbatim from Flatfish):**
  - Reading column: `max-width: 760px`, centered, generous margins (`padding: 35px 25px 90px` desktop; `22px 18px 60px` mobile).
  - Typography: `Georgia, 'Times New Roman', serif` at `19px / 1.72` for prose; `ui-monospace, SFMono-Regular, Consolas, monospace` at `12px / 1.5` for metadata, navigation, figure controls, SVG labels, readouts, and numbered captions (`01 / ...` through `08 / ...`).
  - Themes: Paper light (`#f7f5ed` / `#252820` / `#70695f` / `#d8d3c7` / `#a46136`) and Charcoal dark (`#30302e` / `#f7f5ed` / `#c1bbb0` / `#53514c` / `#c48b60`), persisted via `localStorage['sathwik-theme']` (default `dark`), with the identical `sathwik.` / `TerraDune ↗` / `☀/☾` top navigation bar.
  - Figures: Top and bottom `1px solid var(--line)` hairlines, `.controls` button row with `aria-pressed`, keyboard-focusable interactive elements, live `.readout` (`aria-live="polite"`), and `figcaption`.

## 2. Narrative Arc

1. **Opening:** What a satellite actually sees (10-meter Sentinel-2 reflectance numbers, not crop labels) and why I built TerraDune around Alsace patch `40393` and 100 stratified PASTIS patches.
2. **Observation before prediction (Fig 01):** Sentinel-2 bands, spectral indices (NDVI, NDMI, NDRE1, EVI, etc.), and quality-aware cloud screening (`19.74% → 0.36%` mean invalid fraction, replacing `282/600` frames at a `16.33`-day average shift).
3. **Tabular trees vs. a geospatial foundation model (Fig 02):** Comparing LightGBM (`exp004`) against fine-tuned IBM/ESA TerraMind 1.0 Small (`exp005`) and the frozen uncertainty-gated router (`exp006`) across pooled Test Fold 5, per-patch bootstrap mIoU, boundary F1, and 4-fold LORO regional generalization. Highlights the unexpected trade-off: LightGBM wins pooled pixels (`73.21%` vs `70.84%` OA), while TerraMind wins per-patch mean mIoU (`0.2701` vs `0.2430`) and has smoother boundaries (`0.75×` vs `1.71×` density).
4. **Agreement, uncertainty and knowing when to stop (Fig 03):** When both models agree (`73.69%` of valid pixels), accuracy is `84.48%`; when they disagree (`26.31%`), accuracy drops to `49.00%`. Allowing abstention (`21.58%` pixels marked sentinel `255`) raises accepted accuracy to `82.96%` OA (`0.4358` macro mIoU).
5. **Four kinds of information & DuckDB memory (Fig 04):** Strict separation of `Observed`, `Derived`, `AI-Estimated`, and `Simulated` layers in DuckDB + GeoParquet with artifact hashes and schema lineage.
6. **Physical crop simulation (Fig 05):** Coupling PCSE/WOFOST 7.2 with 365 days of NASA POWER daily weather (`0.5° × 0.625°` MERRA-2 + `1.0°` CERES) on `patch_40393` across 4 deterministic scenarios (`potential_baseline`, `water_limited_reference`, `sowing_date_sensitivity_late`, `soil_sensitivity_sandy_loam`), showing real daily trajectories (`LAI`, `TWSO`, `TAGP`, `SM`) and exact water balance (`0.00 cm` residual).
7. **Historical cutoffs (Fig 06):** Time-travel isolation (`as_of_date = 2019-06-30` vs. full 2019 season) showing how DuckDB + deterministic reasoning withhold future satellite frames, AI maps, and end-of-season simulations so backtests cannot leak future evidence.
8. **Deterministic reasoning without an LLM (Fig 07):** Rule-based `DeterministicAgriculturalReasoner` (`11.67 ms`) producing cited `EvidenceDossier` objects (`1.0` citation completeness) and rejecting `5/5` unsupported hypotheses on `patch_40393` (`100/100` across Test Fold 5).
9. **The interactive 3D digital twin & what remains unsolved (Fig 08):** Pre-exported static bundle powering React 19 + MapLibre GL JS + AWS Terrarium DEM, followed by honest limitations (100-patch subset, single-year PASTIS, M3 LORO unavailable due to in-region checkpoints, uncalibrated WOFOST reference cultivar) and upstream credits (PASTIS / Garnot & Landrieu, IBM/ESA TerraMind, PCSE/WOFOST, NASA POWER, MapLibre, AWS Terrarium).

## 3. Interactive Figures Plan (All Grounded in Real TerraDune Data)

| # | Figure | Real Data / Assets Used | Interactive Controls |
|---|---|---|---|
| **01** | Satellite imagery, NDVI, spectral bands & cloud screening | Real `patch_40393` RGB & NDVI rasters across 6 dates (`2018-10-22` → `2019-08-28`) + real `exp004` cloud-screening stats across 4 French tiles (`t30uxv`, `t31tfj`, `t31tfm`, `t32ulu`) | Date scrubber / buttons across 6 Sentinel-2 passes; toggle `RGB / NDVI / Cloud Screening`; live date, NDVI mean, and temporal-shift readout |
| **02** | LightGBM vs. TerraMind vs. Uncertainty-Gated Router | Real `exp006` Test Fold 5 pooled OA, macro mIoU, macro F1, boundary F1, ECE, per-patch bootstrap mIoU, plus `exp004/005` 4-fold LORO | Metric selector (`Overall Accuracy`, `Macro mIoU`, `Per-Patch mIoU`, `Boundary F1`, `4-Fold LORO`); interactive bars with exact values & trade-off notes |
| **03** | Crop prediction maps, disagreement & accuracy-vs-coverage | Real `patch_40393` rasters (`ai_routed`, `ai_lightgbm`, `ai_terramind`, `ai_jsd`, `ai_entropy`) + exact 10-bin Test Fold 5 empirical calibration cumulative coverage curve (`303,052` pixels) | Map layer switcher (`Routed + Abstained`, `LightGBM`, `TerraMind`, `Disagreement JSD`, `Entropy`) paired with interactive SVG accuracy-vs-coverage curve & clickable operating points |
| **04** | Four evidence categories & DuckDB spatiotemporal memory | Real TerraDune provenance schema (`Observed`, `Derived`, `AI-Estimated`, `Simulated`) and DuckDB table/artifact structure | Clickable layered architecture SVG inspecting what each layer can claim, what it cannot claim, and how DuckDB links artifact hashes |
| **05** | WOFOST 7.2 daily crop simulation trajectories | Real 154–162 day daily trajectories from `patch_40393_*_trajectory.json` for all 4 scenarios + observed Sentinel-2 NDVI overlay points | Scenario toggles (`Potential`, `Water-Limited Ref`, `Late Sowing +15d`, `Sandy Loam Soil`) + variable switcher (`LAI`, `Storage Organs TWSO`, `Total Biomass TAGP`, `Root-Zone Moisture SM`) + hover/scrub day inspector |
| **06** | Historical observation cutoffs & evidence isolation | Real `patch_40393` 6 observation dates, AI availability (`2019-08-28`), WOFOST forcing cutoff (`2019-12-31`), and `dos_209b3c09871979de` (`2019-06-30`) vs `dos_7ed37a25a8ef24c6` (full) | Cutoff date selector (`2019-04-30`, `2019-06-30`, `2019-08-28`, `2019-12-31`) dynamically updating available vs. withheld timeline items and decision status |
| **07** | Deterministic reasoning: supported vs. rejected conclusions | Real claims & all 5 rejected hypotheses from `patch_40393_full_dossier.json` | Interactive inspector switching between Supported Claims (with evidence IDs & provenance tags) and all 5 Rejected Hypotheses (with exact rejection rules) |
| **08** | The final TerraDune 3D digital twin | Real screenshots from `docs/media/` (`explorer-mode`, `explorer-rgb`, `research-mode`, `cutoff-isolation`) compressed cleanly | Mode switcher (`Explorer · Crops`, `Explorer · True Color`, `Research · Dossier`, `Cutoff Isolation`) with contextual annotations and direct link to live explorer |

## 4. Performance, Accessibility & Theme Standards

- Zero external JS/CSS frameworks; 100% native HTML, CSS, vanilla JS, and inline SVG.
- Convert the 4 large PNG twin screenshots to compact WebP/JPEG (keeping raster masks crisp with `image-rendering: pixelated`) so total transfer stays lightweight.
- Full keyboard accessibility (`tabindex="0"`, `Enter`/`Space` activation, `aria-pressed`, `aria-live="polite"`, descriptive `alt` text, non-skipped heading levels).
- All interactive SVG colors use CSS variables (`--fg`, `--muted`, `--line`, `--accent`, plus semantic evidence colors with strong contrast in both Charcoal dark and Paper light themes).
