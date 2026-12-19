# What is the Agent2Agent (A2A) Protocol?

> A2A is an open standard that lets AI agents on different frameworks discover each other, send messages and collaborate on tasks without sharing internal state.

Published: 2026-12-06
Fact-checked against sources: 2026-12-06
Tags: ai-agents, multi-agent
Canonical: https://plainreference.com/articles/what-is-agent2agent-a2a-protocol/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

The Agent2Agent (A2A) Protocol is an open standard for communication and interoperability between independent AI agents. Agents built with different frameworks or by different vendors can publish a structured JSON "Agent Card" (a self-describing manifest) describing what they can do, send each other messages, and cooperate on stateful tasks without exposing their internal memory, tools, or proprietary logic. The current released specification version is 1.0.0, and as of December 2026 the protocol is governed as a Growth Stage project of the Agentic AI Foundation.

A2A answers a different question than [the Model Context Protocol (MCP)](https://plainreference.com/articles/what-is-model-context-protocol-mcp/). MCP connects an agent to tools, APIs, and data. A2A connects an agent to other agents. The project's own documentation says to use both: MCP points down at tools and data, A2A runs horizontally between peer agents.

## Why A2A exists

An agent is an autonomous problem-solver acting within its own environment. Before protocols like A2A, connecting any two agents meant a bespoke integration. The common shortcut was different: the documentation notes that developers often wrap agents as tools, but agents "are built to negotiate directly, and wrapping them as tools limits what they can do." A2A handles multi-turn conversations, streaming, and long-running tasks natively.

The specification calls the systems it connects "potentially opaque": one agent can collaborate with another without either revealing how it works inside. The project's documentation highlights as key features: interoperability between agents built on different platforms (it names LangGraph, CrewAI, Semantic Kernel and custom solutions), complex workflows where agents delegate sub-tasks and coordinate actions a single agent cannot solve alone, and keeping agents secure and opaque while they cooperate.

## How A2A works

### Agent Cards: discovery

An A2A server publishes an Agent Card at the well-known URI `/.well-known/agent-card.json`. The card declares the agent's name, description, and version; the interfaces it supports (URL, protocol binding, optional tenant, protocol version); its capabilities (streaming, push notifications, extended card); a list of skills with ids, names, descriptions, tags, and examples; security schemes and requirements; and the default input and output MIME types. A client agent reads the card to decide whether and how to call the agent. After authentication, a client can fetch a more detailed card with the `GetExtendedAgentCard` method.

### Tasks: stateful units of work

Work in A2A is a `Task` with an `id`, a `context_id` grouping conversational context, a `status`, `artifacts` (produced outputs), a `history` of messages, and free-form `metadata`. A task moves through defined states: `SUBMITTED` and `WORKING` while in progress, `INPUT_REQUIRED` and `AUTH_REQUIRED` when it needs something from the client, and `COMPLETED`, `FAILED`, `CANCELED`, or `REJECTED` as terminal states.

Conversation is carried in `Message` objects (a role of `ROLE_USER` or `ROLE_AGENT`, plus `parts`) and results arrive as `Artifact` objects. Both use `Part`, a union type that can hold text, raw bytes, a URL, or structured JSON data, with `media_type` and `filename` fields. That is what lets one protocol carry a chat reply, an image, and a JSON table.

### Methods: the RPC surface

The specification defines methods including `SendMessage` (start or continue a task), `SendStreamingMessage` (same, with real-time updates), `GetTask`, `ListTasks`, `CancelTask`, `SubscribeToTask` (resubscribe to updates of an existing task), `GetExtendedAgentCard`, and create, get, list and delete methods for per-task push-notification (webhook) configurations. Streaming responses deliver one of four payloads: a full `task`, a `message`, a `status_update`, or an `artifact_update`.

### Transports and security

A2A supports three bindings: JSON-RPC 2.0 over HTTP with Server-Sent Events for streaming, gRPC, and HTTP/REST. The HTTP+JSON binding has its own media type, `application/a2a+json`, for which the specification provides an IANA registration template intended for submission. The spec requires HTTPS/TLS for production deployments; authentication is declared in the Agent Card using OpenAPI-style security schemes, covering API keys, OAuth2, OpenID Connect, mTLS, and HTTP auth.

## A2A and MCP: complementary, not competing

The specification devotes an appendix to the relationship. A2A standardizes how independent agents "communicate and collaborate with each other as peers": discovery, negotiating interaction modalities, managing shared tasks, and exchanging conversational context or complex results. MCP standardizes how a model or agent connects to tools and context. The Agentic AI Foundation announcement describes MCP as the vertical integration layer connecting agents to internal tools and databases, and A2A as the horizontal protocol enabling peer-to-peer collaboration.

## Timeline and governance

- **April 9, 2025:** Google announced the A2A protocol, with "more than 50 technology partners" plus leading service providers supporting the launch, according to the announcement post.
- **June 23, 2025:** Google donated the protocol, specification, and SDKs to the Linux Foundation at Open Source Summit North America, which stood up a vendor-neutral Agent2Agent project; the donation post reports more than 100 companies supporting the project.
- **Version 1.0** is the first 1.x release of the specification; the specification page lists 1.0.0 as the latest released version, with 0.3.0, 0.2.6, and 0.1.0 as previous versions.
- **August 27, 2026:** A2A was accepted as a Growth Stage project of the Agentic AI Foundation (AAIF), joining the foundation's open agentic stack, per the official announcement.

The normative definition of every data object and message lives in a Protobuf file, `specification/a2a.proto`, in the [a2aproject/A2A GitHub repository](https://github.com/a2aproject/A2A), which the project publishes under the Apache License 2.0; a non-normative JSON Schema is generated from that proto at build time.

## SDKs and framework support

Official SDKs cover six languages: Python (`a2a-sdk`), JavaScript/TypeScript (`@a2a-js/sdk`), Java, Go, C#/.NET, and Rust. The project's documentation home states that every SDK implements the same A2A v1.0 specification, so agents interoperate across all of them. The documentation lists integrations with LangGraph, CrewAI, Google ADK, Genkit, AG2, BeeAI, and PydanticAI, and there is an official command-line client, `a2a-cli`, for discovering, messaging, and managing A2A agents from a terminal.

## When to use A2A, and when not to

A2A fits when you need agents across framework or vendor boundaries to delegate work to each other: a coordinator agent dispatching sub-tasks to specialist agents, agents in different organizations exchanging long-running jobs with push updates, or exposing your agent so other teams' agents can call it as a peer. If the problem is one agent calling your own tools or databases, that is MCP's territory. If your "agents" are really functions in one process, a normal library call is simpler than a protocol.

## Sources

1. [Agent2Agent (A2A) Protocol Specification (v1.0.0)](https://a2a-protocol.org/latest/specification/)
2. [What is A2A? - A2A Protocol documentation](https://a2a-protocol.org/latest/topics/what-is-a2a/)
3. [A2A Protocol documentation index (llms.txt)](https://a2a-protocol.org/llms.txt)
4. [Announcing the Agent2Agent Protocol (A2A) - Google Developers Blog, April 9, 2025](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/)
5. [Google Cloud donates A2A to Linux Foundation, June 23, 2025](https://developers.googleblog.com/en/google-cloud-donates-a2a-to-linux-foundation/)
6. [A New Chapter for A2A: Joining the Agentic AI Foundation - A2A blog, August 27, 2026](https://a2a-protocol.org/latest/blog/2026/08/27/a-new-chapter-for-a2a-joining-the-agentic-ai-foundation/)

## Cite this page

PlainReference. "What is the Agent2Agent (A2A) Protocol?." Published 2026-12-06. https://plainreference.com/articles/what-is-agent2agent-a2a-protocol/
