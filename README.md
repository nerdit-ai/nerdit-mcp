# Nerdit for Claude

Lets Claude deploy, run and share the apps you build, on your own machines or on a Nerdit box.
The plugin bundles the Nerdit connector (`https://mcp.nerdit.ai/mcp`, the same server as the
[Nerdit connector](https://claude.ai/directory/nerdit)) with five skills.

## Install

In Claude Code:

```
/plugin marketplace add nerdit-ai/nerdit-mcp
/plugin install nerdit@nerdit
```

Then run `/mcp` and sign in to Nerdit. You choose which projects or machines Claude may reach,
and you can disconnect it at any time from the Agents page at https://app.nerdit.ai.

You need a free Nerdit account and either a Pro box or a machine you link (free, up to five).
To install the engine on a machine, pinned to v0.10.2 and checked against its SHA-256:

```
curl -fsSLo install.sh https://raw.githubusercontent.com/nerdit-ai/nerdit/v0.10.2/packaging/install.sh
echo "45ad2eb6160383032b95ceea32eb775447df8155462066b8ec33de0288999dc0  install.sh" | shasum -a 256 -c -
NERDIT_VERSION=0.10.2 sh install.sh        # Linux: sudo NERDIT_VERSION=0.10.2 sh install.sh
```

The installer then verifies the release's signed `SHA256SUMS` before it extracts anything.
For another version, see https://docs.nerdit.ai.

## Skills

| Skill | Ask Claude |
|---|---|
| `build` | "Build me an agent that watches these feeds every morning and summarizes what changed." |
| `deploy` | "Deploy this repo to my Nerdit machine." |
| `diagnose` | "My app is down, find out why." |
| `custom-domain` | "Serve my app at app.example.com." |
| `share-app` | "Let alice@acme.com open this app." |

Secrets never go through the chat: when an app needs one, Claude asks you to run
`nerdit vars set <project> --secret --prompt KEY` yourself.

`build` reads the guides served by the engine on your machine (`get_guide`) before writing
code, so the `nerdit.toml` it writes matches that engine version. It needs an engine with guides;
on an older one it says so and offers the update. Skills never contain `nerdit.toml` syntax:
the `skills` CI workflow (`.github/workflows/skills.yml`) enforces that, along with the size limit.

## Other clients

- **Claude (web and desktop):** add the [Nerdit connector](https://claude.ai/directory/nerdit).
- **Cursor:** this repo is also a Cursor plugin (`.cursor-plugin/`, `mcp.json`).
- **Any MCP client:** add a remote server at `https://mcp.nerdit.ai/mcp` (Streamable HTTP,
  OAuth, no API key). See [llms-install.md](llms-install.md).
- **Local engine:** the self-hosted engine ([nerdit-ai/nerdit](https://github.com/nerdit-ai/nerdit))
  installed above also ships a stdio server: `nerdit mcp`.

This repo holds distribution files only: the plugin manifests, skills and directory metadata
(`server.json` for the official MCP registry, `lhm.plugin.json` for LobeHub).

Docs: https://docs.nerdit.ai · Privacy: https://nerdit.ai/privacy · Support: contact@nerdit.ai
