## SPEI
To calculate `SPEI` we need the following data:

**Types of Data need(Monthly time series)**
- Precipitation
- Tmin and Tmax
- Latitude
 
**To be calculated:**
- Reference Potential Evapotranspiration (PET) using (Hargreaves, Thornthwaite, …)
- Climate water balance (CWBAL)

**Package  need in Rstudio**
- library(SPEI)



Here are the code i used to calculate SPEI in RStudio using ``
```r
library('SPEI')
library(ggplot2)

Kanogo <- read.csv('Kanogo_Site.csv', header = T)

Kanogo$PET <- hargreaves(Tmin = Kanogo$Tmin, Tmax = Kanogo$Tmax, lat = 12.05) #Potential Evapotranspiration
CWBAL <- Kanogo$PREC - Kanogo$PET #Climate water balance
spei3 <- spei(CWBAL, 3)

# The SPEI time object is numeric: 1, 2, 3, ... (months from Jan 1975)
time_numeric <- time(spei3$fitted)

# Convert to actual year (decimal year format)
# Jan 1975 = year 1975.0, Feb 1975 = 1975.083, Mar 1975 = 1975.167, etc.
df_spei3 <- data.frame(
  Year = 1975 + (time_numeric - 1) / 12,  # Convert months to decimal years
  SPEI_3months = spei3$fitted
)

# Add a color column based on whether SPEI is positive or negative
df_spei3$Color <- ifelse(df_spei3$SPEI_3months >= 0, "Positive", "Negative")

# Plot with ggplot2 - red for negative, blue for positive
ggplot(data = df_spei3, aes(x = Year, y = SPEI_3months, fill = Color)) +
  geom_bar(stat = "identity") +
  scale_fill_manual(
    values = c("Negative" = "red", "Positive" = "blue"),
    labels = c("Negative" = "< 0 (Drought)", "Positive" = "> 0 (Wet)")
  ) +
  scale_x_continuous(
    breaks = seq(1975, 2025, by = 5),  # Show labels every 5 years
    labels = seq(1975, 2025, by = 5)
  ) +
  xlab("Year") +
  ylab("SPEI Value") +
  ggtitle("Kano site SPEI-3") +
  theme_minimal() +
  theme(
    plot.title = element_text(size = 14, face = "bold"),
    axis.text.x = element_text(size = 10, angle = 0),
    legend.title = element_blank()
  )
```
Output:
<img width="960" height="488" alt="SPEI_3" src="https://github.com/user-attachments/assets/eb07bdb3-1647-4184-941e-f0f1e832fc89" />
<img width="960" height="488" alt="SPEI_6" src="https://github.com/user-attachments/assets/eeba50d5-d2fe-46e7-9269-c1879296e2bd" />

### Below is the classes of SPEI and SPI values 
<img width="168" height="123" alt="image" src="https://github.com/user-attachments/assets/5ea012d8-e0f4-4d95-af98-d1ab91e7c817" />

## SPI

For `SPI` we only use precipitation.
```r
library('SPEI')
library(ggplot2)

Kanogo <- read.csv('Kanogo_Site.csv', header = T)

spi_3 <- spi(Kanogo$PREC,3)

# The SPEI time object is numeric: 1, 2, 3, ... (months from Jan 1975)
time_numeric <- time(spi_3$fitted)

# Convert to actual year (decimal year format)
# Jan 1975 = year 1975.0, Feb 1975 = 1975.083, Mar 1975 = 1975.167, etc.
df_spi3 <- data.frame(
  Year = 1975 + (time_numeric - 1) / 12,  # Convert months to decimal years
  SPI_3months = spi_3$fitted
)

# Add a color column based on whether SPEI is positive or negative
df_spi3$Color <- ifelse(df_spi3$SPI_3months >= 0, "Positive", "Negative")

# Plot with ggplot2 - red for negative, blue for positive
ggplot(data = df_spi3, aes(x = Year, y = SPI_3months, fill = Color)) +
  geom_bar(stat = "identity") +
  scale_fill_manual(
    values = c("Negative" = "red", "Positive" = "blue"),
    labels = c("Negative" = "< 0 (Drought)", "Positive" = "> 0 (Wet)")
  ) +
  scale_x_continuous(
    breaks = seq(1975, 2025, by = 5),  # Show labels every 5 years
    labels = seq(1975, 2025, by = 5)
  ) +
  xlab("Year") +
  ylab("SPI Value") +
  ggtitle("Kano site SPI-3") +
  theme_minimal() +
  theme(
    plot.title = element_text(size = 14, face = "bold"),
    axis.text.x = element_text(size = 10, angle = 0),
    legend.title = element_blank()
  )
```

Output:
<img width="960" height="488" alt="SPI_3" src="https://github.com/user-attachments/assets/384ea6eb-43d9-4b53-a87b-644e3ce2ce3c" />

**References**
- S.M. Vicente-Serrano, S. Beguería, J.I. López-Moreno. 2010. A Multi-scalar drought index sensitive to global warming: The Standardized Precipitation Evapotranspiration Index – SPEI. Journal of Climate 23: 1696, DOI: 10.1175/2009JCLI2909.1.

- S. Beguería, S.M Vicente-Serrano, F. Reig, B. Latorre. 2014. Standardized precipitation evapotranspiration index (SPEI) revisited: parameter fitting, evapotranspiration models, tools, datasets and drought monitoring. International Journal of Climatology 34(10): 3001-3023.
