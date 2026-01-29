# Spatial Hotspot Detection — North Sumatra Traffic Accidents (2020–2022)

This repository contains the **report, slides, poster, and SaTScan output** for a **spatial & spatiotemporal hotspot detection** study on **traffic accidents in North Sumatra (Sumatera Utara), Indonesia** from **2020 to 2022**.

The analysis uses **Kulldorff’s scan statistics** implemented in **SaTScan** to identify areas (Kabupaten/Kota) with **significantly higher (or lower) accident risk** relative to the rest of the province.

---

## Contents

- `Makalah (2).pdf` — full report/paper  
- `PPT.pdf` — presentation slides  
- `Poster (1).pdf` — poster  
- `SaTScan_Output_NorthSumatra_2020-2022.txt` — SaTScan run outputs (clusters + parameter settings)

---

## Methods (SaTScan)

### Models
- **Purely Spatial (retrospective)** scan (per year: 2020, 2021, 2022)
- **Retrospective Space-Time** scan (2020–2022)

### Statistical model
- **Discrete Poisson** (case counts with population as offset)

### Significance testing
- **Monte Carlo hypothesis testing**
- **α = 0.05** (p-values reported by SaTScan)

### Spatial scanning window (from output)
- Circular scanning window
- **Max spatial cluster size: 50% of population at risk**

### Space-time scanning window (from output)
- **Max temporal cluster size: 90% of study period**
- Time precision: **year**
- No temporal trend adjustment

> Exact parameter settings are included in `SaTScan_Output_NorthSumatra_2020-2022.txt`.

---

## Key Results (Summary)

### Purely Spatial — 2020
| Cluster | Locations (Kab/Kota) | RR | p-value |
|---:|---|---:|---:|
| 1 | Binjai, Medan | 2.25 | < 0.00000000000000001 |
| 2 | Tebing Tinggi | 3.43 | < 0.00000000000000001 |
| 3 | Labuhanbatu | 2.06 | < 0.00000000000000001 |
| 4 | Nias() | 1.75 | 0.0000025 |

### Purely Spatial — 2021
| Cluster | Locations (Kab/Kota) | RR | p-value |
|---:|---|---:|---:|
| 1 | Binjai, Medan | 1.96 | < 0.00000000000000001 |
| 2 | Medan | 1.8 | < 0.00000000000000001 |
| 3 | Labuhanbatu | 2.49 | < 0.00000000000000001 |
| 4 | Binjai | 2.24 | < 0.00000000000000001 |

### Purely Spatial — 2022
| Cluster | Locations (Kab/Kota) | RR | p-value |
|---:|---|---:|---:|
| 1 | Binjai, Medan | 2.13 | < 0.00000000000000001 |
| 2 | Medan | 1.98 | < 0.00000000000000001 |
| 3 | Tanjungbalai, Asahan, Batubara, Pematangsiantar, Tebing Tinggi, Labuhanbatu | 1.67 | < 0.00000000000000001 |
| 4 | Binjai | 2.18 | < 0.00000000000000001 |

### Retrospective Space-Time — 2020–2022 (Top clusters)
| Cluster | Time frame | Locations (Kab/Kota) | RR | p-value |
|---:|---|---|---:|---:|
| 1 | 2022/1/1 to 2022/12/31 | Binjai, Kota Medan | 1.95 | 0.001 |
| 2 | 2020/1/1 to 2020/12/31 | Binjai, Kota Medan | 1.94 | 0.001 |
| 3 | 2020/1/1 to 2020/12/31 | Kabupaten Deli Serdang | 0.31 | 0.001 |
| 4 | 2022/1/1 to 2022/12/31 | Tanjungbalai, Kabupaten Asahan, Kabupaten Batu Bara, Pematangsiantar, Kota Tebing Tinggi, Kabupaten Labuhan Batu | 1.64 | 0.001 |
| 5 | 2021/1/1 to 2021/12/31 | Kota Sibolga, Kabupaten Tapanuli Tengah, Kabupaten Tapanuli Utara, Kabupaten Tapanuli Selatan, Kota Padangsidimpuan, Kabupaten Humbang Hasundutan, Kabupaten Toba, Kabupaten Samosir, Kabupaten Pakpak Bharat, Kabupaten Mandailing Natal, Kabupaten Simalungun, Kabupaten Padang Lawas | 0.6 | 0.001 |
| 6 | 2020/1/1 to 2020/12/31 | Kota Tebing Tinggi | 3.4 | 0.001 |
| 7 | 2020/1/1 to 2020/12/31 | Kabupaten Labuhan Batu | 2.05 | 0.001 |

**General pattern:** the **Medan–Binjai area** consistently appears as a **high-risk cluster** across multiple runs (purely spatial and space-time).

---

## How to Reproduce (High Level)

This repo includes **outputs + documentation**. To fully reproduce the SaTScan run, you need the **input files** (cases, population, coordinates) in SaTScan format.

### 1) Prepare SaTScan input files
Typical inputs for a Discrete Poisson model:

- **Case file** (`.cas`):  
  `location_id, time, cases`
- **Population file** (`.pop`):  
  `location_id, time, population`
- **Coordinates file** (`.geo`):  
  `location_id, latitude, longitude`

> `location_id` should consistently map to each Kabupaten/Kota.

### 2) Configure SaTScan
In SaTScan GUI:
- Analysis Type: **Purely Spatial** (run per year) or **Space-Time** (run 2020–2022)
- Probability Model: **Discrete Poisson**
- Scan for: **High rates** (and optionally low rates)
- Max spatial cluster size: **50%**
- For space-time: max temporal window **90%**

### 3) Run & export results
Export the result report as `.txt` (similar to the file provided in this repo).

---

## Notes
- All detailed cluster statistics (LLR, O/E, centroids, radius, etc.) are stored in the provided SaTScan output file:
  - `SaTScan_Output_NorthSumatra_2020-2022.txt`
- Maps/visuals and narrative interpretation are documented in the PDF report/poster.

---

## References
- SaTScan — spatial, temporal, and space-time scan statistics software (Kulldorff).
- Kulldorff, M. (1997). A spatial scan statistic. *Communications in Statistics: Theory and Methods*.
