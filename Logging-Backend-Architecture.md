# Logging Backend Architecture 

## Summary: 
Opni Logging uses Opensearch as the datastore backend for logging data.  This is deployed by the [Opensearch Kubernetes Operator](https://github.com/Opster/opensearch-k8s-operator).  The operator controllers are imported into the Opni Manager and run as part of the manager command.

## Table of contents
* [Architecture](#Architecture)
* [Component n](#Component-n)
* [Scale and performance](#Scale-and-performance)
* [Security](#Security)
* [High availability](#High-availability)
* [Testing](#Testing)

## Architecture: 
![High Level Architecture](https://lucid.app/publicSegments/view/24642f93-ec38-4292-9b04-4f1615dd4a05/image.png)

## Reconcilers/Custom Resources
### OpniOpensearch
This wraps the Opensearch Operator custom resource
#### Responsibilities:
1) Generating PKI using CertManager.  The reconciler will create CAs, serving certs, and client auth certs for other reconcilers to use against the Opensearch API
1) Creating the OpenSearchCluster custom resource that the Opensearch Operator reconciles to create the cluster
1) Creating additional custom resources that Opni uses to manage operations against the Opensearch API.

### MultiClusterRoleBinding
Responsible for configuring Opensearch for Opni Logging
#### Responsibilities
1) Generates a client cert for the internal admin user.  This used by the management API for querying Opensearch
1) Binds the internal admin user to the Opensearch `all_access` role
1) Creates the role that downstream clusters use to write logs to Opensearch
1) Creates required ISM templates.  These will be created with the desired retention period.
1) Creates the logging ingest pipeline
1) Creates required index templates
1) If indices already exist makes sure the ingest pipeline is the default for those indices
1) Bootstraps indices.  If the index template needs to be updated this will also reindex logs to the new template.
1) Sets up index patterns in Opensearch Dashboards if it is enabled

### LoggingCluster
Responsible for adding configuration for downstream clusters to Opensearch
#### Responsibilities
1) Creates a role that grants read access to logs for the specific logging cluster
1) Creates a random unique user for the downstream cluster to use to write logs
1) Binds the user to the log indexing role

### Test Plan
Testing for reconcilers should be covered by unit testing.  This uses the k8s sig testenv to confirm that all expected Kubernetes resources are created.  The Opensearch reconcilers operate against a mock to confirm the expected API endpoints are being used.

Manual E2E testing is required for changes to Opensearch reconciliation.  Expected behaviour should be confirmed against a deployed Opensearch.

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