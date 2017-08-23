## Description 
This table contains information on instrumentation used to collect data.

### notes
* unknown may be used if not supplied

## Table Info 
|  column name  | data type | description | other requirements | 
| ------------- | --------- | ----------- | ------------------ |
| deviceid | integer | primary key for table, auto incremented  | NOT NULL |
| devicename | character varying(255) | name or model of device | NOT NULL |
| serialnumber | character varying(50) | device serial number | |
| dateactivated | date | date device was activated | |
| datedeactivated | date | date device was deactivated | |
| comments | text | comments | |