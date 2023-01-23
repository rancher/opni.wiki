# Alerting Ops Server

## Summary: 

The alerting ops server is used to:
- propagate user configurations of the Alerting backend to the Alerting backend
- periodically sync user configurations to concrete routing models

## Table of contents
* [Architecture](#Architecture)
* [Component n](#Component-n)
* [Scale and performance](#Scale-and-performance)
* [Security](#Security)
* [High availability](#High-availability)
* [Testing](#Testing)

## Architecture: 


![Alerting Ops Server Breakdown(1)](https://user-images.githubusercontent.com/56211853/214102431-63d1431d-2a1f-4c4d-9823-b80729698fe8.png)




### Description

Alerting Ops Server interacts with a cluster driver that handles the Alerting backend deployment based on the infrastructure available (k8s versus non-k8s).


### Responsibilities

- Propagate configuration and deployment updates to the Alerting Backend via a cluster driver
- Query status of Alerting Backend
- Reconcile opni user configurations to concrete Alerting backend configurations (e.g. AlertManager configurations)
 
### Corresponding UI element(s)

- Alerting Tab / Main Page

#### Description

Allows the User to configure & scale their Alerting Backend.


#### Screenshots

![Alerting backend](https://user-images.githubusercontent.com/56211853/214133779-b6afbd00-0114-4178-815f-67a7e6cb94d4.png)

### Restrictions & Limitations

- the cluster drivers the ops server implement are infrastructure specific, so testing is split across different drivers (e.g. integration -- local driver, e2e -- kubernetes-driver)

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

In order to ensure the routing persistent data updates perform at scale, we:
- periodically run a user config sync, which checks if the user configurations have changed in a manner that updates the loaded routing model
- if they have changed in such a manner, batch the changes into a request broadcast to all connected clients.

 
## High availability: 

Tied to Opni Gateway High Availability.

## Testing: 
A description of the test plan, including any manual testing and steps to reproduce