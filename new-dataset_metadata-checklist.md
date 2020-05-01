# Metadata checklist
Imiq is a historical collection of data that is used to create summary products. A careful review of metadata is a necessary part of the Imiq QA/QC process, since we are using datasets that are we are not the owners of.<br><br>
Metadata information can be broken into the following categories:<br>
* Dataset
* Site
* Parameter

## Dataset
The dataset metadata describes the entire dataset. If we are dealing with a dataset that includes multiple sites, the following would be the same for all sites.

| Metadata      | Description |
| ----------- | ----------- |
| Download date      | This can be used in the future to determine if we need to update our data.         |
| Citation information  | Important for determining if a new PI has taken over site/network management        |
| Contact information | Includes contact name, adddress, email, phone, URL. This information is useful to check peridiocally for updated/new datasets.        |

## Site
The metadata that is the same for all parameters. 

| Metadata      | Description |
| ----------- | ----------- |
| Site location | decimal degrees        |
| Elevation | meters       |
| Timestep | hourly, daily, every 15 mintues, etc.        |
| Timezone | Check to see if the timezone is using standard time, since the offset from UTC could change through out the year if this is not the case.       |
| Missing markers | There could be multiple missing markers. For example a marker to indicate if the data was never collected (no sensor installed for part of the time period or sensor broken) or if QA/QC indicated that the data was determined to be bad and it was pulled       |
| Incidents | anything that has been noted: including fires, frequent bear attacks to sensors, needed to relocate due to flooding, battery died      |

## Parameters
Sensors can collect data for multiple parameters at the same height, or collect data for the same parameter at different depths. <br><br>It is important to keep track of what type of sensor is being used, and if possible, when it was last calibrated. In some QA/QC instances, the sensor metadata would lower the quality of the datavalues.

| Metadata      | Description |
| ----------- | ----------- |
| Sensor information | brand and callibration requirements      |
| Method information | How the raw data was modified during QA/QC to either derive parameters or other changes.        |
| Offsets | Height or depth the parameter was collected. This is important for creating summary data.      |
| Parameters | The type of value that is being collected. It can be either numerical or categorical     |
| Flags | Anything that impacts the datavalue, such as ice for discharge     |



[< Previous](new-dataset_working-with-imiq-metadata-tables)
[Next >](new-dataset_working-with-imiq-metadata-tables)


