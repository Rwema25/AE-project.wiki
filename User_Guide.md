# User Guide & Documentation: Climate Data Toolkit

## 1. Introduction & Project Context

### 1.1 Overview
The **“Advancing Climate Data Integration in Agroecological Research”** project, funded by the McKnight Foundation and implemented by the Alliance of Bioversity International and CIAT (the “Alliance”), seeks to improve the capacity of agroecological (AE) researchers and practitioners to integrate climate data into their work. By bridging the gap between raw meteorological data and actionable field insights, the project supports the design of resilient, diversified farming systems.

### 1.2 The Toolkit Purpose
Rather than creating new datasets, this toolkit serves as a consolidation and simplification layer for existing climate resources, such as the **ERA5-Agrometeorological (ERA5-Ag) dataset**. It provides a streamlined, user-friendly interface to:
*   Automate data retrieval and standardization.
*   Calculate complex climate statistics and hazard indices (e.g., dry spells, heat stress).
*   Align climate data with specific agronomic windows and crop cycles.

### 1.3 Target Audience
This documentation is designed for:
*   **AE Researchers:** Seeking to validate experimental findings with historical climate context.
*   **Practitioners & Extension Agents:** Designing adaptation strategies for smallholder farmers.
*   **Decision Makers:** Requiring evidence-based climate risk screenings for regional planning.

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

