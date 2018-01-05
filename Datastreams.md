## Description
Datasteams contain references to all metadata needed to describe as set data in the [[datavalues|Datavalues]] table. Required values are datastreamname, siteid, variableid, deviceid, and methodid. 

### notes  
* bdate, and edate ,may be set/ updated after data is added to the datavalues table by using the UPDATE_Datastreams_addDates.sql script.

## Table Info 
|  column name  | data type | description | other requirements | 
| ------------- | --------- | ----------- | ------------------ |
| datastreamid | integer | primary key for table, auto incremented  | NOT NULL |
| datastreamname | character varying(255) | Name of datastream |  NOT NULL |
| siteid | integer | ID to a site the [[sites]] table | NOT NULL |
| variableid | integer | ID to variable in [[variables]] table | NOT NULL |
| fieldname | character varying(50) | Field name of incoming datastream.  | COLLATE pg_catalog."default" |
| deviceid | integer | ID to the device used to gather data in [[devices]] table | NOT NULL |
| methodid | integer | ID to description of method used to gather data in the [[methods]] table | NOT NULL |
| comments | text | a comment may be provided| |
| qualitycontrollevelid | integer | Integer identifier that references a record in the QualityControlLevels table | |
| rangemin | numeric(8, 2) | Minimum threshold value for a sensor | |
| rangemax | numeric(8, 2) | Maximum threshold value for a sensor | |
| annualtiming | character varying(255) | Annual timing of data collection.  | |
| downloaddate | date | date data was acquired from source | |
| bdate | character varying(10) | date of earliest data value | Set by running https://github.com/gina-alaska/imiq-database/blob/master/python_utilities/sql/UPDATE_Datastreams_addDates.sql |
| edate | character varying(10) | date of last data value | Set by running https://github.com/gina-alaska/imiq-database/blob/master/python_utilities/sql/UPDATE_Datastreams_addDates.sql |