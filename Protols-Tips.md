# Protols Tips

This wiki contains general tips and opni-specific guides for using protols in vscode, as well as the standalone CLI.

## Useful editor features

### 1. Finding References

You can find references to any message, enum, enum value, extension, or field. Simply right-click on the symbol you want to search for and select "Find References".

**Examples (click to expand):**
<details>
<summary>Finding references to an extension</summary>

![image](https://github.com/rancher/opni/assets/8194899/9e231547-57b4-49c0-9839-bcc6675a6f9e)
![image](https://github.com/rancher/opni/assets/8194899/e3226628-f829-4f0f-86b8-d77a9a73c2b0)

</details>

<details>
<summary>Finding references to a field literal</summary>

![image](https://github.com/rancher/opni/assets/8194899/0a364a8d-ac17-4dec-a195-1c5409b9ef94)
![image](https://github.com/rancher/opni/assets/8194899/14c36d90-69bb-4680-9368-9aff4d67e9cb)
![image](https://github.com/rancher/opni/assets/8194899/e689bfdb-ea06-47b0-a17c-9b799100984f)

</details>

<details>
<summary>Finding references to a message type</summary>

![image](https://github.com/rancher/opni/assets/8194899/5e56fbc2-d325-4996-a6b4-e2e9ab4e5bc0)
![image](https://github.com/rancher/opni/assets/8194899/d97a200a-aea5-4b9d-b862-aa05f2520362)

</details>

### 2. "Synthetic" Imports

Some imports do not have associated source files on disk that can be opened normally in the editor. These include the "well-known"  `google/protobuf/*` imports, as well as imports from Go modules that do not have sources available. In these cases, protols will generate a "synthetic" source file based on the available descriptor information.

When navigating to one of these imports, for example by ctrl-clicking on the import path:

![image](https://github.com/rancher/opni/assets/8194899/03fd6051-bdf2-4fca-ad6a-3191138799f4)

or a symbol that is defined in the file:

![image](https://github.com/rancher/opni/assets/8194899/d6b2f252-311f-43e6-8fb4-5d4828256d33)

the synthetic source file will be seamlessly generated and opened in a read-only editor. Synthetic sources are fully interactive, just like regular source files.

### 3. Quick-fixes

Some quick-fixes are available and can be interacted with to fix or generate code. Available quick-fixes include:

- Remove unused imports

  ![image](https://github.com/rancher/opni/assets/8194899/5d77c008-d0bb-4834-9561-f13e83bd26c6)

- Add message definitions

  ![image](https://github.com/rancher/opni/assets/8194899/23199ebc-c365-41b8-9500-501b8cef11f3)


### 4. Editor Commands

A few helpful editor commands are available from the command palette:

![image](https://github.com/rancher/opni/assets/8194899/7c9052c6-3276-4b7b-aabb-2bbd8349dc8d)

* **Restart Language Server**: Restarts the language server subprocess
* **Stop Language Server**: Stops - and does not restart - the language server
* **Reindex Workspaces**: Clears all cached data and re-scans the workspace, without restarting the actual subprocess. Useful for debugging.
* **Show Document AST**: Opens a window next to the current document containing a textual representation of that document's protobuf AST. Auto-updates on save. Useful for debugging.

### 5. Auto-formatting

Protols will auto-format your code on save using a consistent style, similar to `gofmt`. In addition, the language server allows for a slightly more relaxed grammar than is defined by the protobuf spec (e.g. trailing commas, mismatched commas/semicolons, and certain empty declarations are allowed), which it will fix up during formatting. This provides a better experience while editing code, and makes common mistakes less frustrating to diagnose, like using a comma where a semicolon is expected (or vice versa), or leaving a trailing comma on the final entry of a list.

## CLI Tools

There are a handful of useful CLI commands built into the `protols` binary.

### `protols vet`

Similar to `go vet`, will perform validation and basic linting. Must be run from the workspace root.

![image](https://github.com/rancher/opni/assets/8194899/b9490bad-f20b-4690-8444-511b343cfb87)

### `protols fmt`

Similar to `go fmt`, will auto-format any existing source files.

![image](https://github.com/rancher/opni/assets/8194899/02a8b9b3-f3d1-41fd-b4ea-2b4b4d18e84c)


### `protols decode`

Decodes wire-format messages using type information from the workspace. Must be run from the workspace root.

![image](https://github.com/rancher/opni/assets/8194899/9d65d863-a2eb-427b-8c17-4514b67ba11e)

Useful for inspecting binary encoded web requests - see below for an example demo:

https://github.com/rancher/opni/assets/8194899/6a8bb4dc-01c7-47e7-b49b-e5d3199e7be3


