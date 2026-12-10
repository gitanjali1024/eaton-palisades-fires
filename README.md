# Seeing the Scars: False Color and Land Cover Analysis of the 2025 Eaton and Palisades Fires

## Purpose

In January 2025, the Eaton and Palisades fires burned more than 37,000 acres in Los Angeles County and destroyed thousands of homes. This repository looks at both fires from space and asks two questions: where did they burn, and what kind of land did they burn through?

The analysis has two parts:

- **Part 1: Visualizing fire scars with false color imagery.** Landsat 8 imagery from February 2025 is shown in true color and in false color (shortwave infrared, near-infrared and red), and the official fire perimeters are overlaid to show how closely the burn scars match them.
- **Part 2: Land cover statistics within the fire perimeters.** A 2023 land cover map from the Microsoft Planetary Computer is clipped to the Eaton and Palisades perimeters to calculate and compare the area and percentage of each land cover class (such as rangeland, trees and built area) inside each fire. Classes covering less than 1% of a perimeter are left out of the final comparison.

## Repository structure

```
eds220-hwk4/
├── README.md
├── .gitignore
├── fire-scars-land-cover.ipynb   
└── data/                              
    ├── Eaton_Perimeter_20250121/      
    ├── Palisades_Perimieter_20250121/ 
    ├── landsat8-2025-02-23-palisades-eaton.nc  
    ├── ca_state_boundary/             
    └── io-lulc-9-class-labels.csv     
```

## Data access

| Dataset | Where it lives | How to get it |
|---|---|---|
| Eaton and Palisades fire perimeters | LA County ArcGIS Hub | Download the shapefiles from [Palisades and Eaton Dissolved Fire Perimeters (2025)](https://egis-lacounty.hub.arcgis.com/datasets/lacounty::palisades-and-eaton-dissolved-fire-perimeters-2025) and place each folder in `data/`. |
| Landsat 8 surface reflectance (`landsat8-2025-02-23-palisades-eaton.nc`) | EDS 220 course data | A pre-processed subset of [Landsat Collection 2 Level-2](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2) from February 23, 2025, provided with the course materials. Place the file in `data/`. |
| California state boundary | EDS 220 course data | Provided with the course materials. Place the `ca_state_boundary` folder in `data/`. |
| Land cover class labels (`io-lulc-9-class-labels.csv`) | EDS 220 course data | Provided with the course materials. Place the file in `data/`. |
| Impact Observatory 10 m Annual Land Use Land Cover, 2023 | Microsoft Planetary Computer | Accessed directly in the notebook through the [STAC API](https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02). No account or download needed. |

To run the analysis, install `numpy`, `pandas`, `matplotlib`, `geopandas`, `xarray`, `rioxarray`, `shapely`, `pystac-client` and `planetary-computer`, then run `fire-scars-land-cover.ipynb` from top to bottom.

## References

Earth Resources Observation and Science (EROS) Center. (2020). *Landsat 8-9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2* [Data set]. U.S. Geological Survey. https://doi.org/10.5066/P9OGBGM6

Fassnacht, F. E., Schmidt-Riese, E., Kattenborn, T., & Hernández, J. (2021). Explaining Sentinel 2-based dNBR and RdNBR variability with reference data from the bird's eye (UAS) perspective. *International Journal of Applied Earth Observation and Geoinformation, 95*, 102262. https://doi.org/10.1016/j.jag.2020.102262

Impact Observatory. (n.d.). *10m Annual Land Use Land Cover (9-class) V2* [Data set]. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02

Los Angeles County. (2025). *Palisades and Eaton dissolved fire perimeters (2025)* [Data set]. Los Angeles County Enterprise GIS. https://egis-lacounty.hub.arcgis.com/datasets/lacounty::palisades-and-eaton-dissolved-fire-perimeters-2025

Microsoft. (n.d.). *Landsat Collection 2 Level-2* [Data set]. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2

## Acknowledgements

This project was completed for [EDS 220: Working with Environmental Datasets](https://meds-eds-220.github.io/MEDS-eds-220-course/), taught by Carmen Galaz García in the [Master of Environmental Data Science](https://bren.ucsb.edu/masters-programs/master-environmental-data-science) program at the Bren School of Environmental Science & Management, UC Santa Barbara. The code is based on exercises from the course.