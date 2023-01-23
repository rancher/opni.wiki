# Alerting Backend

## Summary: 

The alerting backend is responsible for deploying statefulset(s) of Alertmanager clusters, henceforth called `Alerting Cluster(s)` which handles the **Routing** and **Dispatching** aspect of Opni Alerting, but is **NOT** not responsible for making observations on data.

In more detail, the `Alerting Cluster(s)` handle:
- Rate limiting alerts
- Aggregating alerts
- De-duplicating alerts
- Dispatching alerts, on a best effort basis
- Managing a subset of Alert State(s) : `Firing`, `Silenced`

## Table of contents
* [Architecture](#Architecture)
* [Component n](#Component-n)
* [Scale and performance](#Scale-and-performance)
* [Security](#Security)
* [High availability](#High-availability)
* [Testing](#Testing)

## Architecture: 






### Description

WIP

### Diagram


### Responsibilities

WIP

### Corresponding UI element(s)

#### Description

WIP

#### Screenshots

WIP

### Input and output interfaces

WIP

### Restrictions & Limitations

WIP

### Performance Issues

WIP

### Testplan

WIP

#### Unit tests

WIP

#### Integration tests

WIP

#### e2e tests

WIP

#### Manual testing

WIP



## Scale and performance: 

A description of how the system will be scaled and the expected performance characteristics, including any performance metrics that will be used to measure success.

## Security: 
A description of the security considerations for the system

## High availability: 
A description of how the system will be designed for high availability, including any redundancy or failover mechanisms that will be implemented.

## Testing: 
A description of the test plan, including any manual testing and steps to reproduce