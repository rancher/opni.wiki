# Alerting Architecture

## Summary
Opni Alerting is a combination of an 
- Alerting backend for dispatching alerts and messages to users
- Gateway plugin for :
  - Managing the configuration & scalability of the Alerting backend
  - Managing integrations with other Opni backends that hold observability data, called *Datasources*
  - Creating, reading, updating and deleting data to persist user configurations for:
    - Data used by the Alerting Plugin
    - Data needed to persist User configurations

## Components
- [Alerting Gateway Architecture](https://github.com/rancher/opni/wiki/Logging-Backend-Architecture)
  - [Alerting Endpoint Server](https://github.com/rancher/opni/wiki/Alerting-Endpoint-Server)

# Alerting terminology

- Conditions : Specifications around how to evaluate observations in the system
- Alerts : Active state of the system
- Endpoints : End-user recipients of the state of the system
- Routing : How to map active states of the system to user endpoints
- Datasource : Some external backend in the system where we can make concrete evaluations on data

## Testing

Currently e2e testing of the Alerting system is done manually.