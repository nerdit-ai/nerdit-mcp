# Installing the Nerdit MCP server

Nerdit is a remote MCP server with OAuth. Nothing needs to be installed locally.

1. Add a remote MCP server named `nerdit` with the URL `https://mcp.nerdit.ai/mcp` (Streamable HTTP). No API key and no headers.
2. On first use the client opens Nerdit's sign-in in the browser. The user signs in (or creates a free account at https://app.nerdit.ai), chooses which projects or machines the agent may reach, and approves.
3. If the user has no machine yet, they can start a Pro box from https://app.nerdit.ai/box, or install the engine on their own machine, pinned to v0.10.2 and checked against its SHA-256, then link it:

```
curl -fsSLo install.sh https://raw.githubusercontent.com/nerdit-ai/nerdit/v0.10.2/packaging/install.sh
echo "45ad2eb6160383032b95ceea32eb775447df8155462066b8ec33de0288999dc0  install.sh" | shasum -a 256 -c -
NERDIT_VERSION=0.10.2 sh install.sh        # Linux: sudo NERDIT_VERSION=0.10.2 sh install.sh
```
4. Check the connection by calling `nerdit_list_nodes`.

The self-hosted engine (github.com/nerdit-ai/nerdit) also ships a local stdio server: once installed as above, run `nerdit mcp`.
