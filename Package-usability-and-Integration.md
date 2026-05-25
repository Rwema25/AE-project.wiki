# Basic use case

In this section, we present climate-data insights generated with the package and demonstrate a simple use case that evaluates each module's output to assess how those insights can explain the observed maize yield reduction at Gourton Farm (South Africa) during the 2006/07 season.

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

## Package outputs

### From `compare_datasets` module: 

Precipitation

<img width="653" height="228" alt="image" src="https://github.com/user-attachments/assets/8e97b950-2175-49a6-aacc-4d478f286916" />

<img width="651" height="257" alt="image" src="https://github.com/user-attachments/assets/a3a485b4-22cc-44ef-9308-538474d6f932" />

<img width="651" height="227" alt="image" src="https://github.com/user-attachments/assets/84688907-f3ed-4c80-9975-556b91d0659b" />

<img width="650" height="257" alt="image" src="https://github.com/user-attachments/assets/924797c3-09ec-4c10-8239-dc413890ac70" />

## Temperature
<img width="496" height="335" alt="image" src="https://github.com/user-attachments/assets/8910f125-0ae2-46e0-8d9a-54c2b6179d30" />

<img width="500" height="341" alt="image" src="https://github.com/user-attachments/assets/f66b2f0e-fee6-4e6b-8bc4-814b8518aa8b" />

<img width="2105" height="414" alt="image" src="https://github.com/user-attachments/assets/232f896c-5c65-41b4-a169-1c57e6cb626d" />

<img width="2402" height="469" alt="image" src="https://github.com/user-attachments/assets/2252d10b-6a48-4cd8-9cce-3572b4bb5eb3" />

### From `season_analysis` module: 

<img width="403" height="155" alt="image" src="https://github.com/user-attachments/assets/c0bbed34-7b9a-4573-8288-1a00d1bbe74e" />

### From `climate_statistics` module:

<img width="236" height="256" alt="image" src="https://github.com/user-attachments/assets/0b45393f-a703-4c4e-8867-9d0e134b4284" />

<img width="559" height="94" alt="image" src="https://github.com/user-attachments/assets/4e9b03c9-f925-4c92-a559-3d36d82f4907" />

<img width="559" height="152" alt="image" src="https://github.com/user-attachments/assets/5ac5cf65-a94d-4f8c-933c-61487b9fba72" />

### From `compare_periods`

<img width="494" height="231" alt="image" src="https://github.com/user-attachments/assets/e9955bda-cae9-497b-9fcc-d86f8c666dad" />

### From `calculate_hazards`

**LTM hazards assessment:**

<img width="397" height="296" alt="image" src="https://github.com/user-attachments/assets/734da0ef-c274-4ae3-a446-83e43fa9e2c7" />

<img width="358" height="277" alt="image" src="https://github.com/user-attachments/assets/0b29573b-3c4b-42bb-a904-59f4fd97245e" />

**Reference year hazards assessment:**

<img width="389" height="308" alt="image" src="https://github.com/user-attachments/assets/8ce97c48-317b-4d2f-9d3c-06ac69446cbd" />

<img width="380" height="245" alt="image" src="https://github.com/user-attachments/assets/91c4edce-7f08-4fce-801d-95b63cf90e69" />

<img width="374" height="338" alt="image" src="https://github.com/user-attachments/assets/a41af797-f715-48ed-863a-62a4d0b433a4" />



