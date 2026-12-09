---
layout: default
title: Wave conditions and exposure at coral reef survey sites
---

# Wave conditions and exposure at coral reef survey sites

This project summarizes modeled historical waves at National Coral Reef Monitoring Program (NCRMP) survey locations. It also estimates wave exposure at survey sites and at alternative points along the 15 m depth contour.

These are modeled indices, not direct measurements of waves at the reef.

## What the project produces

The workflow has two related products:

1. **Wave-condition summaries** describe wave height, period, and direction over time windows ending on survey dates.
2. **Wave-exposure summaries** estimate wave power after applying a directional coastline mask. Exposure is calculated for survey visits and for points along the 15 m depth contour.

The wave-condition summaries and exposure calculations are separate products. A table containing wave conditions is not necessarily an exposure table.

## Start here

- [Workflow](workflow.html): what each numbered step does.
- [Methods and measures](methods.html): how wave power and exposure are calculated, and what the output variables mean.
- [Data sources](data-sources.html): the modeled wave sources used or documented by the project.
- [Results and outputs](results.html): the output organization and the results described in the project files.
- [Limitations](limitations.html): coverage, interpretation, and known limitations.

## Main interpretation

For structured grids, the exposure calculation uses a deep-water wave-power approximation and a coastline mask for incoming directions. It does not simulate refraction, diffraction, shoaling, or breaking at each reef. The result is a broad directional screening estimate, not a detailed nearshore wave simulation or a measurement of actual energy at 15 m depth.

