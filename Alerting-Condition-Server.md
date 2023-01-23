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

WIP


### Description

Create, Read, Update and Delete user configurations for data evaluations that should send alerts.

### Dataflow

![Alerting APIs Dataflow - Conditions CRUD](https://user-images.githubusercontent.com/56211853/214098781-5d3ce023-ee75-4ff5-abad-d5ccc1521cda.png)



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


## Condition Status

### Description 

Determine Status based on downstream cluster dependencies, datasource dependencies & active state of the condition in the [Alerting Backend](https://github.com/rancher/opni/wiki/Alerting-Backend).

An invalidated state means that the specification can no longer be reliably evaluated or evaluated at all.

### Dataflow

![Alerting APIs Dataflow - Condition Status](https://user-images.githubusercontent.com/56211853/214099128-0584992d-47b3-4536-9dd9-9f10ddf5cd38.png)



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

## High availability: 

Tied to Opni Gateway High Availability.

## Testing: 
A description of the test plan, including any manual testing and steps to reproduce