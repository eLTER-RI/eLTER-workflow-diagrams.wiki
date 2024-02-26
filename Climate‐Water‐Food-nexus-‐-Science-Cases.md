_Christian Poppe, Nikolaos Nikolaidis &amp; Alexandre Belleflamme_

The scope of the Climate-Water-Food nexus Science Case is to establish a workflow and to demonstrate how site data, e.g., from eLTER but also possibly from other RIs, as well as third party data (e.g., remote sensing data) can be integrated into numerical models (as forcing data or via data assimilation techniques) or used as calibration and validation of these models to answer scientific questions about ecosystem functioning and services. In particular, tasks 8.3 and 9.3 aim to analyse the response and resilience of ecosystems to drought events at the site and catchment scale and on the pan-European scale, respectively.

Workflows title/id | Multi-source data processing for modelling
-- | --
Aim of workflow | The aim of the workflow is to retrieve and identify data from multiple sources, to process and combine them so that they can be ingested by models to produce high level, synthesised data products.
Workflow description | Once the data needs for one model have been identified, the required data are retrieved, possibly from multiple sources. If the data are not already harmonised (i.e., quality checked, gap filled, with consistent units, etc.), they undergo a harmonisation process including steps like unit conversion (to the units needed by the model) and time aggregation (to the input time step of the model). Then, a gap filling procedure is applied, e.g., for time series through interpolation, or on the basis of available proxy variables. This step might require the retrieval of additional data, which have to undergo the same process. The obtained preprocessed data are then quality controlled (e.g., by time aggregation for checking mean values, statistics; by visual inspection; by comparison with reference datasets and the literature). Note that these steps can be skipped if the data are already available as harmonised, quality controlled data products. Finally, the data are stored and formatted to the requirements of the model (e.g., file and data format). The compiled dataset can then be ingested by the model to produce, after some postprocessing (e.g., synthesis, time aggregation, unit conversion, data and file formatting), high level data products.
Input / data types / level | Raw or already processed (harmonised) data products from sites (eLTER, other RIs), from remote sensing, from other models (e.g., reanalysed atmospheric forcing) - data levels 0-3
Output /data types / level | new high level, synthesised data products, continuous in time, at site, catchment, … pan-European scale - data level 3
Roles | data user, modeller
Supporting components | DEIMS-SDR, CDN, EcoSense, Data Labs, HPC System
PID (if relevant) | Required for the resulting level 3 data product
Metadata connections | All processing steps, in particular transformation (units), aggregation (in time and/or space), gap filling, model name and version should be included in the metadata of the final data product.
GDPR relevance | Not relevant
EPIC | EPIC 5 Creation of eLTER Data Products

</div></b>

### Activity diagram
![CDN generic SO data workflow](https://github.com/eLTER-RI/eLTER-workflow-diagrams/blob/main/images/DP_CWF_T8.3_workflow_8.3_9.3.drawio.drawio.svg)

<a href="https://app.diagrams.net/?src=github#HeLTER-RI%2FeLTER-workflow-diagrams%2Fmain%2FDP_CWF_T8.3_workflow_8.3_9.3.drawio.drawio.xml" target="_blank">Edit</a> | <a href="https://github.com/eLTER-RI/eLTER-workflow-diagrams/blob/main/images/DP_CWF_T8.3_workflow_8.3_9.3.drawio.drawio.svg" target="_blank">Download as SVG</a>