# Summary
This section describes the table mapping from the LIMS Oracle database, to the MongoDB documents. In many cases, the MongoDB key names are modified from the Oracle column names, to reflect the correct English translation of the underlying meaning.

## Patient Medical Records

The relationships between various tables in Oracle, with respect to patient records, are shown below:

![CRM table relationships in Oracle](https://github.com/geneseeq/data-migration/blob/master/Table%20Mapping/CRM_TABLES.jpg)

The following diagram shows the relationship between the MongoDB documents related to patient medical records, and their corresponding Oracle tables and columns.

![Patient Medical Records Data Translation Table](https://github.com/geneseeq/data-migration/blob/master/Table%20Mapping/patient_records_data_translation.jpg)