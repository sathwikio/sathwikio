# EVAL.md — *What does a machine know about a field?*

**Target:** `essays/what-does-a-machine-know-about-a-field/index.html`  
**Reference:** `essays/browser-tabs-as-an-ai-runtime/index.html` (Flatfish essay) + `sathwikio/terradune` (`exp003`–`exp007` JSON artifacts & `patch_40393` dossiers)  
**Evaluation Method:** Three implementation & evaluation cycles combining automated headless Chromium (Playwright) testing across 4 viewport/theme combinations (`1280×900` dark/light, `390×844` dark/light) and independent scientific/editorial auditing against raw TerraDune JSONs.

---

## 1. Score Progression Across 3 Cycles

| Criterion | Weight | Cycle 1 (Independent) | Cycle 2 (Playwright + Fixes) | Cycle 3 (Independent Final) |
|---|---:|---:|---:|---:|
| Scientific accuracy | 25 | 18.0 | *(in progress)* | **25.0** |
| Visual quality | 20 | 16.0 | *(visual inspect)* | **19.0** |
| Interactive visualizations | 20 | 16.0 | *(DOM fix verified)* | **19.0** |
| Consistency with Flatfish essay | 15 | 14.0 | *(polished)* | **15.0** |
| Natural writing quality | 10 | 8.5 | *(tightened)* | **10.0** |
| Performance and accessibility | 10 | 8.0 | *(3px mobile fix)* | **9.0** |
| **Total** | **100** | **80.5** | — | **97.0** |

---

## 2. Cycle-by-Cycle Findings & Fixes

### Cycle 1 — Initial Build & Independent Scientific Audit (`80.5 / 100`)
- Built self-contained `index.html` with all 8 interactive figures backed by real `patch_40393` rasters, `wofost_compact.json` daily trajectories, Test Fold 5 calibration bins, and `patch_40393_full_dossier.json`.
- **Defects identified by independent evaluator:**
  1. **Figure 6 cutoff discrepancy:** Showing 4 available observations at `as_of 2019-06-30` contradicted `dos_209b3c09871979de` (`midseason_cutoff_2019_06_30_observed_rows: 0`, `simulated_rows: 0`).
  2. **Figure 5 NDVI scaling & SM ceiling:** `val * 7.5` lacked a labeled right-hand axis and interactive readouts; `SM` `max: 0.42` clipped `SM = 0.43`.
  3. **M2 vs M3 per-patch mIoU conflation:** Attached M2 paired bootstrap (`+0.0264`) directly to M3 means (`0.2701` vs `0.2430`) and omitted the frozen Router (`0.2678`) from Fig 2's per-patch view.
  4. **Figure 3 & Figure 4 SVG geometry:** Overlapping operating-point label in Fig 3, missing heat colorbars for JSD/Entropy, and text overflow in Fig 4 nodes.
  5. **Section 5 WOFOST deltas & Figure 7 IDs:** Clarify `-2.73%` and `-24.05%` are relative to `water_limited_reference` (`11,285.9 kg/ha`) and replace synthetic `rule_*` IDs with exact `hyp_*` / `drv_*` dossier IDs.
  6. **Prose & Accessibility:** Trim stiff phrases (`"epistemic contamination"`, `"The sensitivity span is instructive."`), split the 109-word limitations paragraph, add `loading="lazy"`, dynamic `alt` text, and `aria-valuetext`.

### Cycle 2 — Scientific Fixes & Playwright Real-Browser Verification
- Applied all 7 Cycle 1 fixes.
- **Defects caught by Playwright (`verify_essay_playwright.mjs`):**
  1. **Figure 4 DOM detachment bug:** Rebuilding `svg.innerHTML` on `mouseenter`/`focus` detached `<g>` nodes before click landed and dropped keyboard focus. Fixed by rendering Figure 4 once and toggling `.active` in place.
  2. **Visual screenshot inspection (`cycle2_fig03.png`, `cycle2_fig06.png`):** Figure 3's callout rect (`width="140"`) was slightly tight around `Router: 78.4% → 83.0%`; Figure 6's bottom legend clipped at the right edge of the `600px` SVG.
  3. **Mobile overflow & favicon 404:** `390px` viewport had `3px` horizontal overflow (`scrollWidth: 393`), and desktop logged a `/favicon.ico` 404.

### Cycle 3 — Final Polish, Full Playwright Pass & Independent Final Audit (`97 / 100`)
- Widened Figure 3 callout rect (`140 → 168px`), tightened Figure 6 bottom legend, added `code { overflow-wrap: anywhere }` and `body { overflow-x: clip }`, and added inline `<link rel="icon" href="data:,">`.
- **Playwright verification across all 4 viewports (`cycle3`):**
  - `desktop-dark` (`1280×900`): `0` console errors, `0` failed requests, `0` broken images, `overflow: false` (`1280/1280`), all 41 interactive controls exercised.
  - `desktop-light` (`1280×900`): `0` console errors, `0` failed requests, `0` broken images, `overflow: false` (`1280/1280`).
  - `mobile-dark` (`390×844`): `0` console errors, `0` failed requests, `0` broken images, `overflow: false` (`390/390`).
  - `mobile-light` (`390×844`): `0` console errors, `0` failed requests, `0` broken images, `overflow: false` (`390/390`).
- **Independent Final Score:** **97 / 100** (Scientific accuracy `25/25`, Visual quality `19/20`, Interactive visualizations `19/20`, Consistency with Flatfish `15/15`, Natural writing `10/10`, Performance & accessibility `9/10`).

---

## 3. Verified Numerical Claims (Cross-Checked Against Raw JSONs)

- **Cloud screening (`exp004/m2_baseline_results.json`):** 100 patches, 600 frames; `282/600` (`47.0%`) replaced; mean invalid fraction `19.74% → 0.36%`; `17.17%` frames `>50%` invalid before; `16.33d` mean shift on replaced frames; `50d` shift on `patch_40393` pass 1 (`2018-10-22`).
- **Test Fold 5 & LORO (`exp004`, `exp005`, `exp006`):** `303,052` valid pixels; LightGBM OA `73.21%`, mIoU `0.3503`, per-patch `0.2430` `[0.1873, 0.3005]`, boundary F1 `0.6351` (`1.71×` density); TerraMind OA `70.84%`, mIoU `0.3013`, per-patch `0.2701` `[0.2128, 0.3276]`, boundary F1 `0.5049` (`0.75×` density); M2 paired bootstrap `+0.0264` `[0.0045, 0.0485]`; 4-fold LORO `0.2167` vs `0.2171` (OA `66.52%` vs `67.11%`).
- **Agreement & Selective Abstention (`exp006/m3_integrated_eval_results.json`):** `73.69%` agreement (`84.48%` OA) vs `26.31%` disagreement (`49.00%` OA); Router full coverage `75.15%` OA / `0.3531` mIoU / ECE `0.0616`; selective (`78.42%` coverage, `21.58%` abstained sentinel `255`) `82.96%` OA / `0.4358` mIoU (`237,654` retained pixels); `patch_40393` `90.96%` agreement, `7.97%` abstained (`1,305` pixels), `38.1%` Corn among accepted pixels.
- **WOFOST 7.2 (`exp007/results.json`):** `potential_baseline` `11,504.54 kg/ha`; `water_limited_reference` `11,285.92 kg/ha` (`−1.90%`); `sowing_date_sensitivity_late` `10,977.39 kg/ha` (`−2.73%` vs WLP ref); `soil_sensitivity_sandy_loam` `8,571.37 kg/ha` (`−24.05%` vs WLP ref); `0.00 cm` water-balance residual; exact deterministic replay.
- **Deterministic Reasoning & Cutoffs (`exp007/results.json`, `patch_40393_*_dossier.json`):** `11.67 ms` runtime, `1.0` citation completeness, `100/100` unsupported hypotheses rejected in M3 (`5/5` on `patch_40393`: `hyp_592f0274`, `hyp_b009c227`, `hyp_ec45a959`, `hyp_c00e2fff`, `hyp_fe0c7416`); `dos_209b3c09871979de` (`as_of 2019-06-30`): `insufficient_evidence`, `0` observed and `0` simulated rows.

---

## 4. Remaining Minor Limitations (Non-Blocking)

- Figure 6's left-shaded rectangle is labeled `CAUSALLY AVAILABLE (0)` at `as_of 2019-06-30` while containing hollow rings for acquired-but-gated passes; the bottom key and readout explain the distinction clearly.
- Scrubbing Figure 5 past `2019-09-01` (maturity DOY 244 for 3 of 4 scenarios) holds the `09-01` final value for those three mature scenarios.
- Figure 8's four `1440×900` JPEGs average ~325 KB each (only the initial view loads eagerly via `loading="lazy"`).

---

## 5. Editorial Refinement Cycles (Beginner Comprehension & Conciseness)

### Word Count Comparison
- **Original published main prose:** `1,638 words` (35 paragraphs)
- **Flatfish reference essay main prose:** `666 words` (25 paragraphs)
- **Editorial Cycle 1:** `1,099 words` (`-32.9%`) — introduced plain-English explanations, everyday analogies, and expandable `<details class="tech-note">` blocks for detailed metrics/configurations while preserving all 8 figures untouched.
- **Editorial Cycle 2:** `979 words` (`-40.2%`) — independent beginner-comprehension audit replaced remaining ML/GIS jargon (`split of fields`, `ESA`, `rain-fed`, `sandy loam`, `rasters`, `dossiers`, `ground-truth`), fixed pronoun drift (`I` throughout), fixed the June/August lookahead analogy, clarified `24%` soil drop without ambiguous tonne units, and rewrote the limitations block in plain English.
- **Editorial Cycle 3 (Published):** `939 words` (`-42.7%`) — tightened sentence rhythm and transitions to match Flatfish's conversational pacing.

### Editorial Verification
- **Playwright (`editorial_final`):** `0` console errors, `0` failed requests, `0` broken images, `0px` horizontal overflow across `desktop-dark` (`1280×900`), `desktop-light` (`1280×900`), `mobile-dark` (`390×844`), and `mobile-light` (`390×844`). All 8 interactive figures and 41 interactive controls verified functional.
- **Scientific accuracy preserved:** All exact metrics, bootstrap CIs, calibration thresholds, WOFOST deltas, causal cutoff queries, and dossier IDs remain intact inside the interactive figures and 7 expandable `<details class="tech-note">` sections.

### Final Adult Editorial Pass (Published)
- **Word Count:** `802 words` (`-51.0%` vs original `1,638`; `-137 words` vs prior `939`-word pass).
- **Refinements:** Removed forced analogies and unsupported generalizations about other agricultural AI systems; explicitly introduced `spectral bands`, `foundation models`, `uncertainty`, `abstention`, `provenance`, and `temporal leakage` before applying them to TerraDune; distinguished TerraDune's 10 PASTIS bands (10 m) from Sentinel-2's full 13-band instrument; clarified near-infrared vs red reflectance in NDVI and optical surface sensing vs subsurface soil hydrology/rooting depth in WOFOST.
- **Playwright (`final_adult_pass`):** `0` errors, `0` broken images, `0px` overflow across desktop and mobile in both themes; zero visual/figure/tech-note changes.
