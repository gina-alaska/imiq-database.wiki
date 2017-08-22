## Description 
This table contains information on sites where data was collected. 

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
| localprojectionid | integer | | |
| posaccuracy_m | double precision | | |
| state character | varying(255) | | |
| county character | varying(255) | | |
| comments | text | | |
| latlongdatumid | integer | |  NOT NULL |
| geolocation | text | | |
| locationdescription | text | | |
| updated_at | timestamp without time zone | | |