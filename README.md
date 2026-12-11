# Visualizing Fire Scars and Affected Communities from the 2025 Eaton and Palisades Fires
---

* **Author:** Amapola Garcia
* **Date:** December 11, 2026
* **Course Title:** [EDS 220 - Working with Environmental Datasets](https://bren.ucsb.edu/courses/eds-220)
* **Program:** [UCSB Master of Environmental Data Science](https://bren.ucsb.edu/masters-programs/master-environmental-data-science)
* **Term:** Fall 2026
* **Blog post:** [Mapping the Eaton and Palisades Fires](https://amapolaa.github.io/posts/eaton-palisades-fire/)

![Damage from the Palisades fire](figures/Palisades_Playa_Vista-1.png)

*Damage from the Palisades fire, January 2025. Image: [Crosstown LA](https://xtown.la/2025/01/15/damage-measure-palisades-eaton-fires/).*

## About
In January 2025, the Eaton and Palisades fires affected several regions within Los Angeles County, resulting in property damage and resident displacement. I aimed to assess the visibility of burn scars in satellite imagery and to better understand the characteristics of communities where census tracts intersected with the fire perimeters.

To achieve this, I utilized Landsat imagery for mapping burn scars and applied the Environmental Justice Index (EJI) to examine community conditions. The initial analysis focuses on landscape changes, while the subsequent analysis provides context regarding the affected populations.

This repository contains two notebooks:

1. **`visualize-fire-scars.ipynb`** uses Landsat 8 imagery and fire perimeter data to create true-color and false-color images of the Eaton and Palisades fires, then maps the fire perimeters over the false-color image.

2. **`eji-analysis.ipynb`** uses the CDC/ATSDR Environmental Justice Index to find the census tracts inside each fire perimeter and compare the percentage of residents who identify as a racial or ethnic minority (`E_MINRTY`) in the two fire areas.


## Highlights of the Analysis
- Restored the CRS information for the Landsat dataset with `rioxarray`
- Created true-color and false-color Landsat images and mapped both fire perimeters over the false-color image
- Used `gpd.sjoin()` and `gpd.clip()` to find the census tracts inside each fire perimeter
- Mapped the percentage of minority residents in both fire areas with a shared color scale and a `contextily` basemap

## Data
**Landsat imagery: Landsat Collection 2 Level-2**
A collection of bands (**red, green, blue, near-infrared, and shortwave infrared**) available in the EDS 220 course shared data folder. It contains Landsat 8 surface reflectance bands and was retrieved from the [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2).

- `landsat8-2025-02-23-palisades-eaton.nc`
  
**Fire perimeters for the Eaton and Palisades fires:**
The Eaton and Palisades fire perimeters were downloaded from [Los Angeles County Enterprise GIS](https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about) as separate shapefile datasets.

- `Eaton_Perimeter_20250121`
- `Palisades_Perimieter_20250121`

**Environmental Justice Index (EJI):**
The 2024 California EJI geodatabase and data dictionary were downloaded from the [CDC and ATSDR](https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html). Each row is a census tract.

- `EJI_2024_California`

The data files are not stored in this repository because of their size. To run the notebooks, add them to a `data/` folder as shown below.

## Repository Structure

```bash
Eaton-Palisades-Fire
├── README.md
├── .gitignore
├── LICENSE
├── figures
│   └── Palisades_Playa_Vista-1.png
├── notebooks
│   ├── visualize-fire-scars.ipynb   # Part 1: false-color images and fire perimeters
│   └── eji-analysis.ipynb           # Part 2: EJI census tracts within the fire perimeters
└── data                              # Not tracked by git
    ├── landsat8-2025-02-23-palisades-eaton.nc
    ├── Eaton_Perimeter_20250121
    ├── Palisades_Perimieter_20250121
    └── EJI_2024_California
```

## References
Centers for Disease Control and Prevention, & Agency for Toxic Substances and Disease Registry. (2024). *2024 Environmental Justice Index* [Data set]. https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html

Crosstown LA. (2025, January 15). *Damage from the Palisades and Eaton fires* [Image]. https://xtown.la/2025/01/15/damage-measure-palisades-eaton-fires/

Earth Resources Observation and Science (EROS) Center. (2020). *Landsat 8–9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2* [Data set]. U.S. Geological Survey. https://doi.org/10.5066/P9OGBGM6

Galaz García, C. (2026). *EDS 220: Working with environmental datasets* [Course materials]. Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/

Los Angeles County Enterprise GIS. (2025). *Palisades and Eaton dissolved fire perimeters (2025)* [Data set]. https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about