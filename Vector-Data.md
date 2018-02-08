Vector data to be used in the plugfest is based on the Ground-Warfighter Geospatial Data Model (GGDM 3.0), which is based on the NSG model. Various files were created following this model to be used by participants to create GeoPackage or vector files to be served via a WFS.

The Entity Catalog, available as an [Excel File](https://portal.opengeospatial.org/files/?artifact_id=77705), provides information about the features names and enumeration values.

The data region is based on Puerto Rico. It contains:
* USGS Puerto Rico data for trails, airport points, runways, and some surface areas including counties, a forest, wilderness and preserve.
* US Transportation Data from which Heliport points were pulled from airport data, ports and anchorages pulled from port data and restricted to the Puerto Rico area.
* US Maritime data for maritime limits restricted to Puerto Rico area.
* US Census Bureau coastlines restricted to land/water boundaries for the Puerto Rico area.

Data files in different formats following the GGDM 3.0 model are as follows:

* Composite ArcGIS [File Geodatabase](https://portal.opengeospatial.org/files/?artifact_id=77655). It contains [features classes holding feature subtypes](File--Geodatabase-Feature-Classes) 
* [JSON File](https://portal.opengeospatial.org/files/?artifact_id=77654) 