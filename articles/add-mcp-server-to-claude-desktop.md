# How to Add an MCP Server to Claude Desktop

> Add a local MCP server to Claude Desktop by putting it under mcpServers in claude_desktop_config.json, then quit and restart the app. Paths, snippets and fixes.

Published: 2026-11-23
Fact-checked against sources: 2026-11-23
Tags: mcp, dev-tools
Canonical: https://plainreference.com/articles/add-mcp-server-to-claude-desktop/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

To add a local MCP server to Claude Desktop, open the app's configuration file `claude_desktop_config.json`, add an entry for the server under the top-level `mcpServers` key, save the file, then quit Claude Desktop completely and start it again. Claude Desktop launches the server itself as a subprocess and talks to it over stdin/stdout, so you do not run the server yourself. Servers that run somewhere else on the internet are added a different way, as custom connectors in Settings, not in this file.

This guide follows the official Model Context Protocol quickstart, which uses Claude Desktop as its example client, plus the reference-servers repository maintained by the MCP steering group. If you do not know what MCP is yet, read [What is the Model Context Protocol (MCP)?](https://plainreference.com/articles/what-is-model-context-protocol-mcp/) first.

## What you need installed first

**Claude Desktop.** Download it from [claude.ai/download](https://claude.ai/download); the official quickstart lists macOS, Windows and Linux builds. If it is already installed, the quickstart says to verify you are running the latest version by clicking the Claude menu and selecting "Check for Updates…".

**Node.js, for TypeScript-based servers.** The quickstart makes Node.js a prerequisite for the Filesystem Server and says many other MCP servers require it too; check your install with `node --version`. One catch worth knowing: the current Filesystem Server release pins its Node requirement high. The package.json for `@modelcontextprotocol/server-filesystem` 2.4.0 (published 2026-11-18) declares `"engines": { "node": ">=24" }`, so you need Node 24 or newer to run this release.

**Python, for Python-based servers.** The reference repository starts Python servers with `uvx` (recommended by the repo) or `pip`. For example, `uvx mcp-server-git` starts the Git server and `uvx mcp-server-fetch` starts the Fetch server.

## The steps, with the Filesystem server

The official quickstart uses the Filesystem Server as its worked example. It provides tools for reading file contents and directory structures, creating files and directories, moving and renaming files, and searching by name or content, and the quickstart states that every action requires your explicit approval before execution.

1. Open Claude Desktop settings via the Claude menu and select "Settings…". The quickstart notes this opens the Claude Desktop configuration window, separate from your Claude account settings.
2. In Settings, go to the Developer tab and click "Edit Config" (the path the Claude documentation gives for opening the configuration file). This opens `claude_desktop_config.json`.
3. Add the server under `mcpServers`:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/username/Desktop",
        "/Users/username/Downloads"
      ]
    }
  }
}
```

Replace `username` with your actual username. The quickstart explains each piece: `"filesystem"` is a friendly name that appears in Claude Desktop, `"command": "npx"` uses Node.js's npx tool to run the server, `-y` automatically confirms the installation of the server package, the package name identifies the server, and the remaining arguments are the directories the server is allowed to access.

4. Save the file, then completely quit Claude Desktop and restart it. The application loads the new configuration and starts the MCP server on launch, so a restart is required.
5. Verify it connected. The quickstart says to click the "Add files, connectors, and more" indicator in the bottom-left corner of the conversation input box, hover over "Connectors" and click "Manage connectors", then select "filesystem" to view the server's available tools.

One security note from the quickstart: the server runs with your user account permissions, so it can perform any file operation you can perform manually. Grant access only to directories you are comfortable with Claude reading and modifying.

## Where the config file lives

The official quickstart gives the exact path per operating system:

| OS | Config file |
|---|---|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

Adding a second server means adding a second key inside `mcpServers`, not a second `mcpServers` block. The reference repository shows the shape, mixing an npx server with uvx servers:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/files"]
    },
    "git": {
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "path/to/git/repo"]
    },
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    }
  }
}
```

On Windows the repository says to wrap npx-based entries with `cmd /c` (set `"command": "cmd"` and prepend `"/c", "npx"` to the existing args), and to leave `uvx` entries unchanged.

## More servers you can add the same way

The steering group's reference repository keeps seven reference servers: Everything (a test server with prompts, resources and tools), Fetch, Filesystem, Git, Memory (a knowledge-graph memory system), Sequential Thinking, and Time. Each is a demonstration of MCP features and SDK usage, and the repository describes them as educational examples rather than production-ready solutions. Older reference servers such as GitHub, GitLab, Google Drive, PostgreSQL, Puppeteer, Redis, Sentry, Slack and SQLite are archived in the [servers-archived repository](https://github.com/modelcontextprotocol/servers-archived); for a fuller list of published servers, the repository points to [the MCP Registry](https://registry.modelcontextprotocol.io/).

Claude Desktop's config can also run servers that ship their own UI ("MCP Apps"). The MCP Apps repository publishes example servers that you run locally with `npx` and connect to Claude Desktop through its configuration file, and the Claude documentation's getting-started page lists them with ready-to-use config entries. The page recommends pinning a version (for example `@modelcontextprotocol/server-map@2.0.1`) if you keep an entry beyond trying it out, because a plain `npx` entry fetches the latest published version each time.

## Local servers vs remote servers

`claude_desktop_config.json` is for servers that run as a process on your machine. The reference repository explains why: every server in it serves the stdio transport by default, meaning the client launches the server as a subprocess and talks to it over the process's stdin and stdout, and the server opens no port. If you start a stdio server by hand in a terminal it "appears to hang": that is it waiting for a client to send messages on stdin, and the repo's advice is that you do not normally start one yourself.

Servers hosted on the internet go in as custom connectors instead. The official remote-servers guide has you open Settings, click "Connectors" in the sidebar, click "Add", select "Add custom connector", and paste the server's full URL, protocol and path included; the guide's example is `https://example-server.modelcontextprotocol.io/mcp`. Most remote servers require authentication (the guide lists OAuth, API keys or username/password as common), and the guide advises verifying a server's authenticity and reviewing requested permissions before connecting.

## Common errors

The quickstart's troubleshooting section, boiled down to a checklist:

- **Nothing shows up after saving.** Completely quit and restart Claude Desktop, then re-check the JSON syntax of `claude_desktop_config.json`.
- **Server never connects.** Make sure the paths in the config are valid and absolute, not relative.
- **`ENOENT` on Windows, with `${APPDATA}` appearing in a path in the logs.** The quickstart's fix is to add the expanded value of `%APPDATA%` to an `env` key inside the server entry, e.g. `"env": { "APPDATA": "C:\\Users\\username\\AppData\\Roaming" }`, and relaunch. It adds that `npx` can keep failing if npm is not installed globally.
- **Tool calls fail silently.** Check Claude's logs, verify the server builds and runs without errors, and restart Claude Desktop.
- **Where the logs are.** macOS: `~/Library/Logs/Claude`; Windows: `%APPDATA%\Claude\logs`; Linux: `~/.config/Claude/logs`. `mcp.log` carries general MCP connection logging and connection failures; `mcp-server-SERVERNAME.log` carries the named server's stderr output.
- **Run it by hand to see the real error.** The quickstart suggests starting the server manually in a terminal, e.g. `npx -y @modelcontextprotocol/server-filesystem /Users/username/Desktop /Users/username/Downloads`, to see errors directly. Remember it will then sit waiting on stdin (that is expected), and check your Node version against the pin above: the current Filesystem release declares `engines` node >=24, so a Node older than 24 is worth ruling out first.

For deeper debugging the quickstart points to the MCP [debugging guide](https://modelcontextprotocol.io/docs/2026-07-28/tools/debugging); to try a server without configuring a client at all, the repository points to the [MCP Inspector](https://github.com/modelcontextprotocol/inspector), which launches a stdio server for you from its command. Facts and paths here are as of November 2026; the protocol version the official docs label latest is 2026-07-28.

## Sources

1. [Connect to local MCP servers (official MCP quickstart)](https://modelcontextprotocol.io/quickstart/user)
2. [Model Context Protocol reference servers repository](https://github.com/modelcontextprotocol/servers)
3. [Connect to remote MCP servers (official MCP guide)](https://modelcontextprotocol.io/docs/2026-07-28/develop/connect-remote-servers)
4. [Get started with MCP Apps (Claude documentation)](https://claude.com/docs/connectors/building/mcp-apps/getting-started)
5. [@modelcontextprotocol/server-filesystem on npm](https://www.npmjs.com/package/@modelcontextprotocol/server-filesystem)

## Cite this page

PlainReference. "How to Add an MCP Server to Claude Desktop." Published 2026-11-23. https://plainreference.com/articles/add-mcp-server-to-claude-desktop/
