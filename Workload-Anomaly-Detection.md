# Workload Anomaly Detection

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
[Opni Preprocessing Service](https://github.com/rancher/opni/wiki/Opni-Preprocessing-Service:-Workload)

## Opni Workload DRAIN Service
[Opni Workload DRAIN Service](https://github.com/rancher/opni/wiki/Opni-Workload-DRAIN-Service)

## Opni AIOps Gateway
[Opni AIOps Gateway](https://github.com/rancher/opni/wiki/Opni-AIOps-Gateway)

## Opni Training Controller Service
[Opni Training Controller Service](https://github.com/rancher/opni/wiki/Opni-Training-Controller-Service)

## Opni GPU Controller Service
### Description
Manages the GPU within the cluster. If a training job is submitted, utilize the GPU for training a new Deep Learning model. Otherwise, utilize the GPU for inferencing. 
### Programming Languages
* Python
### Diagram
    [to do]
### Responsibilities
* Train a new Deep Learning model using GPU.
* Inference on workload logs with a Deep Learning model using a GPU.
* Send over inferred log messages to workload DRAIN service to be put into cache.
### Input and output interfaces
#### Input
| Component                      | Type                       | Description                                                                                                                                                                    |
|--------------------------------|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| model_update                   | Nats subject               | When a new Deep Learning model has been trained and is ready for inferencing, the GPU controller is subscribed to this Nats subject so that it can then load the latest model. |
| gpu_service_inference_internal | Nats subject               | Within the GPU controller, the training controller will send any logs through this Nats subject to be inferred on using the GPU.                                               |
| gpu_service_running            | Nats request/reply subject | The GPU controller receives a request through the gpu_service_running Nats subject and it will reply that it is running.                                                       |
| gpu_service_training_internal  | Nats subject               | The GPU controller will receive payload from this Nats subject and then will run a training job.                                                                                                  |

#### Output
| Component                      | Type                       | Description                                                                                                                                                                             |
|--------------------------------|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| model_update                   | Nats subject               | When a new Deep Learning model has been trained and is ready for inferencing, the GPU controller publishes to this Nats subject.                                                        |
| gpu_trainingjob_status         | Nats subject               | When a new Deep Learning model has been trained, the GPU controller service publishes "JobEnd" to this Nats subject                                                                     |
| gpu_service_running            | Nats request/reply subject | The GPU controller receives a request through the gpu_service_running Nats subject and it will reply that it is running.                                                                |
| model_inferenced_workload_logs | Nats subject               | After inferencing on the logs it receives, the GPU inferencing service publishes to the model_inferenced_workload_logs Nats subject which will be read by the workload DRAIN service. |
### Restrictions/limitations
* Requires an NVIDIA GPU configured on the cluster.
### Performance issues
### Test plan
  * Unit tests
  * Integration tests
  * e2e tests
  * Manual testing

## Opni CPU Inferencing Service
### Description
The Opni CPU Inferencing Service will infer on logs using just a CPU if the user has removed the GPU from their cluster.
### Programming Languages
* Python
### Diagram
    [to do]
### Responsibilities
* Inference on logs using a CPU
* Send over inferred logs to the workload DRAIN service to be put in the cache. 
### Input and output interfaces
#### Input
| Component             | Type         | Description                                                                                                                                                     |
|-----------------------|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| model_update          | Nats subject | When a new Deep Learning model has been trained and is ready for inferencing, the CPU inferencing service will receive a message to download the latest model.. |
| opnilog_workload_logs | Nats subject | The CPU inferencing service is subscribed to the `opnilog_workload_logs` to receive the logs that need to be inferred on.                                       |

#### Output
| Component                      | Type                       | Description                                                                                                                                                                                                                             |
|--------------------------------|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| gpu_service_inference          | Nats request/reply subject | When the CPU service receives logs that need to be inferred on, it will submit a request to the training controller service through this Nats subject to determine if the GPU controller can be used.                                   |
| model_inferenced_workload_logs | Nats subject               | Once the CPU inferencing service has inferred on the logs that were a part of the payload, it will publish the results back to the `model_inferenced_workload_logs` Nats subject which is to be received by the workload DRAIN service. |

### Restrictions/limitations
### Performance issues
* CPU inferencing is not as fast as GPU inferencing.
### Test plan
  * Unit tests
  * Integration tests
  * e2e tests
  * Manual testing

## Opni Opensearch Update Service
### Description
This service will update Opensearch with inferred logs and log templates. 
### Programming Languages
* Python
### Diagram
    [to do]
### Responsibilities
* Updates Opensearch index "logs" with insights for each log message with anomaly level and log template matched.
* Updates Opensearch index "templates" with information such as the log template and example of a log message that matches that template.
### Input and output interfaces
#### Input
| Component       | Type         | Description                                                                                                                                                                         |
|-----------------|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| inferenced_logs | Nats subject | The Opensearch Updating service receives the updated logs with their respective anomaly levels through the `inferenced_logs` Nats subject.                                          |
| templates_index | Nats subject | The Opensearch Updating service receives the updated templates in addition to the most commonly occurring log message for each template through the `templates_index` Nats subject. |

#### Output
| Component | Type             | Description                                                                                                         |
|-----------|------------------|---------------------------------------------------------------------------------------------------------------------|
| logs      | Opensearch index | The logs index is updated for each log message based on the anomaly level and template matched.                     |
| templates | Opensearch index | The templates index is updated for each log template and the most commonly occurring log message for that template. |

### Restrictions/limitations
* Processes documents one by one and sends them over to Nats subject.
### Performance issues
* Sometimes documents will not be able to be 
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