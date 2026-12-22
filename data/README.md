# CoLHA data guide

[Source catalogue](sources.csv) · [Optical scenes](optical_scenes.csv) · [Raster files](raster_files.csv) · [CHIRPS files](chirps_pentads.csv)

The two study areas use different inventories, terrain products and optical sensors. Start with the inventory for the area of interest, then use the corresponding local layers and the common regional inputs. The 100 m mapping grid is the model output grid. The resolutions below refer to the source products.

## 1. Event inventories and survey boundaries

| Study area | Data access | Files to select |
| --- | --- | --- |
| Taihang Mountains, China · 2023 | [Lu et al. on Zenodo](https://doi.org/10.5281/zenodo.21272690) · [Data.zip](https://doi.org/10.5281/zenodo.21272690/files/Data.zip?download=1) | Use the Taihang initiation points and survey boundary from the archive. The other study areas in the download are outside the scope of CoLHA. |
| Colorado Front Range, USA · 2013 | [USGS release](https://doi.org/10.5066/F7ZW1J08) · [GISfiles.zip](https://www.sciencebase.gov/catalog/file/get/56ec4e64e4b0f59b85da1505?f=__disk__bd%2Fee%2F96%2Fbdee96d56c6dab5e2c430d53f14ff11b1a7b2e56) | Use the `HeadScarps` point layer and the `filled_dem` grid from the same archive. |

**Taihang.** The archive contains 18,496 mapped initiation points for Taihang. Keep each shapefile with its companion files.

- Points — `Data/Taihang/Taihang_landslide_initiation_points.shp`
- Survey boundary — `Data/Study_area_boundaries/Taihang_study_area_boundary/Taihang.shp`

**Colorado.** The USGS layer records debris-flow headscarps, used here as proxies for shallow-slide initiation. Of the 865 points in `GISfiles/HeadScarps.shp`, 864 fall within the study domain. The valid elevation footprint within the published model domain provides the survey mask. Preserve the directory structure when extracting the Arc/Info grid.

## 2. Terrain, vegetation and land cover

| Input | Taihang | Colorado |
| --- | --- | --- |
| Elevation | [Copernicus DEM GLO-30 Public](https://registry.opendata.aws/copernicus-dem/), 2021 release. Surface elevation at 1 arcsecond (about 30 m). | USGS National Elevation Dataset, filled bare-earth elevation at 10 m. Use `GISfiles/filled_dem/` from the inventory download. |
| Pre-event NDVI | [Sentinel-2 Level-2A](https://earth-search.aws.element84.com/v1/collections/sentinel-2-l2a), 2 May–24 July 2023. Red B04 and near-infrared B08 at 10 m. | [Landsat 8 Collection 2 Level-2](https://doi.org/10.5066/P9OGBGM6), 13 June–1 September 2013. Red SR_B4 and near-infrared SR_B5 at 30 m. |
| Land cover | [ESA WorldCover 2021 v200](https://doi.org/10.5281/zenodo.7254221), 10 m. Select the Map layer for N36E114 and N39E114. | [NLCD 2011](https://www.mrlc.gov/data-services-page), 30 m. The study subset uses the MRLC coverage `NLCD_2011_Land_Cover_L48` with nearest-neighbour sampling in EPSG:3857. |

**Image selection.** [optical_scenes.csv](optical_scenes.csv) lists the 23 contributing Sentinel-2 scenes and the 11 Landsat 8 scenes examined. The `contributed_pixels` field indicates whether a scene supplied pixels to the final composite. Each STAC link opens a metadata record. Follow its `assets` entries for the spectral bands and quality layers. For Landsat, use the [Planetary Computer collection](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2) to obtain fresh asset access links when needed.

**Raster downloads.** [raster_files.csv](raster_files.csv) links directly to the nine Copernicus DEM tiles, two WorldCover tiles and the NLCD subset. File sizes are in bytes. A blank SHA-256 field means the study read a spatial window without storing the full remote file.

## 3. Regional geology, soils and climate

| Input | Source and selection |
| --- | --- |
| Taihang lithology | [Xu (2025), Zenodo](https://doi.org/10.5281/zenodo.15105223) · [Download the archive](https://doi.org/10.5281/zenodo.15105223/files/Taihang-Data-landslidefactors-V1.0.zip?download=1). Extract `Lith.shp` and its companion files from `Taihang-Data-landslidefactors-V1.0.zip` (1:1,000,000). |
| Colorado lithology | [Global Lithological Map](https://www.geo.uni-hamburg.de/en/geologie/forschung/aquatische-geochemie/glim.html) · [Original GIS archive](https://www.dropbox.com/s/9vuowtebp9f1iud/LiMW_GIS%202015.gdb.zip?dl=1). Use the `GLiM_export` polygon layer in `LiMW_GIS 2015.gdb`. The separate 0.5° raster is a different product. |
| Soil properties in both regions | [SoilGrids 2.0](https://www.isric.org/explore/soilgrids), 250 m. Use the mean layers for [clay content](https://files.isric.org/soilgrids/latest/data/clay/) at 0–5, 15–30 and 30–60 cm and [coarse fragments](https://files.isric.org/soilgrids/latest/data/cfvo/) at 15–30 and 30–60 cm. Each VRT references underlying raster tiles. |
| Mean daily precipitation | [CHIRPS v3.0 Final](https://www.chc.ucsb.edu/data/chirps3), 0.05°. [chirps_pentads.csv](chirps_pentads.csv) lists the 120 [pentad files](https://data.chc.ucsb.edu/products/CHIRPS/v3.0/pentads/global/cogs/). Sum the totals for the reference period and divide by 612 days. |
| Mean daily reference evapotranspiration | [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api), ERA5 at 0.25°. Select `models=era5` and the daily variable `et0_fao_evapotranspiration` in UTC. Average the daily values over the same 612 days. |

Both climate variables use May–September of each year from 2015 through 2018 as a common retrospective reference. Event rainfall is obtained separately below.

## 4. Event rainfall and antecedent soil moisture

Each rainfall window spans seven consecutive 24-hour periods ending at 12:00 UTC. The date labels below identify the ends of the accumulation periods.

| Study area | Rainfall window (UTC) | Data access and time selection |
| --- | --- | --- |
| Taihang | 27 July 2023 12:00 to 3 August 2023 12:00 | [CHM_PRE v2.1](https://doi.org/10.5281/zenodo.15735374) · [2023 NetCDF](https://zenodo.org/api/records/15735374/files/CHM_PRE_V2_daily_2023.nc/content). Select `prec` in `CHM_PRE_V2_daily_2023.nc` at 0.1° for the seven dates labelled 28 July through 3 August. |
| Colorado | 7 September 2013 12:00 to 14 September 2013 12:00 | [NOAA AORC v1.1](https://registry.opendata.aws/noaa-nws-aorc/). Use the hourly `APCP_surface` field at 30 arcseconds. Select the 168 hourly totals ending from 7 September 13:00 through 14 September 12:00. |

The public AORC [Zarr store](https://noaa-nws-aorc-v1-1-1km.s3.amazonaws.com/2013.zarr/.zmetadata) is at `s3://noaa-nws-aorc-v1-1-1km/2013.zarr/`. The study aggregated rainfall to 0.1° by area of overlap and summed the hourly totals over each 24-hour period.

**Antecedent soil moisture.** [ERA5-Land hourly](https://doi.org/10.24381/cds.e2161bac) provides volumetric water content at 0.1°. In the [Open-Meteo archive](https://open-meteo.com/en/docs/historical-weather-api), select `models=era5_land`, UTC and these hourly variables before the start of the rainfall window.

| Depth | Variable |
| --- | --- |
| 0–7 cm | `soil_moisture_0_to_7cm` |
| 7–28 cm | `soil_moisture_7_to_28cm` |
| 28–100 cm | `soil_moisture_28_to_100cm` |

For the main Taihang analysis, average each layer over the preceding 168 hours. The averaging-window analysis also uses the preceding 14 and 21 days. The historical profile comparison uses seven-day means ending immediately before 12:00 UTC on candidate dates from 12 July to 11 August in 1991–2020.

## Access and attribution

The [source catalogue](sources.csv) pairs each input with a provider record. The last column points to a file, a service or a local CSV index where available. Use the linked records for citations and terms of use. Products remain with their providers. If a direct file link changes, use the product record and the file or layer name listed here.

[Back to CoLHA](../README.md)
