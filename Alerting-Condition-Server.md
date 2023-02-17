# Alerting Condition Server

## Summary: 

The alerting condition server is used to store user specifications to create evaluation rules on data held in Alerting datasources.

The alerting condition server also handles querying the state of the specifications and returning it in a human readable format.

## Table of contents
* [Architecture](#Architecture)
* [Condition CRUD](#Condition-CRUD)
* [Condition Status](#Condition-Status)
* [Scale and performance](#Scale-and-performance)
* [Security](#Security)
* [High availability](#High-availability)
* [Testing](#Testing)

## Architecture: 

![Alerting Gateway](https://user-images.githubusercontent.com/56211853/214172888-6d241f33-864d-4270-846f-8c3574995f59.png)



### Description

Create, Read, Update and Delete user configurations for data evaluations that should send alerts.

The condition server accepts AlertCondition specs even if the Alerting Backend is not enabled, but does not run any evaluations from datasources until the Alerting Backend is installed.

### Condition CRUD

![Alerting APIs Dataflow - Conditions CRUD](https://user-images.githubusercontent.com/56211853/214098781-5d3ce023-ee75-4ff5-abad-d5ccc1521cda.png)



### Responsibilities

Create, Read, Update, Delete Alerting Condition specs from user inputs. If Alerting backend is installed, create dependencies needed to evaluate conditions.

### Corresponding UI element(s)

#### Description

- Alerting/Alarms page

#### Screenshots

![Alerting Alarms](https://user-images.githubusercontent.com/56211853/214144612-5948431f-8890-4634-b8b7-ecbd98b66aa8.png)

### Performance Issues

- (K,V) stores that maintain many/all revisions (like etcd) can lead to update performance issues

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


## Condition Status

### Description 

Determine Status based on downstream cluster dependencies, datasource dependencies & active state of the condition in the [Alerting Backend](https://github.com/rancher/opni/wiki/Alerting-Backend).

An invalidated state means that the specification can no longer be reliably evaluated or evaluated at all.

### Dataflow

![Alerting APIs Dataflow - Condition Status](https://user-images.githubusercontent.com/56211853/214099128-0584992d-47b3-4536-9dd9-9f10ddf5cd38.png)



### Responsibilities

Delegate API calls to management server, external dependencies & alerting cluster, in order to determine the state that best matches the condition.

### Corresponding UI element(s)

#### Description

- Alerting/Alarms admin UI page : state badge next to alarm name

#### Screenshots

![Alerting Alarms State](https://user-images.githubusercontent.com/56211853/214145650-870bdba3-fbd9-443f-a39e-c3fe7b1b9f91.png)

### Performance Issues

- Status is evaluated on a per condition basis, but much of the information on the state queried by opni alerting is batched on all dependencies/ all active states of conditions in the [Alerting Backend](https://github.com/rancher/opni/wiki/Alerting-Backend)



## Scale and performance: 
- Scale and performance concerns are delegated to the [Alerting Backend](https://github.com/rancher/opni/wiki/Alerting-Backend) and Datasources

## High availability: 

Tied to Opni Gateway High Availability.

## Testing: 

### Testplan

#### Unit tests

- Alerting storage clientset covers persisting alerting conditions user configurations

#### Integration tests

- Covers CRUD Alerting Condition APIs, Silence APIs & Status APIs.

#### e2e tests

N/A

#### Manual testing

In Kubernetes cluster verify :

- that we receive a notification when clicking `test endpoint` on a valid endpoint. This verifies that the entire alerting + gateway logic is functional.

- Install Alerting & Monitoring with at least 1 metrics agent:
  -  create a prometheus query alarm with a query `sum(scrape_samples_scraped) != 0` -- after a couple minutes this should switch to firing state. This verifies the entire alerting + metrics logic is functional.