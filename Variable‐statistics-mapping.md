# Season Rainfall

Summary of season characteristics we need to know for each season regarding the key season’s components and variables such as rainfall and temperature. We provide summary statistics for those variables and specify the functions required to analyze them. 

| Current/Observed         | Description                                                             | Short name | Statistics                                                         | Formula/Function                        | Codes   | Associated Hazards |
|-------------------------|-------------------------------------------------------------------------|------------|--------------------------------------------------------------------|------------------------------------------|---------|-------------------|
| Onset Day          | Moisture supply ≥ 0.5 ET marks start                                    | OD         |                                                                    |                                          |         |                   |
| Cessation Day       | Moisture supply falls below 0.5 ET                                      | CD         |                                                                    |                                          |         |                   |
| Season Length      | The difference between the cessation date and the onset date of the rainy season | SL  |                                                                    |                                          |         |                   |
| Rainy Days        | A day with rainfall ≥ 1 mm between OD and CD                            | RD         | - Total number of days with rainfall ≥ 1 mm<br>- Day with maximum rainfall<br>- Wet spell |                                          |         | NDWS, NDWL<br>Waterlogging |
| Rainfall Amount    | Available rainfall by considering all RD between OD and CD              | RA         | - Total rainfall by considering all RD between OD and CD           | Sum function                             |         |                   |
| Dry Day             | A day with rainfall < 1 mm                                              | DD         | Total number of days with rainfall < 1 mm                          |                                          |         | NDD               |

---

## Long-term mean (LTM)

| Current/Observed         | Description | Short name | Statistics | Formula/Function | Codes | Associated Hazards |
|-------------------------|-------------|------------|------------|------------------|-------|--------------------|
| Onset Day          |             |      OD       |            |                  |       |                    |
| Cessation Day       |             |     CD       |            |                  |       |                    |
| Season Length       |             |      SL      |            |                  |       |                    |
| Rainfall Amount     |             |      RA      |            |                  |       |                    |


# Temperature

| Current/Observed         | Description                                                    | Short name | Statistics | Formula/Function     | Codes              | Associated Hazards      |
|-------------------------|----------------------------------------------------------------|------------|------------|---------------------|--------------------|------------------------|
| Temperature      |                                                                | T          |            | (Tmax + Tmin)/2     |                    |                        |
| Maximum Temperature  |                                                            | Tmax       | Average    |                     | THI, HI, Tx> ..    |                        |
| Minimum Temperature  |                                                           | Tmin       | Average    |                     |                    |                        |
| Extreme Temperature Day  | A day with temperature ≥ specified threshold between OD and CD | ETD   |            |                     |                    |                        |

---

## Long-term mean (LTM)

| Current/Observed         | Description | Short name | Statistics | Formula/Function | Codes | Associated Hazards |
|-------------------------|-------------|------------|------------|------------------|-------|--------------------|
| Temperature         |             |     T        |            |                  |       |                    |
| Maximum Temperature  |          |      Tmax      |            |                  |       |                    |
| Minimum Temperature  |          |     Tmin       |            |                  |       |                    |
```

