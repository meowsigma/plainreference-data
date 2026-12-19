# VS Code MCP: How to Add a Server with the Customizations Editor

> Add an MCP server in VS Code with Chat: Open Customizations, choose HTTP or Command (stdio), verify the first tool call. Exact steps and file formats.

Published: 2026-12-01
Fact-checked against sources: 2026-12-01
Tags: mcp, dev-tools
Canonical: https://plainreference.com/articles/add-mcp-server-to-vscode/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

To add an MCP server in VS Code, open the Command Palette (Ctrl+Shift+P on Windows and Linux, Shift+Cmd+P on macOS), run **Chat: Open Customizations**, select **MCP Servers**, and pick **Add Server (+)** in the User group. Choose HTTP and paste the server's URL for a remote server, or choose Command (stdio) and enter the launch command for a local one, then give the server a unique ID. The VS Code docs recommend the Microsoft Learn MCP server (`https://learn.microsoft.com/api/mcp`) as a first server: it searches official Microsoft documentation and needs no authentication or local runtime.

Per the VS Code docs, the Model Context Protocol (MCP) is what connects agents to external tools and data sources; the protocol's own documentation lives at [modelcontextprotocol.io](https://modelcontextprotocol.io/), and a background explainer is in [What is the Model Context Protocol (MCP)?](https://plainreference.com/articles/what-is-model-context-protocol-mcp/). A companion walkthrough for another editor is [How to add an MCP server to Cursor](https://plainreference.com/articles/add-mcp-server-to-cursor/).

## Before you start

VS Code's checklist is short: enable AI features and open a local project folder, then select **Copilot** in the Session Target dropdown. The guided flow below uses a personal (user-level) configuration.

One caution the VS Code docs call out: local MCP servers can run code on your machine, and their tools access services with your permissions. Review the publisher, the command or endpoint, and the requested access before you accept a server.

## Add a remote server by URL

1. Run **Chat: Open Customizations** from the Command Palette and select **MCP Servers**.
2. Select **Add Server (+)** in the User group.
3. Choose **HTTP** (HTTP or Server-Sent Events) and enter the server endpoint the publisher gives you. For the Microsoft Learn MCP server, enter `https://learn.microsoft.com/api/mcp`.
4. Enter a unique server ID, such as `microsoftLearn`.
5. Select **Global**, then **Copilot Global**. Per the docs, this personal configuration is shared across your workspaces and compatible Copilot experiences on the same host, including Copilot CLI.
6. Review any server trust request before accepting it.

For any other HTTP server, substitute the publisher's endpoint and follow its authentication instructions. The docs warn against pasting credentials into chat or putting them in shared configuration.

## Add a local server with a launch command (stdio)

For a server that runs as a local process, pick **Command (stdio)** instead of HTTP and enter the publisher's launch command. Install whatever runtime the server needs where it will run.

The documented example is the Playwright MCP server, which requires Node.js 18 or newer with `npx` available:

```bash
npx -y @playwright/mcp@latest
```

Use `playwright` as the server ID and follow the same remaining steps as the HTTP flow. The docs note that for browser tasks that don't require an MCP server, VS Code ships built-in browser tools worth considering first.

## The guided flow and other add paths

As an alternative to the Customizations editor, run **MCP: Add Server** from the Command Palette to start a guided flow. The same command offers **Add from another application** to import configuration from another MCP client, and, when available, **NPM Package**, **Pip Package**, or **Docker Image**: you give a package or image name, model assistance generates the configuration, and you review the command, publisher, and credential requirements before accepting it.

For discovery, VS Code (as of December 2026) ships a **Customization Marketplace** in preview: run **Chat: Open Customizations** from the Command Palette, select **Browse**, pick **GitHub Feed** as the source, and search by name or with `@type:mcp`. GitHub Feed is marked Experimental and depends on a harness that provides marketplace search, so if discovery or automatic installation is unavailable, add the publisher's URL or command directly instead. You can also browse a plugin marketplace and install a plugin that bundles MCP servers; adding a marketplace makes its plugins available to browse without installing them.

## Where the configuration lives

For manual configuration, the VS Code extension guide tells publishers to provide an entry using the portable `mcpServers` format:

```json
{
  "mcpServers": {
    "myService": {
      "type": "http",
      "url": "https://example.com/mcp",
      "tools": ["*"]
    }
  }
}
```

Replace the example URL with your server's endpoint and document any authentication requirements around the file; the extension guide repeats the rule not to include credentials in shared configuration. The Copilot harness reads native configuration directly on the host where it runs: a workspace-level `.mcp.json` at the workspace root, or a user-level `$COPILOT_HOME/mcp-config.json` (that is `~/.copilot/mcp-config.json` when `COPILOT_HOME` is unset). The user docs list a workspace-root `.mcp.json` as a configuration destination, when it is offered in the guided flow, and instruct you to share the file with the workspace, for example through source control.

VS Code's older "Local harness" used a different `servers`-keyed file format; the extension guide now labels the Local harness as deprecated and slated for removal in February 2027, and tells you not to use the deprecated Local servers format for new native configurations. If you find a `servers` snippet in older tutorials, expect the `mcpServers` portable format instead.

## Verify the first tool call

Naming the server and asking for a low-impact task proves the setup. With the Microsoft Learn server, the documentation's own test prompt asks Copilot to find the official docs for the Kusto Query Language `where` operator and summarize its syntax. Review startup, sign-in, and tool-approval requests as they appear, and approve only actions you understand. Some servers also send input requests for missing information, such as a filter or date range; the docs say not to enter passwords or API keys in those forms.

## Quick answers

**Do I need a key to try MCP in VS Code?** The Microsoft Learn server requires no authentication or local runtime, and the docs suggest it as a first server.

**Where do I see servers I added?** Run **Chat: Open Customizations** and select **MCP Servers**; the editor shows your servers, including the User group where guided additions land.

**Can I copy a server config from another MCP client?** Run **MCP: Add Server** and choose **Add from another application**, or paste the publisher's command or URL; the extension guide shows the portable `mcpServers` format (the shape other MCP clients use).

## Sources

1. [MCP servers in VS Code (user documentation)](https://code.visualstudio.com/docs/copilot/chat/mcp-servers)
2. [MCP (extension author guide, VS Code)](https://code.visualstudio.com/api/extension-guides/ai/mcp)
3. [Model Context Protocol documentation](https://modelcontextprotocol.io/)

## Cite this page

PlainReference. "VS Code MCP: How to Add a Server with the Customizations Editor." Published 2026-12-01. https://plainreference.com/articles/add-mcp-server-to-vscode/
