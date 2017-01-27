Select a city around which missing wikidata ids are to be added for neighbourhoods and suburbs. 

Example: Stuttgart, Germany

![screen shot 2017-01-20 at 3 03 39 pm](https://cloud.githubusercontent.com/assets/17143802/22242421/599251c2-e249-11e6-9225-180398a71b14.png)

_Stuttgart boundary in OpenStreetMap_

From the map scale, estimate visually a radius from the centre to cover the entire admin boundary. From the image above, a radius of ~10 km from the centre of the city would cover the extents of boundary.

Note down the `Wikidata` *id* from the properties in OpenStreetMap or search for the particular city in Wikidata.

![screen shot 2017-01-20 at 3 12 54 pm](https://cloud.githubusercontent.com/assets/17143802/22242426/5c354c5e-e249-11e6-970d-2231a782f7da.png)

_Wikidata entity for Stuttgart_


### Setting up the tool:
Clone the repository GitHub [mapbox/wikimama](https://github.com/mapbox/wikimama) to your local machine. Refer [README.md](https://github.com/mapbox/wikimama/blob/master/README.md) for the detailed instructions on cloning the repository

_Note:Make sure you are using `Node` version >= 6

### Prepare input file

Open a text editor and enter the following details city for which Wikidata information has to be linked for neighbourhoods in a format similar to `City, longitude, latitude, wikidata_id, radius, lookupdistance` and save the file as `input.csv`. Save the input file under the same directory where the repository was cloned. 

Description of the following fields from input file:

_City_: name of the city for which the neighbourhoods around it are looked for

_Longitude_: Longitude value at the centre of the city

_Latitude_: Latitude value at the centre of the city

_wikidata_id_: Wikidata id of the city

_Radius_: Distance to query from the centre of the city

_Threshold distance_: Maximum distance around OSM feature which needs to be looked for potential wikidata matches. For example, when looking for a match for a neighbourhood, this value could go low upto 2 km. But when looking for a match for a country or so, this value can go high upto 500 km.

Note: See an [example](https://github.com/mapbox/wikimama/blob/master/test/fixture.csv) input file under test folder.

![screen shot 2017-01-20 at 3 32 47 pm](https://cloud.githubusercontent.com/assets/17143802/22242429/5fe567bc-e249-11e6-81de-cb0a7e85b944.png)

### Running the tool

Run the command as in _README_, `node batch-match.js --file input.csv`

The Wikimama tool essentially queries both OSM and Wikidata platforms and fetches all the neighbourhoods around city specified in the input. It runs a match based on geographic distance and Levenshtein distance. It finally writes the possible matches into a CSV for manual verification. 

### Output
Check the directory for a file by name `output.csv`. Import the csv file into a spreadsheet package. Use basic filtering and sorting to prepare the list to add missing Wikidata tags to corresponding OSM features.

![screen shot 2017-01-23 at 11 47 41 am](https://cloud.githubusercontent.com/assets/17143802/22242435/62131200-e249-11e6-98e5-04fd028d52d7.png)


The following are descriptions for the fields in output.csv.

_city_ - Name of the city that has been queried for

_distance_  - Distance between co-ordinates from Wikidata and OSM platforms in kilometre.  Lower the value of distance, higher probability of being the exact match. Usually the distance would be within 2 kilometre. In exceptional edge cases, due to error in Wikidata co-ordinate, the features with larger distance would still form an exact match. 

_score_ - Score  is the value obtained after comparing the name string from both the platforms. Ideally if the string is exactly the same in both the OSM and Wikidata, the score would be 100. But there are cases where the Wikidata entry exist for a feature without any name fields in Wikidata but is the exact match. For this case, the `Score` would be `0` but might be an exact match based on the Wikipedia page linked with Wikidata entity.

*osm_name* - Name of the feature in OpenStreetMap obtained from `name` tag in OpenStreetMap

*place_label* - Name of the feature from Wikidata

*wikidata_url* - Link to open Wikidata page for the corresponding feature.

*location* - Geometry of the feature

_osm_id_ - id of the feature in OpenStreetMap

*osm_type* - type of the feature in OpenStreetMap. It would be usually node, way or relation

*place* - type of OSM feature obtained from `place` tag in OpenStreetMap. (Ex.: city, town, neighbourhood, suburb, tourism, etc. )

*JOSM_url* - Link to open JOSM editor and allows to add the tag easily with a popup with the keys and values filled from spreadsheet.

The results of all possible matches for the corresponding OSM feature could be verified manually and added to OpenStreetMap using the JOSM url. 

### Verifying and adding Wikidata tags
- Check distance, score and name labels from OpenStreetMap and Wikidata for the corresponding feature and make sure to link only the exact match
- Open JOSM editor and use JOSM url to quickly add the Wikidata tag to OSM.


