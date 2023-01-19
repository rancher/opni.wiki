# Table of Contents

- [Alerting terminology](#Alerting-terminology)
- [Architecture](#Architecture)
  - [High Level Overview](#High-Level-Overview)
  - [Alerting Controller](#Alerting-Controller)
  - [Alerting Gateway](#Alerting-Gateway)
    - [Initialization Phase](#Initialization-Phase)
    - [Ops Server](#Ops-Server)
    - [Trigger Server](#Trigger-Server)
    - [Conditions Server](#Conditions-Server)
      - [Condition CRUD API Dataflow](#Condition-CRUD-API-Dataflow)
      - [Status API Dataflow](#Status-API-Dataflow)
      - [Silence API Dataflow](#Silence-API-Dataflow)
    - [Endpoints Server](#Endpoints-Server)
      - [Endpoint CRUD API Dataflow](#Endpoint-CRUD-API-Dataflow)
      - [Internal Routing CRUD API Dataflow](#Internal-Routing-CRUD-API-Dataflow)
    - [Datasource Implementations](#Datasource-Implementations)
      - [Internal](#Internal)
      - [Metrics](#Metrics)
- [Routing Data Model](#Routing-Data-Model)

# Alerting terminology

- Conditions : specifications around how to evaluate observations in the system
- Alerts : active state of the system
- Endpoints : recipients of the state of the system
- Routing : how to map Alerts -> Endpoints
- Datasource : some external backend in the system where we can make observations

# Architecture

## High Level Overview
![Alerting Gateway](https://user-images.githubusercontent.com/56211853/213555743-172ae18f-1669-427d-89e1-5d96fc10a57b.png)

## Alerting Controller

The alerting controller is responsible for deploying statefulset(s) of Alertmanager clusters, henceforth called `Alerting Cluster` which handles the **Routing** aspect of Opni Alerting, but is **NOT** not responsible for making observations on data.

In more detail, the `Alerting Cluster` handles:
- Rate limiting
- Aggregating
- De-duplicating
- Dispatching, on a best effort basis
- Managing a subset of Alert State(s)

![alerting controller architecture](https://user-images.githubusercontent.com/56211853/213018703-1799b729-d800-4193-a8c8-4b58bcdd2e1f.png)

### Reconciler Logic

The reconciler reads the core.opni.io Gateway CRD in order to propagate changes to the `Alerting Cluster`.

The alerting controller reconciler uses the Gateway CRD's alerting spec to manage the `Alerting Cluster`: 
- a flag determining whether to deploy the `Alerting Cluster` or not
- how to setup up the routing config map & its contents
- how to scale up its alerting cluster via:
  - via a # replica(s) flag
  - Kubernetes resource limits applied to each instance in the `AlertingCluster`
  - a subset of underlying AlertManager cluster configurations useful for scaling the performance of the cluster up and down, such as `cluster-gossip-timeout`.

### Alerting Cluster Components

The alerting kubernetes controller is responsible for deploying & managing:
- A worker Alertmanager cluser, as a stateful set 
- A controller Alertmanager cluster, where the members of this set are explicit cluster leaders instances that the worker cluster member instances must join.
- PVCs & volumes that persist the AlertManager instances stateful information (nflogs, silences, ...)
- A config map that contains Opni-Alerting's routing configuration. See [Routing Data Model](#Routing-Data-Model) section below. The config map is mounted into each alerting cluster instance.


Each active Opni Alerting deployment will contain at least one controller cluster AlertManager instance (in the minimal standalone case), and an HA instance will contain a variable set of both cluster controller instances and worker cluster instances.

The Alertmanager instances deployed by Opni-Alerting's controller are modified to contain an embedded server that runs on the same process as the base AlertManager instance. These embedded instances are responsible for injecting default webhooks for using by AlertManager as well as encompass some extra configuration syncing validation & safeguards.


## Alerting Gateway

The gateway-side Alerting server, henceforth called `Alerting plugin` is responsible for managing & applying the following user configurations:
- endpoints, specifications used by the `Alerting Cluster` to dispatch alerts
- conditions, specifications applied to datasources to evaluate observability data

The alerting plugin is also responsible for connecting to datasources:
- Aggregate available info from datasource into templates for the client
- Manage dependencies on datasources that make the observations required to evaluate conditions

The alerting plugin exposes an API to dynamically install and scale the `Alerting Cluster`, that delegates necessary updates to the controller through a cluster driver

In short, the alerting gateway plugin can be broken down into several sub-components :
- [Initialization Phase](#Initialization-Phase)
- [Conditions server](#Conditions-Server)
- [Endpoints server](#Endpoints-Server)
- [Ops server](#Ops-Server)
- [Trigger server](#Trigger-Server)

![alerting gateway architecture](https://user-images.githubusercontent.com/56211853/213018807-75acf44a-b924-4e82-b493-1adbfaa4a2db.png)

The alerting plugin also differentiates from other plugins because it must acquire connections to the gateway internals and other opni backends.

### Initialization Phase

The initialization phase of the alerting plugin is responsible for setting the up the correct adapters to:
- persistent storage
- the `Alerting Cluster`, managed by the [Alerting Controller](#Alerting-Controller)
- external datasources : opni backends & internal gateway state

In more detail, when the alerting plugin initializes it must:
1. Set up cluster driver, an adapter to the alerting controller 
2. Wrap the cluster driver in an API (OpsServer)
3. Acquire the storage api clients
4. Setup datasources:
  4.1. Acquire gateway internal streams, and setup persistent streams to watch the data streamed
  4.2. Acquire metrics ops backend client, and scrape the status api and send it to a persistent stream
  4.3. Acquire metrics admin client, to CRUD cortex rule objects
5. Reindex (re-apply) user configurations, if the external datasource dependencies aren't loaded. For details on how external datasource dependencies are loaded see [Datasource Implementations](#Datasource-Implementations)


### Ops Server

The Ops server is responsible for exposing an API that wraps a cluster driver that interacts with the alerting kubernetes-controller. See the [Alerting Controller](#Alerting-Controller) section for more details.

### Trigger Server

Trigger server is responsible for applying `active alert states` (trigger,resolve) to the Alerting cluster for non-prometheus datasources. Prometheus datasources have their own internal logic for applying these states to AlertManager.

### Conditions Server

The condition server is responsible for turning user specifications about how the system should behave into actionable alerts.

At a high level the condition server has these functionalities:
- Connect to external datasource(s), responsible for evaluating the specifications.
- Manage the remote datasource dependencies
- Return templates of available information to the end user based on data contained in the datasource(s)
- Allow the user to configure what actionable information gets returned to them and how often (rate-limiting)
- Where the actionable information gets sent
- Query stateful information about the running conditions, e.g. `Firing`, `Invalidated`, etc...

#### Condition CRUD API Dataflow
![condition api dataflow](https://user-images.githubusercontent.com/56211853/213264028-3c8651c4-c5d3-4d88-b0fc-a2cc9adc16b7.png)


For details on the inner workings of CRUD datasource dependencies requests, see the [Datasource Implementations](#Datasource-Implementations) section.

For details on the inner workings of CRUD internal routing requests see the [Internal Routing CRUD API Dataflow](#Internal-Routing-CRUD-API-Dataflow) section.

#### Status API Dataflow

![cond status api dataflow](https://user-images.githubusercontent.com/56211853/213263990-0922bbd9-7de5-4f42-bafa-27dbdc284cb9.png)


#### Silence API Dataflow

![silence api dataflow](https://user-images.githubusercontent.com/56211853/213281252-535bf272-aa7f-45cc-8c99-c8ac039b9c54.png)

The condition configuration persists the silence metadata so that the client can be informed directly.

The alerting cluster has a separate persistent object for tracking silences, based in silence ids instead of alert or condition ids, therefore
we treat the silence metadata in the alert conditions as a read-through cache to the underlying alerting cluster



### Endpoints Server

#### Endpoint CRUD API Dataflow

![endp crud api dataflow](https://user-images.githubusercontent.com/56211853/213278772-f4fbe495-721e-4d30-b8c8-e37d3485b130.png)


For details on the `Internal Routing CRUD API Dataflow` see the [Internal Routing CRUD API Dataflow](#Internal-Routing-CRUD-API-Dataflow) below.


#### Internal Routing CRUD API Dataflow

1. Get routing config map contents
2. Apply changes to the routing config map based on the nature of change made to user configurations
3. Tell the cluster driver to apply this new routing data
4. Controller mounts the new routing data
5. Controller updates config map annotations to force a remount inside the Alerting Cluster instances
6. Controller uses an exponential backoff retrier to reload each AlertManager instance, internally updates memory state of AlertManager's, but is eventually consistent
7. Reloads are only considered successful iff the Opni embedded server's, running on the same process as each AlertManager instance, passes the reload checks (an api exposed by the embedded server returns true if all reload checks have passed)


### Datasource Implementations

There are currently 2 datasources for Opni Alerting
- Internal : system critical information exposed by the gateway
- metrics : information exposed in metrics format by the Opni Metrics backend

The currently supported opni conditions map to:
- Agent disconnect -> internal datasource
- Capability unhealthy -> internal datasource
- Monitoring backend -> internal datasource
- Prometheus Query -> metrics datasource
- Kube State -> metrics datasource


#### Internal

Alerting conditions backed by internal datasources are evaluated using custom internal evaluator objects. These conditions are not evaluated using metrics, because we must have a way to observe the opni system with as little assumptions as possible.

Each internal datasource sets up a persistent stream that scrapes information on a stream/unary API exposed by the gateway.

The information on these persistent streams is backed by a durable consumer with a small buffer to replay information.

![internal evaluator](https://user-images.githubusercontent.com/56211853/213290251-449d15f2-7b8f-4fff-8f25-ef889e4e3964.png)

- Internal data APIs are read and then grouped by a given key, typically this key represents a unique cluster id. This is done for scaling internal conditions across multiple downstream clusters.
- For internal evaluators, all changes to them are propagated through an evaluation context. The values in the evaluation context are responsible for:
  - Telling the subscriber where to read its messages from **AND** how to convert those messages to a format the inner evaluator understands.
  - Telling the evaluator when to trigger/resolve alerts based on messages received from the subscriber over time. 


#### Metrics

Alerting conditions backed by metrics datasource are evaluated using prometheus rule objects.

More specifically, opni alerting manages these dependent objects via a CRUD rules API exposed by the metrics admin API.

Multiple rule objects are CRUDed (and organized by groups) depending on the template of the metrics-backed conditions

# Routing Data Model

(WIP/TODO : pending refactor)

