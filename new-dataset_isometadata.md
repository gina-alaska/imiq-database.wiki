# Updating tables.isometadata
This table contains the project information for a dataset, as well as a topic category that identifies what kind of data is contained.

### tables.isometadata 
|  Column   | Data type | Description | Requirements | 
| ------------- | --------- | ----------- | ------------------ |
| metadataid | integer | primary key for table, auto incremented  | AUTO-INCREMENTED |
| topiccategory | character varying(255) | term from the topiccategorycv table| FOREIGN KEY (term from tables.topiccategorycv)<br>NOT NULL | 
| title | character varying(255) | Title of project | NOT NULL | 
| abstract | text | text of project abstract | NOT NULL |
| profileversion | character varying(255) | Profile version of metadata "ISO...."| NOT NULL |
| metadatalink | character varying(500) | web link to metadata source | |

Updates can be done using pgAdmin or Python.
Refer to the diagram below for the steps that need to be taken to update the tables.

![Review Metadata](./images/diagram2.png)

## Query Formats

To find topic catories already entered in tables.topiccategorycv, ordering the table by term:
```sql
SELECT * FROM tables.topiccategorycv ORDER BY term
```

If the needed term cannot be found in tables.topiccategorycv, the record will need to be added. To insert a new record into tables.topiccategorycv
```sql
INSERT INTO tables.topiccategorycv (term, definition) 
VALUES ('biota','Data associated with biological organisms');
```

To insert a new record into tables.isometadata:
```sql
INSERT INTO tables.isometadata (topiccategory, title, abstract, profileversion, metadatalink) 
VALUES ('inlandWaters', 'Distribution and Quantification of Water Within the 1002 Area, Arctic National Wildlife Refuge, Alaska', 'An inventory of lake basins in the 1002 area of the Arctic National Wildlife Refuge was conducted as part of an effort to develop a hydrologic database, map sources of water, and quantify water availability.  Using a recording fathometer, depth profile measurements were taken on 119 lakes within the 1002 area during the summer months of 1988, 1989, and 1990.  Fathometer output was used to construct lake contour maps, calculate volumes, and estimate winter water volumes beneath ice cover.  Total estimated volume of study lakes ranged from 55,382 acre-ft when free of ice to 3,366 acre-ft beneath seven feet of ice, the maximum ice thickness. In April, when ice thickness is at maximum, 90 percent of the available water is contained in nine of the 119 lakes surveyed. The lakes are not evenly distributed across the 1002 area. A large number of lakes are congregated near the mouth of the Canning River, and only two lakes are located in the region between the Katakturuk and Sadlerochit Rivers. During the winter months, winter water is more abundant in lakes than in pools located beneath ice hummocks along major river drainages of the 1002 area. Observation of fish presence in lakes was more frequent and widespread than previously suspected. Ninespine stickleback (Pungitius pungitius) were found in 34 of the 52 lakes (65%) surveyed in 1989.', 'ISO-____', 'http://alaska.fws.gov/fisheries/fish/Technical_Reports/t_1991_10.pdf');
```

To update an existing record in tables.isometadata:
```sql
UPDATE tables.isometadata
SET metadatalink='https://www.arlis.org/docs/vol1/FWS/1991/24776681.pdf'
WHERE
   metadataid = 1;
```
Before updating a record, it is good practice to do a select statement to make sure you are updating the expected record. <br><br>Once you have verified that the metadataid is correct, perform the update with the same WHERE clause that was used in the select statement.

<div style="text-align: left"> [< Previous](new-dataset_working-with-imiq-metadata-tables)</div>
<div style="text-align: right"> [Next >](new-dataset_sources)</div>
