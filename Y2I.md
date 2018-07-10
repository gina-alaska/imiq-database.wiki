## Config file format

* name: Name of output .sql file.
* sql comment: Comments for sql out file.
* mode: The mode to open the output file as. 'w' or 'a' for write or append.
* schema: Schema to perform operations on. Always 'tables' for Imiq.
* table: Table  in schema to insert to.
* length: The length of the table that is to be created. Can be a number or a dictionary containing the key of_file with the value a csv filename who's length will be used.
* columns: A list of columns( represented as dictionaries ) to insert into the table
  * name: Name of column to insert
  * source: source csv file, or 'imiq' to indicate the source is a site id in the imiq database.
  * value: Value to insert, A scaler or the Name of column from source. Set to 'null' for a blank field
  * dtype: datatype of column, Value will be converted to this type
  * scaler: An optional scaler to apply to the value
  * format: Format to use if dtype is datetime. ie. “%d/%m/%Y %H:%M”
  * function: Not yet implemented, but the function to use when source is imiq. currently always get_datastreamid
    * sitecode: 
    * variablecode: 
    * imiq_login: 
* special conditions: A list of special condition dictionaries containing conditions, and result.  If the columns in the condition dictionary are all match their values, the columns in the result dictionary are set to their 
respective values. Example: {condition: {DataValue: ' '},result: {DataValue : NULL, CategoryID: 290} so If the DataValue in a row is ' ' the the DataValue for that row is set to NULL, and its CategoryID to 290.

* infiles: Dictionary of in csv files to to read. Each in file is a dictionary itself that should contain the following:
  * skiprows: Row number or list of row numbers to skip
  * columns: List of columns to read
  * skipnan: A column name,  for each row IF the value in the skipnan column is nan, do not load the row. 

### Example file:
```
name: new-data.sql
sql comment: some data to inset
mode: w
schema: tables
table: datavalues
length: 
    of_file: data.csv
columns:
    - 
        name: DataValue
        source: data.csv
        value: data
        dtype: float
        scaler: 10
    - 
        name: LocalDateTime
        source: data.csv
        value: date
        dtype: datetime
        format: '%d/%m/%Y %H:%M'
    - 
        name: UTCoffset
        source: None
        value: 8
        dtype: int

special conditions:
    - {condition: {DataValue: -9999},result: {DataValue : NULL}}
    - {condition: {DataValue: 0},result: {DataValue : NULL} }
           
infiles:
    data.csv:
        skiprows: 0
        columns: [date,data,flag]
        skipnan: data

```
