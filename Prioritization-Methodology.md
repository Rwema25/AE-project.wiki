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
- **High:** Score ≥ 3.0 (Core dataset for agroecology)
- **Medium:** 2.0 ≤ Score < 3.0 (Supplementary or niche use)
- **Low:** Score < 2.0 (Limited utility for project)

### References to Frameworks

- **Climate Adaptation Prioritization:**  
  - The methodology to prioritize climate adaptation measures in urban areas uses similar multi-criteria approaches.  
  - [*Sustainability* **12**(12), 4807 (2020).](https://www.mdpi.com/2071-1050/12/12/4807)
