At the moment, all of the data that are being used by InaSAFE realtime stored and sync in a BtSync folder. This to make it easy to be updated and shared.

## Realtime Ash
The data used by the Ash Realtime are:
1. Hazard: Uploaded by user
2. Exposure data:

   a. Place Data and Airport Data (_common\Exposure\IDN_Airport_Place_Merged.shp_) (to be confirmed)

   b. Raster Population data (_common\Exposure\WorldPop_200m.tif_)

   c. Landcover data (_ash\Exposure\IDN_Landcover_250K_WGS84.shp_)

3. Aggregation: not used

In the map template, this is the order of the layer to be shown from the top most layer:
1. Airport data
2. Place data
3. Volcanic ash raster layer
4. Terrain data

## Realtime Earthquake
The data used by the Earthquake Realtime are:
1. Hazard: Earthquake data from BMKG automatic connection
2. Exposure data:

   a. Place Data (_common\Exposure\IDN_Airport_Place_Merged.shp_) (to be confirmed). Eventhough the layer also contain airport information, it will be filtered in the templating side.

   b. Raster Population data (_common\Exposure\WorldPop_200m.tif_)

3. Aggregation: not used

In the map template, this is the order of the layer to be shown from the topmost layer:
1. Place Data 
2. Contour
3. Raster population

## Realtime Flood
The data used by the Flood Realtime are:
1. Hazard: Flood data from PetaBencana api
2. Exposure data:

   a. Jakarta vector population (/flood/exposure/_DKI_Jakarta_Population_Dukcapil_2013_WGS84.shp_)

3. Aggregation: not used

In the map template, this is the order of the layer to be shown from the topmost layer:
1. Flood data
2. Administration boundary
3. Raster population