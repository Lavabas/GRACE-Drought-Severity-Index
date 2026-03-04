# GRACE-Based Groundwater & Drought Severity Analysis over Australia (2003–2024)
## Overview

This project analyzes terrestrial water storage anomalies over Australia using NASA GRACE satellite data. The goal is to derive a standardized drought severity index from GRACE liquid water equivalent (LWE) thickness and visualize annual drought patterns from 2003 to 2024.

GRACE provides mass change observations that reflect variations in groundwater, soil moisture, and surface water storage. By standardizing these anomalies, this workflow classifies hydrological wet and dry conditions across Australia at annual resolution.


## Datasets Used
1️⃣ GRACE Mascon Data
- Dataset: NASA/GRACE/MASS_GRIDS_V04/MASCON_CRI
- Variable Used: lwe_thickness (Liquid Water Equivalent Thickness)
- Period: 2003–2024
- Resolution: ~1° (~100 km)

This dataset captures large-scale terrestrial water storage changes.

2️⃣ Country Boundary
- Dataset: USDOS/LSIB_SIMPLE/2017

Used to extract Australia's national boundary for clipping GRACE data.


## Tools & Libraries
1. Google Earth Engine (GEE)
2. geemap
3. xee (Earth Engine ↔ xarray bridge)
4. xarray
5. NumPy
6. Matplotlib

## Methodology
1. Extract Australia boundary from LSIB dataset.
2. Filter GRACE data (2003–2024) and clip to Australia.
3. Convert Earth Engine ImageCollection to xarray dataset.
4. Compute:
- Long-term mean
- Standard deviation
5. Standardize anomalies:
  <img width="216" height="77" alt="image" src="https://github.com/user-attachments/assets/66116f96-83ca-44b8-b81a-9ec4dfa2275c" />

6. Classify drought/wetness severity using threshold categories.
7. Aggregate to annual median values.
8. Visualize yearly drought maps (2003–2024).

### Annual drought severity maps (2003–2024) showing standardized terrestrial water storage conditions across Australia
<img width="2215" height="889" alt="image" src="https://github.com/user-attachments/assets/baf1ac2d-ac9c-4cdd-b938-0cc70b876e85" />

## Color scale interpretation:
- 🔵 Blue tones → Wet conditions (positive water storage anomalies)
- 🟢 Green → Near normal
- 🟠 Orange/Red → Dry conditions (negative water storage anomalies)

## Key Observations
1. 2003–2009: Moderate spatial variability, with localized dry conditions in western and southeastern Australia.
2. 2011–2013: Strong wet signal (blue) across large parts of eastern and central Australia, corresponding to major flood events during the La Niña period.
3. 2014–2016: Transition toward near-normal conditions.
4. 2017–2019: Increasing dryness across eastern and southern Australia.
5. 2019: Widespread severe dryness, consistent with Australia's extreme drought and bushfire period.
6. 2020–2022: Partial recovery with mixed wet/dry patterns.
7. 2023–2024: Spatially heterogeneous conditions, with localized severe dry and wet pockets.

- Overall, the maps clearly capture Australia's major hydrological extremes over the past two decades, including wet La Niña phases and severe drought periods.

## Notes & Limitations
1. GRACE resolution (~1°) is coarse and not suitable for local-scale drought analysis.
2. GRACE measures total water storage, not groundwater alone.
3. Standardization assumes stationarity in long-term mean and variance.
4. Annual median aggregation may smooth extreme short-term drought events.
5. Classification thresholds are statistical and may not directly represent agricultural drought categories.

