# Evaluation of Top Three Rain-Based Seasonal Detection Methods  
## Introduction

In evaluating rain-based seasonal detection methods, it is essential to consider criteria that reflect both scientific rigor and practical applicability. Key factors include the types of input variables required, the generalizability of the method across diverse climatic and soil conditions, and the extent to which the method has been adopted by major institutions and operational projects globally. It is important to balance methodological sophistication with feasibility, especially in data-limited contexts, while also ensuring that the approach aligns with real-world agricultural decision-making needs. This evaluation focuses on three representative methods that span this spectrum, from simple rainfall thresholds to integrated soil moisture models and advanced satellite vegetation indices, providing a comprehensive overview of their strengths, limitations, and institutional relevance.

## 1. Rainfall Threshold Method (FAO Approach)  
- **Input Variables**: Daily rainfall only.  
- **Generalizability**:  
  - **Regional**: Hard-coded parameters (e.g., "25mm in first dekad, 20mm in next two") limit global applicability.  
  - **Soil Blindness**: Ignores soil properties (e.g., drainage in sandy vs. clay soils), reducing accuracy in heterogeneous regions.  
- **Institutional Adoption**:  
  - **High**: FAO’s standard method for agrometeorological bulletins and seasonal maps.
  - **Approach Type**: Heuristic, rule-based method using fixed rainfall thresholds.  
  - **Strengths**: Low technical barriers, ideal for resource-limited regions.  
  - **Weaknesses**: Fails in climate-variable zones; no evaporation/temperature integration.  
- **Documentation**: [FAO Handbook (2019)](https://openknowledge.fao.org/server/api/core/bitstreams/9794a931-d49c-494e-82d5-577aec8fbab0/content).  

## 2. Soil Moisture-Integrated Approach  
- **Input Variables**: Rainfall, soil type, temperature, evapotranspiration.  
- **Generalizability**:  
  - **Moderate-High**: Accounts for soil water-holding capacity (e.g., sand vs. clay) and climate.  
  - **Adaptability**: Adjustable parameters for regional calibration (e.g., using SoilGrids data).  
- **Institutional Adoption**:  
  - **Moderate**: World Bank projects (e.g., East Africa climate-smart agriculture); not yet FAO-adopted.
  - **Approach Type**: Model-based, incorporating soil water balance and climate variables.  
  - **Strengths**: Reflects actual planting conditions; superior to rainfall-only methods.  
  - **Weaknesses**: Requires soil data and local calibration.  
- **Documentation**:  
  - [Soil Moisture Data Quality (Drought.gov)](https://www.drought.gov/sites/default/files/2024-12/Soil-Moisture-Data-Quality-Guidance-12-09-2024.pdf).  
  - [FAO AquaCrop Handbook](https://openknowledge.fao.org/server/api/core/bitstreams/fe7359bf-077e-45c0-996f-19891e39b151/content).  

## 3. Vegetation Index-Driven Method (NDVI/MVDI)  
- **Input Variables**: Satellite vegetation indices (NDVI/PRI), rainfall, temperature.  
- **Generalizability**:  
  - **High**: Tracks actual plant "green-up" via satellite; applicable globally.  
  - **Strength**: Less noise from dry spells; captures phenology (e.g., growing season length).  
- **Institutional Adoption**:  
  - **Emerging**: NASA/ESA projects (e.g., MODIS VI); limited operational use in agriculture.
  - **Approach Type**: Model-based using remote sensing to track vegetation phenology.  
  - **Strengths**: Direct biomass monitoring; large-scale suitability.  
  - **Weaknesses**: Cloud cover disrupts data; technical capacity required.  
- **Documentation**:  
  - [NDVI/PRI Researcher’s Guide (METER Group)](https://metergroup.com/education-guides/ndvi-and-pri-the-researchers-complete-guide/).  
  - [MODIS VI Algorithm (NASA)](https://modis.gsfc.nasa.gov/data/atbd/atbd_mod13.pdf).  

## Comparative Summary  
| Method                  | Input Variables             | Approach Type           | Generalizability                      | Institutional Adoption  | Strengths                                         | Limitations                                        |
|-------------------------|----------------------------|------------------------|-------------------------------------|------------------------|--------------------------------------------------|---------------------------------------------------|
| Rainfall Threshold      | Rainfall only              | Heuristic (rule-based) | Regional; parameters often hard-coded for specific climates and soils | High (FAO widely used) | Simple, low data needs, easy to implement         | Limited transferability; ignores soil and temp    |
| Soil Moisture-Integrated| Rainfall + soil + climate  | Model-based            | Moderate-High; adaptable with soil and climate data | Moderate (World Bank projects) | More accurate; accounts for soil water retention  | Requires soil data and calibration; moderate complexity |
| Vegetation Index (MVDI) | Satellite vegetation indices + climate | Model-based            | High; applicable globally via remote sensing | Emerging (NASA/ESA)    | Captures actual plant phenology; large-scale monitoring | Cloud cover issues; technical and data intensive  |


## Recommendations  
1. **Tiered Implementation**:  
   - **Resource-Limited**: FAO rainfall threshold (simple, low-cost).  
   - **Data-Rich Regions**: Soil moisture method (balanced accuracy/feasibility).  
   - **Advanced Monitoring**: NDVI/MVDI for research/policy (e.g., climate adaptation).  

2. **Validation Protocol**:  
   - Ground-truth methods using farmer-reported planting dates.  

## References  
- FAO Rainfall Threshold: [FAO Handbook (2019)](https://openknowledge.fao.org/server/api/core/bitstreams/9794a931-d49c-494e-82d5-577aec8fbab0/content)  
- Soil Moisture Guidance: [Drought.gov Soil Moisture Data Quality](https://www.drought.gov/sites/default/files/2024-12/Soil-Moisture-Data-Quality-Guidance-12-09-2024.pdf)  
- NDVI Algorithms: [MODIS VI Algorithm (NASA)](https://modis.gsfc.nasa.gov/data/atbd/atbd_mod13.pdf)  
- NDVI/PRI Guide: [METER Group NDVI/PRI Guide](https://metergroup.com/education-guides/ndvi-and-pri-the-researchers-complete-guide/)

## Testing threshold-based methods over different regions

Threshold-based methods are among the simplest and most widely used approaches to detect the onset and cessation of rainy seasons. These methods define specific rainfall criteria, such as cumulative rainfall over a certain number of days or a minimum daily rainfall threshold, to objectively determine when the rainy season starts and ends.

### Adopted criteria as applied in previous literature:
| Term           | Definition                                                                                                                  | References                                  |
|----------------|-----------------------------------------------------------------------------------------------------------------------------|---------------------------------------------|
| **Onset Date (OD)**    | The first day of a 3-day period accumulating at least 20 mm of rainfall, with no dry spell longer than 7 days in the following 30 days. | [FAO Handbook (2019)](https://openknowledge.fao.org/server/api/core/bitstreams/9794a931-d49c-494e-82d5-577aec8fbab0/content) |
| **Cessation Date (CD)**| The first day when the accumulated rainfall over ten consecutive days is less than half of the corresponding potential evapotranspiration (PET). | [Kijazi & Reason (2012)](https://doi.org/10.1002/joc.2315) ; [Sebaziga et al. (2024)](https://doi.org/10.1007/s00704-024-05086-3)                     |
| **Season Length (SL)** | The number of days between the onset and cessation dates, calculated by subtracting OD from CD for each year.             | [Gebremichael et al. (2014)](https://core.ac.uk/reader/234654760); [Haleakala et al. (2018)](https://iopscience.iop.org/article/10.1088/1748-9326/ac5560/meta) |

#### Onset Detection for the dataset (1981-2024): Code and Results
Below is the complete Python script to extract daily precipitation data from the CHIRPS dataset using the Earth Engine Python API and detect the onset dates of the long and short rainy seasons for each year from 1981 to 2024, using a precise rainfall and dry spell definition at a particular location. The following code snippet illustrates this process and highlights the ease of programmatic access to high-quality climate data through GEE.

```python
import ee
import datetime
import matplotlib.pyplot as plt
import numpy as np

ee.Initialize()

chirps = ee.ImageCollection('UCSB-CHG/CHIRPS/DAILY')
nairobi = ee.Geometry.Point(36.817223, -1.286389)

# Onset detection parameters for relaxed definition
MIN_TOTAL = 20       # mm total in 3-day window
WINDOW_DAYS = 3      # days in window
DRY_SPELL_LIMIT = 7  # max allowed dry spell length in following 30 days
CHECK_DAYS = 30      # days to check for dry spell after onset window

def get_precip_series(start_date, end_date, print_data=False):
    delta = datetime.timedelta(days=1)
    current_date = start_date
    all_dates = []
    all_precip = []
    
    while current_date <= end_date:
        next_date = current_date + delta
        image = chirps.filterDate(str(current_date), str(next_date)).first()
        if image is not None:
            precip = image.reduceRegion(
                reducer=ee.Reducer.mean(),
                geometry=nairobi,
                scale=5566,
                maxPixels=1e9,
                bestEffort=True
            ).get('precipitation').getInfo()
            precip = precip if precip is not None else 0
        else:
            precip = 0
        
        all_dates.append(current_date)
        all_precip.append(precip)
        current_date = next_date
    
    if print_data:
        n = len(all_dates)
        print(f"Precipitation data from {start_date} to {end_date}:")
        print("First 5 days:")
        for i in range(min(5, n)):
            print(f"  {all_dates[i]}: {all_precip[i]:.2f} mm")
        if n > 10:
            print("  ...")
        print("Last 5 days:")
        for i in range(max(n-5, 0), n):
            print(f"  {all_dates[i]}: {all_precip[i]:.2f} mm")
        print("-" * 40)
    
    return all_dates, all_precip

def find_onset_simple(dates, precip):
    n = len(precip)
    for i in range(n - WINDOW_DAYS - CHECK_DAYS + 1):
        window = precip[i:i+WINDOW_DAYS]
        if sum(window) >= MIN_TOTAL:
            # Check dry spell in following 30 days
            next_30 = precip[i+WINDOW_DAYS:i+WINDOW_DAYS+CHECK_DAYS]
            dry_streak = 0
            max_dry = 0
            for val in next_30:
                if val < 1:
                    dry_streak += 1
                    max_dry = max(max_dry, dry_streak)
                else:
                    dry_streak = 0
            if max_dry <= DRY_SPELL_LIMIT:
                return dates[i]  # Onset found
    return None

start_year = 1981
end_year = 2024

long_onset_results = []
short_onset_results = []

# For monthly climatology calculation
monthly_precip_totals = {m: [] for m in range(1, 13)}

for year in range(start_year, end_year + 1):
    long_rains_start = datetime.date(year, 3, 1)
    long_rains_end = datetime.date(year, 6, 30)
    short_rains_start = datetime.date(year, 9, 1)
    short_rains_end = datetime.date(year, 12, 31)
    
    # Print precipitation data only for first and last year
    print_data_flag = (year == start_year or year == end_year)
    
    # Long rains
    long_dates, long_precip = get_precip_series(long_rains_start, long_rains_end, print_data=print_data_flag)
    long_onset = find_onset_simple(long_dates, long_precip)
    long_onset_results.append((year, long_onset))
    
    # Short rains
    short_dates, short_precip = get_precip_series(short_rains_start, short_rains_end, print_data=print_data_flag)
    short_onset = find_onset_simple(short_dates, short_precip)
    short_onset_results.append((year, short_onset))
    
    print(f"Year {year}: Long rains onset = {long_onset}, Short rains onset = {short_onset}")
    print("=" * 60)
    
    # Collect data for monthly climatology (all months Jan-Dec)
    year_start = datetime.date(year, 1, 1)
    year_end = datetime.date(year, 12, 31)
    year_dates, year_precip = get_precip_series(year_start, year_end, print_data=False)
    
    monthly_sums = {m: 0 for m in range(1, 13)}
    monthly_counts = {m: 0 for m in range(1, 13)}
    for d, p in zip(year_dates, year_precip):
        monthly_sums[d.month] += p
        monthly_counts[d.month] += 1
    
    for m in range(1, 13):
        if monthly_counts[m] > 0:
            monthly_precip_totals[m].append(monthly_sums[m])

# Calculate mean monthly climatology over all years
mean_monthly_precip = []
months = list(range(1, 13))
for m in months:
    if monthly_precip_totals[m]:
        mean_monthly_precip.append(np.mean(monthly_precip_totals[m]))
    else:
        mean_monthly_precip.append(np.nan)

# Plot monthly climatology
plt.figure(figsize=(10, 5))
plt.plot(months, mean_monthly_precip, marker='o', linestyle='-', color='b')
plt.xticks(months)
plt.xlabel('Month')
plt.ylabel('Mean Monthly Precipitation (mm)')
plt.title('Monthly Climatology of Precipitation (1981-2024) - Nairobi')
plt.grid(True)
plt.show()

```

The output below shows the first and last rows of the climate data for each season. This is to verify the retrieved data by the scripts.

```
Precipitation data from 1981-03-01 to 1981-06-30:
First 5 days:
  1981-03-01: 0.00 mm
  1981-03-02: 0.00 mm
  1981-03-03: 0.00 mm
  1981-03-04: 0.00 mm
  1981-03-05: 0.00 mm
  ...
Last 5 days:
  1981-06-26: 0.00 mm
  1981-06-27: 20.50 mm
  1981-06-28: 0.00 mm
  1981-06-29: 0.00 mm
  1981-06-30: 0.00 mm
----------------------------------------
Precipitation data from 1981-09-01 to 1981-12-31:
First 5 days:
  1981-09-01: 0.00 mm
  1981-09-02: 0.00 mm
  1981-09-03: 0.00 mm
  1981-09-04: 0.00 mm
  1981-09-05: 0.00 mm
  ...
Last 5 days:
  1981-12-27: 0.00 mm
  1981-12-28: 0.00 mm
  1981-12-29: 6.31 mm
  1981-12-30: 3.08 mm
  1981-12-31: 0.00 mm
Precipitation data from 2024-03-01 to 2024-06-30:
First 5 days:
  2024-03-01: 0.00 mm
  2024-03-02: 0.00 mm
  2024-03-03: 0.00 mm
  2024-03-04: 0.00 mm
  2024-03-05: 0.00 mm
  ...
Last 5 days:
  2024-06-26: 0.00 mm
  2024-06-27: 0.00 mm
  2024-06-28: 0.00 mm
  2024-06-29: 0.00 mm
  2024-06-30: 0.00 mm
----------------------------------------
Precipitation data from 2024-09-01 to 2024-12-31:
First 5 days:
  2024-09-01: 0.00 mm
  2024-09-02: 0.00 mm
  2024-09-03: 0.00 mm
  2024-09-04: 0.00 mm
  2024-09-05: 0.00 mm
  ...
Last 5 days:
  2024-12-27: 0.00 mm
  2024-12-28: 0.00 mm
  2024-12-29: 0.00 mm
  2024-12-30: 0.00 mm
  2024-12-31: 0.00 mm

```

The figure below illustrates the monthly climatology of precipitation for the selected location, providing an overview of the typical rainfall distribution throughout the year. Accompanying this, the table summarizes the detected onset dates for both the long and short rainy seasons over the period from 1981 to 2024. These onset dates have been identified based on the specific criteria applied in the analysis, enabling a consistent comparison across different years and locations. 

# Location: Nairobi, Kenya (latitude = -1.2921; longitude = 36.8219)
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/nairobi_1981_2024.jpg)

```
Year 1981: Long rains onset = 1981-03-17, Short rains onset = None
============================================================
Year 1982: Long rains onset = 1982-03-29, Short rains onset = None
============================================================
Year 1983: Long rains onset = None, Short rains onset = None
============================================================
Year 1984: Long rains onset = None, Short rains onset = 1984-09-29
============================================================
Year 1985: Long rains onset = 1985-03-19, Short rains onset = 1985-10-27
============================================================
Year 1986: Long rains onset = 1986-04-05, Short rains onset = 1986-10-27
============================================================
Year 1987: Long rains onset = 1987-04-04, Short rains onset = None
============================================================
Year 1988: Long rains onset = 1988-04-04, Short rains onset = None
============================================================
Year 1989: Long rains onset = None, Short rains onset = None
============================================================
Year 1990: Long rains onset = 1990-03-01, Short rains onset = 1990-10-17
============================================================
Year 1991: Long rains onset = None, Short rains onset = None
============================================================
Year 1992: Long rains onset = None, Short rains onset = 1992-11-01
============================================================
Year 1993: Long rains onset = None, Short rains onset = 1993-10-30
============================================================
Year 1994: Long rains onset = None, Short rains onset = 1994-10-27
============================================================
Year 1995: Long rains onset = None, Short rains onset = None
============================================================
Year 1996: Long rains onset = None, Short rains onset = None
============================================================
Year 1997: Long rains onset = 1997-03-24, Short rains onset = None
============================================================
Year 1998: Long rains onset = None, Short rains onset = None
============================================================
Year 1999: Long rains onset = 1999-03-17, Short rains onset = 1999-10-25
============================================================
Year 2000: Long rains onset = None, Short rains onset = None
============================================================
Year 2001: Long rains onset = 2001-04-28, Short rains onset = None
============================================================
Year 2002: Long rains onset = None, Short rains onset = None
============================================================
Year 2003: Long rains onset = 2003-04-19, Short rains onset = 2003-10-28
============================================================
Year 2004: Long rains onset = None, Short rains onset = None
============================================================
Year 2005: Long rains onset = None, Short rains onset = None
============================================================
Year 2006: Long rains onset = None, Short rains onset = None
============================================================
Year 2007: Long rains onset = None, Short rains onset = 2007-11-14
============================================================
Year 2008: Long rains onset = None, Short rains onset = None
============================================================
Year 2009: Long rains onset = None, Short rains onset = None
============================================================
Year 2010: Long rains onset = 2010-03-19, Short rains onset = 2010-10-22
============================================================
Year 2011: Long rains onset = None, Short rains onset = None
============================================================
Year 2012: Long rains onset = 2012-04-01, Short rains onset = None
============================================================
Year 2013: Long rains onset = 2013-03-18, Short rains onset = None
============================================================
Year 2014: Long rains onset = 2014-03-11, Short rains onset = None
============================================================
Year 2015: Long rains onset = 2015-04-02, Short rains onset = None
============================================================
Year 2016: Long rains onset = None, Short rains onset = 2016-11-21
============================================================
Year 2017: Long rains onset = None, Short rains onset = 2017-11-09
============================================================
Year 2018: Long rains onset = 2018-04-03, Short rains onset = None
============================================================
Year 2019: Long rains onset = None, Short rains onset = None
============================================================
Year 2020: Long rains onset = 2020-05-19, Short rains onset = 2020-10-17
============================================================
Year 2021: Long rains onset = None, Short rains onset = 2021-11-26
============================================================
Year 2022: Long rains onset = None, Short rains onset = 2022-10-31
============================================================
Year 2023: Long rains onset = None, Short rains onset = None
============================================================
Year 2024: Long rains onset = 2024-04-02, Short rains onset = None
```
# Location: Dakar, Senegal (latitude = 14.69; longitude = -17.44)
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/dakar_1981_2024.jpg)

```
Year 1981: Long rains onset = None, Short rains onset = None
============================================================
Year 1982: Long rains onset = None, Short rains onset = None
============================================================
Year 1983: Long rains onset = None, Short rains onset = None
============================================================
Year 1984: Long rains onset = None, Short rains onset = None
============================================================
Year 1985: Long rains onset = None, Short rains onset = 1985-09-04
============================================================
Year 1986: Long rains onset = None, Short rains onset = 1986-09-02
============================================================
Year 1987: Long rains onset = None, Short rains onset = 1987-09-01
============================================================
Year 1988: Long rains onset = None, Short rains onset = None
============================================================
Year 1989: Long rains onset = None, Short rains onset = None
============================================================
Year 1990: Long rains onset = None, Short rains onset = None
============================================================
Year 1991: Long rains onset = None, Short rains onset = None
============================================================
Year 1992: Long rains onset = None, Short rains onset = None
============================================================
Year 1993: Long rains onset = None, Short rains onset = None
============================================================
Year 1994: Long rains onset = None, Short rains onset = None
============================================================
Year 1995: Long rains onset = None, Short rains onset = None
============================================================
Year 1996: Long rains onset = None, Short rains onset = 1996-09-21
============================================================
Year 1997: Long rains onset = None, Short rains onset = 1997-09-03
============================================================
Year 1998: Long rains onset = None, Short rains onset = 1998-09-09
============================================================
Year 1999: Long rains onset = None, Short rains onset = None
============================================================
Year 2000: Long rains onset = None, Short rains onset = None
============================================================
Year 2001: Long rains onset = None, Short rains onset = 2001-09-04
============================================================
Year 2002: Long rains onset = None, Short rains onset = 2002-09-01
============================================================
Year 2003: Long rains onset = None, Short rains onset = None
============================================================
Year 2004: Long rains onset = None, Short rains onset = None
============================================================
Year 2005: Long rains onset = None, Short rains onset = 2005-09-13
============================================================
Year 2006: Long rains onset = None, Short rains onset = 2006-09-01
============================================================
Year 2007: Long rains onset = None, Short rains onset = None
============================================================
Year 2008: Long rains onset = None, Short rains onset = None
============================================================
Year 2009: Long rains onset = None, Short rains onset = 2009-09-04
============================================================
Year 2010: Long rains onset = None, Short rains onset = 2010-09-01
============================================================
Year 2011: Long rains onset = None, Short rains onset = 2011-09-01
============================================================
Year 2012: Long rains onset = None, Short rains onset = None
============================================================
Year 2013: Long rains onset = None, Short rains onset = 2013-09-03
============================================================
Year 2014: Long rains onset = None, Short rains onset = None
============================================================
Year 2015: Long rains onset = None, Short rains onset = 2015-09-02
============================================================
Year 2016: Long rains onset = None, Short rains onset = 2016-09-01
============================================================
Year 2017: Long rains onset = None, Short rains onset = None
============================================================
Year 2018: Long rains onset = None, Short rains onset = None
============================================================
Year 2019: Long rains onset = None, Short rains onset = 2019-09-01
============================================================
Year 2020: Long rains onset = None, Short rains onset = 2020-09-01
============================================================
Year 2021: Long rains onset = None, Short rains onset = 2021-09-01
============================================================
Year 2022: Long rains onset = None, Short rains onset = 2022-09-01
============================================================
Year 2023: Long rains onset = None, Short rains onset = 2023-09-01
============================================================
Year 2024: Long rains onset = None, Short rains onset = 2024-09-01
```

# Location: Kisangani, DRC (latitude = 0.52; longitude = 25.20)
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/kisangani_1981_2024.jpg)
```
Year 1981: Long rains onset = 1981-03-05, Short rains onset = 1981-09-01
============================================================
Year 1982: Long rains onset = 1982-03-01, Short rains onset = 1982-09-03
============================================================
Year 1983: Long rains onset = 1983-03-11, Short rains onset = 1983-09-24
============================================================
Year 1984: Long rains onset = 1984-03-10, Short rains onset = 1984-09-14
============================================================
Year 1985: Long rains onset = 1985-03-24, Short rains onset = 1985-09-01
============================================================
Year 1986: Long rains onset = 1986-03-01, Short rains onset = 1986-09-01
============================================================
Year 1987: Long rains onset = 1987-03-01, Short rains onset = 1987-09-01
============================================================
Year 1988: Long rains onset = 1988-03-01, Short rains onset = 1988-09-01
============================================================
Year 1989: Long rains onset = 1989-03-08, Short rains onset = 1989-09-01
============================================================
Year 1990: Long rains onset = 1990-03-05, Short rains onset = 1990-09-01
============================================================
Year 1991: Long rains onset = 1991-03-04, Short rains onset = 1991-09-05
============================================================
Year 1992: Long rains onset = 1992-03-18, Short rains onset = 1992-09-01
============================================================
Year 1993: Long rains onset = 1993-03-01, Short rains onset = 1993-09-06
============================================================
Year 1994: Long rains onset = 1994-04-02, Short rains onset = 1994-09-01
============================================================
Year 1995: Long rains onset = 1995-03-04, Short rains onset = 1995-09-04
============================================================
Year 1996: Long rains onset = 1996-03-01, Short rains onset = 1996-09-09
============================================================
Year 1997: Long rains onset = 1997-03-08, Short rains onset = 1997-09-11
============================================================
Year 1998: Long rains onset = 1998-03-01, Short rains onset = 1998-09-03
============================================================
Year 1999: Long rains onset = 1999-03-02, Short rains onset = 1999-09-05
============================================================
Year 2000: Long rains onset = 2000-03-14, Short rains onset = 2000-09-03
============================================================
Year 2001: Long rains onset = 2001-03-16, Short rains onset = 2001-09-06
============================================================
Year 2002: Long rains onset = 2002-03-02, Short rains onset = 2002-09-04
============================================================
Year 2003: Long rains onset = 2003-03-01, Short rains onset = 2003-09-12
============================================================
Year 2004: Long rains onset = 2004-03-04, Short rains onset = 2004-09-01
============================================================
Year 2005: Long rains onset = 2005-03-01, Short rains onset = 2005-09-03
============================================================
Year 2006: Long rains onset = 2006-03-06, Short rains onset = 2006-09-01
============================================================
Year 2007: Long rains onset = 2007-03-01, Short rains onset = 2007-09-04
============================================================
Year 2008: Long rains onset = 2008-03-03, Short rains onset = 2008-09-01
============================================================
Year 2009: Long rains onset = 2009-03-13, Short rains onset = 2009-09-01
============================================================
Year 2010: Long rains onset = 2010-03-08, Short rains onset = 2010-09-01
============================================================
Year 2011: Long rains onset = 2011-03-01, Short rains onset = 2011-09-07
============================================================
Year 2012: Long rains onset = 2012-03-07, Short rains onset = 2012-09-06
============================================================
Year 2013: Long rains onset = 2013-03-01, Short rains onset = 2013-09-06
============================================================
Year 2014: Long rains onset = 2014-03-01, Short rains onset = 2014-09-01
============================================================
Year 2015: Long rains onset = 2015-03-03, Short rains onset = 2015-09-05
============================================================
Year 2016: Long rains onset = 2016-03-02, Short rains onset = 2016-09-02
============================================================
Year 2017: Long rains onset = 2017-03-01, Short rains onset = 2017-09-07
============================================================
Year 2018: Long rains onset = 2018-03-01, Short rains onset = 2018-09-05
============================================================
Year 2019: Long rains onset = 2019-03-04, Short rains onset = 2019-09-05
============================================================
Year 2020: Long rains onset = 2020-03-01, Short rains onset = 2020-09-05
============================================================
Year 2021: Long rains onset = 2021-03-04, Short rains onset = 2021-09-05
============================================================
Year 2022: Long rains onset = 2022-03-10, Short rains onset = 2022-09-01
============================================================
Year 2023: Long rains onset = 2023-03-04, Short rains onset = 2023-09-02
============================================================
Year 2024: Long rains onset = 2024-03-09, Short rains onset = 2024-09-22
```

# Location: Niamey, Niger (latitude = 13.521; longitude = 2.105)
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/niamey_1981_2024.jpg)

```
Year 1981: Long rains onset = None, Short rains onset = None
============================================================
Year 1982: Long rains onset = None, Short rains onset = None
============================================================
Year 1983: Long rains onset = None, Short rains onset = None
============================================================
Year 1984: Long rains onset = None, Short rains onset = None
============================================================
Year 1985: Long rains onset = None, Short rains onset = None
============================================================
Year 1986: Long rains onset = None, Short rains onset = None
============================================================
Year 1987: Long rains onset = None, Short rains onset = None
============================================================
Year 1988: Long rains onset = None, Short rains onset = 1988-09-02
============================================================
Year 1989: Long rains onset = None, Short rains onset = 1989-09-01
============================================================
Year 1990: Long rains onset = 1990-05-06, Short rains onset = None
============================================================
Year 1991: Long rains onset = 1991-05-25, Short rains onset = None
============================================================
Year 1992: Long rains onset = None, Short rains onset = None
============================================================
Year 1993: Long rains onset = None, Short rains onset = None
============================================================
Year 1994: Long rains onset = None, Short rains onset = None
============================================================
Year 1995: Long rains onset = None, Short rains onset = None
============================================================
Year 1996: Long rains onset = None, Short rains onset = None
============================================================
Year 1997: Long rains onset = None, Short rains onset = 1997-09-01
============================================================
Year 1998: Long rains onset = None, Short rains onset = 1998-09-03
============================================================
Year 1999: Long rains onset = None, Short rains onset = 1999-09-03
============================================================
Year 2000: Long rains onset = None, Short rains onset = None
============================================================
Year 2001: Long rains onset = None, Short rains onset = 2001-09-01
============================================================
Year 2002: Long rains onset = None, Short rains onset = None
============================================================
Year 2003: Long rains onset = None, Short rains onset = None
============================================================
Year 2004: Long rains onset = None, Short rains onset = None
============================================================
Year 2005: Long rains onset = None, Short rains onset = 2005-09-06
============================================================
Year 2006: Long rains onset = None, Short rains onset = None
============================================================
Year 2007: Long rains onset = None, Short rains onset = None
============================================================
Year 2008: Long rains onset = None, Short rains onset = None
============================================================
Year 2009: Long rains onset = None, Short rains onset = 2009-09-01
============================================================
Year 2010: Long rains onset = None, Short rains onset = 2010-09-02
============================================================
Year 2011: Long rains onset = None, Short rains onset = None
============================================================
Year 2012: Long rains onset = None, Short rains onset = 2012-09-01
============================================================
Year 2013: Long rains onset = None, Short rains onset = None
============================================================
Year 2014: Long rains onset = None, Short rains onset = None
============================================================
Year 2015: Long rains onset = None, Short rains onset = 2015-09-01
============================================================
Year 2016: Long rains onset = 2016-05-12, Short rains onset = 2016-09-01
============================================================
Year 2017: Long rains onset = None, Short rains onset = None
============================================================
Year 2018: Long rains onset = None, Short rains onset = None
============================================================
Year 2019: Long rains onset = None, Short rains onset = None
============================================================
Year 2020: Long rains onset = None, Short rains onset = 2020-09-01
============================================================
Year 2021: Long rains onset = None, Short rains onset = None
============================================================
Year 2022: Long rains onset = None, Short rains onset = None
============================================================
Year 2023: Long rains onset = None, Short rains onset = None
============================================================
Year 2024: Long rains onset = None, Short rains onset = None          
```
# Location: Abidjan, Cote d' Ivoire (latitude = 5.345; longitude = -4.024)
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/abidjan_1981_2024.jpg)

```
Year 1981: Long rains onset = 1981-04-17, Short rains onset = 1981-10-05
============================================================
Year 1982: Long rains onset = 1982-03-13, Short rains onset = None
============================================================
Year 1983: Long rains onset = None, Short rains onset = None
============================================================
Year 1984: Long rains onset = 1984-03-14, Short rains onset = 1984-09-12
============================================================
Year 1985: Long rains onset = 1985-04-16, Short rains onset = 1985-09-05
============================================================
Year 1986: Long rains onset = 1986-03-23, Short rains onset = 1986-10-18
============================================================
Year 1987: Long rains onset = 1987-03-14, Short rains onset = 1987-09-07
============================================================
Year 1988: Long rains onset = 1988-04-20, Short rains onset = 1988-10-02
============================================================
Year 1989: Long rains onset = 1989-03-11, Short rains onset = 1989-09-11
============================================================
Year 1990: Long rains onset = 1990-03-17, Short rains onset = 1990-11-12
============================================================
Year 1991: Long rains onset = 1991-03-24, Short rains onset = None
============================================================
Year 1992: Long rains onset = 1992-04-11, Short rains onset = 1992-09-08
============================================================
Year 1993: Long rains onset = 1993-03-18, Short rains onset = 1993-09-14
============================================================
Year 1994: Long rains onset = 1994-03-09, Short rains onset = 1994-09-28
============================================================
Year 1995: Long rains onset = 1995-03-15, Short rains onset = 1995-11-13
============================================================
Year 1996: Long rains onset = 1996-03-02, Short rains onset = 1996-11-03
============================================================
Year 1997: Long rains onset = 1997-03-21, Short rains onset = 1997-10-09
============================================================
Year 1998: Long rains onset = 1998-04-18, Short rains onset = 1998-10-06
============================================================
Year 1999: Long rains onset = 1999-03-31, Short rains onset = 1999-10-24
============================================================
Year 2000: Long rains onset = 2000-03-25, Short rains onset = None
============================================================
Year 2001: Long rains onset = 2001-03-12, Short rains onset = 2001-11-22
============================================================
Year 2002: Long rains onset = 2002-04-06, Short rains onset = 2002-10-18
============================================================
Year 2003: Long rains onset = 2003-03-25, Short rains onset = 2003-10-14
============================================================
Year 2004: Long rains onset = 2004-04-25, Short rains onset = 2004-10-09
============================================================
Year 2005: Long rains onset = 2005-03-11, Short rains onset = 2005-09-26
============================================================
Year 2006: Long rains onset = 2006-03-02, Short rains onset = 2006-10-11
============================================================
Year 2007: Long rains onset = 2007-03-16, Short rains onset = 2007-10-04
============================================================
Year 2008: Long rains onset = 2008-03-03, Short rains onset = 2008-10-15
============================================================
Year 2009: Long rains onset = 2009-03-28, Short rains onset = None
============================================================
Year 2010: Long rains onset = 2010-03-08, Short rains onset = 2010-09-22
============================================================
Year 2011: Long rains onset = 2011-03-14, Short rains onset = 2011-09-19
============================================================
Year 2012: Long rains onset = 2012-04-29, Short rains onset = 2012-09-20
============================================================
Year 2013: Long rains onset = 2013-05-09, Short rains onset = 2013-10-12
============================================================
Year 2014: Long rains onset = 2014-03-07, Short rains onset = 2014-10-25
============================================================
Year 2015: Long rains onset = 2015-03-14, Short rains onset = 2015-10-08
============================================================
Year 2016: Long rains onset = 2016-03-16, Short rains onset = 2016-10-12
============================================================
Year 2017: Long rains onset = 2017-04-02, Short rains onset = 2017-09-28
============================================================
Year 2018: Long rains onset = 2018-03-23, Short rains onset = 2018-10-06
============================================================
Year 2019: Long rains onset = 2019-03-20, Short rains onset = 2019-09-18
============================================================
Year 2020: Long rains onset = 2020-03-09, Short rains onset = 2020-09-26
============================================================
Year 2021: Long rains onset = 2021-04-15, Short rains onset = 2021-10-12
============================================================
Year 2022: Long rains onset = 2022-03-31, Short rains onset = 2022-10-12
============================================================
Year 2023: Long rains onset = 2023-03-08, Short rains onset = 2023-10-03
============================================================
Year 2024: Long rains onset = 2024-04-22, Short rains onset = 2024-09-29
```
| Region Type         | Location                | Latitude   | Longitude   | Notes                                                                                   |
|---------------------|-------------------------|------------|-------------|-----------------------------------------------------------------------------------------|
| **Bimodal Region**   | Nairobi, Kenya          | -1.2921    | 36.8219     | Bimodal rainfall with long rains (Mar–May) and short rains (Oct–Dec) driven by ITCZ.   |
|                     | Kisumu, Kenya           | -0.0900    | 34.7600     | Characteristic bimodal rainfall with long and short rainy seasons.                      |
|                     | Dar es Salaam, Tanzania | -6.7900    | 39.2100     | Coastal bimodal rainfall pattern.                                                      |
| **Unimodal Region**  | Niamey, Niger   | 13.5214     | 2.1053     | Exhibits a single rainy season.                            |
|                     | Dakar, Senegal          | 14.6900    | -17.4400    | West African unimodal rainfall pattern.                                                |
| **Very Wet Region**  | Abidjan, Cote d' Ivoire       | 5.345     | -4.024      | One of Africa’s wettest capitals, very heavy rainfall.                            |
|                     | Kisangani, DRC          | 0.5200     | 25.2000     | Located in the Congo Basin rainforest, very high rainfall.                              |
| **Very Dry Region**  | Timbuktu, Mali          | 16.7700    | -3.0000     | Located in the Sahara Desert region, extremely low rainfall, ideal for dry climate test. |
|                     | Aswan, Egypt            | 24.0900    | 32.9000     | Hot desert climate with minimal precipitation. |                                         

# Extended list of regions and coordinates used for testing the seasonality module to identify potential challenges.

| Location                 | Latitude  | Longitude  | Rainfall Regime Type         | Rainfall Pattern  | Notes                                                  |
|--------------------------|-----------|------------|------------------------------|-------------------|--------------------------------------------------------|
| Kigali, Rwanda           | -1.95     | +30.06     | High Rainfall Tropical       | Bimodal           | Rainforest zone with bimodal rainfall                   |
| Kisangani, DR Congo      | +0.52     | +25.20     | High Rainfall Tropical       | Bimodal           | Equatorial rainforest climate with two rainy seasons   |
| Kampala, Uganda          | +0.35     | +32.58     | High Rainfall Tropical       | Bimodal           | Equatorial climate with two rainy seasons               |
| Accra, Ghana (Gulf of Guinea) | +5.55     | -0.20      | High Rainfall Coastal Bimodal| Bimodal           | Coastal with two rainy seasons                           |
| Abidjan, Ivory Coast     | +5.35     | -4.00      | High Rainfall Coastal Tropical| Bimodal           | Coastal rainforest with two rainy seasons               |
| Nairobi, Kenya           | -1.29     | +36.82     | Seasonal Savanna             | Unimodal          | Wet season May-Oct, moderate rainfall                    |
| Kisumu, Kenya (Lake Victoria)  | -0.09     | +34.75     | Seasonal Bimodal             | Bimodal           | Distinct long and short rains, orographic effects       |
| Dakar, Senegal           | +14.69    | -17.44     | Low Rainfall Semi-arid       | Unimodal          | Sahelian climate with short rainy season                |
| Timbuktu, Mali           | +16.77    | -3.00      | Low Rainfall Arid            | Unimodal          | Sahara Desert, very low rainfall (<250 mm)               |
| Niamey, Niger            | +13.52    | +2.12      | Low Rainfall Semi-arid       | Unimodal          | Sahelian zone, short distinct rainy season              |
| Windhoek, Namibia        | -22.57    | +17.08     | Low Rainfall Semi-arid       | Unimodal          | Dryland with frequent droughts                           |
| Mogadishu, Somalia       | +2.03     | +45.34     | Semi-arid / Variable         | Other    | Dryland with variable seasonal rainfall                  |
| Addis Ababa, Ethiopia    | +9.03     | +38.74     | Complex Seasonal             | Other    | Multiple onset dates, two rainy seasons in some parts   |
| Kitale, Kenya            | +0.97     | +35.00     | Complex Seasonal             | Other    | Orographic and local effects cause variable onset/cessation |
| Kalahari Desert (Botswana area) | -23.70    | +22.50     | Low Rainfall Arid            | Unimodal          | Semi-arid desert, low and sporadic rainfall              |
| Aswan, Egypt             | +24.09    | +32.90     | Low Rainfall Arid            | Unimodal          | Desert climate, extremely low rainfall, very dry conditions |



### Rationale and Context

- **Bimodal Regions:** Equatorial East African locations such as Nairobi, Kisumu, and Dar es Salaam have two distinct rainy seasons due to the seasonal migration of the Inter-Tropical Convergence Zone (ITCZ).
- **Unimodal Regions:** Areas in the Sahel and parts of East and West Africa experience a single rainy season annually.
- **Very Wet Regions:** Equatorial rainforest zones like Gabon and Congo Basin receive heavy rainfall year-round.
- **Very Dry Regions:** Sahara Desert and parts of northern Africa (e.g., Timbuktu, Aswan) have negligible rainfall, ideal to test dry onset criteria.

# General Knowledge
Generally, approaches used to determine the season's timing fall into two main categories:

**1.Methods based on regional-scale or large scale rain system features.**
 <br>- *Regional onset:* E.g- day when the ITCZ shift from 5N to 10N
 <br>- *Dynamical onset:* E.g- day when the sign, of  the difference of moist-static energy between Sahel and Gulf of Guinea, change from negative to positive (increased warming and moistening of the Sahel)

**2.Methods based on local-scale (i.e., at a single station or grid-point)** 

- *Agro method:* date when rainfall accumulated over 3 consecutive days is at least 20 mm and when no dry spell within the next 30 days exceeds 7 days. (Sivakumar, 1988)

- *Isochrone method:* “Threshold based” analysis technique 
<br> • Check the date the for which a specific fraction of the average rainy-season total rainfall amount has fallen. (Velinga et al., 2013)
<br> • Onset date based on the accumulation of rainfall to a predefined threshold, starting from a specific date  (Lo et al., 2007)

- *“Harmonic analysis”* of daily time series using the changes occurring in the course of  the annual cycle of the precipitations. (Liebmann and Marengo, 2001; Dunning et al., 2016)

# Onset of the Agricultural Season detection at ACMAD
### Core Criteria
- *Simplicity and efficiency*
- *Applicable everywhere*
- *Meaningful for managerial perspective*

| Method         |                 | 
|---------------------|-------------------------|
| ➢ Onset date based on the accumulation of **50mm** rainfall to a predefined threshold, starting from **a specific date** (Lo et al., 2007). <br> **Advantage:** <br> - No need of prior knowledge of the climatological annual or wet-season mean <br> - Easily measurable and understandable <br> - Readily applicable for management related decision. | ➢ **“Harmonic analysis”** of daily time series using the changes occurring in the course of  the annual cycle of the precipitations.(Liebmann and Marengo, 2001; Dunning et al., 2016) <br> **Advantage:** <br> - Provide the information about the rainfall regime of the location: single or multiple wet season <br> - Give an idea of when to start the monitoring of the season <br> - Further help in season cessation detection.|
|<br> **Procedure** <p> <br> **1. Climatological dates detection:** <br> 1. Derive the climatological daily mean rainfall time series <br> 2. Compute the climatological cumulative daily rainfall time series Q(t) <br> 3. Retrieve the 75% and 125% of climatological cumulative daily rainfall series.  <br> 4. Identify the dates at which each of the above cumulative curves reach the 50 mm threshold: C for the climo, L and E for the 75% and 125% curves respectively.</p> <br> **2. Yearly date detection** <br> 1. Compute the cumulative time of the current (or any given) <br> 2. identify the date (D) at which the 50 mm threshold is reached. <p> <br> **3. Monitoring : onset Status** <br> - If D < E then the current year has early start. <br> - If E < D < C then the current year has normal to early start. <br> - If C < D < L then the current year has normal to late start. <br> - If  L < D then the current year has late start.</p>|| 

### Note
**50mm:** amount of rainfall required to generate new plant growth after the dry season (Cook and Heerdegen, 2001)

# Onset of the Agricultural Season detection at AGRHYMET RCC-WAS 

The definitions of the agroclimatic characteristics of the season (start date, end
 date, duration of dry spells) are based on the work of Dr. SIVAKUMAR and his colleagues in the Sahel in the 1990s. The start date of the agronomic season is defined as follows, depending on the
 zone:

| For Sahelian countries with a monomodal rainfall regime  |  For the coastal countries of the Gulf of Guinea  | 
|----------------|-----------------|
| ➢ The rainy season is considered to have started (from an agronomic point of view) when, from  March 15 onwards, a cumulative rainfall of at least 20 mm is recorded in one (01) to three (03) consecutive days, without a dry spell exceeding 20 days being observed in the following 30 days. <p> <br> ➢ However, for localities north of the 400 mm isohyet, the cumulative rainfall threshold considered is 15 mm (instead of 20 mm), and the date from which the search for this rainfall threshold is carried out is May 1 (instead of March 15).</p>|<p> <br> ➢ In areas with a monomodal rainfall pattern (northern areas, Latitude above 8°N), the rainy season is considered to start on March 15, when a cumulative rainfall of at least 20 mm over 01 to 03 consecutive days is recorded, without a dry spell lasting more than 10 days being observed in the following 30 days.</p> <br> ➢ In areas with a bimodal rainfall pattern (southern parts, latitude below 8°N, where there are two rainy seasons: a long and a short one), <p> <br> - The long rainy season begins when, from February 1 onwards, there is a cumulative rainfall of at least 20 mm over 01 to 03 consecutive days, without a dry spell lasting more than 10 days in the following 30 days.</p> <p> <br> - The short rainy season starts when, from August 15 onwards, at least 10 mm are recorded in 01 to 03 consecutive days, with no dry spell lasting more than 20 days in the following 30 days.</p>
 |

# Onset of the Agricultural Season detection at FAO

The [FAO](https://www.fao.org/4/t0732e/T0732E05.htm) methodology for analyzing the growing period focuses on quantifying the time each year when rainfall moisture supply is climatically adequate for crop growth. The key components are:

## 1. Formulation of Onset (Beginning of Growing Period - BEG)

The growing period begins when moisture supply from rainfall and soil storage reaches **half of the potential evapotranspiration (0.5 ET)**. This threshold reflects the minimal moisture needed for crop germination and establishment, which is less than full evapotranspiration demand. The date when moisture supply equals or exceeds 0.5 ET is taken as the reference onset of the growing period.

## 2. Humid Period (BH-EH)

A "normal" growing period includes a humid period when rainfall exceeds potential evapotranspiration (P > ET), ensuring full crop water needs and replenishment of soil moisture. This period is marked by surplus moisture and is crucial for crop growth. The beginning (BH) and end (EH) of this humid period define its length.

## 3. Formulation of Cessation (End of Growing Period - END)

The growing period ends when moisture supply again falls below 0.5 ET in the post-humid period, indicating the end of effective rainfall. However, crops may continue to grow by utilizing stored soil moisture. The model assumes a reference soil moisture storage of **up to 100 mm** available to crops, which extends the growing period beyond the rainy season. The time taken to exhaust this stored moisture is added to the rainy season duration to define the reference end of the growing period.

## 4. Seasonal Length (Length of Growing Period - LGP)

The growing period length is the continuous time from BEG to END when moisture supply is at least 0.5 ET, including the time to use stored soil moisture. The LGP is classified as:  
- **Normal (N):** Includes a humid period with surplus moisture.  
- **Intermediate (I):** No humid period; moisture supply is always below full ET but above 0.5 ET.  
- Other types include all-year humid or all-year dry, though these are rare.

## 5. Moisture Periods within the Growing Season

For a normal growing period, three moisture periods are distinguished:  
- First intermediate period (BEG-BH): moisture supply between 0.5 ET and full ET but with deficit.  
- Humid period (BH-EH): moisture supply exceeds ET (surplus).  
- Second intermediate period (EH-END): moisture supply again between 0.5 ET and ET with deficit.

An **inter-humid intermediate period (EH-BH)** can occur in bimodal rainfall areas, representing a dry spell between two humid periods, treated as two growing periods separated artificially.

---

### Summary

- **Onset (BEG):** Moisture supply ≥ 0.5 ET marks start.  
- **Cessation (END):** Moisture supply falls below 0.5 ET after humid period plus time to exhaust up to 100 mm soil moisture storage.  
- **Seasonal length (LGP):** Duration from BEG to END, including stored moisture use, defines the growing season length.

This approach uses a water balance model comparing rainfall plus soil moisture storage against potential evapotranspiration to define growing periods climatically, independent of specific crops or soils, serving as a reference for land suitability assessments.

# Implementation: Onset of the Agricultural Season detection at FAO
## Key Equations Used in the Analysis ([FAO](https://www.fao.org/4/x0490e/x0490e07.htm#chapter%203%20%20%20meteorological%20data))

Below are the principal equations embedded within the analysis script. These mathematical expressions underpin all major climate and agricultural metrics calculated by the program.

### 1. Hargreaves Equation for Reference Evapotranspiration $\( ET_0 \)$

$$
ET_0 = 0.0023 \times \sqrt{T_{\text{max}} - T_{\text{min}}} \times (T_{\text{mean}} + 17.8) \times R_a
$$

Where:
- $\( T_{\text{max}} \)$ and $\( T_{\text{min}} \)$ are the daily maximum and minimum temperatures (°C).
- $\( R_a \)$ is extraterrestrial radiation (mm/day).

### 2. Mean Daily Temperature

$$
T_{\text{mean}} = \frac{T_{\text{max}} + T_{\text{min}}}{2}
$$

### 3. Extraterrestrial Radiation $\( R_a \)$

$$
R_a = \frac{24 \times 60}{\pi} \times G_{sc} \times d_r \times \left[
\omega_s \times \sin(\phi) \times \sin(\delta) + \cos(\phi) \times \cos(\delta) \times \sin(\omega_s)
\right]
$$

Where:
- $G_{sc}$ = 0.0820 MJ $m^{-2}min^{-1}$
- All other terms as defined below.

### 4. Degree to Radian Conversion

$$
\text{radians} = \text{degrees} \times \frac{\pi}{180}
$$

### 5. Solar Declination Angle

$$
\delta = 0.409 \times \sin\left(\frac{2\pi}{365}J - 1.39\right)
$$

Where:
- $\( J \)$ is the day of the year.

### 6. Inverse Relative Distance Earth-Sun

$$
d_r = 1 + 0.033 \times \cos\left(\frac{2\pi}{365}J\right)
$$

### 7. Sunset Hour Angle

$$
\omega_s = \arccos\left(-\tan(\phi) \times \tan(\delta)\right)
$$

Where:
- $\( \phi \)$ is the latitude in radians.
- $\( \delta \)$ is the solar declination.

### 8. Rain Threshold for Onset and Cessation Detection

$$
\text{Threshold} = 0.5 \times ET_0
$$

$$
\text{Rainy Flag} =
\begin{cases}
\text{True}  & \text{if precipitation} \geq 0.5 \times ET_0 \\
\text{False} & \text{otherwise}
\end{cases}
$$


```python
import requests
import pandas as pd
import math
from datetime import datetime, timedelta
import matplotlib.pyplot as plt

# ------------ Climate data fetching -------------------------------
def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    response = requests.get(url, params=params)
    if response.status_code == 200:
        data = response.json()
        dates = data['daily']['time']
        print(f"Received {len(dates)} days from {start_date} to {end_date}")
        df = pd.DataFrame({
            "date": pd.to_datetime(dates),
            "tmax": data["daily"]["temperature_2m_max"],
            "tmin": data["daily"]["temperature_2m_min"],
            "precip": data["daily"]["precipitation_sum"],
        })
        return df
    else:
        raise Exception(f"API error {response.status_code}: {response.text}")

# ------------ Helper functions for ET0 calculation ----------------
def deg2rad(deg): return deg * math.pi / 180.0
def day_of_year(date): return date.timetuple().tm_yday
def sol_dec(J): return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)
def inv_rel_dist_earth_sun(J): return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)
def sunset_hour_angle(lat, sol_decl):
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)
def et_rad(lat, sol_decl, sha, ird):
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra
def hargreaves(tmin, tmax, Ra):
    if tmax is None or tmin is None or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

# ------------ Calculate ET0 for a period ---------------------------
def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    df = get_climate_data(lat, lon, start_date, end_date, model)
    lat_rad = deg2rad(lat)
    et_values = []
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    df["ET0_mm_day"] = et_values
    return df

# ------------ Monthly chunks for year -------------------------------
def monthly_chunks(year):
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

# ------------ Fetch and calculate ET0 for full year -----------------
def fetch_full_year_et(lat, lon, year, model="MRI_AGCM3_2_S"):
    all_dfs = []
    for start, end in monthly_chunks(year):
        print(f"Fetching data for {start} to {end} with model {model}")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        all_dfs.append(df_month)
    full_df = pd.concat(all_dfs).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date")

# ------------ Detect onset and cessation dates ----------------------
def detect_onset_cessation(df, gap_days=30, min_rainy_period_days=5):
    precip = df["precip"].to_numpy()
    et0 = df["ET0_mm_day"].to_numpy()
    dates = df["date"].to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            onset_date = dates[i]
            dry_counter = 0
            j = i + 1
            cessation_date = None

            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    if dry_counter >= gap_days:
                        cessation_date = dates[j - gap_days]
                        break
                else:
                    dry_counter = 0
                j += 1

            if cessation_date is None:
                cessation_date = None

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_period_days:
                results.append({"onset": onset_date, "cessation": cessation_date, "length_days": rainy_duration})

            if cessation_date:
                try:
                    idx_after_cess = next(idx for idx, v in enumerate(dates) if v == cessation_date)
                    i = idx_after_cess + 1
                except StopIteration:
                    i = j
            else:
                break
        else:
            i += 1
    return results

# ------------ Main execution -----------------------------------------
if __name__ == "__main__":
    latitude = -1.2921    # Nairobi latitude
    longitude = 36.8219   # Nairobi longitude
    year = 1985            # Example year (you can change)
    model = "MRI_AGCM3_2_S"

    df_et = fetch_full_year_et(latitude, longitude, year, model)

    print(df_et.head())
    print(f"Total days retrieved: {len(df_et)}")

    onset_cessation_pairs = detect_onset_cessation(df_et, gap_days=30, min_rainy_period_days=5)
    if not onset_cessation_pairs:
        print("No onset detected.")
    else:
        for idx, pair in enumerate(onset_cessation_pairs, 1):
            onset_str = pd.to_datetime(pair["onset"]).strftime('%Y-%m-%d')
            cessation_str = pd.to_datetime(pair["cessation"]).strftime('%Y-%m-%d') if pair["cessation"] else "No cessation detected"
            length = pair["length_days"]
            print(f"Rainy period {idx}: Onset = {onset_str} ; Cessation = {cessation_str} ; Growing season length = {length} days")
            
#------------------visualisation----------------------            

plt.figure(figsize=(12,4))
plt.plot(df_et["date"], df_et["precip"], label="Precipitation (mm)", color="blue")
plt.plot(df_et["date"], df_et["ET0_mm_day"]*0.5, label="0.5 * ET0", color="orange")

for season in onset_cessation_pairs:
    onset = pd.to_datetime(season["onset"])
    cess = pd.to_datetime(season["cessation"]) if season["cessation"] else df_et["date"].iloc[-1]
    plt.axvspan(onset, cess, color="green", alpha=0.3)

plt.legend()
plt.title("Precipitation, 0.5 ET0 and Growing Seasons-Nairobi 1985")

# Save the plot as a PNG file
plt.savefig("growing_seasons_Nairobi.jpg", format='jpeg', dpi=300, bbox_inches='tight')

plt.show()
```
# Location: Nairobi, Kenya (latitude = -1.2921; longitude = 36.8219)
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/nairobi_1981_2024.jpg)

```
        date  tmax  tmin  precip  ET0_mm_day
0 1985-01-01  20.5  14.5    2.48    7.214235
1 1985-01-02  20.7  14.3    7.88    7.454834
2 1985-01-03  24.4  13.0    0.29   10.293574
3 1985-01-04  24.2  12.8    0.00   10.243340
4 1985-01-05  24.5   9.7    0.00   11.228302
Total days retrieved: 365
Rainy period 1: Onset = 1985-02-18 ; Cessation = 1985-05-04 ; Growing season length = 76 days
Rainy period 2: Onset = 1985-10-21 ; Cessation = No cessation detected ; Growing season length = 72 days
```
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/growing_seasons_Nairobi.jpg)

# Location: Dakar, Senegal (latitude = 14.69; longitude = -17.44)
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/dakar_1981_2024.jpg)
```
        date  tmax  tmin  precip  ET0_mm_day
0 1985-01-01  24.2  16.1     0.0    7.143073
1 1985-01-02  24.7  16.3     0.0    7.351377
2 1985-01-03  25.0  17.3     0.0    7.168466
3 1985-01-04  25.3  17.0     0.0    7.454287
4 1985-01-05  24.2  16.7     0.0    6.970280
Total days retrieved: 365
Rainy period 1: Onset = 1985-07-28 ; Cessation = 1985-10-11 ; Growing season length = 76 days
```
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/growing_seasons_Dakar.jpg)

# Location: Kisangani, DRC (latitude = 0.52; longitude = 25.20)
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/kisangani_1981_2024.jpg)
```
        date  tmax  tmin  precip  ET0_mm_day
0 1985-01-01  29.3  21.8    2.96    9.701248
1 1985-01-02  30.4  22.5    0.56   10.169616
2 1985-01-03  30.8  21.5    3.82   10.966429
3 1985-01-04  29.7  20.9    2.93   10.468574
4 1985-01-05  30.7  20.8    0.32   11.227816
Total days retrieved: 365
Rainy period 1: Onset = 1985-02-18 ; Cessation = No cessation detected ; Growing season length = 317 days
```
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/growing_seasons_Kisangani.jpg)

# Location: Niamey, Niger (latitude = 13.521; longitude = 2.105)
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/niamey_1981_2024.jpg)

```
        date  tmax  tmin  precip  ET0_mm_day
0 1985-01-01  31.4  15.0     0.0   11.215947
1 1985-01-02  31.2  13.9     0.0   11.351808
2 1985-01-03  31.9  14.7     0.0   11.545533
3 1985-01-04  33.0  15.7     0.0   11.892651
4 1985-01-05  32.0  15.2     0.0   11.529304
Total days retrieved: 365
Rainy period 1: Onset = 1985-07-05 ; Cessation = 1985-09-15 ; Growing season length = 73 days
```
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/growing_seasons_Niamey.jpg)

# Location: Abidjan, Cote d' Ivoire (latitude = 5.345; longitude = -4.024)
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/abidjan_1981_2024.jpg)
```
        date  tmax  tmin  precip  ET0_mm_day
0 1985-01-01  30.3  23.7    0.14    8.841683
1 1985-01-02  31.5  22.1    0.00   10.513708
2 1985-01-03  29.7  22.5    0.00    9.065370
3 1985-01-04  27.4  23.7    2.53    6.423438
4 1985-01-05  29.2  23.9    4.63    7.873294
Total days retrieved: 365
Rainy period 1: Onset = 1985-02-10 ; Cessation = No cessation detected ; Growing season length = 325 days
```
![](https://github.com/Rwema25/AE-project/blob/main/wiki_images/growing_seasons_Abidjan.jpg)

## Methodology: Formulation of Onset for West African monsoon (Vellinga et al., 2012)

### Overview

The attached paper investigates the timing of the West African monsoon (WAM) onset using several objective indicators. The methodology is designed to be applicable to both observational datasets and dynamical seasonal forecast models, accounting for the challenges of rainfall biases in climate models.

### Onset Definitions

The paper classifies onset definitions into two main types:

- **Local Onset Indicators**: Focused on rainfall at specific locations, often for agricultural applications.
- **Large-Scale Onset Indicators**: Based on broader meteorological or dynamical changes in the monsoon system, not limited to rainfall.

To capture different aspects of the onset process, the study uses four distinct onset indicators:

#### 1. Rainfall-Based Onset Indicator

- **Purpose**: Identifies the timing of the northward shift in rainfall maxima from the Gulf of Guinea coast to the Sahel.
- **Method**:  
  - Calculate the difference between area-averaged, standardized rainfall in a southern box (0–10°N) and a northern box (10–20°N), both zonally averaged between 10°W and 10°E.
  - Smooth the data with a ten-day running mean.
  - The onset date is when this difference time series crosses zero (from negative to positive) and remains positive for at least 15 days, to avoid false onsets.
  - This method is relatively insensitive to model biases in absolute rainfall amounts.

#### 2. OLR-Based Onset Indicator

- **Purpose**: Uses changes in convective activity to define onset, as measured by outgoing longwave radiation (OLR).
- **Method**:  
  - Identify grid points where OLR falls below a threshold (e.g., 180 W/m² for observations, adjusted for models).
  - For each latitude (0–20°N), count the number of grid points with OLR below threshold, summed over 5-day periods.
  - Onset is defined as when the latitude of maximum occurrence of low OLR shifts north of 10°N and remains there for at least 3 out of the next 4 pentads, with additional criteria to avoid spurious signals.

#### 3. Dynamical Onset Indicator

- **Purpose**: Based on atmospheric energy and circulation changes.
- **Method**:  
  - Calculate moist static energy (MSE) at 925 hPa for the Sahel (10–15°N) and the Gulf of Guinea coast (5–10°N).
  - Onset occurs when the MSE in the Sahel exceeds that of the coast for at least 20 days (using 5-day averages).
  - Add a circulation constraint: the West African Monsoon Indicator (WAMI), defined as the standardized 925 hPa wind minus the standardized 200 hPa wind, must exceed 0.5.

#### 4. Local Onset Indicator (Isochrone Method)

- **Purpose**: Provides spatially detailed onset dates, useful for applications.
- **Method**:  
  - For each grid point, determine the day when cumulative rainfall reaches a specified fraction (e.g., 20%) of the average seasonal total, using a defined season window (e.g., May–October).
  - This method allows comparison between models and observations by normalizing for total rainfall, making it less sensitive to model biases.

### Data and Application

- The indicators are applied to both observations (e.g., GPCP, TRMM, NOAA OLR) and model outputs (e.g., GloSea4, ENSEMBLES).
- The methodology is designed to be robust to model biases and to provide both regional and local information on monsoon onset timing.

### Summary Table: Onset Indicators

| Indicator Type         | Variable Used       | Main Criterion for Onset              | Notes                                      |
|-----------------------|---------------------|---------------------------------------|--------------------------------------------|
| Rainfall-Based        | Rainfall            | Northward shift in rainfall maxima    | Standardized, smoothed, zero-crossing      |
| OLR-Based             | OLR (convection)    | Northward shift in minimum OLR        | Threshold-based, spatial occurrence        |
| Dynamical             | MSE, Wind           | MSE gradient + circulation threshold  | Energy and wind-based, multi-day window    |
| Local (Isochrone)     | Rainfall            | Fractional cumulative rainfall reached| Spatially detailed, normalized totals      |

These methods provide a multi-faceted, objective approach to defining and forecasting the onset of the West African monsoon, suitable for both scientific analysis and practical applications.

New code 07/03/2026:

```python
import requests
import pandas as pd
import math
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')

print("✓ All libraries imported successfully")

def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Fetch daily climate data from Open-Meteo API"""
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    response = requests.get(url, params=params)
    if response.status_code == 200:
        data = response.json()
        dates = data['daily']['time']
        print(f"Received {len(dates)} days from {start_date} to {end_date}")
        df = pd.DataFrame({
            "date": pd.to_datetime(dates),
            "tmax": data["daily"]["temperature_2m_max"],
            "tmin": data["daily"]["temperature_2m_min"],
            "precip": data["daily"]["precipitation_sum"],
        })
        return df
    else:
        raise Exception(f"API error {response.status_code}: {response.text}")

def monthly_chunks(year):
    """Generate start/end date pairs for each month in a year"""
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

def fetch_full_year_et(lat, lon, year, model="MRI_AGCM3_2_S"):
    """Fetch and combine climate data for entire year"""
    all_dfs = []
    for start, end in monthly_chunks(year):
        print(f"  Fetching {start} to {end}...")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        all_dfs.append(df_month)
    full_df = pd.concat(all_dfs).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date")

print("✓ Climate data fetching functions defined")


def deg2rad(deg):
    return deg * math.pi / 180.0

def day_of_year(date):
    return date.timetuple().tm_yday

def sol_dec(J):
    """Solar declination"""
    return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)

def inv_rel_dist_earth_sun(J):
    """Inverse relative distance Earth-Sun"""
    return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)

def sunset_hour_angle(lat, sol_decl):
    """Sunset hour angle"""
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)

def et_rad(lat, sol_decl, sha, ird):
    """Extraterrestrial radiation"""
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra

def hargreaves(tmin, tmax, Ra):
    """Hargreaves ET0 calculation (mm/day)"""
    if tmax is None or tmin is None or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Calculate daily ET0 for a period"""
    df = get_climate_data(lat, lon, start_date, end_date, model)
    lat_rad = deg2rad(lat)
    et_values = []
    
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    
    df["ET0_mm_day"] = et_values
    return df

print("✓ ET0 calculation functions defined")

def detect_regime(df):
    """
    Detect rainfall regime per year: unimodal, bimodal, year_crossing, or erratic.
    Returns Series with regime for each date.
    """
    # Group by year and month, calculate monthly precipitation
    df['year'] = df['date'].dt.year
    df['month'] = df['date'].dt.month
    monthly = df.groupby(['year', 'month'])['precip'].sum().reset_index()
    
    # Calculate annual total per year
    annual_totals = monthly.groupby('year')['precip'].sum()
    monthly['annual_total'] = monthly['year'].map(annual_totals)
    
    # Identify peak months (>1.2x neighbors AND >20% of annual total)
    monthly['is_peak'] = (
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(1).fillna(0)) &
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(-1).fillna(0)) &
        (monthly['precip'] > 0.2 * monthly['annual_total'])
    )
    
    # Count peaks per year and get peak months
    yearly_peaks = monthly.groupby('year')['is_peak'].sum()
    peak_months = monthly[monthly['is_peak']].groupby('year')['month'].apply(list)
    
    # Classify regime per year
    regime_dict = {}
    for year in df['year'].unique():
        if year not in yearly_peaks.index:
            regime_dict[year] = 'unimodal'  # default
            continue
        
        n_peaks = yearly_peaks[year]
        
        if n_peaks == 2:
            regime_dict[year] = 'bimodal'  # Two distinct peaks
        elif n_peaks == 1:
            # Single peak - check if year-crossing (peak in Oct-Dec)
            peak_month = peak_months[year][0] if year in peak_months.index else 6
            if peak_month > 6:  # Peak in latter half of year
                regime_dict[year] = 'year_crossing'
            else:
                regime_dict[year] = 'unimodal'
        else:
            # No clear peaks or >2 peaks (erratic)
            regime_dict[year] = 'erratic'
    
    # Map regime back to each date
    regime_series = df['year'].map(regime_dict)
    return regime_series

def get_cessation_threshold(regime):
    """Return number of consecutive dry days for cessation based on regime"""
    thresholds = {
        'bimodal': 15,          # Sahel/East Africa: short dry seasons between peaks
        'unimodal': 20,         # Equatorial/Southern: longer dry season
        'year_crossing': 25,    # Malawi-type: longer confirmation (handles Jan dip)
        'erratic': 15           # Horn/Sahel: lower threshold
    }
    return thresholds.get(regime, 20)

print("✓ Regime detection functions defined")

def has_wet_confirmation(precip_data, et0_data, start_idx, min_wet_days=5):
    """
    Check if there are at least min_wet_days of rainy days (precip >= 0.5*ET0)
    starting from start_idx. Allows up to 2 dry days within the window (prevents false starts).
    """
    threshold = 0.5 * et0_data[start_idx:start_idx + 20]  # Look ahead 20 days
    precip_window = precip_data[start_idx:start_idx + 20]
    
    if len(precip_window) < min_wet_days:
        return False
    
    sequence_wet_days = 0
    for i, (p, t) in enumerate(zip(precip_window, threshold)):
        if p >= t:
            sequence_wet_days += 1
            if sequence_wet_days >= min_wet_days:
                return True
        else:
            # Allow up to 2 dry days within the sequence
            dry_count = 1
            for j in range(i + 1, min(i + 3, len(precip_window))):
                if precip_window[j] < threshold[j]:
                    dry_count += 1
                else:
                    break
            if dry_count <= 2:
                # Dry spell is short, keep checking
                continue
            else:
                sequence_wet_days = 0
    
    return False

def detect_onset_cessation(df, gap_days=None, min_rainy_period_days=5):
    """
    Enhanced onset/cessation detection with:
    - Automatic regime detection (unimodal/bimodal/year_crossing/erratic)
    - Regime-specific dry spell thresholds (15/20/25 days)
    - 5-day wet confirmation for onset (prevents false starts)
    
    Parameters:
    -----------
    df : DataFrame with columns: date, precip, ET0_mm_day
    gap_days : int, optional - override regime-based threshold
    min_rainy_period_days : int - minimum season length (days)
    
    Returns:
    --------
    List of dicts: {onset, cessation, length_days, regime}
    """
    precip = df["precip"].to_numpy()
    et0 = df["ET0_mm_day"].to_numpy()
    dates = df["date"].to_numpy()
    
    # Detect regime for entire series
    regime_series = detect_regime(df)
    regime_array = regime_series.to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            # --- ANTI-FALSE-START: Require 5-day wet confirmation ---
            if not has_wet_confirmation(precip, et0, i, min_wet_days=5):
                i += 1
                continue
            
            onset_date = dates[i]
            onset_regime = regime_array[i]
            
            # Get regime-specific dry spell threshold
            if gap_days is None:
                regime_threshold = get_cessation_threshold(onset_regime)
            else:
                regime_threshold = gap_days
            
            dry_counter = 0
            j = i + 1
            cessation_date = None

            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    # For year-crossing regimes, add April anchor
                    if onset_regime == 'year_crossing':
                        current_month = pd.to_datetime(dates[j]).month
                        if dry_counter >= regime_threshold and current_month >= 4:
                            cessation_date = dates[j - regime_threshold]
                            break
                    else:
                        if dry_counter >= regime_threshold:
                            cessation_date = dates[j - regime_threshold]
                            break
                else:
                    dry_counter = 0
                j += 1

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_period_days:
                results.append({
                    "onset": onset_date,
                    "cessation": cessation_date,
                    "length_days": rainy_duration,
                    "regime": onset_regime
                })

            if cessation_date:
                try:
                    idx_after_cess = next(idx for idx, v in enumerate(dates) if v == cessation_date)
                    i = idx_after_cess + 1
                except StopIteration:
                    i = j
            else:
                break
        else:
            i += 1
    return results

print("✓ Onset/cessation detection functions defined")

# Test cases for pan-African regime coverage
test_cases = [
    {"coords": (-1.2921, 36.8219), "name": "Nairobi (unimodal)", "year": 1985},
    {"coords": (-1.9536, 29.8739), "name": "Kigali (bimodal MAM+SOND)", "year": 1985},
    {"coords": (-13.9626, 34.3015), "name": "Malawi (year-crossing Nov-Apr)", "year": 1985},
    {"coords": (14.6667, -14.5), "name": "Dakar (erratic Jul-Sep)", "year": 1985},
]

results_summary = {}

for test in test_cases:
    print(f"\n{'='*75}")
    print(f"Processing: {test['name']}")
    print(f"{'='*75}")
    
    latitude, longitude = test["coords"]
    year = test["year"]
    model = "MRI_AGCM3_2_S"

    try:
        df_et = fetch_full_year_et(latitude, longitude, year, model)
        print(f"✓ Retrieved {len(df_et)} days from {year}")

        onset_cessation_pairs = detect_onset_cessation(df_et, min_rainy_period_days=5)
        results_summary[test['name']] = onset_cessation_pairs
        
        if not onset_cessation_pairs:
            print("  ⚠ No onset detected.")
        else:
            for idx, pair in enumerate(onset_cessation_pairs, 1):
                onset_str = pd.to_datetime(pair["onset"]).strftime('%Y-%m-%d')
                cessation_str = pd.to_datetime(pair["cessation"]).strftime('%Y-%m-%d') if pair["cessation"] else "No cessation"
                length = pair["length_days"]
                regime = pair.get("regime", "unknown")
                print(f"  Season {idx}: Onset={onset_str} | Cessation={cessation_str} | Length={length}d | Regime={regime}")
    except Exception as e:
        print(f"  ✗ Error: {str(e)}")

print(f"\n{'='*75}")
print("Test execution completed!")
print(f"{'='*75}")

----------------------
print(f"\n{'='*75}")
print("Generating detailed visualization for Nairobi 1985...")
print(f"{'='*75}\n")

latitude = -1.2921
longitude = 36.8219
year = 1985

df_et = fetch_full_year_et(latitude, longitude, year, model)
regime_series = detect_regime(df_et)
print(f"✓ Detected regime: {regime_series.iloc[0]}")

onset_cessation_pairs = detect_onset_cessation(df_et, min_rainy_period_days=5)

# Visualization
plt.figure(figsize=(15, 6))
plt.plot(df_et["date"], df_et["precip"], label="Precipitation (mm)", color="blue", linewidth=1.5)
plt.plot(df_et["date"], df_et["ET0_mm_day"]*0.5, label="0.5 * ET0 (threshold)", color="orange", linewidth=1.5)

colors = ['green', 'red', 'purple', 'brown']
for seq, season in enumerate(onset_cessation_pairs):
    onset = pd.to_datetime(season["onset"])
    cess = pd.to_datetime(season["cessation"]) if season["cessation"] else df_et["date"].iloc[-1]
    regime = season.get("regime", "unknown")
    plt.axvspan(onset, cess, color=colors[seq % len(colors)], alpha=0.2, label=f"Season {seq+1} ({regime})")

plt.legend(loc='upper right', fontsize=10)
plt.xlabel('Date', fontsize=11)
plt.ylabel('Precipitation (mm/day)', fontsize=11)
plt.title(f"Nairobi {year}: Precipitation, 0.5 ET0 Threshold, and Growing Seasons\n(Regime-Aware Detection with 5-Day Anti-False-Start Filter)", fontsize=12)
plt.grid(True, alpha=0.3)
plt.tight_layout()

# Save the plot
plt.savefig("growing_seasons_Nairobi_enhanced.jpg", format='jpeg', dpi=300, bbox_inches='tight')
print("✓ Saved: growing_seasons_Nairobi_enhanced.jpg")

plt.show()

print("\n✓ Analysis completed successfully!")
```

New code 10-03-2026 works well on onset, the only issue is with cessation

```python
import requests
import pandas as pd
import math
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')

print("✓ All libraries imported successfully")

def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Fetch daily climate data from Open-Meteo API"""
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    response = requests.get(url, params=params)
    if response.status_code == 200:
        data = response.json()
        dates = data['daily']['time']
        print(f"Received {len(dates)} days from {start_date} to {end_date}")
        df = pd.DataFrame({
            "date": pd.to_datetime(dates),
            "tmax": data["daily"]["temperature_2m_max"],
            "tmin": data["daily"]["temperature_2m_min"],
            "precip": data["daily"]["precipitation_sum"],
        })
        return df
    else:
        raise Exception(f"API error {response.status_code}: {response.text}")

def monthly_chunks(year):
    """Generate start/end date pairs for each month in a year"""
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

def fetch_full_year_et(lat, lon, year, model="MRI_AGCM3_2_S"):
    """Fetch and combine climate data for entire year"""
    all_dfs = []
    for start, end in monthly_chunks(year):
        print(f"  Fetching {start} to {end}...")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        all_dfs.append(df_month)
    full_df = pd.concat(all_dfs).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date")

print("✓ Climate data fetching functions defined")


def deg2rad(deg):
    return deg * math.pi / 180.0

def day_of_year(date):
    return date.timetuple().tm_yday

def sol_dec(J):
    """Solar declination"""
    return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)

def inv_rel_dist_earth_sun(J):
    """Inverse relative distance Earth-Sun"""
    return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)

def sunset_hour_angle(lat, sol_decl):
    """Sunset hour angle"""
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)

def et_rad(lat, sol_decl, sha, ird):
    """Extraterrestrial radiation"""
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra

def hargreaves(tmin, tmax, Ra):
    """Hargreaves ET0 calculation (mm/day)"""
    if tmax is None or tmin is None or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Calculate daily ET0 for a period"""
    df = get_climate_data(lat, lon, start_date, end_date, model)
    lat_rad = deg2rad(lat)
    et_values = []
    
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    
    df["ET0_mm_day"] = et_values
    return df

print("✓ ET0 calculation functions defined")


def detect_regime(df):
    """
    Detect rainfall regime per year: unimodal, bimodal, year_crossing, or erratic.
    Returns Series with regime for each date.
    """
    # Group by year and month, calculate monthly precipitation
    df['year'] = df['date'].dt.year
    df['month'] = df['date'].dt.month
    monthly = df.groupby(['year', 'month'])['precip'].sum().reset_index()
    
    # Calculate annual total per year
    annual_totals = monthly.groupby('year')['precip'].sum()
    monthly['annual_total'] = monthly['year'].map(annual_totals)
    
    # Identify peak months (>1.2x neighbors AND >20% of annual total)
    monthly['is_peak'] = (
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(1).fillna(0)) &
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(-1).fillna(0)) &
        (monthly['precip'] > 0.2 * monthly['annual_total'])
    )
    
    # Count peaks per year and get peak months
    yearly_peaks = monthly.groupby('year')['is_peak'].sum()
    peak_months = monthly[monthly['is_peak']].groupby('year')['month'].apply(list)
    
    # Classify regime per year
    regime_dict = {}
    for year in df['year'].unique():
        if year not in yearly_peaks.index:
            regime_dict[year] = 'unimodal'  # default
            continue
        
        n_peaks = yearly_peaks[year]
        
        if n_peaks == 2:
            regime_dict[year] = 'bimodal'  # Two distinct peaks
        elif n_peaks == 1:
            # Single peak - check if year-crossing (peak in Oct-Dec)
            peak_month = peak_months[year][0] if year in peak_months.index else 6
            if peak_month > 6:  # Peak in latter half of year
                regime_dict[year] = 'year_crossing'
            else:
                regime_dict[year] = 'unimodal'
        else:
            # No clear peaks or >2 peaks (erratic)
            regime_dict[year] = 'erratic'
    
    # Map regime back to each date
    regime_series = df['year'].map(regime_dict)
    return regime_series

def get_cessation_threshold(regime):
    """Return number of consecutive dry days for cessation based on regime"""
    thresholds = {
        'bimodal': 15,          # Sahel/East Africa: short dry seasons between peaks
        'unimodal': 20,         # Equatorial/Southern: longer dry season
        'year_crossing': 25,    # Malawi-type: longer confirmation (handles Jan dip)
        'erratic': 15           # Horn/Sahel: lower threshold
    }
    return thresholds.get(regime, 20)

print("✓ Regime detection functions defined")


def has_wet_confirmation(precip_data, et0_data, start_idx, min_wet_days=5):
    """
    Check if there are at least min_wet_days of rainy days (precip >= 0.5*ET0)
    starting from start_idx. Allows up to 2 dry days within the window (prevents false starts).
    """
    threshold = 0.5 * et0_data[start_idx:start_idx + 20]  # Look ahead 20 days
    precip_window = precip_data[start_idx:start_idx + 20]
    
    if len(precip_window) < min_wet_days:
        return False
    
    sequence_wet_days = 0
    for i, (p, t) in enumerate(zip(precip_window, threshold)):
        if p >= t:
            sequence_wet_days += 1
            if sequence_wet_days >= min_wet_days:
                return True
        else:
            # Allow up to 2 dry days within the sequence
            dry_count = 1
            for j in range(i + 1, min(i + 3, len(precip_window))):
                if precip_window[j] < threshold[j]:
                    dry_count += 1
                else:
                    break
            if dry_count <= 2:
                # Dry spell is short, keep checking
                continue
            else:
                sequence_wet_days = 0
    
    return False

def detect_onset_cessation(df, gap_days=None, min_rainy_period_days=5):
    """
    Enhanced onset/cessation detection with:
    - Automatic regime detection (unimodal/bimodal/year_crossing/erratic)
    - Regime-specific dry spell thresholds (15/20/25 days)
    - 5-day wet confirmation for onset (prevents false starts)
    
    Parameters:
    -----------
    df : DataFrame with columns: date, precip, ET0_mm_day
    gap_days : int, optional - override regime-based threshold
    min_rainy_period_days : int - minimum season length (days)
    
    Returns:
    --------
    List of dicts: {onset, cessation, length_days, regime}
    """
    precip = df["precip"].to_numpy()
    et0 = df["ET0_mm_day"].to_numpy()
    dates = df["date"].to_numpy()
    
    # Detect regime for entire series
    regime_series = detect_regime(df)
    regime_array = regime_series.to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            # --- ANTI-FALSE-START: Require 5-day wet confirmation ---
            if not has_wet_confirmation(precip, et0, i, min_wet_days=5):
                i += 1
                continue
            
            onset_date = dates[i]
            onset_regime = regime_array[i]
            
            # Get regime-specific dry spell threshold
            if gap_days is None:
                regime_threshold = get_cessation_threshold(onset_regime)
            else:
                regime_threshold = gap_days
            
            dry_counter = 0
            j = i + 1
            cessation_date = None

            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    # For year-crossing regimes, add April anchor
                    if onset_regime == 'year_crossing':
                        current_month = pd.to_datetime(dates[j]).month
                        if dry_counter >= regime_threshold and current_month >= 4:
                            cessation_date = dates[j - regime_threshold]
                            break
                    else:
                        if dry_counter >= regime_threshold:
                            cessation_date = dates[j - regime_threshold]
                            break
                else:
                    dry_counter = 0
                j += 1

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_period_days:
                results.append({
                    "onset": onset_date,
                    "cessation": cessation_date,
                    "length_days": rainy_duration,
                    "regime": onset_regime
                })

            if cessation_date:
                try:
                    idx_after_cess = next(idx for idx, v in enumerate(dates) if v == cessation_date)
                    i = idx_after_cess + 1
                except StopIteration:
                    i = j
            else:
                break
        else:
            i += 1
    return results

print("✓ Onset/cessation detection functions defined")

# Test cases for pan-African regime coverage
test_cases = [
    {"coords": (-1.2921, 36.8219), "name": "Nairobi (unimodal)", "year": 2000},
    {"coords": (-1.9536, 29.8739), "name": "Kigali (bimodal MAM+SOND)", "year": 2000},
    {"coords": (-16.4667, 34.86422), "name": "Ngabu-Malawi (year-crossing Nov-Apr)", "year": 2000},
    {"coords": (14.6667, -14.5), "name": "Dakar (erratic Jul-Sep)", "year": 2000},
]

results_summary = {}

for test in test_cases:
    print(f"\n{'='*75}")
    print(f"Processing: {test['name']}")
    print(f"{'='*75}")
    
    latitude, longitude = test["coords"]
    year = test["year"]
    model = "MRI_AGCM3_2_S"

    try:
        df_et = fetch_full_year_et(latitude, longitude, year, model)
        print(f"✓ Retrieved {len(df_et)} days from {year}")

        onset_cessation_pairs = detect_onset_cessation(df_et, min_rainy_period_days=5)
        results_summary[test['name']] = onset_cessation_pairs
        
        if not onset_cessation_pairs:
            print("  ⚠ No onset detected.")
        else:
            for idx, pair in enumerate(onset_cessation_pairs, 1):
                onset_str = pd.to_datetime(pair["onset"]).strftime('%Y-%m-%d')
                cessation_str = pd.to_datetime(pair["cessation"]).strftime('%Y-%m-%d') if pair["cessation"] else "No cessation"
                length = pair["length_days"]
                regime = pair.get("regime", "unknown")
                print(f"  Season {idx}: Onset={onset_str} | Cessation={cessation_str} | Length={length}d | Regime={regime}")
    except Exception as e:
        print(f"  ✗ Error: {str(e)}")

print(f"\n{'='*75}")
print("Test execution completed!")
print(f"{'='*75}")

print(f"\n{'='*75}")
print("Generating detailed visualization for Kigali 2000...")
print(f"{'='*75}\n")

latitude = 14.6667
longitude = -14.5
year = 2000

df_et = fetch_full_year_et(latitude, longitude, year, model)
regime_series = detect_regime(df_et)
print(f"✓ Detected regime: {regime_series.iloc[0]}")

onset_cessation_pairs = detect_onset_cessation(df_et, min_rainy_period_days=5)

# Visualization
plt.figure(figsize=(15, 6))
plt.plot(df_et["date"], df_et["precip"], label="Precipitation (mm)", color="blue", linewidth=1.5)
plt.plot(df_et["date"], df_et["ET0_mm_day"]*0.5, label="0.5 * ET0 (threshold)", color="orange", linewidth=1.5)

colors = ['green', 'red', 'purple', 'brown']
for seq, season in enumerate(onset_cessation_pairs):
    onset = pd.to_datetime(season["onset"])
    cess = pd.to_datetime(season["cessation"]) if season["cessation"] else df_et["date"].iloc[-1]
    regime = season.get("regime", "unknown")
    plt.axvspan(onset, cess, color=colors[seq % len(colors)], alpha=0.2, label=f"Season {seq+1} ({regime})")

plt.legend(loc='upper right', fontsize=10)
plt.xlabel('Date', fontsize=11)
plt.ylabel('Precipitation (mm/day)', fontsize=11)
plt.title(f"Kigali {year}: Precipitation, 0.5 ET0 Threshold, and Growing Seasons\n(Regime-Aware Detection with 5-Day Anti-False-Start Filter)", fontsize=12)
plt.grid(True, alpha=0.3)
plt.tight_layout()

# Save the plot
plt.savefig("growing_seasons_Kigali_enhanced.jpg", format='jpeg', dpi=300, bbox_inches='tight')
print("✓ Saved: growing_seasons_Kigali_enhanced.jpg")

plt.show()

print("\n✓ Analysis completed successfully!")

```

## New code 13/03/2026

#old version
```python
import requests
import pandas as pd
import math
from datetime import datetime, timedelta
import matplotlib.pyplot as plt

# ------------ Climate data fetching -------------------------------
def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    response = requests.get(url, params=params)
    if response.status_code == 200:
        data = response.json()
        dates = data['daily']['time']
        print(f"Received {len(dates)} days from {start_date} to {end_date}")
        df = pd.DataFrame({
            "date": pd.to_datetime(dates),
            "tmax": data["daily"]["temperature_2m_max"],
            "tmin": data["daily"]["temperature_2m_min"],
            "precip": data["daily"]["precipitation_sum"],
        })
        return df
    else:
        raise Exception(f"API error {response.status_code}: {response.text}")

# ------------ Helper functions for ET0 calculation ----------------
def deg2rad(deg): return deg * math.pi / 180.0
def day_of_year(date): return date.timetuple().tm_yday
def sol_dec(J): return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)
def inv_rel_dist_earth_sun(J): return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)
def sunset_hour_angle(lat, sol_decl):
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)
def et_rad(lat, sol_decl, sha, ird):
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra
def hargreaves(tmin, tmax, Ra):
    if tmax is None or tmin is None or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

# ------------ Calculate ET0 for a period ---------------------------
def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    df = get_climate_data(lat, lon, start_date, end_date, model)
    lat_rad = deg2rad(lat)
    et_values = []
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    df["ET0_mm_day"] = et_values
    return df

# ------------ Monthly chunks for year -------------------------------
def monthly_chunks(year):
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

# ------------ Fetch and calculate ET0 for full year -----------------
def fetch_full_year_et(lat, lon, year, model="MRI_AGCM3_2_S"):
    all_dfs = []
    for start, end in monthly_chunks(year):
        print(f"Fetching data for {start} to {end} with model {model}")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        all_dfs.append(df_month)
    full_df = pd.concat(all_dfs).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date")

# ------------ Detect onset and cessation dates ----------------------
def detect_onset_cessation(df, gap_days=30, min_rainy_period_days=30):
    precip = df["precip"].to_numpy()
    et0 = df["ET0_mm_day"].to_numpy()
    dates = df["date"].to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            onset_date = dates[i]
            dry_counter = 0
            j = i + 1
            cessation_date = None

            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    if dry_counter >= gap_days:
                        cessation_date = dates[j - gap_days]
                        break
                else:
                    dry_counter = 0
                j += 1

            if cessation_date is None:
                cessation_date = None

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_period_days:
                results.append({"onset": onset_date, "cessation": cessation_date, "length_days": rainy_duration})

            if cessation_date:
                try:
                    idx_after_cess = next(idx for idx, v in enumerate(dates) if v == cessation_date)
                    i = idx_after_cess + 1
                except StopIteration:
                    i = j
            else:
                break
        else:
            i += 1
    return results

# ------------ Main execution -----------------------------------------
if __name__ == "__main__":
    latitude = -1.2921    # Nairobi latitude
    longitude = 36.8219   # Nairobi longitude
    year = 2015            # Example year (you can change)
    model = "MRI_AGCM3_2_S"

    df_et = fetch_full_year_et(latitude, longitude, year, model)

    print(df_et.head())
    print(f"Total days retrieved: {len(df_et)}")

    onset_cessation_pairs = detect_onset_cessation(df_et, gap_days=30, min_rainy_period_days=30)
    if not onset_cessation_pairs:
        print("No onset detected.")
    else:
        for idx, pair in enumerate(onset_cessation_pairs, 1):
            onset_str = pd.to_datetime(pair["onset"]).strftime('%Y-%m-%d')
            cessation_str = pd.to_datetime(pair["cessation"]).strftime('%Y-%m-%d') if pair["cessation"] else "No cessation detected"
            length = pair["length_days"]
            print(f"Rainy period {idx}: Onset = {onset_str} ; Cessation = {cessation_str} ; Growing season length = {length} days")
            
#------------------visualisation----------------------            

plt.figure(figsize=(12,4))
plt.plot(df_et["date"], df_et["precip"], label="Precipitation (mm)", color="blue")
plt.plot(df_et["date"], df_et["ET0_mm_day"]*0.5, label="0.5 * ET0", color="orange")

for season in onset_cessation_pairs:
    onset = pd.to_datetime(season["onset"])
    cess = pd.to_datetime(season["cessation"]) if season["cessation"] else df_et["date"].iloc[-1]
    plt.axvspan(onset, cess, color="green", alpha=0.3)

plt.legend()
plt.title("Precipitation, 0.5 ET0 and Growing Seasons-Nairobi 2015")

# Save the plot as a PNG file
plt.savefig("growing_seasons_Nairobi.jpg", format='jpeg', dpi=300, bbox_inches='tight')

plt.show()
```

#New version
```python
import requests
import pandas as pd
import math
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')

print("✓ All libraries imported successfully")

def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Fetch daily climate data from Open-Meteo API"""
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    response = requests.get(url, params=params)
    if response.status_code == 200:
        data = response.json()
        dates = data['daily']['time']
        print(f"Received {len(dates)} days from {start_date} to {end_date}")
        df = pd.DataFrame({
            "date": pd.to_datetime(dates),
            "tmax": data["daily"]["temperature_2m_max"],
            "tmin": data["daily"]["temperature_2m_min"],
            "precip": data["daily"]["precipitation_sum"],
        })
        return df
    else:
        raise Exception(f"API error {response.status_code}: {response.text}")

def monthly_chunks(year):
    """Generate start/end date pairs for each month in a year"""
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

def fetch_full_year_et(lat, lon, year, model="MRI_AGCM3_2_S"):
    """Fetch and combine climate data for entire year"""
    all_dfs = []
    for start, end in monthly_chunks(year):
        print(f"  Fetching {start} to {end}...")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        all_dfs.append(df_month)
    full_df = pd.concat(all_dfs).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date")

print("✓ Climate data fetching functions defined")


def deg2rad(deg):
    return deg * math.pi / 180.0

def day_of_year(date):
    return date.timetuple().tm_yday

def sol_dec(J):
    """Solar declination"""
    return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)

def inv_rel_dist_earth_sun(J):
    """Inverse relative distance Earth-Sun"""
    return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)

def sunset_hour_angle(lat, sol_decl):
    """Sunset hour angle"""
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)

def et_rad(lat, sol_decl, sha, ird):
    """Extraterrestrial radiation"""
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra

def hargreaves(tmin, tmax, Ra):
    """Hargreaves ET0 calculation (mm/day)"""
    if tmax is None or tmin is None or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Calculate daily ET0 for a period"""
    df = get_climate_data(lat, lon, start_date, end_date, model)
    lat_rad = deg2rad(lat)
    et_values = []
    
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    
    df["ET0_mm_day"] = et_values
    return df

print("✓ ET0 calculation functions defined")


def detect_regime(df):
    """
    Detect rainfall regime per year: unimodal, bimodal, year_crossing, or erratic.
    Returns Series with regime for each date.
    """
    # Group by year and month, calculate monthly precipitation
    df['year'] = df['date'].dt.year
    df['month'] = df['date'].dt.month
    monthly = df.groupby(['year', 'month'])['precip'].sum().reset_index()
    
    # Calculate annual total per year
    annual_totals = monthly.groupby('year')['precip'].sum()
    monthly['annual_total'] = monthly['year'].map(annual_totals)
    
    # Identify peak months (>1.2x neighbors AND >20% of annual total)
    monthly['is_peak'] = (
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(1).fillna(0)) &
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(-1).fillna(0)) &
        (monthly['precip'] > 0.2 * monthly['annual_total'])
    )
    
    # Count peaks per year and get peak months
    yearly_peaks = monthly.groupby('year')['is_peak'].sum()
    peak_months = monthly[monthly['is_peak']].groupby('year')['month'].apply(list)
    
    # Classify regime per year
    regime_dict = {}
    for year in df['year'].unique():
        if year not in yearly_peaks.index:
            regime_dict[year] = 'unimodal'  # default
            continue
        
        n_peaks = yearly_peaks[year]
        
        if n_peaks == 2:
            regime_dict[year] = 'bimodal'  # Two distinct peaks
        elif n_peaks == 1:
            # Single peak - check if year-crossing (peak in Oct-Dec)
            peak_month = peak_months[year][0] if year in peak_months.index else 6
            if peak_month > 6:  # Peak in latter half of year
                regime_dict[year] = 'year_crossing'
            else:
                regime_dict[year] = 'unimodal'
        else:
            # No clear peaks or >2 peaks (erratic)
            regime_dict[year] = 'erratic'
    
    # Map regime back to each date
    regime_series = df['year'].map(regime_dict)
    return regime_series

def get_cessation_threshold(regime):
    """Return number of consecutive dry days for cessation based on regime"""
    thresholds = {
        'bimodal': 15,          # Sahel/East Africa: short dry seasons between peaks
        'unimodal': 20,         # Equatorial/Southern: longer dry season
        'year_crossing': 25,    # Malawi-type: longer confirmation (handles Jan dip)
        'erratic': 15           # Horn/Sahel: lower threshold
    }
    return thresholds.get(regime, 20)

print("✓ Regime detection functions defined")


def has_wet_confirmation(precip_data, et0_data, start_idx, min_wet_days=2):
    """
    Check if there are at least min_wet_days of rainy days (precip >= 0.5*ET0)
    starting from start_idx. Allows up to 2 dry days within the window (prevents false starts).
    """
    threshold = 0.5 * et0_data[start_idx:start_idx + 20]  # Look ahead 20 days
    precip_window = precip_data[start_idx:start_idx + 20]
    
    if len(precip_window) < min_wet_days:
        return False
    
    sequence_wet_days = 0
    for i, (p, t) in enumerate(zip(precip_window, threshold)):
        if p >= t:
            sequence_wet_days += 1
            if sequence_wet_days >= min_wet_days:
                return True
        else:
            # Allow up to 2 dry days within the sequence
            dry_count = 1
            for j in range(i + 1, min(i + 3, len(precip_window))):
                if precip_window[j] < threshold[j]:
                    dry_count += 1
                else:
                    break
            if dry_count <= 2:
                # Dry spell is short, keep checking
                continue
            else:
                sequence_wet_days = 0
    
    return False

def detect_onset_cessation(df, gap_days=25, min_rainy_period_days=10):
    """
    Enhanced onset/cessation detection with:
    - Automatic regime detection (unimodal/bimodal/year_crossing/erratic)
    - Regime-specific dry spell thresholds (15/20/25 days)
    - 5-day wet confirmation for onset (prevents false starts)
    
    Parameters:
    -----------
    df : DataFrame with columns: date, precip, ET0_mm_day
    gap_days : int, optional - override regime-based threshold
    min_rainy_period_days : int - minimum season length (days)
    
    Returns:
    --------
    List of dicts: {onset, cessation, length_days, regime}
    """
    precip = df["precip"].to_numpy()
    et0 = df["ET0_mm_day"].to_numpy()
    dates = df["date"].to_numpy()
    
    # Detect regime for entire series
    regime_series = detect_regime(df)
    regime_array = regime_series.to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            # --- ANTI-FALSE-START: Require 5-day wet confirmation ---
            if not has_wet_confirmation(precip, et0, i, min_wet_days=2):
                i += 1
                continue
            
            onset_date = dates[i]
            onset_regime = regime_array[i]
            
            # Get regime-specific dry spell threshold
            if gap_days is None:
                regime_threshold = get_cessation_threshold(onset_regime)
            else:
                regime_threshold = gap_days
            
            dry_counter = 0
            j = i + 1
            cessation_date = None

            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    # For year-crossing regimes, add April anchor
                    if onset_regime == 'year_crossing':
                        current_month = pd.to_datetime(dates[j]).month
                        if dry_counter >= regime_threshold and current_month >= 4:
                            cessation_date = dates[j - regime_threshold]
                            break
                    else:
                        if dry_counter >= regime_threshold:
                            cessation_date = dates[j - regime_threshold]
                            break
                else:
                    dry_counter = 0
                j += 1

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_period_days:
                results.append({
                    "onset": onset_date,
                    "cessation": cessation_date,
                    "length_days": rainy_duration,
                    "regime": onset_regime
                })

            if cessation_date:
                try:
                    idx_after_cess = next(idx for idx, v in enumerate(dates) if v == cessation_date)
                    i = idx_after_cess + 1
                except StopIteration:
                    i = j
            else:
                break
        else:
            i += 1
    return results

print("✓ Onset/cessation detection functions defined")

# Test cases for pan-African regime coverage
test_cases = [
    {"coords": (-1.2921, 36.8219), "name": "Nairobi (unimodal)", "year": 2015},
    #{"coords": (-1.9536, 29.8739), "name": "Kigali (bimodal MAM+SOND)", "year": 2000},
    #{"coords": (-16.4667, 34.86422), "name": "Ngabu-Malawi (year-crossing Nov-Apr)", "year": 2000},
    #{"coords": (14.6667, -14.5), "name": "Dakar (erratic Jul-Sep)", "year": 2000},
]

results_summary = {}

for test in test_cases:
    print(f"\n{'='*75}")
    print(f"Processing: {test['name']}")
    print(f"{'='*75}")
    
    latitude, longitude = test["coords"]
    year = test["year"]
    model = "MRI_AGCM3_2_S"

    try:
        df_et = fetch_full_year_et(latitude, longitude, year, model)
        print(f"✓ Retrieved {len(df_et)} days from {year}")

        onset_cessation_pairs = detect_onset_cessation(df_et, min_rainy_period_days=10)
        results_summary[test['name']] = onset_cessation_pairs
        
        if not onset_cessation_pairs:
            print("  ⚠ No onset detected.")
        else:
            for idx, pair in enumerate(onset_cessation_pairs, 1):
                onset_str = pd.to_datetime(pair["onset"]).strftime('%Y-%m-%d')
                cessation_str = pd.to_datetime(pair["cessation"]).strftime('%Y-%m-%d') if pair["cessation"] else "No cessation"
                length = pair["length_days"]
                regime = pair.get("regime", "unknown")
                print(f"  Season {idx}: Onset={onset_str} | Cessation={cessation_str} | Length={length}d | Regime={regime}")
    except Exception as e:
        print(f"  ✗ Error: {str(e)}")

print(f"\n{'='*75}")
print("Test execution completed!")
print(f"{'='*75}")

print(f"\n{'='*75}")
print("Generating detailed visualization for Nairobi 2015...")
print(f"{'='*75}\n")

latitude = -1.2921
longitude = 36.8219
year = 2015

df_et = fetch_full_year_et(latitude, longitude, year, model)
regime_series = detect_regime(df_et)
print(f"✓ Detected regime: {regime_series.iloc[0]}")

onset_cessation_pairs = detect_onset_cessation(df_et, min_rainy_period_days=10)

# Visualization
plt.figure(figsize=(15, 6))
plt.plot(df_et["date"], df_et["precip"], label="Precipitation (mm)", color="blue", linewidth=1.5)
plt.plot(df_et["date"], df_et["ET0_mm_day"]*0.5, label="0.5 * ET0 (threshold)", color="orange", linewidth=1.5)

colors = ['green', 'red', 'purple', 'brown']
for seq, season in enumerate(onset_cessation_pairs):
    onset = pd.to_datetime(season["onset"])
    cess = pd.to_datetime(season["cessation"]) if season["cessation"] else df_et["date"].iloc[-1]
    regime = season.get("regime", "unknown")
    plt.axvspan(onset, cess, color=colors[seq % len(colors)], alpha=0.2, label=f"Season {seq+1} ({regime})")

plt.legend(loc='upper right', fontsize=10)
plt.xlabel('Date', fontsize=11)
plt.ylabel('Precipitation (mm/day)', fontsize=11)
plt.title(f"Nairobi {year}: Precipitation, 0.5 ET0 Threshold, and Growing Seasons\n(Regime-Aware Detection with 5-Day Anti-False-Start Filter)", fontsize=12)
plt.grid(True, alpha=0.3)
plt.tight_layout()

# Save the plot
plt.savefig("growing_seasons_Nairobi_enhanced.jpg", format='jpeg', dpi=300, bbox_inches='tight')
print("✓ Saved: growing_seasons_Nairobi_enhanced.jpg")

plt.show()

print("\n✓ Analysis completed successfully!")
```

## Good code 14/03/2026: This code works well and bring all the onset and cessation even on the location with crossing year regime like Ngabu-Malawi

```python
import requests
import pandas as pd
import math
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')

print("✓ All libraries imported successfully")

def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Fetch daily climate data from Open-Meteo API"""
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    try:
        response = requests.get(url, params=params, timeout=30)
        if response.status_code == 200:
            data = response.json()
            dates = data['daily']['time']
            print(f"Received {len(dates)} days from {start_date} to {end_date}")
            df = pd.DataFrame({
                "date": pd.to_datetime(dates),
                "tmax": data["daily"]["temperature_2m_max"],
                "tmin": data["daily"]["temperature_2m_min"],
                "precip": data["daily"]["precipitation_sum"],
            })
            return df
        else:
            print(f"API error {response.status_code}: {response.text}")
            return None
    except Exception as e:
        print(f"Request failed: {e}")
        return None

def monthly_chunks(year):
    """Generate start/end date pairs for each month in a year"""
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

def fetch_full_year_plus_cessation(lat, lon, year, model="MRI_AGCM3_2_S", extra_months=6):
    """Fetch year + extra months to capture year-crossing cessations"""
    all_dfs = []
    
    # Main year: Jan-Dec
    print(f"Fetching data for {year}...")
    for start, end in monthly_chunks(year):
        print(f"  {year}: {start} to {end}...")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    # Extra months into next year for late cessations
    next_year = year + 1
    print(f"Fetching extra months from {next_year}...")
    for m in range(1, extra_months + 1):
        start = datetime(next_year, m, 1)
        end = min(datetime(next_year, m + 1, 1) - timedelta(days=1), 
                  datetime(next_year, 6, 30))  # Cap at end-Mar
        start_str = start.strftime("%Y-%m-%d")
        end_str = end.strftime("%Y-%m-%d")
        print(f"  {next_year}: {start_str} to {end_str}...")
        df_month = calculate_et_for_period(lat, lon, start_str, end_str, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    if not all_dfs:
        raise Exception("No data fetched successfully")
    
    full_df = pd.concat(all_dfs, ignore_index=True).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date").reset_index(drop=True)

print("✓ Climate data fetching functions defined")

def deg2rad(deg):
    return deg * math.pi / 180.0

def day_of_year(date):
    return date.timetuple().tm_yday

def sol_dec(J):
    """Solar declination"""
    return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)

def inv_rel_dist_earth_sun(J):
    """Inverse relative distance Earth-Sun"""
    return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)

def sunset_hour_angle(lat, sol_decl):
    """Sunset hour angle"""
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)

def et_rad(lat, sol_decl, sha, ird):
    """Extraterrestrial radiation"""
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra

def hargreaves(tmin, tmax, Ra):
    """Hargreaves ET0 calculation (mm/day)"""
    if tmax is None or tmin is None or pd.isna(tmax) or pd.isna(tmin) or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Calculate daily ET0 for a period"""
    df = get_climate_data(lat, lon, start_date, end_date, model)
    if df is None:
        return None
        
    lat_rad = deg2rad(lat)
    et_values = []
    
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    
    df["ET0_mm_day"] = et_values
    return df

print("✓ ET0 calculation functions defined")

def detect_regime(df):
    """Detect rainfall regime per year: unimodal, bimodal, year_crossing, or erratic"""
    df['year'] = df['date'].dt.year
    df['month'] = df['date'].dt.month
    monthly = df.groupby(['year', 'month'])['precip'].sum().reset_index()
    
    annual_totals = monthly.groupby('year')['precip'].sum()
    monthly['annual_total'] = monthly['year'].map(annual_totals)
    
    monthly['is_peak'] = (
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(1).fillna(0)) &
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(-1).fillna(0)) &
        (monthly['precip'] > 0.2 * monthly['annual_total'])
    )
    
    yearly_peaks = monthly.groupby('year')['is_peak'].sum()
    peak_months = monthly[monthly['is_peak']].groupby('year')['month'].apply(list)
    
    regime_dict = {}
    for year in df['year'].unique():
        if year not in yearly_peaks.index:
            regime_dict[year] = 'unimodal'
            continue
        
        n_peaks = yearly_peaks[year]
        if n_peaks == 2:
            regime_dict[year] = 'bimodal'
        elif n_peaks == 1:
            peak_month = peak_months[year][0] if year in peak_months.index else 6
            if peak_month > 6:
                regime_dict[year] = 'year_crossing'
            else:
                regime_dict[year] = 'unimodal'
        else:
            regime_dict[year] = 'erratic'
    
    regime_series = df['year'].map(regime_dict)
    return regime_series

def get_cessation_threshold(regime):
    """Return number of consecutive dry days for cessation based on regime"""
    thresholds = {
        'bimodal': 15,
        'unimodal': 20,
        'year_crossing': 25,
        'erratic': 15
    }
    return thresholds.get(regime, 20)

def has_wet_confirmation(precip_data, et0_data, start_idx, min_wet_days=2):
    """Check wet confirmation with tolerance for short dry spells"""
    if start_idx + 20 > len(precip_data):
        return False
        
    threshold = 0.5 * et0_data[start_idx:start_idx + 20]
    precip_window = precip_data[start_idx:start_idx + 20]
    
    wet_streak = 0
    for i, (p, t) in enumerate(zip(precip_window, threshold)):
        if p >= t:
            wet_streak += 1
            if wet_streak >= min_wet_days:
                return True
        else:
            wet_streak = 0
            # Check if short dry spell (allow 1-2 dry days)
            if i + 3 <= len(precip_window):
                if sum(precip_window[i:i+3] >= threshold[i:i+3]) >= 1:
                    continue
            wet_streak = 0
            break
    
    return False

def detect_onset_cessation(df, gap_days=25, min_rainy_period_days=30):
    """Enhanced onset/cessation detection that captures year-crossing cessations"""
    precip = df["precip"].fillna(0).to_numpy()
    et0 = df["ET0_mm_day"].fillna(0).to_numpy()
    dates = df["date"].to_numpy()
    
    regime_series = detect_regime(df)
    regime_array = regime_series.fillna('unimodal').to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            # Anti-false-start check
            if not has_wet_confirmation(precip, et0, i):
                i += 1
                continue
            
            onset_date = dates[i]
            onset_regime = regime_array[i]
            
            regime_threshold = get_cessation_threshold(onset_regime) if gap_days is None else gap_days
            
            dry_counter = 0
            j = i + 1
            cessation_date = None

            # FIXED: Continue searching through entire dataset (including extra months)
            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    if dry_counter >= regime_threshold:
                        cessation_date = dates[j - regime_threshold]
                        break
                else:
                    dry_counter = 0
                j += 1

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_period_days:
                results.append({
                    "onset": onset_date,
                    "cessation": cessation_date,
                    "length_days": rainy_duration,
                    "regime": onset_regime
                })

            if cessation_date:
                try:
                    idx_after_cess = next(k for k, d in enumerate(dates) if d == cessation_date)
                    i = idx_after_cess + regime_threshold + 1
                except StopIteration:
                    break
            else:
                break
        else:
            i += 1
    
    return results

print("✓ Onset/cessation detection functions defined")

# Test cases
test_cases = [
    {"coords": (-16.4667, 34.86422), "name": "Nairobi (unimodal)", "year": 2015},
]

results_summary = {}

print("\n" + "="*80)
for test in test_cases:
    print(f"Processing: {test['name']} ({test['year']})")
    print("="*80)
    
    latitude, longitude = test["coords"]
    year = test["year"]
    model = "MRI_AGCM3_2_S"

    try:
        df_et = fetch_full_year_plus_cessation(latitude, longitude, year, model, extra_months=6)
        print(f"✓ Retrieved {len(df_et)} days ({year} + Jan-Jun {year+1})")

        regime_series = detect_regime(df_et)
        print(f"✓ Detected regime: {regime_series.iloc[0]}")

        onset_cessation_pairs = detect_onset_cessation(df_et, min_rainy_period_days=30)
        results_summary[test['name']] = onset_cessation_pairs
        
        if not onset_cessation_pairs:
            print("  ⚠ No rainy seasons detected.")
        else:
            for idx, pair in enumerate(onset_cessation_pairs, 1):
                onset_str = pd.to_datetime(pair["onset"]).strftime('%Y-%m-%d')
                cessation_str = pd.to_datetime(pair["cessation"]).strftime('%Y-%m-%d') if pair["cessation"] else f"No cessation (continues beyond {year+1}-06)"
                length = pair["length_days"]
                regime = pair.get("regime", "unknown")
                print(f"  Season {idx}: Onset={onset_str} | Cessation={cessation_str} | Length={length}d | Regime={regime}")
                
    except Exception as e:
        print(f"  ✗ Error: {str(e)}")

# Detailed visualization for Nairobi
print("\n" + "="*80)
print("Generating detailed visualization...")
print("="*80)

latitude = -16.4667
longitude = 34.86422
year = 2015
model = "MRI_AGCM3_2_S"

df_et = fetch_full_year_plus_cessation(latitude, longitude, year, model, extra_months=6)
regime_series = detect_regime(df_et)
print(f"✓ Detected regime: {regime_series.iloc[0]}")

onset_cessation_pairs = detect_onset_cessation(df_et, min_rainy_period_days=30)

# Visualization
plt.figure(figsize=(16, 8))
plt.plot(df_et["date"], df_et["precip"], label="Precipitation (mm)", color="blue", linewidth=1.5)
plt.plot(df_et["date"], df_et["ET0_mm_day"]*0.5, label="0.5 × ET0 (threshold)", color="orange", linewidth=1.5)

colors = ['green', 'red', 'purple', 'brown']
for seq, season in enumerate(onset_cessation_pairs):
    onset = pd.to_datetime(season["onset"])
    cess = pd.to_datetime(season["cessation"]) if season["cessation"] else df_et["date"].iloc[-1]
    regime = season.get("regime", "unknown")
    plt.axvspan(onset, cess, color=colors[seq % len(colors)], alpha=0.3, 
                label=f"Season {seq+1} ({regime})")

plt.axvline(pd.Timestamp(f"{year}-01-01"), color='gray', linestyle='--', alpha=0.5, label=f"{year} Start")
plt.axvline(pd.Timestamp(f"{year+1}-01-01"), color='gray', linestyle='--', alpha=0.5, label=f"{year+1} Start")

plt.legend(loc='upper right', fontsize=10)
plt.xlabel('Date', fontsize=12)
plt.ylabel('Precipitation (mm/day)', fontsize=12)
plt.title(f"Ngabu_Malawi {year}: Enhanced Rainfall Season Detection\n(Year-Crossing Cessation Capture + Regime-Aware Thresholds)", fontsize=14)
plt.grid(True, alpha=0.3)
plt.tight_layout()

plt.savefig("ngabu_malawi_growing_seasons_fixed.jpg", format='jpeg', dpi=300, bbox_inches='tight')
print("✓ Saved: ngabu_malawi_growing_seasons_fixed.jpg")
plt.show()

print("\n✓ Analysis completed successfully! All cessations now captured even across years!")

```

## Good code 17/03/2026: This code works well and bring all the onset and cessation even on the location with crossing year regime like Ngabu-Malawi, works over Kigali, and Dakar. The only challenge is with the Very dry region like Niamey-Niger and very wet region like Kisangani-congo

```python
import requests
import pandas as pd
import math
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')

print("✓ All libraries imported successfully")

def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Fetch daily climate data from Open-Meteo API"""
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    try:
        response = requests.get(url, params=params, timeout=30)
        if response.status_code == 200:
            data = response.json()
            dates = data['daily']['time']
            print(f"Received {len(dates)} days from {start_date} to {end_date}")
            df = pd.DataFrame({
                "date": pd.to_datetime(dates),
                "tmax": data["daily"]["temperature_2m_max"],
                "tmin": data["daily"]["temperature_2m_min"],
                "precip": data["daily"]["precipitation_sum"],
            })
            return df
        else:
            print(f"API error {response.status_code}: {response.text}")
            return None
    except Exception as e:
        print(f"Request failed: {e}")
        return None

def monthly_chunks(year):
    """Generate start/end date pairs for each month in a year"""
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

def fetch_full_year_plus_cessation(lat, lon, year, model="MRI_AGCM3_2_S", extra_months=6):
    """Fetch year + extra months to capture year-crossing cessations"""
    all_dfs = []
    
    # Main year: Jan-Dec
    print(f"Fetching data for {year}...")
    for start, end in monthly_chunks(year):
        print(f"  {year}: {start} to {end}...")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    # Extra months into next year for late cessations
    next_year = year + 1
    print(f"Fetching extra months from {next_year}...")
    for m in range(1, extra_months + 1):
        start = datetime(next_year, m, 1)
        end = min(datetime(next_year, m + 1, 1) - timedelta(days=1), 
                  datetime(next_year, 6, 30))  # Cap at end-Mar
        start_str = start.strftime("%Y-%m-%d")
        end_str = end.strftime("%Y-%m-%d")
        print(f"  {next_year}: {start_str} to {end_str}...")
        df_month = calculate_et_for_period(lat, lon, start_str, end_str, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    if not all_dfs:
        raise Exception("No data fetched successfully")
    
    full_df = pd.concat(all_dfs, ignore_index=True).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date").reset_index(drop=True)

print("✓ Climate data fetching functions defined")

def deg2rad(deg):
    return deg * math.pi / 180.0

def day_of_year(date):
    return date.timetuple().tm_yday

def sol_dec(J):
    """Solar declination"""
    return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)

def inv_rel_dist_earth_sun(J):
    """Inverse relative distance Earth-Sun"""
    return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)

def sunset_hour_angle(lat, sol_decl):
    """Sunset hour angle"""
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)

def et_rad(lat, sol_decl, sha, ird):
    """Extraterrestrial radiation"""
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra

def hargreaves(tmin, tmax, Ra):
    """Hargreaves ET0 calculation (mm/day)"""
    if tmax is None or tmin is None or pd.isna(tmax) or pd.isna(tmin) or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Calculate daily ET0 for a period"""
    df = get_climate_data(lat, lon, start_date, end_date, model)
    if df is None:
        return None
        
    lat_rad = deg2rad(lat)
    et_values = []
    
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    
    df["ET0_mm_day"] = et_values
    return df

print("✓ ET0 calculation functions defined")

def detect_regime(df):
    """Detect rainfall regime per year: unimodal, bimodal, year_crossing, or erratic"""
    df['year'] = df['date'].dt.year
    df['month'] = df['date'].dt.month
    monthly = df.groupby(['year', 'month'])['precip'].sum().reset_index()
    
    annual_totals = monthly.groupby('year')['precip'].sum()
    monthly['annual_total'] = monthly['year'].map(annual_totals)
    
    monthly['is_peak'] = (
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(1).fillna(0)) &
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(-1).fillna(0)) &
        (monthly['precip'] > 0.2 * monthly['annual_total'])
    )
    
    yearly_peaks = monthly.groupby('year')['is_peak'].sum()
    peak_months = monthly[monthly['is_peak']].groupby('year')['month'].apply(list)
    
    regime_dict = {}
    for year in df['year'].unique():
        if year not in yearly_peaks.index:
            regime_dict[year] = 'unimodal'
            continue
        
        n_peaks = yearly_peaks[year]
        if n_peaks == 2:
            regime_dict[year] = 'bimodal'
        elif n_peaks == 1:
            peak_month = peak_months[year][0] if year in peak_months.index else 6
            if peak_month > 6:
                regime_dict[year] = 'year_crossing'
            else:
                regime_dict[year] = 'unimodal'
        else:
            regime_dict[year] = 'erratic'
    
    regime_series = df['year'].map(regime_dict)
    return regime_series

def get_cessation_threshold(regime):
    """Return number of consecutive dry days for cessation based on regime"""
    thresholds = {
        'bimodal': 25,
        'unimodal': 20,
        'year_crossing': 15,
        'erratic': 15
    }
    return thresholds.get(regime, 20)

def has_wet_confirmation(precip_data, et0_data, start_idx, min_wet_days=3):
    """Check wet confirmation with tolerance for short dry spells"""
    if start_idx + 20 > len(precip_data):
        return False
        
    threshold = 0.5 * et0_data[start_idx:start_idx + 20]
    precip_window = precip_data[start_idx:start_idx + 20]
    
    wet_streak = 0
    for i, (p, t) in enumerate(zip(precip_window, threshold)):
        if p >= t:
            wet_streak += 1
            if wet_streak >= min_wet_days:
                return True
        else:
            wet_streak = 0
            # Check if short dry spell (allow 1-2 dry days)
            if i + 3 <= len(precip_window):
                if sum(precip_window[i:i+3] >= threshold[i:i+3]) >= 1:
                    continue
            wet_streak = 0
            break
    
    return False

def detect_onset_cessation(df, gap_days=None, min_rainy_period_days=45):
    """Enhanced onset/cessation detection that captures year-crossing cessations"""
    precip = df["precip"].fillna(0).to_numpy()
    et0 = df["ET0_mm_day"].fillna(0).to_numpy()
    dates = df["date"].to_numpy()
    
    regime_series = detect_regime(df)
    regime_array = regime_series.fillna('unimodal').to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            # Anti-false-start check
            if not has_wet_confirmation(precip, et0, i):
                i += 1
                continue
            
            onset_date = dates[i]
            onset_regime = regime_array[i]
            
            regime_threshold = get_cessation_threshold(onset_regime) if gap_days is None else gap_days
            
            dry_counter = 0
            j = i + 1
            cessation_date = None

            # FIXED: Continue searching through entire dataset (including extra months)
            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    if dry_counter >= regime_threshold:
                        cessation_date = dates[j - regime_threshold]
                        break
                else:
                    dry_counter = 0
                j += 1

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_period_days:
                results.append({
                    "onset": onset_date,
                    "cessation": cessation_date,
                    "length_days": rainy_duration,
                    "regime": onset_regime
                })

            if cessation_date:
                try:
                    idx_after_cess = next(k for k, d in enumerate(dates) if d == cessation_date)
                    i = idx_after_cess + regime_threshold + 1
                except StopIteration:
                    break
            else:
                break
        else:
            i += 1
    
    return results

print("✓ Onset/cessation detection functions defined")

# Test cases
test_cases = [
    {"coords": (13.521, 2.105), "name": "Niamey-Niger2 (bimodal)", "year": 2022},
]

results_summary = {}

print("\n" + "="*80)
for test in test_cases:
    print(f"Processing: {test['name']} ({test['year']})")
    print("="*80)
    
    latitude, longitude = test["coords"]
    year = test["year"]
    model = "MRI_AGCM3_2_S"

    try:
        df_et = fetch_full_year_plus_cessation(latitude, longitude, year, model, extra_months=6)
        print(f"✓ Retrieved {len(df_et)} days ({year} + Jan-Jun {year+1})")

        regime_series = detect_regime(df_et)
        print(f"✓ Detected regime: {regime_series.iloc[0]}")

        onset_cessation_pairs = detect_onset_cessation(df_et, min_rainy_period_days=45)
        results_summary[test['name']] = onset_cessation_pairs
        
        if not onset_cessation_pairs:
            print("  ⚠ No rainy seasons detected.")
        else:
            for idx, pair in enumerate(onset_cessation_pairs, 1):
                onset_str = pd.to_datetime(pair["onset"]).strftime('%Y-%m-%d')
                cessation_str = pd.to_datetime(pair["cessation"]).strftime('%Y-%m-%d') if pair["cessation"] else f"No cessation (continues beyond {year+1}-06)"
                length = pair["length_days"]
                regime = pair.get("regime", "unknown")
                print(f"  Season {idx}: Onset={onset_str} | Cessation={cessation_str} | Length={length}d | Regime={regime}")
                
    except Exception as e:
        print(f"  ✗ Error: {str(e)}")

# Detailed visualization for Nairobi
print("\n" + "="*80)
print("Generating detailed visualization...")
print("="*80)

latitude = 13.521
longitude = 2.105
year = 2022
model = "MRI_AGCM3_2_S"

df_et = fetch_full_year_plus_cessation(latitude, longitude, year, model, extra_months=6)
regime_series = detect_regime(df_et)
print(f"✓ Detected regime: {regime_series.iloc[0]}")

onset_cessation_pairs = detect_onset_cessation(df_et, min_rainy_period_days=45)

# Visualization
plt.figure(figsize=(16, 8))
plt.plot(df_et["date"], df_et["precip"], label="Precipitation (mm)", color="blue", linewidth=1.5)
plt.plot(df_et["date"], df_et["ET0_mm_day"]*0.5, label="0.5 × ET0 (threshold)", color="orange", linewidth=1.5)

colors = ['green', 'red', 'purple', 'brown']
for seq, season in enumerate(onset_cessation_pairs):
    onset = pd.to_datetime(season["onset"])
    cess = pd.to_datetime(season["cessation"]) if season["cessation"] else df_et["date"].iloc[-1]
    regime = season.get("regime", "unknown")
    plt.axvspan(onset, cess, color=colors[seq % len(colors)], alpha=0.3, 
                label=f"Season {seq+1} ({regime})")

plt.axvline(pd.Timestamp(f"{year}-01-01"), color='gray', linestyle='--', alpha=0.5, label=f"{year} Start")
plt.axvline(pd.Timestamp(f"{year+1}-01-01"), color='gray', linestyle='--', alpha=0.5, label=f"{year+1} Start")

plt.legend(loc='upper right', fontsize=10)
plt.xlabel('Date', fontsize=12)
plt.ylabel('Precipitation (mm/day)', fontsize=12)
plt.title(f"Niamey-Niger2 {year}: Enhanced Rainfall Season Detection\n(Year-Crossing Cessation Capture + Regime-Aware Thresholds)", fontsize=14)
plt.grid(True, alpha=0.3)
plt.tight_layout()

plt.savefig("Niamey_Niger2_growing_seasons_fixed.jpg", format='jpeg', dpi=300, bbox_inches='tight')
print("✓ Saved: Niamey-Niger2_growing_seasons_fixed.jpg")
plt.show()

print("\n✓ Analysis completed successfully! All cessations now captured even across years!")

```
## Good code 18/03/2026: This code works well and bring all the onset and cessation even on the location with crossing year regime like Ngabu-Malawi, works over Kigali, and Dakar. Now, it is also addressing the Very dry region like Niamey-Niger and very wet region like Kisangani-congo.

```python
import requests
import pandas as pd
import math
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')

print("✓ All libraries imported successfully")

def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Fetch daily climate data from Open-Meteo API"""
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    try:
        response = requests.get(url, params=params, timeout=30)
        if response.status_code == 200:
            data = response.json()
            dates = data['daily']['time']
            print(f"Received {len(dates)} days from {start_date} to {end_date}")
            df = pd.DataFrame({
                "date": pd.to_datetime(dates),
                "tmax": data["daily"]["temperature_2m_max"],
                "tmin": data["daily"]["temperature_2m_min"],
                "precip": data["daily"]["precipitation_sum"],
            })
            return df
        else:
            print(f"API error {response.status_code}: {response.text}")
            return None
    except Exception as e:
        print(f"Request failed: {e}")
        return None

def monthly_chunks(year):
    """Generate start/end date pairs for each month in a year"""
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

def fetch_full_year_plus_cessation(lat, lon, year, model="MRI_AGCM3_2_S", extra_months=6):
    """Fetch year + extra months to capture year-crossing cessations"""
    all_dfs = []
    
    # Main year: Jan-Dec
    print(f"Fetching data for {year}...")
    for start, end in monthly_chunks(year):
        print(f"  {year}: {start} to {end}...")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    # Extra months into next year for late cessations
    next_year = year + 1
    print(f"Fetching extra months from {next_year}...")
    for m in range(1, extra_months + 1):
        start = datetime(next_year, m, 1)
        end = min(datetime(next_year, m + 1, 1) - timedelta(days=1), 
                  datetime(next_year, 6, 30))
        start_str = start.strftime("%Y-%m-%d")
        end_str = end.strftime("%Y-%m-%d")
        print(f"  {next_year}: {start_str} to {end_str}...")
        df_month = calculate_et_for_period(lat, lon, start_str, end_str, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    if not all_dfs:
        raise Exception("No data fetched successfully")
    
    full_df = pd.concat(all_dfs, ignore_index=True).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date").reset_index(drop=True)

# ET0 calculation functions (unchanged)
def deg2rad(deg):
    return deg * math.pi / 180.0

def day_of_year(date):
    return date.timetuple().tm_yday

def sol_dec(J):
    return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)

def inv_rel_dist_earth_sun(J):
    return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)

def sunset_hour_angle(lat, sol_decl):
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)

def et_rad(lat, sol_decl, sha, ird):
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra

def hargreaves(tmin, tmax, Ra):
    if tmax is None or tmin is None or pd.isna(tmax) or pd.isna(tmin) or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    df = get_climate_data(lat, lon, start_date, end_date, model)
    if df is None:
        return None
        
    lat_rad = deg2rad(lat)
    et_values = []
    
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    
    df["ET0_mm_day"] = et_values
    return df

# Enhanced regime detection
def detect_regime(df):
    df['year'] = df['date'].dt.year
    df['month'] = df['date'].dt.month
    monthly = df.groupby(['year', 'month'])['precip'].sum().reset_index()
    
    annual_totals = monthly.groupby('year')['precip'].sum()
    monthly['annual_total'] = monthly['year'].map(annual_totals)
    
    monthly['is_peak'] = (
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(1).fillna(0)) &
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(-1).fillna(0)) &
        (monthly['precip'] > 0.2 * monthly['annual_total'])
    )
    
    yearly_peaks = monthly.groupby('year')['is_peak'].sum()
    peak_months = monthly[monthly['is_peak']].groupby('year')['month'].apply(list)
    
    regime_dict = {}
    for year in df['year'].unique():
        if year not in yearly_peaks.index:
            regime_dict[year] = 'unimodal'
            continue
        
        n_peaks = yearly_peaks[year]
        if n_peaks == 2:
            regime_dict[year] = 'bimodal'
        elif n_peaks == 1:
            peak_month = peak_months[year][0] if year in peak_months.index else 6
            if peak_month > 6:
                regime_dict[year] = 'year_crossing'
            else:
                regime_dict[year] = 'unimodal'
        else:
            regime_dict[year] = 'erratic'
    
    regime_series = df['year'].map(regime_dict)
    return regime_series

# ADAPTIVE wet confirmation for dry areas
def has_wet_confirmation(precip_data, et0_data, start_idx, min_wet_days=3, annual_rain=800):
    """Adaptive wet confirmation based on annual rainfall"""
    if start_idx + 25 > len(precip_data):  # Slightly longer window
        return False
        
    threshold = 0.5 * et0_data[start_idx:start_idx + 25]
    precip_window = precip_data[start_idx:start_idx + 25]
    
    wet_streak = 0
    for i, (p, t) in enumerate(zip(precip_window, threshold)):
        if p >= t:
            wet_streak += 1
            if wet_streak >= min_wet_days:
                return True
        else:
            wet_streak = 0
            # Adaptive: allow more short dry interruptions in very dry areas
            max_dry_allowed = 3 if annual_rain < 600 else 2
            if i + max_dry_allowed <= len(precip_window):
                if sum(precip_window[i:i+max_dry_allowed] >= threshold[i:i+max_dry_allowed]) >= 1:
                    continue
            break
    
    return False

# MAIN ADAPTIVE DETECTION FUNCTION
def detect_onset_cessation(df):
    """Fully adaptive onset/cessation detection for all African climates"""
    precip = df["precip"].fillna(0).to_numpy()
    et0 = df["ET0_mm_day"].fillna(0).to_numpy()
    dates = df["date"].to_numpy()
    
    # Compute annual rainfall for adaptation (assume single year or take main year)
    main_year = df['date'].dt.year.mode()[0]
    year_df = df[df['date'].dt.year == main_year]
    annual_rain = year_df["precip"].sum()
    
    # ADAPTIVE PARAMETERS based on annual rainfall
    if annual_rain < 600:  # Very dry: Niamey-like Sahel
        min_rainy_days = max(25, int(annual_rain * 0.08))  # ~30-50 days
        min_wet_confirm = 2
        base_cess_days = 18
        regime_multipliers = {'unimodal': 0.9, 'bimodal': 1.1, 'year_crossing': 0.8, 'erratic': 1.0}
    elif annual_rain > 1500:  # Very wet: Kisangani-like equatorial
        min_rainy_days = max(90, int(annual_rain * 0.06))  # Long seasons
        #min_wet_confirm = 5
        min_wet_confirm = 3
        #base_cess_days = max(35, int(annual_rain * 0.025))  # Need longer dry spells
        base_cess_days = 15
        regime_multipliers = {'unimodal': 1.2, 'bimodal': 1.0, 'year_crossing': 1.1, 'erratic': 1.3}
    else:  # Mid-range: Dakar, Kigali, etc.
        min_rainy_days = 45
        min_wet_confirm = 3
        base_cess_days = 22
        regime_multipliers = {'unimodal': 1.0, 'bimodal': 1.15, 'year_crossing': 0.85, 'erratic': 1.0}
    
    print(f"✓ Adaptive params: Annual rain={annual_rain:.0f}mm | Min days={min_rainy_days} | Wet confirm={min_wet_confirm} | Base cess={base_cess_days}")
    
    regime_series = detect_regime(df)
    regime_array = regime_series.fillna('unimodal').to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            # Adaptive anti-false-start
            if not has_wet_confirmation(precip, et0, i, min_wet_confirm, annual_rain):
                i += 1
                continue
            
            onset_date = dates[i]
            onset_regime = regime_array[i]
            regime_mult = regime_multipliers.get(onset_regime, 1.0)
            cess_threshold = int(base_cess_days * regime_mult)
            
            dry_counter = 0
            j = i + 1
            cessation_date = None

            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    if dry_counter >= cess_threshold:
                        cessation_date = dates[j - cess_threshold]
                        break
                else:
                    dry_counter = 0
                j += 1

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_days:
                results.append({
                    "onset": onset_date,
                    "cessation": cessation_date,
                    "length_days": rainy_duration,
                    "regime": onset_regime,
                    "annual_rain_mm": annual_rain,
                    "params_used": f"min_days={min_rainy_days},wet_confirm={min_wet_confirm},cess={cess_threshold}"
                })

            if cessation_date:
                try:
                    idx_after_cess = next(k for k, d in enumerate(dates) if pd.to_datetime(d) == pd.to_datetime(cessation_date))
                    i = idx_after_cess + cess_threshold + 1
                except StopIteration:
                    break
            else:
                break
        else:
            i += 1
    
    return results

print("✓ Enhanced adaptive season detection loaded!")

# Test cases: Dry (Niamey), Wet (Kisangani), Mid (Kigali)
test_cases = [
    {"coords": (13.521, 2.105), "name": "Niamey-Niger (DRY ~540mm)", "year": 2017},
    {"coords": (0.52, 25.20), "name": "Kisangani-Congo (WET ~1440mm)", "year": 1994},
    {"coords": (-1.969, 30.139), "name": "Kigali-Rwanda (MID bimodal)", "year": 2017},
    {"coords": (-16.468, 34.864), "name": "Ngabu-Malawi", "year": 1994},
    {"coords": (-1.2921, 36.8219), "name": "Nairobi-Kenya", "year": 1994},
    {"coords": (14.69, -17.44), "name": "Dakar-Senegal", "year": 1994},
]

results_summary = {}
print("\n" + "="*80)
print("TESTING ADAPTIVE DETECTION ACROSS CLIMATES")
print("="*80)

for test in test_cases:
    print(f"\nProcessing: {test['name']} ({test['year']})")
    print("-" * 60)
    
    latitude, longitude = test["coords"]
    year = test["year"]
    model = "MRI_AGCM3_2_S"

    try:
        df_et = fetch_full_year_plus_cessation(latitude, longitude, year, model, extra_months=6)
        print(f"✓ Retrieved {len(df_et)} days")

        onset_cessation_pairs = detect_onset_cessation(df_et)
        results_summary[test['name']] = onset_cessation_pairs
        
        if not onset_cessation_pairs:
            print("  ⚠ No rainy seasons detected.")
        else:
            for idx, pair in enumerate(onset_cessation_pairs, 1):
                onset_str = pd.to_datetime(pair["onset"]).strftime('%Y-%m-%d')
                cessation_str = pd.to_datetime(pair["cessation"]).strftime('%Y-%m-%d') if pair["cessation"] else f"No cessation (to {df_et['date'].iloc[-1].strftime('%Y-%m-%d')})"
                print(f"  Season {idx}: {onset_str} → {cessation_str} | {pair['length_days']}d | {pair['regime']} | {pair['params_used']}")
                
    except Exception as e:
        print(f"  ✗ Error: {str(e)}")

# Detailed plot for Niamey (dry case)
print("\nGenerating Niamey visualization...")
lat_niamey, lon_niamey = 13.521, 2.105
df_niamey = fetch_full_year_plus_cessation(lat_niamey, lon_niamey, 2017, extra_months=6)
pairs_niamey = detect_onset_cessation(df_niamey)

plt.figure(figsize=(16, 8))
plt.plot(df_niamey["date"], df_niamey["precip"], label="Precipitation (mm)", color="blue", linewidth=1.5)
plt.plot(df_niamey["date"], df_niamey["ET0_mm_day"]*0.5, label="0.5 × ET0", color="orange", linewidth=1.5)

colors = ['green', 'red', 'purple']
for seq, season in enumerate(pairs_niamey):
    onset = pd.to_datetime(season["onset"])
    cess = pd.to_datetime(season["cessation"]) if season["cessation"] else df_niamey["date"].iloc[-1]
    plt.axvspan(onset, cess, color=colors[seq % len(colors)], alpha=0.3, 
                label=f"Season {seq+1} ({season['regime']})")

plt.axvline(pd.Timestamp("2017-01-01"), color='gray', linestyle='--', alpha=0.5, label="2017/2018")
plt.legend(loc='upper right')
plt.xlabel('Date')
plt.ylabel('mm/day')
plt.title("Niamey 2017: Adaptive Detection (Dry Climate Optimized)", fontsize=14)
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig("Niamey_adaptive_seasons.jpg", dpi=300, bbox_inches='tight')
print("✓ Saved: Niamey_adaptive_seasons.jpg")
plt.show()

print("\n🎉 ADAPTIVE ANALYSIS COMPLETE! Works for dry/wet/mid climates across Africa.")
```

## Good code 24/03/2026: This code works well and bring all the onset and cessation even on the location with crossing year regime like Ngabu-Malawi, works over Kigali, and Dakar. Now, it is also addressing the Very wet region like Kisangani-congo/ Monrovia-Liberia and reject them to avoid misapplication.

```python
import requests
import pandas as pd
import math
import numpy as np
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')

print("✓ All libraries imported successfully")

def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Fetch daily climate data from Open-Meteo API"""
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    try:
        response = requests.get(url, params=params, timeout=30)
        if response.status_code == 200:
            data = response.json()
            dates = data['daily']['time']
            print(f"Received {len(dates)} days from {start_date} to {end_date}")
            df = pd.DataFrame({
                "date": pd.to_datetime(dates),
                "tmax": data["daily"]["temperature_2m_max"],
                "tmin": data["daily"]["temperature_2m_min"],
                "precip": data["daily"]["precipitation_sum"],
            })
            return df
        else:
            print(f"API error {response.status_code}: {response.text}")
            return None
    except Exception as e:
        print(f"Request failed: {e}")
        return None

def monthly_chunks(year):
    """Generate start/end date pairs for each month in a year"""
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

def fetch_full_year_plus_cessation(lat, lon, year, model="MRI_AGCM3_2_S", extra_months=6):
    """Fetch year + extra months to capture year-crossing cessations"""
    all_dfs = []
    
    # Main year: Jan-Dec
    print(f"Fetching data for {year}...")
    for start, end in monthly_chunks(year):
        print(f"  {year}: {start} to {end}...")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    # Extra months into next year for late cessations
    next_year = year + 1
    print(f"Fetching extra months from {next_year}...")
    for m in range(1, extra_months + 1):
        start = datetime(next_year, m, 1)
        end = min(datetime(next_year, m + 1, 1) - timedelta(days=1), 
                  datetime(next_year, 6, 30))
        start_str = start.strftime("%Y-%m-%d")
        end_str = end.strftime("%Y-%m-%d")
        print(f"  {next_year}: {start_str} to {end_str}...")
        df_month = calculate_et_for_period(lat, lon, start_str, end_str, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    if not all_dfs:
        raise Exception("No data fetched successfully")
    
    full_df = pd.concat(all_dfs, ignore_index=True).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date").reset_index(drop=True)

# ET0 calculation functions (unchanged)
def deg2rad(deg):
    return deg * math.pi / 180.0

def day_of_year(date):
    return date.timetuple().tm_yday

def sol_dec(J):
    return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)

def inv_rel_dist_earth_sun(J):
    return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)

def sunset_hour_angle(lat, sol_decl):
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)

def et_rad(lat, sol_decl, sha, ird):
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra

def hargreaves(tmin, tmax, Ra):
    if tmax is None or tmin is None or pd.isna(tmax) or pd.isna(tmin) or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    df = get_climate_data(lat, lon, start_date, end_date, model)
    if df is None:
        return None
        
    lat_rad = deg2rad(lat)
    et_values = []
    
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    
    df["ET0_mm_day"] = et_values
    return df

# Enhanced regime detection
def detect_regime(df):
    df['year'] = df['date'].dt.year
    df['month'] = df['date'].dt.month
    monthly = df.groupby(['year', 'month'])['precip'].sum().reset_index()
    
    annual_totals = monthly.groupby('year')['precip'].sum()
    monthly['annual_total'] = monthly['year'].map(annual_totals)
    
    monthly['is_peak'] = (
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(1).fillna(0)) &
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(-1).fillna(0)) &
        (monthly['precip'] > 0.2 * monthly['annual_total'])
    )
    
    yearly_peaks = monthly.groupby('year')['is_peak'].sum()
    peak_months = monthly[monthly['is_peak']].groupby('year')['month'].apply(list)
    
    regime_dict = {}
    for year in df['year'].unique():
        if year not in yearly_peaks.index:
            regime_dict[year] = 'unimodal'
            continue
        
        n_peaks = yearly_peaks[year]
        if n_peaks == 2:
            regime_dict[year] = 'bimodal'
        elif n_peaks == 1:
            peak_month = peak_months[year][0] if year in peak_months.index else 6
            if peak_month > 6:
                regime_dict[year] = 'year_crossing'
            else:
                regime_dict[year] = 'unimodal'
        else:
            regime_dict[year] = 'erratic'
    
    regime_series = df['year'].map(regime_dict)
    return regime_series

# ADAPTIVE wet confirmation for dry areas
def has_wet_confirmation(precip_data, et0_data, start_idx, min_wet_days=3, annual_rain=800):
    """Adaptive wet confirmation based on annual rainfall"""
    if start_idx + 25 > len(precip_data):  # Slightly longer window
        return False
        
    threshold = 0.5 * et0_data[start_idx:start_idx + 25]
    precip_window = precip_data[start_idx:start_idx + 25]
    
    wet_streak = 0
    for i, (p, t) in enumerate(zip(precip_window, threshold)):
        if p >= t:
            wet_streak += 1
            if wet_streak >= min_wet_days:
                return True
        else:
            wet_streak = 0
            # Adaptive: allow more short dry interruptions in very dry areas
            max_dry_allowed = 3 if annual_rain < 600 else 2
            if i + max_dry_allowed <= len(precip_window):
                if sum(precip_window[i:i+max_dry_allowed] >= threshold[i:i+max_dry_allowed]) >= 1:
                    continue
            break
    
    return False

# NEW: PERHUMID TEST FUNCTION
def is_perhumid_location(annual_rain, df, threshold_rain=1700, max_dry_spell_days=20):
    """Test for perhumid Af climates where season detection fails (endless rain)"""
    precip = df["precip"].fillna(0).to_numpy()
    
    # Count consecutive dry days (<1mm threshold for "true dry")
    dry_spell_lengths = []
    current_dry = 0
    for p in precip:
        if p < 1.0:  # Dry day
            current_dry += 1
        else:
            if current_dry > 0:
                dry_spell_lengths.append(current_dry)
            current_dry = 0
    if current_dry > 0:
        dry_spell_lengths.append(current_dry)
    
    max_dry = max(dry_spell_lengths) if dry_spell_lengths else 0
    rainy_days_yr = np.sum(precip[:365] >= 1.0) if len(precip) >= 365 else 0  # Days >=1mm
    
    # Perhumid if: high rain + short max dry spell + too many rainy days
    too_wet = (
        annual_rain > threshold_rain and
        max_dry < max_dry_spell_days and
        rainy_days_yr > 240  # >65% rainy days, equatorial hallmark
    )
    return too_wet, max_dry, rainy_days_yr

# MAIN ADAPTIVE DETECTION FUNCTION (WITH PERHUMID TEST)
def detect_onset_cessation(df):
    """Fully adaptive onset/cessation detection for all African climates"""
    precip = df["precip"].fillna(0).to_numpy()
    et0 = df["ET0_mm_day"].fillna(0).to_numpy()
    dates = df["date"].to_numpy()
    
    # Compute annual rainfall for adaptation (assume single year or take main year)
    main_year = df['date'].dt.year.mode()[0]
    year_df = df[df['date'].dt.year == main_year]
    annual_rain = year_df["precip"].sum()
    
    # NEW: PERHUMID TEST - Stop if too wet, no distinct seasons possible
    too_wet, max_dry_spell, rainy_days = is_perhumid_location(annual_rain, df)
    if too_wet:
        raise ValueError(
            f"This is a perhumid location (annual rain={annual_rain:.0f}mm, "
            f"max dry spell={max_dry_spell}d, rainy days={rainy_days}). "
            "It is very wet year-round—no real onset/cessation. "
            "Our algorithm cannot work here; it would mislead with endless seasons."
        )
    print(f"✓ Passed humidity test: {annual_rain:.0f}mm/yr, max dry={max_dry_spell}d, rainy days={rainy_days}")
    
    # ADAPTIVE PARAMETERS based on annual rainfall
    if annual_rain < 600:  # Very dry: Niamey-like Sahel
        min_rainy_days = max(25, int(annual_rain * 0.08))  # ~30-50 days
        min_wet_confirm = 2
        base_cess_days = 18
        regime_multipliers = {'unimodal': 0.9, 'bimodal': 1.1, 'year_crossing': 0.8, 'erratic': 1.0}
    elif annual_rain > 1500:  # Very wet: Kisangani-like equatorial
        min_rainy_days = max(90, int(annual_rain * 0.06))  # Long seasons
        min_wet_confirm = 3
        base_cess_days = 15
        regime_multipliers = {'unimodal': 1.2, 'bimodal': 1.0, 'year_crossing': 1.1, 'erratic': 1.3}
    else:  # Mid-range: Dakar, Kigali, etc.
        min_rainy_days = 45
        min_wet_confirm = 3
        base_cess_days = 22
        regime_multipliers = {'unimodal': 1.0, 'bimodal': 1.15, 'year_crossing': 0.85, 'erratic': 1.0}
    
    print(f"✓ Adaptive params: Annual rain={annual_rain:.0f}mm | Min days={min_rainy_days} | Wet confirm={min_wet_confirm} | Base cess={base_cess_days}")
    
    regime_series = detect_regime(df)
    regime_array = regime_series.fillna('unimodal').to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            # Adaptive anti-false-start
            if not has_wet_confirmation(precip, et0, i, min_wet_confirm, annual_rain):
                i += 1
                continue
            
            onset_date = dates[i]
            onset_regime = regime_array[i]
            regime_mult = regime_multipliers.get(onset_regime, 1.0)
            cess_threshold = int(base_cess_days * regime_mult)
            
            dry_counter = 0
            j = i + 1
            cessation_date = None

            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    if dry_counter >= cess_threshold:
                        cessation_date = dates[j - cess_threshold]
                        break
                else:
                    dry_counter = 0
                j += 1

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_days:
                results.append({
                    "onset": onset_date,
                    "cessation": cessation_date,
                    "length_days": rainy_duration,
                    "regime": onset_regime,
                    "annual_rain_mm": annual_rain,
                    "params_used": f"min_days={min_rainy_days},wet_confirm={min_wet_confirm},cess={cess_threshold}"
                })

            if cessation_date:
                try:
                    idx_after_cess = next(k for k, d in enumerate(dates) if pd.to_datetime(d) == pd.to_datetime(cessation_date))
                    i = idx_after_cess + cess_threshold + 1
                except StopIteration:
                    break
            else:
                break
        else:
            i += 1
    
    return results

print("✓ Enhanced adaptive season detection with PERHUMID TEST loaded!")

# Test cases: Dry (Niamey), Wet (Kisangani), Mid (Kigali)
test_cases = [
    {"coords": (13.521, 2.105), "name": "Niamey-Niger (DRY ~540mm)", "year": 2017},
    {"coords": (0.52, 25.20), "name": "Kisangani-Congo (WET ~1440mm)", "year": 1994},
    {"coords": (-1.969, 30.139), "name": "Kigali-Rwanda (MID bimodal)", "year": 2017},
    {"coords": (-16.468, 34.864), "name": "Ngabu-Malawi", "year": 1994},
    {"coords": (-1.2921, 36.8219), "name": "Nairobi-Kenya", "year": 1994},
    {"coords": (14.69, -17.44), "name": "Dakar-Senegal", "year": 1994},
    {"coords": (6.4167, 3.4167), "name": "Eko Atlantic-Nigeria", "year": 1994},
    {"coords": (6.5244, 3.3792), "name": "Lagos-Nigeria", "year": 1994},
    {"coords": (6.3005, -10.7969), "name": "Monrovia-Liberia", "year": 1994},
    {"coords": (4.0486, 9.7040), "name": "Douala-Cameroon", "year": 1994},
    
]

results_summary = {}
print("\n" + "="*80)
print("TESTING ADAPTIVE DETECTION WITH PERHUMID TEST")
print("="*80)

for test in test_cases:
    print(f"\nProcessing: {test['name']} ({test['year']})")
    print("-" * 60)
    
    latitude, longitude = test["coords"]
    year = test["year"]
    model = "MRI_AGCM3_2_S"

    try:
        df_et = fetch_full_year_plus_cessation(latitude, longitude, year, model, extra_months=6)
        print(f"✓ Retrieved {len(df_et)} days")

        onset_cessation_pairs = detect_onset_cessation(df_et)
        results_summary[test['name']] = onset_cessation_pairs
        
        if not onset_cessation_pairs:
            print("  ⚠ No rainy seasons detected.")
        else:
            for idx, pair in enumerate(onset_cessation_pairs, 1):
                onset_str = pd.to_datetime(pair["onset"]).strftime('%Y-%m-%d')
                cessation_str = pd.to_datetime(pair["cessation"]).strftime('%Y-%m-%d') if pair["cessation"] else f"No cessation (to {df_et['date'].iloc[-1].strftime('%Y-%m-%d')})"
                print(f"  Season {idx}: {onset_str} → {cessation_str} | {pair['length_days']}d | {pair['regime']} | {pair['params_used']}")
                
    except ValueError as e:
        print(f"  🚫 PERHUMID BLOCKED: {str(e)}")
    except Exception as e:
        print(f"  ✗ Error: {str(e)}")

# Detailed plot for Niamey (dry case)
print("\nGenerating Niamey visualization...")
lat_niamey, lon_niamey = 13.521, 2.105
try:
    df_niamey = fetch_full_year_plus_cessation(lat_niamey, lon_niamey, 2017, extra_months=6)
    pairs_niamey = detect_onset_cessation(df_niamey)

    plt.figure(figsize=(16, 8))
    plt.plot(df_niamey["date"], df_niamey["precip"], label="Precipitation (mm)", color="blue", linewidth=1.5)
    plt.plot(df_niamey["date"], df_niamey["ET0_mm_day"]*0.5, label="0.5 × ET0", color="orange", linewidth=1.5)

    colors = ['green', 'red', 'purple']
    for seq, season in enumerate(pairs_niamey):
        onset = pd.to_datetime(season["onset"])
        cess = pd.to_datetime(season["cessation"]) if season["cessation"] else df_niamey["date"].iloc[-1]
        plt.axvspan(onset, cess, color=colors[seq % len(colors)], alpha=0.3, 
                    label=f"Season {seq+1} ({season['regime']})")

    plt.axvline(pd.Timestamp("2017-01-01"), color='gray', linestyle='--', alpha=0.5, label="2017/2018")
    plt.legend(loc='upper right')
    plt.xlabel('Date')
    plt.ylabel('mm/day')
    plt.title("Niamey 2017: Adaptive Detection (Dry Climate Optimized)", fontsize=14)
    plt.grid(True, alpha=0.3)
    plt.tight_layout()
    plt.savefig("Niamey_adaptive_seasons.jpg", dpi=300, bbox_inches='tight')
    print("✓ Saved: Niamey_adaptive_seasons.jpg")
    plt.show()
except Exception as e:
    print(f"Plot error: {e}")

print("\n🎉 PERHUMID-PROTECTED ANALYSIS COMPLETE!")


```

## New Improvement to deal with very humid locations. Logic: Annual rain: >1500mm, Max dry spell: <60 days, Rainy days: >200 days. 26/03/2026

```python
import requests
import pandas as pd
import math
import numpy as np
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')

print("✓ All libraries imported successfully")

def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Fetch daily climate data from Open-Meteo API"""
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    try:
        response = requests.get(url, params=params, timeout=30)
        if response.status_code == 200:
            data = response.json()
            dates = data['daily']['time']
            print(f"Received {len(dates)} days from {start_date} to {end_date}")
            df = pd.DataFrame({
                "date": pd.to_datetime(dates),
                "tmax": data["daily"]["temperature_2m_max"],
                "tmin": data["daily"]["temperature_2m_min"],
                "precip": data["daily"]["precipitation_sum"],
            })
            return df
        else:
            print(f"API error {response.status_code}: {response.text}")
            return None
    except Exception as e:
        print(f"Request failed: {e}")
        return None

def monthly_chunks(year):
    """Generate start/end date pairs for each month in a year"""
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

def fetch_full_year_plus_cessation(lat, lon, year, model="MRI_AGCM3_2_S", extra_months=6):
    """Fetch year + extra months to capture year-crossing cessations"""
    all_dfs = []
    
    # Main year: Jan-Dec
    print(f"Fetching data for {year}...")
    for start, end in monthly_chunks(year):
        print(f"  {year}: {start} to {end}...")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    # Extra months into next year for late cessations
    next_year = year + 1
    print(f"Fetching extra months from {next_year}...")
    for m in range(1, extra_months + 1):
        start = datetime(next_year, m, 1)
        end = min(datetime(next_year, m + 1, 1) - timedelta(days=1), 
                  datetime(next_year, 6, 30))
        start_str = start.strftime("%Y-%m-%d")
        end_str = end.strftime("%Y-%m-%d")
        print(f"  {next_year}: {start_str} to {end_str}...")
        df_month = calculate_et_for_period(lat, lon, start_str, end_str, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    if not all_dfs:
        raise Exception("No data fetched successfully")
    
    full_df = pd.concat(all_dfs, ignore_index=True).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date").reset_index(drop=True)

# ET0 calculation functions (unchanged)
def deg2rad(deg):
    return deg * math.pi / 180.0

def day_of_year(date):
    return date.timetuple().tm_yday

def sol_dec(J):
    return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)

def inv_rel_dist_earth_sun(J):
    return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)

def sunset_hour_angle(lat, sol_decl):
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)

def et_rad(lat, sol_decl, sha, ird):
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra

def hargreaves(tmin, tmax, Ra):
    if tmax is None or tmin is None or pd.isna(tmax) or pd.isna(tmin) or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    df = get_climate_data(lat, lon, start_date, end_date, model)
    if df is None:
        return None
        
    lat_rad = deg2rad(lat)
    et_values = []
    
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    
    df["ET0_mm_day"] = et_values
    return df

# Enhanced regime detection
def detect_regime(df):
    df['year'] = df['date'].dt.year
    df['month'] = df['date'].dt.month
    monthly = df.groupby(['year', 'month'])['precip'].sum().reset_index()
    
    annual_totals = monthly.groupby('year')['precip'].sum()
    monthly['annual_total'] = monthly['year'].map(annual_totals)
    
    monthly['is_peak'] = (
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(1).fillna(0)) &
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(-1).fillna(0)) &
        (monthly['precip'] > 0.2 * monthly['annual_total'])
    )
    
    yearly_peaks = monthly.groupby('year')['is_peak'].sum()
    peak_months = monthly[monthly['is_peak']].groupby('year')['month'].apply(list)
    
    regime_dict = {}
    for year in df['year'].unique():
        if year not in yearly_peaks.index:
            regime_dict[year] = 'unimodal'
            continue
        
        n_peaks = yearly_peaks[year]
        if n_peaks == 2:
            regime_dict[year] = 'bimodal'
        elif n_peaks == 1:
            peak_month = peak_months[year][0] if year in peak_months.index else 6
            if peak_month > 6:
                regime_dict[year] = 'year_crossing'
            else:
                regime_dict[year] = 'unimodal'
        else:
            regime_dict[year] = 'erratic'
    
    regime_series = df['year'].map(regime_dict)
    return regime_series

# ADAPTIVE wet confirmation for dry areas
def has_wet_confirmation(precip_data, et0_data, start_idx, min_wet_days=3, annual_rain=800):
    """Adaptive wet confirmation based on annual rainfall"""
    if start_idx + 25 > len(precip_data):  # Slightly longer window
        return False
        
    threshold = 0.5 * et0_data[start_idx:start_idx + 25]
    precip_window = precip_data[start_idx:start_idx + 25]
    
    wet_streak = 0
    for i, (p, t) in enumerate(zip(precip_window, threshold)):
        if p >= t:
            wet_streak += 1
            if wet_streak >= min_wet_days:
                return True
        else:
            wet_streak = 0
            # Adaptive: allow more short dry interruptions in very dry areas
            max_dry_allowed = 3 if annual_rain < 600 else 2
            if i + max_dry_allowed <= len(precip_window):
                if sum(precip_window[i:i+max_dry_allowed] >= threshold[i:i+max_dry_allowed]) >= 1:
                    continue
            break
    
    return False

# NEW: PERHUMID TEST FUNCTION
def is_perhumid_location(annual_rain, df, threshold_rain=1500, max_dry_spell_days=60, reference_year=None):
    """Test for perhumid Af climates where season detection fails (endless rain)"""
    if reference_year is None:
        reference_year = df['date'].dt.year.mode()[0]

    # Filter to the reference year only (only 12 months, no extra half-year)
    ref_year_df = df[df['date'].dt.year == reference_year].copy()
    precip_ref = ref_year_df['precip'].fillna(0).to_numpy()

    # Count consecutive dry days (<1mm threshold for "true dry") in reference year only
    dry_spell_lengths = []
    current_dry = 0
    for p in precip_ref:
        if p < 1.0:  # Dry day
            current_dry += 1
        else:
            if current_dry > 0:
                dry_spell_lengths.append(current_dry)
            current_dry = 0
    if current_dry > 0:
        dry_spell_lengths.append(current_dry)

    max_dry = max(dry_spell_lengths) if dry_spell_lengths else 0
    rainy_days_yr = np.sum(precip_ref >= 1.0)

    # Perhumid if: high rain + short max dry spell + too many rainy days
    too_wet = (
        annual_rain > threshold_rain and
        max_dry < max_dry_spell_days and
        rainy_days_yr > 200  # >65% rainy days, equatorial hallmark
    )
    return too_wet, max_dry, rainy_days_yr

# MAIN ADAPTIVE DETECTION FUNCTION (WITH PERHUMID TEST)
def detect_onset_cessation(df):
    """Fully adaptive onset/cessation detection for all African climates"""
    precip = df["precip"].fillna(0).to_numpy()
    et0 = df["ET0_mm_day"].fillna(0).to_numpy()
    dates = df["date"].to_numpy()
    
    # Compute annual rainfall for adaptation (assume single year or take main year)
    main_year = df['date'].dt.year.mode()[0]
    year_df = df[df['date'].dt.year == main_year]
    annual_rain = year_df["precip"].sum()
    
    # NEW: PERHUMID TEST - Stop if too wet, no distinct seasons possible
    too_wet, max_dry_spell, rainy_days = is_perhumid_location(annual_rain, df, reference_year=main_year)
    if too_wet:
        raise ValueError(
            f"This is a perhumid location (annual rain={annual_rain:.0f}mm, "
            f"max dry spell={max_dry_spell}d, rainy days={rainy_days}). "
            "It is very wet year-round—no real onset/cessation. "
            "Our algorithm cannot work here; it would mislead with endless seasons."
        )
    print(f"✓ Passed humidity test: {annual_rain:.0f}mm/yr, max dry={max_dry_spell}d, rainy days={rainy_days}")
    
    # ADAPTIVE PARAMETERS based on annual rainfall
    if annual_rain < 600:  # Very dry: Niamey-like Sahel
        min_rainy_days = max(25, int(annual_rain * 0.08))  # ~30-50 days
        min_wet_confirm = 2
        base_cess_days = 18
        regime_multipliers = {'unimodal': 0.9, 'bimodal': 1.1, 'year_crossing': 0.8, 'erratic': 1.0}
    elif annual_rain > 1500:  # Very wet: Kisangani-like equatorial
        min_rainy_days = max(90, int(annual_rain * 0.06))  # Long seasons
        min_wet_confirm = 3
        base_cess_days = 15
        regime_multipliers = {'unimodal': 1.2, 'bimodal': 1.0, 'year_crossing': 1.1, 'erratic': 1.3}
    else:  # Mid-range: Dakar, Kigali, etc.
        min_rainy_days = 45
        min_wet_confirm = 3
        base_cess_days = 22
        regime_multipliers = {'unimodal': 1.0, 'bimodal': 1.15, 'year_crossing': 0.85, 'erratic': 1.0}
    
    print(f"✓ Adaptive params: Annual rain={annual_rain:.0f}mm | Min days={min_rainy_days} | Wet confirm={min_wet_confirm} | Base cess={base_cess_days}")
    
    regime_series = detect_regime(df)
    regime_array = regime_series.fillna('unimodal').to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            # Adaptive anti-false-start
            if not has_wet_confirmation(precip, et0, i, min_wet_confirm, annual_rain):
                i += 1
                continue
            
            onset_date = dates[i]
            onset_regime = regime_array[i]
            regime_mult = regime_multipliers.get(onset_regime, 1.0)
            cess_threshold = int(base_cess_days * regime_mult)
            
            dry_counter = 0
            j = i + 1
            cessation_date = None

            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    if dry_counter >= cess_threshold:
                        cessation_date = dates[j - cess_threshold]
                        break
                else:
                    dry_counter = 0
                j += 1

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_days:
                results.append({
                    "onset": onset_date,
                    "cessation": cessation_date,
                    "length_days": rainy_duration,
                    "regime": onset_regime,
                    "annual_rain_mm": annual_rain,
                    "params_used": f"min_days={min_rainy_days},wet_confirm={min_wet_confirm},cess={cess_threshold}"
                })

            if cessation_date:
                try:
                    idx_after_cess = next(k for k, d in enumerate(dates) if pd.to_datetime(d) == pd.to_datetime(cessation_date))
                    i = idx_after_cess + cess_threshold + 1
                except StopIteration:
                    break
            else:
                break
        else:
            i += 1
    
    return results

print("✓ Enhanced adaptive season detection with PERHUMID TEST loaded!")

# Test cases: Dry (Niamey), Wet (Kisangani), Mid (Kigali)
test_cases = [
    {"coords": (13.521, 2.105), "name": "Niamey-Niger (DRY ~540mm)", "year": 2017},
    {"coords": (0.52, 25.20), "name": "Kisangani-Congo (WET ~1440mm)", "year": 2017},
    {"coords": (-1.969, 30.139), "name": "Kigali-Rwanda (MID bimodal)", "year": 2017},
    {"coords": (-16.468, 34.864), "name": "Ngabu-Malawi", "year": 2017},
    {"coords": (-1.2921, 36.8219), "name": "Nairobi-Kenya", "year": 2017},
    {"coords": (14.69, -17.44), "name": "Dakar-Senegal", "year": 2017},
    {"coords": (6.4167, 3.4167), "name": "Eko Atlantic-Nigeria", "year": 2017},
    {"coords": (6.5244, 3.3792), "name": "Lagos-Nigeria", "year": 2017},
    {"coords": (6.3005, -10.7969), "name": "Monrovia-Liberia", "year": 2017},
    {"coords": (4.0486, 9.7040), "name": "Douala-Cameroon", "year": 2017},
    {"coords": (0.3901, 9.4544), "name": "Libreville-Gabon", "year": 2017},
    {"coords": (0.255436, 6.602781), "name": "São Tomé-São Tomé and Príncipe", "year": 2017},
    {"coords": (5.345317, -4.024429), "name": "Abidjan-Côte d'Ivoire", "year": 2017},
    {"coords": (9.0342, 38.7384), "name": "Addis Ababa-Ethiopia", "year": 2017},
    {"coords": (-25.9689, 32.5696), "name": "Maputo-Mozambique", "year": 2017},
    
]

results_summary = {}
print("\n" + "="*80)
print("TESTING ADAPTIVE DETECTION WITH PERHUMID TEST")
print("="*80)

for test in test_cases:
    print(f"\nProcessing: {test['name']} ({test['year']})")
    print("-" * 60)
    
    latitude, longitude = test["coords"]
    year = test["year"]
    model = "MRI_AGCM3_2_S"

    try:
        df_et = fetch_full_year_plus_cessation(latitude, longitude, year, model, extra_months=6)
        print(f"✓ Retrieved {len(df_et)} days")

        onset_cessation_pairs = detect_onset_cessation(df_et)
        results_summary[test['name']] = onset_cessation_pairs
        
        if not onset_cessation_pairs:
            print("  ⚠ No rainy seasons detected.")
        else:
            for idx, pair in enumerate(onset_cessation_pairs, 1):
                onset_str = pd.to_datetime(pair["onset"]).strftime('%Y-%m-%d')
                cessation_str = pd.to_datetime(pair["cessation"]).strftime('%Y-%m-%d') if pair["cessation"] else f"No cessation (to {df_et['date'].iloc[-1].strftime('%Y-%m-%d')})"
                print(f"  Season {idx}: {onset_str} → {cessation_str} | {pair['length_days']}d | {pair['regime']} | {pair['params_used']}")
                
    except ValueError as e:
        print(f"  🚫 PERHUMID BLOCKED: {str(e)}")
    except Exception as e:
        print(f"  ✗ Error: {str(e)}")

# Detailed plot for Niamey (dry case)
print("\nGenerating Niamey visualization...")
lat_niamey, lon_niamey = 13.521, 2.105
try:
    df_niamey = fetch_full_year_plus_cessation(lat_niamey, lon_niamey, 2017, extra_months=6)
    pairs_niamey = detect_onset_cessation(df_niamey)

    plt.figure(figsize=(16, 8))
    plt.plot(df_niamey["date"], df_niamey["precip"], label="Precipitation (mm)", color="blue", linewidth=1.5)
    plt.plot(df_niamey["date"], df_niamey["ET0_mm_day"]*0.5, label="0.5 × ET0", color="orange", linewidth=1.5)

    colors = ['green', 'red', 'purple']
    for seq, season in enumerate(pairs_niamey):
        onset = pd.to_datetime(season["onset"])
        cess = pd.to_datetime(season["cessation"]) if season["cessation"] else df_niamey["date"].iloc[-1]
        plt.axvspan(onset, cess, color=colors[seq % len(colors)], alpha=0.3, 
                    label=f"Season {seq+1} ({season['regime']})")

    plt.axvline(pd.Timestamp("2017-01-01"), color='gray', linestyle='--', alpha=0.5, label="2017/2018")
    plt.legend(loc='upper right')
    plt.xlabel('Date')
    plt.ylabel('mm/day')
    plt.title("Niamey 2017: Adaptive Detection (Dry Climate Optimized)", fontsize=14)
    plt.grid(True, alpha=0.3)
    plt.tight_layout()
    plt.savefig("Niamey_adaptive_seasons.jpg", dpi=300, bbox_inches='tight')
    print("✓ Saved: Niamey_adaptive_seasons.jpg")
    plt.show()
except Exception as e:
    print(f"Plot error: {e}")

print("\n🎉 PERHUMID-PROTECTED ANALYSIS COMPLETE!")

```

## New Improvement to deal with very humid locations. Logic: threshold_rain=1500, threshold_low_rain_months=40, max_low_rain_months=3, Rainy days: >200 days. 26/03/2026

```python
import requests
import pandas as pd
import math
import numpy as np
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')

print("✓ All libraries imported successfully")

def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Fetch daily climate data from Open-Meteo API"""
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    try:
        response = requests.get(url, params=params, timeout=30)
        if response.status_code == 200:
            data = response.json()
            dates = data['daily']['time']
            print(f"Received {len(dates)} days from {start_date} to {end_date}")
            df = pd.DataFrame({
                "date": pd.to_datetime(dates),
                "tmax": data["daily"]["temperature_2m_max"],
                "tmin": data["daily"]["temperature_2m_min"],
                "precip": data["daily"]["precipitation_sum"],
            })
            return df
        else:
            print(f"API error {response.status_code}: {response.text}")
            return None
    except Exception as e:
        print(f"Request failed: {e}")
        return None

def monthly_chunks(year):
    """Generate start/end date pairs for each month in a year"""
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

def fetch_full_year_plus_cessation(lat, lon, year, model="MRI_AGCM3_2_S", extra_months=6):
    """Fetch year + extra months to capture year-crossing cessations"""
    all_dfs = []
    
    # Main year: Jan-Dec
    print(f"Fetching data for {year}...")
    for start, end in monthly_chunks(year):
        print(f"  {year}: {start} to {end}...")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    # Extra months into next year for late cessations
    next_year = year + 1
    print(f"Fetching extra months from {next_year}...")
    for m in range(1, extra_months + 1):
        start = datetime(next_year, m, 1)
        end = min(datetime(next_year, m + 1, 1) - timedelta(days=1), 
                  datetime(next_year, 6, 30))
        start_str = start.strftime("%Y-%m-%d")
        end_str = end.strftime("%Y-%m-%d")
        print(f"  {next_year}: {start_str} to {end_str}...")
        df_month = calculate_et_for_period(lat, lon, start_str, end_str, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    if not all_dfs:
        raise Exception("No data fetched successfully")
    
    full_df = pd.concat(all_dfs, ignore_index=True).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date").reset_index(drop=True)

# ET0 calculation functions (unchanged)
def deg2rad(deg):
    return deg * math.pi / 180.0

def day_of_year(date):
    return date.timetuple().tm_yday

def sol_dec(J):
    return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)

def inv_rel_dist_earth_sun(J):
    return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)

def sunset_hour_angle(lat, sol_decl):
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)

def et_rad(lat, sol_decl, sha, ird):
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra

def hargreaves(tmin, tmax, Ra):
    if tmax is None or tmin is None or pd.isna(tmax) or pd.isna(tmin) or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    df = get_climate_data(lat, lon, start_date, end_date, model)
    if df is None:
        return None
        
    lat_rad = deg2rad(lat)
    et_values = []
    
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    
    df["ET0_mm_day"] = et_values
    return df

# Enhanced regime detection
def detect_regime(df):
    df['year'] = df['date'].dt.year
    df['month'] = df['date'].dt.month
    monthly = df.groupby(['year', 'month'])['precip'].sum().reset_index()
    
    annual_totals = monthly.groupby('year')['precip'].sum()
    monthly['annual_total'] = monthly['year'].map(annual_totals)
    
    monthly['is_peak'] = (
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(1).fillna(0)) &
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(-1).fillna(0)) &
        (monthly['precip'] > 0.2 * monthly['annual_total'])
    )
    
    yearly_peaks = monthly.groupby('year')['is_peak'].sum()
    peak_months = monthly[monthly['is_peak']].groupby('year')['month'].apply(list)
    
    regime_dict = {}
    for year in df['year'].unique():
        if year not in yearly_peaks.index:
            regime_dict[year] = 'unimodal'
            continue
        
        n_peaks = yearly_peaks[year]
        if n_peaks == 2:
            regime_dict[year] = 'bimodal'
        elif n_peaks == 1:
            peak_month = peak_months[year][0] if year in peak_months.index else 6
            if peak_month > 6:
                regime_dict[year] = 'year_crossing'
            else:
                regime_dict[year] = 'unimodal'
        else:
            regime_dict[year] = 'erratic'
    
    regime_series = df['year'].map(regime_dict)
    return regime_series

# ADAPTIVE wet confirmation for dry areas
def has_wet_confirmation(precip_data, et0_data, start_idx, min_wet_days=3, annual_rain=800):
    """Adaptive wet confirmation based on annual rainfall"""
    if start_idx + 25 > len(precip_data):  # Slightly longer window
        return False
        
    threshold = 0.5 * et0_data[start_idx:start_idx + 25]
    precip_window = precip_data[start_idx:start_idx + 25]
    
    wet_streak = 0
    for i, (p, t) in enumerate(zip(precip_window, threshold)):
        if p >= t:
            wet_streak += 1
            if wet_streak >= min_wet_days:
                return True
        else:
            wet_streak = 0
            # Adaptive: allow more short dry interruptions in very dry areas
            max_dry_allowed = 3 if annual_rain < 600 else 2
            if i + max_dry_allowed <= len(precip_window):
                if sum(precip_window[i:i+max_dry_allowed] >= threshold[i:i+max_dry_allowed]) >= 1:
                    continue
            break
    
    return False

# NEW: PERHUMID TEST FUNCTION (REVISED)
def is_perhumid_location(annual_rain, df, threshold_rain=1500, 
                          threshold_low_rain_months=40, max_low_rain_months=3, reference_year=None):
    """
    Test for perhumid Af climates where season detection fails (endless rain).
    
    Uses revised criteria:
    1. Annual rainfall > threshold_rain (1500 mm)
    2. Count months with total rainfall < threshold_low_rain_months (40 mm) IN THE REFERENCE YEAR ONLY
    3. This count must be ≤ max_low_rain_months (3)
    4. Annual rainy days > 200 days
    
    Returns:
        tuple: (is_perhumid, num_low_rain_months, rainy_days_yr, monthly_precip)
    """
    # If reference_year not provided, infer it from the main year
    if reference_year is None:
        reference_year = df['date'].dt.year.mode()[0]
    
    precip = df["precip"].fillna(0).to_numpy()
    dates = df["date"]
    
    # Calculate annual rainy days (days with ≥ 1mm) from the reference year only
    ref_year_df = df[df['date'].dt.year == reference_year]
    rainy_days_yr = np.sum(ref_year_df["precip"].fillna(0) >= 1.0)
    
    # Compute monthly rainfall totals
    df_monthly = df.copy()
    df_monthly["year"] = df_monthly["date"].dt.year
    df_monthly["month"] = df_monthly["date"].dt.month
    monthly_precip = df_monthly.groupby(["year", "month"])["precip"].sum()
    
    # Count months with total rainfall < threshold_low_rain_months (default 40 mm)
    # ONLY for the reference year (12 months, not 18)
    ref_year_months = monthly_precip[reference_year]
    num_low_rain_months = np.sum(ref_year_months < threshold_low_rain_months)
    
    # Perhumid if:
    # - High annual rainfall (>1500 mm)
    # - Very few months with low rainfall (≤3 months < 40mm)
    # - High number of rainy days (>200 days/year)
    is_perhumid = (
        annual_rain > threshold_rain and
        num_low_rain_months <= max_low_rain_months and
        rainy_days_yr > 200
    )
    
    return is_perhumid, num_low_rain_months, rainy_days_yr, monthly_precip

# MAIN ADAPTIVE DETECTION FUNCTION (WITH PERHUMID TEST)
def detect_onset_cessation(df):
    """Fully adaptive onset/cessation detection for all African climates"""
    precip = df["precip"].fillna(0).to_numpy()
    et0 = df["ET0_mm_day"].fillna(0).to_numpy()
    dates = df["date"].to_numpy()
    
    # Compute annual rainfall for adaptation (assume single year or take main year)
    main_year = df['date'].dt.year.mode()[0]
    year_df = df[df['date'].dt.year == main_year]
    annual_rain = year_df["precip"].sum()
    
    # NEW: PERHUMID TEST - Stop if too wet, no distinct seasons possible
    is_perhumid, num_low_rain_months, rainy_days, monthly_precip = is_perhumid_location(annual_rain, df, reference_year=main_year)
    if is_perhumid:
        raise ValueError(
            f"This is a perhumid location (annual rain={annual_rain:.0f}mm, "
            f"months with <40mm rainfall={num_low_rain_months}, "
            f"rainy days={rainy_days}). "
            "It is very wet year-round—no real onset/cessation. "
            "Our algorithm cannot work here; it would mislead with endless seasons."
        )
    print(f"✓ Passed humidity test: {annual_rain:.0f}mm/yr, "
          f"low-rain months={num_low_rain_months}, rainy days={rainy_days}")
    
    # ADAPTIVE PARAMETERS based on annual rainfall
    if annual_rain < 600:  # Very dry: Niamey-like Sahel
        min_rainy_days = max(25, int(annual_rain * 0.08))  # ~30-50 days
        min_wet_confirm = 2
        base_cess_days = 18
        regime_multipliers = {'unimodal': 0.9, 'bimodal': 1.1, 'year_crossing': 0.8, 'erratic': 1.0}
    elif annual_rain > 1500:  # Very wet: Kisangani-like equatorial
        min_rainy_days = max(90, int(annual_rain * 0.06))  # Long seasons
        min_wet_confirm = 3
        base_cess_days = 15
        regime_multipliers = {'unimodal': 1.2, 'bimodal': 1.0, 'year_crossing': 1.1, 'erratic': 1.3}
    else:  # Mid-range: Dakar, Kigali, etc.
        min_rainy_days = 45
        min_wet_confirm = 3
        base_cess_days = 22
        regime_multipliers = {'unimodal': 1.0, 'bimodal': 1.15, 'year_crossing': 0.85, 'erratic': 1.0}
    
    print(f"✓ Adaptive params: Annual rain={annual_rain:.0f}mm | Min days={min_rainy_days} | Wet confirm={min_wet_confirm} | Base cess={base_cess_days}")
    
    regime_series = detect_regime(df)
    regime_array = regime_series.fillna('unimodal').to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            # Adaptive anti-false-start
            if not has_wet_confirmation(precip, et0, i, min_wet_confirm, annual_rain):
                i += 1
                continue
            
            onset_date = dates[i]
            onset_regime = regime_array[i]
            regime_mult = regime_multipliers.get(onset_regime, 1.0)
            cess_threshold = int(base_cess_days * regime_mult)
            
            dry_counter = 0
            j = i + 1
            cessation_date = None

            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    if dry_counter >= cess_threshold:
                        cessation_date = dates[j - cess_threshold]
                        break
                else:
                    dry_counter = 0
                j += 1

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_days:
                results.append({
                    "onset": onset_date,
                    "cessation": cessation_date,
                    "length_days": rainy_duration,
                    "regime": onset_regime,
                    "annual_rain_mm": annual_rain,
                    "params_used": f"min_days={min_rainy_days},wet_confirm={min_wet_confirm},cess={cess_threshold}"
                })

            if cessation_date:
                try:
                    idx_after_cess = next(k for k, d in enumerate(dates) if pd.to_datetime(d) == pd.to_datetime(cessation_date))
                    i = idx_after_cess + cess_threshold + 1
                except StopIteration:
                    break
            else:
                break
        else:
            i += 1
    
    return results

print("✓ Enhanced adaptive season detection with PERHUMID TEST loaded!")

# Test cases: Dry (Niamey), Wet (Kisangani), Mid (Kigali)
test_cases = [
    {"coords": (13.521, 2.105), "name": "Niamey-Niger (DRY ~540mm)", "year": 1984},
    {"coords": (0.52, 25.20), "name": "Kisangani-Congo (WET ~1440mm)", "year": 1985},
    {"coords": (-1.969, 30.139), "name": "Kigali-Rwanda (MID bimodal)", "year": 1984},
    {"coords": (-16.468, 34.864), "name": "Ngabu-Malawi", "year": 1984},
    {"coords": (-1.2921, 36.8219), "name": "Nairobi-Kenya", "year": 1984},
    {"coords": (14.69, -17.44), "name": "Dakar-Senegal", "year": 1984},
    {"coords": (6.4167, 3.4167), "name": "Eko Atlantic-Nigeria", "year": 1984},
    {"coords": (6.5244, 3.3792), "name": "Lagos-Nigeria", "year": 1984},
    {"coords": (6.3005, -10.7969), "name": "Monrovia-Liberia", "year": 1984},
    {"coords": (4.0486, 9.7040), "name": "Douala-Cameroon", "year": 1984},
    {"coords": (0.3901, 9.4544), "name": "Libreville-Gabon", "year": 1984},
    {"coords": (0.255436, 6.602781), "name": "São Tomé-São Tomé and Príncipe", "year": 1984},
    {"coords": (5.345317, -4.024429), "name": "Abidjan-Côte d'Ivoire", "year": 1984},
    {"coords": (9.0342, 38.7384), "name": "Addis Ababa-Ethiopia", "year": 1984},
    {"coords": (-25.9689, 32.5696), "name": "Maputo-Mozambique", "year": 1984},
    
]

results_summary = {}
print("\n" + "="*80)
print("TESTING ADAPTIVE DETECTION WITH PERHUMID TEST")
print("="*80)

for test in test_cases:
    print(f"\nProcessing: {test['name']} ({test['year']})")
    print("-" * 60)
    
    latitude, longitude = test["coords"]
    year = test["year"]
    model = "MRI_AGCM3_2_S"

    try:
        df_et = fetch_full_year_plus_cessation(latitude, longitude, year, model, extra_months=6)
        print(f"✓ Retrieved {len(df_et)} days")

        onset_cessation_pairs = detect_onset_cessation(df_et)
        results_summary[test['name']] = onset_cessation_pairs
        
        if not onset_cessation_pairs:
            print("  ⚠ No rainy seasons detected.")
        else:
            for idx, pair in enumerate(onset_cessation_pairs, 1):
                onset_str = pd.to_datetime(pair["onset"]).strftime('%Y-%m-%d')
                cessation_str = pd.to_datetime(pair["cessation"]).strftime('%Y-%m-%d') if pair["cessation"] else f"No cessation (to {df_et['date'].iloc[-1].strftime('%Y-%m-%d')})"
                print(f"  Season {idx}: {onset_str} → {cessation_str} | {pair['length_days']}d | {pair['regime']} | {pair['params_used']}")
                
    except ValueError as e:
        print(f"  🚫 PERHUMID BLOCKED: {str(e)}")
    except Exception as e:
        print(f"  ✗ Error: {str(e)}")

# Detailed plot for Niamey (dry case)
print("\nGenerating Niamey visualization...")
lat_niamey, lon_niamey = 13.521, 2.105
try:
    df_niamey = fetch_full_year_plus_cessation(lat_niamey, lon_niamey, 1984, extra_months=6)
    pairs_niamey = detect_onset_cessation(df_niamey)

    plt.figure(figsize=(16, 8))
    plt.plot(df_niamey["date"], df_niamey["precip"], label="Precipitation (mm)", color="blue", linewidth=1.5)
    plt.plot(df_niamey["date"], df_niamey["ET0_mm_day"]*0.5, label="0.5 × ET0", color="orange", linewidth=1.5)

    colors = ['green', 'red', 'purple']
    for seq, season in enumerate(pairs_niamey):
        onset = pd.to_datetime(season["onset"])
        cess = pd.to_datetime(season["cessation"]) if season["cessation"] else df_niamey["date"].iloc[-1]
        plt.axvspan(onset, cess, color=colors[seq % len(colors)], alpha=0.3, 
                    label=f"Season {seq+1} ({season['regime']})")

    plt.axvline(pd.Timestamp("1984-01-01"), color='gray', linestyle='--', alpha=0.5, label="1984/1985")
    plt.legend(loc='upper right')
    plt.xlabel('Date')
    plt.ylabel('mm/day')
    plt.title("Niamey 1984: Adaptive Detection (Dry Climate Optimized)", fontsize=14)
    plt.grid(True, alpha=0.3)
    plt.tight_layout()
    plt.savefig("Niamey_adaptive_seasons.jpg", dpi=300, bbox_inches='tight')
    print("✓ Saved: Niamey_adaptive_seasons.jpg")
    plt.show()
except Exception as e:
    print(f"Plot error: {e}")

print("\n🎉 PERHUMID-PROTECTED ANALYSIS COMPLETE!")

```


## Final code improved to deal with very humid locations and multiple years period and avoid season overlap. Logic: threshold_rain=1500, threshold_low_rain_months=40, max_low_rain_months=3, Rainy days: >200 days. 31/03/2026


```python
import requests
import pandas as pd
import math
import numpy as np
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')

print("✓ All libraries imported successfully")

def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Fetch daily climate data from Open-Meteo API"""
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    try:
        response = requests.get(url, params=params, timeout=30)
        if response.status_code == 200:
            data = response.json()
            dates = data['daily']['time']
            print(f"Received {len(dates)} days from {start_date} to {end_date}")
            df = pd.DataFrame({
                "date": pd.to_datetime(dates),
                "tmax": data["daily"]["temperature_2m_max"],
                "tmin": data["daily"]["temperature_2m_min"],
                "precip": data["daily"]["precipitation_sum"],
            })
            return df
        else:
            print(f"API error {response.status_code}: {response.text}")
            return None
    except Exception as e:
        print(f"Request failed: {e}")
        return None

def monthly_chunks(year):
    """Generate start/end date pairs for each month in a year"""
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

def fetch_full_year_plus_cessation(lat, lon, year, model="MRI_AGCM3_2_S", extra_months=6):
    """Fetch year + extra months to capture year-crossing cessations"""
    all_dfs = []
    
    # Main year: Jan-Dec
    print(f"Fetching data for {year}...")
    for start, end in monthly_chunks(year):
        print(f"  {year}: {start} to {end}...")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    # Extra months into next year for late cessations
    next_year = year + 1
    print(f"Fetching extra months from {next_year}...")
    for m in range(1, extra_months + 1):
        start = datetime(next_year, m, 1)
        end = min(datetime(next_year, m + 1, 1) - timedelta(days=1), 
                  datetime(next_year, 6, 30))
        start_str = start.strftime("%Y-%m-%d")
        end_str = end.strftime("%Y-%m-%d")
        print(f"  {next_year}: {start_str} to {end_str}...")
        df_month = calculate_et_for_period(lat, lon, start_str, end_str, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    if not all_dfs:
        raise Exception("No data fetched successfully")
    
    full_df = pd.concat(all_dfs, ignore_index=True).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date").reset_index(drop=True)


def fetch_and_analyze_years(lat, lon, start_year, end_year, extra_months=6, model="MRI_AGCM3_2_S"):
    """Fetch independent 1.5-year windows per reference year and detect seasons."""
    results = {}
    for ref_year in range(start_year, end_year + 1):
        print(f"\nAnalyzing ref year {ref_year}")
        try:
            df_window = fetch_full_year_plus_cessation(lat, lon, ref_year, model=model, extra_months=extra_months)
            if df_window is None or df_window.empty:
                print(f"  Retrieved 0 days for {ref_year}")
                results[ref_year] = []
                continue

            print(f"  Retrieved {len(df_window)} days for ref year {ref_year}")
            seasons = detect_onset_cessation(df_window)

            if not seasons:
                print(f"  No seasons detected for {ref_year}")
            else:
                for idx, season in enumerate(seasons, 1):
                    onset = pd.to_datetime(season["onset"]).strftime('%Y-%m-%d')
                    cessation = pd.to_datetime(season["cessation"]).strftime('%Y-%m-%d') if season["cessation"] else f"to {df_window['date'].iloc[-1].strftime('%Y-%m-%d')}"
                    print(f"  Season {idx}: {onset} → {cessation} | {season['regime']} | {season['length_days']}d")
            results[ref_year] = seasons
        except ValueError as e:
            print(f"  ⚠ Perhumid error for {ref_year}: {e}")
            results[ref_year] = []
        except Exception as e:
            print(f"  ✗ Error analyzing {ref_year}: {e}")
            results[ref_year] = []

    temp_results = reassign_spillover_seasons(results, lat=lat, start_year=start_year, end_year=end_year, hemisphere='NH')
    final_results = remove_duplicate_seasons(temp_results)
    return final_results


def reassign_spillover_seasons(results_dict, lat=0, start_year=None, end_year=None, hemisphere='NH'):
    """Reassign seasons by onset year and keep only MAM/OND onsets for equatorial climates."""
    if 10 <= lat <= 20:
        # Sahel bypass: preserve raw Niamey-style season detection
        return results_dict.copy()

    allowed_months = set(range(2, 6)) | set(range(10, 13))

    if start_year is None:
        start_year = min(results_dict.keys()) if results_dict else None
    if end_year is None:
        end_year = max(results_dict.keys()) if results_dict else None

    if start_year is None or end_year is None:
        return {}

    cleaned = {year: [] for year in range(start_year, end_year + 1)}

    for raw_year, seasons in sorted(results_dict.items()):
        for season in seasons or []:
            onset = pd.to_datetime(season['onset'])
            onset_year = onset.year
            onset_month = onset.month
            if onset_year < start_year or onset_year > end_year:
                continue

            if onset_month in allowed_months:
                cleaned[onset_year].append(season)
            else:
                print(f"Dropped {onset_year} off-season: {onset.strftime('%Y-%m-%d')} (month {onset_month})")

    # Preserve chronological order within each year
    for year in cleaned:
        cleaned[year] = sorted(cleaned[year], key=lambda s: pd.to_datetime(s['onset']))

    return cleaned


def remove_duplicate_seasons(refined_results):
    """Remove duplicate seasons within each year based on onset and length similarity."""
    deduped = {}

    for year, seasons in refined_results.items():
        unique = []
        for season in seasons:
            onset = pd.to_datetime(season['onset'])
            length = season.get('length_days', 0)
            duplicate_found = False
            for kept in unique:
                kept_onset = pd.to_datetime(kept['onset'])
                kept_length = kept.get('length_days', 0)
                if abs((onset - kept_onset).days) <= 5 and abs(length - kept_length) <= 3:
                    print(f"Duplicate dropped: {onset.strftime('%Y-%m-%d')} (matches existing)")
                    duplicate_found = True
                    break
            if not duplicate_found:
                unique.append(season)
        deduped[year] = unique

    return deduped

# ET0 calculation functions (unchanged)
def deg2rad(deg):
    return deg * math.pi / 180.0

def day_of_year(date):
    return date.timetuple().tm_yday

def sol_dec(J):
    return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)

def inv_rel_dist_earth_sun(J):
    return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)

def sunset_hour_angle(lat, sol_decl):
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)

def et_rad(lat, sol_decl, sha, ird):
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra

def hargreaves(tmin, tmax, Ra):
    if tmax is None or tmin is None or pd.isna(tmax) or pd.isna(tmin) or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    df = get_climate_data(lat, lon, start_date, end_date, model)
    if df is None:
        return None
        
    lat_rad = deg2rad(lat)
    et_values = []
    
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    
    df["ET0_mm_day"] = et_values
    return df

# Enhanced regime detection
def detect_regime(df):
    df['year'] = df['date'].dt.year
    df['month'] = df['date'].dt.month
    monthly = df.groupby(['year', 'month'])['precip'].sum().reset_index()
    
    annual_totals = monthly.groupby('year')['precip'].sum()
    monthly['annual_total'] = monthly['year'].map(annual_totals)
    
    monthly['is_peak'] = (
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(1).fillna(0)) &
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(-1).fillna(0)) &
        (monthly['precip'] > 0.2 * monthly['annual_total'])
    )
    
    yearly_peaks = monthly.groupby('year')['is_peak'].sum()
    peak_months = monthly[monthly['is_peak']].groupby('year')['month'].apply(list)
    
    regime_dict = {}
    for year in df['year'].unique():
        if year not in yearly_peaks.index:
            regime_dict[year] = 'unimodal'
            continue
        
        n_peaks = yearly_peaks[year]
        if n_peaks == 2:
            regime_dict[year] = 'bimodal'
        elif n_peaks == 1:
            peak_month = peak_months[year][0] if year in peak_months.index else 6
            if peak_month > 6:
                regime_dict[year] = 'year_crossing'
            else:
                regime_dict[year] = 'unimodal'
        else:
            regime_dict[year] = 'erratic'
    
    regime_series = df['year'].map(regime_dict)
    return regime_series

# ADAPTIVE wet confirmation for dry areas
def has_wet_confirmation(precip_data, et0_data, start_idx, min_wet_days=3, annual_rain=800):
    """Adaptive wet confirmation based on annual rainfall"""
    if start_idx + 25 > len(precip_data):  # Slightly longer window
        return False
        
    threshold = 0.5 * et0_data[start_idx:start_idx + 25]
    precip_window = precip_data[start_idx:start_idx + 25]
    
    wet_streak = 0
    for i, (p, t) in enumerate(zip(precip_window, threshold)):
        if p >= t:
            wet_streak += 1
            if wet_streak >= min_wet_days:
                return True
        else:
            wet_streak = 0
            # Adaptive: allow more short dry interruptions in very dry areas
            max_dry_allowed = 3 if annual_rain < 600 else 2
            if i + max_dry_allowed <= len(precip_window):
                if sum(precip_window[i:i+max_dry_allowed] >= threshold[i:i+max_dry_allowed]) >= 1:
                    continue
            break
    
    return False

# NEW: PERHUMID TEST FUNCTION (REVISED)
def is_perhumid_location(annual_rain, df, threshold_rain=1500, 
                          threshold_low_rain_months=40, max_low_rain_months=3, reference_year=None):
    """
    Test for perhumid Af climates where season detection fails (endless rain).
    
    Uses revised criteria:
    1. Annual rainfall > threshold_rain (1500 mm)
    2. Count months with total rainfall < threshold_low_rain_months (40 mm) IN THE REFERENCE YEAR ONLY
    3. This count must be ≤ max_low_rain_months (3)
    4. Annual rainy days > 200 days
    
    Returns:
        tuple: (is_perhumid, num_low_rain_months, rainy_days_yr, monthly_precip)
    """
    # If reference_year not provided, infer it from the main year
    if reference_year is None:
        reference_year = df['date'].dt.year.mode()[0]
    
    precip = df["precip"].fillna(0).to_numpy()
    dates = df["date"]
    
    # Calculate annual rainy days (days with ≥ 1mm) from the reference year only
    ref_year_df = df[df['date'].dt.year == reference_year]
    rainy_days_yr = np.sum(ref_year_df["precip"].fillna(0) >= 1.0)
    
    # Compute monthly rainfall totals
    df_monthly = df.copy()
    df_monthly["year"] = df_monthly["date"].dt.year
    df_monthly["month"] = df_monthly["date"].dt.month
    monthly_precip = df_monthly.groupby(["year", "month"])["precip"].sum()
    
    # Count months with total rainfall < threshold_low_rain_months (default 40 mm)
    # ONLY for the reference year (12 months, not 18)
    ref_year_months = monthly_precip[reference_year]
    num_low_rain_months = np.sum(ref_year_months < threshold_low_rain_months)
    
    # Perhumid if:
    # - High annual rainfall (>1500 mm)
    # - Very few months with low rainfall (≤3 months < 40mm)
    # - High number of rainy days (>200 days/year)
    is_perhumid = (
        annual_rain > threshold_rain and
        num_low_rain_months <= max_low_rain_months and
        rainy_days_yr > 200
    )
    
    return is_perhumid, num_low_rain_months, rainy_days_yr, monthly_precip

# MAIN ADAPTIVE DETECTION FUNCTION (WITH PERHUMID TEST)
def detect_onset_cessation(df):
    """Fully adaptive onset/cessation detection for all African climates"""
    precip = df["precip"].fillna(0).to_numpy()
    et0 = df["ET0_mm_day"].fillna(0).to_numpy()
    dates = df["date"].to_numpy()
    
    # Compute annual rainfall for adaptation (assume single year or take main year)
    main_year = df['date'].dt.year.mode()[0]
    year_df = df[df['date'].dt.year == main_year]
    annual_rain = year_df["precip"].sum()
    
    # NEW: PERHUMID TEST - Stop if too wet, no distinct seasons possible
    is_perhumid, num_low_rain_months, rainy_days, monthly_precip = is_perhumid_location(annual_rain, df, reference_year=main_year)
    if is_perhumid:
        raise ValueError(
            f"This is a perhumid location (annual rain={annual_rain:.0f}mm, "
            f"months with <40mm rainfall={num_low_rain_months}, "
            f"rainy days={rainy_days}). "
            "It is very wet year-round—no real onset/cessation. "
            "Our algorithm cannot work here; it would mislead with endless seasons."
        )
    print(f"✓ Passed humidity test: {annual_rain:.0f}mm/yr, "
          f"low-rain months={num_low_rain_months}, rainy days={rainy_days}")
    
    # ADAPTIVE PARAMETERS based on annual rainfall
    if annual_rain < 600:  # Very dry: Niamey-like Sahel
        min_rainy_days = max(25, int(annual_rain * 0.08))  # ~30-50 days
        min_wet_confirm = 2
        base_cess_days = 18
        regime_multipliers = {'unimodal': 0.9, 'bimodal': 1.1, 'year_crossing': 0.8, 'erratic': 1.0}
    elif annual_rain > 1500:  # Very wet: Kisangani-like equatorial
        min_rainy_days = max(90, int(annual_rain * 0.06))  # Long seasons
        min_wet_confirm = 3
        base_cess_days = 15
        regime_multipliers = {'unimodal': 1.2, 'bimodal': 1.0, 'year_crossing': 1.1, 'erratic': 1.3}
    else:  # Mid-range: Dakar, Kigali, etc.
        min_rainy_days = 45
        min_wet_confirm = 3
        base_cess_days = 22
        regime_multipliers = {'unimodal': 1.0, 'bimodal': 1.15, 'year_crossing': 0.85, 'erratic': 1.0}
    
    print(f"✓ Adaptive params: Annual rain={annual_rain:.0f}mm | Min days={min_rainy_days} | Wet confirm={min_wet_confirm} | Base cess={base_cess_days}")
    
    regime_series = detect_regime(df)
    regime_array = regime_series.fillna('unimodal').to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            # Adaptive anti-false-start
            if not has_wet_confirmation(precip, et0, i, min_wet_confirm, annual_rain):
                i += 1
                continue
            
            onset_date = dates[i]
            onset_regime = regime_array[i]
            regime_mult = regime_multipliers.get(onset_regime, 1.0)
            cess_threshold = int(base_cess_days * regime_mult)
            
            dry_counter = 0
            j = i + 1
            cessation_date = None

            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    if dry_counter >= cess_threshold:
                        cessation_date = dates[j - cess_threshold]
                        break
                else:
                    dry_counter = 0
                j += 1

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_days:
                results.append({
                    "onset": onset_date,
                    "cessation": cessation_date,
                    "length_days": rainy_duration,
                    "regime": onset_regime,
                    "annual_rain_mm": annual_rain,
                    "params_used": f"min_days={min_rainy_days},wet_confirm={min_wet_confirm},cess={cess_threshold}"
                })

            if cessation_date:
                try:
                    idx_after_cess = next(k for k, d in enumerate(dates) if pd.to_datetime(d) == pd.to_datetime(cessation_date))
                    i = idx_after_cess + cess_threshold + 1
                except StopIteration:
                    break
            else:
                break
        else:
            i += 1
    
    return results

print("✓ Enhanced adaptive season detection with PERHUMID TEST loaded!")

# Test cases: Dry (Niamey), Wet (Kisangani), Mid (Kigali)
test_cases = [
    {"coords": (13.521, 2.105), "name": "Niamey-Niger (DRY ~540mm)", "year": 2017},
    {"coords": (0.52, 25.20), "name": "Kisangani-Congo (WET ~1440mm)", "year": 2014},
    {"coords": (-1.969, 30.139), "name": "Kigali-Rwanda (MID bimodal)", "year": 2017},
    {"coords": (-16.468, 34.864), "name": "Ngabu-Malawi", "year": 2017},
    {"coords": (-1.2921, 36.8219), "name": "Nairobi-Kenya", "year": 2017},
    {"coords": (14.69, -17.44), "name": "Dakar-Senegal", "year": 2017},
    {"coords": (6.4167, 3.4167), "name": "Eko Atlantic-Nigeria", "year": 2017},
    {"coords": (6.5244, 3.3792), "name": "Lagos-Nigeria", "year": 2017},
    {"coords": (6.3005, -10.7969), "name": "Monrovia-Liberia", "year": 2017},
    {"coords": (4.0486, 9.7040), "name": "Douala-Cameroon", "year": 2017},
    {"coords": (0.3901, 9.4544), "name": "Libreville-Gabon", "year": 2017},
    {"coords": (0.255436, 6.602781), "name": "São Tomé-São Tomé and Príncipe", "year": 2017},
    {"coords": (5.345317, -4.024429), "name": "Abidjan-Côte d'Ivoire", "year": 2017},
    {"coords": (9.0342, 38.7384), "name": "Addis Ababa-Ethiopia", "year": 2017},
    {"coords": (-25.9689, 32.5696), "name": "Maputo-Mozambique", "year": 2017},
    
]

results_summary = {}
print("\n" + "="*80)
print("TESTING ADAPTIVE DETECTION WITH PERHUMID TEST")
print("="*80)

for test in test_cases:
    print(f"\nProcessing: {test['name']} ({test['year']})")
    print("-" * 60)
    
    latitude, longitude = test["coords"]
    year = test["year"]
    model = "MRI_AGCM3_2_S"

    try:
        df_et = fetch_full_year_plus_cessation(latitude, longitude, year, model, extra_months=6)
        print(f"✓ Retrieved {len(df_et)} days")

        onset_cessation_pairs = detect_onset_cessation(df_et)
        results_summary[test['name']] = onset_cessation_pairs
        
        if not onset_cessation_pairs:
            print("  ⚠ No rainy seasons detected.")
        else:
            for idx, pair in enumerate(onset_cessation_pairs, 1):
                onset_str = pd.to_datetime(pair["onset"]).strftime('%Y-%m-%d')
                cessation_str = pd.to_datetime(pair["cessation"]).strftime('%Y-%m-%d') if pair["cessation"] else f"No cessation (to {df_et['date'].iloc[-1].strftime('%Y-%m-%d')})"
                print(f"  Season {idx}: {onset_str} → {cessation_str} | {pair['length_days']}d | {pair['regime']} | {pair['params_used']}")
                
    except ValueError as e:
        print(f"  🚫 PERHUMID BLOCKED: {str(e)}")
    except Exception as e:
        print(f"  ✗ Error: {str(e)}")

# Detailed plot for Niamey (dry case)
print("\nGenerating Niamey visualization...")
lat_niamey, lon_niamey = 13.521, 2.105
try:
    df_niamey = fetch_full_year_plus_cessation(lat_niamey, lon_niamey, 2017, extra_months=6)
    pairs_niamey = detect_onset_cessation(df_niamey)

    plt.figure(figsize=(16, 8))
    plt.plot(df_niamey["date"], df_niamey["precip"], label="Precipitation (mm)", color="blue", linewidth=1.5)
    plt.plot(df_niamey["date"], df_niamey["ET0_mm_day"]*0.5, label="0.5 × ET0", color="orange", linewidth=1.5)

    colors = ['green', 'red', 'purple']
    for seq, season in enumerate(pairs_niamey):
        onset = pd.to_datetime(season["onset"])
        cess = pd.to_datetime(season["cessation"]) if season["cessation"] else df_niamey["date"].iloc[-1]
        plt.axvspan(onset, cess, color=colors[seq % len(colors)], alpha=0.3, 
                    label=f"Season {seq+1} ({season['regime']})")

    plt.axvline(pd.Timestamp("2017-01-01"), color='gray', linestyle='--', alpha=0.5, label="2017/2018")
    plt.legend(loc='upper right')
    plt.xlabel('Date')
    plt.ylabel('mm/day')
    plt.title("Niamey 2017: Adaptive Detection (Dry Climate Optimized)", fontsize=14)
    plt.grid(True, alpha=0.3)
    plt.tight_layout()
    plt.savefig("Niamey_adaptive_seasons.jpg", dpi=300, bbox_inches='tight')
    print("✓ Saved: Niamey_adaptive_seasons.jpg")
    plt.show()
except Exception as e:
    print(f"Plot error: {e}")

print("\n🎉 PERHUMID-PROTECTED ANALYSIS COMPLETE!")

# Minimal multi-year wrapper/test for Maputo 2017-2018
if __name__ == "__main__":
    # 🧪 ONE-LINE TEST - CHANGE HERE ONLY
    lat, lon, start_year, end_year = -1.969, 30.139, 2017, 2020  # Kigali

    print(f"🌍 Analyzing {lat:.4f}°N, {lon:.4f}°E | {start_year}-{end_year}")
    results = fetch_and_analyze_years(lat, lon, start_year, end_year)

    # 📊 SUMMARY TABLE
    print("\n" + "="*70)
    print("FINAL SEASONS SUMMARY")
    print("="*70)
    for year, seasons in sorted(results.items()):
        print(f"Year {year}: {len(seasons)} season(s)")
        for i, s in enumerate(seasons, 1):
            onset = pd.to_datetime(s['onset']).strftime('%Y-%m-%d')
            cess = pd.to_datetime(s['cessation']).strftime('%Y-%m-%d') if s.get('cessation') else 'open'
            print(f"  Season {i}: {onset} → {cess} | {s['regime']} | {s['length_days']}d")

    # 💾 AUTO-CSV
    rows = []
    for year, seasons in results.items():
        for s in seasons:
            rows.append({
                'Year': year,
                'Onset': s['onset'],
                'Cessation': s.get('cessation', 'open'),
                'Duration_days': s['length_days'],
                'Regime': s['regime']
            })
    if rows:
        df = pd.DataFrame(rows)
        filename = f"seasons_{lat:.4f}_{lon:.4f}_{start_year}_{end_year}.csv"
        df.to_csv(filename, index=False)
        print(f"\n✓ SAVED: {filename}")

    print("\n🎉 Analysis complete!")

```

Output for Kigali 2017-2020

<img width="424" height="212" alt="image" src="https://github.com/user-attachments/assets/f8b3eb5a-1f68-4cf9-8afc-f8652966a9e3" />

# 10/04/2026 In this version i removed only the testing and plotting section. It is the same final version as the previous one of 31/03/2026
```python
import requests
import pandas as pd
import math
import numpy as np
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings('ignore')

print("✓ All libraries imported successfully")

def get_climate_data(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    """Fetch daily climate data from Open-Meteo API"""
    url = "https://climate-api.open-meteo.com/v1/climate"
    params = {
        "latitude": lat,
        "longitude": lon,
        "start_date": start_date,
        "end_date": end_date,
        "models": model,
        "daily": "temperature_2m_max,temperature_2m_min,precipitation_sum",
        "temperature_unit": "celsius",
        "precipitation_unit": "mm",
        "timeformat": "iso8601",
        "timezone": "auto"
    }
    try:
        response = requests.get(url, params=params, timeout=30)
        if response.status_code == 200:
            data = response.json()
            dates = data['daily']['time']
            print(f"Received {len(dates)} days from {start_date} to {end_date}")
            df = pd.DataFrame({
                "date": pd.to_datetime(dates),
                "tmax": data["daily"]["temperature_2m_max"],
                "tmin": data["daily"]["temperature_2m_min"],
                "precip": data["daily"]["precipitation_sum"],
            })
            return df
        else:
            print(f"API error {response.status_code}: {response.text}")
            return None
    except Exception as e:
        print(f"Request failed: {e}")
        return None

def monthly_chunks(year):
    """Generate start/end date pairs for each month in a year"""
    chunks = []
    for m in range(1, 13):
        start = datetime(year, m, 1)
        if m == 12:
            end = datetime(year, 12, 31)
        else:
            end = datetime(year, m + 1, 1) - timedelta(days=1)
        chunks.append((start.strftime("%Y-%m-%d"), end.strftime("%Y-%m-%d")))
    return chunks

def fetch_full_year_plus_cessation(lat, lon, year, model="MRI_AGCM3_2_S", extra_months=6):
    """Fetch year + extra months to capture year-crossing cessations"""
    all_dfs = []
    
    # Main year: Jan-Dec
    print(f"Fetching data for {year}...")
    for start, end in monthly_chunks(year):
        print(f"  {year}: {start} to {end}...")
        df_month = calculate_et_for_period(lat, lon, start, end, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    # Extra months into next year for late cessations
    next_year = year + 1
    print(f"Fetching extra months from {next_year}...")
    for m in range(1, extra_months + 1):
        start = datetime(next_year, m, 1)
        end = min(datetime(next_year, m + 1, 1) - timedelta(days=1), 
                  datetime(next_year, 6, 30))
        start_str = start.strftime("%Y-%m-%d")
        end_str = end.strftime("%Y-%m-%d")
        print(f"  {next_year}: {start_str} to {end_str}...")
        df_month = calculate_et_for_period(lat, lon, start_str, end_str, model)
        if df_month is not None:
            all_dfs.append(df_month)
    
    if not all_dfs:
        raise Exception("No data fetched successfully")
    
    full_df = pd.concat(all_dfs, ignore_index=True).drop_duplicates(subset="date").reset_index(drop=True)
    return full_df.sort_values("date").reset_index(drop=True)


def fetch_and_analyze_years(lat, lon, start_year, end_year, extra_months=6, model="MRI_AGCM3_2_S"):
    """Fetch independent 1.5-year windows per reference year and detect seasons."""
    results = {}
    for ref_year in range(start_year, end_year + 1):
        print(f"\nAnalyzing ref year {ref_year}")
        try:
            df_window = fetch_full_year_plus_cessation(lat, lon, ref_year, model=model, extra_months=extra_months)
            if df_window is None or df_window.empty:
                print(f"  Retrieved 0 days for {ref_year}")
                results[ref_year] = []
                continue

            print(f"  Retrieved {len(df_window)} days for ref year {ref_year}")
            seasons = detect_onset_cessation(df_window)

            if not seasons:
                print(f"  No seasons detected for {ref_year}")
            else:
                for idx, season in enumerate(seasons, 1):
                    onset = pd.to_datetime(season["onset"]).strftime('%Y-%m-%d')
                    cessation = pd.to_datetime(season["cessation"]).strftime('%Y-%m-%d') if season["cessation"] else f"to {df_window['date'].iloc[-1].strftime('%Y-%m-%d')}"
                    print(f"  Season {idx}: {onset} → {cessation} | {season['regime']} | {season['length_days']}d")
            results[ref_year] = seasons
        except ValueError as e:
            print(f"  ⚠ Perhumid error for {ref_year}: {e}")
            results[ref_year] = []
        except Exception as e:
            print(f"  ✗ Error analyzing {ref_year}: {e}")
            results[ref_year] = []

    temp_results = reassign_spillover_seasons(results, lat=lat, start_year=start_year, end_year=end_year, hemisphere='NH')
    final_results = remove_duplicate_seasons(temp_results)
    return final_results


def reassign_spillover_seasons(results_dict, lat=0, start_year=None, end_year=None, hemisphere='NH'):
    """Reassign seasons by onset year and keep only MAM/OND onsets for equatorial climates."""
    if 10 <= lat <= 20:
        # Sahel bypass: preserve raw Niamey-style season detection
        return results_dict.copy()

    allowed_months = set(range(2, 6)) | set(range(10, 13))

    if start_year is None:
        start_year = min(results_dict.keys()) if results_dict else None
    if end_year is None:
        end_year = max(results_dict.keys()) if results_dict else None

    if start_year is None or end_year is None:
        return {}

    cleaned = {year: [] for year in range(start_year, end_year + 1)}

    for raw_year, seasons in sorted(results_dict.items()):
        for season in seasons or []:
            onset = pd.to_datetime(season['onset'])
            onset_year = onset.year
            onset_month = onset.month
            if onset_year < start_year or onset_year > end_year:
                continue

            if onset_month in allowed_months:
                cleaned[onset_year].append(season)
            else:
                print(f"Dropped {onset_year} off-season: {onset.strftime('%Y-%m-%d')} (month {onset_month})")

    # Preserve chronological order within each year
    for year in cleaned:
        cleaned[year] = sorted(cleaned[year], key=lambda s: pd.to_datetime(s['onset']))

    return cleaned


def remove_duplicate_seasons(refined_results):
    """Remove duplicate seasons within each year based on onset and length similarity."""
    deduped = {}

    for year, seasons in refined_results.items():
        unique = []
        for season in seasons:
            onset = pd.to_datetime(season['onset'])
            length = season.get('length_days', 0)
            duplicate_found = False
            for kept in unique:
                kept_onset = pd.to_datetime(kept['onset'])
                kept_length = kept.get('length_days', 0)
                if abs((onset - kept_onset).days) <= 5 and abs(length - kept_length) <= 3:
                    print(f"Duplicate dropped: {onset.strftime('%Y-%m-%d')} (matches existing)")
                    duplicate_found = True
                    break
            if not duplicate_found:
                unique.append(season)
        deduped[year] = unique

    return deduped

# ET0 calculation functions (unchanged)
def deg2rad(deg):
    return deg * math.pi / 180.0

def day_of_year(date):
    return date.timetuple().tm_yday

def sol_dec(J):
    return 0.409 * math.sin((2 * math.pi / 365) * J - 1.39)

def inv_rel_dist_earth_sun(J):
    return 1 + 0.033 * math.cos((2 * math.pi / 365) * J)

def sunset_hour_angle(lat, sol_decl):
    val = -math.tan(lat) * math.tan(sol_decl)
    val = max(min(val, 1), -1)
    return math.acos(val)

def et_rad(lat, sol_decl, sha, ird):
    Gsc = 0.0820
    ra = ((24 * 60) / math.pi) * Gsc * ird * (
        sha * math.sin(lat) * math.sin(sol_decl) + 
        math.cos(lat) * math.cos(sol_decl) * math.sin(sha)
    )
    return ra

def hargreaves(tmin, tmax, Ra):
    if tmax is None or tmin is None or pd.isna(tmax) or pd.isna(tmin) or tmax < tmin:
        return None
    Tmean = (tmax + tmin) / 2
    return 0.0023 * math.sqrt(tmax - tmin) * (Tmean + 17.8) * Ra

def calculate_et_for_period(lat, lon, start_date, end_date, model="MRI_AGCM3_2_S"):
    df = get_climate_data(lat, lon, start_date, end_date, model)
    if df is None:
        return None
        
    lat_rad = deg2rad(lat)
    et_values = []
    
    for _, row in df.iterrows():
        J = day_of_year(row["date"].to_pydatetime())
        sol_decl = sol_dec(J)
        ird = inv_rel_dist_earth_sun(J)
        sha = sunset_hour_angle(lat_rad, sol_decl)
        Ra = et_rad(lat_rad, sol_decl, sha, ird)
        et0 = hargreaves(row["tmin"], row["tmax"], Ra)
        et_values.append(et0)
    
    df["ET0_mm_day"] = et_values
    return df

# Enhanced regime detection
def detect_regime(df):
    df['year'] = df['date'].dt.year
    df['month'] = df['date'].dt.month
    monthly = df.groupby(['year', 'month'])['precip'].sum().reset_index()
    
    annual_totals = monthly.groupby('year')['precip'].sum()
    monthly['annual_total'] = monthly['year'].map(annual_totals)
    
    monthly['is_peak'] = (
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(1).fillna(0)) &
        (monthly['precip'] > 1.2 * monthly.groupby('year')['precip'].shift(-1).fillna(0)) &
        (monthly['precip'] > 0.2 * monthly['annual_total'])
    )
    
    yearly_peaks = monthly.groupby('year')['is_peak'].sum()
    peak_months = monthly[monthly['is_peak']].groupby('year')['month'].apply(list)
    
    regime_dict = {}
    for year in df['year'].unique():
        if year not in yearly_peaks.index:
            regime_dict[year] = 'unimodal'
            continue
        
        n_peaks = yearly_peaks[year]
        if n_peaks == 2:
            regime_dict[year] = 'bimodal'
        elif n_peaks == 1:
            peak_month = peak_months[year][0] if year in peak_months.index else 6
            if peak_month > 6:
                regime_dict[year] = 'year_crossing'
            else:
                regime_dict[year] = 'unimodal'
        else:
            regime_dict[year] = 'erratic'
    
    regime_series = df['year'].map(regime_dict)
    return regime_series

# ADAPTIVE wet confirmation for dry areas
def has_wet_confirmation(precip_data, et0_data, start_idx, min_wet_days=3, annual_rain=800):
    """Adaptive wet confirmation based on annual rainfall"""
    if start_idx + 25 > len(precip_data):  # Slightly longer window
        return False
        
    threshold = 0.5 * et0_data[start_idx:start_idx + 25]
    precip_window = precip_data[start_idx:start_idx + 25]
    
    wet_streak = 0
    for i, (p, t) in enumerate(zip(precip_window, threshold)):
        if p >= t:
            wet_streak += 1
            if wet_streak >= min_wet_days:
                return True
        else:
            wet_streak = 0
            # Adaptive: allow more short dry interruptions in very dry areas
            max_dry_allowed = 3 if annual_rain < 600 else 2
            if i + max_dry_allowed <= len(precip_window):
                if sum(precip_window[i:i+max_dry_allowed] >= threshold[i:i+max_dry_allowed]) >= 1:
                    continue
            break
    
    return False

# NEW: PERHUMID TEST FUNCTION (REVISED)
def is_perhumid_location(annual_rain, df, threshold_rain=1500, 
                          threshold_low_rain_months=40, max_low_rain_months=3, reference_year=None):
    """
    Test for perhumid Af climates where season detection fails (endless rain).
    
    Uses revised criteria:
    1. Annual rainfall > threshold_rain (1500 mm)
    2. Count months with total rainfall < threshold_low_rain_months (40 mm) IN THE REFERENCE YEAR ONLY
    3. This count must be ≤ max_low_rain_months (3)
    4. Annual rainy days > 200 days
    
    Returns:
        tuple: (is_perhumid, num_low_rain_months, rainy_days_yr, monthly_precip)
    """
    # If reference_year not provided, infer it from the main year
    if reference_year is None:
        reference_year = df['date'].dt.year.mode()[0]
    
    precip = df["precip"].fillna(0).to_numpy()
    dates = df["date"]
    
    # Calculate annual rainy days (days with ≥ 1mm) from the reference year only
    ref_year_df = df[df['date'].dt.year == reference_year]
    rainy_days_yr = np.sum(ref_year_df["precip"].fillna(0) >= 1.0)
    
    # Compute monthly rainfall totals
    df_monthly = df.copy()
    df_monthly["year"] = df_monthly["date"].dt.year
    df_monthly["month"] = df_monthly["date"].dt.month
    monthly_precip = df_monthly.groupby(["year", "month"])["precip"].sum()
    
    # Count months with total rainfall < threshold_low_rain_months (default 40 mm)
    # ONLY for the reference year (12 months, not 18)
    ref_year_months = monthly_precip[reference_year]
    num_low_rain_months = np.sum(ref_year_months < threshold_low_rain_months)
    
    # Perhumid if:
    # - High annual rainfall (>1500 mm)
    # - Very few months with low rainfall (≤3 months < 40mm)
    # - High number of rainy days (>200 days/year)
    is_perhumid = (
        annual_rain > threshold_rain and
        num_low_rain_months <= max_low_rain_months and
        rainy_days_yr > 200
    )
    
    return is_perhumid, num_low_rain_months, rainy_days_yr, monthly_precip

# MAIN ADAPTIVE DETECTION FUNCTION (WITH PERHUMID TEST)
def detect_onset_cessation(df):
    """Fully adaptive onset/cessation detection for all African climates"""
    precip = df["precip"].fillna(0).to_numpy()
    et0 = df["ET0_mm_day"].fillna(0).to_numpy()
    dates = df["date"].to_numpy()
    
    # Compute annual rainfall for adaptation (assume single year or take main year)
    main_year = df['date'].dt.year.mode()[0]
    year_df = df[df['date'].dt.year == main_year]
    annual_rain = year_df["precip"].sum()
    
    # NEW: PERHUMID TEST - Stop if too wet, no distinct seasons possible
    is_perhumid, num_low_rain_months, rainy_days, monthly_precip = is_perhumid_location(annual_rain, df, reference_year=main_year)
    if is_perhumid:
        raise ValueError(
            f"This is a perhumid location (annual rain={annual_rain:.0f}mm, "
            f"months with <40mm rainfall={num_low_rain_months}, "
            f"rainy days={rainy_days}). "
            "It is very wet year-round—no real onset/cessation. "
            "Our algorithm cannot work here; it would mislead with endless seasons."
        )
    print(f"✓ Passed humidity test: {annual_rain:.0f}mm/yr, "
          f"low-rain months={num_low_rain_months}, rainy days={rainy_days}")
    
    # ADAPTIVE PARAMETERS based on annual rainfall
    if annual_rain < 600:  # Very dry: Niamey-like Sahel
        min_rainy_days = max(25, int(annual_rain * 0.08))  # ~30-50 days
        min_wet_confirm = 2
        base_cess_days = 18
        regime_multipliers = {'unimodal': 0.9, 'bimodal': 1.1, 'year_crossing': 0.8, 'erratic': 1.0}
    elif annual_rain > 1500:  # Very wet: Kisangani-like equatorial
        min_rainy_days = max(90, int(annual_rain * 0.06))  # Long seasons
        min_wet_confirm = 3
        base_cess_days = 15
        regime_multipliers = {'unimodal': 1.2, 'bimodal': 1.0, 'year_crossing': 1.1, 'erratic': 1.3}
    else:  # Mid-range: Dakar, Kigali, etc.
        min_rainy_days = 45
        min_wet_confirm = 3
        base_cess_days = 22
        regime_multipliers = {'unimodal': 1.0, 'bimodal': 1.15, 'year_crossing': 0.85, 'erratic': 1.0}
    
    print(f"✓ Adaptive params: Annual rain={annual_rain:.0f}mm | Min days={min_rainy_days} | Wet confirm={min_wet_confirm} | Base cess={base_cess_days}")
    
    regime_series = detect_regime(df)
    regime_array = regime_series.fillna('unimodal').to_numpy()

    threshold = 0.5 * et0
    rainy_flags = precip >= threshold

    results = []
    i = 0
    n = len(df)

    while i < n:
        if rainy_flags[i]:
            # Adaptive anti-false-start
            if not has_wet_confirmation(precip, et0, i, min_wet_confirm, annual_rain):
                i += 1
                continue
            
            onset_date = dates[i]
            onset_regime = regime_array[i]
            regime_mult = regime_multipliers.get(onset_regime, 1.0)
            cess_threshold = int(base_cess_days * regime_mult)
            
            dry_counter = 0
            j = i + 1
            cessation_date = None

            while j < n:
                if not rainy_flags[j]:
                    dry_counter += 1
                    if dry_counter >= cess_threshold:
                        cessation_date = dates[j - cess_threshold]
                        break
                else:
                    dry_counter = 0
                j += 1

            end_for_duration = cessation_date if cessation_date else dates[-1]
            rainy_duration = (pd.to_datetime(end_for_duration) - pd.to_datetime(onset_date)).days + 1

            if rainy_duration >= min_rainy_days:
                results.append({
                    "onset": onset_date,
                    "cessation": cessation_date,
                    "length_days": rainy_duration,
                    "regime": onset_regime,
                    "annual_rain_mm": annual_rain,
                    "params_used": f"min_days={min_rainy_days},wet_confirm={min_wet_confirm},cess={cess_threshold}"
                })

            if cessation_date:
                try:
                    idx_after_cess = next(k for k, d in enumerate(dates) if pd.to_datetime(d) == pd.to_datetime(cessation_date))
                    i = idx_after_cess + cess_threshold + 1
                except StopIteration:
                    break
            else:
                break
        else:
            i += 1
    
    return results

print("✓ Enhanced adaptive season detection with PERHUMID TEST loaded!")


# Minimal multi-year wrapper/test 
if __name__ == "__main__":
    # 🧪 ONE-LINE TEST - CHANGE HERE ONLY
    lat, lon, start_year, end_year = -1.969, 30.139, 2010, 2020  # Kigali

    print(f"🌍 Analyzing {lat:.4f}°N, {lon:.4f}°E | {start_year}-{end_year}")
    results = fetch_and_analyze_years(lat, lon, start_year, end_year)

    # 📊 SUMMARY TABLE
    print("\n" + "="*70)
    print("FINAL SEASONS SUMMARY")
    print("="*70)
    for year, seasons in sorted(results.items()):
        print(f"Year {year}: {len(seasons)} season(s)")
        for i, s in enumerate(seasons, 1):
            onset = pd.to_datetime(s['onset']).strftime('%Y-%m-%d')
            cess = pd.to_datetime(s['cessation']).strftime('%Y-%m-%d') if s.get('cessation') else 'open'
            print(f"  Season {i}: {onset} → {cess} | {s['regime']} | {s['length_days']}d")

    
    print("\n🎉 Analysis complete!")

```

