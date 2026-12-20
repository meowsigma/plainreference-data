# MCP Protocol Revisions: Stateless 2026-07-28 vs Handshake 2025-11-25

> MCP 2026-07-28 removes the initialize handshake and protocol sessions by putting version and capabilities in every request; 2025-11-25 negotiates them in initialize.

Published: 2026-12-20
Fact-checked against sources: 2026-12-20
Tags: mcp, dev-tools
Canonical: https://plainreference.com/articles/mcp-stateless-vs-handshake-revisions/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

The Model Context Protocol changed its connection model between revision 2025-11-25 and revision 2026-07-28. **Revision 2025-11-25 begins the lifecycle with an `initialize` request that negotiates a protocol version and capabilities; Streamable HTTP servers may then keep a session. Revision 2026-07-28 is stateless: each request carries its protocol version and client capabilities in its own `_meta` block, with client info recommended, and the server accepts or rejects each request independently.** The official specification calls 2026-07-28 and later "modern" versions and 2025-11-25 and earlier "legacy" versions that establish a session with an `initialize` handshake.

This comparison lays out what differs on the wire, in Streamable HTTP and on stdio, and what an implementation that supports both eras must do.

## The two models side by side

| Aspect | 2025-11-25 | 2026-07-28 |
|---|---|---|
| Connection model | Stateful session | Stateless requests |
| First exchange | `initialize` request, `initialized` notification | No handshake; any request can start |
| Protocol version | Sent once in `initialize`; HTTP header on later requests | Sent on every request in `_meta.io.modelcontextprotocol/protocolVersion` |
| Capabilities | Negotiated once per session in `initialize` | Declared in every request in `_meta.io.modelcontextprotocol/clientCapabilities` |
| Version mismatch | Server answers `initialize` with another supported version | Server returns `UnsupportedProtocolVersionError` (`-32022`) listing supported versions |
| HTTP sessions | `Mcp-Session-Id` header, HTTP DELETE termination | No protocol-level sessions; requests are individual POSTs |
| HTTP streams | Standalone GET SSE stream; resumable with `Last-Event-ID` | No GET stream; request-scoped SSE only; no resumption |
| Server-to-client input | Server could send JSON-RPC requests on SSE streams | Embedded as `InputRequiredResult` in a response (multi round-trip requests) |
| Result shape | `result` response with data; no `resultType` requirement | `result` must include `resultType` (`complete` or `input_required`); absent treated as `complete` |
| Discovery | Capabilities come from `initialize` | Servers must implement `server/discover` |

Cross-revision interoperability requires a dual-era implementation on at least one side; same-era pairs work on their own. The 2026-07-28 versioning page summarizes the modern, legacy and dual-era client-and-server combinations in a compatibility matrix.

## 2025-11-25: initialize handshake and session state

The 2025-11-25 lifecycle defines three phases: initialization, operation and shutdown. Initialization "MUST be the first interaction between client and server." The client sends an `initialize` request carrying a supported protocol version, its capabilities and client implementation information; the server responds with its capabilities, server info and the negotiated protocol version. If the server does not support the requested version, it answers with another version it supports, and the client should disconnect if it cannot use that version. After a successful initialization response, the client MUST send `notifications/initialized` before normal operation.

Capabilities are negotiated for the session. The 2025-11-25 model exposes server prompts, resources and tools, client sampling, roots and elicitation, and utilities such as logging and completion. On HTTP, the client MUST include the `MCP-Protocol-Version` header on all subsequent requests after initialization.

Streamable HTTP in 2025-11-25 is session-oriented. A server MAY assign a session ID at initialization through the `Mcp-Session-Id` response header, MAY terminate the session at any time, and clients SHOULD send HTTP DELETE with that session ID when they no longer need it. Servers can also open a standalone SSE stream in response to HTTP GET and can send JSON-RPC requests (sampling, elicitation, roots) over server streams. Streams were resumable through `Last-Event-ID`.

## 2026-07-28: stateless requests with per-request metadata

The 2026-07-28 base protocol says the protocol is stateless: "all the information needed to process a request is contained in the request itself," and servers MUST NOT rely on prior requests over the same connection to establish context such as capabilities, protocol version or client identity. Servers SHOULD be prepared to handle requests associated with multiple tasks, threads or conversations, and state that needs to span multiple requests MUST be referenced by an explicit identifier the client passes on each request.

Client requests must carry these `_meta` fields on every request:

- `io.modelcontextprotocol/protocolVersion`: required, for example `"2026-07-28"`.
- `io.modelcontextprotocol/clientCapabilities`: required.
- `io.modelcontextprotocol/clientInfo`: optional; clients should include it unless configured not to.
- `io.modelcontextprotocol/logLevel`: optional.

A request missing a required field is malformed: the server MUST reject it with JSON-RPC error `-32602` (Invalid params) and, on HTTP, status `400 Bad Request`. A server MUST NOT rely on capabilities the client has not declared. If a request needs a capability the client did not include, the server MUST return `MissingRequiredClientCapabilityError` (`-32021`) with the missing capabilities in `data.requiredCapabilities` and HTTP status `400 Bad Request`. Servers SHOULD include `io.modelcontextprotocol/serverInfo` in each result's `_meta`; the spec notes that client and server info are self-reported and not verified by the protocol.

There is no version-negotiation handshake. Every request declares its protocol version. If the server does not implement that version, it MUST return `UnsupportedProtocolVersionError` (`-32022`) listing the versions it supports, and the client should retry with a mutually supported version. Clients MAY call `server/discover` first, but they are not required to: a client can invoke any RPC inline and handle the error. Servers MUST implement `server/discover`, which returns supported versions, capabilities, server identity, instructions and caching fields such as `ttlMs` and `cacheScope`.

Result responses in 2026-07-28 MUST include a `resultType` field: `"complete"` for a finished request or `"input_required"` when the server needs more input from the client. Clients must treat an absent `resultType` as `"complete"` for backward compatibility with servers implementing earlier revisions. The revision deprecates client sampling and root directory lists, as well as logging.

## Streamable HTTP changes

Revision 2026-07-28 removed two mechanisms that defined earlier Streamable HTTP behavior: the standalone GET stream endpoint and protocol-level sessions. In 2026-07-28 the server exposes a single HTTP endpoint that accepts POST, and every JSON-RPC request or notification is its own POST.

Each POST must include the `Accept` header listing both `application/json` and `text/event-stream`. The server answers a request with either a single JSON object or an SSE stream scoped to that request. Server-to-client interactions such as sampling, elicitation and roots are embedded in an `InputRequiredResult`; the server MUST NOT send independent JSON-RPC requests on the stream. For long-lived change notifications, clients send a `subscriptions/listen` request, whose response stream stays open. Resumable SSE streams via `Last-Event-ID` are not supported, and HTTP GET or DELETE to the endpoint is answered with `405 Method Not Allowed` by a server that supports only this revision.

Every POST must include an `MCP-Protocol-Version` header whose value matches the request body's `io.modelcontextprotocol/protocolVersion`. The spec also requires `Mcp-Method` from the request's method on all requests and `Mcp-Name` from `params.name` or `params.uri` for `tools/call`, `resources/read` and `prompts/get`. Servers MUST reject header-body mismatches, missing required headers and invalid header characters with HTTP `400 Bad Request` and `HeaderMismatch` (`-32020`). An unsupported version returns `400 Bad Request` and `UnsupportedProtocolVersionError`; an unknown RPC method returns `404 Not Found` and JSON-RPC `-32601`.

On stdio, request metadata travels in the message body. Cancellation is transport-specific: on stdio the client sends `notifications/cancelled`, while on Streamable HTTP closing the request's response stream is the cancellation signal.

## How a dual-era client or server behaves

A dual-era server selects behavior from how the client opens: a request carrying modern per-request `_meta` is served statelessly according to the 2026-07-28 revision, while an `initialize` request selects legacy semantics scoped to the stdio process or HTTP session. A dual-era server MAY serve both eras concurrently on the same endpoint or process.

A dual-era client detects the server's era by transport-specific probing:

- **stdio:** the client SHOULD send `server/discover` before any other request. A `DiscoverResult`, or a recognized modern error such as `UnsupportedProtocolVersionError`, means the server is modern; any other error or a timeout means legacy, and the client falls back to `initialize`.
- **Streamable HTTP:** the client attempts a modern request first. On `400 Bad Request`, it inspects the response body. A recognized modern JSON-RPC error means the server is modern, so the client retries with an advertised supported version or corrects the request. An empty or unrecognized body means legacy, and the client falls back to `initialize`.

The compatibility matrix is blunt about mismatches. A modern client facing a legacy-only server fails, and the spec recommends that stdio clients send `server/discover` first so the failure is deterministic. A legacy client facing a modern-only server fails as well: the server rejects `initialize`, or on HTTP rejects the missing headers with `400 Bad Request`. A modern server SHOULD name the versions it supports in any error it returns to an `initialize` request, since legacy clients have no fall-forward mechanism.

Related reads: [MCP stdio vs Streamable HTTP](https://plainreference.com/articles/mcp-stdio-vs-streamable-http/) explains the transport choice, and the [MCP client configuration matrix](https://plainreference.com/articles/mcp-client-config-matrix/) maps where each client stores its server settings. For the protocol basics, see [What is the Model Context Protocol](https://plainreference.com/articles/what-is-model-context-protocol-mcp/).

## Practical migration notes

- **Clients:** add the required `_meta` fields and HTTP headers on every request; drop reliance on an `initialize` response for version and capabilities; treat `-32022` as a supported-version retry signal.
- **Servers:** implement `server/discover`; validate `MCP-Protocol-Version`, `Mcp-Method` and `Mcp-Name` against the body; return `HeaderMismatch` (`-32020`), `MissingRequiredClientCapabilityError` (`-32021`) and `UnsupportedProtocolVersionError` (`-32022`) with the specified shapes.
- **HTTP deployments:** remove GET-stream and session-based assumptions; respond to GET and DELETE with `405` if you support only 2026-07-28; move server-initiated input into `InputRequiredResult`.
- **Dual-era bridges:** cache whether a server process or HTTP origin is modern or legacy, and keep handling `initialize` for legacy peers.

## Sources

1. [MCP specification 2026-07-28 base protocol and statelessness](https://modelcontextprotocol.io/specification/2026-07-28/basic/index.md)
2. [MCP specification 2026-07-28 versioning and compatibility](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning.md)
3. [MCP specification 2026-07-28 Streamable HTTP transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http.md)
4. [MCP specification 2026-07-28 server discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover.md)
5. [MCP specification 2025-11-25 lifecycle](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle.md)
6. [MCP specification 2025-11-25 transports](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports.md)

## Cite this page

PlainReference. "MCP Protocol Revisions: Stateless 2026-07-28 vs Handshake 2025-11-25." Published 2026-12-20. https://plainreference.com/articles/mcp-stateless-vs-handshake-revisions/
