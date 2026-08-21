The `pipeline.py` script from the [[CGIAR-Climate-Data-Hub climate-toolkit repository](https://github.com/CGIAR-Climate-Data-Hub/climate-toolkit/blob/main/climate_toolkit/pipeline.py)](https://github.com/CGIAR-Climate-Data-Hub/climate-toolkit/blob/main/climate_toolkit/pipeline.py) provides an end-to-end wrapper (`run_pipeline`) that aggregates multi-step climate statistics and crop-hazard workflows across multiple locations in a single interface.

### Workflow Execution Order

The pipeline executes six sequential steps per location:

1. **Daily Climate Data Fetching** (`fetch_climate_data`): Retrieves daily climate time-series data for the given coordinates and date range.
2. **Long-Term Climatology** (`calculate_climatology`): Calculates a standard multi-year baseline climatology (defaults to the WMO 1991–2020 standard baseline).
3. **Cross-Source Comparison** (`compare_climate_sources`, *optional*): Compares climate variables across multiple data sources or models.
4. **Seasonal Statistics** (`analyze_climate_statistics`): Computes seasonal rainfall, temperature, and water balance indicators (e.g., WRSI, NDWS).
5. **Crop Hazard Evaluation** (`evaluate_hazards`, *conditional*): Evaluates agronomic hazards (e.g., heat stress thresholds `NTx35`, `NTx40`, drought indices `NDD`) when a `crop_name` is provided.
6. **Period Comparison** (`compare_climate_periods`, *optional*): Compares a focal year's performance against historical baseline periods.

---

### Core Data Classes

* **`SitePipelineResult`**: Encapsulates execution metadata, step timings, error logs, intermediate dataframes, and headline metrics for a single site.
* **`PipelineResult`**: Holds aggregated results across all processed sites, returning:
* `.site_results`: A list of full `SitePipelineResult` objects for deep inspection.
* `.summary`: A `pandas.DataFrame` summary containing headline metrics per site (1 row per site).
* `.metadata`: Dictionary of execution configuration (number of sites, failed site counts, baselines).
* `.errors`: List of caught exceptions for failing sites.



---

### Reproducibility & Peer Collaboration Features

* **Isolated Batch Processing**: Individual site failures are caught gracefully (`site.status = "failed"`); one failing location does not interrupt execution for remaining sites in a batch.
* **Flexible Site Input Formats**: Accepts coordinates directly (`location_coord`), list of site dictionaries (`sites`), a `pandas.DataFrame` (`site_table`), or a CSV file path (`sites_csv`).
* **Flexible Overrides**: Global configuration settings (such as `start_year`, `end_year`, `crop_name`) can be globally set or overridden per-site in input tables.

---

### Basic Usage Example

```python
import climate_toolkit as ct

# Run end-to-end analysis for a specific site
result = ct.run_pipeline(
    name="Nairobi",
    location_coord=(-1.286, 36.817),
    start_year=2019,
    end_year=2020,
    source="nasa_power",
    fixed_season="03-01:05-31",
    crop_name="maize",
)

# View summary table across all sites
print(result.summary)

# Access underlying detailed outputs for a site
site_stats = result.site_results[0].climate_statistics

# result.site_results[0].long_term_climatology
# result.site_results[0].hazards

```