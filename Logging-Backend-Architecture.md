# Logging backend architecture 

## Summary
Opni Logging uses Opensearch as the data store backend for logging data. The system manages this using the [Opensearch Kubernetes Operator](https://github.com/Opster/opensearch-k8s-operator). The operator controllers are imported into the Opni Manager and run as part of the manager command.

## Table of contents
* [Architecture](#Architecture)
* [Reconcilers](#Reconcilers)
* [Management API](#Management-API)
* [Scale and performance](#Scale-and-performance)
* [Security](#Security)
* [High availability](#High-availability)

## Architecture
![High Level Architecture](https://lucid.app/publicSegments/view/bb94f452-a23c-49d4-b5f0-683177c7132d/image.png)

## Reconcilers/Custom resources
### OpniOpensearch
This wraps the Opensearch Operator custom resource
#### Responsibilities:
1) Generating private key infrastructure using CertManager. The reconciler will create certificate authorities, serving certs, and client auth certs for other reconcilers to use with the Opensearch API
1) Creating the OpenSearchCluster custom resource that the Opensearch Operator reconciles to create the cluster
1) Creating additional custom resources that Opni uses to manage operations against the Opensearch API.

### MultiClusterRoleBinding
Responsible for configuring Opensearch for Opni Logging
#### Responsibilities
1) Generates a client cert for the internal admin user. This used by the management API for querying Opensearch
1) Binds the internal admin user to the Opensearch `all_access` role
1) Creates the role that downstream clusters use to write logs to Opensearch
1) Creates required ISM templates. These will be created with the desired retention period.
1) Creates the logging ingest pipeline
1) Creates required index templates
1) If indices already exist makes sure the ingest pipeline is the default for those indices
1) Bootstraps indices. If the index template needs to be updated the process will also reindex logs to the new template.
1) Sets up index patterns in Opensearch Dashboards if it's enabled

### LoggingCluster
Responsible for adding configuration for downstream clusters to Opensearch
#### Responsibilities
1) Creates a role that grants read access to logs for the specific logging cluster
1) Creates a random unique user for the downstream cluster to use to write logs
1) Binds the user to the log indexing role

### Test plan
Testing for reconcilers should be covered by unit testing. This uses the k8s sig testenv to confirm that all expected Kubernetes resources are created. The Opensearch reconcilers operate with a mock to confirm the expected API endpoints are being used.

Manual E2E testing is required for changes to Opensearch reconciliation. Expected behaviour should be confirmed using a deployed Opensearch.

## Management API
The Management API is interface for interacting with the OpniOpensearch custom resource in an opinionated manner.

### Diagram
![](https://lucid.app/publicSegments/view/a67cabf8-ac0c-4051-8994-74ac1d9465f0/image.png)

#### Responsibilities
The management API's major transformation is converting the create/update request details into an array of Opensearch Operator NodePool details. By default it will create a single nodepool that has the controlplane, data, and ingest roles. The translation ensures there will always be either 3 or 5 nodes with the controlplane role. If there are less than 3, or less than 5 and an even number or replicas, it will create a separate quorum nodepool to make up the difference. If there are more than 5 it will separate out the extra replicas to an extra nodepool that doesn't contain the controlplane role.

If the the separate controlplane option is selected the main nodepool will no longer contain the controlplane role. A separate nodepool of 3 controlplane nodes will be created.

If the separate ingest option is selected the main nodepool will no longer contain the ingest role. A separate nodepool for ingest nodes will be created, and will have the specified number of replicas.

### Test Plan
Unit Testing
Interactions with Kubernetes are covered by unit testing with the k8s sig testenv.

E2E Testing
Basic manual smoke tests should be completed.

## Scale and performance: 
The Opni controllers run with a leader election system so scaling these has no impact on performance. All controllers are created using `kube-controller`. Some delay is expected when first creating an Opensearch cluster as generating passwords is a time consuming process.

Search performance Opensearch is dependent on the size and scale of nodes with the `data` role (the main nodes). These will largely be memory constrained.

Indexing performance is dependent on the size and scale of both `ingest` and `data` nodes.

Opensearch Controlplane nodes require minimal resources so have explicitly set replicas and resource requests.

TBD - Details on performance testing.

## Security: 
Interactions with the Opensearch API are a mix of basic and TLS authentication. Reconciler operations against the Opensearch API are authenticated with a custom admin TLS cert generated when the cluster is initialized. The management API uses a user client cert with the required permissions

Downstream cluster index using basic auth, with an account that has index only permissions. Each cluster will have a separate user account.

## High availability: 
Opensearch controlplane nodes are configured to be highly available always. The other node roles can be scaled as appropriate, however the defaults are to be highly available.

HA is less of a concern for the Kubernetes controllers as these are eventually consistent, however these can be scaled out if high availability is desired.
