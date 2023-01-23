# Alerting Routing Model

## Summary: 

The alerting routing model is concrete AlertManager configuration files that opni uses to create routing relationships between Endpoints and Conditions.

It aims to manages the following customer usescases :
- routing relationships for Opni conditions & Opni endpoints, without the user having an familiarity with AlertManager
<!---
- importing/syncing existing user production configs
- setting user defaults as "broadcasts" for other opni backends to push messages to.
--->

## Table of contents
* [Architecture](#Architecture)
* [Scale and performance](#Scale-and-performance)
* [Security](#Security)
* [High availability](#High-availability)
* [Testing](#Testing)


### Description

WIP

### Diagram

Use Prometheus's [AlertManager visualization tool](https://prometheus.io/webtools/alerting/routing-tree-editor/) for interactive diagramming around Opni Alerting's routing model 


### Input and output interfaces

(WIP) See godoc pkg/alerting/drivers/routing

### Restrictions & Limitations

WIP

### Performance Issues

TBD

### Testplan

WIP

#### Unit tests

Only unit tests apply to the routing model.

WIP

#### Manual testing

WIP



## Scale and performance: 

A description of how the system will be scaled and the expected performance characteristics, including any performance metrics that will be used to measure success.

## Security: 
- Security is handled by Alerting Endpoints server redacting information when requested.

## High availability: 

WIP

## Testing: 
A description of the test plan, including any manual testing and steps to reproduce