## Description 
This table documents the Metadata used for a particular project to partially comply with ISO 19115

### notes

## Table Info 
|  column name  | data type | description | other requirements | 
| ------------- | --------- | ----------- | ------------------ |
| metadataid | integer | primary key for table, auto incremented  | NOT NULL |
| topiccategory | character varying(255) | A value from the [[topiccategorycv]] table| NOT NULL | 
| title | character varying(255) | Title of project | NOT NULL | 
| abstract | text | text of project abstract | NOT NULL |
| profileversion | character varying(255) | Profile version of metadata "ISO...."| NOT NULL |
| metadatalink | character varying(500) | web link to metadata source | |