Deploying the data-sharing process plugin to the DSF involves copying the process jar-file and configuring environment variables for the business process engine (BPE). Information of fixed issues and new features see [Release Notes v1.1.0.0](https://github.com/medizininformatik-initiative/mii-process-data-sharing/releases/tag/v1.1.0.0).

## Prerequisites

- A DSF installation of version 1.1.0 or higher. An installation guide can be found [here](https://dsf.dev/stable/maintain/install.html).


## Deployment 

- Add the [mii-process-data-sharing-1.1.0.0.jar](https://github.com/medizininformatik-initiative/mii-process-data-sharing/releases/download/v1.1.0.0/mii-process-data-sharing-1.1.0.0.jar) to the DSF BPE folder `/opt/bpe/process`:

  ```
   wget https://github.com/medizininformatik-initiative/mii-process-data-sharing/releases/download/v1.1.0.0/mii-process-data-sharing-1.1.0.0.jar
  ```

- Make sure the process is readable by the bpe user or group, for example by executing:  
  
    ```
    sudo chmod 440 mii-process-data-sharing-1.1.0.0.jar
    sudo chown root:bpe mii-process-data-sharing-1.1.0.0.jar
    ```
    
- Modify the process exclude config in `/opt/bpe/docker-compose.yml`:
    - **DIC:**
    ```diff
    @@ +45,1 @@
           DEV_DSF_BPE_PROCESS_EXCLUDED: |
    +        medizininformatik-initiativede_coordinateDataSharing|1.1
    +        medizininformatik-initiativede_mergeDataSharing|1.1
    ```
    - **DMS:**
    ```diff
    @@ +45,1 @@
           DEV_DSF_BPE_PROCESS_EXCLUDED: |
    +        medizininformatik-initiativede_coordinateDataSharing|1.1
    +        medizininformatik-initiativede_executeDataSharing|1.1
    ```
    - **HRP:**
    ```diff
    @@ +45,1 @@
           DEV_DSF_BPE_PROCESS_EXCLUDED: |
    +        medizininformatik-initiativede_mergeDataSharing|1.1
    +        medizininformatik-initiativede_executeDataSharing|1.1
    ```

    _Additional processes may be listed in your process exclude config._


## Configuration 

- The configuration of the data-sharing process is described [here](Process-Data-Sharing-Configuration-v1.1.x.x).


## Preparations & Starting the Data-Sharing Coordinate Process

- How to prepare the DIC CDS FHIR store before answering a manual user task and how to start the data-sharing coordinate process at a HRP is described [here](Process-Data-Sharing-Start-v1.1.x.x).