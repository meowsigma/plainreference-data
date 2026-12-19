# MCP Tools vs Resources vs Prompts: What Each One Does

> MCP tools are actions a model invokes, resources are URI-identified context an app pulls, and prompts are user-selected templates. Here is the difference.

Published: 2026-12-03
Fact-checked against sources: 2026-12-03
Tags: mcp, ai-agents
Canonical: https://plainreference.com/articles/mcp-tools-vs-resources-vs-prompts/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

[Model Context Protocol](https://plainreference.com/articles/what-is-model-context-protocol-mcp/) servers expose three kinds of features, and the difference is who is in control of using them. Tools are actions that the language model itself discovers and invokes, such as querying a database or calling an API. Resources are pieces of context (files, schemas, application data) identified by URIs that the host application decides when to pull in. Prompts are reusable templates that the human user explicitly selects, for example as a slash command. In short: tools are model-controlled, resources are application-driven, and prompts are user-controlled.

## Tools: model-controlled actions

A tool is a callable capability the server advertises so the model can interact with external systems. The protocol describes tools as "model-controlled": the language model can discover and invoke them automatically based on its contextual understanding and the user's prompts.

Each tool has a unique name and metadata describing its schema. Clients discover tools with a `tools/list` request, which supports pagination via a cursor. Each tool entry carries a `name`, an optional `title`, a `description`, and an `inputSchema` that describes the arguments (typically a JSON Schema object with `properties` and `required`). The model invokes a tool by having the client send a `tools/call` request with the tool `name` and `arguments`. The result comes back as a list of content items (text or other types) plus an `isError` flag.

Servers that support tools must declare the `tools` capability during initialization, optionally with `listChanged: true` if they will notify clients when the available tool list changes. The specification also carries a trust and safety warning: applications SHOULD keep a human in the loop with the ability to deny tool invocations, show clear indicators when tools run, and present confirmation prompts.

## Resources: application-driven context

A resource is data the server shares to give the model context: files, database schemas, or application-specific information. Every resource is identified by a URI, such as `file:///project/src/main.rs`.

Resources are described as "application-driven": the host application decides how to incorporate the context. Typical patterns the spec suggests are exposing resources through a UI tree or list for explicit selection, letting the user search and filter them, or including them automatically based on heuristics or the model's selection.

Clients discover resources with `resources/list` (paginated), where each entry has a required `uri` and `name`, plus optional `title`, `description`, and `mimeType` fields. Contents are retrieved with a `resources/read` request carrying the URI. Servers declare the `resources` capability, which has two independent optional features: `subscribe`, meaning the client can ask to be notified when an individual resource changes, and `listChanged`, meaning the server announces changes to the resource list. Servers can support neither, either, or both.

## Prompts: user-controlled templates

A prompt is a structured template the server exposes so clients can offer ready-made instructions to the user. Prompts are "user-controlled": they are intended to be explicitly selected by the human, typically surfaced as user-initiated commands in the interface, such as slash commands.

Clients discover prompts with `prompts/list` (paginated). Each prompt has a `name`, optional `title` and `description`, and an `arguments` array where each argument has a `name` and optional `description` and `required` fields. A client retrieves a filled-in template with `prompts/get`, passing the prompt `name` and `arguments`; the response is a list of `messages`, each with a `role` and content. Arguments may be auto-completed through the protocol's completion API. Servers declare the `prompts` capability, again with the optional `listChanged` notification.

## The three features side by side

| Feature | Who controls it | Identified by | Discovery | Retrieval / invocation | Optional notifications |
|---|---|---|---|---|---|
| Tools | The model (model-controlled) | A unique name | `tools/list` | `tools/call` with `arguments` | `listChanged` |
| Resources | The host application (application-driven) | A URI | `resources/list` | `resources/read` with `uri` | `subscribe`, `listChanged` |
| Prompts | The human user (user-controlled) | A name | `prompts/list` | `prompts/get` with `arguments` | `listChanged` |

## Choosing between them

Pick by who should decide when the feature is used. If the model should act on external systems on its own when it sees a reason, expose a tool, and keep the human confirmation loop the spec recommends. If the data is context that the app or user should curate before the model sees it, expose it as a resource keyed by URI. If a server knows a good way to ask the model for something, package that as a prompt the user can invoke deliberately. A single server can expose all three at once, declaring each supported capability at initialization.

## Sources

1. [MCP Specification 2025-06-18: Tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)
2. [MCP Specification 2025-06-18: Resources](https://modelcontextprotocol.io/specification/2025-06-18/server/resources)
3. [MCP Specification 2025-06-18: Prompts](https://modelcontextprotocol.io/specification/2025-06-18/server/prompts)

## Cite this page

PlainReference. "MCP Tools vs Resources vs Prompts: What Each One Does." Published 2026-12-03. https://plainreference.com/articles/mcp-tools-vs-resources-vs-prompts/
