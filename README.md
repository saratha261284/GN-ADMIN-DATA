# GN ADMIN DATA

GeoJSON files of Sri Lanka Administrative Boundaries (Admin 0 through Admin 4 / Grama Niladhari Divisions) formatted for the GN Mapping Tool.

---

## `v2` Branch — Updated HDX COD-AB Release

### Source
- **Dataset:** Updated HDX Sri Lanka Subnational Administrative Boundaries (`lka_admin_boundaries.geojson`, COD-AB v1 pipeline)
- **Validity / Release:** `valid_from: 2022-08-16` (updated Dec 2026)

### Using `v2` in the GN Mapping Tool
Point `DATA_ROOT` in `Index.html` to the `v2` branch raw GitHub URL:

```js
const DATA_ROOT = "https://raw.githubusercontent.com/saratha261284/GN-ADMIN-DATA/v2/";
```

### Key Changes from `main` (`v1`)
1. **100% Backwards-Compatible Schema Mapping:**
   - Sri Lanka's standard `LK...` P-codes (`LK`, `LK1`, `LK11`, `LK1103`, `LK1103005`) are preserved in `adm0_pcode` through `adm4_pcode` (mapped from HDX `adm*_srcid`) so `Index.html`, `LAND_USE_OPENSOURCE`, Grid IDs, and Google Sheet `Name_Overrides` work with zero code changes.
   - The new HDX dotted P-codes (`LKA`, `LKA.001`, `LKA.001.001`, ...) are preserved in `hdx_adm0_pcode` through `hdx_adm4_pcode`.
   - `adm0_name1` (`ශ්‍රී ලංකා`), `adm0_name2` (`இலங்கை`), `iso2` (`LK`), `iso3` (`LKA`), `valid_on` (`2022-08-16`), `adm4_ref`, and centroid coordinates (`center_lat`, `center_lon`) are retained/computed across layers, with `version: "v2"` and `hdx_version: 1`.
2. **Coastline & Lagoon Alignment:**
   - Incorporates **562 coastal/lagoon coastline updates** from the UN global coastline alignment in the updated HDX COD-AB release.
3. **Compact & Fast Delivery:**
   - Coordinates rounded to 6 decimal places (~0.11 m precision) with compact JSON formatting.
   - `lka_admin2.geojson.json` (25 districts) and `lka_admin3.geojson.json` (339 DS divisions) are gently topology-preserving simplified (`0.0005` and `0.00025` degrees respectively) for fast map loading.
   - All 25 district-level (`adm2_pcode_<LKxx>.geojson`) and 339 DS-level (`gn-by-ds/adm3_pcode_<LKxxxx>.geojson`) Admin 4 files remain at **full boundary resolution** (14,043 GN divisions total).

### Repository File Inventory (`v2`)
| Path | Level | Features | Resolution |
| :--- | :--- | ---: | :--- |
| `lka_admin0.geojson` | Admin 0 (Country) | 1 | Full (6 decimals) |
| `lka_admin1.geojson` | Admin 1 (Provinces) | 9 | Full (6 decimals) |
| `lka_admin2.geojson.json` | Admin 2 (Districts) | 25 | Simplified (`0.0005°`) |
| `lka_admin3.geojson.json` | Admin 3 (DS Divisions) | 339 | Simplified (`0.00025°`) |
| `adm2_pcode_<LKxx>.geojson` (25 files) | Admin 4 (GN by District) | 14,043 | Full (6 decimals) |
| `gn-by-ds/adm3_pcode_<LKxxxx>.geojson` (339 files) | Admin 4 (GN by DS) | 14,043 | Full (6 decimals) |

### Detailed Migration & `v1` vs `v2` Documentation
For the full step-by-step build methodology, exact `v1` vs `v2` size/area/schema comparison tables, coastal/lagoon change breakdown, and all technical matters to note, see **[`V2_MIGRATION_README.md`](./V2_MIGRATION_README.md)**.

### HDX Metadata Caveats
The upstream HDX COD-AB dataset contains two known Admin 4 naming caveats that are preserved verbatim in `v2` (and should be handled via `Name_Overrides` where needed):
1. **Conflicting Sinhala Variants for Identical English Names:** **530 Admin 4 features** share identical English names (`adm4_name`) with multiple conflicting Sinhala (`adm4_name1`) variants (tracked in `Admin4_EN_SI_Conflicts.xlsx`).
2. **Blank English Names:** **65 Admin 4 features** still have unknown/blank English names (`adm4_name = ""`).
