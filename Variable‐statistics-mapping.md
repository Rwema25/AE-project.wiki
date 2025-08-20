# Season Rainfall

Summary of season characteristics we need to know for each season regarding the key season’s components and variables such as rainfall and temperature. We provide summary statistics for those variables and specify the functions required to analyze them. 

| Current/Observed         | Description                                                             | Short name | Statistics                                                         | Formula/Function                        | Codes   | Associated Hazards |
|-------------------------|-------------------------------------------------------------------------|------------|--------------------------------------------------------------------|------------------------------------------|---------|-------------------|
| Onset Day (OD)          | Moisture supply ≥ 0.5 ET marks start                                    | OD         |                                                                    |                                          |         |                   |
| Cessation Day (CD)      | Moisture supply falls below 0.5 ET                                      | CD         |                                                                    |                                          |         |                   |
| Season Length (SL)      | The difference between the cessation date and the onset date of the rainy season | SL  |                                                                    |                                          |         |                   |
| Rainy Days (RD)         | A day with rainfall ≥ 1 mm between OD and CD                            | RD         | - Total number of days with rainfall ≥ 1 mm<br>- Day with maximum rainfall<br>- Wet spell |                                          |         | NDWS, NDWL<br>Waterlogging |
| Rainfall Amount (RA)    | Available rainfall by considering all RD between OD and CD              | RA         | - Total rainfall by considering all RD between OD and CD           | Sum function                             |         |                   |
| Dry Day (DD)            | A day with rainfall < 1 mm                                              | DD         | Total number of days with rainfall < 1 mm                          |                                          |         | NDD               |
| Extreme Rainy Day (ERD) | A day with rainfall ≥ specified threshold between OD and CD             | ERD        |                                                                    |                                          |         |                   |

---

## Long-term mean (LTM)

| Current/Observed         | Description | Short name | Statistics | Formula/Function | Codes | Associated Hazards |
|-------------------------|-------------|------------|------------|------------------|-------|--------------------|
| Onset Day (OD)          |             |            |            |                  |       |                    |
| Cessation Day (CD)      |             |            |            |                  |       |                    |
| Season Length (SL)      |             |            |            |                  |       |                    |
| Rainfall Amount (RA)    |             |            |            |                  |       |                    |


# Temperature

| Current/Observed         | Description                                                    | Short name | Statistics | Formula/Function     | Codes              | Associated Hazards      |
|-------------------------|----------------------------------------------------------------|------------|------------|---------------------|--------------------|------------------------|
| Onset Day (OD)          | xxx                                                            | OD         |            |                     |                    |                        |
| Cessation Day (CD)      | xxx                                                            | CD         |            |                     |                    |                        |
| Temperature (T)         |                                                                | T          |            | (Tmax + Tmin)/2     |                    |                        |
| Maximum Temperature (Tmax) |                                                            | Tmax       | Average    |                     | THI, HI, Tx> ..    |                        |
| Minimum Temperature (Tmin) |                                                           | Tmin       | Average    |                     |                    |                        |
| Extreme Temperature Day (ETD) | A day with temperature ≥ specified threshold between OD and CD | ETD   |            |                     |                    |                        |

---

## Long-term mean (LTM)

| Current/Observed         | Description | Short name | Statistics | Formula/Function | Codes | Associated Hazards |
|-------------------------|-------------|------------|------------|------------------|-------|--------------------|
| Temperature (T)         |             |            |            |                  |       |                    |
| Maximum Temperature (Tmax) |          |            |            |                  |       |                    |
| Minimum Temperature (Tmin) |          |            |            |                  |       |                    |
```

