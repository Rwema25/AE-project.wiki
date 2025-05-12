 # 1. AgMIP-GGCMI Crop Calendar

*This crop calendar is a foundational input for global crop modeling, enabling harmonized and reproducible assessments of climate change impacts on agriculture.*
## Overview

| Attribute            | Description |
|----------------------|-------------|
| **Short Description** | The AgMIP-GGCMI Crop Calendar is a global dataset providing multi-year average planting (sowing) and maturity (harvest) dates for 18 major crops, distinguishing between rainfed and irrigated systems, at 0.5° spatial resolution. It is a composite product merging various observational data sources and is designed to support harmonized crop modeling and climate impact assessments. |
| **Provider/Source**  | AgMIP (Agricultural Model Intercomparison and Improvement Project) and GGCMI (Global Gridded Crop Model Intercomparison), led by institutions including NASA GISS, Potsdam Institute for Climate Impact Research, University of Minnesota, and University of Goettingen. |
| **Homepage/Link**    | [Zenodo Dataset](https://doi.org/10.5281/zenodo.5062513) |
| **License/Terms of Use** | Open for research and non-commercial use; cite original sources as appropriate. |
| **Spatial Coverage** | Global, 0.5° x 0.5° land grid cells. |
| **Temporal Coverage** | Multi-year average (static growing periods; no interannual variability). |
| **Spatial Resolution** | 0.5° x 0.5° latitude/longitude. |
| **Temporal Resolution** | One growing season per crop per grid cell (with exceptions for wheat and rice). |
| **Key Variables** | Planting day of year (DOY), maturity (harvest) day of year (DOY) for 18 crops, with separate values for rainfed and irrigated systems. |
| **18 crops covered** | The 18 crops covered in the AgMIP-GGCMI Crop Calendar are: 1. Maize, 2. Wheat (including winter and spring wheat), 3. Rice (including two main growing seasons), 4. Soybean, 5. Barley, 6. Millet, 7. Rapeseed, 8. Rye, 9. Sorghum, 10. Sugar beet, 11. Sugar cane, 12. Cotton, 13. Cassava, 14. Groundnut, 15. Field pea, 16. Sunflower, 17. Dry bean, 18. Potato. |
## Data Access and Format

| Attribute            | Description |
|----------------------|-------------|
| **Access Methods**   | Download from [Zenodo](https://doi.org/10.5281/zenodo.5062513); source code and tools available on [GitHub](https://github.com/AgMIP-GGCMI/cropCalendars). |
| **Data Formats**     | NetCDF (.nc), CSV, and R data objects. |
| **Data Organization**| Organized by crop, grid cell, and management system (rainfed/irrigated); one growing season per crop/cell, except for wheat and rice (multiple seasons). |
| **Potential Challenges** | Static averages only; no crop rotations or interannual variability; gap-filling and spatial extrapolation in areas lacking observations. |

## Technical Details

| Attribute            | Description |
|----------------------|-------------|
| **File Naming Conventions** | Typically includes crop name, management system, and phase (e.g., `maize_rainfed_phase3.nc`). |
| **Variable Names & Units** | Planting_day (DOY), Maturity_day (DOY); units are day of year (1–365/366). |
| **Coordinate Systems** | Latitude and longitude in WGS 84 datum; grid cell centers. |
| **Data Processing** | Composite of multiple observational sources; spatial extrapolation and gap-filling for uncultivated or missing areas; only a single season per crop/cell except for wheat and rice. |
| **Handling Missing Data** | Gap-filled using best available sources; uncultivated areas extrapolated. |

## API Information

| API Availability | Description |
|------------------|-------------|
| **Direct API**   | No direct API. |
| **Programmatic Access** | Data and scripts available for download and batch processing via [Zenodo](https://doi.org/10.5281/zenodo.5062513) and [GitHub](https://github.com/AgMIP-GGCMI/cropCalendars); R scripts provided for simulation and adaptation of crop calendars. |

## Relevance for Agroecological Research

| Application/Strength/Limitation | Description                            |
|---------------------------------|----------------------------------------|
| Potential Applications| <br> - Calibration of crop model phenology (e.g., heat unit/PHU requirements) <br> - Harmonization of growing periods for multi-model crop simulations and climate impact studies <br> - Assessment of climate change impacts on crop timing and yields at regional to global scales <br> - Scenario development for adaptation strategies by simulating changes in planting/harvest dates|
| Strengths | <br> - Consistent, global, crop-specific growing periods for 18 major crops <br> - Distinguishes between rainfed and irrigated systems <br> - Supports harmonized, reproducible crop modeling and climate impact research|
| Limitations | <br> - Provides static (multi-year average) growing periods only; no annual variability or crop rotations <br> - Extrapolated data in areas with sparse observations; users should check data quality for their region of interest|

## Further Resources

| Resource Type       | Description/Link |
|---------------------|------------------|
| **User Guides/Documentation** | [Zenodo Dataset Documentation](https://doi.org/10.5281/zenodo.5062513); [GitHub Repository for Scripts](https://github.com/AgMIP-GGCMI/cropCalendars). |
| **Primary Publication** | Jägermeyr et al. (2021), "Climate impacts on global agriculture emerge earlier in new generation of climate and crop," Nature Food, [DOI](https://www.nature.com/articles/s43016-021-00400-y). |
| **Additional Studies** | Minoli et al. (2022), "Global crop yields can be lifted by timely adaptation of growing periods to climate change," Nature Communications, [DOI](https://doi.org/10.1038/s41467-022-34411-5). |
| **Community/Support** | Contact dataset authors via Zenodo or institutional affiliations listed in the dataset record. |

# 2. Jägermeyr Crop Calendar

*This crop calendar dataset provides globally gridded, multi-crop planting and maturity dates, serving as a key input for harmonized global crop modeling and climate impact assessments.*

## Overview

| Attribute             | Description |
|-----------------------|-------------|
| **Short Description** | The Jägermeyr Crop Calendar is a global dataset offering multi-year average planting (sowing) and maturity (harvest) dates for 18 major crops, distinguishing rainfed and irrigated systems at 0.5° spatial resolution. It is a composite product merging multiple observational sources, with gap-filling and spatial extrapolation to cover cultivated and uncultivated areas. Designed primarily for global gridded crop model intercomparison and climate impact studies. |
| **Provider/Source**   | Developed by Jonas Jägermeyr and collaborators, hosted by AgMIP-GGCMI (Agricultural Model Intercomparison and Improvement Project - Global Gridded Crop Model Intercomparison) with contributions from institutions including the Potsdam Institute for Climate Impact Research and NASA GISS. |
| **Homepage/Link**     | [Zenodo Dataset](https://doi.org/10.5281/zenodo.5062513) |
| **License/Terms of Use** | Open for research and non-commercial use; users should cite original publications appropriately. |
| **Spatial Coverage**  | Global land areas at 0.5° x 0.5° grid cells. |
| **Temporal Coverage** | Multi-year average (static growing periods; no interannual variability). |
| **Spatial Resolution**| 0.5° latitude/longitude grid cells. |
| **Temporal Resolution**| One growing season per crop per grid cell, except for wheat (winter and spring) and rice (two main seasons). |
| **Key Variables**     | Planting day of year (DOY), maturity (harvest) day of year (DOY), separated by rainfed and irrigated management. |
| **Crops Covered**     | 18 crops: maize, wheat (winter and spring), rice (two seasons), soybean, barley, millet, rapeseed, rye, sorghum, sugar beet, sugar cane, cotton, cassava, groundnut, field pea, sunflower, dry bean, potato. |

## Data Access and Format

| Attribute             | Description |
|-----------------------|-------------|
| **Access Methods**    | Download via [Zenodo](https://doi.org/10.5281/zenodo.5062513); source code and modeling scripts available on [GitHub](https://github.com/AgMIP-GGCMI/cropCalendars). |
| **Data Formats**      | NetCDF (.nc), CSV, and R data objects. |
| **Data Organization** | Data organized by crop, grid cell, and management system (rainfed/irrigated); includes one growing season per crop per cell except for wheat and rice with multiple seasons. |
| **Potential Challenges** | Static averages only, no representation of crop rotations or year-to-year variability; spatial extrapolation and gap-filling applied in regions lacking observations. |

## Technical Details

| Attribute             | Description |
|-----------------------|-------------|
| **File Naming Conventions** | Filenames typically include crop name, management system, and growth phase (e.g., `maize_rainfed_phase3.nc`). |
| **Variable Names & Units** | `Planting_day` (DOY), `Maturity_day` (DOY); units are day of year (1–365/366). |
| **Coordinate Systems** | Latitude and longitude in WGS 84 datum, grid cell centers. |
| **Data Processing**   | Composite product derived by merging multiple observational sources, with gap-filling and spatial extrapolation for uncultivated or data-sparse areas. |
| **Handling Missing Data** | Missing data gap-filled using best available sources; uncultivated areas extrapolated based on neighboring data. |

## API Information

| API Availability      | Description |
|-----------------------|-------------|
| **Direct API**        | No direct API available. |
| **Programmatic Access** | Data and scripts can be downloaded for batch processing from [Zenodo](https://doi.org/10.5281/zenodo.5062513) and [GitHub](https://github.com/AgMIP-GGCMI/cropCalendars). R scripts support simulation and adaptation of crop calendars. |

## Relevance for Agroecological Research

| Application/Strength/Limitation | Description |
|---------------------------------|-------------|
| **Potential Applications**      | - Calibration of crop model phenology (e.g., heat unit requirements) <br> - Harmonization of growing periods for multi-model crop simulations and climate impact assessments <br> - Evaluation of climate change impacts on crop timing and yields at regional to global scales <br> - Development of adaptation scenarios via simulation of altered planting and harvest dates |
| **Strengths**                   | - Globally consistent, crop-specific growing periods for 18 major crops <br> - Differentiates rainfed and irrigated systems <br> - Supports reproducible, harmonized global crop modeling and climate impact research |
| **Limitations**                | - Static multi-year averages only; no interannual variability or crop rotations <br> - Spatial extrapolation in data-poor regions may reduce local accuracy; users should verify data quality for their area of interest |

## Further Resources

| Resource Type            | Description/Link |
|--------------------------|------------------|
| **User Guides/Documentation** | [Zenodo Dataset Documentation](https://doi.org/10.5281/zenodo.5062513); [GitHub Repository for Scripts](https://github.com/AgMIP-GGCMI/cropCalendars) |
| **Primary Publication**  | Jägermeyr et al. (2021), "Climate impacts on global agriculture emerge earlier in new generation of climate and crop," *Nature Food*, [DOI](https://www.nature.com/articles/s43016-021-00400-y) |
| **Additional Studies**   | Minoli et al. (2022), "Global crop yields can be lifted by timely adaptation of growing periods to climate change," *Nature Communications*, [DOI](https://doi.org/10.1038/s41467-022-34411-5) |
| **Community/Support**    | Contact dataset authors via Zenodo or institutional affiliations listed in the dataset record |

# 3. MIRCA-OS (Monthly Irrigated and Rainfed Cropped Area, Open Source)

*The MIRCA-OS dataset is a valuable resource for agroecological research, providing detailed spatial and temporal crop area information essential for modeling and monitoring agricultural systems globally.*
## Overview

| Attribute            | Description |
|----------------------|-------------|
| **Short Description** | MIRCA-OS is a global, open-source dataset providing monthly irrigated and rainfed cropped area maps for 23 crop classes at 5-arcminute (~10 km) spatial resolution for the years 2000, 2005, 2010, and 2015. It combines subnational crop-specific harvested area statistics with global gridded land cover and crop calendar data to produce monthly growing area grids and annual harvested area maps. |
| **Provider/Source**  | Developed by an international team led by researchers associated with AgMIP and global land use modeling groups. |
| **Homepage/Link**    | [MIRCA-OS Dataset Description (Nature Scientific Data)](https://www.nature.com/articles/s41597-024-04313-w) | [GitHub Repository (Code)](https://github.com/MIRCA-OS/MIRCA-OS_Code) | [HydroShare Dataset](https://www.hydroshare.org/resource/60a890eb841c460192c03bb590687145/) |
| **License/Terms of Use** | Open for research and non-commercial use; citation of original dataset recommended. |
| **Spatial Coverage** | Global (180°W to 180°E longitude, 90°S to 90°N latitude). |
| **Temporal Coverage** | Years 2000, 2005, 2010, and 2015. |
| **Spatial Resolution** | 5 arcminutes (approx. 10 km x 10 km); also annual maps at 0.5° resolution. |
| **Temporal Resolution** | Monthly growing area grids representing crop growth stages from planting to maturity. |
| **Key Variables** | Monthly growing area (ha) for irrigated and rainfed systems, annual harvested area (ha), crop calendars (planting and maturity months). |
|**23 crops covered**|The 23 major crops covered in the MIRCA-OS dataset, with distinctions for irrigated and rainfed systems, are: 1. Barley, 2. Cassava (Tapioca), 3. Cocoa, 4. Coffee, 5. Cotton, 6. Fodder (Alfalfa; grasses and legumes; clover; hay; haylage), 7. Groundnuts (Peanuts), 8. Maize (Corn, including grain, silage, sweet corn, popcorn), 9. Millet (Pearl millet; finger millet; small millet), 10. Oil palm, 11. Potatoes, 12. Pulses (Chickpeas; pigeon peas; cowpeas; peas, beans; lentils; other pulses), 13. Rapeseed (Canola; mustard), 14. Rice (Paddy), 15. Rye, 16. Sugar beet, 17. Sugar cane, 18. Sorghum (grain and silage), 19. Soybeans, 20. Sunflower, 21. Wheat (spring soft wheat; winter soft wheat; durum), 22. Other perennials (e.g., almonds, apples, bananas, citrus fruits, grapes, olives, etc.), 23. Other annuals (various crops not listed above)|

## Data Access and Format

| Attribute            | Description |
|----------------------|-------------|
| **Access Methods**   | Download via [HydroShare](https://www.hydroshare.org/resource/60a890eb841c460192c03bb590687145/), [GitHub (code)](https://github.com/MIRCA-OS/MIRCA-OS_Code), and journal supplementary materials. |
| **Data Formats**     | GeoTIFF and NetCDF for spatial data; CSV for crop calendars. |
| **Data Organization**| Organized by crop, year, irrigation system (irrigated/rainfed), and month; includes monthly growing area grids, maximum monthly growing area maps, and annual harvested area maps. |
| **Potential Challenges** | Large file sizes; requires GIS or scientific programming tools to process (e.g., Python with xarray, R, QGIS). |

## Technical Details

| Attribute            | Description |
|----------------------|-------------|
| **File Naming Conventions** | Format includes crop name, sub-crop number (for multiple cropping), year, irrigation system, and version (e.g., MIRCA-OS_Rice1_2015_ir_v0.1.nc). |
| **Variable Names & Units** | Growing area or harvested area in hectares (ha). Monthly layers numbered 1–12 represent January to December. |
| **Coordinate Systems** | Longitude/latitude in WGS84 datum. |
| **Data Processing** | Combines subnational harvested area statistics with global land cover and crop calendars; downscaled to 5-arcminute grids using area weighting and cropping calendars; gap-filling and mosaicking applied. |
| **Handling Missing Data** | Areas with no crop presence assigned zero; gap-filling based on regional statistics and land cover. |

## API Information

| API Availability | Description |
|------------------|-------------|
| **Direct API**   | No dedicated API available. |
| **Programmatic Access** | Data and processing scripts available on [GitHub](https://github.com/MIRCA-OS/MIRCA-OS_Code); datasets downloadable for use in GIS and programming environments. |

## Relevance for Agroecological Research

| Application/Strength/Limitation | Description                            |
|---------------------------------|----------------------------------------|
|**Potential Applications:**  | <br> - Mapping spatial and temporal distribution of crop areas for yield modeling and food security assessments  <br> - Differentiating irrigated and rainfed cropping systems in climate impact and water resource studies  <br> - Supporting crop phenology and cropping intensity analyses  <br> - Input for crop models requiring spatially explicit cropped area and calendar information |
| **Strengths:**  |  <br> - High spatial (5 arcminutes) and temporal (monthly) resolution <br> - Covers 23 major crops with irrigated and rainfed distinctions  <br> - Combines statistical and remote sensing data for improved accuracy |
| **Limitations:**  | <br> - Temporal coverage limited to four years (2000, 2005, 2010, 2015)  <br> - Static within each year, no interannual variability   <br> - Requires technical skills to process large spatial datasets|

## Further Resources

| Resource Type       | Description/Link |
|---------------------|------------------|
| **User Guides/Documentation** | [Nature Scientific Data Article](https://www.nature.com/articles/s41597-024-04313-w) describing dataset and methodology. |
| **Code Repository** | [MIRCA-OS GitHub Repository](https://github.com/MIRCA-OS/MIRCA-OS_Code) with data processing scripts. |
| **Dataset Download** | [HydroShare MIRCA-OS Dataset](https://www.hydroshare.org/resource/60a890eb841c460192c03bb590687145/) |
| **Community/Support** | Contact dataset authors via GitHub or corresponding publication. |

# 4. WorldCereal Project Crop Calendars

*WorldCereal crop calendars are a foundational input for global crop mapping and monitoring, enabling harmonized and reproducible assessments of crop seasonality and supporting operational agricultural monitoring at scale.*

## Overview

| Attribute            | Description |
|----------------------|-------------|
| **Short Description** | The WorldCereal Project Crop Calendars provide global, season-specific maps of the start (SOS) and end (EOS) of the growing seasons for key temporary crops, initially focusing on maize and wheat. These calendars are essential for global crop mapping and monitoring, supporting the generation of high-resolution, seasonally updated crop type and irrigation maps. |
| **Provider/Source**  | WorldCereal Consortium (funded by the European Space Agency, ESA) |
| **Homepage/Link**    | [WorldCereal Project](https://esa-worldcereal.org/en) <br> [Global crop calendars of maize and wheat (figshare)](https://tandf.figshare.com/articles/dataset/Global_crop_calendars_of_maize_and_wheat_in_the_framework_of_the_WorldCereal_project/20005293) |
| **License/Terms of Use** | Open and free for research and operational use under Creative Commons Attribution 4.0 License. |
| **Spatial Coverage** | Global, with stratification into agro-ecological zones (AEZs). |
| **Temporal Coverage** | Currently available for 2021 (Phase I); designed for seasonal and annual updates. |
| **Spatial Resolution** | 0.5° x 0.5° latitude/longitude grid (approx. 50 km at equator); crop type maps at 10 m resolution. |
| **Temporal Resolution** | Seasonally updated; provides start and end dates for each major growing season per crop. |
| **Key Variables** | Start of Season (SOS), End of Season (EOS) for maize and wheat (winter and spring cereals); future versions will include additional crops (sunflower, rapeseed, millet, sorghum, barley, rye, soybean). |

## Data Access and Format

| Attribute            | Description |
|----------------------|-------------|
| **Access Methods**   | Download from [figshare dataset page](https://tandf.figshare.com/articles/dataset/Global_crop_calendars_of_maize_and_wheat_in_the_framework_of_the_WorldCereal_project/20005293) (includes gridded SOS/EOS maps and documentation); additional products and documentation available on the [WorldCereal website](https://esa-worldcereal.org/en). |
| **Data Formats**     | NetCDF, GeoTIFF, and CSV for spatial data; PDF and web documentation. |
| **Data Organization**| Organized by crop, season (winter cereals, main maize, secondary maize), and grid cell; maps provided globally at 0.5° resolution. |
| **Potential Challenges** | Currently focused on maize and wheat; spatial resolution of crop calendars is coarser (0.5°) than crop type maps (10 m); future versions will expand crop and temporal coverage. |

## Technical Details

| Attribute            | Description |
|----------------------|-------------|
| **File Naming Conventions** | Files typically include crop, season, and variable (e.g., `SOS_maize_main_2021.tif`). |
| **Variable Names & Units** | SOS (start of season), EOS (end of season); units are day-of-year (1–365/366). |
| **Coordinate Systems** | Latitude/longitude (WGS84 datum) for gridded data; crop type maps use UTM or geographic coordinates. |
| **Data Processing** | Crop calendars are generated by merging national/subnational calendars (GEOGLAM, USDA-FAS, FAO, ASAP) and training a spatially aware Random Forest model using ERA5 climate data to estimate SOS/EOS at each grid cell. This enables stratification into zones with similar growing seasons for crop mapping. |
| **Handling Missing Data** | In areas lacking source data, crop calendars are simulated using climate and geographic predictors; quality flags and confidence layers are provided. |

## API Information

| API Availability | Description |
|------------------|-------------|
| **Direct API**   | No dedicated API for crop calendars. |
| **Programmatic Access** | Data downloadable via [figshare](https://tandf.figshare.com/articles/dataset/Global_crop_calendars_of_maize_and_wheat_in_the_framework_of_the_WorldCereal_project/20005293) and [WorldCereal website](https://esa-worldcereal.org/en); can be integrated into GIS and remote sensing workflows using standard geospatial libraries. |

## Relevance for Agroecological Research

| Application/Strength/Limitation | Description                            |
|---------------------------------|----------------------------------------|
| Potential Applications  | <br> - Crop-type mapping and monitoring at global and regional scales  <br> - Crop condition monitoring, yield estimation, and forecasting   <br> - Agroecological zoning and adaptation scenario development  <br> - Supporting operational crop monitoring systems and early warning  <br> - Input for crop models and remote sensing analysis |
| Strengths  |  <br> - Combines multiple authoritative sources and machine learning for robust, spatially explicit crop calendars  <br> - Season-specific, global coverage for maize and wheat, with future expansion to more crops  <br>- Supports high-resolution (10 m) crop type and irrigation mapping |
| Limitations |  <br> - Currently limited to maize and wheat (expansion ongoing)  <br> - Crop calendars at 0.5° resolution, which may be coarse for local studies  <br> - Simulated data in regions with sparse observational input; users should review confidence layers|

## Further Resources

| Resource Type       | Description/Link |
|---------------------|------------------|
| **User Guides/Documentation** | [WorldCereal Final Report (PDF)](https://esa-worldcereal.org/sites/worldcereal/files/VITO-WorldCereal-rapport-FINAL_0.pdf) <br> [ESSD Data Descriptor Article](https://essd.copernicus.org/articles/15/5491/2023/) |
| **Dataset Download** | [figshare: Global crop calendars of maize and wheat](https://tandf.figshare.com/articles/dataset/Global_crop_calendars_of_maize_and_wheat_in_the_framework_of_the_WorldCereal_project/20005293) |
| **Community/Support** | Contact via [WorldCereal website](https://esa-worldcereal.org/en) or through project partners. |



