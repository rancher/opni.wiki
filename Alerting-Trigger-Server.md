# Alerting Trigger Server

## Summary: 

The Alerting trigger Server is meant to handle triggering and resolving AlertManager alerts is a **safe manner** from **Non-Prometheus** datasources. 

## Table of contents
* [Architecture](#Architecture)
* [Scale and performance](#Scale-and-performance)
* [High availability](#High-availability)
* [Testing](#Testing)


### Description

Provides a GRPC API wrapper around AlertManager adapter library.

See [developer documentation](https://pkg.go.dev/github.com/rancher/opni@v0.8.1/pkg/alerting/backend#AlertManagerAPI)

### Responsibilities

Trigger and resolve alerts with given AlertCondition ids.




## Scale and performance: 

- Proxies requests to the Alerting Backend, therefore scale and performance are tied to the [AlertingBackend](https://github.com/rancher/opni/wiki/Alerting-Backend)


## High availability: 

Tied to Opni Gateway High Availability.

## Testing: 
### Testplan

#### Unit tests

N/A

#### Integration tests

- See condition server tests

#### e2e tests

N/A

#### Manual testing

- See condition server tests