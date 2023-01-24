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

#### Input

| Component               | Type       | Description             
|-------------------------|------------|--------------
| Downstream agent        | Opni agent | The data received by the Opensearch ingest plugin comes from the Opni agent which is configured on downstream clusters.

#### Output
| Component               | Type         | Description             
|-------------------------|--------------|-------------
| Opensearach             | Database     | Once the ingest plugin is done processing each log document, it puts those messages into Opensearch itself with the additional fields present.
| raw_logs              | Nats subject | Once the ingest plugin is done processing each log document, it will publish the document with the additional fields present to the raw_logs Nats subject.

### Restrictions/limitations
* Processes documents one by one and sends them over to Nats subject.
### Performance issues
* Performance degrades when high amount of log messages are being processed by ingest plugin.
### Test plan
  * Manual testing
    * Using the Boutique microservice, scale up deployments to generate high count of log messages and observe how the plugin handles the high volume of log messages.

## Opni Preprocessing Service
### Description
The Opni preprocessing service receives log messages from ingest plugin via Nats. It proceeds to masks the log messages following regex patterns and depending on the log type will send the message to the workload DRAIN service.
### Programming Languages
* Python
### Diagram
    [to do]
### Responsibilities
* Mask log messages following regex patterns. 
* Identify workload log messages the user specified through the workloads watchlist and forward messages to the workload DRAIN service through Nats.
### Input and Output interfaces

#### Input
| Component                   | Type            | Description             
|-----------------------------|-----------------|-------------
| raw_logs                 | Nats subject    | The logs received from the raw_logs Nats subject come from the ingest plugin.         
| model_workload_parameters | Nats subject    | The payload received from the model_workload_parameters Nats subject is a nested JSON dictionary with the workloads of interest selected by the user. This payload is sent by the training controller service when the user updates the watchlist of workloads/ The preprocessing service will then take the payload  
| model-training-parameters | Opensearch index | On startup of service, the preprocessing service will query the Opensearch index model-training-parameters in order to get the last set of workloads from which logs were obtained to train a Deep Learning model.

#### Output
| Component                     | Type          | Description             
|-------------------------------|---------------|-------------
| preprocessed_logs_workload  | Nats subject  | Once workload logs have been masked, they are published to the preprocessed_logs_workload Nats subject.         


### Restrictions/limitations
* Processes documents one by one and sends them over to Nats subject.
### Performance issues
### Test plan
  * Unit tests
  * Integration tests
  * e2e tests
  * Manual testing

## Opni Workload DRAIN Service
### Description
This service serves as a cache for log messages that have been inferred on by creating a log template for each messages. It is based on the DRAIN3 log templatization algorithm. If a log message comes to this service and it is not currently a part of the cache, it will be sent to the Deep Learning service to be inferred on. Once the anomaly level of the log has been determined, the inferencing service will send back this log to the DRAIN workload service and the log message with the corresponding anomaly level will be added to the cache. The result will then be sent to the Opensearch Updating Service 
### Programming Languages
* Python
### Diagram
    [to do]
### Responsibilities
* Create log templates for workload log messages.
* Serve as a caching mechanism with the log template and anomaly level which is determined via the Deep Learning model.
* Persist cache into S3 every hour if cache has been modified in any way.
* Send log message insights including log template and anomaly level to the Opensearch Updating Service.
### Input and output interfaces
#### Input
| Component                         | Type            | Description             
|-----------------------------------|-----------------|-------------
| preprocessed_logs_workload      | Nats subject    | The logs received from the raw_logs Nats subject come from the ingest plugin.         
| model_workload_parameters       | Nats subject    | The payload received from the model_workload_parameters Nats subject is a nested JSON dictionary with the workloads of interest selected by the user. This payload is sent by the training controller service when the user updates the watchlist of workloads/ The preprocessing service will then take the payload  
| model_inferenced_workload_logs  | Nats subject    | Once the logs have been inferred by the Deep Learning model trained on the designated workload logs, the workload DRAIN service will receive the inferred results and add the results to its cache.
| batch_processed_workload        | Nats subject    | Anytime the DRAIN3 model cache has been updated in any form, it will send over payload to the batch_processed_workload Nats subject. If it has been at least an hour since the DRAIN cache model was last persisted into S3, then the updated cache will be saved into S3.  

#### Output
| Component                         | Type            | Description             
|-----------------------------------|-----------------|-------------
| inferenced_logs                 | Nats subject    | For any log messages which are stored within the DRAIN cache, obtain the anomaly level and then publish the updated payload to the inferenced_logs Nats subject which will be received by the Opensearch Updating Service.       
| templates_index                 | Nats subject    | When a new log template has been created or a log template has been modified, publish to the templates_index Nats subject so that it can be updated by the Opensearch Updating service.    
| opnilog_workload_logs           | Nats subject    | For any log messages that are not currently stored in the DRAIN cache, send over those logs to the Deep Learning model for inferencing by publishing to the opnilog_workload_logs Nats subject. 
| batch_processed_workload        | Nats subject    | Anytime the DRAIN3 model cache has been updated in any form, it will send over payload to the batch_processed_workload Nats subject.

### Restrictions/limitations
* Does not support an HA setup properly. 
* Multiple workload DRAIN service pods means multiple caches have to be maintained.
### Performance issues
### Test plan
  * Unit tests
  * Integration tests
  * e2e tests
  * Manual testing

## Opni AIOps Gateway
### Description
Implements gateway endpoints for the Opni admin dashboard UI to call for submitting model training jobs, getting status of GPUs, listing out the number of logs for each deployment in a cluster, fetching the model training parameters, the status of a model training job as well as the overall status of the model. 
### Programming Languages
* Go
### Diagram
    [to do]
### Responsibilities
* Train a new Deep Learning model or update watchlist parameters if workloads are simply removed from watchlist and no new workloads were added. 
* Update model training progress to give information such as estimated remaining time of training, percentage completed and total time elapsed during training.
* Update breakdown of logs by workload within each cluster and namespace.
* Get breakdown of logs by workload within each cluster and namespace. 
* Get status of whether a trained model currently exists within cluster. 
* Get the workloads watchlist of the last training job submitted by the user. 
* Get information on GPU(s) within cluster 
### Input and output interfaces

#### Input
| Component                     | Type                           | Description             
|-------------------------------|--------------------------------|--------------
| Opni Admin Dashboard          | User Interface                 | The Opni admin dashboard will interact with the gateway plugin.
| modelTrainingStatus         | Nats Jetstream key-val storage | This keep tracks of the progress of the training of a Deep Learning model.
| aggregation                 | Nats Jetstream key-val storage | This keeps track of the count of log messages by cluster, namespace and deployment.

#### Output
| Component                     | Type                                  | Description             
|-------------------------------|---------------------------------------|-------------
| train_model                 | Nats request/reply subject            | When the admin dashboard sends in the workload parmaters for which the user would like a trained model for, the gateway plugin will submit a training job to the train_model Nats subject.
| model_status                | Nats request/reply subject            | When the admin dashboard is getting the status of the model, it will send a request to the model_status Nats subject.
| workload_parameters         | Nats request/reply subject            | When the admin dashboard is getting the last set of workloads for which a Deep Learning model was trained for, it will send a request to the workload_parameters Nats subject.
| aggregation                 | Nats Jetstream key-val storage        | Update the aggregation kv store within Nats jetstream every 30 seconds by getting the updated count of log messages by cluster, namespace and deployment.
### Restrictions/limitations
* Relies heavily on Nats request/reply structure.
### Performance issues
### Test plan
  * Unit tests
  * Integration tests
  * e2e tests
  * Manual testing

## Opni Training Controller Service
### Description
This service processes requests from the AIOps gateway plugin and will send over requests to the GPU controller service and CPU Inferencing service. 
### Programming Languages
* Python
### Diagram
    [to do]
### Responsibilities
* Determine whether a new Deep Learning model is necessary depending on the watchlist.
* Manage the GPU and CPU inferencing services by redirecting logs to the appropriate service.
### Input and output interfaces
#### Input
| Component                     | Type                              | Description             
|-------------------------------|-----------------------------------|-------------------------
| gpu_trainingjob_status      | Nats subject                      | When the training controller service receives “JobStart” from the Nats subject gpu_trainingjob_status, then it will now make the GPU unavailable to be used for inferencing until it receives the JobEnd payload from the GPU controller service upon completion of the training of the new Deep Learning model. 
| gpu_service_inference       | Nats request/reply subject        | When new logs have been received to inference on, the training controller service receives a request to use the GPU for inferencing by the CPU inferencing service. It will return with “YES” if GPU is available to be used for inferencing or “NO” if a Deep Learning model is currently being trained. 
| model_status                | Nats request/reply subject        | Determine whether a model is currently being trained, has already been trained or there has been no model trained at all and send that reply back.
| workload_parameters         | Nats request/reply subject        | Returns the workloads of which the logs were used for the last training job of a Deep Learning model.
| train_model                 | Nats request/reply subject        | Receives the workload payload from the Opni admin dashboard for the workloads from which logs should be extracted to train a new Deep Learning model.
| train                       | Nats request/reply subject        | If the training controller service has deemed it necessary to train a new Deep Learning model, then it will publish to the train Nats subject to begin training.

#### Output
| Component                           | Type                               | Description             
|-------------------------------------|------------------------------------|-------------------------
| train                             | Nats subject                       | When the training controller service publishes to the train Nats subject, it sends over the necessary Opensearch query which will be used by the GPU controller to fetch the logs to use for training.
| model_workload_parameters         | Nats subject                       | When it is time to train a new model, publish the latest workloads to the model_workload_parameters Nats subject.
| gpu_training_job_status           | Nats subject                       | When it's time to start the training of a new Deep Learning model, publish the message "JobStart" in bytes form.
| gpu_service_training_internal     | Nats subject                       | When the training controller service receives “JobStart” from the Nats subject gpu_trainingjob_status, then it will now make the GPU unavailable to be used for inferencing until it receives the JobEnd payload from the GPU controller service upon completion of the training of the new Deep Learning model. 
| gpu_service_inference_internal    | Nats subject                       | When new logs have been received to inference on, the training controller service receives a request to use the GPU for inferencing by the CPU inferencing service. It will return with “YES” if GPU is available to be used for inferencing or “NO” if a Deep Learning model is currently being trained. 
| model_status                      | Nats  request/reply subject        | Determine whether a model is currently being trained, has already been trained or there has been no model trained at all and send that reply back.
| workload_parameters               | Nats  request/reply subject        | Returns the workloads of which the logs were used for the last training job of a Deep Learning model.
| train_model                       | Nats  request/reply subject        | Receives the workload payload from the Opni admin dashboard for the workloads from which logs should be extracted to train a new Deep Learning model and publishes a reply to the subject.
| train                             | Nats subject                       | If the training controller service has deemed it necessary to train a new Deep Learning model, then it will publish to the train Nats subject to begin training.
| gpu_service_running               | Nats request/reply                 | The training controller service sends a request to the GPU controller through the gpu_service_running Nats subject to see if the service is currently available and not down. 
### Restrictions/limitations
* GPU status is dependent on training controller not being restarted as right now it is a global variable.
### Performance issues
### Test plan
  * Unit tests
  * Integration tests
  * e2e tests
  * Manual testing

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