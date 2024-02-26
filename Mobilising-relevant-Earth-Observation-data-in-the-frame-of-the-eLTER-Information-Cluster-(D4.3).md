_adapted from Micha Silver &amp; Carmela Marangi (Silver et al., 2023)_

Workflows title/id | Mobilising relevant Earth Observation data in the frame of the eLTER Information Cluster
-- | --
Aim of workflow | The workflow aims to provide relevant EO data products for the area of an eLTER facility. The input data layers have to be cropped to the boundary of the eLTER sites or platforms, to make the information available for successive integration in research activities at the site scale. This includes cropping as well as pre-processing to contribute to the formation of an information cluster and to overcome the issues related to different native time and space resolutions of multiple data layers.
Workflow description | The starting point of the analysis carried out in WP4 has been the identification of simple variables of common interest, i.e., whose use is recurrent in many research activities performed at the eLTER sites. Examples are Land Cover, NDVI, Digital Elevation Models. Part of these variables have well known sources of known quality offering also some processing tools. As a result of this preliminary analysis, three simple variables have been selected :Land Surface Temperature (LST at 1000 m spatial resolution and 8 day temporal resolution);NDVI / EVI (NDVI and EVI at 250 m spatial resolution and 16 day temporal resolution)Land cover (Landcover from CORINE for the years 2000, 2006, 2012, and 2018)The EO data was prepared and uploaded to the CEH Datalabs infrastructure. This included code in the R programming environment and data covering the above sample eLTER sites. Datasets of both NDVI and Land Surface Temperature (LST) were acquired from the NASA MODIS satellite covering the decade from 2010 - 2020. Plots of average NDVI and average LST for each site were prepared. In addition, code was prepared to clip the CORINE land cover data to the boundary of each site. Both the resulting cropped datasets and the code to prepare this data were all uploaded to Datalabs for use by the community (Silver et al., 2023). Data are used on-demand (implemented) or can be ingested in the eLTER Central Data Node for later access (to be implemented).
Input / data types / data level | site boundaries of the eLTER facilities (provided by the DEIMS-API)Land Surface Temperature (LST at 1000 m spatial resolution and 8 day temporal resolution);NDVI / EVI (NDVI and EVI at 250 m spatial resolution and 16 day temporal resolution)Land cover (Landcover from CORINE for the years 2000, 2006, 2012, and 2018)
Output /data types / data level | cropped EO data products for the eLTER facility or interest
Roles | Data user
IT components | eLTER DataLabsDEIMS-SDR APIeLTER Digital Asset RegistereLTER Central Data NodeeLTER Vocabularies
Identification of objects (PID) | If cropped datasets are stored in the eLTER Central Data Node, a DOI will be issued.If cropped datasets are used on-demand, no DOI will be issued and reference to the original datasets is provided as part of the provenance.
Metadata requirements | Provision of the provenance information (data source and processing steps) as part of the metadata is needed.
GDPR and sensitivity | Not relevant
EPIC | EPIC 1 Ingest and upload data objects (if stored in the CDN)EPIC 2.1 Creation of metadata on data object (if stored in the CDN)EPIC 3.2 Provenance trackingEPIC 5 Creation of eLTER data products

</div></b>

### Activity diagram
![CDN generic SO data workflow](https://github.com/eLTER-RI/eLTER-workflow-diagrams/blob/main/images/D4.3_EO_gen_workflow.drawio.svg)

<a href="https://app.diagrams.net/?src=github#HeLTER-RI%2FeLTER-workflow-diagrams%2Fmain%2FD4.3_EO_gen_workflow.drawio.xml" target="_blank">Edit</a> | <a href="https://github.com/eLTER-RI/eLTER-workflow-diagrams/blob/main/images/D4.3_EO_gen_workflow.drawio.svg" target="_blank">Download as SVG</a>