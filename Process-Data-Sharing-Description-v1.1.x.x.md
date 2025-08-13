The data-sharing process can be used by a Health Research Platform (HRP) to coordinate the project results aggregation from Data Integration Centers (DIC) using a Data Management Site (DMS). The infrastructure and communincation messages on which the process is based can be seen in the following figure. The organizations use the [Data Sharing Framework (DSF)](https://dsf.dev) for deployment and execution of the process.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/data-sharing-v1.1.x.x-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="figures/data-sharing-v1.1.x.x-light.svg">
  <img alt="Data-Sharing: Process Figure" src="figures/data-sharing-v1.1.x.x-light.svg">
</picture>

In the following descriptions is important to differentiate between the *DSF FHIR server* and the *CDS FHIR store*. The DSF FHIR server contains all FHIR resources of the DSF needed for process flow and the CDS FHIR store (shown as database symbol in the process figure) contains the project results (i.e. the actual data) to be transmitted. These are two different FHIR servers.

The data-sharing process in `v1.1.x.x` is composed of 3 different subprocesses:


## Data-Sharing: Coordinate Process

The data-sharing **coordinate process** is used at a HRP to prepare and coordinate a data transmission of a specific project result from DICs to a DMS. This subprocess performs the following steps:

- Start the data-sharing merge subprocess at the correspondig DMS.
- Start the data-sharing execute subprocess at the DICs participating in the specific project.
- Receive a notification about successfully transmitted or missing data transfer Bundles from a DIC to the DMS.
- If configured: Notification of the HRP via e-mail about successfully transmitted or missing data transfer Bundles from a DIC to the DMS.
- Prolong the data extraction period if not enough data transfer Bundles were received by the DMS from DICs.
- Notify the DMS to start merging of received data transfer Bundles after the date extraction period has expired.
- Close the data extraction period at a DIC if no data transfer Bundle was received at the DMS when starting to merge received data transfer Bundles.
- Receive the url from the DMS for researchers to access the final merged project result.


## Data-Sharing: Execute Process

The data-sharing **execute process** is used at a DIC to prepare and initiate a data transmission of a specific project result to a DMS. This subprocess performs the following steps:

- Manually release the project results on the CDS FHIR store.
- Read the project results from a dedicated CDS FHIR store.
- Validate the project results and create a data transfer Bundle.
- Download the public-key from the DMS and encrypt the data transfer Bundle.
- Provide the encrypted data transfer Bundle on the local DSF FHIR server for the DMS.
- Receive and store a receipt whether the DMS was able to successfully or erroneous retrieve the data transfer Bundle from the local DSF FHIR server.
- If configured: Notification of the DIC via e-mail about the successful or erroneous provisioning of the transfer Bundle. An error message is sent if errors occur.
- Automatically delete the encrypted data transfer Bundle on the local DSF FHIR server after 45 minutes or if errors occur.
- Receive a message from the HRP to stop the process if the data extraction period has expired and no project results were provided to the DMS.


## Data-Sharing: Merge Process

The data-sharing **merge process** is used at a DMS to download and store results of a specific project from participating DIC, merge all received results after a predefined extraction period and to provide a final merged project result to researchers. This subprocess performs the following steps:

- During process deployment: store a public-key Bundle on the local DSF FHIR server (if not already exists) to be used by a DIC for encryption of results to be transmitted.
- Download a data transfer Bundle from a DIC DSF FHIR server.
- Decrypt the data transfer Bundle using the private-key of the DMS.
- Validate the data transfer Bundle.
- Store the resources contained in the data transfer Bundle on the dedicated CDS FHIR store.
- If configured: Notification of the DMS via e-mail about the successful storage of resources included in the data transfer Bundle and the corresponding links to access these resources.  An error message is sent if errors occur.
- Send a receipt whether the DMS was able to successfully or erroneous download the data transfer Bundle from the DIC DSF FHIR server.
- Communicate successfully received data transfer Bundles from a DIC to the HRP.
- Receive a notification about missing data transfer Bundles from a DIC.
- If configured: Notification of the DMS via e-mail about missing data-sets from DIC.
- Merge the received resources included in the individual data transfer Bundles to a final project result when requested by the HRP.
- Manually release the final merged project result.
- Communicate the url to the HRP for researchers to access the final merged project result.