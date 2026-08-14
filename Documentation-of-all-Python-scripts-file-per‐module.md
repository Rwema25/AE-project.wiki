# Detailed file descriptions — `climate_toolkit` module

This file documents every Python file under the `climate_toolkit/` package with a one-line description to aid reproducibility and collaboration.

`climate_toolkit/__init__.py`: Package initializer — top-level exports and package metadata.

Purpose: central package exports, version, and lazy imports.
Key symbols: `__all__`, package `__version__`.
Inputs/Outputs: none at runtime; exposes module API.

`climate_toolkit/_resources.py`: Package resource helpers (data/asset file access wrappers).

Purpose: locate and load bundled example assets.
Key APIs: `resource_path()`, helper to open package data files.
Inputs: resource names. Outputs: file paths/streams.

`climate_toolkit/calculate_hazards/__init__.py`: Hazards subpackage init.

Purpose: export hazards subpackage symbols.

`climate_toolkit/calculate_hazards/hazards.py`: Core hazard calculation routines and thresholds.

Purpose: compute thresholds (e.g., heat/humidity hazards) and flagging logic.
Key functions: `compute_hazard()`, `apply_thresholds()`.
Inputs: timeseries DataFrames/xarray. Outputs: flagged DataFrame / hazard masks.

`climate_toolkit/calculate_hazards/ensemble_hazards.py`: Ensemble aggregation for hazard products.

Purpose: aggregate per-member hazard flags into ensemble summaries (frequency, majority).
Key functions: `ensemble_agreement()`, `aggregate_hazard()`.

`climate_toolkit/weather_station/__init__.py`: Weather-station utilities package init.

Purpose: package exports for station helpers.

`climate_toolkit/weather_station/station_selector.py`: Logic for selecting stations by criteria/metadata.

Purpose: filter and rank stations for a site selection.
Key: `select_station_by_distance()`, metadata filters.
Inputs: station catalog CSV, lat/lon. Outputs: station id(s).

`climate_toolkit/weather_station/overrides.py`: Station metadata overrides and local adjustments.

Purpose: apply manual metadata fixes to known station records.
Key: `apply_overrides()`.

`climate_toolkit/weather_station/gsod.py`: GSOD-specific station and data helpers.

Purpose: parse GSOD station outputs, reformat dates and units.
Key: reader helpers returning DataFrames.

`climate_toolkit/weather_station/ghcn_daily.py`: GHCN-Daily adapter and parsing utilities.

Purpose: read and normalize GHCN-Daily records for downstream processing.
Key: `read_ghcn_daily()`.

`climate_toolkit/weather_station/download.py`: Station data download routines and retry logic.

Purpose: reliable download wrapper with backoff for station files.
Key: `download_station_data()`.

`climate_toolkit/weather_station/dem.py`: DEM lookup and elevation utilities for stations.

Purpose: obtain elevation for station coordinates using local DEM caches or remote APIs.

`climate_toolkit/weather_station/custom_station.py`: Helpers for adding/using custom station definitions.

Purpose: register and use local/custom station definitions in pipelines.

`climate_toolkit/weather_station/compare.py`: Station-to-station comparison utilities and diagnostics.

Purpose: compute pairwise differences, basic QC metrics, and plotting helpers.

`climate_toolkit/crop_calendar/__init__.py`: Crop-calendar package init.

Purpose: expose crop calendar registry and helpers.

`climate_toolkit/crop_calendar/registry.py`: Crop calendar registry and lookup helpers.

Purpose: manage crop calendar presets and lookup by crop/country.
Key: `get_calendar()`.

`climate_toolkit/crop_calendar/ggcmi.py`: GGCmi crop calendar presets and helpers.

Purpose: provide GGCmi presets and small compatibility functions.

`climate_toolkit/visualization/__init__.py`: Visualization package init.

Purpose: export plotting helpers and default styles.

`climate_toolkit/visualization/text.py`: Text-based plot helpers and annotations.

Purpose: provide annotation helpers for plots (title blocks, captions).

`climate_toolkit/visualization/styles.py`: Plot style/theme definitions and defaults.

Purpose: centralized Matplotlib/Seaborn style definitions used across examples.

`climate_toolkit/visualization/labels.py`: Axis/legend label utilities and formatting.

Purpose: consistent label formatting, units and axis tick helpers.

`climate_toolkit/visualization/io.py`: Chart export and image I/O helpers.

Purpose: export charts with consistent DPI, transparent backgrounds and metadata embedding.

`climate_toolkit/climatology/__init__.py`: Climatology package init.

Purpose: export climatology calculation entrypoints.

`climate_toolkit/climatology/_cli_common.py`: Shared CLI helpers for climatology commands.

Purpose: parse CLI args, common options, and shared validation routines.

`climate_toolkit/climatology/xclim_reference.py`: xclim reference wrappers and compatibility helpers.

Purpose: normalize xclim-based computations and handle difference between xclim versions.

`climate_toolkit/climatology/vpd.py`: VPD (vapor pressure deficit) calculation routines.

Purpose: compute VPD from temperature and humidity inputs.
Key: `compute_vpd()` returning DataArray/DataFrame.

`climate_toolkit/climatology/spei.py`: SPEI index computation and utilities.

Purpose: SPEI index implementation with option to use `xclim` or fallback routines.

`climate_toolkit/climatology/long_term_climatology.py`: Long-term climatology calculations and baselines.

Purpose: compute baseline climatologies (mean, std, seasonal cycles) used for anomalies.

`climate_toolkit/climatology/human_heat_stress.py`: Human-heat-stress metrics and composites.

Purpose: compute THI, apparent temperature and related composite risk metrics.

`climate_toolkit/climatology/heat_stress.py`: Heat-stress calculations and helper functions.

Purpose: lower-level heat stress computations used by higher-level wrappers.

`climate_toolkit/compare_periods/__init__.py`: Compare-periods package init.

Purpose: export compare-periods helpers.

`climate_toolkit/compare_periods/periods.py`: Utilities to define and compare time periods (baseline vs scenario).

Purpose: define baseline and scenario slices; utilities to compute deltas.

`climate_toolkit/compare_periods/ensemble_periods.py`: Ensemble-based period comparison helpers.

Purpose: aggregate period comparisons across ensemble members and compute uncertainty bounds.

`climate_toolkit/compare_datasets/__init__.py`: Dataset comparison package init.

Purpose: export dataset comparison functions.

`climate_toolkit/compare_datasets/compare_datasets.py`: Tools to compare dataset outputs and source policies.

Purpose: compare variables across datasets, produce difference maps and summary statistics.

`climate_toolkit/pipeline.py`: High-level pipeline orchestration and reusable pipeline steps.

Purpose: provide composable pipeline steps used by CLI and examples.
Key: `run_pipeline()` and step registration helpers.

`climate_toolkit/gee_check.py`: Google Earth Engine connectivity and sanity checks.

Purpose: validate GEE credentials, test small tile fetches and raise clear errors for missing auth.

`climate_toolkit/cli.py`: Command-line entrypoints and CLI command dispatch.

Purpose: defines CLI commands, subparsers, and maps to library entrypoints used in examples.
Key: `main()` and subcommands like `fetch`, `climatology`, `plot`.

`climate_toolkit/season_analysis/__init__.py`: Season-analysis package init.

Purpose: export season-analysis API.

`climate_toolkit/season_analysis/season_identity.py`: Season identification algorithms and metadata.

Purpose: detect season start/end dates from time series using configurable heuristics.

`climate_toolkit/season_analysis/seasons.py`: Season definitions and season-level helpers.

Purpose: utilities for slicing seasonal windows and labeling seasons in outputs.

`climate_toolkit/season_analysis/ensemble.py`: Ensemble processing for season analysis.

Purpose: apply season detection across ensemble members and summarize metrics.

`climate_toolkit/climate_statistics/__init__.py`: Climate statistics package init.

Purpose: export statistics API.

`climate_toolkit/climate_statistics/statistics.py`: Core climate-statistics computations (means, percentiles).

Purpose: compute descriptive stats across time and space; utilities accept xarray/pandas inputs.

`climate_toolkit/climate_statistics/ensemble_statistics.py`: Ensemble-level statistic aggregation and validation.

Purpose: aggregate per-member stats into ensemble summaries and compute confidence intervals.

`climate_toolkit/fetch_data/cache_inventory.py`: Cache inventory and listing utilities for fetched data.

Purpose: inspect and list cached artifacts with timestamps and checksums to aid reproducibility.

`climate_toolkit/fetch_data/fetch_data.py`: Main data fetching workflows and adapters orchestrator.

Purpose: orchestrate adapter selection, caching, fetching and basic validation. Key: `fetch()` entrypoint.

`climate_toolkit/data/__init__.py`: Data helpers package init (data schema, constants).

Purpose: export data schemas, common column names and units.

`climate_toolkit/fetch_data/__init__.py`: Fetch-data package init and exports.

Purpose: package exports for fetch subsystem.

`climate_toolkit/fetch_data/transform_data/__init__.py`: Transform-data subpackage init.

Purpose: export transform helpers.

`climate_toolkit/fetch_data/transform_data/transform_data.py`: Data transformation utilities and column/format conversions.

Purpose: normalize column names, unit conversions, and temporal resampling helpers.

`climate_toolkit/data/ggcmi_phase3/__init__.py`: GGCmi phase-3 data helpers init.

Purpose: package init for GGCmi-specific resources.

`climate_toolkit/fetch_data/nex_gddp_batch.py`: Batch orchestrator for NEX-GDDP fetches.

Purpose: orchestrate chunked fetches, parallelization and caching for NEX-GDDP datasets.

`climate_toolkit/fetch_data/multi_site.py`: Multi-site fetch orchestration and parallelization helpers.

Purpose: run fetch pipelines for many sites with concurrency controls and per-site logging.

`climate_toolkit/fetch_data/gee_xee_batch.py`: Batch runner for GEE/XEE fetch patterns.

Purpose: orchestrate Earth Engine export-based workflows and handle local retrieval of exports.

`climate_toolkit/fetch_data/source_data/__init__.py`: Source-data package init.

Purpose: export source adapter interfaces.

`climate_toolkit/fetch_data/source_data/source_data.py`: Abstract source-data interfaces and common utilities.

Purpose: base classes, adapter registration and shared helpers used by all source adapters.

`climate_toolkit/fetch_data/preprocess_data/__init__.py`: Preprocess package init.

Purpose: export preprocessing steps.

`climate_toolkit/fetch_data/preprocess_data/preprocess_data.py`: Data preprocessing steps, cleaning and interpolation.

Purpose: fill gaps, unit-fix, and basic QC steps applied before analysis.

`climate_toolkit/fetch_data/source_data/sources/ghcn_daily.py`: Adapter for GHCN-Daily data source.

Purpose: implement data access, parsing and normalization for GHCN-Daily; key: `GHCNAdapter`.

`climate_toolkit/fetch_data/source_data/sources/gee_xee.py`: Adapter for GEE XEE-specific sources.

Purpose: Earth Engine export adapter helpers and post-processing of exported artifacts.

`climate_toolkit/fetch_data/source_data/sources/gee.py`: Google Earth Engine source adapter.

Purpose: direct GEE queries and small tile fetch helpers; includes auth helpers.

`climate_toolkit/fetch_data/source_data/sources/era_5.py`: ERA5 data source adapter and download logic.

Purpose: ERA5 query construction, CEDA/ CDS integration and local caching helpers.

`climate_toolkit/fetch_data/source_data/sources/chirts.py`: CHIRTS data source adapter.

Purpose: CHIRTS data retrieval and regridding helpers.

`climate_toolkit/fetch_data/source_data/sources/chirps.py`: CHIRPS data source adapter.

Purpose: CHIRPS access and local caching adapter.

`climate_toolkit/fetch_data/source_data/sources/agera_5.py`: AGERA5 (or similar) data source adapter.

Purpose: adapter for a regionally-hosted ERA-like product (naming follows repository conventions).

`climate_toolkit/fetch_data/runtime_notes.py`: Runtime notes and operational tips for fetches.

Purpose: human-readable tips, known issues and recommended runtime flags for fetch operations.

`climate_toolkit/fetch_data/source_data/sources/nex_gddp.py`: NEX-GDDP source adapter.

Purpose: adapter for NEX-GDDP gridded datasets with indexing and member handling.

`climate_toolkit/fetch_data/source_data/sources/nasa_power.py`: NASA POWER source adapter.

Purpose: NASA POWER temporal query and variable mapping.

`climate_toolkit/fetch_data/source_data/sources/imerg.py`: IMERG precipitation source adapter.

Purpose: IMERG-specific download and accumulation routines.

`climate_toolkit/fetch_data/source_data/sources/gsod.py`: GSOD data source wrapper.

Purpose: GSOD station-level data adapter used by weather-station flows.

`climate_toolkit/fetch_data/source_data/sources/soil_grid.py`: SoilGrids data adapter and helpers.

Purpose: download and map soil property rasters to station/sample points.

`climate_toolkit/fetch_data/source_data/sources/nex_gddp_xee.py`: NEX-GDDP XEE adapter for Earth Engine exports.

Purpose: helper for Earth Engine based NEX-GDDP exports and retrieval.

`climate_toolkit/fetch_data/source_data/sources/tamsat.py`: TAMSAT rainfall source adapter.

Purpose: TAMSAT data access and local conversion to repo standard formats.

`climate_toolkit/fetch_data/source_data/sources/terraclimate.py`: TerraClimate data adapter.

Purpose: TerraClimate access and standardization.

`climate_toolkit/fetch_data/source_data/sources/xee_common.py`: Common helpers for XEE-sourced adapters.

Purpose: shared utilities for adapters that use Earth Engine export workflows.

`climate_toolkit/fetch_data/source_data/sources/utils/__init__.py`: Utilities package init for source adapters.

Purpose: small helper exports used by multiple adapters.

`climate_toolkit/fetch_data/source_data/sources/utils/settings.py`: Adapter settings, defaults, and credentials helpers.

Purpose: centralize adapter configuration, default timeouts, and env var names.

`climate_toolkit/fetch_data/source_data/sources/utils/models.py`: Data models and lightweight pydantic/dataclass schemas for adapters.

Purpose: typed schemas used for adapter inputs/outputs and simple validation.

----

Additional module-level notes (concise)

- Purpose: library of reusable components for fetching, transforming, analyzing and visualizing climate data; designed for both CLI-driven workflows and programmatic use in notebooks/pipelines.

- Main dependencies: see `requirements.txt` and `pyproject.toml` for pinned versions; notable heavy deps include `xarray`, `pandas`, `numpy`, `xclim`, `netCDF4`, and `rasterio` (optional for some sources).

- Typical inputs: site manifests (CSV), remote dataset identifiers (e.g., ERA5, NEX-GDDP, NASA POWER), and local cache directories. Typical outputs: NetCDF, CSV summaries, PNG plots, and small JSON metadata files.

- Cache & reproducibility: use `fetch_data/cache_inventory.py` to inspect cached raw inputs; include cache hashes or timestamps when publishing results to ensure reproducibility.

- Runtime notes: many fetchers are I/O bound; run in environments with stable network and sufficient disk for temporary zarr/NetCDF files. For ensemble workflows prefer machines with >=8 CPU and 16GB RAM or use cloud workers.

- Testing: run `pytest -q` from repo root. Mock external sources where possible (see tests that use `examples/` fixtures). Add tests for new adapters and small example datasets.

- Contribution: open a PR with a short description, add unit tests, and update this document if you add/remove top-level modules or adapters. Label PRs that add new external source credentials or third-party integrations.

- Contact / Issues: file GitHub issues with reproducible steps and minimal data snippets. For private data or credentials, share a redacted example and instructions for re-running locally.

----

# Detailed file descriptions — `apis` module

This file documents every Python file under the `apis/` package with a concise Purpose, Key APIs, Inputs/Outputs, and short notes to aid reproducibility and contributor onboarding.

`apis/__init__.py`: API package initializer.

Purpose: package exports and FastAPI app factory accessors.
Key symbols: `get_app()` (if present), package-level metadata.
Inputs/Outputs: none; exposes routers and schema exports.

`apis/main.py`: FastAPI application entrypoint and server wiring.

Purpose: create and configure the FastAPI `app`, include routers, and set startup/shutdown handlers.
Key functions: `create_app()`, `app` instance, Uvicorn launch helper (optional).
Inputs: configuration / env vars. Outputs: ASGI `app`.
Notes: used by `uvicorn apis.main:app` in examples or deployment.

`apis/dependencies.py`: Dependency injection helpers for endpoints.

Purpose: provide reusable FastAPI `Depends` providers (DB clients, config, auth checks).
Key symbols: `get_settings()`, `get_catalog()`, authentication dependencies.
Inputs: environment, request context. Outputs: typed objects injected into route handlers.

`apis/catalog.py`: Dataset / site catalog utilities exposed to the API.

Purpose: load and query catalog entries used by endpoints (site metadata, manifests).
Key APIs: `Catalog` class or `load_catalog()`, query helpers like `get_site()`.
Inputs: catalog file paths or registered registries. Outputs: dict/list of catalog entries or pydantic models.

`apis/schemas/responses.py`: Pydantic response models and shared schemas.

Purpose: define request/response shapes, validation, and OpenAPI models used by routes.
Key classes: response models for `statistics`, `climatology`, `hazards`, `data` endpoints.
Inputs/Outputs: typed model classes used by FastAPI to validate and document endpoints.

`apis/routes/__init__.py`: Routes package initializer.

Purpose: central router aggregation or exports for subrouters.

`apis/routes/statistics.py`: Endpoints for climate statistics.

Purpose: expose statistics endpoints (means, percentiles, time-series summaries).
Key endpoints: `/statistics/{site}`, `/statistics/aggregate`.
Inputs: query params (site id, variable, period). Outputs: JSON payload with stats or links to NetCDF/CSV artifacts.

`apis/routes/seasons.py`: Season analysis endpoints.

Purpose: run season-detection algorithms and return season metadata or series.
Key endpoints: `/seasons/{site}`.
Inputs: site id, date-range, algorithm options. Outputs: season boundaries, metrics JSON.

`apis/routes/hazards.py`: Hazards calculation endpoints.

Purpose: trigger hazard computation (or return cached results) for a site/period.
Key endpoints: `/hazards/{site}`.
Inputs: site, hazard type, thresholds. Outputs: hazard masks, summary counts, or downloadable artifacts.

`apis/routes/data.py`: Data access and fetch endpoints.

Purpose: provide data downloads, previews, and fetch-status endpoints for underlying fetch workflows.
Key endpoints: `/data/fetch`, `/data/{site}/timeseries`.
Inputs: source id, site, variables, period. Outputs: CSV/NetCDF downloads or JSON pointers to cached assets.

`apis/routes/compare_datasets.py`: Endpoints for dataset comparisons.

Purpose: compare variables across two datasets and return diffs or summary stats.
Key endpoints: `/compare/datasets`.
Inputs: dataset identifiers, variable names, spatial/temporal selectors. Outputs: JSON summaries and optional artifact links.

`apis/routes/compare.py`: Higher-level comparison endpoints (periods, scenarios).

Purpose: orchestrate compare-periods flows and return aggregated deltas.
Key endpoints: `/compare/periods`.
Inputs: baseline/scenario period specs, site list. Outputs: delta summaries, confidence intervals.

`apis/routes/climatology.py`: Climatology endpoints and baseline retrieval.

Purpose: compute or return climatology baselines and anomalies for requested sites/vars.
Key endpoints: `/climatology/{site}`.
Inputs: site, variable, baseline period. Outputs: climatology arrays, anomaly CSV/NetCDF.

----

Additional notes

- Deployment: `apis/main.py` is intended as the ASGI entrypoint; set host/port and run with `uvicorn apis.main:app` or via container startup commands.
- Authentication & rate-limiting: `apis/dependencies.py` may include token checks or API-key dependencies — validate before exposing public endpoints.
- OpenAPI: Pydantic models in `apis/schemas` drive accurate OpenAPI docs; run the app and visit `/docs` for interactive exploration.
- Examples: see `examples/climate-toolkit/apis/` for a runnable minimal example of the API wiring.

# Detailed file descriptions — `analysis` module

This file documents the Python scripts under the repository `analysis/` folder. These are one-off analysis, benchmarking, or asset-building scripts used for internal investigations, benchmarks, and reproducibility artifacts.

`analysis/__init__.py`: Analysis package initializer.

Purpose: package marker; may export helper utilities for analysis scripts.

`analysis/run_nex_sanity_matrix.py`: Script to build or validate the NEX sanity matrix.

Purpose: runs sanity checks over NEX ensemble members and produces a matrix summarizing available variables, completeness, and quick diagnostics.
Inputs: NEX manifest(s), local cache. Outputs: CSV/JSON matrix and summary plots.

`analysis/run_nex_parallel_optimization_benchmark.py`: Parallelization benchmark for NEX fetches.

Purpose: benchmark different parallel strategies for fetching and processing many NEX points; collects timing and memory metrics.
Inputs: sample site list. Outputs: benchmark results (CSV/JSON) and plotted comparisons.

`analysis/run_nex_gddp_xee_smoke.py`: Smoke-test harness for NEX-GDDP Earth Engine exports.

Purpose: quick end-to-end check that XEE export workflows and retrieval logic function for a small site set.
Inputs: example site manifest; Outputs: small exported artifacts and success/failure logs.

`analysis/run_nex_gddp_many_points_ee.py`: Large-point NEX-GDDP Earth Engine execution script.

Purpose: one-off script to run NEX-GDDP fetches for many points using Earth Engine pipelines; includes chunking and retry logic.
Inputs: site manifest, EE credentials. Outputs: exported zarr/NetCDF artifacts and logs.

`analysis/run_nex_gddp_ensemble_cache.py`: Build/inspect ensemble cache for NEX-GDDP.

Purpose: precompute and cache ensemble members for downstream analysis and speed up repeated experiments.
Inputs: model member list and cache path. Outputs: cached artifacts and inventory records.

`analysis/run_nasa_power_zarr_benchmark.py`: NASA POWER zarr performance benchmark.

Purpose: measure performance and IO characteristics of NASA POWER zarr access patterns; used to choose chunking and caching parameters.
Inputs: small site list and variable selection. Outputs: benchmark CSV and plots.

`analysis/run_meteostat_probe.py`: Probe script for Meteostat station/data checks.

Purpose: test access and basic parsing for Meteostat-derived station data; used to validate assumptions for station flows.
Inputs: station ids. Outputs: small CSVs and debug logs.

`analysis/run_gsod_probe.py`: Probe script for GSOD data access and parsing.

Purpose: verify GSOD read/transform code paths and measure coverage across windows. Outputs: coverage CSV and example transformed files.

`analysis/run_gee_xee_batch.py`: Orchestrate GEE/XEE batch experiments from analysis context.

Purpose: run larger Earth Engine export experiments used by analysis and benchmarking; includes export submission and result collection logic.
Inputs: export manifest, EE auth. Outputs: exported artifacts and status reports.

`analysis/report_auto_season_alignment.py`: Investigation script for season alignment diagnostics.

Purpose: analyze automatic season-detection alignment against reference calendars and produce report artifacts used in `analysis/issue` notes.
Inputs: timeseries inputs and calendar presets. Outputs: diagnostic CSVs and plots.

`analysis/build_gsod_window_coverage_index.py`: Build window-coverage index for GSOD data.

Purpose: compute station-level window coverage indices that indicate data availability across time windows; used by examples and QC tools.
Inputs: GSOD station files or catalog. Outputs: CSV index and small DB index.

`analysis/build_ggcmi_phase3_asset.py`: Build GGCmi Phase-3 example asset used in demos.

Purpose: assemble curated GGCmi asset files and metadata used by examples and benchmarks. Inputs: source GGCmi tables. Outputs: packaged asset files and manifests.

----

Notes

- The `analysis/` scripts are primarily intended for maintainers and reproducibility checks; they are not all packaged as library functions and may have ad-hoc CLI args.
- Several scripts have near-duplicates under `examples/climate-toolkit/analysis/` for runnable examples; consult those when reproducing analyses.
- To run the scripts, ensure required credentials (e.g., Earth Engine) and dependencies from `requirements.txt` are available. Run via:

```bash
python analysis/run_gsod_probe.py --help
python analysis/run_nex_sanity_matrix.py
```
# Detailed file descriptions — `examples/` folder

This file documents runnable example scripts included in `examples/` to demonstrate typical usages of the library, reproduce analysis flows, and provide test fixtures for CI.

Top-level example scripts

`examples/package_demo.py`: Minimal package usage demo.

Purpose: show how to import and call the library programmatically for quick smoke tests.
Inputs: none (uses bundled example manifests). Outputs: printed summaries or small plot files.

`examples/basic_usage.py`: Basic usage walkthrough for common APIs.

Purpose: example-driven tutorial demonstrating fetch → compute → plot simple workflow. Inputs: example site list. Outputs: CSV/PNG artifacts.

`examples/era_fetch_data.py`: ERA data fetch example.

Purpose: demonstrates calling `fetch_data.fetch()` for ERA sources, caching behavior, and basic validation. Inputs: sample site manifest and credentials (if needed). Outputs: NetCDF/zarr artifacts.

`examples/era_plot.py`: Plotting example for ERA-derived outputs.

Purpose: create example visualizations (time-series, seasonal cycles) from ERA fetch outputs. Inputs: pre-fetched data path. Outputs: PNG plots.

`examples/era_yield_analysis.py`, `examples/era_yield_plot.py`, `examples/era_yield_multisite.py`: Yield-analysis examples.

Purpose: demonstrate combining ERA-derived climate indicators with simple yield summary calculations and multi-site plotting.

`examples/era_lte_workflow.py`, `examples/era_lte_as_library.py`: LTE (long-term-evaluation) workflow examples.

Purpose: show a full LTE workflow as a script and as reusable library calls, respectively.

`examples/era_final_validate.py`: Validation checks for final-era outputs.

Purpose: run final-stage validation checks and example comparisons against known references.

`examples/era_extract_site_out.py`: Site extraction helper example.

Purpose: demonstrate extracting per-site slices from gridded outputs and writing site-level CSVs.

Examples subfolder: `examples/climate-toolkit/`

Purpose: a runnable copy/mirror of minimal API wiring for tests and CI. Contains `conftest.py`, a small packaged `climate_toolkit/` shadow package, and an `apis/` example set to run the FastAPI app locally. Use these for integration tests and example-driven development.

Notes about many smaller example scripts

- The `examples/` folder contains many scripts that mirror package functionality or show variants (parallel runs, different site manifests, small benchmarks). Use `grep` or an editor to locate an example matching the intended workflow.
- Example scripts are intentionally lightweight and sometimes rely on canned test fixtures in `examples/` or `outputs/`. When reproducing, use the `examples/climate-toolkit/` set for fully self-contained runs.

Run instructions

Ensure dependencies from `requirements.txt` are installed and any required credentials (Earth Engine, CDS) are configured. Common commands:

```bash
python examples/basic_usage.py
python examples/era_fetch_data.py --sites examples/sites/sample_manifest.csv
uvicorn examples/climate-toolkit/apis/main:app --reload
```

# Detailed file descriptions — `tests/` folder

This file documents the test files under `tests/` with concise Purpose and Inputs notes to help maintainers and contributors understand test coverage and how to run specific suites.

`tests/test_distribution_artifacts.py`

Purpose: verify packaged distribution artifacts include expected files and metadata.
Inputs: built distribution files (wheel/sdist) or package directory. Outputs: pass/fail assertions.

`tests/test_crop_registry_hazards.py`

Purpose: test crop calendar registry integration with hazard classification logic.
Inputs: crop registry fixtures and hazard presets. Outputs: assertions that registry lookups return expected calendars.

`tests/test_compare_periods_baseline.py`

Purpose: test period-slicing and baseline vs scenario delta computations.
Inputs: synthetic time series fixtures and baseline/scenario specs. Outputs: delta arrays and statistics.

`tests/test_compare_datasets_source_policy.py`

Purpose: validate dataset comparison helpers respect source policies and masking rules.
Inputs: small dataset fixtures and policy configs. Outputs: comparison summaries.

`tests/test_cli_dispatch.py`

Purpose: ensure CLI command dispatch and top-level `main()` routing behave as expected.
Inputs: CLI argv fixtures. Outputs: exit codes and invoked subcommand side-effects.

`tests/test_climatology_typer_cli.py`

Purpose: test CLI entrypoints for climatology commands (Typer-based) including arg parsing.
Inputs: CLI args and example manifests. Outputs: produced files or return codes.

`tests/test_climatology_output.py`

Purpose: verify climatology output formats (NetCDF/CSV) and basic content expectations.
Inputs: climatology function outputs or small fixture datasets. Outputs: serialized files and metadata checks.

`tests/test_cache_inventory.py`

Purpose: test cache inventory listing, checksum calculation and timestamp parsing.
Inputs: temporary cache directories with sample files. Outputs: inventory records and checksums.

`tests/test_auto_season_alignment_report.py`

Purpose: test the analysis/report that checks season-detection alignment against reference calendars.
Inputs: time series fixtures and calendar presets. Outputs: diagnostic CSVs or report objects.

`tests/test_api_smoke.py`

Purpose: lightweight API smoke tests for `apis/` endpoints (startup + basic GETs).
Inputs: FastAPI test client fixture. Outputs: HTTP status checks and simple response bodies.

`tests/test_xee_common.py`

Purpose: unit tests for XEE common helper utilities used by Earth Engine export adapters.
Inputs: small manifest fixtures. Outputs: validated helper return values.

`tests/test_xclim_reference_cli.py`

Purpose: test CLI wrappers that call `xclim`-based routines, including version compatibility fallbacks.
Inputs: CLI args and optional xclim version mocks. Outputs: run results and fallback behavior.

`tests/test_vpd.py`

Purpose: unit tests for VPD calculation routines and edge-case handling.
Inputs: temperature and humidity arrays fixtures. Outputs: numeric assertions.

`tests/test_visualization.py`

Purpose: test visualization helpers for label formatting, styles, and plotting I/O.
Inputs: small plotting data fixtures. Outputs: generated figure objects and saved files.

`tests/test_thi.py`

Purpose: test THI and heat-stress metric computations against known references.
Inputs: temperature/humidity fixtures. Outputs: numeric comparisons and thresholds.

`tests/test_tamsat_logging.py`

Purpose: ensure TAMSAT adapter logs and error handling behave as expected.
Inputs: mocked TAMSAT responses and adapter configs. Outputs: captured logs and error paths.

`tests/test_statistics_source_policy.py`

Purpose: validate statistics aggregation respects dataset source policies and masking.
Inputs: sample datasets and policy rules. Outputs: aggregated stats.

`tests/test_station_verbose_kwarg.py`

Purpose: test station helper APIs that accept a `verbose` flag for logging/diagnostics.
Inputs: station fixtures and verbose toggles. Outputs: captured logging output.

`tests/test_spei_cli.py`

Purpose: test CLI wrappers around SPEI computations and fallback behavior.
Inputs: CLI args and small sample inputs. Outputs: generated SPEI outputs or exit codes.

`tests/test_spei.py`

Purpose: unit tests for SPEI index calculations and fallback implementations.
Inputs: rainfall and PET fixtures. Outputs: time series and index arrays.

`tests/test_runtime_notes.py`

Purpose: verify `fetch_data/runtime_notes.py` contents and example formatting.
Inputs: runtime notes file or module. Outputs: parsed notes and expected snippets.

`tests/test_terraclimate_adapter.py`

Purpose: test TerraClimate adapter behavior, variable mapping, and small I/O.
Inputs: mocked TerraClimate responses or small sample files. Outputs: normalized variables.

`tests/test_temporary_files_cleanup.py`

Purpose: ensure temporary files created during fetch/preprocess are cleaned up.
Inputs: pipelines that create temp files. Outputs: assertions that temp files are removed.

`tests/test_transform_data.py`

Purpose: unit tests for `transform_data` conversions, resampling, and unit normalization.
Inputs: raw data fixtures. Outputs: transformed tables or xarray objects.

`tests/test_travis_ci_compat.py`

Purpose: legacy CI-environment compatibility checks for older CI setups.
Inputs: simulated CI env vars. Outputs: pass/fail assertions for compatibility paths.

`tests/test_test_helpers.py`

Purpose: ensure shared test helper utilities and fixtures behave as expected.
Inputs: helper fixtures. Outputs: helper return values and fixture lifecycles.

`tests/test_source_adapters_basic.py`

Purpose: contract tests ensuring each source adapter implements required methods.
Inputs: adapter class instances or mocks. Outputs: interface conformance checks.

`tests/test_source_data_models.py`

Purpose: test pydantic/dataclass models used by adapters for validation and error cases.
Inputs: model payload fixtures. Outputs: validation errors or parsed models.

`tests/test_source_registration.py`

Purpose: test adapter registration and lookup mechanics in `source_data`.
Inputs: registration fixtures. Outputs: successful lookups and expected class types.

`tests/test_station_parsing.py`

Purpose: test parsing of station metadata and CSV reading helpers.
Inputs: station CSV fixtures. Outputs: parsed DataFrames and normalized metadata.

`tests/test_station_dem_lookup.py`

Purpose: unit tests for DEM/elevation lookup utilities for stations.
Inputs: station coords and mock DEM tiles. Outputs: elevation values and fallbacks.

`tests/test_station_download_retry.py`

Purpose: test download wrapper retry and backoff behavior under transient failures.
Inputs: mocked failed HTTP responses. Outputs: retry attempts and final success/failure.

`tests/test_schema_responses.py`

Purpose: verify Pydantic response schemas in `apis/schemas` for correct serialization.
Inputs: sample payloads. Outputs: serialized JSON and validation errors.

`tests/test_sanity_matrix_generation.py`

Purpose: test generation and format of the NEX sanity matrix.
Inputs: small ensemble manifest. Outputs: CSV/JSON matrix structures.

`tests/test_run_scripts_cli_args.py`

Purpose: test common analysis script CLI arg parsing for reproducibility.
Inputs: CLI arg sets. Outputs: parsed arg namespaces and error handling.

`tests/test_routing_and_urls.py`

Purpose: test API route URL generation and reverse routing (if used).
Inputs: FastAPI app/routers. Outputs: URL strings and reverse-resolve results.

`tests/test_pipeline_steps.py`

Purpose: unit tests for `pipeline.py` steps and registration/invocation semantics.
Inputs: small pipeline step mocks. Outputs: step invocation traces and results.

`tests/test_pipeline_integration.py`

Purpose: lightweight integration tests for composing steps end-to-end with small data.
Inputs: simple pipeline manifests. Outputs: produced artifacts and expected side-effects.

`tests/test_preprocess_data.py`

Purpose: test gap-filling, unit fixes, and interpolation in `preprocess_data`.
Inputs: raw timeseries fixtures with gaps. Outputs: interpolated series and QC flags.

`tests/test_plot_export_io.py`

Purpose: verify `visualization/io.py` chart export behavior and metadata embedding.
Inputs: figure objects and metadata. Outputs: saved image files with embedded metadata.

`tests/test_periods_ensemble.py`

Purpose: test ensemble period aggregation and uncertainty calculations.
Inputs: per-member time series fixtures. Outputs: aggregated metrics and confidence intervals.

`tests/test_periods_utils.py`

Purpose: test utilities for defining and slicing periods.
Inputs: date-range fixtures. Outputs: period slices and ranges.

`tests/test_package_metadata.py`

Purpose: ensure package metadata (version, exposed symbols) match expectations.
Inputs: installed package metadata or local `pyproject.toml`. Outputs: metadata comparisons.

`tests/test_pipeline_cli_integration.py`

Purpose: integration tests for invoking pipeline via CLI and producing expected outputs.
Inputs: CLI args and temp output dirs. Outputs: generated files and return codes.

`tests/test_nasa_power_adapter.py`

Purpose: test NASA POWER adapter mappings and small fetch mocks.
Inputs: mocked NASA POWER responses. Outputs: normalized variable mappings.

`tests/test_multiprocessing_safety.py`

Purpose: ensure parallelization helpers do not corrupt shared state under small workloads.
Inputs: parallel worker tasks. Outputs: consistency checks and race-condition assertions.

`tests/test_multi_site_fetch.py`

Purpose: test multi-site orchestration and concurrency limits.
Inputs: small site lists and mock adapters. Outputs: per-site artifacts and concurrency logs.

`tests/test_logging_configuration.py`

Purpose: verify logging config and default levels used across CLI and modules.
Inputs: logging config fixtures. Outputs: captured log levels and handlers.

`tests/test_gee_adapter_smoke.py`

Purpose: smoke tests for GEE adapter using small mocked responses.
Inputs: mocked EE responses. Outputs: export manifest parsing and small retrievals.

`tests/test_fetch_data_integration.py`

Purpose: integration-level tests for `fetch_data.fetch()` with mocked adapters.
Inputs: adapter mocks and sample manifests. Outputs: fetch artifacts and status metadata.

`tests/test_fetch_cache_validation.py`

Purpose: test cache validation logic: checksums, timestamps and stale-cache behavior.
Inputs: cache fixtures with varied timestamps. Outputs: validation reports.

`tests/test_fetch_endpoints.py`

Purpose: test API data endpoints for download and status handling.
Inputs: FastAPI test client and mock storage. Outputs: HTTP responses and file pointers.

`tests/test_fetch_data_transform_pipeline.py`

Purpose: test combined fetch → transform → save pipeline with small fixtures.
Inputs: fetch mocks and raw test data. Outputs: transformed artifacts.

`tests/test_fetch_cli.py`

Purpose: test CLI fetch command wiring and argument parsing.
Inputs: CLI argv and sample manifests. Outputs: CLI exit codes and produced files.

`tests/test_fetch_data_parallelization.py`

Purpose: test concurrency and chunking strategies for `fetch_data` batch runners.
Inputs: sample site chunks and parallel runner configs. Outputs: timing metrics and artifacts.

`tests/test_examples_integration.py`

Purpose: run a subset of examples as integration smoke tests (fast variants).
Inputs: example fixtures and reduced datasets. Outputs: example artifacts or pass/fail.

`tests/test_ee_export_helpers.py`

Purpose: test XEE/GEE export helper utilities for manifest and retrieval.
Inputs: manifest fixtures. Outputs: prepared export requests and retrieval logic.

`tests/test_end_to_end_workflow.py`

Purpose: longer-running E2E tests (marked slow) checking entire fetch→analysis pipeline on tiny data.
Inputs: tiny manifests, adapter mocks, and credentials if running real exports. Outputs: end-to-end artifacts.

`tests/test_cli_examples_docs.md`

Purpose: ensure examples' README/commands referenced in docs are accurate (doc-tests).
Inputs: docs content. Outputs: pass/fail doc assertions.

`tests/test_catalog_loading.py`

Purpose: test catalog loading functions and model conversion.
Inputs: catalog CSV/JSON fixtures. Outputs: parsed catalog objects.

`tests/test_cache_locking.py`

Purpose: verify cache locking mechanisms when multiple processes/threads attempt writes.
Inputs: concurrent writers and temp cache. Outputs: lock acquisition/timeout behavior.

`tests/test_cache_inventory_cli.py`

Purpose: test cache inventory CLI utilities.
Inputs: temp cache dir and CLI args. Outputs: printed inventory entries.

`tests/test_cache_read_write.py`

Purpose: test basic cache read/write semantics and atomicity.
Inputs: sample artifact writes. Outputs: successful reads and atomicity checks.

`tests/test_cache_file_formats.py`

Purpose: verify supported cache formats (NetCDF, zarr, CSV) are recognized and serialized.
Inputs: temporary files of each format. Outputs: format detection and open/read results.

`tests/test_benchmarks_smoke.py`

Purpose: lightweight smoke tests for benchmark scripts to ensure they run and produce output files.
Inputs: reduced benchmark configs. Outputs: small benchmark outputs.

`tests/test_apis_auth.py`

Purpose: test API authentication flows and error codes for protected endpoints.
Inputs: auth tokens and FastAPI test client. Outputs: 401/200 response checks.

`tests/test_apis_responses.py`

Purpose: validate API JSON structure and response codes for typical requests.
Inputs: FastAPI test client. Outputs: structured JSON payloads.

`tests/test_apis_schemas.py`

Purpose: ensure Pydantic schemas validate known-good and known-bad payloads.
Inputs: sample payloads and invalid variants. Outputs: validation results.

`tests/test_adapter_utils.py`

Purpose: test utility functions in adapters (pathing, time parsing, variable mapping).
Inputs: small helper fixtures. Outputs: expected utility return values.

`tests/test_adapter_error_handling.py`

Purpose: test graceful handling of remote errors and backoffs.
Inputs: simulated adapter failures. Outputs: retry/backoff traces.

`tests/test_adapter_models.py`

Purpose: test data models used by adapters for correctness under edge cases.
Inputs: edge-case payloads. Outputs: parsed model objects or validation errors.

`tests/test_agglomeration.py`

Purpose: test spatial agglomeration or site-grouping helpers.
Inputs: site geometry fixtures. Outputs: grouped site collections.

`tests/test_all_examples_run_fast.py`

Purpose: CI-focused fast-run of critical examples to detect regressions.
Inputs: reduced example datasets. Outputs: example artifacts and pass/fail.

`tests/test_zarr_io.py`

Purpose: test zarr read/write semantics with temporary stores.
Inputs: temp zarr store fixtures. Outputs: read/write success checks.

`tests/test_xarray_compat.py`

Purpose: test compatibility shims for xarray versions used in the codebase.
Inputs: xarray version mocks. Outputs: compatibility-path results.

`tests/test_utils_timezones.py`

Purpose: test timezone handling utilities across I/O boundaries.
Inputs: timezone-aware datetime fixtures. Outputs: normalized timestamps.

`tests/test_utils_dates_parsing.py`

Purpose: test date-parsing helpers with many formats.
Inputs: mixed-format date strings. Outputs: parsed datetimes.

`tests/test_units_conversion.py`

Purpose: unit conversion tests for temperature, precipitation, and other common units.
Inputs: numeric fixtures with units. Outputs: converted numeric values.

`tests/test_untar_and_unpack.py`

Purpose: test archive unpacking utilities used in some adapters.
Inputs: sample tar/zip archives. Outputs: extracted files and integrity checks.

`tests/test_thresholds_and_flags.py`

Purpose: validate threshold definitions and flagging logic for hazards.
Inputs: sample series and threshold configs. Outputs: flags and counts.

`tests/test_time_series_io.py`

Purpose: test reading/writing of time-series CSV/NetCDF with expected columns and metadata.
Inputs: time-series fixtures. Outputs: round-tripped files and metadata.

`tests/test_tap_tests.py`

Purpose: placeholder or integration TAP output tests used in some CI flows.
Inputs: TAP-format runners. Outputs: TAP reports.

# Detailed file descriptions — repository root files

This file documents key files and scripts at the repository root with `Purpose:` and `Inputs:` to aid contributors and reproducible runs.

`conftest.py`

Purpose: Pytest fixtures and shared test configuration used across the `tests/` suite.
Inputs: test session, example fixtures. Outputs: pytest fixtures and test environment setup.

`README.md`

Purpose: Project overview, quickstart, and high-level usage instructions.
Inputs: none. Outputs: human-facing documentation used by new contributors and users.

`pyproject.toml`

Purpose: Python project metadata and build configuration (packaging, dependencies, project name/version).
Inputs: package metadata. Outputs: build configuration consumed by build tools (pip, poetry, flit, etc.).

`requirements.txt`

Purpose: pinned runtime and development dependencies for reproducing environments.
Inputs: package names and version pins. Outputs: installable environment via `pip install -r requirements.txt`.

`mkdocs.yml`

Purpose: documentation site configuration for MkDocs (site structure, theme, plugins).
Inputs: docs folder content. Outputs: rendered documentation site when building docs.

`Dockerfile` and `Dockerfile.api`

Purpose: container build recipes for the library and API deployment images respectively.
Inputs: base images and build args. Outputs: container images used for CI, deployment, or local testing.

`docker-compose.yml` and `docker-run.sh`

Purpose: orchestration and convenience scripts for running services locally (API, caches, web UI) via Docker Compose.
Inputs: environment variables and `.env` file. Outputs: running containers for local integration testing.

`demo_issue_69.sh`

Purpose: example shell script reproducing an issue or demonstrating a small workflow used during development or debugging.
Inputs: environment and local files. Outputs: console logs and example artifacts used to reproduce the referenced issue.

`AGENTS.md` and `RELEASING.md`

Purpose: contributor-facing process docs (agent instructions, release process and guidelines).
Inputs: human edits. Outputs: procedural documentation for maintainers.

`outputs/` (directory)

Purpose: default location for generated artifacts, CSVs, plots, and intermediate files produced by examples and analysis scripts.
Inputs: scripts and example runs. Outputs: persisted run artifacts useful for debugging and reproducibility.

`LICENSE`, `CITATION.cff`, `CHANGELOG.md`

Purpose: licensing, citation metadata, and historical change log for the project.
Inputs: maintainer edits. Outputs: legal and archival information for users and contributors.

`uv.lock`, `.env.example`, `.gitignore`

Purpose: lockfiles and environment template and ignore rules used for local development.
Inputs: environment variables or lock generation. Outputs: reproducible local setups and ignored paths.



