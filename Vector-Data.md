## Introduction
Vector data to be used in the plugfest is based on the Ground-Warfighter Geospatial Data Model (GGDM 3.0), which is based on the [NSG Application Schema (NAS) version 7](https://nsgreg.nga.mil/doc/view?i=81104&month=2&day=9&year=2016). Various files were created following this model to be used by participants to create GeoPackage or vector files to be served via a WFS.

The NAS Model Entity Catalog provides a set of features, attributes and enumeration values to be used when encoding vector information. It is provided here as an [Excel File](https://portal.opengeospatial.org/files/?artifact_id=77705). It can be used by participants to understand better the data that each feature type can hold. 

## Layers
The data region is based on Puerto Rico. The datasets contain the following layers:
* USGS Puerto Rico data for roads and trails, airports, rivers, selected buildings, built-up areas, and some surface areas including runways, counties, a forest, cemeteries and conservation areas.
* US Transportation Data from which Heliport and Water Aerodrome points pulled from airport data; ports and anchorages pulled from port data. 
* US Maritime data for maritime limits restricted to Puerto Rico area.
* US Census Bureau coastlines restricted to land/water boundaries for the Puerto Rico area.

**The complete list of features is available [here](File--Geodatabase-Feature-Classes)**. Note that the data files only provide a subset of the NAS recommended features. 

## Data download in different formats
Data is available in the following formats:

* [GML](https://portal.opengeospatial.org/files/?artifact_id=77716) 
* Composite ArcGIS (10.1+) [File Geodatabase](https://portal.opengeospatial.org/files/?artifact_id=77715) in flattened mode with feature datasets and [features classes](File--Geodatabase-Feature-Classes) with no subtypes. 
* [JSON](https://portal.opengeospatial.org/files/?artifact_id=77717) 
* [GeoJSON](https://portal.opengeospatial.org/files/?artifact_id=77718)
* [CSV](https://portal.opengeospatial.org/files/?artifact_id=77719)