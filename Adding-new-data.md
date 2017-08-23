# Overview

New data from sources is stored in the [[datavalues]] table. In order add data you must first create a [[datastreams]] for the data. These datastreams track metadata related to the various values in the datavalues table. 

To create a datastream you must create entries, or find existing suitable values, from the [[variables]], [[sites]], [[devices]], and [[methods]] tables. The site and variable are absolutely required, but devices and methods have fields indicating unknown/not specified available. 

to create an entry in the [[sites]] table you need to have an entry in the [[sources]] table. Theses sources indicate where the data came from and have info linking to a entry in the [[isometadata]] table describing the project.