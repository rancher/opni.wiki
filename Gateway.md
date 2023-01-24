
# Gateway

The Gateway is the central point of entry for the Opni system. It's a multi-faceted API server that manages connections and communication with agents. The Gateway comprises several servers, each with a specific role.

## API Servers

![](https://lucid.app/publicSegments/view/4ee66676-6d38-4177-84e8-088037947715/image.png)

- **Public gRPC API Server**: This is the only publicly accessible server, offering a minimal set of APIs necessary for agents to authenticate and connect to the gateway. Most other interactions with the gateway occur through a long-lived bidirectional stream, which agents initiate by connecting to a service on this endpoint.

- **Internal Management Server**: This server exposes RESTful APIs for managing core internal resources such as clusters, bootstrap tokens, RBAC objects, and capabilities. Additionally, it enables API extensions, allowing plugins to expose custom gRPC services at the same endpoint as the core management API. These endpoints aren't accessible outside the cluster.

- **Internal HTTP Server**: This server handles the `/metrics` endpoint and the admin dashboard. The dashboard is a single page app served from static web assets embedded into the binary at build time. The HTTP server also supports API extensions, allowing plugins to register custom routes. Similar to the management server, these endpoints aren't accessible outside the cluster.

- **Local HTTP Server**: This server, only accessible within the gateway pod, handles the `/debug/pprof` endpoint for diagnostics and the `/healthz` endpoint for Kubelet health checks.


## Plugin APIs

The gateway uses the [hashicorp/go-plugin](https://github.com/hashicorp/go-plugin) library to manage plugins. A fixed set of interfaces are available for plugins to implement. These interfaces let plugins interact with different systems within the gateway. A single plugin binary can have implementations for many interfaces, and there are no required interfaces.

Plugins contain the majority of the implementation details and logic for the "capabilities" of Opni, such as Monitoring and Logging. They may also contain other APIs that aren't part of the core gateway.

## Plugin Loader

The agent uses a Plugin Loader to load plugin binaries from disk. The agent loads the plugins once on startup, and it doesn't unload or restart them. The plugin loader loads all plugins at the same time in parallel. Plugins can't have dependencies on other plugins, but they can use the management API to query for the existence of specific API extensions, for example.

### Compiling Plugins

The `plugins/` directory stores all plugin code. Each subdirectory has a main module, which compiles to a separate plugin binary, named `plugin_<subdirectory>`. For example, the `plugins/example` directory contains a main module that compiles to `plugin_example`. The plugin loader will only load binaries prefixed with `plugin_`.

## API Extensions

API Extensions are an important mechanism that enables a plugin to communicate with other systems in the central Opni cluster, with agents, other plugins, and with the admin dashboard and CLI. The gateway facilitates transparently routing relevant API requests to the plugins, making the process of implementing API extensions easy.

### Management API Extensions

![](https://lucid.app/publicSegments/view/170d81f3-4601-41da-bf18-defa8b3e90aa/image.png)

### HTTP API Extensions

![](https://lucid.app/publicSegments/view/3ed72823-c3af-4449-91a7-f3c661c213ea/image.png)

### Stream API Extensions

![](https://lucid.app/publicSegments/view/1b0feb63-c1d2-40fc-b72d-05b30f80a023/image.png)
