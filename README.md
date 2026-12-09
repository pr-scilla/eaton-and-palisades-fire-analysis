# Eaton and Palisades Fires: Fire Scars and Social Considerations
## Visualizing landscape fire scars and social factors in areas impacted by the 2025 Eaton and Palisades fires

![A firefighter battling the Eaton Fire](eaton_fire.png)
*A firefighter battling the Eaton Fire, January 2025. Image credit: [People](https://people.com/eaton-and-palisades-wildfires-are-fully-contained-authorities-8780189)*

## About

The January 2025 Eaton and Palisades fires consumed more than 38,000 acres of Los Angeles County [(Cal OES News, 2026)](#references-and-data-sources). Tens of thousands of residents were displaced, thousands of structures were destroyed, and large areas of the foothills and coast sustained severe damage. Wildfire impacts extend far beyond the initial blaze, with social factors shaping how and when communities evacuate and recover.

This analysis explores environmental and social impacts of the 2025 Eaton and Palisades fires through data exploration, visualization of fire scars in true color and false color imagery, and exploration of social factors within the fire perimeters. The analysis is separated into two parts:

**Part 1: Visualizing Eaton and Palisades Fire Scars In True Color and False Color Imagery:** 

The `false-color-analysis.ipynb` notebook uses fire perimeter data [(County of Los Angeles Open Data, 2026)](#references-and-data-sources) and Landsat 8 satellite surface reflectance data [(Microsoft Planetary Computer, 2025)](#references-and-data-sources) to visualize the areas impacted by the Eaton and Palisades fires in true and false color imagery.

**Part 2: Comparing Percentage of Residents Experiencing Poverty In the Eaton and Palisades Fire Areas:** 

The `social-dimensions-analysis.ipynb` notebook uses fire perimeter data [(County of Los Angeles Open Data, 2026)](#references-and-data-sources) and Environmental Justice Index (EJI) data [(Centers for Disease Control and Prevention and Agency for Toxic Substances and Disease Registry, 2024)](#references-and-data-sources) to visually compare the percentile rank of the percentage of residents below the 200% poverty line across the fire areas.

The analysis contained in this repository is presented in a blog post on my personal website: https://pr-scilla.github.io/posts/2026-12-02-eds220-final/

## Repository Structure:

```{python}
eaton-palisades-fire-analysis
└─── README.md
└─── false-color-analysis.ipynb              # notebook containing Part 1 analysis code
└─── social-dimensions-analysis.ipynb        # notebook containing Part 2 analysis code
└─── eaton_fire.png                          # Eaton fire image 
└───.gitignore
     └───data                                # folder containing data files for analysis
         └─── Eaton_Perimeter_20250121
         |   └─── Eaton_Perimeter_20250121 shapefile
         └─── Palisades_Perimeter_20250121
         |   └─── Palisades_Perimeter_20250121 shapefile
         └─── landsat8-2025-02-23-palisades-eaton.nc
         └─── EJI_2024_California_GDB
              └─── EJI_2024_California
                   └─── EJI_2024_California.gdb
                   └─── EJI_DATADICTIONARY_2024.csv
```
## Data Access

Landsat Collection 2 Level-2 atmospherically corrected surface reflectance data (collected by the Landsat 8 satellite) were prepared by the EDS 220 instructing team and downloaded with permission from the [course shared data Google Drive](https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP) on the [EDS 220 Assignment 4 page](https://meds-eds-220.github.io/MEDS-eds-220-course/assignments/assignment4-palisades-eaton-fires.html#ref-bennett_politics_2022). The `landsat8-2025-02-23-palisades-eaton.nc` file was saved locally to the `data` folder within the eaton-palisades-fire-analysis repository.

Eaton and Palisades fire perimeter data were downloaded from the [County of Los Angeles Open Data website](https://data.lacounty.gov/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about) and saved locally to the `data` folder within the eaton-palisades-fire-analysis repository. 

The 2024 Environmental Justice Index (EJI) data and data dictionary .csv were downloaded from the Agency for Toxic Substances and Disease Registry EJI Data Download page [(Centers for Disease Control and Prevention and Agency for Toxic Substances and Disease Registry, 2024)](#references-and-data-sources). To download the appropriate data folder, select 2024 from the Year dropdown, California from the Geography dropdown, and select Geodatabase as the File Type. The `EJI_2024_California_GDB` folder was saved locally to the `data` folder within the eaton-palisades-fire-analysis repository.

## Contributors

Author: [Priscilla Pierce](https://github.com/pr-scilla)

## References and Data Sources

[EDS 220: Working with Environmental Datasets](https://meds-eds-220.github.io/MEDS-eds-220-course/) Instructor: Carmen Galaz García

Cal OES News. 2026. A Year After the LA Fires: Pacific Palisades and Altadena Communities Recover. January 7. https://www.news.caloes.ca.gov/a-year-after-the-la-fires-pacific-palisades-and-altadena-communities-recover/.

Centers for Disease Control and Prevention and Agency for Toxic Substances and Disease Registry. 2024. “2024 Environmental Justice Index.” https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html.

County of Los Angeles Open Data. 2026. “Eaton_perimeter_20250121 and Palisades_perimieter_20250121.” https://data.lacounty.gov/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about.

Microsoft Planetary Computer. 2025. “Landsat Collection 2 Level-2 Atmospherically Corrected Surface Reflectance Data.” https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2.