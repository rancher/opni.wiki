
# Agent

The Opni agent provides a secure channel for sending observability data from a downstream cluster to the central Opni cluster. The agent handles the responsibility of authenticating and connecting to the gateway, and loading plugins, wherein the majority of agent-side logic resides.

## Agent Startup

![](https://lucid.app/publicSegments/view/912a5452-8c07-4f09-a97f-72dac9c1c619/image.png)

## Bootstrap Process

![](https://lucid.app/publicSegments/view/a7f6a446-66bd-4f8e-a2be-1c735367ad8b/image.png)

The bootstrap process runs once, when an agent starts for the first time. The main goal is to generate a keyring, a set of secret keys and certificates. By the end of the bootstrap process, both the gateway and agent will have an identical keyring. From now on, the agent will use this keyring to authenticate to the gateway, and it will discard the bootstrap token.

To run the bootstrap process, the agent must have:

- A valid bootstrap token, which an administrator generates from the Gateway Management API
- A configured trust strategy, with PKP (public key pinning) being the most common. To use PKP, you need to obtain a certificate fingerprint from the gateway. You can do this by running the command `opni certs info` or `opni certs pin` on the Opni CLI.

After the bootstrap process is complete, the agent can now use its keyring to authenticate to protected APIs.

## Plugin Sync

![](https://lucid.app/publicSegments/view/0d83f00e-17dd-4aa9-be26-44280fd6841c/image.png)

The first thing the agent will do after bootstrapping is sync its plugin binaries with the gateway. There is a strict requirement that the plugins loaded on the agent must be an exact byte-for-byte match to the ones currently loaded on the gateway. Plugins can operate in either "gateway mode" or "agent mode" which will decide, among other things, the set of plugin APIs it serves.

To sync plugins, the agent connects to the a service on the gateway's public gRPC server, authenticates using its keyring, and shares its plugin manifest. The plugin manifest is a list of each plugin and its associated metadata, including a checksum of the binary. The gateway compares its own manifest with the agent's and sends updated plugins or binary patches as needed. The gateway's manifest is also used to validate plugins before loading.

## Plugin Loading

![](https://lucid.app/publicSegments/view/c5f1b6be-5128-4a75-ae29-0a28b657fbd3/image.png)

The agent synchronizes its plugins with the Gateway, then validates them using the latest plugin manifest and loads them using the agent's plugin loader. The APIs served by each plugin will connect to the agent through the go-plugin system.


## Stream Connection

After loading the plugins, the final step for the agent to start is to establish an authenticated bidirectional stream to the Gateway. All subsequent communications will occur over this stream.
