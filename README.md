# Comparing Stationary and Non-Stationary Soil Moisture Conditions for Future Drought Monitoring in the Colorado River Basin

This repository contains the analysis code, basin boundary shapefiles, software environment file, and summary output tables used to reproduce all figures and tables in:

> Hozven, F., Persad, G., Stevenson, S., Pfleger, C., & Touma, D. (2026). *Comparing Stationary and Non-Stationary Soil Moisture Conditions for Future Drought Monitoring in the Colorado River Basin*. [Journal Name].

## Repository Contents

* `Final_Figures.ipynb` — Main Jupyter notebook containing all analysis and plotting code used to generate Figures 1–3, supplemental figures, and summary tables.
* `Colorado_Shapefiles/` — U.S. Geological Survey Watershed Boundary Dataset shapefiles for the Colorado River Basin (Hydrologic Regions 14 and 15).
* `environment.yml` — Conda environment specification listing the Python packages used in this study (`xarray`, `NumPy`, `SciPy`, `GeoPandas`, `regionmask`, `Shapely`, `Cartopy`, `Matplotlib`, and `seaborn`).
* `supp_climate_penalty_table.csv`, `supp_table_key_statistics.csv`, `supp_table_penalty_by_period.csv` — Processed summary tables referenced in the manuscript.

## Data Sources

Raw climate model and reanalysis files are not stored in this repository due to their size. They can be downloaded from their official repositories:

1. **CESM2 Large Ensemble (CESM2-LE)** — Top-10-cm volumetric surface soil moisture (first 50 members under historical and SSP3-7.0 forcings; 1850–2100).  
   Available at the NSF NCAR Geoscience Data Exchange: https://doi.org/10.26024/kgmp-c556 (Danabasoglu et al., 2020; Rodgers et al., 2021).
2. **ERA5-Land Monthly Averaged Reanalysis** — Surface soil moisture used for model validation.  
   Available at the Copernicus Climate Change Service (C3S) Climate Data Store: https://doi.org/10.24381/cds.68d2bb30 (Copernicus Climate Change Service, 2019; Muñoz-Sabater et al., 2021).  
   *Contains modified Copernicus Climate Change Service information 2026. Neither the European Commission nor ECMWF is responsible for any use that may be made of the Copernicus information or data it contains.*
3. **Colorado River Basin Boundaries** — Included in `Colorado_Shapefiles/` and originally sourced from the USGS Watershed Boundary Dataset via The National Map: https://hydro.nationalmap.gov/arcgis/rest/services/wbd/MapServer (U.S. Geological Survey, 2022).

## How to Reproduce

1. Clone this repository:
   ```bash
   git clone [https://github.com/fhozven-source/Project_1.git](https://github.com/fhozven-source/Project_1.git)
   cd Project_1
