Below is the proposed tutorial content/outline that will be expanded based on the developed wikis, README, and issues from the project repositories.

# 1. General Introduction

    ## 1.1 Why climate data?

Nearly every agroecology project claims to build climate resilience. Very few can show it.

It's not for lack of data — the data exists, in abundance. But it is scattered across dozens of archives, each with its own formats, credentials, and quirks. Joining it to the farm and household records a project already holds takes time, bandwidth, and coding skill that most research and M&E teams don't have to spare. So the climate context stays anecdotal — "it was a dry year" — instead of measured.

The result is a gap between the resilience we claim and the resilience we can prove. That gap weakens reports, proposals, and ultimately the case for agroecology itself.

    ## 1.2 Why climate-toolkit?

The Climate Toolkit is an open-source tool for anyone working in agroecology and food systems who needs to know what the climate did — or will do — at the places they work. Give it a location, and it fetches trusted climate data, works out the growing season, and measures the hazards that matter to crops, livestock, and people.

It was built for a simple reason: the people who most need climate evidence shouldn't have to become climate-data engineers to get it.

Rather than creating new datasets, this toolkit serves as a consolidation and simplification layer for existing climate resources, such as the CHIRPS (Climate Hazards Group InfraRed Precipitation with Station data), AgERA 5, ERA 5, and CMIP6 datasets. It provides a streamlined, user-friendly interface to:

  - Automate data retrieval and standardization.
  - Calculate complex climate statistics and hazard indices (e.g., heat stress).
  - Align climate data with specific agronomic windows and crop cycles.

    ## 1.3 Datasets

To provide a comprehensive view of the agroecological environment, the toolkit integrates high-resolution historical data, future projections, and soil properties. The following tables detail the technical specifications, temporal extent, and sources for each dataset.
   
     ### 1.3.1 Rainfall & Temperature (Historical & Real-time)

These datasets are utilized for baseline historical analysis, monitoring recent trends, and identifying past climate hazards.

| Dataset | Variables | Spatial Res. | Temporal Res. | Coverage | Temporal Extent | Reference |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CHIRPS v2.0** | Precipitation | 0.05° (~5.5km) | Daily, pentadal (5-day), dekadal (10-day), monthly | Quasi-global (50°S-50°N) | 1981–Present | [Climate Hazards Center (CHC), UCSB](https://www.chc.ucsb.edu/data/chirps) |
| **CHIRTS v2.0** | Maximum and minimum temperature | 0.05° (~5.5km) | Daily | Quasi-global (60°S-70°N) | 1983–Present | [Climate Hazards Center (CHC), UCSB](https://www.chc.ucsb.edu/data/chirts) |
| **AgERA5** | Standard ERA5 variables plus: Evapotranspiration (actual/potential), Soil water content (various depths), Leaf Area Index (LAI), Fraction of Absorbed Photosynthetically Active Radiation (FAPAR), crop-specific indicators | 0.1° (~11km) | Daily | Global | 1979–Present | [AgERA5](https://www.ecmwf.int/) |
| **ERA5** | Air temperature (various levels), precipitation, surface radiation, wind speed/direction, soil moisture, evaporation, sea surface temperature, sea ice, and more | 0.25° (~31km) | Hourly, monthly | Global | 1950–Present | [Hersbach et al. (2020)](https://doi.org/10.1002/qj.3803) |

        ### 1.3.2 Climate Projections (Future Scenarios)

This dataset supports forward-looking assessments to understand how agroecological systems may shift under different emission pathways. The toolkit utilizes a curated ensemble of 16 Global Climate Models (GCMs) to provide a robust range of future projections.

| Dataset | Variables | Spatial Res. | Temporal Res. | Coverage | Temporal Extent | Considered SSPs | Included GCM Models (16) | Reference |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **NEX-GDDP-CMIP6** | Precipitation, Maximum and minimum temperature | 0.25° (~25km) | Daily | Global | Historical: 1950-2014, Future : 2015–2100 | SSP1-2.6, SSP2-4.5, SSP5-8.5 | ACCESS-CM2, ACCESS-ESM1-5, CanESM5, CMCC-ESM2, EC-Earth3, EC-Earth3-Veg-LR, GFDL-ESM4, INM-CM4-8, INM-CM5-0, KACE-1-0-G, MIROC6, MPI-ESM1-2-LR, MRI-ESM2-0, NorESM2-LM, NorESM2-MM, TaiESM1 |[NASA](https://www.nccs.nasa.gov/sites/default/files/NEX-GDDP-CMIP6-Tech_Note_4.pdf)|


        ### 1.3.3 Soil Information
These datasets provide static soil physical and chemical properties required for calculating water holding capacity and nutrient availability.

| Dataset | Spatial Res. | Temporal Res. | Coverage | Depth Intervals | Temporal Extent | Reference |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SoilGrids** | 250 m | Static | Global | 0–200 cm | 2020 (v2.0) | [SoilGrids](https://soilgrids.org/) |
| **iSDAsoil** | 30 m | Static | Africa | 0–50 cm | 2021 Release | []() |

# 2. Introduction to the climate toolkit

    ## 2.1 Introduction & Project context

        ### 2.1.1 Overview

The **“Advancing Climate Data Integration in Agroecological Research”** project, funded by the McKnight Foundation and implemented by the Alliance of Bioversity International and CIAT (ABC), in partnership with the African Institute of Mathematical Sciences (AIMS), seeks to improve the capacity of agroecological (AE) researchers and practitioners to integrate climate data into their work. By bridging the gap between raw meteorological data and actionable field insights, the project supports the design of resilient, diversified farming systems.

        ### 2.1.2 The toolkit purpose

        ### 2.1.3 Target audience
*   **Project & M&E teams:**

You hold data on farms, practices, and outcomes — but not the climate context to show whether an intervention helped people cope with a hard season. The toolkit adds that context and turns it into a defensible, quantified story for reports and proposals. No coding from scratch.

*   **Researchers:**
One reproducible interface to the datasets and hazard indicators you use, so you spend less time wrangling sources and more time on the science.

*   ** Data & support staff:**

The multipliers. Learn it once, embed it in your team's everyday workflow, and equip everyone around you.

*   **Educators & students:**


    ## 2.2 Climate-toolkit architecture

        ### 2.2.1 Modular & testable structure 
  
The core architecture follows a clear functional chain as demonstrated below:

<img width="2400" height="750" alt="image" src="https://github.com/user-attachments/assets/fc8e9373-e22c-45de-8731-023cc9a09421" />




# 3. Getting started

    ## 3.1 Prerequisites

    ## 3.2 Step 1: Choose a Climate Data Source & Fetch Raw Data

    ## 3.3 Step 2: Validate Your Data Against Weather Stations (Optional but Recommended)

    ## 3.4 Step 3: Understand Local Climate Patterns (Climatology)

    ## 3.5 Step 4: Detect Rainy Seasons (Season Analysis)

    ## 3.6 Step 5: Compute Climate Statistics by Season (Statistics Module)

    ## 3.7 Step 6: Compare Different Periods (Period Comparison)

    ## 3.8 Step 7: Assess Crop Hazards (Hazard Calculation)

    ## 3.9 Step 8: Compare Projections (Ensemble Workflows)

    ## 3.10 Complete Workflow Example: Maize Suitability in Nairobi

# 4. Use Cases
    
    ## 4.1 ERA-LTE climate context integration
    ## 4.2 Seasonal climatology
    ## 4.3 Hazards 