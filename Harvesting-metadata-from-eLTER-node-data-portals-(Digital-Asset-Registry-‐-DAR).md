_Will Bolton, Holger Villwock &amp; Johannes Peterseil_

Workflows title/id | Harvesting metadata on eLTER datasets and services from national eLTER Data Node (DN)
-- | --
Aim of workflow | The DAR is being developed as the central repository of digital assets of the RI, which includes datasets. Many national (and subnational) networks already host datasets in online catalogues, whose records should be available in the DAR while linking back to the original source.The harvesting workflow has been successfully tested with the SITES metadata portal (https://data.fieldsites.se/portal/) and will be extended to other metadata catalogues such as B2SHARE.
Workflow description | The SITES workflow is:once a week, check the SITES data portal sitemap (XML) for the current list of recordsfor each record (JSON-LD) in the list of type “Dataset”:if it has previously been imported, update it to reflect any changesif it has not previously been imported, create itsave import metadata (handle.net ID and modification time) to the recordAll records in the SITES portal have a handle.net persistent identifier which is used to match records in the SITES catalogue with records in the DAR.
Input / data types / data level | Metadata on biotic or abiotic observation datasets or services (e.g., OGC SOS, OGC SensorThing, OGC WMS/WFS) (Level 0)
Output /data types / data level | Registered metadata on biotic or abiotic observation datasets or services (e.g., OGC SOS, OGC SensorThing, OGC WMS/WFS) (Level 0) in the Digital Asset Register (DAR)
Roles | Data provider
IT components | Local metadata catalogueDigital Asset Register (DAR)
Identification of objects (PID) | Data objects and metadata needs to be identified by a persistent URI or PID); direct harvesting of DataCite metadata is done via DataCite DOI
Metadata requirements | In addition to the metadata provided by the local catalogue, information on the SO (eLTER vocabulary) and the linked eLTER facility (DEIMS.ID) needs to be provided. This is either read from the dataset metadata or needs to be annotated manually by the data provider reviewing the metadata record in the DAR.
GDPR and sensitivity | Not relevant for biotic and abiotic
EPIC | EPIC 1 Ingest and upload data objectsEPIC 2.1 Creation of metadata on data objectsEPIC 2.2 Harvesting of metadata on data objects

</div></b>

### Activity diagram
![CDN generic SO data workflow](https://github.com/eLTER-RI/eLTER-workflow-diagrams/blob/main/images/DAR_Metadata_harvesting.drawio.svg)

<a href="https://app.diagrams.net/?src=github#HeLTER-RI%2FeLTER-workflow-diagrams%2Fmain%2FDAR_Metadata_harvesting.drawio.xml" target="_blank">Edit</a> | <a href="https://github.com/eLTER-RI/eLTER-workflow-diagrams/blob/main/images/DAR_Metadata_harvesting.drawio.svg" target="_blank">Download as SVG</a>