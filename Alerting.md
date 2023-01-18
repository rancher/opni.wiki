# Alerting terminology

- Conditions : specifications around how to evaluate observations in the system
- Alerts : active state of the system
- Endpoints : recipients of the state of the system
- Routing : how to map Alerts -> Endpoints

# Architecture

## Gateway-Side

(WIP)

The alerting gateway plugin can be broken down into several sub-components :
- [Conditions server](#Conditions-Server)
- [Endpoints server](#Endpoints-Server)
- [Ops server](#Ops-Server)
- [Trigger server](#Trigger-Server)

![alerting gateway architecture](https://user-images.githubusercontent.com/56211853/213018807-75acf44a-b924-4e82-b493-1adbfaa4a2db.png)

The alerting gateway plugin is also somewhat unique in the sense that it must interact with the other gateway side components of opni.

#### Startup Flow

### Conditions Server

The condition server is responsible for turning user specifications about how the system should behave into actionable alerts.

At a high level the condition server has these functionalities:
- Connect to external datasource(s), responsible for evaluating the specifications.
- Manage the remote datasource dependencies
- Return templates of available information to the end user based on data contained in the datasource(s)
- Allow the user to configure what actionable information gets returned to them and how often (rate-limiting)
- Where the actionable information gets sent
- Query stateful information about the running conditions, e.g. `Firing`, `Invalidated`, etc...

#### High level Condition CRUD API Dataflow
![condition api dataflow](https://user-images.githubusercontent.com/56211853/213264028-3c8651c4-c5d3-4d88-b0fc-a2cc9adc16b7.png)

#### High level Status API Dataflow

![cond status api dataflow](https://user-images.githubusercontent.com/56211853/213263990-0922bbd9-7de5-4f42-bafa-27dbdc284cb9.png)


#### Silence Dataflow

(WIP)

#### Datasource breakdown





### Endpoints Server


#### Endpoint CRUD API Dataflow

(WIP)

![endpoint architecture](https://user-images.githubusercontent.com/56211853/213017682-c1d2cc40-b065-49f7-9194-eac9e6566352.png)

### Ops Server

The Ops server is responsible for exposing an API that wraps a cluster driver that interacts with the alerting kubernetes-controller. See the [Alerting Controller](#Alerting-Controller) section below for more details.

## Alerting Controller

![alerting controller architecture](https://user-images.githubusercontent.com/56211853/213018703-1799b729-d800-4193-a8c8-4b58bcdd2e1f.png)

The alerting kubernetes controller is responsible for deploying & managing:
- A worker Alertmanager cluser, as a stateful set 
- A controller Alertmanager cluster, where the members of this set are explicit cluster leaders instances that the worker cluster member instances must join.
- PVCs & volumes that persist the AlertManager instances stateful information (nflogs, silences, ...)
- A config map that contains Opni-Alerting's routing configuration. See [routing configuration details]() section below. The config map is mounted into each alerting cluster instance.


Each active Opni Alerting deployment will contain at least one controller cluster AlertManager instance (in the minimal standalone case), and an HA instance will contain a variable set of both cluster controller instances and worker cluster instances.

The Alertmanager instances deployed by Opni-Alerting's controller are modified to contain an embedded server that runs on the same process as the base AlertManager instance. These embedded instances are responsible for injecting default webhooks for using by AlertManager as well as encompass some extra configuration syncing validation & safeguards.



