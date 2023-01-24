## Opni Pretrained Model Inferencing Service
### Description
The Opni Pretrained Model Inferencing service will create a separate pod for each of the pretrained models that are chosen to be deployed into Opni. Each of these pods will run their own specified pre-trained Deep Learning model.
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

### Restrictions/limitations
### Performance issues
* CPU inferencing is not as fast as GPU inferencing.
### Test plan
  * Unit tests
  * Integration tests
  * e2e tests
  * Manual testing