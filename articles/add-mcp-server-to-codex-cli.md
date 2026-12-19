# Add an MCP server to Codex CLI: commands, config.toml and OAuth login

> Run codex mcp add <name> -- <command>, or add a [mcp_servers.name] table to ~/.codex/config.toml. Verify with codex mcp list or /mcp. As of November 2026.

Published: 2026-11-29
Fact-checked against sources: 2026-11-29
Tags: mcp, dev-tools
Canonical: https://plainreference.com/articles/add-mcp-server-to-codex-cli/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

The fastest way to add an MCP server to Codex CLI is one command:

```bash
codex mcp add <server-name> -- <server-command>
```

That writes a `[mcp_servers.<server-name>]` entry into Codex's configuration file
(`~/.codex/config.toml`). You can also edit that file directly for finer control.
Verify the server is registered with `codex mcp list`, or type `/mcp` inside the
`codex` terminal UI to see your active MCP servers. All of this reflects OpenAI's
Codex documentation as of November 2026.

## Prerequisites

- Codex CLI installed and signed in (the `codex` command available in your shell).
- For servers distributed as Node packages, `npx` — the package runner included
  with npm — downloads and starts them on demand. OpenAI's own example uses it.

## Add a stdio server with one command

A stdio server runs as a local process that Codex starts from a command. OpenAI's
documentation gives Context7, which it describes as a free MCP server for developer
documentation, as the example:

```bash
codex mcp add context7 -- npx -y @upstash/context7-mcp
```

Pass environment variables the server needs with `--env`, before the `--` separator:

```bash
codex mcp add <server-name> --env VAR1=VALUE1 --env VAR2=VALUE2 -- <stdio server-command>
```

The Context7 package is published on npm as `@upstash/context7-mcp`
(version 4.9.1 at the time of writing), which is what the `npx` argument resolves.

## What Codex writes: config.toml

Codex stores MCP configuration in `config.toml` alongside its other settings, by
default at `~/.codex/config.toml`. Each server gets a `[mcp_servers.<server-name>]`
table. Per the Codex documentation, the ChatGPT desktop app, Codex CLI and the IDE
extension share this configuration on the same host, so a server you add once is
available when you switch between those clients.

You can also scope servers to one project by putting the same tables in
`.codex/config.toml` inside that project; the documentation notes this applies to
trusted projects only.

A hand-written stdio entry uses the keys from the documentation's STDIO servers
list — `command` required; `args`, `env`, `env_vars`, `cwd` optional:

```toml
[mcp_servers.context7]
command = "npx"
args = ["-y", "@upstash/context7-mcp"]
env = { EXAMPLE_KEY = "value" }
cwd = "/path/where/the/server/starts"
```

`env_vars` controls which of your shell's environment variables are forwarded to
the server. Entries can be plain names or objects with a source, e.g.
`env_vars = ["LOCAL_TOKEN", { name = "REMOTE_TOKEN", source = "remote" }]`; plain
names and `source = "local"` read from Codex's local environment, while
`source = "remote"` reads from the remote executor environment and requires remote
MCP stdio, per the documentation.

## Add a Streamable HTTP server

For a server you reach over the network instead of a local process, the table uses
`url` (required) plus optional auth and header keys documented for Streamable HTTP
servers:

- `auth`: which authentication to try after configured bearer tokens and
  authorization headers — `oauth` (the default) for stored MCP OAuth credentials,
  or `chatgpt` to use the current ChatGPT session for the trusted first-party
  ChatGPT origin with stored OAuth as a fallback.
- `bearer_token_env_var`: the name of an environment variable holding a bearer
  token to send in `Authorization`.
- `http_headers`: a map of header names to static values; `env_http_headers` maps
  header names to environment variable names instead.
- `http_headers_helper`: a local command that prints a JSON object of headers, such
  as `{"X-Auth": "temporary-token"}`; the documentation marks it as supported for
  HTTP MCP connections made from the local environment only.

```toml
[mcp_servers.example]
url = "https://mcp.example.com"
bearer_token_env_var = "MCP_EXAMPLE_TOKEN"
```

The documentation says that if no credential source resolves, Codex can connect to
the server without authentication, and you can start an OAuth login separately with
`codex mcp login <server-name>`.

## Log in to an OAuth server

For servers that support OAuth, run:

```bash
codex mcp login <server-name>
```

If you are on a terminal without a local browser, add `--no-browser`: Codex prints
an authorization URL, you open it in a browser, sign in, and paste the full
redirect URL back into the terminal — even if the browser can't load the callback
page. The documentation also shows `--scopes` for requesting specific scopes
(for example `codex mcp login <server-name> --scopes read,write`) and
`--oauth-client-registration cimd` or `dcr` to choose the client registration
method. Under "Supported MCP features" the documentation lists OAuth including
Client ID Metadata Documents (CIMD) and Dynamic Client Registration (DCR) for
Streamable HTTP servers.

## Useful per-server options

The documentation's configuration list includes switches worth knowing:

- `startup_timeout_sec`: seconds allowed for the server to start; the documented
  default is `10`.
- `enabled`: set `false` to disable a server without deleting its entry.
- `required = true`: makes startup fail if that enabled server isn't reachable,
  per the documentation.
- `enabled_tools` (allow list) and `disabled_tools` (deny list, applied after the
  allow list).
- `default_tools_approval_mode`: the default approval behavior for the server's
  tools.

## Check that it works

Two checks, both from the documentation:

- `codex mcp list` — shows configured servers; `codex mcp --help` lists every
  available MCP subcommand.
- Inside the `codex` terminal UI, `/mcp` — shows your active MCP servers.

If a stdio server starts slowly, raise `startup_timeout_sec` rather than assuming
the server is broken; the default is 10 seconds.

## A tip if you build your own server

Codex reads the MCP `instructions` field returned during initialization and uses
it as server-wide guidance alongside the server's tools. The documentation
recommends keeping the first 512 characters self-contained so the most important
guidance is visible while Codex is deciding how to use the server.

## Related

- [How to add an MCP server to Claude Code](https://plainreference.com/articles/add-mcp-server-to-claude-code/)
- [What is the Model Context Protocol (MCP)?](https://plainreference.com/articles/what-is-model-context-protocol-mcp/)

## Sources

1. [OpenAI Codex documentation: Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)
2. [npm registry: @upstash/context7-mcp](https://registry.npmjs.org/@upstash/context7-mcp)
3. [npm docs: npx package runner](https://docs.npmjs.com/cli/commands/npx)

## Cite this page

PlainReference. "Add an MCP server to Codex CLI: commands, config.toml and OAuth login." Published 2026-11-29. https://plainreference.com/articles/add-mcp-server-to-codex-cli/
