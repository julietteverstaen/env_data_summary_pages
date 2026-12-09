---
layout: default
title: Limitations
---

# Limitations and interpretation

## Exposure is an index

The project describes exposure as a modeled index and a broad directional screening estimate. It is not a direct measurement of waves at the reef and is not a detailed nearshore wave simulation.

For structured-grid calculations, the method does not simulate refraction, diffraction, shoaling, or breaking at each reef. Bathymetry locates contour points; it does not transform the waves. Directional blocking is all-or-nothing and checks only the selected island's coastline.

An extra coastline mask can double-count sheltering already represented by a SWAN model. The same issue can affect the directional-mask alternative in CORA results.

## Source differences

WAVERYS, NOAA WW3 hindcast, PacIOOS global WW3, ERA5, SWAN, and CORA provide modeled height, period, and direction with different grids, definitions, and coverage. Comparisons between sources should use matching dates, windows, and coverage. Source agreement is exploratory model agreement, not validation against observations.

## Missing and partial data

Downloads do not guarantee usable records for every site or date. A missing value is not a calm condition and should not be interpreted as zero exposure. Incomplete years, including the current year in the documented results, should not be compared as though they were complete annual energy totals.

Same-month overlap is only a screening indicator. It does not prove availability on the exact survey date, valid values, site representativeness, or complete lookback windows.

## CORA coverage

CORA covers the Main Hawaiian Islands and the Northwestern Hawaiian Islands in the documented archive, but not Guam, the Marianas, or American Samoa. A nearby eligible positive-depth node is required. The documented maximum node distance is 0.5 km unless changed in the calculation settings.

## Known source limitations documented by the project

The pipeline notes document that:

- the July–September 2013 WW3 files have weaker validation because NOAA checksum sidecars were unavailable;
- WW3 Oahu and Kauai records before August 2015 are affected by a land-masked grid cell;
- nine surveyed islands have no bounding box in the documented setup: Stingray, Supply, Anatahan, Pathfinder, Arakane, Santa_Rosa, Lehua, Molokini, and Kaula.

