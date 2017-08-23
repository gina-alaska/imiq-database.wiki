## Description 
This table contains information on how data for a [[datastream]] was collected/qc'd. 

### notes
* if this is not available for a variable the not specified (methodid 1) value may be used in the [[datastreams]] table.

## Table Info 
|  column name  | data type | description | other requirements | 
| ------------- | --------- | ----------- | ------------------ |
| methodid | integer | primary key for table, auto incremented  | NOT NULL |
| methodname | character varying(255) | name of method | NOT NULL |
| methoddescription | text | description of method | NOT NULL |
| methodlink | character varying(500) | link to description of method | |