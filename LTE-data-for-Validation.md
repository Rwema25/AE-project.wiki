# LTE datasets

We have selected long-term experiment (LTE) datasets featuring spatial coordinates (multi-location), multi-year time series, and agroecological practice information, including clear treatment vs. control comparisons. These are essential for distinguishing adaptation effects and analyzing yield responses under dry vs. wet conditions to evaluate climate resilience.

Our R package aims to demonstrate the climate adaptation benefits of agroecological practices through real-world validation specifically, identifying yield stability or improvement under climate stress. LTE data with these attributes is ideal for this analysis.

The data presented below for 5 locations (i.e., Gourton_South_Africa, Kouve_Togo, Makoka_Malawi, Nyabeda_Kenya and Siaya_Kenya) were extracted from the ERA Long-Term Experiments (LTEs) materials available here [ERA Long-Term Experiments (LTEs)](https://eragriculture.github.io/LTEs/Vignette-LTEs-2-.html). For each selected location, we have extracted information about experiment time, yields, practices, and weather.  

## Gourton_South_Africa

- Site name: Gourton Farm
- Site type: Researcher Managed & On-farm
- Site coordinates: Latitude: -28.92412 and Longitude: 29.56073 
- Country: South Africa
- LTE period: 2003-2017
- Season:  October -  March
- Crop: Maize
- Yield unit: t/ha

<img width="960" height="488" alt="Gourton" src="https://github.com/user-attachments/assets/7fe0dbd8-636e-4b67-b367-affeee72529d" />


|Time | Site.Start.S1 | Site.End.S1 | NT_0N | NT_100N | NT_200N | Rainfall|
|-- | -- | -- | -- | -- | -- | --|
|2003/04 | Oct | Mar | 12.37705 | 12.70492 | 13.19672 | 815.1639|
|2004/05 | Oct | Mar | 10.40984 | 11.80328 | 11.88525 | 756.1475|
|2005/06 | Oct | Mar | 8.770492 | 10.2459 | 12.13115 | 734.0164|
|2006/07 | Oct | Mar | 3.770492 | 6.639344 | 6.967213 | 398.3607|
|2007/08 | Oct | Mar | 5.409836 | 10.81967 | 16.22951 | 704.5082|
|2008/09 | Oct | Mar | 4.754098 | 10.4918 | 13.85246 | 501.6393|
|2009/10 | Oct | Mar | 6.393443 | 10.81967 | 12.95082 | 604.918|
|2010/11 | Oct | Mar | 5.409836 | 9.262295 | 12.70492 | 686.0656|
|2011/12 | Oct | Mar | 7.540984 | 12.37705 | 13.19672 | 612.2951|
|2012/13 | Oct | Mar | 5.655738 | 9.590164 | 10.16393 | 534.8361|
|2013/14 | Oct | Mar | 6.47541 | 13.93443 | 16.96721 | 568.0328|
|2014/15 | Oct | Mar | 3.852459 | 8.770492 | 8.770492 | 372.541|
|2015/16 | Oct | Mar | 5.245902 | 8.606557 | 9.42623 | 372.541|
|2016/17 | Oct | Mar | 5.983607 | 11.14754 | 12.45902 | 682.377|




## Makoka_Malawi

- Site name: Makoka ARS, Zomba
- Site type: Researcher Managed & Research Facility
- Site coordinates: Latitude: -15.473 and Longitude: 35.4502 
- Country: Malawi
- LTE period: 1992-2002
- Season:  November - April
- Crop: Maize
- Yield unit: kg/ha


|Time | Site.Start.S1 | Site.End.S1 | Sole Maize MZ12- No fert | Gliricidia MZ12- No fert***Intercrop Maize   MZ12- No fert | Sole Maize 25% | Gliricidia INT***Intercrop Maize   25% fert | Sole Maize 50% | Gliricidia INT***Intercrop Maize   50% fert | Rainfall (mm)|
|-- | -- | -- | -- | -- | -- | -- | -- | -- | --|
|1992/93 | Nov | Apr | 1994 | 1657 | 3418 | 2982 | 4147 | 4012 | 860.177|
|1993/94 | Nov | Apr | 1501 | 3922 | 2111 | 4446 | 3155 | 4545 | 1377.876|
|1994/95 | Nov | Apr | 1490 | 2984 | 3108 | 4092 | 3320 | 3730 | 696.9027|
|1995/96 | Nov | Apr | 1200 | 5302 | 3917 | 7117 | 4750 | 7523 | 1166.814|
|1996/97 | Nov | Apr | 529 | 3356 | 1987 | 4160 | 1931 | 4469 | 1600.885|
|1997/98 | Nov | Apr | 1073 | 4322 | 2953 | 5997 | 4000 | 5815 | 995.5752|
|1998/99 | Nov | Apr | 1015 | 4487 | 2646 | 5926 | 3844 | 6455 | 1186.726|
|1999/00 | Nov | Apr | 804 | 2309 | 1708 | 2947 | 2076 | 3519 | 788.4956|
|2000/01 | Nov | Apr | 857 | 5059 | 2640 | 5830 | 3018 | 6344 | 1194.69|
|2001/02 | Nov | Apr | 1000 | 4150 | 2890 | 5290 | 3620 | 5120 | 808.4071|



## Nyabeda_Kenya

- Site name: Nyabeda farm
- Site type: Researcher Managed & On-farm
- Site coordinates: Latitude: 0.13083 and Longitude: 34.40306 
- Country: Kenya
- LTE period: 2006-2016
- Season:  September - February, March - August, April - August
- Crop: Maize
- Yield unit: Mg/ha

**Notes: Cumulative rainfall was computed starting from 14 days before planting up to crop harvest.**

|Time | Sowing | Harvest | M-control(UC) | M-Fertilizer(FC) | M-UC+(Biochar) | M-FC+Biochar | Rainfall (mm)|
|-- | -- | -- | -- | -- | -- | -- | --|
|2006/07 | 28-Sept-06 | 14-Feb-07 | 2.625 | 3.891 | 4.313 | 4.172 | 1194|
|2007 | 02-May-07 | 24-Aug-07 | 1.406 | 3.141 | 1.969 | 3.797 | 713|
|2008 | 15-Apr-08 | 22-Aug-08 | 1.781 | 5.859 | 4.688 | 7.875 | 889|
|2009 | 28-Apr-09 | 19-Aug-09 | 0.281 | 2.672 | 2.344 | 4.547 | 562|
|2010 | 29-Mar-10 | 09-Aug-10 | 1.781 | 3.047 | 2.063 | 4.453 | 891|
|2011 | 09-Mar 11 | 03-Aug-11 | 2.484 | 4.781 | 3.094 | 5.625 | 800|
|2012 | 17-Mar-12 | 25-Aug-12 | 1.734 | 2.578 | 2.063 | 3.375 | 1098|
|2014 | 15-Mar-14 | 13-Aug-14 | 0.984 | 1.688 | 2.203 | 2.531 | 1021|
|2015 | 09-Apr-15 | 15-Aug-15 | 3.188 | 5.766 | 3.047 | 8.297 | 1039|
|2016 | 25-Mar-16 | 15-Aug-16 | 2.016 | 4.641 | 3 | 5.016 | 957|


## Siaya_Kenya

- Site name: Siaya
- Site type: Researcher Managed & On-farm
- Site coordinates: Latitude: 0.13361 and Longitude: 34.405 
- Country: Kenya
- LTE period: 2006-2016
- Season:  September - February, March - August, April - August
- Crop: Maize
- Yield unit: Mg/ha

**Notes: Cumulative rainfall was computed starting from 14 days before planting up to crop harvest.**


|Time | Sowing | Harvest | M-control(UC) | M-Fertilizer(FC) | M-UC+(Biochar) | M-FC+Biochar | Rainfall (mm)
|-- | -- | -- | -- | -- | -- | -- | --|
|2006/07 | 28-Sept-06 | 14-Feb-07 | 2.436 | 3.888 | 3.513 | 4.216 | 1194|
|2007 | 02-May-07 | 24-Aug-07 | 1.118 | 2.242 | 1.962 | 3.648 | 713|
|2008 | 15-Apr-08 | 22-Aug-08 | 1.488 | 4.675 | 5.613 | 7.393 | 889|
|2009 | 28-Apr-09 | 19-Aug-09 | 0.264 | 2.138 | 2.045 | 3.262 | 562|
|2010 | 29-Mar-10 | 09-Aug-10 | 1.618 | 3.258 | 2.133 | 3.304 | 891|
|2011 | 09-Mar 11 | 03-Aug-11 | 2.082 | 4.753 | 3.254 | 6.674 | 800|
|2012 | 17-Mar-12 | 25-Aug-12 | 1.702 | 3.576 | 3.155 | 4.419 | 1098|
|2014 | 15-Mar-14 | 13-Aug-14 | 0.618 | 1.461 | 1.65 | 2.492 | 1021|
|2015 | 09-Apr-15 | 15-Aug-15 | 1.691 | 5.956 | 2.675 | 6.096 | 1039|
|2016 | 25-Mar-16 | 15-Aug-16 | 2.296 | 3.935 | 3.842 | 5.153 | 957|



## Kouve_Togo

- Site name: Kouve
- Site type: Unspecified
- Site coordinates: Latitude: 6.68333 and Longitude: 1.41667 
- Country: Togo
- LTE period: 1972-1991
- Season:  April - July
- Crop: Maize
- Yield unit: t/ha

**Notes:*Time.Season.Start is 1st and Time.Season.End is 1st**


|Time | Site.Start.S1 | Site.End.S1 | No-Fertilizer Maize | Maize RR | Maize 1.5RR | Rainfall (mm)|
|-- | -- | -- | -- | -- | -- | --|
|1972 | Apr | Jul | 3.190684 | 2.986613 | 2.958785 | 337.2365|
|1973 | Apr | Jul | 0.544775 | 0.554302 | 0.52 | 393.4426|
|1974 | Apr | Jul | 2.944745 | 3.492028 | 3.501053 | 355.9719|
|1975 | Apr | Jul | 2.329523 | 2.524569 | 2.63588 | 749.4145|
|1976 | Apr | Jul | 0.379312 | 0.611211 | 0.620237 | 192.0375|
|1978 | Apr | Jul | 0.930606 | 1.468612 | 1.496941 | 496.4871|
|1979 | Apr | Jul | 1.688728 | 1.948456 | 1.911602 | 655.7377|
|1980 | Apr | Jul | 1.834888 | 2.419023 | 2.224479 | 463.7002|
|1981 | Apr | Jul | 1.776474 | 2.083083 | 2.082581 | 435.5972|
|1982 | Apr | Jul | 1.226935 | 1.644103 | 1.412455 | 473.0679|
|1983 | Apr | Jul | 1.66065 | 2.439581 | 2.569194 | 332.5527|
|1984 | Apr | Jul | 1.63934 | 2.752457 | 2.548385 | 412.178|
|1985 | Apr | Jul | 1.210389 | 2.072553 | 2.323004 | 637.0023|
|1986 | Apr | Jul | 1.392649 | 2.728389 | 2.812124 | 515.2225|
|1987 | Apr | Jul | 1.167519 | 3.162355 | 3.338347 | 379.3911|
|1988 | Apr | Jul | 0.404382 | 1.638087 | 1.629061 | 594.8478|
|1989 | Apr | Jul | 0.68943 | 2.248045 | 2.377657 | 693.2084|
|1990 | Apr | Jul | 0.41792 | 2.12495 | 2.616827 | 491.8033|
|1991 | Apr | Jul | 0.183765 | 1.677196 | 1.908845 | 622.9508|





