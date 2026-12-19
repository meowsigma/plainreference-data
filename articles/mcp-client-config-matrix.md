# MCP Client Configuration Matrix: Paths, Scopes and Transports (Dec 2026)

> Side-by-side MCP config file paths, JSON/TOML root keys, scopes, transports, and CLI add commands for 8 coding and desktop clients as of December 2026.

Published: 2026-12-19
Fact-checked against sources: 2026-12-19
Tags: mcp, dev-tools, agent-tools
Canonical: https://plainreference.com/articles/mcp-client-config-matrix/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

[Model Context Protocol (MCP)](https://plainreference.com/articles/what-is-model-context-protocol-mcp/) clients differ in which file paths, root keys, and transport syntax they use even though the underlying wire messages share [JSON-RPC 2.0](https://plainreference.com/articles/what-is-json-rpc-2-0-protocol/) and the same [MCP tools, resources, and prompts](https://plainreference.com/articles/mcp-tools-vs-resources-vs-prompts/). As of December 2026, seven of the eight client entries documented below support JSON (`mcpServers` in six, `context_servers` in Zed), while OpenAI Codex CLI and Grok Build Terminal UI use TOML `[mcp_servers.<name>]` tables (Cursor / Grok Build spans both formats across its Agents Window and Terminal UI).

The 8-client dataset is downloadable as [CSV](https://plainreference.com/data/mcp-client-config-matrix-2026-12.csv) and [JSON](https://plainreference.com/data/mcp-client-config-matrix-2026-12.json). The entries below were checked against the vendor documentation URLs in the Sources section on December 19, 2026.

## Configuration file paths and root keys

| Client | Format & root key | User / global config path | Project config path | Step-by-step guide |
|---|---|---|---|---|
| Claude Desktop | JSON (`mcpServers`) | macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`; Windows: `%APPDATA%\Claude\claude_desktop_config.json`; Linux: `~/.config/Claude/claude_desktop_config.json` | Not documented | [Claude Desktop guide](https://plainreference.com/articles/add-mcp-server-to-claude-desktop/) |
| Claude Code | JSON (`mcpServers`) | User & local scopes: `~/.claude.json`; Managed exclusive: `/Library/Application Support/ClaudeCode/managed-mcp.json` (macOS), `/etc/claude-code/managed-mcp.json` (Linux/WSL), `C:\Program Files\ClaudeCode\managed-mcp.json` (Windows) | `.mcp.json` | [Claude Code guide](https://plainreference.com/articles/add-mcp-server-to-claude-code/) |
| OpenAI Codex CLI | TOML (`[mcp_servers.<name>]`) | User: `~/.codex/config.toml` (shared with ChatGPT desktop app and IDE extension); Profile: `~/.codex/<profile>.config.toml`; System (Unix): `/etc/codex/config.toml` | `.codex/config.toml` (trusted projects only) | [Codex CLI guide](https://plainreference.com/articles/add-mcp-server-to-codex-cli/) |
| Cursor / Grok Build | JSON (`mcpServers`) in Agents Window; TOML (`[mcp_servers.<name>]`) in Terminal UI | Agents Window: `~/.cursor/mcp.json`; Terminal UI: `~/.grok/config.toml` (also reads `~/.claude.json`) | Agents Window: `.cursor/mcp.json`; Terminal UI: `.grok/config.toml` (also reads `.cursor/mcp.json` and `.mcp.json`) | [Cursor guide](https://plainreference.com/articles/add-mcp-server-to-cursor/) |
| VS Code (Copilot) | JSON (`mcpServers` in native Copilot; `servers` in deprecated Local harness) | Native Copilot: `$COPILOT_HOME/mcp-config.json` or `~/.copilot/mcp-config.json`; Deprecated Local harness: user-profile `mcp.json` | Native Copilot: `.mcp.json`; Deprecated Local harness: `.vscode/mcp.json` | [VS Code guide](https://plainreference.com/articles/add-mcp-server-to-vscode/) |
| Windsurf / Devin Local & CLI | JSON (`mcpServers`) | Devin Local/CLI: `~/.config/devin/mcp_config.json` or `$XDG_CONFIG_HOME/devin/mcp_config.json` (macOS/Linux), `%APPDATA%\devin\mcp_config.json` (Windows); Legacy Windsurf editor (stable): `~/.codeium/windsurf/mcp_config.json` | `.devin/mcp_config.json` (shared) and `.devin/mcp_config.local.json` (local override) | Vendor docs |
| Zed | JSON (`context_servers`) | `~/.config/zed/settings.json` | `.zed/settings.json` | Vendor docs |
| Cline | JSON (`mcpServers`) | CLI: `~/.cline/data/settings/cline_mcp_settings.json` (override with `CLINE_MCP_SETTINGS_PATH`); IDE: Configure MCP Servers panel | Not documented | Vendor docs |

As of December 2026, these vendor documentation locations and config migrations are live:

- **VS Code** documents `$COPILOT_HOME/mcp-config.json` (or `~/.copilot/mcp-config.json`) and workspace `.mcp.json` using the `mcpServers` root key as the native Copilot format, and marks `.vscode/mcp.json` and user-profile `mcp.json` (root key `servers`) as the deprecated Local harness format.
- **Cursor** MCP documentation (`cursor.com/docs/mcp`) redirects to Grok Build (`docs.grok.com/build/agents-window/mcp`). The Agents Window continues to read `.cursor/mcp.json` and `~/.cursor/mcp.json`, while the Terminal UI uses `.grok/config.toml` and `~/.grok/config.toml` and also reads `.cursor/mcp.json` and `.mcp.json` for compatibility.
- **Windsurf** Cascade MCP documentation (`docs.windsurf.com/windsurf/cascade/mcp`) redirects to Devin Local customizations (`docs.devin.ai/desktop/devin-local/customizations`). Devin Local and Devin CLI read `~/.config/devin/mcp_config.json` (or `$XDG_CONFIG_HOME/devin/mcp_config.json` on macOS/Linux, `%APPDATA%\devin\mcp_config.json` on Windows), while the legacy Windsurf editor uses a separate build-specific file (`~/.codeium/windsurf/mcp_config.json` for stable).

## Transports, OAuth, and CLI commands

For the protocol-level difference between local process pipes and remote HTTP endpoints, see [MCP stdio vs Streamable HTTP](https://plainreference.com/articles/mcp-stdio-vs-streamable-http/). Across clients, transport names and CLI flags differ in specific ways:

| Client | Documented transports | Remote `type` field & quirks | CLI add command | OAuth support |
|---|---|---|---|---|
| Claude Desktop | `stdio` (local file); remote HTTPS Custom Connectors via Settings > Connectors | Configured through Settings > Connectors rather than `claude_desktop_config.json` | None documented (Settings UI / Edit Config) | Documented for Custom Connectors (OAuth, API keys, or username/password) |
| Claude Code | `http` (alias `streamable-http`), `sse` (deprecated), `stdio`, `ws` (JSON/`add-json` only) | Setting `url` without `type` in JSON is read as `stdio` and skipped as a configuration error | `claude mcp add --transport http <name> <url>`; `claude mcp add <name> -- <cmd> [args...]` | HTTP servers via `claude mcp login <name>` or `/mcp` |
| OpenAI Codex CLI | `STDIO`, `Streamable HTTP` | Uses `url` in `[mcp_servers.<name>]` | `codex mcp add <server-name> [--env KEY=VAL] -- <command>` | Streamable HTTP via `codex mcp login <server-name>` (CIMD and DCR) |
| Cursor / Grok Build | Agents Window: `stdio`, `SSE`, `Streamable HTTP`; Terminal UI: `stdio`, `http` | Agents Window accepts `url` in JSON; Terminal UI uses `--transport http` | Terminal UI: `grok mcp add <name> -- <cmd>`; `grok mcp add --transport http <name> <url>` | SSE and Streamable HTTP (PKCE, RFC 9728, RFC 8707, DCR, static OAuth) |
| VS Code (Copilot) | `stdio`, `http` (Streamable HTTP), `sse` (legacy) | Native Copilot uses `"type": "http"` for Streamable HTTP; deprecated Local harness tries Streamable HTTP then falls back to SSE | Native Copilot uses UI guided flow; `code --add-mcp '<json>'` writes the deprecated Local harness format | Supported (flat `oauthClientId` in native Copilot format) |
| Windsurf / Devin Local & CLI | `stdio`, `Streamable HTTP` (`http`), `SSE` (`sse`) | Devin CLI tries Streamable HTTP first and falls back to SSE on non-auth 4xx responses (404/405), not on 401/403 with `WWW-Authenticate` | `devin mcp add <name> -- <cmd>`; `devin mcp add <name> <URL>` | Streamable HTTP and SSE via `devin mcp login <name>` |
| Zed | Local (`command`, `args`, `env`) and Remote (`url`, optional `headers`) | Configured under `"context_servers"` rather than `"mcpServers"` | None documented (Settings > AI > MCP Servers > Add Server) | Prompts to authenticate using the standard MCP OAuth flow when a remote server has no configured `Authorization` header |
| Cline | `STDIO`, `Streamable HTTP` (`streamableHttp`), legacy `SSE` (`sse`) | Requires camelCase `"type": "streamableHttp"`; omitting `type` defaults to legacy `"sse"` | `cline mcp add <name> --yes -- <cmd>`; `cline mcp add <name> <url> --transport http --yes` | Supported in CLI interactive wizard (`cline mcp`) |

## Cross-client compatibility pitfalls

1. **Omitting `type` on a remote `url` entry does not behave the same way across clients.** In Claude Code, a JSON entry with `url` and no `type` is read as `stdio` and skipped as a configuration error. In Cline, omitting `type` defaults to legacy `"sse"`, so Cline docs instruct setting `"type": "streamableHttp"` explicitly. In Devin CLI, omitting transport tries Streamable HTTP first and falls back to SSE on non-auth 4xx errors.
2. **Root keys are not identical.** Putting a server under `"mcpServers"` does nothing in Zed (which reads `"context_servers"`) or in VS Code's deprecated Local harness files (which read `"servers"`). Codex CLI and Grok Build Terminal UI read TOML `[mcp_servers.<name>]` sections instead of JSON.
3. **Shared `.mcp.json` files still have client-specific differences.** Claude Code and VS Code's native Copilot format both use `.mcp.json` with root key `mcpServers`, and Grok Build Terminal UI reads `.mcp.json` for compatibility. However, environment variable interpolation syntax differs (for example, VS Code native Copilot uses `${NAME}` or `${NAME:-default}`, while deprecated `.vscode/mcp.json` uses `${env:NAME}`), and Claude Code requires explicit `type` on HTTP entries.
4. **System and managed files follow different precedence rules by client.** Claude Code supports exclusive `managed-mcp.json` files (`/Library/Application Support/ClaudeCode/managed-mcp.json` on macOS, `/etc/claude-code/managed-mcp.json` on Linux and WSL, `C:\Program Files\ClaudeCode\managed-mcp.json` on Windows) that take precedence over user and project configs. By contrast, in OpenAI Codex CLI, `/etc/codex/config.toml` sits below user `~/.codex/config.toml` and project `.codex/config.toml` as a lower-precedence system default, while `requirements.toml` is the separate mechanism for admin-enforced constraints.

## Where MCP configuration fits beside other agent files

MCP config files declare which external tools and data sources an agent can call. They sit alongside—not in place of—repository instructions such as [AGENTS.md](https://plainreference.com/articles/what-is-agents-md/) (which tell a coding agent how to build and test a repo), single-SDK routing patterns such as [OpenAI Agents SDK multi-agent handoffs](https://plainreference.com/articles/openai-agents-sdk-multi-agent-handoffs/), and inter-agent protocols covered in [MCP vs A2A](https://plainreference.com/articles/mcp-vs-a2a/). For how web servers advertise machine-readable documentation to crawlers and agents, see the [AI crawler user-agents and robots.txt matrix](https://plainreference.com/articles/ai-crawler-user-agents-robots-matrix/).

## Machine-readable data

- [mcp-client-config-matrix-2026-12.csv](https://plainreference.com/data/mcp-client-config-matrix-2026-12.csv) (text/csv, 8 rows, 4732 bytes, sha256:fac1b9d7d1fac2784f9f2bed621894c95b63e6d8271cc7055dbffa0add56b7aa)
- [mcp-client-config-matrix-2026-12.json](https://plainreference.com/data/mcp-client-config-matrix-2026-12.json) (application/json, 7202 bytes, sha256:448d83201e3f1d9169497ae4efb82e28692658006a0b4ad80c74751544034c22)

## Sources

1. [Model Context Protocol docs: Connect to local MCP servers (2026-07-28)](https://modelcontextprotocol.io/docs/2026-07-28/develop/connect-local-servers.md)
2. [Model Context Protocol docs: Connect to remote MCP servers (2026-07-28)](https://modelcontextprotocol.io/docs/2026-07-28/develop/connect-remote-servers.md)
3. [Claude Code docs: Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp.md)
4. [Claude Code docs: Managed MCP configuration](https://code.claude.com/docs/en/managed-mcp.md)
5. [OpenAI Codex docs: Model Context Protocol (CLI)](https://learn.chatgpt.com/docs/extend/mcp.md?surface=cli)
6. [OpenAI Codex docs: Basic configuration](https://learn.chatgpt.com/docs/config-file/config-basic.md)
7. [Grok Build (Cursor) docs: Agents Window MCP](https://docs.grok.com/build/agents-window/mcp.md)
8. [Grok Build docs: Terminal UI MCP servers](https://docs.grok.com/build/features/mcp-servers.md)
9. [VS Code docs: MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration.md)
10. [VS Code docs: Use MCP servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers.md)
11. [Devin CLI (Windsurf) docs: MCP configuration](https://docs.devin.ai/cli/extensibility/mcp/configuration.md)
12. [Devin Local docs: Customizations](https://docs.devin.ai/desktop/devin-local/customizations.md)
13. [Devin / Windsurf Cascade docs: MCP configuration](https://docs.devin.ai/windsurf/plugins/cascade/mcp.md)
14. [Devin CLI docs: Import configs from other tools](https://docs.devin.ai/cli/reference/configuration/read-config-from.md)
15. [Zed docs: Model Context Protocol](https://zed.dev/docs/ai/mcp.md)
16. [Zed docs: All settings reference](https://zed.dev/docs/reference/all-settings.md)
17. [Cline docs: MCP overview](https://docs.cline.bot/mcp/mcp-overview.md)

## Cite this page

PlainReference. "MCP Client Configuration Matrix: Paths, Scopes and Transports (Dec 2026)." Published 2026-12-19. https://plainreference.com/articles/mcp-client-config-matrix/
