_Will Bolton &amp; Johannes Peterseil_
Workflows title/id | Extraction of eLTER facility data based on third party data portal
-- | --
Aim of workflow | Ecosystem research on hydrological and biogeochemical processes of ecosystems strongly relies on measurements of in-situ gas flux data, e.g., to quantify the effect of water deficits on ecosystem functions and health. The need to validate complex ecosystem models increases the importance of easy access, assessment, and download of harmonised datasets of multiple observation networks (e.g., FLUXNET and ICOS) that can currently just be accessed individually. Aiming for this, we developed a prototype demonstrator for gas flux data from such networks and stations corresponding to eLTER or provided by co-located eLTER sites.
Workflow description | The workflow ingests metadata and selected variables from the gasflux networks for a chosen eLTER Site, visualises them and offers a direct data download in the eLTER data format (Peterseil & Geiger, 2020). The user selects an eLTER facility of interest to retrieve and harmonise the data. Assignment of the eLTER facility to the FLUXNET or ICOS sites is done by information provided in DEIMS-SDR and/or analysis of the geolocation based on the site boundaries provided. Data are transformed from the FLUXNET data format to the eLTER Data Specification for direct data use. Currently, no re-sharing of the resulting datasets is implemented. As part of the workflow, a basic provenance pointing out the source and manipulation of the dataset is provided. The workflow is implemented in the eLTER DataLabs using R-Shiny as end user interface. No authentication is needed. We tested some capabilities, which can be upgraded for the implementation of the Information Clusters. The use case and workflows are described in more detail in the deliverable D4.1 (Peterseil et al., 2022). For the time being, the workflow was implemented using downloads of the selected base datasets.
Input / data types / data level | Quality controlled and harmonised gasflux data products from ICOS and FLUXNETFLUXNET 2015 dataset (Pastorello et al., 2020)Drought 2018 dataset provided by ICOS (Drought 2018 Team, and ICOS Ecosystem Thematic Centre., 2020)If ingested into an eLTER data product workflow, these data are considered as level 0.
Output /data types / data level | structural harmonised datasets following the eLTER Data specification. After transformation, data are considered as level 1
Roles | Data user
IT components | eLTER DataLabs (through ShinyApp), DEIMS-SDR API
Identification of objects (PID) | Currently not considered, as these are preliminary and transformed datasets which are not republished. If they are ingested in a data product, the resulting data product will be DOI-ed and referenced to the input sources as part of the provenance chain.
Metadata requirements | Provenance of the extraction pipeline is recorded in the provenance metadata. This needs to be passed with the data and ingested, if higher level data products are generated.
GDPR and sensitivity | Not relevant
EPIC | EPIC 3.1 Quality control and data manipulation (format transformation)EPIC 3.2 Provenance trackingEPIC 5 Creation of eLTER data product (Level 0)

</div></b>

### Activity diagram
![CDN generic SO data workflow](https://github.com/eLTER-RI/eLTER-workflow-diagrams/blob/main/images/D4.1_Extraction_ICOS-FLUXNET.drawio.svg)

<a href="https://app.diagrams.net/?src=github#HeLTER-RI%2FeLTER-workflow-diagrams%2Fmain%2FD4.1_Extraction_ICOS-FLUXNET.drawio.xml" target="_blank">Edit</a> | <a href="https://github.com/eLTER-RI/eLTER-workflow-diagrams/blob/main/images/D4.1_Extraction_ICOS-FLUXNET.drawio.svg" target="_blank">Download as SVG</a>