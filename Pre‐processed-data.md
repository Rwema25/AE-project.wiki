
# For Daily Water Balance 

This document explains the water balance calculation code used for estimating daily soil water availability and the Number of Soil Water Stress Days (NDWS). It breaks down the inputs, constants, functions, and formulas and illustrates how they connect.

---

## 1. Overview

The process calculates daily maximum potential evapotranspiration (ETmax) based on climate data, updates soil water availability using rainfall and evaporation demand, computes the ratio of actual to potential evapotranspiration (ERATIO), and finally counts the number of water stress days (NDWS) for spatial raster data over Africa.

---

## 2. Inputs 

| Variable           | Description                                | Source/Value                                  |
|--------------------|--------------------------------------------|-----------------------------------------------|
| `srad`             | Solar radiation (MJ/m²/day)                 | Raster input                                  |
| `tmin`, `tmean`, `tmax` | Daily min, mean, max temperature (°C)         | Raster input                                  |
| `soilcp`            | Soil water holding capacity (mm)            | Soil raster input                             |
| `soilsat`           | Soil saturation capacity (mm)                | Soil raster input                             |
| `AVAIL`             | Available soil water from previous day (mm) | Raster updated daily                          |


### Constants used in the function:

| Constant      | Value     | Description                                              |
|---------------|-----------|----------------------------------------------------------|
| `albedo`      | 0.2       | Fraction of solar radiation reflected by surface         |
| `vpd_cte`     | 0.7       | Empirical adjustment constant for VPD                     |
| `a` (`a_eslope`)| 611.2    | Constant in saturation vapor pressure slope formula       |
| `b` (`b_eslope`)| 17.67    | Constant in saturation vapor pressure exponential term    |
| `c` (`c_eslope`)| 243.5    | Constant in denominator of saturation vapor pressure formula |
| `pt_const`    | 1.26      | Priestley-Taylor constant for wet surface evaporation     |
| `pt_fact`     | 1         | Adjustment factor for Priestley-Taylor coefficient        |
| `vpd_ref`     | 1         | Reference value for VPD scaling                            |
| `psycho`      | 62        | Psychrometric constant (kPa/°C)                           |
| `rho_w`       | 997       | Density of water (kg/m³)                                   |
| `rlat_ht`     | 2.26E6    | Latent heat of vaporization of water (J/kg)               |

---

## 3. Key Formulas and Functions

### 3.1 Potential Evapotranspiration (ETmax) Calculation — `peest2`

The function `peest2` calculates potential evapotranspiration (ETmax) using an adapted **Priestley-Taylor** equation with vapor pressure deficit (VPD) adjustment and raster input data.

---

**Formula for ETmax:**

$$
ET_{\max} = pt_{\text{coef}} \times R_n \times \frac{\Delta}{\Delta + \gamma} \times \text{conversion factor}
$$

where:

- $\( pt_{\text{coef}} \)$ is the Priestley-Taylor coefficient adjusted for vapor pressure deficit (VPD):

$$
pt_{\text{coef}} = 1 + \bigl(pt_{\text{fact}} \times pt_{\text{const}} - 1 \bigr) \times \frac{VPD}{VPD_{\text{ref}}}
$$

- $\( R_n \)$ is **net radiation** available for evapotranspiration:  

$$
R_n = (1 - \text{albedo}) \times srad
$$

- $\( \Delta \)$ is the **slope of the saturation vapor pressure curve** at mean air temperature \( T_{\text{mean}} \):

$$
\Delta = \frac{a \times b \times c \times e^{\frac{b \times T_{\text{mean}}}{T_{\text{mean}} + c}}}{(T_{\text{mean}} + c)^2}
$$

- $\( \gamma \)$ is the **psychrometric constant**.

- Conversion factor translates energy flux into millimeters of evaporated water considering physical constants.

---

**Calculating saturation vapor pressure $\( e_s(T) \)$:**

$$
e_s(T) = 0.61120 \times \exp \left(\frac{17.67 \times T}{T + 243.5}\right)
$$

Where $\(T\)$ is temperature in °C.

---

**Calculating vapor pressure deficit (VPD):**

$$
VPD = vpd_{\text{cte}} \times \bigl(e_s(T_{\max}) - e_s(T_{\min})\bigr)
$$

- $\(vpd_{\text{cte}}\)$ is an empirical constant for scaling VPD (set to 0.7).

---
### 3.2 Soil Water Balance Update — `eabyep_calc`

This function updates the **soil water availability**, $\( A(t) \)$, on a daily basis by accounting for rainfall input, evapotranspiration demand, and soil water holding capacity.

---

**Step 1: Calculate actual-to-potential evapotranspiration ratio (ERATIO)**

$$
ERATIO = \min \left(1, \frac{\max\left(1, \frac{A}{S_{\text{cap}}} \times 100 \right)}{97 - 3.868 \sqrt{S_{\text{cap}}}} \right)
$$

- Ensures the percentage of available soil water relative to soil capacity is within bounds.  
- Controls how much of the potential evapotranspiration is realized, limiting ET when soil water is scarce.

---

**Step 2: Calculate daily water demand (actual evapotranspiration):**

$$
Demand = ERATIO \times ET_{\max}
$$

- $\( ET_{\max} \)$ is the potential evapotranspiration for the day (from `peest2`).  
- $\( Demand \)$ is the actual water use by plants, moderated by soil water availability.

---

**Step 3: Update soil water availability for day \(t\):**

$$
A(t) = \min \left(S_{\text{cap}}, \max \left(0, A(t-1) + P - Demand \right) \right)
$$

- $\(A(t-1)\)$: soil water availability on previous day.  
- $\(P\)$: rainfall input (mm) for the day.  
- Ensures soil water availability never exceeds soil capacity or drops below zero.

---

### Explanation of Variables

| Variable         | Description                                     |
|------------------|------------------------------------------------|
| $\(P\)$            | Daily rainfall input (mm)                       |
| $\(A(t)\)$         | Soil water availability on day $\(t\)$ (mm)     |
| $\(A(t-1)\)$       | Soil water availability from previous day (mm)|
| $\(S_{\text{cap}}\)$ | Maximum soil water holding capacity (mm)       |
| $\(ERATIO\)$       | Actual to potential evapotranspiration ratio (dimensionless) |
| $\(Demand\)$       | Actual daily evapotranspiration (mm)           |
| $\(ET_{\max}\)$    | Potential daily evapotranspiration (mm)        |

---
