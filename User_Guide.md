# User Guide & Documentation: Climate Data Toolkit

## 1. Introduction & Project Context

### 1.1 Overview
The **“Advancing Climate Data Integration in Agroecological Research”** project, funded by the McKnight Foundation and implemented by the Alliance of Bioversity International and CIAT (ABC), in partnership with the African Institute of Mathematical Sciences (AIMS), seeks to improve the capacity of agroecological (AE) researchers and practitioners to integrate climate data into their work. By bridging the gap between raw meteorological data and actionable field insights, the project supports the design of resilient, diversified farming systems.

### 1.2 The Toolkit Purpose
Rather than creating new datasets, this toolkit serves as a consolidation and simplification layer for existing climate resources, such as the **CHIRPS (Climate Hazards Group InfraRed Precipitation with Station data) dataset**. It provides a streamlined, user-friendly interface to:
*   Automate data retrieval and standardization.
*   Calculate complex climate statistics and hazard indices (e.g., heat stress).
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
| **CHIRPS v2.0** | Precipitation | 0.05° (~5.5km) | Daily, pentadal (5-day), dekadal (10-day), monthly | Quasi-global (50°S-50°N) | 1981–Present | [Climate Hazards Center (CHC), UCSB](https://www.chc.ucsb.edu/data/chirps) |
| **CHIRTS v2.0** | Maximum and minimum temperature | 0.05° (~5.5km) | Daily | Quasi-global (60°S-70°N) | 1983–Present | [Climate Hazards Center (CHC), UCSB](https://www.chc.ucsb.edu/data/chirts) |
| **AgERA5** | Standard ERA5 variables plus: Evapotranspiration (actual/potential), Soil water content (various depths), Leaf Area Index (LAI), Fraction of Absorbed Photosynthetically Active Radiation (FAPAR), crop-specific indicators | 0.1° (~11km) | Daily | Global | 1979–Present | [AgERA5](https://www.ecmwf.int/) |
| **ERA5** | Air temperature (various levels), precipitation, surface radiation, wind speed/direction, soil moisture, evaporation, sea surface temperature, sea ice, and more | 0.25° (~31km) | Hourly, monthly | Global | 1950–Present | [Hersbach et al. (2020)](https://doi.org/10.1002/qj.3803) |

#### Climate Projections (Future Scenarios)
This dataset supports forward-looking assessments to understand how agroecological systems may shift under different emission pathways. The toolkit utilizes a curated ensemble of 16 Global Climate Models (GCMs) to provide a robust range of future projections.

| Dataset | Variables | Spatial Res. | Temporal Res. | Coverage | Temporal Extent | Considered SSPs | Included GCM Models (16) | Reference |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **NEX-GDDP-CMIP6** | Precipitation, Maximum and minimum temperature | 0.25° (~25km) | Daily | Global | Historical: 1950-2014, Future : 2015–2100 | SSP1-2.6, SSP2-4.5, SSP5-8.5 | ACCESS-CM2, ACCESS-ESM1-5, CanESM5, CMCC-ESM2, EC-Earth3, EC-Earth3-Veg-LR, GFDL-ESM4, INM-CM4-8, INM-CM5-0, KACE-1-0-G, MIROC6, MPI-ESM1-2-LR, MRI-ESM2-0, NorESM2-LM, NorESM2-MM, TaiESM1 |[NASA](https://www.nccs.nasa.gov/sites/default/files/NEX-GDDP-CMIP6-Tech_Note_4.pdf)|

#### Soil Information
These datasets provide static soil physical and chemical properties required for calculating water holding capacity and nutrient availability.

| Dataset | Spatial Res. | Temporal Res. | Coverage | Depth Intervals | Temporal Extent | Reference |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SoilGrids** | 250 m | Static | Global | 0–200 cm | 2020 (v2.0) | [SoilGrids](https://soilgrids.org/) |
| **iSDAsoil** | 30 m | Static | Africa | 0–50 cm | 2021 Release | []() |

---

## 2. Getting Started: Input Requirements

## Module-by-Module Workflows

### Module 1: `fetch_data` (Data Ingestion)
**Goal:** Retrieves and standardizes data.
*   **Workflow:** User inputs coordinates $\rightarrow$ User inputs time period $\rightarrow$ User inputs data source $\rightarrow$ Toolkit queries dataset API $\rightarrow$ `transform_data` cleans and renames variables.

To ensure accurate outputs from the `fetch_data` module, users must provide inputs in the following formats:

*   **Spatial Coordinates:** Latitude and Longitude must be provided in **Decimal Degrees (WGS84)**. 
    *   *Example:* `-1.29, 36.82` (Nairobi, Kenya).

*   **Time period:** Start and End year must be provided. 
    *   *Example:* `1991-2020`.

*   **Data source:** Source of data must be provided. 
    *   *Example:* `era_5`, `nasa_power`, `nex_gddp`.

All raw data ingested by the toolkit is transformed into a standardized internal format to ensure consistency across modules.

| Raw Variable (`era_5`) | Internal Variable Name | Unit | Description |
| :--- | :--- | :--- | :--- |
| `tp` | `daily_precip` | mm | Total daily precipitation |
| `t2m_max` | `daily_tmax` | °C | Maximum 2-meter air temperature |
| `t2m_min` | `daily_tmin` | °C | Minimum 2-meter air temperature |

**The screenshot below help for input easy navigation**
To get a better understanding of the module and associated functions you can view the following code:

`python code:`

### Module 2: `climate_statistics` (Baseline Integrity)
**Goal:** Generates long-term averages and anomalies.
*   **Workflow:** Aggregates daily data into monthly or annual summaries.
*   **Validation Result:** Outputs are benchmarked against ERA dataset "Ground Truth" with a target variance of **<5% for temperature** and **<10% for precipitation**.


**The screenshot below help for output easy navigation**
**The screenshot below help for raw data easy access**

`python code:`

### Module 3: `season_analysis` (Growth Windows)
**Goal:** Aligns climate data with crop cycles.
*   **Workflow:** Estimates onset/cessation of rains based on FAO definitions or user-defined planting dates.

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
*   **Workflow:** Estimates onset/cessation of rains based on FAO definitions or user-defined planting dates.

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

