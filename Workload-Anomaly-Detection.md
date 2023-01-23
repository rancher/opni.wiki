# Workload Anomaly Detection

## Summary: 
When it comes to Kubernetes cluster setups, log messages consist of valuable information that  depict the current status of the cluster. However, often times in a working environment, when something is wrong with a cluster, there are too many log messages to parse through and a simple keyword search for error related keywords is not sufficient in detecting the central problem. This is where Opni log anomaly detection comes into play for workload logs. Users will be able to select workloads of interest and then train a Deep Learning model which will be used to infer on all logs from the selected workloads. This setup does require an NVIDIA GPU when it comes to training a model but if a model has already been trained, then inferencing can be done with solely the CPU. 

## Table of contents
* [Architecture](#Architecture)
* [Opni Ingest Plugin](#Ingest-Plugin)
* [Scale and performance](#Scale-and-performance)
* [Security](#Security)
* [High availability](#High-availability)
* [Testing](#Testing)

## Architecture: 
![Workload Log Anomaly Detection Architecture](https://user-images.githubusercontent.com/8761010/213574354-28f2e262-3689-425f-a679-b873dc0f059d.jpeg)

## Opni Ingest Plugin
### Description
Opensearch ingest plugin which does some processing of incoming log messages before sending it over to the Opni preprocessing service via Nats.
### Programming Languages
* Java
### Diagram
    [to do]
### Responsibilities
* Denote incoming log messages into Opensearch as either workload, control-plane, Rancher or Longhorn logs. 
* Send over logs to Opni preprocessing service through Nats 
### Input and output interfaces
| Nats Subject Name           | Description             
|-----------------------------|-------------------------
| `raw_logs`       `          | The logs received from the raw_logs Nats subject come from the ingest plugin.         
| `model_workload_parameters` | The payload received from the model_workload_parameters Nats subject is a nested JSON dictionary with the workloads of interest selected by the user. This payload is sent by the training controller service when the user updates the watchlist of workloads/ The preprocessing service will then take the payload  
### Restrictions/limitations
* Processes documents one by one and sends them over to Nats subject.
### Performance issues
### Test plan
  * Unit tests
  * Integration tests
  * e2e tests
  * Manual testing


## Scale and performance: 
A description of how the system will be scaled and the expected performance characteristics, including any performance metrics that will be used to measure success.

## Security: 
A description of the security considerations for the system

## High availability: 
A description of how the system will be designed for high availability, including any redundancy or failover mechanisms that will be implemented.

## Testing: 
A description of the test plan, including any manual testing and steps to reproduce