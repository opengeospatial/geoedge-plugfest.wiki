## Overview
The plugfest provides a set of scenarios to ensure that clients and servers are able to communicate properly. 

*Data and Service providers* are expected to:
* Pass the validation test
* Provide data following the guidelines of the wiki

The *clients* will perform a series of queries expressed in the scenarios spreadsheets. 

## Data and Service Providers

### Using OGC Validation Tools
For Data and Service providers there are 2 ways to use the OGC Validation tools:

**Option 1**: Using the OGC Beta Validation Portal. 
   * Go to the [OGC Validation Web Site](http://cite.opengeospatial.org/te2/)
   * Select the tests you want to run.
      * NSG GeoPackage
      * NSG WFS 2.0 Profile
      * NSG WMTS 1.0 Profile
      * DGIWG Web Map Service (DGIWG WMS)

**Option 2**: Locally install the OGC validation tools using [Docker](https://github.com/opengeospatial/teamengine-docker).  

## Data Guidelines 
* Data and Servers provided to the plugfest must be based on the [data described in the wiki].(https://github.com/opengeospatial/geoedge-plugfest/wiki/Data)
* The Data and Servers links should be send to Luis Bermudez who will post the data and links in the wiki keeping the originators anonymous.
* 

## Data Users 
### Clients should perform the scenario tests available in the the scenarios spreadsheet adhering with these guidelines:
   * One file should be provide for each server of data sources that is being tested.
   * Clients will have one week to perform all tests
   * If any issues are encountered while testing they should be logged directly in the [GitHub Wiki](https://github.com/opengeospatial/geoedge-plugfest/wiki)
   * 