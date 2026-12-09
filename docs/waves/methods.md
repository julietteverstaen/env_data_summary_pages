---
layout: default
title: Methods and measures
---

# Methods and measures

## From waves to exposure

For each point, the workflow reads wave height, period, and incoming direction from the nearest available wave-data grid cell. Wave power increases with wave height squared and with period: if period stays the same, doubling wave height gives four times the power.

The project creates a wave swath by checking directions around the island. Directions are checked in 1-degree steps using lines extending 100 km. If a line crosses the selected island's coastline, that direction is blocked; otherwise it is open.

At each valid time step:

- power from an open direction contributes to exposure;
- power from a blocked direction contributes zero;
- missing wave data are excluded, not treated as calm conditions.

The wave swath is therefore part of the exposure calculation, rather than a separate quantity added afterward.

## Output measures

The main exposure variables are:

| Variable | Meaning |
|---|---|
| `mean_wave_power_kw_m` | Average offshore wave power before directional sheltering, in kilowatts per metre. |
| `mean_exposed_wave_power_kw_m` | Average power after applying the wave swath. Blocked waves contribute zero. |
| `q05_exposed_wave_power_kw_m` | 5th percentile of exposed wave power in the selected window. |
| `q95_exposed_wave_power_kw_m` | 95th percentile of exposed wave power in the selected window. |
| `sd_exposed_wave_power_kw_m` | Standard deviation of exposed wave power in the selected window. |
| `integrated_exposure_kwh_m` | Exposed power accumulated over the available time steps, in kilowatt-hours per metre. |
| `open_direction_fraction` | Fraction of valid wave records arriving from open directions. This is not the fraction of the compass that is open. |

The repository uses the lowercase spelling `mean_wave_power_kw_m`; `Mean_wave_power_kw_m` is not the output column spelling used by the scripts.

Other output fields include the number of valid records, the number of exposed records, and coverage. For annual contour results, coverage is measured against the expected number of source-cadence records in the calendar year.

## CORA measures

CORA results are labeled as power proxies. The primary CORA series uses valid height and period at the selected nearby node without applying a shoreline mask. The alternative multiplies power by the open-direction indicator. The alternative can double-count sheltering already represented by the nearshore model.

Neither CORA result is exact finite-depth wave-energy flux.

