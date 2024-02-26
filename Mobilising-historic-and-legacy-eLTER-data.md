_Johannes Peterseil &amp; Ulf Mallast_

Workflows title/id | Register historic and legacy eLTER data (Level 0) in the Digital Asset Register (DAR)
-- | --
Aim of workflow | Mobilising historic and legacy observation data from eLTER facilities is one of the aims of the eLTER RI and network. The workflow describes the provision of a single dataset or service to be registered in the central eLTER data catalogue, the Digital Asset Register (DAR). These data objects are locally curated and quality controlled historic eLTER data and can encompass any biotic or abiotic datasets and services of relevance for the eLTER RI and network. In general, the datasets and services provide data for a SO that have not been observed using the basic or prime method as defined by the SO protocols and methods. Quality control and data format transformation is applied on the local level before sharing the data with the wider scientific community.
Workflow description | A single dataset or a range of datasets is selected to be catalogued in the central eLTER data catalogue. Harvesting of the metadata by the DAR is done based on DataCite DOI and accompanying metadata or by the URI provided (machine readable metadata is a requirement). If datasets or services are available online, the metadata record is registered in the DAR. If reference to the SO as well as to the eLTER facility is not provided within the metadata, this information needs to be manually annotated by the data provider using the DAR. If datasets are not available online (e.g., only internal data provision in a database, which is not accessible for external users), the datasets needs to be transformed using the eLTER Data Specification and shared via a trusted and persistent repository also issuing a DataCite DOI and providing rich metadata descriptions, e.g., B2SHARE, Zenodo, Pangea. Dataset metadata are then harvested by the DAR using the DataCite DOI and DataCite metadata schema. The workflow ends when the metadata are registered in the DAR and the dataset is findable via the eLTER central data catalogue.
Input / data types / data level | Metadata on biotic or abiotic observation datasets or services (e.g., OGC SOS, OGC SensorThing, OGC WMS/WFS) (Level 0)
Output /data types / data level | Registered metadata on biotic or abiotic observation datasets or services (e.g., OGC SOS, OGC SensorThing, OGC WMS/WFS) (Level 0) in the Digital Asset Register (DAR)
Roles | Data provider
IT components | Local metadata catalogueDigital Asset Register (DAR)trusted and persistent data storage component (criteria: DOI issuing, e.g., B2SHARE, Zenodo, Pangea)
Identification of objects (PID) | Data objects and metadata needs to be identified by a persistent URI or PID); direct harvesting of DataCite metadata is done via DataCite DOI
Metadata requirements | In addition to the metadata provided by the local catalogue, information on the SO (eLTER vocabulary) and the linked eLTER facility (DEIMS.ID) needs to be provided. This is either read from the dataset metadata or needs to be annotated manually by the data provider reviewing the metadata record in the DAR.
GDPR and sensitivity | Not relevant for biotic and abiotic
EPIC | EPIC 1 Ingest and upload data objectsEPIC 2.1 Creation of metadata on data objectsEPIC 2.2 Harvesting of metadata on data objects

</div></b>

### Activity diagram
![CDN generic SO data workflow](https://github.com/eLTER-RI/eLTER-workflow-diagrams/blob/main/images/DAR_DataSubmission_legacyData.drawio.svg)

<a href="https://app.diagrams.net/?src=github#HeLTER-RI%2FeLTER-workflow-diagrams%2Fmain%2FDAR_DataSubmission_legacyData.drawio.xml" target="_blank">Edit</a> | <a href="https://github.com/eLTER-RI/eLTER-workflow-diagrams/blob/main/images/DAR_DataSubmission_legacyData.drawio.svg" target="_blank">Download as SVG</a>