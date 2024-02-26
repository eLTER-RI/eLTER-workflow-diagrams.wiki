_Christoph Wohner &amp; Johannes Peterseil_

Workflows title/id | Provision and publication of geo-spatial data
-- | --
Aim of workflow | Storing and publishing geo-spatial data resulting from eLTER facilities (e.g., habitat maps, EO data products calculated for the area of interest) using the Central Data Node capabilities.
Workflow description | Potential workflow for standardised geodata products (see Fig. XX) (A)Sites provide geodata based on data specification as defined by eLTER, e.g., geopackage file with particular column names and data typesFiles are stored in a defined storage location according to defined naming conventions consisting of, e.g., DEIMS.ID, SO id, time rangeData is imported into a geodatabase (potentially there are separate geodatabases for the different data products)Data in database is shared using standardised geodata services such as WMS and WFSMetadata is generated automatically based on information linked to the data product, e.g., author, data licence, method description, etc. Potential workflow for unstandardised geodata (B)Data file is stored and described in persistent data storage, e.g., in B2Share under LTERThe DAR automatically fetches metadata from B2Share and creates a recordFile-based access is ensured but service based access is not available
Input / data types / data level | For workflow for the provision of geodata, a broad distinction can be made between:Standardised geodata products that are based on SOs (A)Less standardised geodata products probably collected in the scope of research projects (B)
Output /data types / data level | Geo-spatial data provided as OGC WMS/WFS
Roles | Data provider
IT components | eLTER Central Data NodeeLTER Digital Asset RegistereLTER Vocabulary Service
Identification of objects (PID) | Persistent identification of data layers by the eLTER Central Data Node
Metadata requirements | Documentation of the data layer (including provenance and processing pipelines)
GDPR and sensitivity | Not relevant
EPIC | EPIC 1 Ingest and upload data objectsEPIC 2.1 Creation of metadata on data objectsEPIC 3.1 Quality control and data manipulationEPIC 3.2 Provenance tracking

</div></b>

### Activity diagram
![CDN generic SO data workflow](https://github.com/eLTER-RI/eLTER-workflow-diagrams/blob/main/images/DAR_Metadata_harvesting.drawio.svg)

<a href="https://app.diagrams.net/?src=github#HeLTER-RI%2FeLTER-workflow-diagrams%2Fmain%2FDAR_Metadata_harvesting.drawio.xml" target="_blank">Edit</a> | <a href="https://github.com/eLTER-RI/eLTER-workflow-diagrams/blob/main/images/DAR_Metadata_harvesting.drawio.svg" target="_blank">Download as SVG</a>