## Description 
This table contains information on sites where data was collected. Required fields are sitecode, spatialcharacteristics, sourced, and latlongdatumid.

### notes

## Table Info 
|  column name  | data type | description | other requirements | 
| ------------- | --------- | ----------- | ------------------ |
| siteid | integer | primary key for table, auto incremented  | NOT NULL |
| sitecode | character varying(50) | Unique text code for site | NOT NULL |
| sitename | character varying(255) | Site name used by organization that collects data | |
| spatialcharacteristics | character varying(50) | Indicates whether site is a point, polygon, linestring | NOT NULL | 
| sourceid | integer | ID to find source in [[source]] table| NOT NULL |
| verticaldatum | character varying(255) | vertical datum from the [[verticaldatumcv]] table | |
| localprojectionid | integer | integer identifier that references a record in the SpatialReferences table. | |
| posaccuracy_m | double precision | Accuracy of position in meters | |
| state | character varying(255) | state or territory where site is located| |
| county | character varying(255) | County or country where site is located | |
| comments | text | comments on site | |
| latlongdatumid | integer | All datums should be in WGS84 which has an id of 3|  NOT NULL |
| geolocation | text | geolocation of site | |
| locationdescription | text | description of location | |
| updated_at | timestamp without time zone | time the current record was last updated | |