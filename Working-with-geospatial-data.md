Working With Geospatial Data topics:
* [Handling Geospatial Data in Excel Files](#excel)
* [Handling Geospatial Data in WGS84](#wgs84)
* [Handling Geospatial Data in Other Geocoordinate Systems](#non_wgs84)
* [Publishing Geospatial Data](#geo_publishing)
* [KML Customization](#kml)

Tutorial Data:
* [geo_2007.owl](data/geo_2007.owl)
* [point_mixed_srid.csv](data/point_mixed_srid.csv)
* [point_no_srid.csv](data/point_no_srid.csv)
* [point_no_srid_one_coordinate_system.csv](data/point_no_srid_one_coordinate_system.csv)
* [Well_Data.xls](data/Well_Data.xls)
* [Line.csv](data/Line.csv)
* [Polygon.csv](data/Polygon.csv)

<!--
  -- #excel
  -->

## <a id="excel"></a>Handling Geospatial Data in Excel Files

This section describes how to import Excel files and obtain your desired geospatial data precision. 

Before importing an Excel file to IDS, your cell format needs to be set at the desired decimal place. For example, if the decimal places for the columns Latitude and Longitude are set to 6, the imported worksheet in IDS shows 6 decimal places like the figures below.
  
[[images/geoimage1.png|center|frame|]]
[[images/geoimage2.png|center|frame|]]
On the other hand, if the decimal place is set to 2 for the column Latitude and is set to 6 for the column Longitude, the imported worksheet in IDS shows 2 decimal places for Latitude and 6 decimal places for Latitude like the figures below.
[[images/geoimage3.png|center|frame|]]

<!--
  -- #wgs84
  -->

## <a id="wgs84"></a>Handling Geospatial Data in WGS84
This section describes how to model geospatial data in WGS84 geocoordinate system.

**Example 1. Model WGS84 points**
* Import “Well_Data.xls” and then import “geo_2007.owl”
 [[images/geoimage4.png|center|frame|]]
 [[images/geoimage5.png|center|frame|]]

* Select “OWL Ontology” to confirm the file format
 [[images/geoimage6.png|center|frame|]]

* Successfully import the ontology (“geo_2007.owl”)
 [[images/geoimage7.png|center|frame|]]

* Click on the top-left corner of the target worksheet and then click on “Show Model” 
 [[images/geoimage8.png|center|frame|]]
 [[images/geoimage9.png|center|frame|]]

* Click on the red dot on top of the latitude column to start modeling your data
* Click on “Edit” to select a semantic type for the latitude column
* Note that the red box below shows your modeling history. If you have never modeled this data before, your IDS will not show any history.
 [[images/geoimage10.png|center|frame|]]
 
* Click “Browse” 
 [[images/geoimage11.png|center|frame|]]

* Select “geo2003:lat” and click “Submit”
 [[images/geoimage12.png|center|frame|]]

* Click “Browse” 
 [[images/geoimage13.png|center|frame|]]

* Select “gml:Point” and click “Submit”
 [[images/geoimage14.png|center|frame
|]]

* ”Latitude” column is modeled
 [[images/geoimage15.png|center|frame|]] 

* Do the same for the “Longitude” column
* Choose “geo2003:long” and “gml:Point” (or “gml:Point#”, such as “gml:Point1”)
 [[images/geoimage16.png|center|frame|]]
 
* Both the “Latitude” and “Longitude” columns are modeled
* Click on the Google Earth icon to see your data in browser (optional, this function will send data to Google)
 [[images/geoimage17.png|center|frame|]] 
 [[images/geoimage18.png|center|frame|]]

**Example 2. Model the column that contains both longitude and latitude (in this order)**
* Import “Well_Data.xls” and then import “geo_2007.owl”

* Click on the top-left corner of the target worksheet and then click on “Show Model”
* Click on the red dot on top of the “LongLat” column to start modeling your data
 [[images/geoimage19.png|center|frame|]] 

* Choose “gml:pos” and “gml:Point” (or “gml:Point#”, such as “gml:Point1”)
 [[images/geoimage20.png|center|frame|]]
 
* Click on the Google Earth icon to see your data in browser (optional, this function will send data to Google)
 
**Example 3. Model every column with AutoModel**
* After you model your point columns, click on the top-left corner of the target worksheet and then click on “AutoModel”
[[images/geoimage21.png|center|frame|]] 

* Now every column is automatically modeled using the column names
 [[images/geoimage22.png|center|frame|]]

*  Click on the Google Earth icon to see your data in browser (optional, this function will send data to Google)
[[images/geoimage23.png|center|frame|]] 

**Example 5. Model Line Data in Well-Known Text (WKT)**
* Import “Line.csv” and then import “geo_2007.owl”

* Click on the top-left corner of the target worksheet and then click on “Show Model”

* Click on the red dot on top of the column “Line” to start modeling your data
* Select “gml:posList” for the property and “gml:LineString” for the class of the semantic type
[[images/geoimage24.png|center|frame|]]
[[images/geoimage25.png|center|frame|]] 
 
* Click on the Google Earth icon to see your data in browser (optional, this function will send data to Google)
 [[images/geoimage26.png|center|frame|]]

**Example 6. Model Polygon Data in Well-Known Text (WKT)**
* Import “Polygon.csv” and then import “geo_2007.owl”

* Click on the top-left corner of the target worksheet and then click on “Show Model”
* Click on the red dot on top of the column “st_astext” to start modeling your data
 [[images/geoimage27.png|center|frame|]]

* Select “gml:posList” for the property and “gml:Polygon”for the class of the semantic type
[[images/geoimage28.png|center|frame|]]

* Click on the Google Earth icon to see your data in browser (optional, this function will send data to Google)
 [[images/geoimage29.png|center|frame|]]

<!--
  -- #non_wgs84
  -->

## <a id="non_wgs84"></a>Handling Geospatial Data in Other Geocoordinate Systems

**Example 1. Use the SRID column in your dataset to specify the geocoordinate system**
* Import “point_mixed_srid.csv” and then import “geo_2007.owl”
 [[images/geoimage30.png|center|frame|]]

* Model the “x” and “y” columns as longitude and latitude
 [[images/geoimage31.png|center|frame|]]

* Model the “srid” column as follows: 
* Select “karma_geospatial:hasSRID” for the property of the semantic type
 [[images/geoimage32.png|center|frame|]]

* Select “karma_geospatial:SpatialReferenceSystem” for the class of the semantic type
 [[images/geoimage33.png|center|frame|]]

* Modeling result
 [[images/geoimage34.png|center|frame|]]

*  Click on the Google Earth icon to see your data in browser (optional, this function will send data to Google)
[[images/geoimage35.png|center|frame|]] 

**Example 2. Add a column to the worksheet to specify a SRID for your dataset (every row in your dataset use the same geocoordinate system)**
* Import “point_no_srid_one_coordinate_system.csv” and then import “geo_2007.owl”
 [[images/geoimage36.png|center|frame|]]

* Click on the top-right corner of the last column of your worksheet and click on “Add Column”
 [[images/geoimage37.png|center|frame|]]
 [[images/geoimage38.png|center|frame|]]
 
* Click on the link “Click to see SRID List” to find the SRID that identifies the geocoordinate system of your datasets
 [[images/geoimage39.png|center|frame|]]

* Enter a name for this SRID column (you can use any text without space) and set the “Default Value” to the SRID you found
 [[images/geoimage40.png|center|frame|]]
 [[images/geoimage41.png|center|frame|]]
 
*  Model the worksheet
 [[images/geoimage42.png|center|frame|]]

*  Click on the Google Earth icon to see your data in browser (optional, this function will send data to Google)
 [[images/geoimage43.png|center|frame|]]

**Example 3. Add a column to the worksheet to specify multiple SRID for your dataset (NOT every row in your dataset use the same geocoordinate system)**
* Import “point_no_srid.csv” and then import “geo_2007.owl”
 [[images/geoimage44.png|center|frame|]]

* Click on the top-right corner of the last column of your worksheet and click on “Add Column”
 [[images/geoimage45.png|center|frame|]]

* Enter a name for this new column (you can use any text without space) and leave the “Default Value” empty
 [[images/geoimage46.png|center|frame|]]

* Click on the bottom-right corner of each cell in the new column click on “Edit”
 [[images/geoimage47.png|center|frame|]]

* Enter the SRID for this row
 [[images/geoimage48.png|center|frame|]]
 [[images/geoimage49.png|center|frame|]]
 
* Add a SRID to every row and model worksheet 
[[images/geoimage50.png|center|frame|]]
*  Click on the Google Earth icon to see your data in browser (optional, this function will send data to Google)
 [[images/geoimage51.png|center|frame|]]

<!--
  -- #geo_publishing
  -->

## <a id="geo_publishing"></a>Publishing Geospatial Data
**Export geospatial data to KML and Shapefiles**
* Import “Well_Data_Sheet1” and  “geo_2007.owl” and then model your worksheet
* Click on the top-left corner of your worksheet and click “Export to SpatialData”
 [[images/geoimage52.png|center|frame|]]

* Click on the “SPATIAL DATA” link to download the zipped KML and Shapefile
 [[images/geoimage53.png|center|frame|]]

* Unzip and open the KML file to see your result (optional) 
 [[images/geoimage54.png|center|frame|]]
 [[images/geoimage55.png|center|frame|]]

**Export data to Access MDB**
* Import “Well_Data_Sheet1” and  “geo_2007.owl” and then model your worksheet
* Click on the top-left corner of your worksheet and click “Export to MDB”
 [[images/geoimage56.png|center|frame|]]

* Click on the “ACCESS MDB” link to download the Access MDB file
 [[images/geoimage57.png|center|frame|]]
<!--
  -- #kml
  -->

## <a id="kml"></a>KML Customization
**Customize Feature Labels for KML**
* Import “Well_Data_Sheet1” and  “geo_2007.owl” and then model your worksheet
 [[images/geoimage58.png|center|frame|]]

* Click on the red dot on the column you will use as the “Label” in your KML file (we use the column “WELL” in this example)
* Click “Edit” to modify the semantic type
 [[images/geoimage59.png|center|frame|]]

* Select “karma_geospatial:hasKMLLabel” as the “Property” 
 [[images/geoimage60.png|center|frame|]]

* Select “karma_geospatial:KMLCustomization” as the “Class” 
 [[images/geoimage61.png|center|frame|]]
 [[images/geoimage62.png|center|frame|]]

*  Click on the Google Earth icon to see your data in browser (optional, this function will send data to Google)
 [[images/geoimage63.png|center|frame|]]

**Customize Feature Icons for KML**
* Import “Well_Data_Sheet1” and  “geo_2007.owl” and then model your worksheet
 [[images/geoimage64.png|center|frame|]]

* Click on the red dot on the column you will use to specify individual icon categories in your KML file (we use the column “WELLNAME” in this example)
* Click “Edit” to modify the semantic type
 [[images/geoimage65.png|center|frame|]]

* Select “karma_geospatial:hasKMCategory” as the “Property” 
 [[images/geoimage66.png|center|frame|]]

* Select “karma_geospatial:KMLCustomization” as the “Class” 
 [[images/geoimage67.png|center|frame|]]
 [[images/geoimage68.png|center|frame|]]

*  Click on the Google Earth icon to see your data in browser (optional, this function will send data to Google)
 [[images/geoimage69.png|center|frame|]]

* You can specify both the KML label and category at the same time
[[images/geoimage70.png|center|frame|]]