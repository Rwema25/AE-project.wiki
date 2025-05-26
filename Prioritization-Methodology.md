## Dataset Prioritization Methodology

To ensure the selection of optimal climate datasets for agroecological research, we apply a structured prioritization approach. This process evaluates datasets based on criteria critical for agricultural applications, data integration, and scientific rigor.

### Prioritization Criteria

- **Relevance to Agroecology**  
  - *Does the dataset include variables essential for crop modeling and agricultural risk assessment (e.g., precipitation, temperature, soil moisture, evapotranspiration)?*
- **Spatial and Temporal Alignment**  
  - *Does the dataset’s spatial and temporal resolution meet the needs of farm-level or regional analysis (e.g., <10 km spatial resolution, daily or sub-monthly time steps)?*
- **Accessibility**  
  - *Is the dataset freely available for research use? Does it offer clear documentation and robust access methods (e.g., API, direct download, cloud platforms)?*
- **Integration Potential**  
  - *Are there established tools, scripts, or packages (e.g., Python/R libraries, Google Earth Engine scripts) to facilitate data retrieval, preprocessing, and analysis?*
- **Data Quality, Validation, and Uncertainty**  
  - *Has the dataset been peer-reviewed, validated against ground observations, or subject to uncertainty quantification? Is metadata comprehensive and transparent?*

### Example Scoring Approach

| Criterion                  | Weight (%) | Score (1–5) | Weighted Score |
|----------------------------|------------|-------------|----------------|
| Relevance to Agroecology   | 30         | 5           | 1.5            |
| Spatial/Temporal Alignment | 20         | 4           | 0.8            |
| Accessibility              | 20         | 3           | 0.6            |
| Integration Potential      | 20         | 4           | 0.8            |
| Data Quality & Validation  | 10         | 4           | 0.4            |
| **Total**                  | **100**    |             | **4.1**        |

**Priority Level:**

**Formula:**  
`Weighted Score = (Weight as decimal) × Score`

- **High:** Score ≥ 3.0 (Core dataset for agroecology)
- **Medium:** 2.0 ≤ Score < 3.0 (Supplementary or niche use)
- **Low:** Score < 2.0 (Limited utility for project)

### References to Frameworks

- **Climate Adaptation Prioritization:**  
  - The methodology to prioritize climate adaptation measures in urban areas uses similar multi-criteria approaches.  
  - [*Sustainability* **12**(12), 4807 (2020).](https://www.mdpi.com/2071-1050/12/12/4807)

### Prioritized Dataset List

Based on the weighted scores (using the illustrative, nuanced approach):

| Dataset      | Relevance | Spatial/Temp | Accessibility | Integration | Quality | Weighted Score |
|--------------|-----------|--------------|---------------|-------------|---------|----------------|
| CHIRPS       | 5         | 5            | 5             | 5           | 5       | 4.8            |
| CHIRTS       | 5         | 5            | 5             | 4           | 5       | 4.7            |
| ERA5         | 4         | 4            | 4             | 5           | 5       | 4.2            |
| AgERA5       | 5         | 5            | 4             | 5           | 5       | 4.8            |
| CMIP6        | 4         | 3            | 4             | 4           | 5       | 3.9            |
| NEX-GDDP     | 4         | 4            | 4             | 4           | 5       | 4.1            |
| NASA POWER   | 4         | 3            | 5             | 4           | 5       | 4.0            |
| TerraClimate | 5         | 5            | 5             | 4           | 5       | 4.7            |
| IMERG        | 5         | 5            | 5             | 4           | 5       | 4.7            |
| TAMSAT       | 5         | 5            | 5             | 4           | 5       | 4.7            |


| Rank | Dataset      | Weighted Score | Notes/Strengths                                      |
|------|-------------|----------------|------------------------------------------------------|
| 1    | CHIRPS      | 4.8            | Essential precip, high res, strong integration       |
| 1    | AgERA5      | 4.8            | Key ag variables, high res, tailored for agriculture |
| 2    | TerraClimate| 4.7            | Water balance, high res, global, accessible          |
| 2    | IMERG       | 4.7            | High-res precip, global, accessible                  |
| 2    | TAMSAT      | 4.7            | Africa-focused, very high res, accessible            |
| 2    | CHIRTS      | 4.7            | Essential temp, high res, strong integration         |
| 3    | ERA5        | 4.2            | Broad variables, high res, strong integration        |
| 4    | NEX-GDDP    | 4.1            | Future projections, downscaled, accessible           |
| 5    | NASA POWER  | 4.0            | Solar, temp, global, but coarser res                 |
| 6    | CMIP6       | 3.9            | Future scenarios, coarser res, less direct for ag    |
