# MCP Server Authentication: OAuth 2.1, CIMD and DCR Compared

> How MCP servers authenticate clients as of December 2026: OAuth 2.1 discovery, Client ID Metadata Documents, dynamic registration and vendor support.

Published: 2026-12-25
Fact-checked against sources: 2026-12-25
Tags: mcp, dev-tools
Canonical: https://plainreference.com/articles/mcp-server-authentication-oauth-cimd-dcr/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

A remote MCP server that requires sign-in acts as an OAuth 2.1 resource server: when a request arrives without a token, the server returns HTTP 401 pointing the client at its Protected Resource Metadata, which names the authorization server. The client then discovers that authorization server, registers itself, sends the user through consent, and redeems the code for an access token bound to that server. This guide lays out the requirements in the 2026-07-28 MCP specification and compares how the main authorization-server vendors implement the registration options.

## The four decisions a client makes

| Step | Spec requirement | Where it comes from |
| - | - | - |
| Find the authorization server | Server MUST implement OAuth 2.0 Protected Resource Metadata (RFC 9728); client MUST read the `resource_metadata` URL in `WWW-Authenticate` first, then fall back to well-known URIs | Authorization Server Discovery |
| Discover endpoints | Client MUST try OAuth metadata (RFC 8414) and OpenID Connect Discovery URLs in priority order and reject a document whose `issuer` differs from the URL it was fetched from | Authorization Server Discovery |
| Register the client | Pre-registration, then Client ID Metadata Documents (CIMD), then Dynamic Client Registration (DCR) as a fallback | Client Registration |
| Request a token | PKCE with `S256`, a `resource` parameter (RFC 8707), validated `iss` response (RFC 9207), and audience checks on every call | Security Considerations |

## Discovery: where the auth server lives

MCP servers advertise authorization servers through Protected Resource Metadata, which the server must host itself at `/.well-known/oauth-protected-resource` (root) or `/.well-known/oauth-protected-resource/<path>` (alongside the MCP endpoint), or link to it from a 401 `WWW-Authenticate` header. The metadata document must include an `authorization_servers` array with at least one issuer. Clients must support both surfaces, using the header URL when present and otherwise probing the sub-path URI before the root URI.

Authorization-server metadata follows RFC 8414 and OpenID Connect Discovery. For an issuer with a path component such as `https://auth.example.com/tenant1`, clients must try `/.well-known/oauth-authorization-server/tenant1`, then `/.well-known/openid-configuration/tenant1`, then `/tenant1/.well-known/openid-configuration`. For a plain issuer URL, clients try `/.well-known/oauth-authorization-server` then `/.well-known/openid-configuration`. A metadata document whose `issuer` differs from the URL used to fetch it must be rejected. See the related guide on [MCP server discovery](https://plainreference.com/articles/mcp-server-discovery-server-cards-ai-catalog-registries/) for the separate server-card surfaces.

## Client registration: CIMD wins, DCR is deprecated

The 2026-07-28 spec lists three mechanisms and gives clients supporting all three this priority order: (1) pre-registered client information for the server, (2) Client ID Metadata Documents if the authorization server advertises `client_id_metadata_document_supported: true` in its metadata, (3) Dynamic Client Registration as a fallback if it advertises `registration_endpoint`, (4) prompting the user for client details if nothing else works.

### Client ID Metadata Documents

OAuth Client ID Metadata Documents (draft-ietf-oauth-client-id-metadata-document-00) let a client identify itself with an HTTPS URL that serves a JSON document. The spec requires clients to host that document over HTTPS, to use a URL with the `https` scheme and a path component such as `https://example.com/client.json`, to include at least `client_id`, `client_name` and `redirect_uris`, and to make the `client_id` value match the URL exactly. Authorization servers should fetch the document, must validate that match and the redirect URIs, should cache according to HTTP cache headers, and must validate that the document is valid JSON containing the required fields. Authorization servers that publish an OpenID Connect Discovery document must include `code_challenge_methods_supported`.

### Dynamic Client Registration

Dynamic Client Registration (RFC 7591) is **deprecated as of protocol version 2026-07-28** (PR #2858). It stays in the specification for at least twelve months under the feature lifecycle policy before removal. Clients must specify `application_type` during registration: `native` for desktop apps, CLI tools and localhost-based web apps, `web` for remote browser apps. Omitting it defaults to `"web"` under OIDC, which can conflict with native-style redirect URIs. Credentials from pre-registration or DCR must be stored against the specific authorization server that issued them, keyed by its `issuer`; with multiple authorization servers listed in Protected Resource Metadata, clients must keep separate registration state and tokens per server.

## Token rules: PKCE, resource binding, issuer checks

OAuth 2.1 requires PKCE, and MCP clients must implement it and must verify support before proceeding. If `code_challenge_methods_supported` is absent from authorization-server metadata, clients must refuse to proceed; clients must use `S256` when technically capable. Clients must include the `resource` parameter in authorization and token requests (RFC 8707), and servers must validate that tokens were issued specifically for them and reject tokens without the server in their audience claim. Servers must not pass an MCP client's token through to upstream APIs; if a server calls an upstream API it uses its own separate token.

The spec also requires the authorization server's `iss` value in the authorization response to be checked (RFC 9207) to prevent mix-up attacks, exact redirect URI matching, secure token storage, and refresh-token rotation for public clients. Scalekit's migration guide notes that the 2026-07-28 revision strengthens issuer checks and binds client credentials to the issuer that minted them.

## Extension options beyond interactive consent

Two official authorization extensions sit in the `ext-auth` repository and both require explicit client support declared in the `extensions` field of `io.modelcontextprotocol/clientCapabilities`; they are never active by default.

- **OAuth Client Credentials** (`io.modelcontextprotocol/oauth-client-credentials`) covers machine-to-machine cases such as background services, CI pipelines and server-to-server calls. SEP-1046 reached Final status and recommends RFC 7523 JWT assertions for client authentication while allowing client secrets over HTTP Basic for compatibility; mTLS is not included in that constrained guidance.
- **Enterprise-Managed Authorization** (`io.modelcontextprotocol/enterprise-managed-authorization`) puts the organization's IdP in charge. The client obtains an Identity Assertion JWT Authorization Grant (ID-JAG) from the enterprise IdP and exchanges it for an access token from the MCP server's authorization server, so employees do not approve each MCP server individually.

The published extension support matrix marks support sparsely: the MCP Go SDK shows partial support for client credentials, Strands Agents partial support for client credentials, Microsoft Agent Framework partial support for enterprise-managed authorization, and the host-app columns (Claude Desktop, Claude Code, VS Code Copilot, ChatGPT, Cursor, Goose and others) are empty for both auth extensions. The MCP Inspector supports an enterprise-managed mode that exchanges an IdP sign-in for an ID-JAG whose audience is the resource authorization server's advertised issuer, and it can register via DCR, a Client ID Metadata Document (`--client-metadata-url`) or an enterprise-managed flow.

## Authorization-server vendor matrix

| Vendor | OAuth 2.1 MCP auth server | CIMD | DCR | Protected Resource Metadata handling | Other auth modes |
| - | - | - | - | - | - |
| Scalekit (SaaSKit MCP Auth) | OAuth 2.1 for hosted MCP servers; PKCE emphasized | Supported: clients use a metadata URL as client ID | Supported: automatic registration for Claude Desktop, OpenAI, VS Code and Cursor | MCP server hosts metadata; Scalekit provides issuer and endpoints | Pre-registration; client credentials for agent/machine; enterprise SSO; Cross-App Access (XAA) |
| WorkOS AuthKit | Described as an OAuth 2.1 authorization server for MCP | Off by default; enable in Dashboard (Connect > Configuration) | Off by default; enable for backwards compatibility; fails with `dynamic_client_registration_disabled` when off | App hosts metadata naming AuthKit; Resource Indicators configured in Dashboard | M2M (Connect) apps; agent tokens; `offline_access` refresh tokens |
| Clerk | Implements MCP authorization for MCP servers | Supported: MCP clients register with CIMD | Supported for clients that still require it | Server returns 401 challenge pointing to protected resource metadata naming Clerk | Agent Tasks, Poppy sessions; scopes with step-up; access tokens expire after a day |
| Descope | OAuth 2.1 authorization server for MCP servers | Supported: project-level toggle, off by default, approved domains required | Supported: project-level toggle, off by default; optional registration flow | Server developer hosts `/.well-known/oauth-protected-resource` naming Descope | Cross-App Access (XAA) / Enterprise-Managed Authorization; pre-registration with policies; consent flows |
| Stytch (Connected Apps) | OAuth 2.0/OIDC authorization server with MCP server integration | Not documented in its MCP guides | Supported: "Allow dynamic client registration" toggle; clients register as third-party public apps | Server hosts `/.well-known/oauth-protected-resource`; first call returns 401 | Custom scopes, client types, token introspect/revoke, org-level consent controls |

Notes on the matrix:

- Scalekit gives each MCP server its own issuer at `<environment URL>/resources/<resource ID>` under the "Resource bound issuer" setting to satisfy 2026-07-28 issuer checks; old and new tokens both circulate during migration, so servers should trust both issuers until old tokens expire. Scalekit's clients registered through DCR or CIMD are public clients with no secret, so a direct revocation call returns `invalid_client`.
- WorkOS says CIMD was added to the MCP specification in November 2025. While DCR is on, AuthKit creates a new application per registration request and does not deduplicate; CIMD reuses one application per metadata document URL. Dynamically registered clients show an unverified warning on consent until WorkOS verifies them. Configured Resource Indicators set the token `aud` claim, and a default can cover clients that omit `resource`.
- Clerk's default JWT access tokens cannot be revoked and remain valid until they expire, one day after issue; opaque access tokens can be revoked through its Backend API.
- Descope's discovery document publishes `registration_endpoint` only when DCR is enabled and `client_id_metadata_document_supported` true only when CIMD is enabled; code challenge methods are always `["S256"]`. Descope notes CIMD is relatively new and most MCP clients do not support it yet.
- Stytch's guides enable dynamic client registration for MCP Inspector flows and show protected resource metadata discovery; no Client ID Metadata Document support appears in those guides as of December 2026.

## What to check before going live

- The MCP server must serve Protected Resource Metadata listing at least one authorization server and must return 401 challenges that parse cleanly.
- The authorization server metadata must include `code_challenge_methods_supported`; an OpenID Connect provider must publish it to be MCP-compatible.
- Clients must validate `iss` on the authorization response and on metadata documents, bind tokens to the server's audience, and keep registration state per issuer.
- If the deployment is machine-to-machine or centrally managed by an enterprise IdP, enable the matching extension and declare client support; neither extension is on by default.

*As of December 2026. Vendor feature flags change; verify each setting in the vendor's current documentation before enabling it.*

## Sources

1. [MCP Authorization specification (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization.md)
2. [MCP Authorization Server Discovery (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/authorization-server-discovery.md)
3. [MCP Client Registration (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration.md)
4. [MCP Authorization Security Considerations (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/security-considerations.md)
5. [MCP Authorization Extensions overview](https://modelcontextprotocol.io/extensions/auth/overview.md)
6. [MCP Enterprise-Managed Authorization extension](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization.md)
7. [MCP OAuth Client Credentials extension](https://modelcontextprotocol.io/extensions/auth/oauth-client-credentials.md)
8. [MCP Inspector authorization behavior (2026-07-28)](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector/authorization.md)
9. [Scalekit: managing MCP clients](https://docs.scalekit.com/authenticate/mcp/managing-mcp-clients.md)
10. [Scalekit: migrate to the 2026-07-28 MCP spec](https://docs.scalekit.com/authenticate/mcp/migrate-to-2026-07-28-mcp-spec.md)
11. [WorkOS AuthKit for MCP](https://workos.com/docs/authkit/mcp)
12. [Clerk Agent Authentication](https://clerk.com/agent-authentication)
13. [Descope: Model Context Protocol authorization](https://docs.descope.com/mcp)
14. [Descope: MCP client registration methods](https://docs.descope.com/agentic-identity-hub/core-components/mcp-servers/registration-methods)
15. [Descope: OAuth discovery endpoints](https://docs.descope.com/agentic-identity-hub/core-components/mcp-servers/discovery-url)
16. [Stytch: MCP servers on Cloudflare](https://stytch.com/docs/connected-apps/guides/mcp-servers-cloudflare)
17. [OAuth 2.1 draft (draft-ietf-oauth-v2-1-13)](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-13)
18. [OAuth Client ID Metadata Document draft](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document-00)
19. [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707.html)

## Cite this page

PlainReference. "MCP Server Authentication: OAuth 2.1, CIMD and DCR Compared." Published 2026-12-25. https://plainreference.com/articles/mcp-server-authentication-oauth-cimd-dcr/
