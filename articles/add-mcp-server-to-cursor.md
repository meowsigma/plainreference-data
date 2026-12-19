# Cursor MCP: How to Add a Server with mcp.json

> Add an MCP server to Cursor with the Customize panel or an mcp.json file: local stdio servers, remote URLs, environment variables, and where to check logs.

Published: 2026-11-30
Fact-checked against sources: 2026-11-30
Tags: mcp, dev-tools
Canonical: https://plainreference.com/articles/add-mcp-server-to-cursor/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

To add an MCP server to Cursor, either install one from the Customize panel's marketplace with one click, or edit an `mcp.json` file by hand. A project-specific server goes in `.cursor/mcp.json` inside the project; a server you want in every project goes in `~/.cursor/mcp.json` in your home folder. Local servers are declared with a `command` (the `stdio` transport), remote servers with a `url`. Once a server is configured and enabled, Cursor uses the tools it exposes automatically when they are relevant.

This guide follows Cursor's "Model Context Protocol (MCP)" documentation page (cursor.com/docs/mcp), as of November 2026. If you are not sure what the Model Context Protocol itself is, start with [What is the Model Context Protocol (MCP)?](https://plainreference.com/articles/what-is-model-context-protocol-mcp/). The same protocol is wired differently in other tools: see [How to Add an MCP Server to Claude Code](https://plainreference.com/articles/add-mcp-server-to-claude-code/) for the CLI route.

## What Cursor supports

MCP is an open protocol that connects an AI application to external tools and data sources. Cursor speaks three transports, according to its documentation:

| Transport | Runs | Deployed as | Input | Auth |
| :--- | :--- | :--- | :--- | :--- |
| `stdio` | Local | Cursor manages it | A shell command | Manual |
| `SSE` | Local or remote | A server | URL to an SSE endpoint | OAuth |
| `Streamable HTTP` | Local or remote | A server | URL to an HTTP endpoint | OAuth |

On the protocol side, Cursor's docs list Tools, Prompts, Resources, Roots, Elicitation and the Apps extension as supported. You can write an MCP server in any language that can print to `stdout` or serve an HTTP endpoint, such as Python, JavaScript or Go.

## Where Cursor reads MCP config

Two file locations matter for personal use:

- `.cursor/mcp.json` in your project, for project-specific tools.
- `~/.cursor/mcp.json` in your home directory, for tools available in every project you open in the editor or CLI.

One caveat from the docs: hosted Cloud Agents do not read your home `~/.cursor/mcp.json`. They use the servers configured at cursor.com/agents plus your team's servers. Self-hosted workers also pick up command servers bundled in the worker's local plugins and command or loopback URL servers in the worker machine's own `~/.cursor/mcp.json`.

## Add a local server (stdio)

A local server is a command Cursor launches for you. In `mcp.json`, each server entry lives under `mcpServers`, keyed by name. For a Node.js server started through `npx`:

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "mcp-server"],
      "env": {
        "API_KEY": "value"
      }
    }
  }
}
```

The `command` field is required and must be available on your system path or given as a full path; `npx`, `node`, `python` and `docker` are the examples Cursor lists. `args` passes arguments to the command, and `env` passes environment variables, which is how you hand the server an API key instead of editing the server code.

A Python server looks the same with a different command:

```json
{
  "mcpServers": {
    "server-name": {
      "command": "python",
      "args": ["mcp-server.py"],
      "env": {
        "API_KEY": "value"
      }
    }
  }
}
```

Stdio entries also accept an optional `envFile` field pointing at an environment file, for example `.env` or `${workspaceFolder}/.env`. The docs note that `envFile` is available only for stdio servers: remote HTTP and SSE entries do not support it, so for those you interpolate real environment variables instead (see below).

## Add a remote server (HTTP or SSE)

A remote server is just a URL plus headers:

```json
{
  "mcpServers": {
    "server-name": {
      "url": "http://localhost:3000/mcp",
      "headers": {
        "API_KEY": "value"
      }
    }
  }
}
```

For remote servers that require OAuth, Cursor supports static client credentials: add an `auth` object with a `CLIENT_ID` (required), an optional `CLIENT_SECRET`, and optional `scopes`. Use this route when the provider gives you fixed credentials, requires you to whitelist a redirect URL, or does not support dynamic client registration. When the `auth` object is absent and the provider supports it, Cursor registers as a public client through dynamic registration; sign-in uses the authorization code flow with PKCE.

Two fixed redirect URLs appear in the docs, and you register the ones matching your surfaces: `https://www.cursor.com/agents/mcp/oauth/callback` for web and Cursor Agents, and `http://localhost:8787/callback` for the desktop app.

## Keep secrets out of the file

Values in `mcp.json` support interpolation in the `command`, `args`, `env`, `url` and `headers` fields. The documented syntax includes `${env:NAME}` for environment variables, `${userHome}`, `${workspaceFolder}` (the project root that contains `.cursor/mcp.json`), `${workspaceFolderBasename}`, and `${pathSeparator}`. A remote entry that pulls a token from your shell looks like this:

```json
{
  "mcpServers": {
    "remote-server": {
      "url": "https://api.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MY_SERVICE_TOKEN}"
      }
    }
  }
}
```

The docs recommend environment variables over hardcoded values for OAuth client credentials and keys generally.

## One-click installs and marketplaces

For official plugins, Cursor's docs point to the Cursor Marketplace, reachable from Customize: clicking "Add to Cursor" on a marketplace entry installs the server and starts OAuth authentication. For community plugins and MCP servers, the docs point to cursor.directory. Team admins can additionally distribute servers through a team marketplace, and those appear in Customize alongside personal and workspace servers.

Because a community server runs code on your machine and can reach external services, Cursor's own security checklist is worth following before you add one: verify the source, check what data and APIs the server will access, use restricted API keys with minimal permissions, and for critical integrations review the server's source code.

## Use, verify, and debug

Once configured, Cursor uses the tools listed under `Available Tools` automatically when relevant, including in Plan Mode; you can also name a tool directly. By default Cursor asks for approval before running an MCP tool, and the arrow next to a tool name shows the arguments it is about to receive. MCP follows the same run modes as terminal commands: in Auto-review mode, allowlisted MCP tools run immediately and everything else routes through the classifier.

Three debugging handles from the docs:

- Enable or disable servers from **Customize** in the sidebar; disabled servers do not load or appear in chat, which the docs recommend for troubleshooting or reducing tool clutter.
- Read logs in the Output panel (`Cmd+Shift+U`), selecting "MCP Logs" from the dropdown. The logs show server initialization, tool calls and error messages.
- Note that Cloud Agents keep their own MCP sign-ins on Cursor's servers: signing out locally does not sign out Cloud Agents, which you log out per server from the server's Cloud row in Customize.

That is the whole loop: put the entry in the right `mcp.json`, give the server its credentials through `env`, `envFile` or `${env:...}` interpolation, toggle it on in Customize, and watch MCP Logs if the connection does not come up.

## Sources

1. [Model Context Protocol (Cursor documentation)](https://cursor.com/docs/mcp.md)
2. [What is the Model Context Protocol? (MCP documentation)](https://modelcontextprotocol.io/introduction)

## Cite this page

PlainReference. "Cursor MCP: How to Add a Server with mcp.json." Published 2026-11-30. https://plainreference.com/articles/add-mcp-server-to-cursor/
