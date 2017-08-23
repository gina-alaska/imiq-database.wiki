## Description 
This table holds the raw data values as uploaded to imiq. Each data value in the table is associated with a data stream via the datastreamid foreign key. Required values are the datavalue, localdatetime, utcoffset, and datastreamid. 
### notes
* An offsetvalue, and offsettypeid may also be provided to indicate things such as height of the measurement where offsettypeid indicates what the offset is. 
* For categorical values, like cloud cover, the datavalue should be set to null, and categoryid should be provided. 

## Table Info 
|  column name  | data type | description | other requirements | 
| ------------- | --------- | ----------- | ------------------ |
| valueid | integer | primary key for table, auto incremented | NOT NULL |
| datavalue | double precision | data value as provided by source, or NULL if value is categorical | |
| valueaccuracy | double precision | Measurement accuracy of the data value. | |
| localdatetime | timestamp without time zone | date and time for data value | NOT NULL |
| utcoffset | double precision | Timezone offset. I.E. -9 for AKST | NOT NULL | 
| qualifierid | integer | ID to lookup qualifier value in qualifiers table | |
| derivedfromid |integer | nteger identifier that references a record in the DerivedFrom table | |
| datastreamid |integer | ID for Datastream describing data | NOT NULL | 
| censorcode | character varying(50) | Indication of censoring from the CensorCodeCV controlled vocabulary. | |
| offsettypeid | integer | ID to look up offset type in offsettypes table | |
| offsetvalue | double precision | value of offset | |
| categoryid | integer | ID to look up category in categories table if data is categorical | |