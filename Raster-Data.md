## Introduction
The European Space Agency (ESA) within the Global Monitoring for Environment and Security (GMES) programme developed the [Sentinel 2 mission](http://www.esa.int/About_Us/ESA_Publications/ESA_Publications_Monographs/ESA_SP-1322_2_Sentinel_2).
The data produced by the [Sentinel 2A Multispectral Instrument (MSI)](https://earth.esa.int/web/sentinel/user-guides/sentinel-2-msi/overview) are to be used to create the raster products for the Plugfest. The true color composites (red, green, blue) from the orthorectified Level-lC products will be used to generate map data for WMS, WMTS, and GeoPackage files.

## Data download

The Sentinel data are freely available through the [Copernicus Open Access Hub](https://scihub.copernicus.eu). The data to be used in the plugfest corresponds to the region of Puerto Rico and the True Color Image (TCI).

The Table below lists the subset Product ID's from the Sentinal 2A mission to be used by the data providers of the plugfest. From each image set, the `*TCI.jp2` image should be used to create the output products. Participants can use the [Copernicus Hub recommend API script](https://scihub.copernicus.eu/twiki/do/view/SciHubUserGuide/5APIsAndBatchScripting#Download_full_product_from_its_U) to download each dataset. Registration is required and it is recommended to use the API to access the data.


|Product ID| Unique ID (API access)|
|----------|-----------------------|
|S2B_MSIL1C_20171209T150709_N0206_R082_T19QFA_20171209T195400|a6a9d67d-fbd5-47be-b5c7-92d680b5028b|
|S2B_MSIL1C_20171209T150709_N0206_R082_T19QGA_20171209T195400|2c6a75a4-7327-45b0-b493-ea9a40982b13|
|S2B_MSIL1C_20171209T150709_N0206_R082_T19QGV_20171209T195400|2590351c-a1ae-4592-9b3d-83358d8b13f1|
|S2B_MSIL1C_20171209T150709_N0206_R082_T19QHA_20171209T195400|87f334c4-1993-409a-bd46-79a58a8ba243|
|S2B_MSIL1C_20171209T150709_N0206_R082_T19QHV_20171209T195400|96c5aee0-68d9-4c11-8182-e78b8adca7c1|
|S2A_MSIL1C_20161219T150712_N0204_R082_T19QFV_20161219T150714|31d6900f-3164-4243-84f8-84d39982a4fe|

After setting up an account, the  unique id can be plug in the URL string to form the link for download. For example:
https://scihub.copernicus.eu/dhus/odata/v1/Products('a6a9d67d-fbd5-47be-b5c7-92d680b5028b')/$value

After downloading the data it is expected that the participants will be responsible for the merge and tiling of this imagery data as per the [NSG specifications for raster data](Profiles).