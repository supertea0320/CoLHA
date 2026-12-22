# CoLHA

**Coherent Landslide Hazard Assessment**

CoLHA maps the probability of rainfall-induced landslide initiation at 100 m resolution. It combines local terrain and vegetation information with regional environmental conditions, antecedent soil moisture and event rainfall.

This repository accompanies *A multiscale probabilistic framework for mapping rainfall-induced landslide hazard at 100 m resolution*.

## Data access

Start with the [data guide](data/README.md) for the event inventories, predictor products, dates and download instructions. The guide covers the 2023 storm in the Taihang Mountains, China, and the 2013 storm in the Colorado Front Range, USA.

| File | Contents |
| --- | --- |
| [Source catalogue](data/sources.csv) | Products, variables, spatial resolutions and provider links for both study areas |
| [Optical scenes](data/optical_scenes.csv) | 23 Sentinel-2 and 11 Landsat 8 scene records, with links to their spectral bands and quality masks |
| [Raster downloads](data/raster_files.csv) | Nine elevation tiles, two WorldCover tiles and the Colorado land-cover subset |
| [Precipitation archive](data/chirps_pentads.csv) | 120 CHIRPS files for the common May–September climate reference period in 2015–2018 |

The original providers host the data. Please cite their datasets and follow the terms of each source.

## Code availability

The [code directory](code/README.md) is reserved for the CoLHA implementation. We plan to release the source code after the manuscript is accepted.
