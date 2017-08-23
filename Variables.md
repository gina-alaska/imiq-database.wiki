## Description 
Individual variables for data

### notes
* each source gets its own set of variables
* variables for the same measurement, but different time intervals should be their own thing

## Table Info 
|  column name | data type | description | other requirements | 
| ------------ | --------- | ----------- | ------------------ |
| variableid | integer | primary key for table, auto incremented  | NOT NULL |
| variablecode | character varying(50) | unique code for variable | NOT NULL |
| variablename | character varying(255) | variable name |  NOT NULL |
| variabledescription | text | description of variable | |
| speciation | character varying(255) | Speciation code, which is selected from the SpeciationCV  | NOT NULL |
| variableunitsid | integer | ID to a units type in [[units]] table| NOT NULL |
| samplemedium | character varying(255) | Sample medium, which is selected from the SampleMediumCV  | NOT NULL |
| valuetype | character varying(255) | Value type, which is selected from the ValueTypeCV  | NOT NULL DEFAULT |
| isregular | boolean | Indicates whether data are from a regularly sampled time-series  | NOT NULL |
| timesupport | double precision | Interval of measure. | NOT NULL |
| timeunitsid | integer | ID to a time units type in [[units]] table | NOT NULL |
| datatype| character varying(255) | Data type, which is selected from the DataTypeCV | NOT NULL 
| generalcategory | character varying(255) | General category, which is selected from the GeneralCategoryCV | NOT NULL |
| nodatavalue | double precision | missing data value | NOT NULL |