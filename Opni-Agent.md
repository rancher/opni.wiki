# Agent

The Opni Agent provides a secure channel for sending observability data to the central Opni cluster from a separate downstream cluster. The agent itself is only responsible for authenticating and connecting to the gateway, and loading plugins. Most of the actual agent-side logic is contained within plugins.

## Agent Startup

![](https://lucid.app/publicSegments/view/912a5452-8c07-4f09-a97f-72dac9c1c619/image.png)

## Bootstrap Process

![](https://lucid.app/publicSegments/view/a7f6a446-66bd-4f8e-a2be-1c735367ad8b/image.png)

The bootstrap process runs once, the first time an agent is started. The ultimate goal of the bootstrap process is to generate a keyring, which is a set of secret keys and certificates. At the end of the bootstrap process, both the gateway and agent will be in possession of an identical keyring. This keyring is used for agent authentication in all subsequent connections to the gateway, and the bootstrap token is discarded.

To bootstrap successfully, an agent needs:

- A valid bootstrap token, generated from the Gateway Management API
- A configured trust strategy. PKP (public key pinning) is most common, and requires a certificate fingerprint from the gateway. This can be obtained from the Opni CLI with the command `opni certs info` or `opni certs pin`.

Once the bootstrap process is complete, the agent can now use its keyring to authenticate to protected APIs.

## Plugin Sync

![](https://lucid.app/publicSegments/view/0d83f00e-17dd-4aa9-be26-44280fd6841c/image.png)

The first thing the agent will do after bootstrapping is sync its plugin binaries with the gateway. There is a strict requirement that the plugins loaded on the agent must be an exact byte-for-byte match to the ones currently loaded on the gateway. Plugins can operate in either "Gateway Mode" or "Agent Mode", which will determine, among other things, the set of plugin APIs it serves.

To sync plugins, the agent connects to the a service on the gateway's public gRPC server, authenticates using its keyring, and shares its plugin manifest (a list of each plugin and its associated metadata, including a checksum of the binary). The gateway compares its own manifest with the agent's and sends updated plugins or binary patches as needed to ensure the agent's plugins match. The gateway's manifest is also used to ensure plugins are valid before loading.

## Plugin Loading

![](https://lucid.app/publicSegments/view/c5f1b6be-5128-4a75-ae29-0a28b657fbd3/image.png)

Once plugins are synchronized, they will be validated against the latest plugin manifest and loaded using the agent's plugin loader. The APIs served by each plugin will be connected to the agent through the go-plugin system.

## Stream Connection

Once plugins are loaded, the final step to start the agent is to establish an authenticated bidirectional stream to the gateway, over which all subsequent communications will take place.