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
|                     | Aswan, Egypt            | 24.0900    | 32.9000     | Hot desert climate with minimal precipitation.                                          |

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
