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
| PacIOOS SWAN | Regional nearshore SWAN model | Approximately 500 m; regional hindcast/forecast. |
| NOAA CORA PAC | Unstructured nearshore SWAN hindcast | Variable mesh spacing; hourly; 1979–2025 in the source reference. |

![Wave survey coverage](assets/wave_survey_coverage_combined.png)


## Storage

Raw wave files are large and are stored outside the repository in a [shared mounted bucket datadownload/waves folder](https://console.cloud.google.com/storage/browser/nmfs-pifsc-esd-center-share;tab=objects?forceOnBucketsSortingFiltering=true&project=ggn-nmfs-pi-infra-1&prefix=&forceOnObjectsSortingFiltering=false&rapt=AEjHL4Ox4uVB58nHIiFQHPo85AqGR7trxeqznniKJu-_R-hMv9isYtK8Y8VWSMSG84Z7yKyrIzvhHZIyUApE7nqfztC-j7NtM4B4KoiYrG4tucy11YnESgA) at `nmfs-pifsc-esd-center-share/Environmental_Data_Summary/island/data_download/waves`. Analytical outputs remain in the repository. Wave timeseries and wave exposure outputs for NCRMP sites only are also located in the [shared mounted bucket outputs/waves folder](https://console.cloud.google.com/storage/browser/nmfs-pifsc-esd-center-share/Environmental_Data_Summary/island/outputs/waves?pageState=(%22StorageObjectListTable%22:(%22f%22:%22%255B%255D%22))&forceOnBucketsSortingFiltering=true&project=ggn-nmfs-pi-infra-1).


## Coverage is not validity

A downloaded file or a same-month overlap between a survey and a source does not prove that valid wave values exist for the exact survey date, site, or complete lookback window. The matching QA files record missing and partial results and should be checked before interpreting or comparing estimates.

