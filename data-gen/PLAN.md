# Plan: Generate Analysis + Radar + IFS Zarr Datasets for Extreme Weather Events

## Goal

Produce **three separate** anemoi-format Zarr datasets:
1. **Regional analysis dataset** — 77 NWP variables on ICON-CH1 unstructured grid, hourly, from COSMO/ICON sources → `data/analysis.zarr` ✅ DONE
2. **Radar dataset** — Swiss CombiPrecip (CPC), hourly, native CH1903+/LV95 projection → `data/radar.zarr` ✅ DONE
3. **IFS analysis dataset** — 77 NWP variables on global N320 grid, 6-hourly → `data/ifs.zarr` ⬜ TODO

**Output directory:** `/scratch/mch/cosuna/paul/data/`

---

## Events

Coverage: **day before** event range start → **day after** event range end (exclusive).

| Event | Days to include | Source (regional) |
|---|---|---|
| 14–15 Jul 2021 | 2021-07-13 → 2021-07-15 23:00 | COSMO |
| 4–5 Oct 2021 | 2021-10-03 → 2021-10-05 23:00 | COSMO |
| 17–18 Aug 2022 | 2022-08-16 → 2022-08-18 23:00 | COSMO |
| 19 Jul 2023 | 2023-07-18 → 2023-07-19 23:00 | COSMO |
| 24–25 Jul 2023 | 2023-07-23 → 2023-07-25 23:00 | COSMO |
| 3–6 Aug 2023 | 2023-08-02 → 2023-08-06 23:00 | COSMO |
| 25–27 Aug 2023 | 2023-08-24 → 2023-08-27 23:00 | COSMO |
| 27–28 May 2026 | — | ⚠️ NO DATA (skip) |
| 10 Jun 2026 | — | ⚠️ NO DATA (skip) |

---

## Dataset A — Regional Analysis ✅ DONE

**Output:** `data/analysis.zarr`
**Shape:** `(559, 77, 1, 1,147,980)` — 559 available COSMO hourly timestamps
**Script:** `build_dataset.py`

### Source
| Period | Source zarr | Treatment |
|---|---|---|
| 2021–2023 | `/scratch/mch/fzanetta/data/anemoi/datasets/mch-co1e-an-archive-0p01-2019-2024-1h-v1-pl13.zarr` | Rename COSMO→IFS + nearest-neighbour regrid to ICON-CH1 |

### Regrid
Pre-generated nearest-neighbour index at `data/cosmo_to_icon_nn.npz`.
COSMO 919,620 pts → ICON-CH1 1,147,980 pts.

---

## Dataset B — Radar ✅ DONE

**Output:** `data/radar.zarr`
**Shape:** `(559, 640, 710)` — 0 missing timestamps
**Script:** `build_radar.py`

### Source
- **CPC** (CombiPrecip), 60-min accumulation, ODIM HDF5
- Archive: `/store_new/mch/msrad/radar/swiss/data/hdf5/<yyyy>/<yyddd>/`
- File pattern: `CPC<yy><ddd><hhmm><Qcode>_000060.001.h5` inside zip archives
- Grid: CH1903+/LV95 (EPSG 2056), (640, 710) pixels
- `inf` → 0 (undetect), `NaN` → NaN (no-data)

---

## Dataset C — IFS Analysis ⬜ TODO

**Output:** `data/ifs.zarr`
**Script:** `build_ifs.py` (to write)

### Source
```
/store_new/mch/msopr/ml/datasets/aifs-od-an-oper-0001-mars-n320-2016-2025-6h-v1-combined-land.zarr
```
- 6h frequency (00/06/12/18 UTC only)
- 542,080 grid points (N320 Gaussian)
- 155 variables — all 77 required variables are present
- Dates: 2016-01-01 to 2025-12-31

### Timestamps
6-hourly subset of the event date ranges: **92 timestamps** total.

### Implementation
- Use `anemoi.datasets.open_dataset()` to read source
- Write output zarr in anemoi format matching `mch-ich1-1km-2024-2025-1h-pl13-ifsnames-v1.0.zarr` structure:
  - `data` array: `(92, 77, 1, 542080)` float32
  - `dates` array: int64 Unix ns timestamps
  - Per-variable statistics: `mean`, `stdev`, `minimum`, `maximum`, `sums`, `squares`, `count`, `has_nans`
  - `latitudes`, `longitudes` (542,080 pts from source)
  - `_build` metadata group
- No regrid needed (keep native N320 grid)
- Extract only the 77 required variables (subset of 155 in source)

### Output shape
`(92, 77, 1, 542080)`

---

## Source Data Summary

| Dataset | Path |
|---|---|
| COSMO 1km KENDA (2019–2024) | `/scratch/mch/fzanetta/data/anemoi/datasets/mch-co1e-an-archive-0p01-2019-2024-1h-v1-pl13.zarr` |
| ICON KENDA 1km (2024–2025) | `/store_new/mch/msopr/ml/datasets/mch-ich1-1km-2024-2025-1h-pl13-ifsnames-v1.0.zarr` |
| IFS operational analysis | `/store_new/mch/msopr/ml/datasets/aifs-od-an-oper-0001-mars-n320-2016-2025-6h-v1-combined-land.zarr` |
| Swiss radar CPC (HDF5) | `/store_new/mch/msrad/radar/swiss/data/hdf5/` |

---

## Next Step

Write and run `build_ifs.py` to produce `data/ifs.zarr`.
