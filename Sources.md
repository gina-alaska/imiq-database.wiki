## Description 
This table contains the metadata for each source that has provided data in Imiq. Contact information is stored here. 

### notes
* Sources may be grouped together by the [[organizations]] table. 

## Table Info 
|  column name  | data type | description | other requirements | 
| ------------- | --------- | ----------- | ------------------ |
| sourceid  | integer | primary key for table, auto incremented  | NOT NULL |
| organization | character varying(255) | name of organization| NOT NULL |
| sourcedescription | text  | description of organization | NOT NULL | 
| sourcerole | character varying(50) | Notes whether the source is the 'originator', 'publisher' or both.  |NOT NULL |
| sourcelink | character varying(500) | link to source | |
| contactname | character varying(255) | name of primary source contact | NOT NULL |
| phone |character varying(255) | contact phone | NOT NULL DEFAULT |
| email | character varying(255) | contact email | NOT NULL |
| address | character varying(255) | contact address| NOT NULL |
| city | character varying(255) | contact  city | NOT NULL |
| state | character varying(255) | contact state | NOT NULL |
| zipcode | character varying(255) | contact zip code | NOT NULL |
| citation | text | source citation for data | NOT NULL |
| metadataid | integer | ID to entry in [[ISOmetadata]] table | NOT NULL | 
| updated_at | timestamp without time zone | data this row was updated | |