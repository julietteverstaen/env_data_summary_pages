---
layout: default
title: Results and outputs
---

# Results and outputs

The project stores outputs in separate folders for wave-condition summaries, exposure, comparisons, and coverage.

## Coverage overview

The figure below combines the documented coverage and survey-overlap views. It shows downloaded-history coverage, survey visits and potential same-month matches, and source-by-unit/year coverage views. Potential overlap is a screening indicator; it does not prove valid values or complete extraction windows.

![Wave data coverage and potential SurveyMaster overlap](assets/plots/wave_survey_coverage_combined.png)

## Spatial exposure outputs

The project produces separate spatial products for contour points and survey locations. The examples below are from the documented WAVERYS outputs for Oahu.

**Annual exposure at 15 m contour points**

![WAVERYS annual contour exposure for Oahu](assets/plots/contour_waverys_oahu.png)

**Mean exposure at survey locations**

![WAVERYS mean survey-site exposure for Oahu](assets/plots/survey_exposure_waverys_oahu_mean.png)

The contour product summarizes alternative target points by year. The survey-site product summarizes exposure over survey-visit lookback windows. Matching QA tables should be reviewed for both products.

## Annual contour trend

This plot summarizes the annual contour exposure output across the documented contour results.

![WAVERYS annual contour exposure time series](assets/plots/contour_waverys_annual_timeseries.png)

```text
outputs/
  data/
    wave_timeseries/          Wave summaries and merged tables
    wave_exposure/
      survey_visits/          Survey exposure, QA, and manifests
      contour/                Contour exposure, QA, and manifests
    comparisons/              Comparison tables
    coverage/                 Coverage and survey-overlap tables
  plots/
    wave_timeseries/
    wave_exposure/
      islands/<island>/        Survey, contour, and geometry maps
      summary/                 Summaries, including single-island summaries
    comparisons/
    coverage/
```

## Results described in the repository snapshot

The repository's wave-exposure output guide describes:

- WAVERYS survey exposure for 9,787 deduplicated visits across 44 survey units and 13 windows.
- WAVERYS annual contour results for 2,145 points in Guam, Hawaii, and Oahu for 2000–2026; 2026 has incomplete annual coverage.
- WW3 survey exposure for 9,787 deduplicated visits and 13 date-based lookback windows, with missing and partial windows.
- CORA Oahu survey results for 450 visits, with a primary modeled power proxy and a directional-mask sensitivity alternative.
- ERA5 contour and survey-exposure outputs, including missing files and partial or out-of-range windows.

These counts and descriptions refer to the outputs documented in the repository snapshot. They are not a claim that every source covers every site, date, or window.

## Quality assurance

Exposure results have matching QA tables. The QA records statuses and coverage, including cases with no local wave files, dates outside a source record, invalid source values, incomplete windows, or points without a nearby CORA node.

Missing estimates are not zero exposure. Partial windows and partial years are not complete windows or complete annual energy totals.

