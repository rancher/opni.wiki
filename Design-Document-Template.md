Opni design documents are meant to be living documents that are updated as things change and new features are introduced.

The following template should be used as a guideline rather than a strict rule.

# Title: 
A clear and concise title that describes the application and its purpose.

## Summary: 
A brief overview of the application, including its purpose, key features, and the problem it is intended to solve.

## Table of Contents
* [Architecture](#Architecture)
* [Component n](#Component-n)
* [Scale and Performance](#Scale-and-Performance)
* [Security](#Security)
* [High availability](#High-availability)
* [Deployment and rollout](#Deployment-and-rollout)

## Architecture: 
A high-level diagram of the application's architecture, including the main components and their interactions, and a detailed description of the Kubernetes resources that will be used (e.g. Pods, Services, Deployments, etc.).

## Component n

***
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





## Scale and Performance: 
A description of how the application will be scaled and the expected performance characteristics, including any performance metrics that will be used to measure success.

## Security: 
A description of the security considerations for the system

## High availability: 
A description of how the application will be designed for high availability, including any redundancy or failover mechanisms that will be implemented.

## Deployment and rollout: 
A description of the deployment and rollout strategy, including any testing and staging environments, and how the application will be deployed and rolled out to
