# Updating tables.sources
The tables.sources table contains metadata that applies to all of the sites
for a single source.



## tables.sources
|  Column   | Data type | Description | Requirements | 
| ------------- | --------- | ----------- | ------------------ |
| sourceid  | integer | primary key for table, auto incremented  | AUTO-INCREMENTED |
| metadataid | integer | metadataid for record that associates with source. | NOT NULL (FOREIGN KEY tables.isometadata) | 
| organization | character varying(255) | Organization name| NOT NULL |
| sourcedescription | text  | Organization description | NOT NULL | 
| sourcerole | character varying(50) | The datasets's orginator, publisher, funder. This can be the same origanization or multipe. |NOT NULL |
| sourcelink | character varying(500) | Source URL| |
| contactname | character varying(255) | Source contact information, which can be an organization and not a person | NOT NULL |
| phone |character varying(255) | Contact phone |  |
| email | character varying(255) | Contact email | NOT NULL |
| address | character varying(255) | Contact address| NOT NULL |
| city | character varying(255) | Contact  city | NOT NULL |
| state | character varying(255) | Contact state | NOT NULL |
| zipcode | character varying(255) | Contact zip code | NOT NULL |
| citation | text | Citation for data. | NOT NULL |
| updated_at | timestamp without time zone | Download timestamp for the dataset.| NOT NULL (should always be entered even though database doesn't require) |

Updates can be done using pgAdmin or Python.
Refer to the diagram below for the steps that need to be taken to update the tables.

![Review Metadata](./images/diagram3.png)

## Query Formats
To insert a new record into tables.sources:
```sql
INSERT INTO tables.sources (organization, sourcedescription, sourcerole, sourcelink, contactname, phone, email, address, city, state, zip code, citation, metadataid, updated_at)
VALUES ('University of Alaska-Fairbanks, International Arctic Research Center', 'UAF-Arctic Transitions in the Land Atmosphere System (ATLAS) weather station data posted on UAF INE WERC website (Seward Peninsula and North Slope)', 'originator', 'http://ine.uaf.edu/werc/projects/atlas/atlas.html' 'Jessica Cherry', '907-474-5730','jcherry@IARC.UAF.edu', 'P.O. Box 757335', 'Fairbanks', 'Alaska', '99775', 'Cherry J. and Hinzman, L.D., [year of retrieval], Climate data from Seward Peninsula and North Slope Hydrology Research projects. University of Alaska Fairbanks, International Arctic Research Center. URL: http://ine.uaf.edu/werc/projects Fairbanks, Alaska, variously paged.', 0, '2014-08-25 14:52:46.403);
```
To update an existing record in tables.sources:
```sql
UPDATE tables.sources
SET email = 'jecherry2@alaska.edu',
    phone is null
WHERE
    sourceid=34
```
Before updating a record, it is good practice to do a select statement to make sure you are updating the expected record. <br><br>Once you have verified that the sourceid is correct, perform the update with the same WHERE clause that was used in the select statement.

<div style="text-align: left"> [< Previous](new-dataset_isometadata)</div>