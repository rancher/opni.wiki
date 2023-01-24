# Workload Log Anomaly Detection

## Summary: 
When it comes to Kubernetes cluster setups, log messages consist of valuable information that  depict the current status of the cluster. However, often times in a working environment, when something is wrong with a cluster, there are too many log messages to parse through and a simple keyword search for error related keywords is not sufficient in detecting the central problem. This is where Opni log anomaly detection comes into play for workload logs. Users will be able to select workloads of interest and then train a Deep Learning model which will be used to infer on all logs from the selected workloads. This setup does require an NVIDIA GPU when it comes to training a model but if a model has already been trained, then inferencing can be done with solely the CPU. 

## Table of contents
* [Architecture](#Architecture)
* [Opni Ingest Plugin](#Opni-Ingest-Plugin)
* [Opni Preprocessing Service](#Opni-Preprocessing-Service)
* [Opni Workload DRAIN Service](#Opni-Workload-Drain-Service)
* [Opni AIOps Gateway](#Opni-AIOps-Gateway)
* [Opni Training Controller Service](#Opni-Training-Controller-Service)
* [Opni GPU Controller Service](#Opni-GPU-Controller-Service)
* [Opni CPU Inference Service](#Opni-CPU-Inference-Service)
* [Opni Opensearch Update Service](#Opni-Opensearch-Update-Service)
* [Scale and performance](#Scale-and-performance)
* [Security](#Security)
* [High availability](#High-availability)
* [Testing](#Testing)

## Architecture: 
![Workload Log Anomaly Detection Architecture](https://user-images.githubusercontent.com/8761010/213574354-28f2e262-3689-425f-a679-b873dc0f059d.jpeg)



## Opni Ingest Plugin
[Opni Ingest Plugin](https://github.com/rancher/opni/wiki/Opni-Ingest-Plugin)

## Opni Preprocessing Service
[Opni Preprocessing Service](https://github.com/rancher/opni/wiki/Opni-Preprocessing-Service)

## Opni Workload DRAIN Service
[Opni Workload DRAIN Service](https://github.com/rancher/opni/wiki/Opni-Workload-DRAIN-Service)

## Opni AIOps Gateway
[Opni AIOps Gateway](https://github.com/rancher/opni/wiki/Opni-AIOps-Gateway)

## Opni Training Controller Service
[Opni Training Controller Service](https://github.com/rancher/opni/wiki/Opni-Training-Controller-Service)

## Opni GPU Controller Service
[Opni GPU Controller Service](https://github.com/rancher/opni/wiki/Opni-GPU-Controller-Service)

## Opni CPU Inference Service
[Opni CPU Inferencing Service](https://github.com/rancher/opni/wiki/Opni-CPU-Inferencing-Service)

## Opni Opensearch Update Service
[Opni Opensearch Updating Service](https://github.com/rancher/opni/wiki/Opni-Opensearch-Updating-Service)
## Scale and performance: 
A description of how the system will be scaled and the expected performance characteristics, including any performance metrics that will be used to measure success.

## Security: 
A description of the security considerations for the system

## High availability: 
A description of how the system will be designed for high availability, including any redundancy or failover mechanisms that will be implemented.
Currently, the ingest plugin, preprocessing service, CPU Inferencing Service, and Opensearch Updating service are all designed in a manner where pods can be scaled up. The workload DRAIN service however does not support a proper HA setup because it keeps track of a local workload DRAIN cache so scaling up the pods will lead to several DRAIN caches being kept. 

## Testing: 
A description of the test plan, including any manual testing and steps to reproduce