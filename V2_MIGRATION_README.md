# GN-ADMIN-DATA `v2` — Migration Guide, `v1` vs `v2` Comparison & Technical Notes

This document explains **how the `v2` branch was built** from the updated HDX COD-AB Sri Lanka administrative boundaries release, provides a **complete comparison against `v1` (`main`)**, and lists **all caveats and operational matters to note** for users and developers of the GN Mapping Tool.

---

## 1. Executive Summary

| Aspect | `v1` (`main` branch) | `v2` (`v2` branch) |
| :--- | :--- | :--- |
| **Git Reference** | `main` (`0e7e65d`, untouched) | `v2` (branched from `main`) |
| **Upstream Source** | Earlier HDX COD-AB (`version: "v03"`) | Updated HDX COD-AB v1 pipeline (`lka_admin_boundaries.geojson`, `valid_from: 2022-08-16`, updated Dec 2026) |
| **GeoJSON File Count** | 368 files | 368 files (exact 1-to-1 filename parity) |
| **Total GeoJSON Size** | 611.65 MB | **329.28 MB (-46.2%)** |
| **Largest Single File** | `adm2_pcode_LK61.geojson` (29.77 MB) | `adm2_pcode_LK61.geojson` (**17.44 MB**) |
| **Feature Counts (Adm0 / 1 / 2 / 3 / 4)** | 1 / 9 / 25 / 339 / 14,043 | 1 / 9 / 25 / 339 / 14,043 (**100% P-code continuity**) |
| **Total Area (`area_sqkm`)** | 66,040.81 (Adm0–2) / 66,009.64 (Adm3) / 65,983.58 (Adm4) | **66,182.08 km²** (100% consistent across Adm0–Adm4) |
| **Drop-in `Index.html` Compatibility** | Baseline | **100% backwards-compatible** (`DATA_ROOT` swap only) |

---

## 2. How `v2` Was Built (Step-by-Step Methodology)

### Step 1 — Branch Isolation
- Created branch `v2` cleanly from `main` (`git checkout -b v2`).
- `main` (`v1`) was left completely untouched so rollback or side-by-side comparison remains a one-line URL switch.

### Step 2 — Source Ingestion
- Extracted the five polygon layers from the updated HDX release archive (`lka_admin_boundaries.geojson (3).zip`):
  - `lka_admin0.geojson` (1 feature)
  - `lka_admin1.geojson` (9 features)
  - `lka_admin2.geojson` (25 features)
  - `lka_admin3.geojson` (339 features)
  - `lka_admin4.geojson` (14,043 features)
- Auxiliary non-polygon HDX files (`lka_adminlines.geojson`, `lka_adminpoints.geojson`) were excluded to match the GN Mapping Tool repository layout.

### Step 3 — Backwards-Compatible Schema Mapping
In the new HDX COD-AB v1 pipeline, HDX changed Sri Lanka's `adm*_pcode` columns to hierarchical dotted codes (`LKA`, `LKA.001`, `LKA.001.001`, `LKA.001.001.001`, `LKA.001.001.001.001`) and moved the traditional `LK...` P-codes (`LK1`, `LK11`, `LK1103`, `LK1103005`) into `adm*_srcid`. It also cleared `adm0_name1`, `adm0_name2`, `iso2`, `iso3`, `valid_on`, `adm4_ref`, `center_lat`, and `center_lon`.

To guarantee **zero breakage** in `Index.html`, `LAND_USE_OPENSOURCE`, Grid IDs, and Google Sheet `Name_Overrides` while preserving the full new HDX schema, every feature was transformed as follows:

| Property | Upstream HDX COD-AB v1 | `v2` Output Value | Rationale |
| :--- | :--- | :--- | :--- |
| `adm0_pcode` | `"LKA"` | `"LK"` | Matches `v1` and app lookups |
| `adm1_pcode` .. `adm4_pcode` | `"LKA.001..."` | Copied from `adm*_srcid` (`"LK1"`, `"LK11"`, `"LK1103"`, `"LK1103005"`) | 100% backwards-compatible primary keys |
| `hdx_adm0_pcode` .. `hdx_adm4_pcode` | *(was `adm*_pcode`)* | Preserved (`"LKA"`, `"LKA.001..."`) | Keeps new official HDX dotted P-codes for future/external joins |
| `adm*_srcid` | `"271"`, `"LK1"`, ... | Preserved verbatim | Full auditability to upstream HDX |
| `adm0_name1` / `adm0_name2` | `null` / `null` | Restored to `"ශ්‍රී ලංකා"` / `"இலங்கை"` | Upstream HDX v1 dropped Sinhala/Tamil country names |
| `iso2` / `iso3` (Admin 0) | *(omitted)* | Restored to `"LK"` / `"LKA"` | Matches `v1` Admin 0 schema |
| `lang` / `lang1` / `lang2` / `lang3` | `lang1`/`lang2` null on Admin 0 | `"en"` / `"si"` / `"ta"` / `null` | Aligns with restored `adm0_name1`/`adm0_name2` |
| `valid_on` / `valid_from` | `valid_from: "2022-08-16"` | Both set to `"2022-08-16"` | Preserves `v1`'s `valid_on` alongside HDX's `valid_from` |
| `version` / `hdx_version` | `version: 1` | `version: "v2"`, `hdx_version: 1` | Distinguishes repo release (`v2`) from upstream pipeline (`1`) |
| `adm4_ref` (Admin 4) | *(omitted)* | `"None"` (if absent) | Matches `v1` Admin 4 schema |
| `center_lat` / `center_lon` | *(omitted)* | Computed via Shapely `geom.centroid` (6 decimals) | Computed on **unsimplified** geometry before any simplification |
| `adm*_name`, `name1`, `name2`, `name3`, `area_sqkm`, `level`, `valid_to`, `updated` | Present | Preserved verbatim | Complete upstream metadata retention |

### Step 4 — Geometry Processing, Precision & Splitting
- **Coordinate Rounding:** All coordinates rounded recursively to **6 decimal places** (~0.11 m ground precision at Sri Lanka's latitude).
- **Compact RFC 7946 JSON:** Serialized with `ensure_ascii=False` (native UTF-8 Sinhala/Tamil instead of 6× larger `\uXXXX` escapes) and `separators=(',', ':')`, using standard `FeatureCollection` structure (dropping legacy QGIS/OGR `crs` and `xy_coordinate_resolution` header keys).
- **Controlled Simplification (Overview Layers Only):**
  - `lka_admin0.geojson`: **Full resolution** (6 decimals).
  - `lka_admin1.geojson`: **Full resolution** (6 decimals).
  - `lka_admin2.geojson.json`: Gently simplified via Shapely `simplify(0.0005, preserve_topology=True)` (~55 m tolerance) + 6 decimals for fast map rendering.
  - `lka_admin3.geojson.json`: Gently simplified via Shapely `simplify(0.00025, preserve_topology=True)` (~28 m tolerance) + 6 decimals for fast map rendering.
- **Full-Resolution Admin 4 Splitting:**
  - `lka_admin4.geojson` (14,043 features) was kept at **full unsimplified resolution** (6 decimals) and split identically to `v1`:
    - **25 district files:** `adm2_pcode_<LKxx>.geojson`
    - **339 DS division files:** `gn-by-ds/adm3_pcode_<LKxxxx>.geojson`
  - Existing `.geojson` files in `adm2_pcode_*.geojson` and `gn-by-ds/` were cleaned before writing so no stale files could remain.

### Step 5 — Automated Verification (Pre-Push)
An automated validation script verified all 368 files:
1. Exact file inventory (1 admin0, 1 admin1, 1 admin2, 1 admin3, 25 `adm2_pcode_*.geojson`, 339 `gn-by-ds/adm3_pcode_*.geojson`; zero unexpected/stale files).
2. Exact feature counts (`1`, `9`, `25`, `339`, `14,043` across districts, `14,043` across DS files).
3. Every file under 50 MB (GitHub hard limit is 100 MB; largest file is `adm2_pcode_LK61.geojson` at 17.44 MB).
4. Valid JSON `FeatureCollection`, non-empty polygon geometries, valid `LK...` `adm*_pcode`, valid `LKA...` `hdx_adm*_pcode`, restored `adm0_name1`/`adm0_name2`, numeric `center_lat`/`center_lon`, and `version == "v2"` on every single feature.
5. Coastal spot-check on Oluvil GN divisions in `gn-by-ds/adm3_pcode_LK5233.geojson` (`LK5233010` Oluvil 01, `LK5233035` Oluvil 02, `LK5233045` Oluvil 07) confirming valid Shapely geometries.

### Step 6 — Publishing to GitHub
- Because the total compressed git pack (~71.85 MiB) exceeded HTTP 408 upload timeouts in a single request on the local uplink, `v2` was committed and pushed sequentially in clean district/DS batches (~11–18 MB uncompressed each) using HTTP/1.1 streaming. The final `v2` tree matches the verified 368-GeoJSON + documentation state cleanly.

---

## 3. Detailed Comparison: `v1` (`main`) vs `v2`

### 3.1 File Size Reduction (-46.2% Overall)

| Layer / File Group | `v1` (`main`) | `v2` | Change |
| :--- | ---: | ---: | ---: |
| `lka_admin0.geojson` | 11.82 MB | 0.89 MB | **-92.4%** |
| `lka_admin1.geojson` | 18.28 MB | 4.07 MB | **-77.7%** |
| `lka_admin2.geojson.json` | 6.11 MB | 0.36 MB | **-94.1%** |
| `lka_admin3.geojson.json` | 8.85 MB | 2.43 MB | **-72.5%** |
| 25 × `adm2_pcode_*.geojson` (Full Res) | 283.26 MB | 160.75 MB | **-43.2%** |
| 339 × `gn-by-ds/adm3_pcode_*.geojson` (Full Res) | 283.32 MB | 160.77 MB | **-43.3%** |
| **Total GeoJSON** | **611.65 MB** | **329.28 MB** | **-46.2%** |
| Largest single file (`adm2_pcode_LK61.geojson`) | 29.77 MB | 17.44 MB | **-41.4%** |

> **Why is `v2` nearly half the size even for full-resolution Admin 4?**
> `v1` stored full IEEE-754 floating-point coordinate strings (15+ decimal digits), pretty-printed newlines/whitespace, and `\uXXXX` Unicode escapes. `v2` uses 6 decimal places (~0.11 m accuracy), native UTF-8, and compact JSON — dramatically improving map load latency on GitHub Raw / CDN without sacrificing GN boundary detail.

### 3.2 P-Code & Attribute Continuity

- **0 P-codes added, 0 P-codes removed** across all five administrative levels (`1` / `9` / `25` / `339` / `14,043`).
- **0 English (`adm4_name`) or Sinhala (`adm4_name1`) text changes** between `v1` and `v2` across all 14,043 GN divisions.
- Every existing Google Sheet `Name_Overrides`, `LAND_USE_OPENSOURCE` dataset, and GN Grid ID keyed on `LK...` maps **1-to-1** onto `v2`.

### 3.3 Geometry & Area Changes (UN Global Coastline Alignment)

The primary substantive spatial update in HDX COD-AB v1 is the alignment of Sri Lanka's coastal and lagoon edges to the UN global coastline (**562 coastal/lagoon boundary updates**):

- **Cross-Level Area Consistency Fixed:**
  - In `v1`, total `area_sqkm` differed across levels: Admin 0–2 summed to `66,040.81 km²`, Admin 3 to `66,009.64 km²`, and Admin 4 to `65,983.58 km²` (`57.23 km²` internal gap).
  - In `v2`, **every level (Admin 0, 1, 2, 3, and 4) sums identically to `66,182.08 km²`** (`+141.27 km²` vs `v1` Admin 0; `+198.50 km²` vs `v1` Admin 4 sum).
- **Scope of GN Polygon Area Changes:**
  - **779 GN polygons** changed area by `>0.001 km²` (`>0.1 ha`).
  - **388 GN polygons** changed area by `>0.01 km²` (`>1 ha`).
- **Largest Coastal/Lagoon Area Adjustments (Top 10 GNs):**

| `adm4_pcode` | GN Name | DS Division | District | `v1` (km²) | `v2` (km²) | Delta (km²) |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: |
| `LK6218105` | Kudirippuwa | Mundel | Puttalam | 4.231 | 15.259 | +11.027 |
| `LK5121020` | Vilavedduwan | Manmunai West | Batticaloa | 3.038 | 10.944 | +7.905 |
| `LK6218120` | Poonapitiya | Mundel | Puttalam | 8.587 | 15.392 | +6.805 |
| `LK5103030` | Ooriyankattu | Koralai Pattu North | Batticaloa | 65.074 | 71.534 | +6.460 |
| `LK5118170` | Puliyantivu East | Manmunai North | Batticaloa | 5.613 | 11.662 | +6.048 |
| `LK5103020` | Palchenai | Koralai Pattu North | Batticaloa | 32.545 | 38.069 | +5.524 |
| `LK5115085` | Koduwamadu | Eravur Pattu | Batticaloa | 14.697 | 19.837 | +5.140 |
| `LK1203180` | Thalahena | Negombo | Gampaha | 1.332 | 6.347 | +5.015 |
| `LK5121085` | Karaiyakkantivu | Manmunai West | Batticaloa | 5.708 | 10.389 | +4.681 |
| `LK1203185` | Dungalpitiya | Negombo | Gampaha | 1.257 | 5.159 | +3.902 |

- **Oluvil Spot Check (`LK5233` Addalaichenai, Ampara):**
  - `LK5233010` (`Oluvil 01`): `13.5398 km²` → `13.5449 km²` (`+0.0050 km²`)
  - `LK5233035` (`Oluvil 02`): `0.6904 km²` → `0.6904 km²` (`+0.0000 km²`)
  - `LK5233045` (`Oluvil 07`): `0.6556 km²` → `0.6546 km²` (`-0.0010 km²`)

---

## 4. Important Matters to Note & Caveats

### 4.1 Upstream HDX Admin 4 Naming Caveats (Preserved Verbatim)
1. **530 Admin 4 Features with EN→SI Name Conflicts:**
   - **171 unique English GN names (`adm4_name`)** correspond to multiple conflicting Sinhala (`adm4_name1`) variants across **530 GN features** (tracked in `Admin4_EN_SI_Conflicts.xlsx`).
   - **Rule:** Never join, index, or deduplicate datasets by `adm4_name` or `adm4_name1`. Always key strictly on `adm4_pcode` (`LK...`).
2. **65 Admin 4 Features with Blank/Unknown Names:**
   - **65 GN polygons** still have empty `adm4_name` (`""`) and blank/null `adm4_name1` (identical to `v1`). District breakdown:
     - Ampara (`LK52`): **29**
     - Batticaloa (`LK51`): **24**
     - Matale (`LK22`): **4**
     - Kurunegala (`LK61`): **3**
     - Monaragala (`LK82`): **2**
     - Ratnapura (`LK91`): **2**
     - Jaffna (`LK41`): **1**
   - These mostly represent lagoons, forest reserves, or unassigned tracts in the official boundary layer. Display names should be supplied via Google Sheet `Name_Overrides` where needed rather than mutating the base HDX layer.
3. **Tamil Admin 4 Names (`adm4_name2`) Are Null:**
   - `0 / 14,043` GN features have `adm4_name2` populated (same as `v1`). Tamil names are available on Admin 0, Admin 1, Admin 2, and Admin 3 (`adm0_name2`..`adm3_name2`).

### 4.2 Spatial & Analytical Considerations
4. **Lagoon / Coastal Expansion in Area-Sensitive Analytics:**
   - Because the UN global coastline alignment folded parts of coastal lagoons (e.g., Mundel, Batticaloa, Negombo) into adjacent GN polygons, **population density, land-use percentages, or grid clipping** in those ~388 coastal GNs may show shifted denominators if recalculated from `v2` polygons vs `v1`. Be aware of this when comparing historical `v1`-derived metrics against `v2`.
5. **Use Admin 4 (Not Admin 2/3) for Exact Spatial Operations:**
   - `lka_admin2.geojson.json` (`0.0005°` ≈ 55 m) and `lka_admin3.geojson.json` (`0.00025°` ≈ 28 m) are gently simplified for fast overview rendering.
   - All `adm2_pcode_<LKxx>.geojson` and `gn-by-ds/adm3_pcode_<LKxxxx>.geojson` files are **full unsimplified resolution** and should be used for any exact spatial overlay, point-in-polygon lookup, or parcel/grid clipping.
6. **Centroid Placement (`center_lat`, `center_lon`):**
   - Computed from the unsimplified Shapely `geom.centroid`. For highly concave, crescent-shaped, or multi-island coastal polygons, a mathematical centroid can occasionally sit near a boundary or over water. If strict inside-polygon label anchoring is required in the future, use a pole-of-inaccessibility / `representative_point()` algorithm.
7. **Dual P-Code Awareness for External HDX Data:**
   - If you import future external tables published on HDX after 2026 that use the new dotted P-codes (`LKA.001...`), join them via `hdx_adm*_pcode` (already embedded in every `v2` feature) to translate seamlessly into Sri Lanka's `LK...` `adm*_pcode`.

### 4.3 Deployment & Rollback
- **Switching to `v2` in `Index.html`:**
  ```js
  const DATA_ROOT = "https://raw.githubusercontent.com/saratha261284/GN-ADMIN-DATA/v2/";
  ```
- **Rolling back to `v1`:**
  ```js
  const DATA_ROOT = "https://raw.githubusercontent.com/saratha261284/GN-ADMIN-DATA/main/";
  ```
- **GitHub Raw / CDN Caching Note:** GitHub Raw caches responses for ~5 minutes (`Cache-Control: max-age=300`). After pushing updates to `v2`, allow up to 5 minutes (or hard-refresh) for edge caches to update.
