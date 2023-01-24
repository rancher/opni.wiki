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