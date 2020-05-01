# Working with Imiq Metadata Tables
Recall that Imiq metadata can be broken into the following categories:
* Dataset
* Site
* Parameters

## Datasets
The following Imiq tables contain metadata that relate to an entire dataset.
| Table      | Description |
| ----------- | ----------- |
| tables.topiccategorycv      | Used by tables.isometadata to lookup topic category field. New topic categories can be added, as needed          |
| tables.isometadata      | Metadata for project and assigned topic category for dataset        |
| tables.sources      | Metadata for source that is managing data. Note the download date is in a field called 'updated       |

## Table Definitions
It is important to know the structure of each of the tables before attempting any updates. <br><br>All columns with NOT NULL are required values when updating or adding records to the table, while the others are optional. 

<div style="text-align: left"> [< Previous](new-dataset_metadata-checklist)</div>
<div style="text-align: right"> [Next >](new-dataset_isometadata)</div>




