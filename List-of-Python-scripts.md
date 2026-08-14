Categorized Python files by top-level module (summary)

Overview:
- Total Python files found: 336
- Full raw list: outputs/python_files.txt

Categories:

1) `climate_toolkit/` (library package) — 153 files (approx)
- Subpackages: climatology, fetch_data, fetch_data/source_data/sources, fetch_data/transform_data, fetch_data/preprocess_data, calculate_hazards, crop_calendar, season_analysis, climate_statistics, data, weather_station, visualization
- Representative files:
  - climate_toolkit/__init__.py
  - climate_toolkit/cli.py
  - climate_toolkit/_resources.py
  - climate_toolkit/pipeline.py
  - climate_toolkit/fetch_data/fetch_data.py
  - climate_toolkit/fetch_data/cache_inventory.py
  - climate_toolkit/fetch_data/source_data/source_data.py
  - climate_toolkit/fetch_data/source_data/sources/era_5.py
  - climate_toolkit/fetch_data/source_data/sources/ghcn_daily.py
  - climate_toolkit/climatology/vpd.py
  - climate_toolkit/climatology/spei.py
  - climate_toolkit/calculate_hazards/hazards.py
  - climate_toolkit/season_analysis/seasons.py
  - climate_toolkit/visualization/io.py

2) `apis/` (FastAPI routes & schemas) — 28 files
- Representative files:
  - apis/__init__.py
  - apis/main.py
  - apis/dependencies.py
  - apis/catalog.py
  - apis/schemas/responses.py
  - apis/routes/data.py
  - apis/routes/climatology.py
  - apis/routes/statistics.py
  - apis/routes/seasons.py

3) `analysis/` (analysis scripts & benchmarks) — 26 files
- Representative files:
  - analysis/__init__.py
  - analysis/run_nex_sanity_matrix.py
  - analysis/run_nex_gddp_many_points_ee.py
  - analysis/run_nasa_power_zarr_benchmark.py
  - analysis/build_gsod_window_coverage_index.py

4) `examples/` (example scripts + an embedded copy of package examples) — 176 files (includes a nested `examples/climate-toolkit/` tree)
- Representative files:
  - examples/basic_usage.py
  - examples/package_demo.py
  - examples/era_fetch_data.py
  - examples/era_lte_workflow.py
  - examples/era_yield_plot.py
  - examples/era_lte_as_library.py
  - examples/climate-toolkit/... (many duplicated example files mirroring top-level structure)

5) `tests/` (test suite) — 105 files (includes nested example tests)
- Representative files:
  - tests/conftest.py
  - tests/test_api_smoke.py
  - tests/test_climatology_output.py
  - tests/test_fetch_pipeline.py
  - tests/test_era_lte_workflow.py
  - examples/climate-toolkit/tests/... (many mirrored tests)

6) Root-level scripts & small files
- Representative files at repo root:
  - conftest.py
  - (most runnable scripts live under `examples/` or `analysis/`)

Notes and next steps:
- The `examples/climate-toolkit/` tree contains a second copy of many package/example/test files; treat it as example/demo content.
- I saved the full raw path list to `outputs/python_files.txt` if you want an exact per-file lookup.

# A full expanded per-module listing (all filenames under each category) 

Full expanded per-module listing of Python files in the repository

Overview:
- Total Python files found: 336
- Source search date: 2026-08-14

---

Module: climate_toolkit/ (153 files)
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\_resources.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\calculate_hazards\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\calculate_hazards\hazards.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\calculate_hazards\ensemble_hazards.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\weather_station\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\weather_station\station_selector.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\weather_station\overrides.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\weather_station\gsod.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\weather_station\ghcn_daily.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\weather_station\download.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\weather_station\dem.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\weather_station\custom_station.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\weather_station\compare.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\crop_calendar\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\crop_calendar\registry.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\crop_calendar\ggcmi.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\visualization\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\visualization\text.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\visualization\styles.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\visualization\labels.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\visualization\io.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\climatology\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\climatology\_cli_common.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\climatology\xclim_reference.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\climatology\vpd.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\climatology\spei.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\climatology\long_term_climatology.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\climatology\human_heat_stress.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\climatology\heat_stress.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\compare_periods\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\compare_periods\periods.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\compare_periods\ensemble_periods.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\compare_datasets\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\compare_datasets\compare_datasets.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\pipeline.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\gee_check.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\cli.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\season_analysis\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\season_analysis\season_identity.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\season_analysis\seasons.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\season_analysis\ensemble.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\climate_statistics\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\climate_statistics\statistics.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\climate_statistics\ensemble_statistics.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\cache_inventory.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\fetch_data.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\data\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\transform_data\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\transform_data\transform_data.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\data\ggcmi_phase3\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\nex_gddp_batch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\multi_site.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\gee_xee_batch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\source_data.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\preprocess_data\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\preprocess_data\preprocess_data.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\ghcn_daily.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\gee_xee.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\gee.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\era_5.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\chirts.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\chirps.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\agera_5.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\runtime_notes.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\nex_gddp.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\nasa_power.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\imerg.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\gsod.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\soil_grid.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\nex_gddp_xee.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\tamsat.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\terraclimate.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\xee_common.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\utils\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\utils\settings.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\climate_toolkit\fetch_data\source_data\sources\utils\models.py

---

Module: apis/ (28 files)
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\main.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\dependencies.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\catalog.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\schemas\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\schemas\responses.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\routes\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\routes\statistics.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\routes\seasons.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\routes\hazards.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\routes\data.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\routes\compare_datasets.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\routes\compare.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\apis\routes\climatology.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\main.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\dependencies.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\catalog.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\schemas\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\schemas\responses.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\routes\climatology.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\routes\compare_datasets.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\routes\compare.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\routes\data.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\routes\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\routes\statistics.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\routes\seasons.py

---

Module: analysis/ (26 files)
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\run_nex_sanity_matrix.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\run_nex_parallel_optimization_benchmark.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\run_nex_gddp_xee_smoke.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\run_nex_gddp_many_points_ee.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\run_nex_gddp_ensemble_cache.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\run_nasa_power_zarr_benchmark.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\run_meteostat_probe.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\run_gsod_probe.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\run_gee_xee_batch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\report_auto_season_alignment.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\build_gsod_window_coverage_index.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\analysis\build_ggcmi_phase3_asset.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\build_gsod_window_coverage_index.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\build_ggcmi_phase3_asset.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\run_nex_gddp_xee_smoke.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\run_nex_gddp_many_points_ee.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\run_nex_gddp_ensemble_cache.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\run_nasa_power_zarr_benchmark.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\run_meteostat_probe.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\run_gsod_probe.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\run_gee_xee_batch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\report_auto_season_alignment.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\run_nex_sanity_matrix.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\run_nex_parallel_optimization_benchmark.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\analysis\__init__.py

---

Module: examples/ (176 files)
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\package_demo.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\era_yield_plot.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\era_yield_multisite.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\era_yield_analysis.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\era_plot.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\era_lte_workflow.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\era_lte_as_library.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\era_final_validate.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\era_fetch_data.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\era_extract_site_out.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\basic_usage.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\conftest.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\main.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\dependencies.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\apis\catalog.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\climate_toolkit\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\climate_toolkit\_resources.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_xee_common.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_xclim_reference_cli.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_vpd.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_thi.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_tamsat_logging.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_statistics_source_policy.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_station_verbose_kwarg.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_spei_cli.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_spei.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_soil_grid_cache.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_season_identity.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_season_analysis_ensemble_fixed.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_seasons_nex_gddp.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_preprocess_imports.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_pipeline.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_packaging_metadata.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_package_resources.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_package_import_hygiene.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_nex_gddp_xee_poc.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_nex_gddp_behavior.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_nex_gddp_batch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_nasa_power_cache.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_multi_site_contract.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_matplotlib_not_stubbed.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_lazy_package_roots.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_install_shape.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_human_heat_stress.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_historical_workers_surface.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_hazard_thresholds.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_ghcn_daily_station.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_ggcmi_crop_calendar.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_gee_xee_batch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_gee_no_auto_auth.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_gee_check.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_fetch_pipeline.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_fetch_model_resolution.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_fetch_climate_data_usability.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_era_lte_workflow.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_ensemble_statistics_scenario_validation.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_ensemble_hazards_import.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_ensemble_hazards_aggregation.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_distribution_artifacts.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_crop_registry_hazards.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_compare_periods_baseline.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_compare_datasets_source_policy.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_cli_dispatch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_climatology_typer_cli.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_climatology_output.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_cache_inventory.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_auto_season_alignment_report.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_api_smoke.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\examples\package_demo.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\examples\era_yield_plot.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\examples\era_yield_multisite.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\examples\era_yield_analysis.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\examples\era_plot.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\examples\era_lte_workflow.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\examples\era_lte_as_library.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\examples\era_final_validate.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\examples\era_fetch_data.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\examples\era_extract_site_out.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\climate_toolkit\fetch_data\preprocess_data\__init__.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\climate_toolkit\fetch_data\preprocess_data\preprocess_data.py

---

Module: tests/ (105 files)
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_xee_common.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_xclim_reference_cli.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_vpd.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_visualization.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_thi.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_tamsat_logging.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_statistics_source_policy.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_station_verbose_kwarg.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_spei_cli.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_spei.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_soil_grid_cache.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_season_identity.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_season_analysis_ensemble_fixed.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_seasons_nex_gddp.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_preprocess_imports.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_pipeline.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_packaging_metadata.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_package_resources.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_package_import_hygiene.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_nex_gddp_xee_poc.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_nex_gddp_behavior.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_nex_gddp_batch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_nasa_power_cache.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_multi_site_contract.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_matplotlib_not_stubbed.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_lazy_package_roots.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_install_shape.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_human_heat_stress.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_historical_workers_surface.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_hazard_thresholds.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_ghcn_daily_station.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_ggcmi_crop_calendar.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_gee_xee_batch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_gee_no_auto_auth.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_gee_check.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_fetch_pipeline.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_fetch_model_resolution.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_fetch_climate_data_usability.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_era_lte_workflow.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_ensemble_statistics_scenario_validation.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_ensemble_hazards_import.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_ensemble_hazards_aggregation.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_distribution_artifacts.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_crop_registry_hazards.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_compare_periods_baseline.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_compare_datasets_source_policy.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_cli_dispatch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_climatology_typer_cli.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_climatology_output.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_cache_inventory.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_auto_season_alignment_report.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\test_api_smoke.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\tests\conftest.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_xee_common.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_xclim_reference_cli.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_vpd.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_thi.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_tamsat_logging.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_statistics_source_policy.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_station_verbose_kwarg.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_spei_cli.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_spei.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_soil_grid_cache.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_season_identity.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_season_analysis_ensemble_fixed.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_seasons_nex_gddp.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_preprocess_imports.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_pipeline.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_packaging_metadata.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_package_resources.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_package_import_hygiene.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_nex_gddp_xee_poc.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_nex_gddp_behavior.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_nex_gddp_batch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_nasa_power_cache.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_multi_site_contract.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_matplotlib_not_stubbed.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_lazy_package_roots.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_install_shape.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_human_heat_stress.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_historical_workers_surface.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_hazard_thresholds.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_ghcn_daily_station.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_ggcmi_crop_calendar.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_gee_xee_batch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_gee_no_auto_auth.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_gee_check.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_fetch_pipeline.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_fetch_model_resolution.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_fetch_climate_data_usability.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_era_lte_workflow.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_ensemble_statistics_scenario_validation.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_ensemble_hazards_import.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_ensemble_hazards_aggregation.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_distribution_artifacts.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_crop_registry_hazards.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_compare_periods_baseline.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_compare_datasets_source_policy.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_cli_dispatch.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_climatology_typer_cli.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_climatology_output.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_cache_inventory.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_auto_season_alignment_report.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\test_api_smoke.py
c:\Users\Michel Rwema\Desktop\climate-toolkit\examples\climate-toolkit\tests\conftest.py

---

Module: root-level (1 file)
c:\Users\Michel Rwema\Desktop\climate-toolkit\conftest.py

---

Notes:
- The counts above reflect files found under each top-level folder using workspace search.
- Some files under `examples/climate-toolkit` mirror the main package; they're included under `examples/` to show duplication for demos.
- Full raw list of 336 paths is saved in `outputs/python_files.txt`.

#############################################################################################################################################

I'll update the plan and start by pasting the climate_toolkit module section.

Starting: *Paste `climate_toolkit/` section* (3/8)

**Pasting climate_toolkit (153 files):**
- __init__.py
- _resources.py
- __init__.py
- hazards.py
- ensemble_hazards.py
- __init__.py
- station_selector.py
- overrides.py
- gsod.py
- ghcn_daily.py
- download.py
- dem.py
- custom_station.py
- compare.py
- __init__.py
- registry.py
- ggcmi.py
- __init__.py
- text.py
- styles.py
- labels.py
- io.py
- __init__.py
- _cli_common.py
- xclim_reference.py
- vpd.py
- spei.py
- long_term_climatology.py
- human_heat_stress.py
- heat_stress.py
- __init__.py
- periods.py
- ensemble_periods.py
- __init__.py
- compare_datasets.py
- pipeline.py
- gee_check.py
- cli.py
- __init__.py
- season_identity.py
- seasons.py
- ensemble.py
- __init__.py
- statistics.py
- ensemble_statistics.py
- cache_inventory.py
- fetch_data.py
- __init__.py
- __init__.py
- __init__.py
- transform_data.py
- __init__.py
- nex_gddp_batch.py
- multi_site.py
- gee_xee_batch.py
- __init__.py
- source_data.py
- __init__.py
- preprocess_data.py
- ghcn_daily.py
- gee_xee.py
- gee.py
- era_5.py
- chirts.py
- chirps.py
- agera_5.py
- runtime_notes.py
- nex_gddp.py
- nasa_power.py
- imerg.py
- gsod.py
- soil_grid.py
- nex_gddp_xee.py
- tamsat.py
- terraclimate.py
- xee_common.py
- __init__.py
- settings.py
- models.py

#######
Updating the todo list to mark climate_toolkit done and apis in-progress.

Starting: *Paste `apis/` section* (4/8)

**Pasting apis (28 files):**
- __init__.py
- main.py
- dependencies.py
- catalog.py
- __init__.py
- responses.py
- __init__.py
- statistics.py
- seasons.py
- hazards.py
- data.py
- compare_datasets.py
- compare.py
- climatology.py
- __init__.py
- main.py
- dependencies.py
- catalog.py
- __init__.py
- responses.py
- climatology.py
- compare_datasets.py
- compare.py
- data.py
- __init__.py
- statistics.py
- seasons.py

##############
Updating the todo list to mark apis done and analysis in-progress, then pasting the analysis module.

Starting: *Paste `analysis/` section* (5/8)

**Pasting analysis (26 files):**
- __init__.py
- run_nex_sanity_matrix.py
- run_nex_parallel_optimization_benchmark.py
- run_nex_gddp_xee_smoke.py
- run_nex_gddp_many_points_ee.py
- run_nex_gddp_ensemble_cache.py
- run_nasa_power_zarr_benchmark.py
- run_meteostat_probe.py
- run_gsod_probe.py
- run_gee_xee_batch.py
- report_auto_season_alignment.py
- build_gsod_window_coverage_index.py
- build_ggcmi_phase3_asset.py
- build_gsod_window_coverage_index.py
- build_ggcmi_phase3_asset.py
- run_nex_gddp_xee_smoke.py
- run_nex_gddp_many_points_ee.py
- run_nex_gddp_ensemble_cache.py
- run_nasa_power_zarr_benchmark.py
- run_meteostat_probe.py
- run_gsod_probe.py
- run_gee_xee_batch.py
- report_auto_season_alignment.py
- run_nex_sanity_matrix.py
- run_nex_parallel_optimization_benchmark.py
- __init__.py

###############
Pasting the examples module now — updating progress and then listing its files.

Completed: *Paste `analysis/` section* (5/8)

**Pasting examples (176 files):**
- package_demo.py
- era_yield_plot.py
- era_yield_multisite.py
- era_yield_analysis.py
- era_plot.py
- era_lte_workflow.py
- era_lte_as_library.py
- era_final_validate.py
- era_fetch_data.py
- era_extract_site_out.py
- basic_usage.py
- conftest.py
- __init__.py
- main.py
- dependencies.py
- catalog.py
- __init__.py
- _resources.py
- test_xee_common.py
- test_xclim_reference_cli.py
- test_vpd.py
- test_thi.py
- test_tamsat_logging.py
- test_statistics_source_policy.py
- test_station_verbose_kwarg.py
- test_spei_cli.py
- test_spei.py
- test_soil_grid_cache.py
- test_season_identity.py
- test_season_analysis_ensemble_fixed.py
- test_seasons_nex_gddp.py
- test_preprocess_imports.py
- test_pipeline.py
- test_packaging_metadata.py
- test_package_resources.py
- test_package_import_hygiene.py
- test_nex_gddp_xee_poc.py
- test_nex_gddp_behavior.py
- test_nex_gddp_batch.py
- test_nasa_power_cache.py
- test_multi_site_contract.py
- test_matplotlib_not_stubbed.py
- test_lazy_package_roots.py
- test_install_shape.py
- test_human_heat_stress.py
- test_historical_workers_surface.py
- test_hazard_thresholds.py
- test_ghcn_daily_station.py
- test_ggcmi_crop_calendar.py
- test_gee_xee_batch.py
- test_gee_no_auto_auth.py
- test_gee_check.py
- test_fetch_pipeline.py
- test_fetch_model_resolution.py
- test_fetch_climate_data_usability.py
- test_era_lte_workflow.py
- test_ensemble_statistics_scenario_validation.py
- test_ensemble_hazards_import.py
- test_ensemble_hazards_aggregation.py
- test_distribution_artifacts.py
- test_crop_registry_hazards.py
- test_compare_periods_baseline.py
- test_compare_datasets_source_policy.py
- test_cli_dispatch.py
- test_climatology_typer_cli.py
- test_climatology_output.py
- test_cache_inventory.py
- test_auto_season_alignment_report.py
- test_api_smoke.py
- package_demo.py
- era_yield_plot.py
- era_yield_multisite.py
- era_yield_analysis.py
- era_plot.py
- era_lte_workflow.py
- era_lte_as_library.py
- era_final_validate.py
- era_fetch_data.py
- era_extract_site_out.py
- __init__.py
- preprocess_data.py

###################
Now marking tests as in-progress and then I'll paste its file list.

Starting: *Paste `tests/` section* (7/8)

**Pasting tests (105 files):**
- test_xee_common.py
- test_xclim_reference_cli.py
- test_vpd.py
- test_visualization.py
- test_thi.py
- test_tamsat_logging.py
- test_statistics_source_policy.py
- test_station_verbose_kwarg.py
- test_spei_cli.py
- test_spei.py
- test_soil_grid_cache.py
- test_season_identity.py
- test_season_analysis_ensemble_fixed.py
- test_seasons_nex_gddp.py
- test_preprocess_imports.py
- test_pipeline.py
- test_packaging_metadata.py
- test_package_resources.py
- test_package_import_hygiene.py
- test_nex_gddp_xee_poc.py
- test_nex_gddp_behavior.py
- test_nex_gddp_batch.py
- test_nasa_power_cache.py
- test_multi_site_contract.py
- test_matplotlib_not_stubbed.py
- test_lazy_package_roots.py
- test_install_shape.py
- test_human_heat_stress.py
- test_historical_workers_surface.py
- test_hazard_thresholds.py
- test_ghcn_daily_station.py
- test_ggcmi_crop_calendar.py
- test_gee_xee_batch.py
- test_gee_no_auto_auth.py
- test_gee_check.py
- test_fetch_pipeline.py
- test_fetch_model_resolution.py
- test_fetch_climate_data_usability.py
- test_era_lte_workflow.py
- test_ensemble_statistics_scenario_validation.py
- test_ensemble_hazards_import.py
- test_ensemble_hazards_aggregation.py
- test_distribution_artifacts.py
- test_crop_registry_hazards.py
- test_compare_periods_baseline.py
- test_compare_datasets_source_policy.py
- test_cli_dispatch.py
- test_climatology_typer_cli.py
- test_climatology_output.py
- test_cache_inventory.py
- test_auto_season_alignment_report.py
- test_api_smoke.py
- conftest.py
- test_xee_common.py
- test_xclim_reference_cli.py
- test_vpd.py
- test_thi.py
- test_tamsat_logging.py
- test_statistics_source_policy.py
- test_station_verbose_kwarg.py
- test_spei_cli.py
- test_spei.py
- test_soil_grid_cache.py
- test_season_identity.py
- test_season_analysis_ensemble_fixed.py
- test_seasons_nex_gddp.py
- test_preprocess_imports.py
- test_pipeline.py
- test_packaging_metadata.py
- test_package_resources.py
- test_package_import_hygiene.py
- test_nex_gddp_xee_poc.py
- test_nex_gddp_behavior.py
- test_nex_gddp_batch.py
- test_nasa_power_cache.py
- test_multi_site_contract.py
- test_matplotlib_not_stubbed.py
- test_lazy_package_roots.py
- test_install_shape.py
- test_human_heat_stress.py
- test_historical_workers_surface.py
- test_hazard_thresholds.py
- test_ghcn_daily_station.py
- test_ggcmi_crop_calendar.py
- test_gee_xee_batch.py
- test_gee_no_auto_auth.py
- test_gee_check.py
- test_fetch_pipeline.py
- test_fetch_model_resolution.py
- test_fetch_climate_data_usability.py
- test_era_lte_workflow.py
- test_ensemble_statistics_scenario_validation.py
- test_ensemble_hazards_import.py
- test_ensemble_hazards_aggregation.py
- test_distribution_artifacts.py
- test_crop_registry_hazards.py
- test_compare_periods_baseline.py
- test_compare_datasets_source_policy.py
- test_cli_dispatch.py
- test_climatology_typer_cli.py
- test_climatology_output.py
- test_cache_inventory.py
- test_auto_season_alignment_report.py
- test_api_smoke.py
- conftest.py
##############################

# Documentations

# Detailed file descriptions — `climate_toolkit` module

This file documents every Python file under the `climate_toolkit/` package with a one-line description to aid reproducibility and collaboration.

- `climate_toolkit/__init__.py`: Package initializer — top-level exports and package metadata.
- `climate_toolkit/_resources.py`: Package resource helpers (data/asset file access wrappers).
- `climate_toolkit/calculate_hazards/__init__.py`: Hazards subpackage init.
- `climate_toolkit/calculate_hazards/hazards.py`: Core hazard calculation routines and thresholds.
- `climate_toolkit/calculate_hazards/ensemble_hazards.py`: Ensemble aggregation for hazard products.
- `climate_toolkit/weather_station/__init__.py`: Weather-station utilities package init.
- `climate_toolkit/weather_station/station_selector.py`: Logic for selecting stations by criteria/metadata.
- `climate_toolkit/weather_station/overrides.py`: Station metadata overrides and local adjustments.
- `climate_toolkit/weather_station/gsod.py`: GSOD-specific station and data helpers.
- `climate_toolkit/weather_station/ghcn_daily.py`: GHCN-Daily adapter and parsing utilities.
- `climate_toolkit/weather_station/download.py`: Station data download routines and retry logic.
- `climate_toolkit/weather_station/dem.py`: DEM lookup and elevation utilities for stations.
- `climate_toolkit/weather_station/custom_station.py`: Helpers for adding/using custom station definitions.
- `climate_toolkit/weather_station/compare.py`: Station-to-station comparison utilities and diagnostics.
- `climate_toolkit/crop_calendar/__init__.py`: Crop-calendar package init.
- `climate_toolkit/crop_calendar/registry.py`: Crop calendar registry and lookup helpers.
- `climate_toolkit/crop_calendar/ggcmi.py`: GGCmi crop calendar presets and helpers.
- `climate_toolkit/visualization/__init__.py`: Visualization package init.
- `climate_toolkit/visualization/text.py`: Text-based plot helpers and annotations.
- `climate_toolkit/visualization/styles.py`: Plot style/theme definitions and defaults.
- `climate_toolkit/visualization/labels.py`: Axis/legend label utilities and formatting.
- `climate_toolkit/visualization/io.py`: Chart export and image I/O helpers.
- `climate_toolkit/climatology/__init__.py`: Climatology package init.
- `climate_toolkit/climatology/_cli_common.py`: Shared CLI helpers for climatology commands.
- `climate_toolkit/climatology/xclim_reference.py`: xclim reference wrappers and compatibility helpers.
- `climate_toolkit/climatology/vpd.py`: VPD (vapor pressure deficit) calculation routines.
- `climate_toolkit/climatology/spei.py`: SPEI index computation and utilities.
- `climate_toolkit/climatology/long_term_climatology.py`: Long-term climatology calculations and baselines.
- `climate_toolkit/climatology/human_heat_stress.py`: Human-heat-stress metrics and composites.
- `climate_toolkit/climatology/heat_stress.py`: Heat-stress calculations and helper functions.
- `climate_toolkit/compare_periods/__init__.py`: Compare-periods package init.
- `climate_toolkit/compare_periods/periods.py`: Utilities to define and compare time periods (baseline vs scenario).
- `climate_toolkit/compare_periods/ensemble_periods.py`: Ensemble-based period comparison helpers.
- `climate_toolkit/compare_datasets/__init__.py`: Dataset comparison package init.
- `climate_toolkit/compare_datasets/compare_datasets.py`: Tools to compare dataset outputs and source policies.
- `climate_toolkit/pipeline.py`: High-level pipeline orchestration and reusable pipeline steps.
- `climate_toolkit/gee_check.py`: Google Earth Engine connectivity and sanity checks.
- `climate_toolkit/cli.py`: Command-line entrypoints and CLI command dispatch.
- `climate_toolkit/season_analysis/__init__.py`: Season-analysis package init.
- `climate_toolkit/season_analysis/season_identity.py`: Season identification algorithms and metadata.
- `climate_toolkit/season_analysis/seasons.py`: Season definitions and season-level helpers.
- `climate_toolkit/season_analysis/ensemble.py`: Ensemble processing for season analysis.
- `climate_toolkit/climate_statistics/__init__.py`: Climate statistics package init.
- `climate_toolkit/climate_statistics/statistics.py`: Core climate-statistics computations (means, percentiles).
- `climate_toolkit/climate_statistics/ensemble_statistics.py`: Ensemble-level statistic aggregation and validation.
- `climate_toolkit/fetch_data/cache_inventory.py`: Cache inventory and listing utilities for fetched data.
- `climate_toolkit/fetch_data/fetch_data.py`: Main data fetching workflows and adapters orchestrator.
- `climate_toolkit/data/__init__.py`: Data helpers package init (data schema, constants).
- `climate_toolkit/fetch_data/__init__.py`: Fetch-data package init and exports.
- `climate_toolkit/fetch_data/transform_data/__init__.py`: Transform-data subpackage init.
- `climate_toolkit/fetch_data/transform_data/transform_data.py`: Data transformation utilities and column/format conversions.
- `climate_toolkit/data/ggcmi_phase3/__init__.py`: GGCmi phase-3 data helpers init.
- `climate_toolkit/fetch_data/nex_gddp_batch.py`: Batch orchestrator for NEX-GDDP fetches.
- `climate_toolkit/fetch_data/multi_site.py`: Multi-site fetch orchestration and parallelization helpers.
- `climate_toolkit/fetch_data/gee_xee_batch.py`: Batch runner for GEE/XEE fetch patterns.
- `climate_toolkit/fetch_data/source_data/__init__.py`: Source-data package init.
- `climate_toolkit/fetch_data/source_data/source_data.py`: Abstract source-data interfaces and common utilities.
- `climate_toolkit/fetch_data/preprocess_data/__init__.py`: Preprocess package init.
- `climate_toolkit/fetch_data/preprocess_data/preprocess_data.py`: Data preprocessing steps, cleaning and interpolation.
- `climate_toolkit/fetch_data/source_data/sources/ghcn_daily.py`: Adapter for GHCN-Daily data source.
- `climate_toolkit/fetch_data/source_data/sources/gee_xee.py`: Adapter for GEE XEE-specific sources.
- `climate_toolkit/fetch_data/source_data/sources/gee.py`: Google Earth Engine source adapter.
- `climate_toolkit/fetch_data/source_data/sources/era_5.py`: ERA5 data source adapter and download logic.
- `climate_toolkit/fetch_data/source_data/sources/chirts.py`: CHIRTS data source adapter.
- `climate_toolkit/fetch_data/source_data/sources/chirps.py`: CHIRPS data source adapter.
- `climate_toolkit/fetch_data/source_data/sources/agera_5.py`: AGERA5 (or similar) data source adapter.
- `climate_toolkit/fetch_data/runtime_notes.py`: Runtime notes and operational tips for fetches.
- `climate_toolkit/fetch_data/source_data/sources/nex_gddp.py`: NEX-GDDP source adapter.
- `climate_toolkit/fetch_data/source_data/sources/nasa_power.py`: NASA POWER source adapter.
- `climate_toolkit/fetch_data/source_data/sources/imerg.py`: IMERG precipitation source adapter.
- `climate_toolkit/fetch_data/source_data/sources/gsod.py`: GSOD data source wrapper.
- `climate_toolkit/fetch_data/source_data/sources/soil_grid.py`: SoilGrids data adapter and helpers.
- `climate_toolkit/fetch_data/source_data/sources/nex_gddp_xee.py`: NEX-GDDP XEE adapter for Earth Engine exports.
- `climate_toolkit/fetch_data/source_data/sources/tamsat.py`: TAMSAT rainfall source adapter.
- `climate_toolkit/fetch_data/source_data/sources/terraclimate.py`: TerraClimate data adapter.
- `climate_toolkit/fetch_data/source_data/sources/xee_common.py`: Common helpers for XEE-sourced adapters.
- `climate_toolkit/fetch_data/source_data/sources/utils/__init__.py`: Utilities package init for source adapters.
- `climate_toolkit/fetch_data/source_data/sources/utils/settings.py`: Adapter settings, defaults, and credentials helpers.
- `climate_toolkit/fetch_data/source_data/sources/utils/models.py`: Data models and lightweight pydantic/dataclass schemas for adapters.

