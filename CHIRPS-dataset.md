 Documenting the datasets and packages is part of the project’s activities. The table below provides details on the datasets mentioned during user engagement interviews. 

# 1. Climate Hazards Group InfraRed Precipitation with Station data (CHIRPS)

## Overview

| Attribute                  | Description            |
| :------------------------- | :--------------------- |
| **Short Description**      | CHIRPS is a 35+ year quasi-global rainfall dataset blending satellite imagery and station data for high-resolution precipitation information. |
| **Provider/Source**        | Climate Hazards Center (CHC), University of California, Santa Barbara (UCSB) |
| **Homepage/Link**          | [https://www.chc.ucsb.edu/data/chirps](https://www.chc.ucsb.edu/data/chirps)   |
| **License/Terms of Use**   | Generally open for research and non-commercial use. |
| **Spatial Coverage**       | Quasi-global, 50°S to 50°N latitude, 180°W to 180°E longitude    |
| **Temporal Coverage**      | January 1, 1981, to near-present (updated frequently)           |
| **Spatial Resolution**     | 0.05° x 0.05° latitude/longitude (approximately 5 km x 5 km at the equator) |
| **Temporal Resolution**    | Daily, pentadal (5-day totals), dekadal (10-day totals), monthly aggregations  |
| **Key Variables**          | Precipitation (mm)   |

## Data Access and Format

| Attribute                      | Description                            |
| :----------------------------- | :------------------------------------- |
| **Access Methods** | Download via FTP/HTTP (CHC website), FEWS NET Data Portal, Google Earth Engine (GEE), potential intermediary APIs. |
| **Data Formats** | Primarily NetCDF (.nc), potentially GeoTIFF (.tif) for some derived products.  |
| **Data Organization** | By temporal resolution (daily, monthly, etc.), then by year within each resolution. NetCDF files contain multi-dimensional arrays (time, latitude, longitude, variable).  |
| **Potential Challenges** | Large file sizes, need for specific software libraries (e.g., `netCDF4`, `xarray`), potential missing data (handle fill values), awareness of data update frequency.  |

## Technical Details 

| Attribute                       | Description                                                    |
| :------------------------------ | :------------------------------------------------------------- |
| **File Naming Conventions**     | Typically includes product name (`chirps`), temporal resolution (`v2.0.daily`), year, and sometimes day or month (e.g., `chirps-v2.0.daily.1981.01.01.nc`).  |
| **Variable Names & Units** | Primary variable is usually `precip` (precipitation) with units of millimeters (`mm`). Verify metadata within the NetCDF files.  |
| **Coordinate Systems** | Latitude and longitude based on World Geodetic System 1984 (WGS 84) datum. Coordinate variables are typically named `lat` and `lon`. |
| **Data Processing** | Use libraries like `xarray`, `rioxarray`, `netCDF4` (Python) or `raster` (R) for NetCDF handling. Correctly handle latitude/longitude coordinates and the time dimension. Be aware of and manage missing data flags. Consider the need for data aggregation or resampling.   |

## API Information for Climate Datasets

| API Availability | Link to API Information    | How to Utilize        |
| :--------------- | :------------------------- | :-------------------- |
| No Direct API    | [Google Earth Engine API Docs](https://developers.google.com/earth-engine/api_docs) (if using GEE) <br> [R Package `chirps` CRAN](https://cran.r-project.org/package=chirps) | Access via Google Earth Engine API (if applicable). Download files and use libraries like `xarray` (Python) or `raster` (R). Explore R package `chirps`. |


## Relevance for Agroecological Research

| Application/Strength/Limitation | Description                                                           |
| :------------------------------ | :-------------------------------------------------------------------- |
| **Potential Applications** | Rainfall pattern analysis, drought monitoring, extreme precipitation event analysis, climate risk assessment, crop yield modeling, water resource management, agroclimatic zoning, validation of local climate data.   |
| **Strengths for AE Research** | High spatial resolution for localized analysis, long temporal coverage for trend analysis, quasi-global coverage for broad studies, integration of satellite and station data for spatial completeness and accuracy. |
| **Limitations for AE Research** | Indirect satellite measurements with potential biases, does not include other crucial variables (temperature, solar radiation, etc.), spatial resolution might still be coarse for very localized microclimatic studies.  |

## Further Resources

| Resource Type             | Description/Link                                                       |
| :------------------------ | :--------------------------------------------------------------------- |
| **User Guides/Documentation** | Primary source is the CHC website: [https://www.chc.ucsb.edu/data/chirps](https://www.chc.ucsb.edu/data/chirps). Look for sections like "Documentation" or "About CHIRPS."     |
| **Community/Support** | No dedicated CHIRPS forum is likely. General remote sensing or climate data forums might have discussions. Contact the Climate Hazards Center directly for specific support inquiries via their website.       |
