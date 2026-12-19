# MCP stdio vs Streamable HTTP: Local and Remote Servers Explained

> MCP servers talk JSON-RPC over two standard transports: stdio for local subprocess servers, Streamable HTTP for networked and multi-client servers.

Published: 2026-12-02
Fact-checked against sources: 2026-12-02
Tags: mcp, ai-agents
Canonical: https://plainreference.com/articles/mcp-stdio-vs-streamable-http/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

MCP defines two standard transports for moving JSON-RPC messages between a client and a server: **stdio**, where the client launches the server as a local subprocess and exchanges newline-delimited messages over its standard input and output, and **Streamable HTTP**, where the server runs as an independent process behind a single HTTP endpoint that clients reach with POST and GET requests. Use stdio when the server can run as a subprocess of the client; use Streamable HTTP when the server is an independent process reachable over HTTP, including cases where it handles multiple client connections or streams server-to-client messages.

## What a transport does in MCP

MCP encodes all messages as JSON-RPC, and every JSON-RPC message must be UTF-8 encoded. The transport layer decides how those messages travel. The 2025-06-18 specification names exactly two standard mechanisms, stdio and Streamable HTTP, and says clients should support stdio whenever possible. Beyond the two standard ones, clients and servers may agree on custom transports: the protocol itself is transport-agnostic and can run over any channel that supports bidirectional message exchange, as long as the JSON-RPC format and lifecycle rules are preserved.

## How the stdio transport works

In stdio, the client launches the MCP server as a subprocess and the two processes talk through pipes:

- The server reads JSON-RPC requests, notifications and responses from its standard input (`stdin`) and writes its side of the conversation to standard output (`stdout`).
- Each message is a single line: messages are delimited by newlines and must not contain embedded newlines.
- Anything written to `stdout` must be a valid MCP message, and the client likewise must never write non-MCP data to the server's `stdin`; the spec forbids other content on these streams outright.
- Logs go to standard error (`stderr`): the server may write UTF-8 strings there, and the client may capture, forward, or ignore them.

The server exists as a child process of the client, and closing stdin and terminating the subprocess ends the connection. On transport support the spec is direct: clients should support stdio whenever possible.

## How the Streamable HTTP transport works

Streamable HTTP decouples the server from the client process. The server operates as an independent process that can handle multiple client connections, and it must expose a single HTTP endpoint path, called the MCP endpoint, that supports both POST and GET (for example `https://example.com/mcp`).

The message rules are precise:

- Every JSON-RPC message the client sends is a new HTTP POST to the MCP endpoint, with an `Accept` header listing both `application/json` and `text/event-stream`.
- If the client sends a response or notification, the server answers `202 Accepted` with no body when it accepts the input.
- If the client sends a request, the server must answer either with a single JSON object (`application/json`) or by opening a Server-Sent Events stream (`text/event-stream`). Clients must handle both.
- On an SSE stream, the server may send its own JSON-RPC requests and notifications before the final response, and should close the stream after delivering the response to that request.
- The client can also open a GET against the same endpoint to receive server-initiated messages without sending data first; the server either opens an SSE stream or answers `405 Method Not Allowed`.

Two mechanisms make this production-grade. Sessions are tracked with an `Mcp-Session-Id` header: the server may assign one on the initialization response, clients must echo it on every subsequent request, a missing required session id gets `400 Bad Request`, and an expired one gets `404`, which tells the client to re-initialize. And streams are resumable: if the server tags SSE events with `id` values, a client that drops a connection can reconnect with GET and a `Last-Event-ID` header, and the server may replay only the messages that would have gone to that stream. A disconnect alone is not treated as a cancellation; an explicit MCP `CancelledNotification` is how a client cancels.

Clients must also send an `MCP-Protocol-Version` header (for example `MCP-Protocol-Version: 2025-06-18`) on HTTP requests; a server receiving an unsupported value must answer `400 Bad Request`.

## The older HTTP+SSE transport it replaced

Before Streamable HTTP, protocol version 2024-11-05 defined a different remote transport called "HTTP with Server-Sent Events." It required two separate endpoints: an SSE endpoint for server-to-client messages and a separate HTTP POST endpoint for client-to-server messages, with the server sending an `endpoint` event containing the POST URI when the client connected. The 2025-06-18 spec states plainly that Streamable HTTP replaces that transport, and gives both sides a compatibility path: servers can keep hosting the old SSE and POST endpoints alongside the new MCP endpoint, and clients can probe a server URL by POSTing an `InitializeRequest` first, falling back to a GET that expects an `endpoint` event if the POST fails with a 4xx status.

## Local or remote: which transport to pick

| | stdio | Streamable HTTP |
|---|---|---|
| Where the server runs | Same machine, as the client's subprocess | Any reachable host, independent process |
| Transport plumbing | stdin/stdout pipes, newline-delimited JSON-RPC | One MCP endpoint, POST for every message |
| Client count | Spec describes one client launching the server as its subprocess | Explicitly handles multiple client connections |
| Server-initiated messages | Written to stdout as JSON-RPC requests, notifications or responses | SSE streams on POST responses or GET |
| Sessions and resume | Spec defines these mechanisms only for Streamable HTTP | `Mcp-Session-Id`, `Last-Event-ID` replay |
| Who starts the server | The client, as its own subprocess | An independent process; clients connect to its endpoint |

The spec's own guidance on support is a direct quote: "Clients SHOULD support stdio whenever possible." Streamable HTTP covers the servers that run independently of any client process.

## Security notes from the spec

Because HTTP servers accept network traffic, the spec attaches three warnings to remote transports: servers must validate the `Origin` header on all incoming connections to prevent DNS rebinding attacks, servers running locally should bind only to `127.0.0.1` rather than `0.0.0.0`, and servers should implement proper authentication. Without these, a remote website could use DNS rebinding to reach a local MCP server.

## Custom transports

Implementers may add their own transports for special environments. The rules are short: preserve the JSON-RPC message format and the lifecycle the spec defines, and document the connection and message-exchange pattern so others can interoperate. 

If you are new to the protocol itself, start with [What is the Model Context Protocol (MCP)?](https://plainreference.com/articles/what-is-model-context-protocol-mcp/), and see [How to add an MCP server to Claude Desktop](https://plainreference.com/articles/add-mcp-server-to-claude-desktop/) for a worked stdio setup.

## Sources

1. [MCP Specification 2025-06-18: Transports](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)
2. [MCP Specification 2024-11-05: Transports](https://modelcontextprotocol.io/specification/2024-11-05/basic/transports)

## Cite this page

PlainReference. "MCP stdio vs Streamable HTTP: Local and Remote Servers Explained." Published 2026-12-02. https://plainreference.com/articles/mcp-stdio-vs-streamable-http/
