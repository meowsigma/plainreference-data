# MCP Server Discovery: Server Cards, AI Catalog and Registries

> How MCP clients find remote servers: server/discover requests, SEP-2127 Server Cards, the AI Catalog at /.well-known/ai-catalog.json, and registry APIs.

Published: 2026-12-25
Fact-checked against sources: 2026-12-25
Tags: mcp, web-indexing, dev-tools
Canonical: https://plainreference.com/articles/mcp-server-discovery-server-cards-ai-catalog-registries/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

An MCP client that knows nothing about a remote server can learn about it through a live `server/discover` request, a static Server Card published by the server, an AI Catalog at `/.well-known/ai-catalog.json`, or registry APIs such as the official MCP Registry. Server Cards and catalogs answer questions before a connection exists, while `server/discover` answers them at runtime. This guide summarizes each surface and what it does and does not guarantee, as of December 2026.

## The four discovery surfaces at a glance

| Surface | Where it lives | What it tells a client | When it is available |
| - | - | - | - |
| `server/discover` RPC | The MCP JSON-RPC endpoint, method `server/discover` | Supported protocol versions, capabilities, server identity, instructions | After the client knows the endpoint and can connect |
| Server Card (SEP-2127) | Recommended `GET <streamable-http-url>/server-card`; any unreserved URI is allowed | Static identity, remote transport endpoints, supported protocol versions | Before connecting; publicly cacheable metadata |
| AI Catalog | `/.well-known/ai-catalog.json` | Domain-level list of heterogeneous AI artifacts, including Server Cards | Before connecting; served at a well-known URI |
| Registry API | `https://registry.modelcontextprotocol.io` (`GET /v0.1/servers`) | Ecosystem-wide metadata for many servers | On-demand HTTP reads |

## server/discover: the live, in-protocol answer

In the specification revision dated 2026-07-28, servers **MUST** implement `server/discover`. A client sends the method with `_meta` carrying `io.modelcontextprotocol/protocolVersion`, `clientInfo` and `clientCapabilities` before sending any other request. The server replies with its `supportedVersions`, `capabilities`, `serverInfo`, `instructions`, `ttlMs` and `cacheScope`. The operation supports caching, and it works consistently across transports once an endpoint is known and reachable.

`server/discover` is runtime discovery: it needs a configured transport and a live connection, so it cannot drive domain crawling or indexing by itself. SEP-2127 treats Server Card fields as advisory rather than authoritative, and says that if a card and the live `server/discover` response disagree, clients SHOULD prefer the live values. See the related guide on [MCP transports](https://plainreference.com/articles/mcp-stdio-vs-streamable-http/) for how a client reaches that endpoint in the first place.

## Server Cards: SEP-2127 out-of-band metadata

SEP-2127, "MCP Server Cards - HTTP Server Discovery", reached **Final** status in the Extensions Track. It was created on 2026-01-21 by David Soria Parra, Sam Morrow and Tadas Antanavicius, sponsored by David Soria Parra; PR #2127. As an Extensions Track proposal it charters the Server Card extension; the normative schema lives in the `experimental-ext-server-card` repository, where `schema.ts` is the single source of truth.

A Server Card is a static metadata document describing a **remote** MCP server for pre-connection discovery. The schema describes only what is needed to discover and connect to a remote server - identity, transport and protocol versions - plus optional namespaced `_meta` for vendor-specific data. It does not enumerate tools, resources or prompts - those remain subject to runtime listing through the protocol's standard list operations. The fields it does declare are advisory, not authoritative for security decisions.

The schema requires:

- `$schema`, fixed to `https://static.modelcontextprotocol.io/schemas/v1/server-card.schema.json` (schema URLs are versioned by a `vN` segment, not by date)
- `name` in reverse-DNS form with exactly one forward slash separating namespace from server name (3-200 characters)
- `version`, which SHOULD follow semantic versioning; version ranges such as `^1.2.3` or `1.x` are rejected
- `description`, 1-100 characters, focused on capabilities

Optional members include `title`, `websiteUrl`, `repository` (URL, source, optional subfolder and forge-owned ID), `icons`, `remotes` and vendor-namespaced `_meta`. Each `remotes` entry has a `type` of `streamable-http` or `sse`, a `url` that starts with `http://`, `https://` or a `{template-variable}`, optional `headers` described as key-value inputs, optional `variables` (description, `isRequired`, `isSecret`, format, default) substituted into `{curly_braces}` placeholders, optional `supportedProtocolVersions`, and optional `extensionsInfo` keyed by extension identifier. The presence of an `extensionsInfo` entry does not mean the server supports that extension; extension support is negotiated at runtime via `server/discover`.

Cards may be hosted at any unreserved URI, but MCP reserves `GET <streamable-http-url>/server-card` as the recommended location. Clients learn a card's URL from an AI Catalog rather than guessing it, which is why the catalog layer matters.

## AI Catalog: domain-level discovery at /.well-known/ai-catalog.json

Members from various AI protocols (MCP, A2A and others) are collaborating on a common AI Catalog standard for discovering heterogeneous AI artifacts across the ecosystem. As of December 2026 the official specification is **AI Catalog v0.9**, a Release Candidate for v1.0; implementations use `"specVersion": "0.9"` and are encouraged to report ambiguities and interoperability issues through GitHub. The media type is `application/ai-catalog+json`.

A catalog document is a JSON object that MUST contain `specVersion` and `entries` (the array may be empty). Optional members are `host`, `extensions`, `signature` and future-reserved `additionalSignatures`. Each entry MUST contain `identifier` and `type`, plus exactly one of `url` or `data`, where `url` is a URL where the full artifact document can be retrieved and `data` is a JSON value containing the complete artifact document inline. Optional members include `displayName`, `description` and `tags`.

Recognized types include `application/ai-catalog+json` (a nested catalog), `application/a2a-agent-card+json`, `application/mcp-server-card+json`, agent skills in several encodings (`application/agent-skills+json`, `+md`, `+zip`, `+gzip`) and agent plugins (`application/agent-plugins+zip`, `+gzip`). Entries are recommended to use the `urn:air:{publisher}:{name}[:{kind}]` identifier format with the publisher's domain in the `{publisher}` segment. The standard does not replace protocol-specific formats: an entry can link to or embed an MCP Server Card, leaving the catalog responsible for domain-level discovery while the Server Card carries MCP-specific identity and connection details.

An AI Catalog MAY be served at the well-known URI `/.well-known/ai-catalog.json`. The spec also defines optional independently signed Trust Manifests for authenticating artifact releases, attestations and provenance. SEP-2127 frames the split clearly: a catalog sits at the domain level to advertise artifacts for a site, while each Server Card describes one MCP server's connectivity.

## Public registries and aggregators

The **Official MCP Registry** is the centralized metadata repository for publicly accessible MCP servers, backed by major trusted contributors named in its docs such as Anthropic, GitHub, PulseMCP and Microsoft. It is currently in **preview**, so breaking changes or data resets may occur before general availability.

Its standardized `server.json` format carries a unique name (for example `io.github.user/server-name`), where to locate the server (an npm package name, a remote URL, or other package types), execution instructions, and discovery data such as description and capabilities. Registry metadata is generally immutable except for the `status` field, which can change to `deprecated` or `deleted`; deleted servers are hidden from default listings but remain retrievable with `include_deleted=true`. Publisher-provided metadata under `_meta.io.modelcontextprotocol.registry/publisher-provided` is preserved up to a 4096-byte limit.

The registry REST API at `https://registry.modelcontextprotocol.io` is read-only and unauthenticated for consumers. As documented for aggregators, it exposes:

- `GET /v0.1/servers` - list servers
- `GET /v0.1/servers/{serverName}/versions` - list versions of a server
- `GET /v0.1/servers/{serverName}/versions/{version}` - fetch a version, with `latest` as a special value

Path parameters such as `serverName` must be URL-encoded. Listing uses cursor pagination (`limit` and `cursor`), and `updated_since` takes an RFC 3339 timestamp so aggregators can sync incrementally instead of re-downloading the registry. Aggregators are expected to scrape on a regular but infrequent schedule (for example once per hour), persist data locally, keep `status` current, and handle deleted servers. The registry gives no uptime or data durability guarantees. An aggregator that implements the registry OpenAPI spec can act as a **subregistry**, letting host applications consume metadata through a standard interface. Aggregators may add value such as ratings and security scanning.

Publishing uses the `mcp-publisher` CLI. Authentication determines the namespace: GitHub-based authentication requires `io.github.username/*` or `io.github.orgname/*`, while domain-based DNS or HTTP authentication requires `com.example.*/*`. Remote-only servers need a `remotes` entry and may omit `packages`. The registry verifies that you control the namespace, but it does **not** verify that you control the remote URL; an existing listing does not reserve a URL, and multiple server names can reference the same remote URL. Consumers should identify records by server name and version, not by URL. Streamable HTTP is the recommended transport for remote servers, while SSE is deprecated and should be published only for existing clients.

Third-party directories checked live on December 25, 2026 include:

| Directory | Live title | Role |
| - | - | - |
| Smithery (`smithery.ai`) | "Smithery - MCP servers, now part of Arcade" | MCP server directory, now part of Arcade |
| Glama (`glama.ai`) | "The MCP Server Registry, Inspector & Gateway" | Registry, inspector and gateway |
| mcp.so (`mcp.so`) | "MCP Servers for Claude, Cursor & AI Agents" | MCP server directory |

PulseMCP is named in the registry docs as one of the trusted contributors behind the official registry, alongside Anthropic, GitHub and Microsoft.

## What discovery does not prove

Namespace authentication proves control of a GitHub account or domain, not of the remote URL that serves the MCP endpoint. A Server Card is advisory: clients should prefer the live `server/discover` response when the two disagree, and must not treat card fields as authoritative for security decisions. Cards omit tool, resource and prompt lists by design. The official registry is still a preview, and the AI Catalog is a v0.9 release candidate rather than a final v1.0 standard. Consumers should treat identifiers they do not recognize as opaque.

## Related guides

- [What is the Model Context Protocol (MCP)?](https://plainreference.com/articles/what-is-model-context-protocol-mcp/)
- [Local vs remote MCP servers: stdio vs Streamable HTTP](https://plainreference.com/articles/mcp-stdio-vs-streamable-http/)
- [MCP client configuration matrix](https://plainreference.com/articles/mcp-client-config-matrix/)
- [What is the Agent2Agent (A2A) protocol?](https://plainreference.com/articles/what-is-agent2agent-a2a-protocol/)

## Sources

1. [SEP-2127: MCP Server Cards - HTTP Server Discovery](https://modelcontextprotocol.io/seps/2127-mcp-server-cards.md)
2. [The MCP Registry](https://modelcontextprotocol.io/registry/about.md)
3. [MCP Registry Aggregators](https://modelcontextprotocol.io/registry/registry-aggregators.md)
4. [Discovery (server/discover)](https://modelcontextprotocol.io/specification/2026-07-28/server/discover.md)
5. [MCP Server Card extension schema](https://github.com/modelcontextprotocol/experimental-ext-server-card/blob/main/schema.ts)
6. [AI Catalog v0.9 specification](https://github.com/Agent-Card/ai-catalog/blob/main/specification/ai-catalog.md)
7. [Publishing Remote Servers to the MCP Registry](https://modelcontextprotocol.io/registry/remote-servers.md)
8. [Authenticating when publishing to the Official MCP Registry](https://modelcontextprotocol.io/registry/authentication.md)

## Cite this page

PlainReference. "MCP Server Discovery: Server Cards, AI Catalog and Registries." Published 2026-12-25. https://plainreference.com/articles/mcp-server-discovery-server-cards-ai-catalog-registries/
