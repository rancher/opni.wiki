## Backend
Opni Logging uses Opensearch as the datastore backend for logging data.  This is deployed by the [Opensearch Kubernetes Operator](https://github.com/Opster/opensearch-k8s-operator).  The operator controllers are imported into the Opni Manager and run as part of the manager command.

The Opensearch Operator custom resources are wrapped by an Opni specific OpniOpensearch custom resource.  This resource stores metadata about the Opensearch cluster such as the version and external URL to be used by the Opni management API. It also stores additional settings such as the index retention period.

The OpniOpensearch reconciler has a number of responsibilties:
1) Generating PKI using CertManager.  The reconciler will create CAs, serving certs, and client auth certs for other reconcilers to use against the Opensearch API
1) Creating the OpenSearchCluster custom resource that the Opensearch Operator reconciles to create the cluster
1) Creating additional custom resources that Opni uses to manage operations against the Opensearch API.