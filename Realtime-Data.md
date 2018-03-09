At the moment, all of the data that are being used by InaSAFE realtime stored and sync in a BtSync folder. This to make it easy to be updated and shared.

## Realtime Ash
This folder contains template element for volcanic ash realtime

**Template version 4.8**

The InaSAFE Realtime Volcanic Ashuses this data:
Analysis data (available in BtSync Folder):

| Data          | Name          | Type  | Source  |
| ------------- | ------------- | ----- | ------- |
| Hazard | Voclanic Ash | Raster | Uploaded from website |
| Population | World Population | Raster | _/common/exposure/idn_population_200m_wgs84.tif_ |
| Place and Airport | Indonesia Airport and Place | Point | _/common/exposure/idn_places_wgs84.shp_ |
| Landcover | Indonesian Landcover | Polygon | _/ash/exposure/idn_landcover_250k_wgs84.shp_ |

Information in map report sorted by order from the topmost layer:

| Data        | File Name       | Details         |
| ----------- | --------------- | --------------- |  
| Volcano Crater | _/ash/context/idn_volcano_wgs84.shp_ |
| Place and Airport | _/common/exposure/idn_places_wgs84.shp_ |
| Ash Hazard | Uploaded | 
| Hillshade terrain | _/ash/context/idn_hillshade_wgs84.tif_ |


## Realtime Earthquake

**Template version 4.3**

The InaSAFE Realtime Earthquake uses this data (available in BtSync Folder):

| Data          | Name          | Type  | Source  |
| ------------- | ------------- | ----- | ------- |
| Hazard | Earthquake | Raster | Converted from grid.xml synced from BMKG server |
| Population | World Population | Raster | _/common/exposure/idn_population_200m_wgs84.tif_ |
| Place | Indonesia cities | Point | _/common/exposure/idn_places_wgs84.shp_ |


Information in map report sorted by order from the topmost layer:

| Data        | File Name       | Details         |
| ----------- | --------------- | --------------- | 
| City Point |  _/common/exposure/idn_places_wgs84.shp_ | This layer shows the place information |
| MMI contour | converted from analysis | This layer shows the grid MMI converted from the analysis result |
| District administration boundary | _	/common/context/idn_admin_boundaries_wgs84.shp_ | This layer shows the Jakarta district administration boundaries |
| Population Layer | _/common/exposure/idn_population_200m_wgs84.tif_ | This layer shows the Indonesian population |


## Realtime Flood
**Template version 4.5**

The InaSAFE Realtime Flood uses this data (available in BtSync Folder):

| Data          | Name          | Type  | Source  |
| ------------- | ------------- | ----- | ------- |
| Hazard | Flood | Vector | Synced from PetaBencana server |
| Population | Jakarta Population | Vector | _\flood\exposure\dki_jakarta_population_wgs84.shp.shp_ |
| Aggregation | Jakarta Village Boundary | Vector | _\flood\aggregation\dki_jakarta_village_boundary.shp_ |

Information in map report sorted by order from the topmost layer:

| Data        | File Name       | Details         |
| ----------- | --------------- | --------------- |  
| Displaced population with circle symbology | _/flood/aggregation/dki_jakarta_village_boundary.shp_ | This layer shows circles that represent the number of displaced people in each village. It uses the aggregation layer, but the style grabs the displaced information from the analysis result layer (aggregation summary) |
| Mask vector layer | _/flood/context/dki_jakarta_around_district_boundaries_wgs84.shp_ | This layer is to mask the other district outside Jakarta |
| Flood hazard | Flood | This layer shows where the flood is |
| District administration boundary | _/common/context/idn_admin_boundaries_wgs84.shp_ | This layer shows the Jakarta district administration boundaries |
| OSM Basemap | _/flood/context/jakarta.jpg_ | This is the basemap layer of Jakarta screen captured from the OpenStreetMap |