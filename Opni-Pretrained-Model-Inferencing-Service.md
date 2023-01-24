## Opni Pretrained Model Inferencing Service
### Description
The Opni Pretrained Model Inferencing service will create a separate pod for each of the pretrained models that are chosen to be deployed into Opni. There are three pre-trained models trained on control-plane, Rancher and Longhorn logs. Each model runs on a separate pod so they are independent of one another.
### Programming Languages
* Python
### Diagram
    [to do]
### Responsibilities
* Inference on logs using a CPU
* Send over inferred logs to the pre-trained DRAIN service to be put in the cache. 
### Input and output interfaces
#### Input
| Component             | Type         | Description                                                                                                                                                  |
|-----------------------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| opnilog_cp_logs       | Nats subject | If the pod is running inferencing for control-plane logs, it will subscribe to the `opnilog_cp_logs` Nats subject to receive control-plane logs to infer on. |
| opnilog_rancher_logs  | Nats subject | If the pod is running inferencing for Rancher logs, it will subscribe to the `opnilog_rancher_logs` Nats subject to receive Rancher logs to infer on.        |
| opnilog_longhorn_logs | Nats subject | If the pod is running inferencing for Longhorn logs, it will subscribe to the `opnilog_longhorn_logs` Nats subject to receive Longhorn logs.                 |

#### Output
| Component                        | Type         | Description                                                                                                                                                                                                                                                |
|----------------------------------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| model_inferenced_pretrained_logs | Nats subject | For any of the pre-trained models, once the model has finished inferring on the log messages, it will send those logs and the predicted anomaly level back to the pre-trained DRAIN service through the `model_inferenced_pretrained_logs` Nats subject.   |

### Restrictions/limitations
### Performance issues
* CPU inferencing is not as fast as GPU inferencing.
### Test plan
  * Unit tests
  * Integration tests
  * e2e tests
  * Manual testing