## Opni Preprocessing Service
### Description
The Opni preprocessing service receives log messages from ingest plugin via Nats. It proceeds to masks the log messages following regex patterns and depending on the log type will send the message to the workload DRAIN service if it is a specified workload log that the user added to the watchlist. If the log is either a control-plane, Rancher or Longhorn log, then that log message will be sent to the pre-trained DRAIN service.
### Programming Languages
* Python
### Diagram
![Opni Preprocessing Service (1)](https://user-images.githubusercontent.com/8761010/214207850-1920c712-2420-45f9-a34b-54cd930c9eaa.jpeg)

### Responsibilities
* Mask log messages following regex patterns. 
* Identify workload log messages the user specified through the workloads watchlist, mask those log messages and then send messages to the workload DRAIN service through Nats.
* Mask all control-plane, Rancher and Longhorn log messages and send to the pretrained DRAIN service.
### Input and Output interfaces

#### Input
| Component                   | Type            | Description             
|-----------------------------|-----------------|-------------
| raw_logs                 | Nats subject    | The logs received from the raw_logs Nats subject come from the ingest plugin.         
| model_workload_parameters | Nats subject    | The payload received from the model_workload_parameters Nats subject is a nested JSON dictionary with the workloads of interest selected by the user. This payload is sent by the training controller service when the user updates the watchlist of workloads/ The preprocessing service will then take the payload  
| model-training-parameters | Opensearch index | On startup of service, the preprocessing service will query the Opensearch index model-training-parameters in order to get the last set of workloads from which logs were obtained to train a Deep Learning model.

#### Output
| Component                          | Type         | Description                                                                                                                                |
|------------------------------------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| preprocessed_logs_workload         | Nats subject | Once workload logs have been masked, they are published to the preprocessed_logs_workload Nats subject.                                    |
| preprocessed_logs_pretrained_model | Nats subject | Once control-plane, Rancher and Longhorn logs have been masked, they are published to the preprocessed_logs_pretrained_model Nats subject. |  


### Restrictions/limitations
* Processes documents one by one and sends them over to Nats subject.
### Performance issues
### Test plan
  * Unit tests
  * Integration tests
  * e2e tests
  * Manual testing