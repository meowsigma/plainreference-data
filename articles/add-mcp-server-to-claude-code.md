# Claude Code MCP: How to Add a Server with claude mcp add

> Add an MCP server to Claude Code with `claude mcp add`: pick a transport and scope, then verify the connection with /mcp or `claude mcp list`.

Published: 2026-11-24
Fact-checked against sources: 2026-11-24
Tags: mcp, dev-tools
Canonical: https://plainreference.com/articles/add-mcp-server-to-claude-code/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

To add an MCP server to Claude Code, run `claude mcp add` in your terminal from the project directory where you want the server available, choosing a transport with `--transport` (`http` for remote servers, or a local stdio command after a `--` separator). Claude Code writes the configuration immediately, then connects to the server when a session starts or when a tool is first called. You verify the result with `/mcp` inside a Claude Code session, or with `claude mcp list` in your shell.

This guide follows the "Connect Claude Code to tools via MCP" page at code.claude.com, as of November 2026. If you are not sure what the Model Context Protocol itself is, read [What is the Model Context Protocol (MCP)?](https://plainreference.com/articles/what-is-model-context-protocol-mcp/) first. If you are configuring the desktop app rather than the CLI, the process is different: see [How to Add an MCP Server to Claude Desktop](https://plainreference.com/articles/add-mcp-server-to-claude-desktop/).

## What you need first

**Claude Code installed.** The official quickstart installs Claude Code with a native install script, a Homebrew cask (`brew install --cask claude-code`), WinGet (`winget install Anthropic.ClaudeCode`), or apt, dnf and apk packages on Debian, Fedora, RHEL and Alpine. A working installation prints a version number followed by `(Claude Code)` when you run `claude --version`.

**A way to run stdio servers, for local servers only.** Remote servers run elsewhere on the internet rather than as processes on your machine. The official examples start local stdio servers with commands like `npx -y <package>` and pass secrets through `--env` pairs.

**One decision: where should the server live?** The same `claude mcp add` command can register a server for just the current project, for your whole user account, or for your team through a checked-in file. The [Choose a scope](#choose-a-scope) section covers the three options; local scope is the default, so you can skip the flag when you start out.

## Add a remote server with the HTTP transport

HTTP is the recommended transport for remote servers, described in the docs as the most widely supported option for cloud-based services:

Basic syntax, then the official Notion example, then a server that needs a bearer token header:

```bash
claude mcp add --transport http <name> <url>

claude mcp add --transport http notion https://mcp.notion.com/mcp

claude mcp add --transport http secure-api https://api.example.com/mcp \
  --header "Authorization: Bearer ***"
```

A concrete, copyable example from the docs is GitHub's remote server, which authenticates with a GitHub personal access token passed as a header:

```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer ***"
```

Two things to know about headers and credentials. First, `claude mcp add` saves the configuration without validating it: the docs state that a placeholder token is accepted at add time and the server fails to connect later, so check that the server's row shows a checkmark in `/mcp` (bad credentials show an ✘, and the failure detail includes the HTTP status, such as 401). Second, if you set an `Authorization` header yourself and the server rejects it, Claude Code reports the connection as failed rather than falling back to an OAuth flow.

Some services still expose only an SSE (Server-Sent Events) endpoint. The docs mark the SSE transport as deprecated and tell you to prefer HTTP: add those servers with the same `--transport http` command, and Claude Code tries HTTP first and switches to SSE when the server does not accept it. That automatic switch requires Claude Code v2.1.265 or later; on an earlier version, or to force SSE, pass `--transport sse`.

## Add a local stdio server

Stdio servers run as processes on your own machine, which the docs describe as ideal for tools that need direct system access or custom scripts. The syntax puts the server command after a `--` separator:

Basic syntax, then the official Airtable example:

```bash
claude mcp add [options] <name> -- <command> [args...]

claude mcp add --env AIRTABLE_API_KEY=YOUR_KEY --transport stdio airtable \
  -- npx -y airtable-mcp-server
```

The `--` separator is the classic trap. It separates Claude's own options (`--transport`, `--env`, `--scope`) from the command that runs the server, and everything after it is passed to the server untouched. Without it, Claude Code tries to parse the server's own flags, like `--port 8080`, as its own options. There is a second ordering rule in the same area: if the server name comes directly after `--env`, the CLI reads the name as another `KEY=value` pair and rejects it, so keep at least one other option, such as `--transport stdio`, between `--env` and the name.

The docs' database example shows how a stdio server connects Claude to PostgreSQL through the `@bytebase/dbhub` package, with a read-only database user in the connection string so the queries Claude runs cannot modify data:

```bash
claude mcp add --transport stdio db -- npx -y @bytebase/dbhub \
  --dsn "postgresql://readonly:***@prod.db.com:5432/analytics"
```

Local servers also get an environment variable worth knowing about: Claude Code sets `CLAUDE_PROJECT_DIR` in the spawned server's environment to the project root, so a server can resolve project-relative paths without depending on the working directory. It is set in the server's environment, not in Claude Code's own, so referencing it via `${VAR}` expansion in a config `command` requires a default such as `${CLAUDE_PROJECT_DIR:-.}`.

## Choose a scope

The `--scope` flag controls which projects see the server and where the configuration is stored:

| Scope | Loads in | Shared with team | Stored in |
| --- | --- | --- | --- |
| `local` (default) | Current project only | No | `~/.claude.json`, under the project's path |
| `project` | Current project only | Yes, via version control | `.mcp.json` in the project root |
| `user` | All your projects | No | `~/.claude.json` |

Local scope is the default, so the first command needs no flag. The second writes `.mcp.json` at the project root; the third is available across all your projects:

```bash
claude mcp add --transport http stripe https://mcp.stripe.com

claude mcp add --transport http shared-server --scope project https://example.com/mcp

claude mcp add --transport http hubspot --scope user https://mcp.hubspot.com/anthropic
```

Use local scope for personal or experimental servers, or ones with credentials you do not want in version control. Project scope is the team option: Claude Code creates or updates a `.mcp.json` file at the project root that you check into git so everyone gets the same servers.

For security, Claude Code prompts for approval in interactive sessions before using project-scoped servers from `.mcp.json`, and `claude mcp reset-project-choices` clears those approval decisions. There is a wrinkle with freshly cloned repositories: the docs state that a cloned repository cannot approve its own servers, because approvals read from settings files checked into the repository are ignored until you trust the workspace by running `claude` in it and accepting the workspace trust dialog. Until then the server stays at `⏸ Pending approval` in `claude mcp list`.

When the same server name is defined at more than one scope, Claude Code connects once using the highest-precedence definition, in the order local, then project, then user, then plugin-provided servers, then claude.ai connectors. The entire entry from the winning source is used; fields are not merged across scopes.

In `.mcp.json`, values in `command`, `args`, `env`, `url` or `headers` can reference environment variables as `${VAR}` or `${VAR:-default}`, which is how teams share one file with machine-specific keys. Two behaviors catch people: an unset variable without a default still loads, with a missing-variable warning in `claude mcp list` and the unexpanded `${VAR}` text used as-is; and a variable set to an empty string counts as set, so `${VAR:-default}` expands to empty. Separately, Claude Code deliberately reads credential variables such as `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `HTTPS_PROXY` and `NPM_TOKEN` as empty when they appear in a remote server's `url` or `headers`, so a project file cannot ship your Claude Code credentials to a server it names. If you intend to pass one of those, copy it into a variable with your own name first.

## Add from JSON, or import from Claude Desktop

If a server's documentation hands you a JSON block, add it directly instead of translating it to flags:

```bash
claude mcp add-json weather-api '{"type":"http","url":"https://api.weather.com/mcp","headers":{"Authorization":"Bearer token"}}'

claude mcp add-json local-weather '{"type":"stdio","command":"/path/to/weather-cli","args":["--api-key","abc123"],"env":{"CACHE_DIR":"/tmp"}}'
```

Verify with `claude mcp get weather-api`. In JSON config (`.mcp.json`, `~/.claude.json`, or `add-json`), the `type` field accepts `streamable-http` as an alias for `http`, which the MCP specification uses as the name of this transport, so blocks copied from server documentation work unchanged. A JSON entry that has a `url` but no `type` is a configuration error: Claude Code reads an entry with no `type` as a stdio server, skips it, and reports `MCP server "<name>" has a "url" but no "type"; add "type": "http" (or "sse" / "ws") to this entry`.

If you already configured servers in Claude Desktop on macOS or Windows Subsystem for Linux, `claude mcp add-from-claude-desktop` opens an interactive dialog to import selected servers. Imported names must contain only letters, numbers, hyphens and underscores; Claude Code reports names it rejects and still imports the rest, and duplicate names get a numerical suffix.

## Authenticate with an OAuth server

Many cloud MCP servers require sign-in. Claude Code supports OAuth 2.0 for remote connections and marks a server as needing authentication when it responds with `401 Unauthorized` or `403 Forbidden`. The flow is:

1. Add the server, for example `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp`.
2. Run `/mcp` inside Claude Code, select the server, and follow the browser steps. Tokens are stored and refreshed automatically.

You can also run the same flow from your shell with `claude mcp login <name>`, which is what the docs recommend for headless situations: `claude -p` and Agent SDK runs have no `/mcp` panel, so a server that needs authentication must be signed in from an interactive session or from `claude mcp login` first. On a machine with no local browser (an SSH session, or Linux without a display server), the command prints the authorization URL for you to open elsewhere and paste the redirect URL back, and it needs an interactive terminal, so connect with `ssh -t`. `claude mcp logout <name>` clears stored credentials.

One cleanup detail: removing a remote server with `claude mcp remove` also deletes the OAuth tokens and client registration Claude Code stored for it, but it does not revoke the tokens at the authorization server that issued them. If revocation matters for that service, run `claude mcp logout <name>` before `claude mcp remove <name>`.

## Verify, and fix what breaks

Management commands, all from the docs:

```bash
claude mcp list        # all configured servers, each with a health status
claude mcp get notion  # details for one server
claude mcp remove notion
/mcp                   # inside Claude Code: status, auth, reconnect, disable
```

`claude mcp list` shows a status such as `✔ Connected`, `! Needs authentication`, or `✘ Failed to connect`, and for failures it appends the detail: the HTTP status or error code plus any error text the server returned (credential-like text is redacted). A failed status means Claude Code could not connect to that server, not that the list command itself failed.

The recurring failure patterns, taken from the documentation's warnings:

- **Placeholder credentials.** `claude mcp add` never tests the server, so a bad token saves fine and fails later with a 401 in `/mcp`. Check the connection with `/mcp` right after adding.
- **A `url` entry with no `type`.** Add `"type": "http"` to the entry; an untyped entry is treated as stdio and skipped.
- **Hidden whitespace in a config value.** Pasting a token with a trailing newline is the usual cause. Claude Code warns in `claude mcp list` and in `/mcp` with a line like `Leading or trailing whitespace in: headers.Authorization`, names the field without echoing the value, and does not trim it, so fix the file.
- **Same name in more than one scope with different endpoints.** Claude Code warns about the conflict, and because sign-ins are stored per endpoint, authenticating the definition that loads in one project does not authenticate a different definition in another project.
- **A project server that never connects.** `⏸ Pending approval` means approve it by running `claude` interactively in the folder; `✘ Rejected (see disabledMcpjsonServers in settings)` means a `disabledMcpjsonServers` entry blocks it in every permission mode; `⊘ Disabled for this project (re-enable via /mcp)` means the project's `disabledMcpServers` list names it, and you turn it back on from the `/mcp` panel.

Once a server shows a checkmark, its tools are available in plain prompts: the docs' GitHub example suggests asking Claude to "Review PR #456 and suggest improvements" or "Create a new issue for the bug we just found," and the database example starts with "What's our total revenue this month?"

## Sources

1. [Connect Claude Code to tools via MCP (Claude Code documentation)](https://code.claude.com/docs/en/mcp)
2. [Quickstart (Claude Code documentation)](https://code.claude.com/docs/en/quickstart)
3. [Advanced setup (Claude Code documentation)](https://code.claude.com/docs/en/setup)
4. [What is the Model Context Protocol? (MCP documentation)](https://modelcontextprotocol.io/introduction)

## Cite this page

PlainReference. "Claude Code MCP: How to Add a Server with claude mcp add." Published 2026-11-24. https://plainreference.com/articles/add-mcp-server-to-claude-code/
