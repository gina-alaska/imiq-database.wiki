## Description
Datasteams contain references to all metadata needed to describe as set data in the [[datavalues|Datavalues]] table. Required values are datastreamname, siteid, variableid, deviceid, and methodid. 

### notes  
* bdate, and edate ,may be set/ updated after data is added to the datavalues table by using the BLA VLA BAL script.

## Table Info 
|  column name  | data type | description | other requirements | 
| ------------- | --------- | ----------- | ------------------ |
| datastreamid | integer | primary key for table, auto incremented  | NOT NULL |
| datastreamname | character varying(255) | Name of datastream | COLLATE pg_catalog."default", NOT NULL |
| siteid | integer | ID to a site the [[sites]] table | NOT NULL |
| variableid | integer | ID to variable in [[variables]] table | NOT NULL |
| fieldname | character varying(50) | | COLLATE pg_catalog."default" |
| deviceid | integer | ID to the device used to gather data in [[devices]] table | NOT NULL |
| methodid | integer | ID to description of method used to gather data in the [[methods]] table | NOT NULL |
| comments | text | a comment may be provided| COLLATE pg_catalog."default" |
| qualitycontrollevelid | integer | | |
| rangemin | numeric(8, 2) | | |
| rangemax | numeric(8, 2) | | |
| annualtiming | character varying(255) | | COLLATE pg_catalog."default" |
| downloaddate | date | date data was acquired from source | |
| bdate | character varying(10) | date of earliest data value | Set by running FIND THE NAME script, COLLATE pg_catalog."default"|
| edate | character varying(10) | date of last data value | Set by running FIND THE NAME script, COLLATE pg_catalog."default"|