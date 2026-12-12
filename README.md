# Mapping Burn Scars & Pre-Fire Land Cover: 2025 Palisades & Eaton Fires in Los Angeles County, California
**Author**: [Roshan Andres Nair](https://github.com/roshananair)
**[MEDS Portfolio](https://roshananair.github.io/posts.html)**

In January of 2025, the Santa Ana winds drove the Palisades Fire in the Santa Monica Mountains and the Eaton Fire in the San Gabriel Mountain foothills, as they crossed the wildland-urban interface in Los Angeles. More than 37,000 acres burned, 16,000 structures were destroyed, and 31 confirmed deaths were reported from both fires (County of Los Angeles, 2025). This repository contains a Python workflow that combines cloud-hosted spatial APIs with multi-spectral imagery to 1) Quantify the pre-fire land cover by calculating acreage and proportional breakdown of land cover classes burned within each fires' perimeter using Sentinel-2 land cover data, and 2) Isolate Palisades and Eaton fire burn scars by generating false colour Landsat 8 composite images to highlight the contrast between the burned areas, healhty vegetation, and urban infrastructure.


## Repository Contents
 - la-fires-2025/
    - data/
       - ca_state_boundary/                       | US Census TIGER/Line California boundary shapefile
       - Eaton_Perimeter_20250121/                | CAL FIRE Eaton Fire boundary shapefile
       - Palisades_Perimeter_20250121/            | CAL FIRE Palisades Fire boundary shapefile
       - io-lulc-9-class-labels.csv               | Land cover class codes and labels
       - landsat8-2025-02-23-palisades-eaton.nc   | Post-fire Landsat 8 surface reflectance scene
    - la_fires_2025.qmd                           | Quarto analysis & narrative document
    - README.md                                   | Project information

## Data Accesibility
1. **Palisades & Eaton Fire Perimeters**: California Historic Fire Perimeters (Sublayer 1) accessed via CAL FIRE's public ArcGIS REST API, queried at runtime.
2. **Pre-Fire (2023) Land Cover**: Accessed using pystac_client from the Microsoft Planetary Computer STAC API at runtime.
3. **California Boundary**: U.S. Census Bureau TIGER/Line California state boundary shapefile.
4. **Land Use / Land Cover Classes**: Exracted from the STAC items metadata (Impact Observatory, Microsoft & Esri, Microsoft Planetary Computer, 10m Annual Land Use Land Cover (9-class) V2,)
5. **Landsat 8 Surface Reflectance**: Retrieved from the Microsoft Planetary COmputer data catalogue and clipped to the area surrounding the fire perimeters.

## References
1. California Department of Forestry and Fire Protection (CAL FIRE), Fire and Resource Assessment Program (FRAP). (2026). Recent Large Fire Perimeters (GT 5000 acres) [Sublayer 1], in California Historical Fire Perimeters (Version Firep25_1) [Data set]. ArcGIS Online. https://www.arcgis.com/home/item.html?id=c3c10388e3b24cec8a954ba10458039d&sublayer=1
2. County of Los Angeles. (2025). Key facts about the Eaton and Palisades fires [Fact sheet]. https://file.lacounty.gov/SDSInter/lac/1199046_Eaton_Palisades_Fires_Anniversary_Fact_Sheet.pdf
3. Earth Resources Observation and Science (EROS) Center. (2020). Landsat 8-9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2 [Data set]. U.S. Geological Survey. https://doi.org/10.5066/P9OGBGM6
4. Impact Observatory, Microsoft, & Esri. (2024). 10m Annual Land Use Land Cover (9-class), Version 2 (2023) [Data set]. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/io-lulc-annual-v02
5. U.S. Census Bureau. (2016). TIGER/Line Shapefiles: State and Equivalent (California) [Data set]. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2016.html#list-tab-790442341