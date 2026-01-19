# User Guide & Documentation: Climate Data Toolkit

## 1. Introduction & Project Context

### 1.1 Overview
The **“Advancing Climate Data Integration in Agroecological Research”** project, funded by the McKnight Foundation and implemented by the Alliance of Bioversity International and CIAT (ABC), in partnership with the African Institute of Mathematical Sciences (AIMS), seeks to improve the capacity of agroecological (AE) researchers and practitioners to integrate climate data into their work. By bridging the gap between raw meteorological data and actionable field insights, the project supports the design of resilient, diversified farming systems.

### 1.2 The Toolkit Purpose
Rather than creating new datasets, this toolkit serves as a consolidation and simplification layer for existing climate resources, such as the **CHIRPS (Climate Hazards Group InfraRed Precipitation with Station data) dataset**. It provides a streamlined, user-friendly interface to:
*   Automate data retrieval and standardization.
*   Calculate complex climate statistics and hazard indices (e.g., dry spells, heat stress).
*   Align climate data with specific agronomic windows and crop cycles.

### 1.3 Target Audience
This documentation is designed for:
*   **AE Researchers:** Seeking to validate experimental findings with historical climate context.
*   **Practitioners & Extension Agents:** Designing adaptation strategies for smallholder farmers.
*   **Decision Makers:** Requiring evidence-based climate risk screenings for regional planning.

### 1.4 Datasets

To provide a comprehensive view of the agroecological environment, the toolkit integrates high-resolution historical data, future projections, and soil properties. The following tables detail the technical specifications, temporal extent, and sources for each dataset.

#### Rainfall & Temperature (Historical & Real-time)
These datasets are utilized for baseline historical analysis, monitoring recent trends, and identifying past climate hazards.

| Dataset | Variables | Spatial Res. | Temporal Res. | Coverage | Temporal Extent | Reference |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CHIRPS** | Rainfall | 0.05° (~5.5km) | Daily | Quasi-global (50°S-50°N) | 1981–Present | [Funk et al. (2015)](https://doi.org) |
| **CHIRTS** | Temp (Max/Min) | 0.05° (~5.5km) | Daily | Quasi-global (60°S-70°N) | 1983–Present | [Funk et al. (2019)](https://doi.org) |
| **AgERA5** | Daily Meteo | 0.1° (~11km) | Daily | Global | 1979–Present | [Copernicus CDS](https://cds.climate.copernicus.eu) |
| **ERA5** | Atmospheric | 0.25° (~31km) | Hourly | Global | 1940–Present | [Hersbach et al. (2020)](https://doi.org) |

#### Climate Projections (Future Scenarios)
This dataset supports forward-looking assessments to understand how agroecological systems may shift under different emission pathways. The toolkit utilizes a curated ensemble of 16 Global Climate Models (GCMs) to provide a robust range of future projections.

| Dataset | Variables | Spatial Res. | Temporal Res. | Coverage | Temporal Extent | Considered SSPs | Included GCM Models (16) | Reference |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **NEX-GDDP-CMIP6** | Future Precip, Tmax, Tmin | 0.25° (~25km) | Daily | Global | 2015–2100 | SSP1-2.6, SSP2-4.5, SSP5-8.5 | ACCESS-CM2, ACCESS-ESM1-5, BCC-CSM2-MR, CanESM5, CESM2, CESM2-WACCM, CMCC-CM2-SR5, CMCC-ESM2, CNRM-CM6-1, CNRM-ESM2-1, EC-Earth3, EC-Earth3-Veg-LR, GFDL-ESM4, GISS-E2-1-G, INM-CM5-0, MIROC6 |[Thrasher et al. (2022)](https://doi.org)|

#### Soil Information
These datasets provide static soil physical and chemical properties required for calculating water holding capacity and nutrient availability.

| Dataset | Spatial Res. | Temporal Res. | Coverage | Depth Intervals | Temporal Extent | Reference |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SoilGrids** | 250 m | Static | Global | 0–200 cm | 2020 (v2.0) | [Poggio et al. (2021)](https://doi.org) |
| **iSDAsoil** | 30 m | Static | Africa | 0–50 cm | 2021 Release | [Hengl et al. (2021)](https://doi.org) |


---
## 1.5 Detailed Dataset References

This section provides the official scientific citations and technical descriptions for the datasets integrated into the Climate Data Toolkit.

### 1.5.1 Precipitation & Temperature Datasets

*   **CHIRPS (Climate Hazards Group InfraRed Precipitation with Station data)**
    *   **Citation:** Funk, C., Peterson, P., Landsfeld, M., et al. (2015). "The climate hazards infra-red precipitation with stations—a new environmental record for monitoring extremes." *Scientific Data*, 2, 150066. [DOI: 10.1038/sdata.2015.66](https://doi.org)
    *   **Details:** CHIRPS incorporates 0.05° resolution satellite imagery with in-situ station data to create gridded rainfall time series. It is widely recognized for its effectiveness in trend analysis and seasonal drought monitoring, especially in regions with complex terrains like Ethiopia and East Africa.

*   **CHIRTS-max (Climate Hazards Group InfraRed Temperature with Station data)**
    *   **Citation:** Funk, C., et al. (2019). "A high-resolution 1983–2016 Tmax climate data record based on infrared temperatures and stations." *Scientific Data*, 6, 312. [DOI: 10.1038/s41597-019-0343-x](https://doi.org)
    *   **Details:** CHIRTS provides high-resolution observational datasets for maximum temperature, developed by blending satellite-based thermal infrared data with station observations to support heat-related hazard assessments.

*   **ERA5 / AgERA5**
    *   **Citation:** Hersbach, H., et al. (2020). "The ERA5 global reanalysis." *Quarterly Journal of the Royal Meteorological Society*, 146(730), 1999-2049. [DOI: 10.1002/qj.3803](https://doi.org)
    *   **Details:** ERA5 is the fifth-generation ECMWF atmospheric reanalysis. **AgERA5** is a specialized version of this dataset, post-processed to provide daily agrometeorological indicators (e.g., solar radiation, vapor pressure) at a spatial resolution (0.1°) optimized for agricultural modeling.

### 1.5.2 Climate Projections

*   **NEX-GDDP-CMIP6**
    *   **Citation:** Thrasher, B., et al. (2022). "NASA Global Daily Downscaled Projections, CMIP6." *Scientific Data*, 9, 262. [DOI: 10.1038/s41597-022-01393-4](https://doi.org)
    *   **Details:** This dataset provides bias-corrected and downscaled daily climate projections for 16–22 GCMs under multiple Shared Socioeconomic Pathways (SSPs). It is the primary resource for local-to-regional climate change impact assessments in this toolkit.

### 1.5.3 Soil Information

*   **SoilGrids**
    *   **Citation:** Poggio, L., et al. (2021). "SoilGrids 2.0: producing soil information for the globe with quantified uncertainty." *SOIL*, 7, 217–240. [DOI: 10.5194/soil-7-217-2021](https://doi.org)
    *   **Details:** Produced by ISRIC - World Soil Information, SoilGrids 2.0 provides global maps for properties like soil pH, texture, and organic carbon at a 250m resolution across various depth intervals up to 200cm.

*   **iSDAsoil (ISDA)**
    *   **Citation:** Hengl, T., et al. (2021). "African soil properties and nutrients mapped at 30 m spatial resolution using two-scale ensemble machine learning." *Scientific Reports*, 11, 6130. [DOI: 10.1038/s41598-021-86635-4](https://doi.org)
    *   **Details:** iSDAsoil offers the highest resolution (30m) soil property maps currently available for the African continent, covering both physical (texture, depth to bedrock) and chemical (pH, nutrients) attributes.



---

## 2. Getting Started: Input Requirements

To ensure accurate outputs from the `fetch_data` module, users must provide inputs in the following formats:

*   **Spatial Coordinates:** Latitude and Longitude must be provided in **Decimal Degrees (WGS84)**. 
    *   *Example:* `-1.29, 36.82` (Nairobi, Kenya).
*   **Temporal Bounds:** Analysis periods must align with the availability of the ERA5-Ag dataset (typically 1950–present).
*   **Agronomic Parameters:**
    *   **Crop Type:** Select from the internal library (e.g., Maize, Beans, Sorghum).
    *   **Planting Date/Window:** Provided as `YYYY-MM-DD`. This triggers the `season_analysis` module to define the growth window.

---

## 3. The Internal Data Dictionary (Metadata)

All raw data ingested by the toolkit is transformed into a standardized internal format to ensure consistency across modules.

| Raw Variable (ERA5) | Internal Variable Name | Unit | Description |
| :--- | :--- | :--- | :--- |
| `tp` | `daily_precip` | mm | Total daily precipitation |
| `t2m_max` | `daily_tmax` | °C | Maximum 2-meter air temperature |
| `t2m_min` | `daily_tmin` | °C | Minimum 2-meter air temperature |

---

## 4. Module-by-Module Workflows

### Module 1: `fetch_data` (Data Ingestion)
**Goal:** Retrieves and standardizes data.
*   **Workflow:** User inputs coordinates $\rightarrow$ Toolkit queries ERA5-Ag API $\rightarrow$ `transform_data` cleans and renames variables.

### Module 2: `climate_statistics` (Baseline Integrity)
**Goal:** Generates long-term averages and anomalies.
*   **Workflow:** Aggregates daily data into monthly or annual summaries.
*   **Validation Result:** Outputs are benchmarked against ERA5 "Ground Truth" with a target variance of **<5% for temperature** and **<10% for precipitation**.

### Module 3: `season_analysis` (Growth Windows)
**Goal:** Aligns climate data with crop cycles.
*   **Workflow:** Estimates onset/cessation of rains based on user-defined planting dates.

### Module 4: `calculate_hazards` (Extreme Events)
**Goal:** Identifies risks like dry spells or extreme heat.
*   **Logic Disclosure:** Dry spells are defined as **at least 7 consecutive days with <1mm rainfall**.
*   **Validation Result:** Start/end dates and annual frequencies are verified via manual audit of raw data (Reference: Validation Template 2).

---

## 5. Scientific Validation & Quality Control

### 5.1 Validation Framework
The toolkit undergoes rigorous "Human Validation" to ensure the math holds up. We utilize the **ERA Agronomic Dataset** as our benchmark across three distinct agroecological zones to test for spatial consistency.

### 5.2 Quality Control (QC) Protocols
*   **Outlier Detection:** Automated checks flag "Red Flags" such as negative rainfall or temperatures exceeding physical limits for the region (e.g., >60°C).
*   **Integrity of Choice:** Every default parameter (e.g., the 7-day dry spell threshold) is documented with a scientific justification to ensure transparency.

---

## 6. Output Data Structure

Upon completion of a workflow, the toolkit generates a structured output (CSV/JSON) containing:
1.  **Metadata Header:** Coordinates, elevation, and data source.
2.  **Processed Timeseries:** Daily or aggregated values.
3.  **Hazard Indices:** Calculated counts and durations of extreme events.

