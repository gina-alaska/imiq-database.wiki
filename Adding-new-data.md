# Overview

New data from sources is stored in the [[datavalues]] table. In order add data you must first create a [[datastreams]] for the data. These datastreams track metadata related to the various values in the datavalues table. 

To create a datastream you must create entries, or find existing suitable values, from the [[variables]], [[sites]], [[devices]], and [[methods]] tables. The site and variable are absolutely required, but devices and methods have fields indicating unknown/not specified available. 

to create an entry in the [[sites]] table you need to have an entry in the [[sources]] table. Theses sources indicate where the data came from and have info linking to a entry in the [[isometadata]] table describing the project.

# Example Work Flow

A new source has data for Imiq. The new source has 6 sites with 2 variables (air temperature, and precipitation) each. Datastreams will need to be created for each. This will involve several steps. 

## Adding a new source

Adding a new source means updating the [[ISOMetadata]] table and [[Sources]] Table. 

First add the ISOMetadata, a metadataid will be automatically created by the insert statement. 

```
INSERT INTO tables.ISOMetadata (topiccategory, title, abstract, profileversion, metadatalink) 
VALUES (<category>, 'EXAMPLE DATA PROJECT', 'This is an example data project...', <metadata version>, 'dataexample.com');
```

Then get the metadataid value that was created.

```
SELECT metadataid FROM tables.ISOMetadata where title = 'EXAMPLE DATA PROJECT';
```

Finally you can add the source. The sourceid will be automatically be generated. 

```
INSERT INTO tables.sources (organization, sourcedescription, sourcerole, sourcelink, contactname, phone, email, address, city, state, zip code, citation, metadataid, updated_at)
VALUES ('EXAMPLE SOURCE', 'An example source', <role>, 'dataexample.com', 'Bill Williams', '555-5555', 'Bill@email.com', '123 data st.', 'Dataville', 'AK', 99775, 'Williams, Bill. "Data". 2017',  <metadataid>, NOW());
```

## Add the sites.

With the source add you can add the sites.

First get the sourceid. 

```
SELECT sourceid FROM tables.sites WHERE organization='EXAMPLE SOURCE';
```

Then add the sites. The site ids will be auto generated. 

```
INSERT INTO tables.sites (sitecode, sitename, spatialcharacteristics, sourceid, ...
```



