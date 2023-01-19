## Backend
Opni Logging uses Opensearch as the datastore backend for logging data.  This is deployed by the [Opensearch Kubernetes Operator](https://github.com/Opster/opensearch-k8s-operator).  The operator controllers are imported into the Opni Manager and run as part of the manager command.

The Opensearch Operator custom resources are wrapped by an Opni specific OpniOpensearch custom resource.  This resource stores metadata about the Opensearch cluster such as the version and external URL to be used by the Opni management API. It also stores additional settings such as the index retention period.

The OpniOpensearch reconciler has a number of responsibilties:
1) Generating PKI using CertManager.  The reconciler will create CAs, serving certs, and client auth certs for other reconcilers to use against the Opensearch API
1) Creating the OpenSearchCluster custom resource that the Opensearch Operator reconciles to create the cluster
1) Creating additional custom resources that Opni uses to manage operations against the Opensearch API.

### Opensearch API Reconcilers
The following reconcilers use custom resources to update data inside of Opensearch by interacting with the API.

#### MultiClusterRoleBinding
1) Generates a client cert for the internal admin user.  This used by the management API for querying Opensearch
1) Binds the internal admin user to the Opensearch `all_access` role
1) Creates the role that downstream clusters use to write logs to Opensearch
1) Creates required ISM templates.  These will be created with the desired retention period.
1) Creates the logging ingest pipeline
1) Creates required index templates
1) If indices already exist makes sure the ingest pipeline is the default for those indices
1) Bootstraps indices.  If the index template needs to be updated this will also reindex logs to the new template.
1) Sets up index patterns in Opensearch Dashboards if it is enabled

#### MultiClusterUser
1) Creates a user inside of opensearch with the kibana backend role.

#### MultiClusterRoleBinding
1) Binds a MultiClusterUser to the role required to write logs to Opensearch

#### LoggingCluster
1) Creates a role that grants read access to logs for the specific logging cluster
1) Creates a random unique user for the downstream cluster to use to write logs
1) Binds the user to the log indexing role

### Management API
The Management API is interface for interacting with the OpniOpensearch custom resource in an opinionated manner.

#### Details
The management APIs major transformation is converting the create/update request details into an array of Opensearch Operator NodePool details.  By default it will create a single nodepool that has the controlplane, data, and ingest roles.  The translation ensures there will always be either 3 or 5 nodes with the controlplane role.  If there are less than 3, or less than 5 and an even number or replicas, it will create a separate quorum nodepool to make up the difference.  If there are more than 5 it will separate out the extra replicas to an additional nodepool that doesn't contain the controlplane role.

If the the separate controlplane option is selected the main nodepool will no longer contain the controlplane role.  A separate nodepool of 3 controlplane nodes will be created.

If the separate ingest option is selected the main nodepool will no longer contain the ingest role.  A separate nodepool for ingest nodes will be created, and will have the specified number of replicas.

[<div style="width: 640px; height: 480px; margin: 10px; position: relative;"><iframe allowfullscreen frameborder="0" style="width:640px; height:480px" src="https://lucid.app/documents/embedded/5d163901-8782-4aa6-854d-1f66c37a65da" id="1mbpkavMt0oF"></iframe></div>
](https://lucid.app/publicSegments/view/39346818-1126-43aa-a066-c14f190b3cf0/image.pdf)
### Data Delete Mechanism
The Logging Gateway plugin implements the delete task interface which allows logging data for a specific cluster to be deleted.  The deletion process is managed by an opensearchdata object that interacts with the JetStream KV, and the Opensearch API.

When a request to delete cluster data is created the KV is checked to see whether a delete job for that cluster has been started.  If not an AsyncDeleteByQuery request is submitted to the Opensearch API.  The returned job ID is then stored in the KV for the cluster UID.

When the task status is checked, the job ID is retrieved from the KV store.  This is then used to query the Opensearch task status API to return details about the job.  If the job has completed the KV entry is removed.

## Logging Agent Plugin
Log shipping is done using the Opensearch Data Prepper application.  This is configured to write logs to the Opni Opensearch endpoint using the cluster specific indexing user.  Data Prepper is set up with an http input for receiving logs.  Data Prepper and its configuration are managed by a custom resource, and controller that ships with the Opni Agent.

Log collection is configured by the [Banzaicloud Logging Operator](https://banzaicloud.com/docs/one-eye/logging-operator/).  This is imported as a library and run with the other controllers by the Opni Agent.  Opni will create a ClusterOutput that points to the Data Prepper http interface, a ClusterFlow that collects all pod logs, and a generic Logging.  It will also deploy a cluster specific log scraper for control plane logs (if available).

When Logging is enabled the Logging plugin will also begin watching all Kubernetes events, which are sent to the Data Prepper http interface.

If the Opni Agent disconnects from the Gateway for any reason logging will automatically be disabled until a connection can be re-established.

### Configuration Mechanism
Event watching, and configuration of the log scraping are both implemented as drivers.  The drivers both implement a listener pattern; they wait for updated configuration on a listener channel.  When the SyncNow gRPC method is called by the Gateway the updated config is sent to the driver listener channels.

#### Log Scraping
The Opensearch endpoint and password are both sent in the configuration message.  When the capability is enabled LogAdapter and DataPrepper custom resources are created which are then reconciled to create the logging setup.  When the capability is disabled these resources are deleted.

#### Event Scraping
When the capability is enabled a Kubernetes shared informer is created to watch events.  It is assumed that Data Prepper will be created, and these events are sent to the expected Data Prepper endpoint.  When the capability is disabled the informer is stopped.