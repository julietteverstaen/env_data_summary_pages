---
layout: default
title: Workflow
---

# Workflow

The numbered scripts are intended to be run from the project root, in order where applicable. Downloads and exposure calculations run on the workstation; completed results are synchronized to the laptop for plotting and analysis.

## Numbered steps

| Step | Purpose |
|---|---|
| 1 | Review survey locations and create or review download bounding boxes. |
| 2 | Select wave sources and download wave data. |
| 3 | Summarize structured-grid wave height, period, and direction at survey sites. CORA uses a separate extractor. |
| 4 | Merge selected wave-condition summaries with the original survey data. |
| 5 | Plot merged wave-condition summaries and, optionally, saved survey exposure. |
| 6 | Prepare points along the 15 m depth contour and calculate annual exposure at those points. |
| 7 | Calculate exposure at survey locations over date-based lookback windows. |
| 8 | Plot saved contour and survey-site exposure results. |
| 9 | Calculate CORA survey and contour wave-power proxies. |
| 10 | Plot saved CORA results. |

## Survey-site exposure

Step 7 calculates exposure for survey visits rather than points along the 15 m contour. EDS mode uses date-based lookback windows. The optional pilot mode uses assumed 10:00 and 14:00 UTC times for each survey day; these are not measured survey times.

The EDS calculation writes one row per visit and QA information by visit and window. The available windows are date-based windows including 12-hour, daily, weekly, monthly, yearly, multi-year, and all-available-history windows. The all-available-history window can start at different dates for different sources.

## Contour exposure

Step 6 places points along the 15 m depth contour, approximately every 500 m by default. It uses bathymetry to locate the contour and a coastline to determine which incoming directions are blocked. The contour calculation summarizes exposure by year.

## CORA calculations

CORA is handled by separate scripts. It uses nearby positive-depth nodes from an unstructured nearshore SWAN archive rather than the regular grids used in Steps 6 and 7. A nearby eligible node is required. The primary CORA result is a nearby modeled power proxy without an added directional mask. The directional-mask result is a sensitivity alternative.

## Datasets and site selections

The scripts support the `SurveyMaster` and `Mariana` dataset selections. Mariana outputs use a `mariana_` filename prefix. Survey and contour tables can cover multiple islands and remain intact.

