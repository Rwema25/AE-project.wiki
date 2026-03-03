# CHAPTER 1: GATHERING EVIDENCE (Fetch Data)
## *The First Step to Understanding Your Climate*

---

## Your Climate Mystery Begins

Imagine you're a farmer in rural Kenya, tending to your crops and wondering: *"Why was this season so dry? Will next season be better? What can I do to prepare?"*

Or perhaps you're an agricultural researcher trying to understand rainfall patterns across East Africa. Or a climate analyst tracking how temperature and precipitation have shifted over the past decade.

**The problem?** Climate data is scattered across the globe—stored in different databases, maintained by different organizations, in different formats. NASA has satellite data. The European Center for Medium-Range Weather Forecasts has reanalysis data. Local meteorological services have historical records. How do you bring them all together?

**This is where Chapter 1 begins.**

In this chapter, you'll become a climate detective. Your mission is to gather the raw evidence—historical climate data from reliable global sources—for your region. By the end, you'll have real data in your hands, ready to analyze and interpret in the chapters ahead.

Let's start.

---

## What You'll Learn

- ✓ Which global climate databases the toolkit can access
- ✓ What climate variables you can download (rainfall, temperature, wind, soil moisture, etc.)
- ✓ How to set up your environment and credentials
- ✓ How to download data for ANY location on Earth
- ✓ How to choose between different data sources
- ✓ How to save your data in CSV or JSON format

---

## The World's Climate Witnesses

The Climate Toolkit taps into **10+ international climate databases**, each maintained by scientists and agencies around the world. Think of them as different witnesses to your region's weather story—each keeping detailed records with their own strengths and perspectives.

### Meet the Data Sources

| **Source** | **What It Measures** | **Coverage** | **Best For** |
|-----------|-------------------|----------|-----------|
| **CHIRPS** | Daily rainfall | Global (1981-present) | Precise precipitation data, especially in Africa |
| **CHIRTS** | Daily temperature (min/max) | Global (1983-present) | Consistent temperature records |
| **AgERA5** | Agricultural variables (temp, rainfall, wind, solar) | Global (1979-present) | Agricultural planning & crop models |
| **ERA5** | Complete weather reanalysis | Global (1940-present) | Comprehensive climate data, all variables |
| **IMERG** | Satellite rainfall | Global (2000-present) | Real-time and near-real-time precipitation |
| **TAMSAT** | African rainfall tailored for Africa | Africa (1983-present) | Africa-specific precipitation insights |
| **TerraClimate** | Water balance & soil moisture | Global (1958-present) | Drought indicators & soil moisture |
| **NASA POWER** | Solar radiation, temperature, wind | Global (1981-present) | Energy and renewable resource planning |
| **NEX-GDDP** | Future climate projections | Global (2050-2100) | Climate change scenarios |
| **CMIP6** | Advanced climate model projections | Global (2050-2100) | Long-term climate predictions |
| **SoilGrids** | Soil properties | Global | Soil characteristics at depth |

### The Variables You Can Extract

Each source provides different **variables**—measurements of what's happening in the atmosphere and soil:

**Weather Variables:**
- `precipitation` — Daily rainfall (mm)
- `max_temperature` — Daily high temperature (°C)
- `min_temperature` — Daily low temperature (°C)
- `wind_speed` — Average wind speed (m/s)
- `solar_radiation` — Solar energy reaching the surface (MJ/m²)
- `humidity` — Relative humidity (%)

**Agricultural Variables:**
- `soil_moisture` — Water in the upper soil layers (%)
- `bulk_density` — Soil density (kg/m³)
- `ph` — Soil acidity/alkalinity
- `silt_content` — Silt percentage in soil composition (%)
- `clay_content` — Clay percentage in soil composition (%)

**And many more...** Each data source specializes in different variables. CHIRPS excels at rainfall, CHIRTS at temperature, IMERG at satellite-based precipitation, and so on.

---

## Before You Begin: Setup

Before you can download climate data, you need to prepare your environment.

### Step 1: Install Python & Dependencies

If you haven't already, make sure Python is installed and the toolkit dependencies are available:

```bash
# Create a virtual environment
python -m venv venv

# Activate it
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Step 2: Configure Your Credentials

Some data sources (like Google Earth Engine) require API credentials. The toolkit manages these through a `.env` file:

```bash
# Copy the example .env file
cp .env.example .env

# Open .env and add your credentials
# (See the README for how to set up Google Earth Engine access)
```

**Pro Tip:** Most sources in the toolkit are free and public. You don't need special credentials to start—the toolkit handles the complexity behind the scenes.

---

## Your First Mission: Download Data for One Location

Let's practice with a real example. Meet **your case study location**: a farming region in Kenya.

**Case Study:** A farm in rural Kenya  
**Coordinates:** 36.817°E longitude, 1.286°S latitude  
**Your Question:** "What was the rainfall and temperature pattern in 2016?"

### The Basic Command

Navigate to your project directory and run:

```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source chirts \
  --variables precipitation,max_temperature,min_temperature \
  --from 2016-01-01 \
  --to 2016-01-10 \
  --lon 36.817 \
  --lat -1.286 \
  --format csv \
  --output chirts_2016.csv
```

**Let's break down what each part means:**

| Parameter | Value | What It Does |
|-----------|-------|-------------|
| `--source` | `chirts` | Which database to download from (CHIRTs is UCSB's temperature dataset) |
| `--variables` | `precipitation,max_temperature,min_temperature` | Which climate variables to fetch |
| `--from` | `2016-01-01` | Starting date (YYYY-MM-DD format) |
| `--to` | `2016-01-10` | Ending date (10 days of data in this example) |
| `--lon` | `36.817` | Location's longitude (Eastern Hemisphere is positive) |
| `--lat` | `-1.286` | Location's latitude (Southern Hemisphere is negative) |
| `--format` | `csv` | Save as CSV file (or `json` for JSON format) |
| `--output` | `chirts_2016.csv` | Filename to save the data |

### What You'll Get

After running the command, a file named `chirts_2016.csv` appears in your working directory:

```csv
date,location,precipitation,max_temperature,min_temperature
2016-01-01,36.817/-1.286,12.3,28.5,18.2
2016-01-02,36.817/-1.286,0.0,29.1,17.8
2016-01-03,36.817/-1.286,8.7,27.9,18.5
2016-01-04,36.817/-1.286,0.0,30.2,19.1
2016-01-05,36.817/-1.286,15.4,28.3,18.7
...
```

**What does this tell you?** You now have 10 days of temperature and rainfall data for this location. Notice how some days had rain (12.3mm, 8.7mm, 15.4mm) and others didn't. Temperatures ranged from about 18-19°C at night and 27-30°C during the day.

---

## Beginner: Getting Started with Your Location

### Find Your Coordinates

**Where are you in the world?** You'll need to know your latitude and longitude.

**How to find them:**
1. Go to **Google Maps** (maps.google.com)
2. Search for your location (city, farm, village)
3. Right-click on the exact spot → Copy the latitude/longitude that appears
4. Format them as:
   - Positive for Northern Hemisphere, negative for Southern (latitude)
   - Positive for Eastern Hemisphere, negative for Western (longitude)

**Examples:**
- Nairobi, Kenya: `36.817°E, -1.286°S` → use `--lon 36.817 --lat -1.286`
- New York, USA: `74.01°W, 40.71°N` → use `--lon -74.01 --lat 40.71`
- Mumbai, India: `72.88°E, 19.08°N` → use `--lon 72.88 --lat 19.08`

### Try Your First Download

Choose a simple, recent source like **CHIRPS** (rainfall data):

```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source chirps \
  --variables precipitation \
  --from 2020-01-01 \
  --to 2020-12-31 \
  --lon YOUR_LONGITUDE \
  --lat YOUR_LATITUDE \
  --format csv \
  --output my_rainfall_2020.csv
```

Replace `YOUR_LONGITUDE` and `YOUR_LATITUDE` with your actual coordinates.

**What to expect:**
- The download takes a few seconds to a minute
- A CSV file appears with 365 rows (one per day in 2020)
- Each row shows the date and rainfall for that day

**Troubleshooting:**
- *"Error: Unknown source"* → Check the source name spelling (case-sensitive)
- *"Error: Longitude/Latitude out of bounds"* → Make sure coordinates are in -180 to 180 (longitude) and -90 to 90 (latitude)
- *"Connection timeout"* → The data source might be temporarily unavailable; try again in a few minutes

---

## Intermediate: Multi-Year Analysis

Now that you've mastered single-year downloads, let's go bigger. You want to understand **patterns over time**, not just a single year.

### Download a Full Decade

Most climate analysis requires at least 10 years of data to identify trends. Let's download CHIRPS rainfall for the entire 2010s:

```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source chirps \
  --variables precipitation,max_temperature,min_temperature \
  --from 2010-01-01 \
  --to 2019-12-31 \
  --lon 36.817 \
  --lat -1.286 \
  --format csv \
  --output decade_2010s_climate.csv
```

**What changes:**
- Date range now spans 10 years (3,650+ rows of data)
- Added multiple variables: rainfall AND temperature
- File size will be larger (~100KB)
- Download may take 20-30 seconds

**What you can now analyze:**
- How much total rain fell each year?
- Was 2015 hotter than 2010?
- Are there patterns in when it rains?

### Comparing Multiple Data Sources

Here's where it gets interesting. **Different sources sometimes disagree.** Let's download the SAME time period from TWO different sources:

```bash
# Download from CHIRPS
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source chirps \
  --variables precipitation \
  --from 2016-01-01 \
  --to 2016-12-31 \
  --lon 36.817 \
  --lat -1.286 \
  --format csv \
  --output rainfall_chirps_2016.csv

# Download from IMERG (satellite-based)
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source imerg \
  --variables precipitation \
  --from 2016-01-01 \
  --to 2016-12-31 \
  --lon 36.817 \
  --lat -1.286 \
  --format csv \
  --output rainfall_imerg_2016.csv
```

**Why download both?**
- CHIRPS uses ground-based measurements + satellite data
- IMERG is purely satellite-based
- They might show slightly different totals
- Later (in Chapter 6), you'll compare them to choose the best source for YOUR purpose

---

## Advanced: Future Climate Projections

Ready to look ahead? Climate scientists create models that project future conditions under different scenarios. The toolkit gives you access to **NEX-GDDP**, NASA's global climate projection dataset.

### Peek at the Future: 2050 Climate

What might conditions look like in 2050? Let's download a climate projection:

```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source nex_gddp \
  --variables precipitation,max_temperature,min_temperature \
  --from 2050-01-01 \
  --to 2050-12-31 \
  --lon 36.817 \
  --lat -1.286 \
  --model GFDL-ESM4 \
  --scenario ssp245 \
  --format csv \
  --output projected_2050.csv
```

**New parameters:**
- `--model GFDL-ESM4` — Which climate model to use (this is NASA's Earth System Model)
- `--scenario ssp245` — The emissions scenario (ssp245 = "intermediate" future, assuming moderate climate action)

**Other available models:**
- `GFDL-ESM4`, `IPSL-CM6A-LR`, `MRI-ESM2-0`, `MPI-ESM1-2-LR`, `ACCESS-CM2`

**Available scenarios:**
- `ssp126` — Optimistic (strong climate action)
- `ssp245` — Middle-ground (some climate action)
- `ssp585` — Pessimistic (little climate action)

**What you'll see:**
A projection showing potential rainfall and temperatures for 2050. Is it wetter? Hotter? This data helps you plan for long-term adaptation.

---

## Key Takeaways

✅ **You now understand:**
- Which climate databases contain what data
- How to find your location's coordinates
- How to construct a data download command
- What variables mean and when to use them
- How to save data as CSV or JSON
- How to download for the past, present, and future

✅ **You've learned three levels:**
1. **Beginner**: Single-year, single-variable downloads
2. **Intermediate**: Multi-year analysis and comparing sources
3. **Advanced**: Future climate projections

---

## What Would You Do? 

**Scenario:** You're a coffee farmer in Kenya and heard rumors that rainfall patterns have changed dramatically since 2010. You want data to prove (or disprove) this before deciding whether to invest in irrigation.

**Your next steps:**
1. Get your farm's coordinates from Google Maps
2. Download CHIRPS precipitation data from 2010-2020
3. Save it as CSV
4. Move to Chapter 2 to analyze the data

---

## Ready for the Next Step?

Your detective work is done. You now have **raw climate data**—the evidence you need.

But raw data is just numbers. In **Chapter 2: Reading the Signals**, you'll learn how to turn this data into **insights**:
- How much rain typically falls in your region?
- Is this year wetter or drier than normal?
- What do temperature trends reveal?

**The data you gathered here becomes the foundation for everything that follows.**

---

## Quick Reference: Common Commands

### Download recent rainfall for any location
```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source chirps \
  --variables precipitation \
  --from 2023-01-01 \
  --to 2024-12-31 \
  --lon YOUR_LON \
  --lat YOUR_LAT \
  --format csv \
  --output rainfall.csv
```

### Download temperature data
```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source chirts \
  --variables max_temperature,min_temperature \
  --from 2015-01-01 \
  --to 2015-12-31 \
  --lon YOUR_LON \
  --lat YOUR_LAT \
  --format csv \
  --output temperature.csv
```

### Download agricultural variables for climate-smart agriculture
```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source agera_5 \
  --variables precipitation,max_temperature,min_temperature,solar_radiation \
  --from 2020-01-01 \
  --to 2020-12-31 \
  --lon YOUR_LON \
  --lat YOUR_LAT \
  --format csv \
  --output agera5_2020.csv
```

### Download future climate projections
```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source nex_gddp \
  --variables precipitation,max_temperature,min_temperature \
  --from 2050-01-01 \
  --to 2050-12-31 \
  --lon YOUR_LON \
  --lat YOUR_LAT \
  --model GFDL-ESM4 \
  --scenario ssp245 \
  --format csv \
  --output future_2050.csv
```

---

## Glossary

**API** — Application Programming Interface. The toolkit uses APIs to communicate with remote climate databases.

**Coordinates** — Your location on Earth expressed as latitude (N/S) and longitude (E/W).

**Epoch** — A specific time period in a dataset (e.g., 1981-2020).

**Reanalysis** — Scientific models that combine historical observations with physics to create consistent long-term datasets (e.g., ERA5).

**Satellite Data** — Measurements taken from orbiting satellites (e.g., IMERG, CHIRPS).

**Scenario** — A possible future based on assumptions about greenhouse gas emissions (e.g., ssp245).

---

**End of Chapter 1**

*Next: Chapter 2 — Reading the Signals (Climate Statistics & Anomalies)*



# CHAPTER 1: GATHERING EVIDENCE (Fetch Data)
## *The First Step to Understanding Your Climate*

---

## Your Climate Mystery Begins

Imagine you're a farmer in rural Kenya, tending to your crops and wondering: *"Why was this season so dry? Will next season be better? What can I do to prepare?"*

Or perhaps you're an agricultural researcher trying to understand rainfall patterns across East Africa. Or a climate analyst tracking how temperature and precipitation have shifted over the past decade.

**The problem?** Climate data is scattered across the globe—stored in different databases, maintained by different organizations, in different formats. NASA has satellite data. The European Center for Medium-Range Weather Forecasts has reanalysis data. Local meteorological services have historical records. How do you bring them all together?

**This is where Chapter 1 begins.**

In this chapter, you'll become a climate detective. Your mission is to gather the raw evidence—historical climate data from reliable global sources—for your region. By the end, you'll have real data in your hands, ready to analyze and interpret in the chapters ahead.

Let's start.

---

## What You'll Learn

- ✓ Which global climate databases the toolkit can access
- ✓ What climate variables you can download (rainfall, temperature, wind, soil moisture, etc.)
- ✓ How to set up your environment and credentials
- ✓ How to download data for ANY location on Earth
- ✓ How to choose between different data sources
- ✓ How to save your data in CSV or JSON format

---

## The World's Climate Witnesses

The Climate Toolkit taps into **10+ international climate databases**, each maintained by scientists and agencies around the world. Think of them as different witnesses to your region's weather story—each keeping detailed records with their own strengths and perspectives.

### Meet the Data Sources

| **Source** | **What It Measures** | **Coverage** | **Best For** |
|-----------|-------------------|----------|-----------|
| **CHIRPS** | Daily rainfall | Global (1981-present) | Precise precipitation data, especially in Africa |
| **CHIRTS** | Daily temperature (min/max) | Global (1983-present) | Consistent temperature records |
| **AgERA5** | Agricultural variables (temp, rainfall, wind, solar) | Global (1979-present) | Agricultural planning & crop models |
| **ERA5** | Complete weather reanalysis | Global (1940-present) | Comprehensive climate data, all variables |
| **IMERG** | Satellite rainfall | Global (2000-present) | Real-time and near-real-time precipitation |
| **TAMSAT** | African rainfall tailored for Africa | Africa (1983-present) | Africa-specific precipitation insights |
| **TerraClimate** | Water balance & soil moisture | Global (1958-present) | Drought indicators & soil moisture |
| **NASA POWER** | Solar radiation, temperature, wind | Global (1981-present) | Energy and renewable resource planning |
| **NEX-GDDP** | Future climate projections | Global (2050-2100) | Climate change scenarios |
| **CMIP6** | Advanced climate model projections | Global (2050-2100) | Long-term climate predictions |
| **SoilGrids** | Soil properties | Global | Soil characteristics at depth |

### The Variables You Can Extract

Each source provides different **variables**—measurements of what's happening in the atmosphere and soil:

**Weather Variables:**
- `precipitation` — Daily rainfall (mm)
- `max_temperature` — Daily high temperature (°C)
- `min_temperature` — Daily low temperature (°C)
- `wind_speed` — Average wind speed (m/s)
- `solar_radiation` — Solar energy reaching the surface (MJ/m²)
- `humidity` — Relative humidity (%)

**Agricultural Variables:**
- `soil_moisture` — Water in the upper soil layers (%)
- `bulk_density` — Soil density (kg/m³)
- `ph` — Soil acidity/alkalinity
- `silt_content` — Silt percentage in soil composition (%)
- `clay_content` — Clay percentage in soil composition (%)

**And many more...** Each data source specializes in different variables. CHIRPS excels at rainfall, CHIRTS at temperature, IMERG at satellite-based precipitation, and so on.

---

## Before You Begin: Setup

Before you can download climate data, you need to prepare your environment.

### Step 1: Install Python & Dependencies

If you haven't already, make sure Python is installed and the toolkit dependencies are available:

```bash
# Create a virtual environment
python -m venv venv

# Activate it
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Step 2: Configure Your Credentials

Some data sources (like Google Earth Engine) require API credentials. The toolkit manages these through a `.env` file:

```bash
# Copy the example .env file
cp .env.example .env

# Open .env and add your credentials
# (See the README for how to set up Google Earth Engine access)
```

**Pro Tip:** Most sources in the toolkit are free and public. You don't need special credentials to start—the toolkit handles the complexity behind the scenes.

---

### Transforming & Preprocessing (standardize and clean)

The `fetch_data` module in this toolkit is responsible for retrieving raw observations from remote datasets. Two companion steps—`transform_data` and `preprocess_data`—help turn that raw evidence into analysis-ready datasets:

- `transform_data`: standardises column names, units and timestamps across different data sources so they share a common data dictionary.
- `preprocess_data`: applies quality-control, fills or flags missing values, resamples or aggregates to the required temporal frequency, and performs light bias-corrections or gap-filling where needed.

Why include these steps? Different sources use different variable names and units (for example, some datasets report temperature in K, others in °C). If you plan to combine datasets or run statistical analysis (Chapter 2 onward), always transform and preprocess first.

Where to find them in the codebase:

- `climate_tookit/fetch_data/transform_data/transform_data.py`
- `climate_tookit/fetch_data/preprocess_data/preprocess_data.py`

Typical workflow:

1. Download raw data with `source_data.py` (as shown above).
2. Run `transform_data` to standardise columns and units.
3. Run `preprocess_data` to clean, fill and resample the dataset to analysis-ready form.

Example (programmatic) usage — exact function names and parameters

```python
# Programmatic example using the provided functions
from datetime import date
from climate_tookit.fetch_data.transform_data.transform_data import transform_data
from climate_tookit.fetch_data.preprocess_data.preprocess_data import preprocess_data

# Note: location_coord is (lat, lon) in this codebase
location = (-1.286, 36.817)  # (lat, lon)

# Transform raw source data (downloads + mapping/scale)
df_transformed = transform_data(
    source='chirts',
    location_coord=location,
    date_from=date(2016, 1, 1),
    date_to=date(2016, 1, 10),
)

# Preprocess the transformed data (cleaning, unit conversions, QC)
df_preprocessed = preprocess_data(
    source='chirts',
    location_coord=location,
    date_from=date(2016, 1, 1),
    date_to=date(2016, 1, 10),
    transformed_data=df_transformed,
)

# Save analysis-ready CSV
df_preprocessed.to_csv('chirts_2016_clean.csv', index=False)
```

CLI examples (matching the modules' entrypoints)

```bash
# Transform (download + mapping) via CLI
python climate_toolkit/fetch_data/transform_data/transform_data.py \
  --source chirts \
  --lon 36.817 \
  --lat -1.286 \
  --start 2016-01-01 \
  --end 2016-01-10 \
  --format csv \
  --output chirts_2016_transformed.csv

# Preprocess (cleaning, QC) via CLI — this calls transform_data internally if no transformed data is provided
python climate_toolkit/fetch_data/preprocess_data/preprocess_data.py \
  --source chirts \
  --lon 36.817 \
  --lat -1.286 \
  --start 2016-01-01 \
  --end 2016-01-10 \
  --format csv \
  --output chirts_2016_preprocessed.csv
```

Tip: the `preprocess_data` CLI will call `transform_data` internally if you don't pass a `transformed_data` object; use the transform CLI first only if you want to inspect or store the mapped raw output separately.


---

## Your First Mission: Download Data for One Location

Let's practice with a real example. Meet **your case study location**: a farming region in Kenya.

**Case Study:** A farm in rural Kenya  
**Coordinates:** 36.817°E longitude, 1.286°S latitude  
**Your Question:** "What was the rainfall and temperature pattern in 2016?"

### The Basic Command

Navigate to your project directory and run:

```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source chirts \
  --variables precipitation,max_temperature,min_temperature \
  --from 2016-01-01 \
  --to 2016-01-10 \
  --lon 36.817 \
  --lat -1.286 \
  --format csv \
  --output chirts_2016.csv
```

**Let's break down what each part means:**

| Parameter | Value | What It Does |
|-----------|-------|-------------|
| `--source` | `chirts` | Which database to download from (CHIRTs is UCSB's temperature dataset) |
| `--variables` | `precipitation,max_temperature,min_temperature` | Which climate variables to fetch |
| `--from` | `2016-01-01` | Starting date (YYYY-MM-DD format) |
| `--to` | `2016-01-10` | Ending date (10 days of data in this example) |
| `--lon` | `36.817` | Location's longitude (Eastern Hemisphere is positive) |
| `--lat` | `-1.286` | Location's latitude (Southern Hemisphere is negative) |
| `--format` | `csv` | Save as CSV file (or `json` for JSON format) |
| `--output` | `chirts_2016.csv` | Filename to save the data |

### What You'll Get

After running the command, a file named `chirts_2016.csv` appears in your working directory:

```csv
date,location,precipitation,max_temperature,min_temperature
2016-01-01,36.817/-1.286,12.3,28.5,18.2
2016-01-02,36.817/-1.286,0.0,29.1,17.8
2016-01-03,36.817/-1.286,8.7,27.9,18.5
2016-01-04,36.817/-1.286,0.0,30.2,19.1
2016-01-05,36.817/-1.286,15.4,28.3,18.7
...
```

**What does this tell you?** You now have 10 days of temperature and rainfall data for this location. Notice how some days had rain (12.3mm, 8.7mm, 15.4mm) and others didn't. Temperatures ranged from about 18-19°C at night and 27-30°C during the day.

---

## Beginner: Getting Started with Your Location

### Find Your Coordinates

**Where are you in the world?** You'll need to know your latitude and longitude.

**How to find them:**
1. Go to **Google Maps** (maps.google.com)
2. Search for your location (city, farm, village)
3. Right-click on the exact spot → Copy the latitude/longitude that appears
4. Format them as:
   - Positive for Northern Hemisphere, negative for Southern (latitude)
   - Positive for Eastern Hemisphere, negative for Western (longitude)

**Examples:**
- Nairobi, Kenya: `36.817°E, -1.286°S` → use `--lon 36.817 --lat -1.286`
- New York, USA: `74.01°W, 40.71°N` → use `--lon -74.01 --lat 40.71`
- Mumbai, India: `72.88°E, 19.08°N` → use `--lon 72.88 --lat 19.08`

### Try Your First Download

Choose a simple, recent source like **CHIRPS** (rainfall data):

```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source chirps \
  --variables precipitation \
  --from 2020-01-01 \
  --to 2020-12-31 \
  --lon YOUR_LONGITUDE \
  --lat YOUR_LATITUDE \
  --format csv \
  --output my_rainfall_2020.csv
```

Replace `YOUR_LONGITUDE` and `YOUR_LATITUDE` with your actual coordinates.

**What to expect:**
- The download takes a few seconds to a minute
- A CSV file appears with 365 rows (one per day in 2020)
- Each row shows the date and rainfall for that day

**Troubleshooting:**
- *"Error: Unknown source"* → Check the source name spelling (case-sensitive)
- *"Error: Longitude/Latitude out of bounds"* → Make sure coordinates are in -180 to 180 (longitude) and -90 to 90 (latitude)
- *"Connection timeout"* → The data source might be temporarily unavailable; try again in a few minutes

---

## Intermediate: Multi-Year Analysis

Now that you've mastered single-year downloads, let's go bigger. You want to understand **patterns over time**, not just a single year.

### Download a Full Decade

Most climate analysis requires at least 10 years of data to identify trends. Let's download CHIRPS rainfall for the entire 2010s:

```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source chirps \
  --variables precipitation,max_temperature,min_temperature \
  --from 2010-01-01 \
  --to 2019-12-31 \
  --lon 36.817 \
  --lat -1.286 \
  --format csv \
  --output decade_2010s_climate.csv
```

**What changes:**
- Date range now spans 10 years (3,650+ rows of data)
- Added multiple variables: rainfall AND temperature
- File size will be larger (~100KB)
- Download may take 20-30 seconds

**What you can now analyze:**
- How much total rain fell each year?
- Was 2015 hotter than 2010?
- Are there patterns in when it rains?

### Comparing Multiple Data Sources

Here's where it gets interesting. **Different sources sometimes disagree.** Let's download the SAME time period from TWO different sources:

```bash
# Download from CHIRPS
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source chirps \
  --variables precipitation \
  --from 2016-01-01 \
  --to 2016-12-31 \
  --lon 36.817 \
  --lat -1.286 \
  --format csv \
  --output rainfall_chirps_2016.csv

# Download from IMERG (satellite-based)
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source imerg \
  --variables precipitation \
  --from 2016-01-01 \
  --to 2016-12-31 \
  --lon 36.817 \
  --lat -1.286 \
  --format csv \
  --output rainfall_imerg_2016.csv
```

**Why download both?**
- CHIRPS uses ground-based measurements + satellite data
- IMERG is purely satellite-based
- They might show slightly different totals
- Later (in Chapter 6), you'll compare them to choose the best source for YOUR purpose

---

## Advanced: Future Climate Projections

Ready to look ahead? Climate scientists create models that project future conditions under different scenarios. The toolkit gives you access to **NEX-GDDP**, NASA's global climate projection dataset.

### Peek at the Future: 2050 Climate

What might conditions look like in 2050? Let's download a climate projection:

```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source nex_gddp \
  --variables precipitation,max_temperature,min_temperature \
  --from 2050-01-01 \
  --to 2050-12-31 \
  --lon 36.817 \
  --lat -1.286 \
  --model GFDL-ESM4 \
  --scenario ssp245 \
  --format csv \
  --output projected_2050.csv
```

**New parameters:**
- `--model GFDL-ESM4` — Which climate model to use (this is NASA's Earth System Model)
- `--scenario ssp245` — The emissions scenario (ssp245 = "intermediate" future, assuming moderate climate action)

**Other available models:**
- `GFDL-ESM4`, `IPSL-CM6A-LR`, `MRI-ESM2-0`, `MPI-ESM1-2-LR`, `ACCESS-CM2`

**Available scenarios:**
- `ssp126` — Optimistic (strong climate action)
- `ssp245` — Middle-ground (some climate action)
- `ssp585` — Pessimistic (little climate action)

**What you'll see:**
A projection showing potential rainfall and temperatures for 2050. Is it wetter? Hotter? This data helps you plan for long-term adaptation.

---

## Key Takeaways

✅ **You now understand:**
- Which climate databases contain what data
- How to find your location's coordinates
- How to construct a data download command
- What variables mean and when to use them
- How to save data as CSV or JSON
- How to download for the past, present, and future

✅ **You've learned three levels:**
1. **Beginner**: Single-year, single-variable downloads
2. **Intermediate**: Multi-year analysis and comparing sources
3. **Advanced**: Future climate projections

---

## What Would You Do? 

**Scenario:** You're a coffee farmer in Kenya and heard rumors that rainfall patterns have changed dramatically since 2010. You want data to prove (or disprove) this before deciding whether to invest in irrigation.

**Your next steps:**
1. Get your farm's coordinates from Google Maps
2. Download CHIRPS precipitation data from 2010-2020
3. Save it as CSV
4. Move to Chapter 2 to analyze the data

---

## Ready for the Next Step?

Your detective work is done. You now have **raw climate data**—the evidence you need.

But raw data is just numbers. In **Chapter 2: Reading the Signals**, you'll learn how to turn this data into **insights**:
- How much rain typically falls in your region?
- Is this year wetter or drier than normal?
- What do temperature trends reveal?

**The data you gathered here becomes the foundation for everything that follows.**

---

## Quick Reference: Common Commands

### Download recent rainfall for any location
```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source chirps \
  --variables precipitation \
  --from 2023-01-01 \
  --to 2024-12-31 \
  --lon YOUR_LON \
  --lat YOUR_LAT \
  --format csv \
  --output rainfall.csv
```

### Download temperature data
```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source chirts \
  --variables max_temperature,min_temperature \
  --from 2015-01-01 \
  --to 2015-12-31 \
  --lon YOUR_LON \
  --lat YOUR_LAT \
  --format csv \
  --output temperature.csv
```

### Download agricultural variables for climate-smart agriculture
```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source agera_5 \
  --variables precipitation,max_temperature,min_temperature,solar_radiation \
  --from 2020-01-01 \
  --to 2020-12-31 \
  --lon YOUR_LON \
  --lat YOUR_LAT \
  --format csv \
  --output agera5_2020.csv
```

### Download future climate projections
```bash
python climate_toolkit/fetch_data/source_data/source_data.py \
  --source nex_gddp \
  --variables precipitation,max_temperature,min_temperature \
  --from 2050-01-01 \
  --to 2050-12-31 \
  --lon YOUR_LON \
  --lat YOUR_LAT \
  --model GFDL-ESM4 \
  --scenario ssp245 \
  --format csv \
  --output future_2050.csv
```

---

## Glossary

**API** — Application Programming Interface. The toolkit uses APIs to communicate with remote climate databases.

**Coordinates** — Your location on Earth expressed as latitude (N/S) and longitude (E/W).

**Epoch** — A specific time period in a dataset (e.g., 1981-2020).

**Reanalysis** — Scientific models that combine historical observations with physics to create consistent long-term datasets (e.g., ERA5).

**Satellite Data** — Measurements taken from orbiting satellites (e.g., IMERG, CHIRPS).

**Scenario** — A possible future based on assumptions about greenhouse gas emissions (e.g., ssp245).

---

**End of Chapter 1**

*Next: Chapter 2 — Reading the Signals (Climate Statistics & Anomalies)*
