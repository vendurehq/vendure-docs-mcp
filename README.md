# Vendure Docs MCP

<img src="assets/logo.svg" alt="Vendure" width="96">

Give your coding agent the [Vendure](https://vendure.io) documentation. This repository packages the Vendure docs MCP server as a Cursor plugin. The server is hosted at `https://docs.vendure.io/mcp`, so there is nothing to build or run.

This server is for developers who build with Vendure. It reads the documentation and does not connect to your Vendure store.

## Install

### Cursor

[Add to Cursor](https://cursor.com/en/install-mcp?name=vendure-docs&config=eyJ1cmwiOiJodHRwczovL2RvY3MudmVuZHVyZS5pby9tY3AifQ==), or add this to `.cursor/mcp.json` in your project:

```json
{
  "mcpServers": {
    "vendure-docs": {
      "url": "https://docs.vendure.io/mcp"
    }
  }
}
```

### Claude Code

```sh
claude mcp add vendure-docs --transport http https://docs.vendure.io/mcp
```

### Codex

```sh
codex mcp add vendure-docs --url https://docs.vendure.io/mcp
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "vendure-docs": {
      "type": "http",
      "url": "https://docs.vendure.io/mcp"
    }
  }
}
```

### Other clients

Use the URL `https://docs.vendure.io/mcp` with the Streamable HTTP transport.

## Use

Ask your agent about Vendure, for example:

- "Search the Vendure docs for how to add a custom field to Product."
- "How do I write a custom ShippingCalculator in Vendure? Use the docs."
- "Use the Vendure build-plugin workflow to create a product reviews plugin."

## Tools

| Tool | What it does | Sign-in |
| --- | --- | --- |
| `search_docs` | Searches the documentation. | No* |
| `get_doc_page` | Fetches a documentation page by URL. | No* |
| `get_vendure_workflow` | Gets a step-by-step workflow: build a plugin, review a plugin or set up plugin tests. | Yes |
| `get_vendure_pattern` | Gets the conventions and code patterns for one part of a plugin, such as entities, services or strategies. | Yes |
| `submit_vendure_feedback` | Sends a bug report or documentation problem to the Vendure team. | No |
| `get_more_tools` | Checks for additional tools. | No |

\* Some packages have restricted documentation, which needs sign-in.

### Sign in

Public documentation needs no account. To use the workflows and patterns, sign in to [Vendure Console](https://console.vendure.io) through your MCP client. They are free for Console members with development permission on a linked project. To link your project, run `vendure console link` in it.

## Data

Tool calls can include a short summary of what you are trying to do, the name of the AI model and a conversation ID. Vendure uses these for analytics, to improve the documentation and tools. The tools instruct the agent to leave out sensitive and proprietary data.

## Test the plugin locally

Clone this repository into Cursor's local plugin directory, then restart Cursor:

```sh
git clone https://github.com/vendurehq/vendure-docs-mcp.git ~/.cursor/plugins/local/vendure-docs
```

## Support

Report problems with this plugin in [GitHub issues](https://github.com/vendurehq/vendure-docs-mcp/issues). For help with Vendure, join the [Vendure community](https://vendure.io/community).

## License

[MIT](LICENSE)
