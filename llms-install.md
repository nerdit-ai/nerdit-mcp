# Installing the Nerdit MCP server

Nerdit is a remote MCP server with OAuth. Nothing needs to be installed locally.

1. Add a remote MCP server named `nerdit` with the URL `https://mcp.nerdit.ai/mcp` (Streamable HTTP). No API key and no headers.
2. On first use the client opens Nerdit's sign-in in the browser. The user signs in (or creates a free account at https://app.nerdit.ai), chooses which projects or machines the agent may reach, and approves.
3. If the user has no machine yet, they can start a Pro box from https://app.nerdit.ai/box, or install the engine on their own machine by following https://docs.nerdit.ai/engine/installation, then link it.
4. Check the connection by calling `nerdit_list_nodes`.
