Opni design documents are living documents that are updated as things change and new features are introduced.

The following template should be used as a guideline rather than a strict rule.

# Logging Agent Archtecture

## Summary:
Log shipping is done using the Opensearch Data Prepper application.  This is configured to write logs to the Opni Opensearch endpoint using the cluster specific indexing user.  Data Prepper is set up with an http input for receiving logs.  Data Prepper and its configuration are managed by a custom resource, and controller that ships with the Opni Agent.

Log collection is configured by the [Banzaicloud Logging Operator](https://banzaicloud.com/docs/one-eye/logging-operator/).  This is imported as a library and run with the other controllers by the Opni Agent.  Opni will create a ClusterOutput that points to the Data Prepper http interface, a ClusterFlow that collects all pod logs, and a generic Logging.  It will also deploy a cluster specific log scraper for control plane logs (if available).

When Logging is enabled the Logging plugin will also begin watching all Kubernetes events, which are sent to the Data Prepper http interface.

If the Opni Agent disconnects from the Gateway for any reason logging will automatically be disabled until a connection can be re-established.

## Table of contents
* [Architecture](#Architecture)
* [Component n](#Component-n)
* [Scale and performance](#Scale-and-performance)
* [Security](#Security)
* [High availability](#High-availability)
* [Testing](#Testing)

## Architecture: 
A high-level diagram of the system's architecture, including the main components and their interactions, and a detailed description of the Kubernetes resources that will be used (e.g. Pods, Services, Deployments, etc.).

## Component n

**_Given n components in the system, repeat the for every component. Consider creating a new page for complex components and placing it under this page as a subpage._**

* Title
* Description
* Diagram
* Responsibilities
* Corresponding UI element(s)
  * Description
  * Screenshots
* Input and output interfaces
* Restrictions/limitations
  * Design constraints
* Performance issues
* Test plan
  * Unit tests
  * Integration tests
  * e2e tests
  * Manual testing


## Scale and performance: 
A description of how the system will be scaled and the expected performance characteristics, including any performance metrics that will be used to measure success.

## Security: 
A description of the security considerations for the system

## High availability: 
A description of how the system will be designed for high availability, including any redundancy or failover mechanisms that will be implemented.

## Testing: 
A description of the test plan, including any manual testing and steps to reproduce