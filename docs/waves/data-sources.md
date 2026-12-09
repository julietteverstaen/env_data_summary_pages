---
layout: default
title: Data sources
---

# Data sources

The project documents the following modeled wave sources. The sources have different grids, definitions, and coverage, so their outputs are not automatically interchangeable.

| Source | Description in the project | Resolution or period documented |
|---|---|---|
| Copernicus WAVERYS | Global wave reanalysis | Approximately 0.2 degrees; 3-hourly; 1980-present. |
| NOAA WW3 hindcast | NOAA multi_1 glo_30m hindcast | Approximately 0.5 degrees; February 2005–May 2019 in the documented workstation run. |
| PacIOOS global WW3 | Global WW3 source listed among the supported sources | The project uses it as a selectable wave source. |
| ERA5 waves | Global reanalysis | Approximately 0.25–0.36 degrees; hourly; 1979-present in the source reference. |
| PacIOOS Guam SWAN | Regional nearshore SWAN model | Approximately 500 m; regional hindcast/forecast. |
| NOAA CORA PAC | Unstructured nearshore SWAN hindcast | Variable mesh spacing; hourly; 1979–2025 in the source reference. |

The source reference also lists Copernicus operational waves, NOAA WW3 ERDDAP, NOAA NOMADS WW3, NOAA Wave Ensemble Reforecast, CAWCR Pacific hindcast, TEAMER Guam SWAN, the PNNL Mariana Islands hindcast, and the DOE/NREL wave hindcast.

## Storage

Raw wave files are large and are stored outside the repository in a shared mounted bucket. Analytical outputs remain in the repository. The scripts can use an alternative wave-data root through `EDS_WAVE_DIR` or explicit command-line options.

## Coverage is not validity

A downloaded file or a same-month overlap between a survey and a source does not prove that valid wave values exist for the exact survey date, site, or complete lookback window. The matching QA files record missing and partial results and should be checked before interpreting or comparing estimates.

