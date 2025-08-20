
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

### Stepwise calculation in code:

This code was used in the adaptation atlas and can be accessed here [Link](https://github.com/AdaptationAtlas/hazards/blob/main/R/04_indices/fast_calc_NDWS.R)
```r
## Number of soil water stress days (NDWS)
## By: H. Achicanoy & A. Mendez
## April, 2025

# R options
args <- commandArgs(trailingOnly = T)
options(warn = -1, scipen = 999) # Remove warning alerts and scientific notation
suppressMessages(library(pacman))
suppressMessages(pacman::p_load(tidyverse,terra,gtools,lubridate,compiler,raster,ncdf4))

peest2 <- function(srad, tmin, tmean, tmax){
  
  # Convert rasters to matrices for faster processing
  srad_m  <- raster::values(srad) # this variable comes in .nc format
  tmin_m  <- terra::values(tmin)
  tmean_m <- terra::values(tmean)
  tmax_m  <- terra::values(tmax)
  
  # Constants
  albedo  <- 0.2
  vpd_cte <- 0.7
  a_eslope <- 611.2
  b_eslope <- 17.67
  c_eslope <- 243.5
  
  # Pre-allocate matrices
  n_cells <- ncol(srad_m)
  n_layers <- nrow(srad_m)
  rn <- matrix(0, nrow = n_layers, ncol = n_cells)
  eslope <- matrix(0, nrow = n_layers, ncol = n_cells)
  et_max <- matrix(0, nrow = n_layers, ncol = n_cells)
  
  # Optimized calculations
  rn <- (1-albedo) * srad_m
  rm(srad_m); gc()
  
  temp_denom <- tmean_m + c_eslope
  eslope <- (a_eslope * b_eslope * c_eslope * exp(b_eslope * tmean_m/temp_denom)) / (temp_denom^2)
  rm(tmean_m, temp_denom); gc()
  
  vpd <- vpd_cte * (0.61120 * (exp((17.67*tmax_m)/(tmax_m+243.5)) - 
                                 exp((17.67*tmin_m)/(tmin_m+243.5))))
  rm(tmin_m, tmax_m); gc()
  
  # Constants
  pt_const <- 1.26
  pt_fact  <- 1
  vpd_ref  <- 1
  psycho   <- 62
  rho_w    <- 997
  rlat_ht  <- 2.26E6
  
  # Final calculation
  pt_coef <- 1 + (pt_fact*pt_const-1) * vpd / vpd_ref
  conversion_factor <- 1E6 * 100 / (rlat_ht * rho_w) * 10
  et_max <- pt_coef * rn * eslope/(eslope+psycho) * conversion_factor
  
  # Convert back to raster
  et_max_rast <- tmin
  terra::values(et_max_rast) <- et_max
  
  return(et_max_rast)
  
}

root <- '/home/jovyan/common_data'

ref <- terra::rast(paste0(root,'/atlas_hazards/roi/africa.tif'))

# Soil variables
scp <- terra::rast(paste0(root,'/atlas_hazards/soils/africa_scp.tif'))
scp <- scp |> terra::resample(ref) |> terra::mask(ref)
sst <- terra::rast(paste0(root,'/atlas_hazards/soils/africa_ssat.tif'))
sst <- sst |> terra::resample(ref) |> terra::mask(ref)

# Calculate NDWS function
calc_ndws <- function(yr, mn){
  outfile <- paste0(out_dir,'/NDWS-',yr,'-',mn,'.tif')
  cat(outfile,'\n')
  if (!file.exists(outfile)) {
    dir.create(dirname(outfile),F,T)
    # Last day of the month
    last_day <- lubridate::days_in_month(as.Date(paste0(yr,'-',mn,'-01')))
    # Sequence of dates
    if(as.numeric(yr) > 2020 & mn == '02'){
      dts <- seq(from = as.Date(paste0(yr,'-',mn,'-01')), to = as.Date(paste0(yr,'-',mn,'-28')), by = 'day')
    } else {
      dts <- seq(from = as.Date(paste0(yr,'-',mn,'-01')), to = as.Date(paste0(yr,'-',mn,'-',last_day)), by = 'day')
    }
    
    cat(">>> Iniciando proceso:", yr, "-", mn, " \n")
    
    pr_fls <- paste0(pr_pth,'/chirps-v2.0.',gsub(pattern='-', replacement='.', x=dts, fixed=T),'.tif')
    pr_fls <- pr_fls[file.exists(pr_fls)]
    tx_fls <- paste0(tx_pth,'/',yr,'/Tmax.',gsub(pattern='-', replacement='.', x=dts, fixed=T),'.tif')
    tx_fls <- tx_fls[file.exists(tx_fls)]
    tm_fls <- paste0(tm_pth,'/',yr,'/Tmin.',gsub(pattern='-', replacement='.', x=dts, fixed=T),'.tif')
    tm_fls <- tm_fls[file.exists(tm_fls)]
    sr_fls <- paste0(sr_pth,'/Solar-Radiation-Flux_C3S-glob-agric_AgERA5_',gsub(pattern='-', replacement='', x=dts, fixed=T),'_final-v1.0.nc')
    sr_fls <- sr_fls[file.exists(sr_fls)]
    
    # Read variables
    prc <<- terra::rast(pr_fls)
    tmx <<- terra::rast(tx_fls)
    tmn <<- terra::rast(tm_fls)
    tav <<- (tmx + tmn)/2
    srd <<- raster::stack(sr_fls)
    if (yr <= 2020) {srd <- srd/1000000}
    
    # Maximum evapotranspiration
    ETMAX <<- peest2(srad = srd, tmin = tmn, tmean = tav, tmax = tmx)
    rm(list = c('tmn','tmx','tav','srd','sptd'))
    
    # Compute water balance model
    date <- paste0(yr,'-',mn)
    if(date %in% c('1995-01','2021-01','2041-01','2061-01','2081-01')){
      AVAIL <<- ref
      AVAIL[!is.na(AVAIL)] <- 0
    } else {
      avail_fl <- list.files(path = dirname(outfile), pattern = 'AVAIL-')
      avail_fl <- avail_fl[grep(pattern = '\\.tif', avail_fl)]
      avail_fl <- avail_fl[length(avail_fl)]
      AVAIL <<- terra::rast(paste0(dirname(outfile),'/',avail_fl))
      AVAIL <<- AVAIL[[terra::nlyr(AVAIL)]]
    }
    
    eabyep_calc <- function(soilcp = scp, soilsat = ssat, avail = AVAIL, rain = prc[[1]], evap = ETMAX[[1]]){
      
      avail   <- min(avail, soilcp)
      
      # ERATIO
      percwt <- min(avail/soilcp*100, 100)
      percwt <- max(percwt, 1)
      eratio <- min(percwt/(97-3.868*sqrt(soilcp)), 1)
      
      demand  <- eratio * evap
      result  <- avail + rain - demand
      # logging <- result - soilcp
      # logging <- max(logging, 0)
      # logging <- min(logging, soilsat)
      # runoff  <- result - logging + soilcp
      avail   <- min(soilcp, result)
      avail   <- max(avail, 0)
      # runoff  <- max(runoff, 0)
      out     <- list(Availability = c(AVAIL, avail),
                      # Demand       = demand,
                      Eratio       = eratio
                      # Logging      = logging
      )
      return(out)
    }
    ceabyep_calc <- compiler::cmpfun(eabyep_calc)
    
    watbal <- vector("list", terra::nlyr(ETMAX))
    for(j in 1:terra::nlyr(ETMAX)){
      water_balance <- ceabyep_calc(soilcp  = scp,
                                    soilsat = sst,
                                    avail   = AVAIL[[terra::nlyr(AVAIL)]],
                                    rain    = prc[[j]],
                                    evap    = ETMAX[[j]])
      # Update AVAIL with deep copy to avoid memory leaks
      AVAIL <- terra::deepcopy(water_balance$Availability)
      # Store result and clean temporary objects
      watbal[[j]] <- water_balance
      rm(water_balance)
    }
    
    ERATIO <- watbal |> purrr::map('Eratio') |> terra::rast()
    # Calculate number of soil water stress days
    cvls <- matrix(data = c(-Inf, 0.5, 1), ncol = 3) # Classification values
    NDWS <- terra::classify(x = ERATIO, rcl = cvls, right = F) |> sum()
    terra::writeRaster(NDWS, outfile, overwrite = T)
    terra::writeRaster(AVAIL, paste0(dirname(outfile),'/AVAIL-',yr,'-',mn,'.tif'), overwrite = T)
    
  }
}
rm(list = c('tmn','tmx','tav','srd','sptd'))
rm(list = c('prc','ETMAX','AVAIL','watbal','ERATIO','NDWS'))
gc(verbose = F, full = T, reset = T)

#gcm = 'ACCESS-ESM1-5'
#ssp = 'ssp245'
#prd = '2081_2100'
#Rscript NDWS_1.R 'MPI-ESM1-2-HR' 'MRI-ESM2-0'
ssps  <- args[1]
gcms  <- args[2]
prds  <- args[3]
#c('2021_2040','2041_2060','2061_2080','2081_2100')
# c('ACCESS-ESM1-5','EC-Earth3','INM-CM5-0','MPI-ESM1-2-HR','MRI-ESM2-0')
# Future setup
for (gcm in gcms) {
  for (ssp in ssps) {
    for (prd in prds) {
      
      gc()
      cmb <- paste0(ssp,'_',gcm,'_',prd)
      prd_num <- as.numeric(unlist(strsplit(x = prd, split = '_')))
      yrs <- prd_num[1]:prd_num[2]
      mns <- c(paste0('0',1:9),10:12)
      stp <- base::expand.grid(yrs, mns) |> base::as.data.frame(); rm(yrs,mns)
      names(stp) <- c('yrs','mns')
      stp <- stp |>
        dplyr::arrange(yrs, mns) |>
        base::as.data.frame()
      pr_pth <- paste0(root,'/chirps_cmip6_africa/Prec_',gcm,'_',ssp,'_',prd) # Precipitation
      tx_pth <- paste0(root,'/chirts_cmip6_africa/Tmax_',gcm,'_',ssp,'_',prd) # Maximum temperature
      tm_pth <- paste0(root,'/chirts_cmip6_africa/Tmin_',gcm,'_',ssp,'_',prd) # Minimum temperature
      sr_pth <- paste0(root,'/ecmwf_agera5_cmip6_africa/solar_radiation_flux_',gcm,'_',ssp,'_',prd) # Solar radiation
      out_dir <- paste0(root,'/atlas_hazards/cmip6/indices/',cmb,'/NDWS')
      
      yrs_mpg <- data.frame(Baseline = as.character(rep(1995:2014, 4)),
                            Future = as.character(c(2021:2040,2041:2060,
                                                    2061:2080,2081:2100)))
      #i=1;yr = stp$yrs[i]; mn = stp$mns[i]
      1:nrow(stp) |>
        purrr::map(.f = function(i){
          calc_ndws(yr = stp$yrs[i], mn = stp$mns[i])
          if (i%%5 == 0) {
            tmpfls <- list.files(tempdir(), full.names = T)
            1:length(tmpfls) |> 
              purrr::map(.f = function(k) {system(paste0("rm -f ", tmpfls[k]))})
          }
        })
    }
  }
}
```