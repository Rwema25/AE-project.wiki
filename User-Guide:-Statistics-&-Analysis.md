# CHAPTER 2: READING THE SIGNALS (Statistics & Analysis)
## *Making Sense of Climate Data with Statistics & Analysis*

---

## The Next Stage of the Investigation

You've gathered the evidence (Chapter 1) – tens, hundreds or even thousands of rows of weather data for your location. Data by itself is just numbers. Now it's time to become a detective analyst and ask *what story is hidden in those numbers?*

For our case study farm in Kenya, the question might be: *"Did 2016 have an unusually dry season? How long was the rainy season? What temperature extremes should I expect?"*  

In this chapter you'll learn how to use the toolkit's **climate statistics module** to compute summary statistics, detect seasons, estimate water balance and even spot anomalies. Think of this as the magnifying glass that transforms raw bytes into meaningful signals.

---

## What You'll Learn

- ✓ How to run the climate statistics pipeline programmatically and from the command line
- ✓ What summary numbers the toolkit computes (totals, means, extremes)
- ✓ How seasons are detected based on rainfall versus evapotranspiration (ET0)
- ✓ How to calculate daily water balance and spot periods of stress
- ✓ How to interpret the output tables and JSON structures
- ✓ How to compute basic anomalies using pandas for deeper insight

---

## The Detective Tools: `climate_statistics.statistics`

This module builds on the preprocessing pipeline you used in Chapter 1.  It:

1. Retrieves cleaned, standardized data for the requested dates and location.
2. Calculates **reference evapotranspiration (ET0)** using the Hargreaves method.
3. Computes a **daily water balance** (`precipitation - ET0`) and running cumulative balance.
4. Detects growing seasons when rainfall consistently exceeds half the ET0 threshold.
5. Produces a rich set of statistics for the overall period and for each detected season:
   - Total / mean / max / std of precipitation, temperature, ET0, water balance
   - Rainy vs dry day counts, intensity, diurnal temperature range
   - Number of seasons, onset/cessation dates, length in days

The results can be printed as pretty pandas tables or exported to JSON for automation.

### Programmatic Invocation

```python
from climate_tookit.climate_statistics.statistics import analyze_climate_statistics

# Kenya farm from 1 Jan to 31 Dec 2016 using NASA POWER data
result = analyze_climate_statistics(
    location_coord=(-1.286, 36.817),          # (lat, lon)
    date_range=('2016-01-01', '2016-12-31'),
    source='nasa_power',                      # any supported source
    gap_days=30,                              # dry-days to end a season
    min_season_days=30                        # minimum season duration
)

# `result` is a dictionary containing overall stats, season stats, etc.
import json
print(json.dumps(result, indent=2, default=str))
```

### Command‑Line Example

```bash
# display pandas-formatted tables on screen
python -m climate_tookit.climate_statistics.statistics \
  --location="-1.286,36.817" \
  --date-from 2016-01-01 \
  --date-to 2016-12-31 \
  --source nasa_power \
  --format pandas

# write full JSON to a file
python -m climate_tookit.climate_statistics.statistics \
  --location="-1.286,36.817" \
  --date-from 2016-01-01 \
  --date-to 2016-12-31 \
  --source nasa_power \
  --format json \
  --output stats_2016.json
```

Note: the CLI integrates gap/min season parameters and will fall back to defaults if omitted.

---

## Understanding the Output

The printed tables or JSON contain several sections. Here’s a trimmed sample of the **pandas output**.

```
=== OVERALL STATISTICS ===
Variable      Metric             Value Unit
Precipitation total_mm           1023.4 mm
Precipitation mean_daily         2.80  mm
Precipitation rainy_days         210   days
Temperature   mean_tmax          29.5  °C
Temperature   mean_tmin          18.7  °C
ET0           total_mm           1540.3 mm
Water Balance total_balance     -516.9 mm
Water Balance deficit_days      247   days
...

=== SEASON STATISTICS ===
Season Onset      Cessation Length_Days Variable      Total_mm ...
1      2016-03-12 2016-06-20 101         Precipitation 678.2  ...
1      2016-03-12 2016-06-20 101         Temperature   29.8   ...
1      2016-03-12 2016-06-20 101         Water Balance -112.4 ...
2      2016-10-05 2016-12-15 72          Precipitation 234.5  ...
...
```

JSON output is structured as:

```json
{
  "location": {"lat": -1.286, "lon": 36.817},
  "date_range": {"start": "2016-01-01", "end": "2016-12-31"},
  "source": "nasa_power",
  "statistics": {
    "overall_statistics": { ... },
    "season_statistics": [ {...}, {...} ],
    "seasons_detected": 2
  },
  ...
}
```

Each `season_statistics` entry includes onset/cessation, length and detailed metrics. Use this data to compare years, plan irrigation or evaluate risk.

---

## Spotting Anomalies (optional)

Statistics tell you "what happened"; anomalies tell you "what was unusual". After producing a long time series (say 2010–2020), you can compute anomalies with pandas:

```python
import pandas as pd

df = pd.read_csv('decade_2010s_climate.csv', parse_dates=['date'])
# calculate 30‑year climatology (2010‑2019) for precipitation
clim = df.groupby(df['date'].dt.dayofyear)['precipitation'].mean()

# merge back to compute anomaly
df['dayofyear'] = df['date'].dt.dayofyear
[df, clim]

anoms = df.merge(clim.rename('climatology'), on='dayofyear')
anoms['precip_anom'] = anoms['precipitation'] - anoms['climatology']

# look at 2016 deviations
print(anoms[anoms['date'].dt.year == 2016][['date','precipitation','climatology','precip_anom']].head())
```

You can apply the same idea to temperature or water‑balance series. Chapters 4 and 6 will make even more use of anomalies when comparing periods and datasets.

---

## Practical Exercises

1. **Annual summary**: run the CLI for NASA POWER 2016 data and save the JSON. Inspect the water balance section – was the year in deficit?
2. **Season timing**: change `gap-days` to 20 and rerun; does the rainy season split into more segments?
3. **Anomaly plot**: using the decade CSV from Chapter 1, compute and plot precipitation anomalies. Which months of 2016 were wetter/drier than the 2010–2019 average?

Plotting can be done in a Jupyter notebook using pandas or matplotlib; see the companion notebook `notebooks/statistics_example.ipynb` if included.

---

## Key Takeaways

✅ Statistics convert raw climate data into actionable numbers.  
✅ Seasons are detected using a simple but effective rainfall vs ET0 test.  
✅ Water balance and ET0 help quantify drought risk.  
✅ Output can be produced programmatically or via CLI for automation.  
✅ Anomaly calculations reveal unusual years and guide decision‑making.

---

## What's Next?

Having read the signals, you now know the shape of your climate – how much rain fell, when it fell, and how stressful the year was.  

**Chapter 3: Spotting the Difference** will teach you to compare two periods directly and measure change (e.g., 2010–2015 vs 2016–2020).  

With statistics under your belt, you'll be ready to detect trends and make evidence‑based climate decisions for your farm or research.

---

*End of Chapter 2*
