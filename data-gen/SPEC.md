I want you to generate a zarr anemoi dataset with the following variables: 

    - 10u
    - 10v
    - 2d
    - 2t
    - cos_julian_day
    - cos_latitude
    - cos_local_time
    - cos_longitude
    - insolation
    - lsm
    - msl
    - q_100
    - q_1000
    - q_150
    - q_200
    - q_250
    - q_300
    - q_400
    - q_50
    - q_500
    - q_700
    - q_850
    - q_925
    - sin_julian_day
    - sin_latitude
    - sin_local_time
    - sin_longitude
    - sp
    - tp
    - t_100
    - t_1000
    - t_150
    - t_200
    - t_250
    - t_300
    - t_400
    - t_50
    - t_500
    - t_700
    - t_850
    - t_925
    - u_100
    - u_1000
    - u_150
    - u_200
    - u_250
    - u_300
    - u_400
    - u_50
    - u_500
    - u_700
    - u_850
    - u_925
    - v_100
    - v_1000
    - v_150
    - v_200
    - v_250
    - v_300
    - v_400
    - v_50
    - v_500
    - v_700
    - v_850
    - v_925
    - z_100
    - z_1000
    - z_150
    - z_200
    - z_250
    - z_300
    - z_400
    - z_50
    - z_500
    - z_700
    - z_850
    - z_925

# Dates 
I need to cover the following dates: 
14 – 15 July 2021 Extreme precipitation · Southwestern Germany
4 – 5 October 2021 Record-breaking precipitation · Liguria, Italy
17 – 18 August 2022 MCS and derecho · France, Italy, Austria, Slovenia, and Southern Czech Republic
19 July 2023 Supercells and giant hail · Northern Italy
24 – 25 July 2023 MCS and record-breaking hail · Northern Italy
3 – 6 August 2023 Extreme precipitation · Slovenia
25 – 27 August 2023 Severe convective events and hail · Alpine Region
27 – 28 May 2026 Severe convective activity · Southern Alpine Region
10 June 2026 Severe convective activity · Southern Alpine Region

For each date I require the following hourly initializations times from the day before until a day after that range.

I need to collect 3 datasets: 
* radar data
* regional analysis of KENDA (either COSMO or ICON, depending on the date)
* IFS analysis in separated zarr datasets.

# radar data
You should have skills were you know how to extract it. 

# Analysis Datasets
You will find data in various datasets (with different sources) depending on the data coverage

* COSMO 1km KENDA analysis data from 2019 till 2024 here: 
/scratch/mch/fzanetta/data/anemoi/datasets/mch-co1e-an-archive-0p01-2019-2024-1h-v1-pl13.zarr
or here
/store_new/mch/msopr/ml/datasets/mch-co1e-an-archive-0p01-2019-2024-1h-v1-pl13.zarr

You need to interpolate the rotated lat-lon of COSMO 1km to ICON-CH1

* ICON KENDA 1km 2024-2025: 
/store_new/mch/msopr/ml/datasets/mch-ich1-1km-2024-2025-1h-pl13-ifsnames-v1.0.zarr

We also need IFS operational analysis. You will find it here: 
/store_new/mch/msopr/ml/datasets/aifs-od-an-oper-0001-mars-n320-2016-2025-6h-v1-combined-land.zarr

# What To Do

generate an anemoi zarr dataset (same format as /store_new/mch/msopr/ml/datasets/mch-ich1-1km-2024-2025-1h-pl13-ifsnames-v1.0.zarr) with the list of variables provided in the SPEC.md
For all the required initialization times for each selected date, add the data (with all the list of variables) to the output dataset. 

For dates found in the COSMO data, you need to interpolate to the ICON-CH1 grid, before ingesting them into the output zarr store. 

# Constraints

Use anemoi-datasets
Use IFS naming conventions (except for radar data)