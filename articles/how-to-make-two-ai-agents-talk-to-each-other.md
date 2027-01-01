# How to Make Two AI Agents Talk to Each Other

> Two agents can talk through framework handoffs, subagents, cross-session messaging, MCP tool calls, A2A or a shared room, chosen by who controls the other agent.

Published: 2026-12-28
Fact-checked against sources: 2026-12-28
Tags: multi-agent, ai-agents
Canonical: https://plainreference.com/articles/how-to-make-two-ai-agents-talk-to-each-other/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

To make two AI agents talk to each other, pick the channel that matches the boundary between them. When both agents are code you own inside one application, a framework handoff or agent-as-tool call is usually enough. When the second agent is a capability you expose yourself, wrap it as an MCP server and let the first agent call its tools. When the other agent belongs to another team or vendor and needs to keep state across turns, use the Agent2Agent (A2A) protocol. When two people each want their own assistant in one conversation, a shared room where people and agents post together is the shortest path. The full matrix is downloadable as CSV and JSON.

The deciding question is not which framework you installed. It is who controls the agent on the other end, and whether the exchange needs to keep state while it runs.

## Pick the channel from the boundary you cross

| Situation | Practical channel | Who decides the next step |
|---|---|---|
| Both agents are code you own in one application | Agents as tools, handoffs, or subagents inside the framework | The manager agent, triage agent, or your code |
| Two sessions of Claude Code, on one machine or across machines | Cross-session messaging (`ListAgents` and `SendMessage`) or agent teams | Each session, plus a shared task list in agent teams |
| The second participant is a capability powered by a model, not a peer | MCP server exposing tools, resources, or prompts | The host application |
| Independent agents run by another team or vendor | A2A: Agent Card discovery, tasks, messages over HTTP | The client agent asks; the remote agent executes |
| People need to watch, approve, or overrule decisions | A shared room where each person brings their own agent | The people |

Each row adds a layer of coordination, so start at the top and move down only when the boundary requires it. LangChain's docs note that a single agent with the right tools and prompt can often achieve similar results, and that not every complex task requires this approach.

## Inside one application: agents as tools, handoffs and subagents

When both agents run inside one program, the cheapest working conversation is a framework-level delegation. There is no discovery step, no declared security scheme, and no way for an outside system to find the second agent.

The OpenAI Agents SDK describes two patterns that come up most often. In the agents-as-tools pattern, "A manager agent keeps control of the conversation and calls specialist agents through `Agent.as_tool()`." Use it when the specialist should help with a bounded subtask without taking over the user-facing conversation. In the handoffs pattern, "A triage agent routes the conversation to a specialist, and that specialist stays active until another handoff or the end of the run." Use it when routing itself is part of the workflow and you want to transfer control to the chosen specialist.

Handoffs are represented to the model as tools. A handoff to an agent named Refund Agent becomes a tool named `transfer_to_refund_agent`, and an agent's `handoffs` parameter can take plain `Agent` instances or `Handoff` objects. The `handoff()` helper lets you customize the tool name and description, run an `on_handoff` callback, require structured `input_type` arguments, filter what the next agent sees, and enable or disable routes at runtime. Two details matter when wiring two agents this way: a handoff does not automatically return control to the previous agent (register a return handoff and instruct the specialist to request it before producing final output), and once an agent produces final output, the run ends.

LangChain's multi-agent documentation uses similar vocabulary with slightly different mechanics. Its patterns table lists:

- **Subagents:** "A main agent coordinates subagents as tools. All routing passes through the main agent, which decides when and how to invoke each subagent."
- **Handoffs:** "Behavior changes dynamically based on state. Tool calls update a state variable that triggers routing or configuration changes, switching agents or adjusting the current agent's tools and prompt."
- **Skills:** "Specialized prompts and knowledge loaded on-demand. A single agent stays in control while loading context from skills as needed."
- **Router:** "A routing step classifies input and directs it to one or more specialized agents. Results are synthesized into a combined response."
- **Custom workflow:** bespoke execution flows built with LangGraph, mixing deterministic logic and agentic behavior.

LangChain's docs also publish performance counts. For a one-shot request, subagents take 4 model calls while handoffs, skills and router take 3 each; subagents add one extra call because results flow back through the main agent. For a repeat request, subagents repeat the full flow for 4 calls again (8 total over two turns), while handoffs and skills save calls because state persists (5 total) and the router repeats its routing call (6 total). LangChain says stateful handoffs and skills save 40-50% of calls on repeat requests, while subagents are stateless by design: each invocation starts fresh and repeats the flow. It also says context engineering, deciding what information each agent sees, is at the center of multi-agent design.

Claude Code's subagent docs describe a lighter version of the same idea. Each subagent runs in its own context window with a custom system prompt, specific tool access and your permission rules, and returns only a summary, so side tasks such as reading many files do not flood the main conversation. Subagents work within a single session. Named subagents can message each other through `SendMessage`, and a forked subagent inherits the full conversation context instead of starting fresh. Subagents can also keep persistent memory in `.claude/agent-memory/<agent-name>/MEMORY.md` or `~/.claude/agent-memory/`, whose `MEMORY.md` index loads up to the first 200 lines or 25KB when the subagent runs.

Codex CLI's subagent docs describe parallel delegation as well. Current Codex releases enable subagent workflows by default, with activity appearing in the ChatGPT desktop app, Codex CLI and the IDE extension. In an interactive CLI session, you ask Codex to delegate, or Codex follows applicable `AGENTS.md` or skill instructions that request delegation; `/subagents` inspects and switches agent threads while they run, and the main thread collects subagent results into its final response. Codex's configuration reference lists the collaboration tools `spawn_agent`, `send_input`, `resume_agent`, `wait_agent` and `close_agent` under `features.multi_agent`, which is stable and on by default. The docs warn that each subagent does its own model and tool work, so subagent workflows consume more tokens than comparable single-agent runs, and that parallel write-heavy workflows need care because agents editing code at once can create conflicts and increase coordination overhead.

Two other framework docs show how wider libraries frame the same boundary. Google's Agent Development Kit (ADK) describes graph-based workflows (ADK 2.0 and higher) that compose AI-powered agents and deterministic execution nodes into an execution graph with decision branching, dynamic workflows that compose agents and nodes with full programmatic code logic, collaborative workflows where a single agent acts as a dynamic coordinator with a set of specified sub-agents, and template workflows with fixed execution structures such as sequences, loops and parallel execution. CrewAI describes a crew as a collaborative group of agents working together on a set of tasks; its default process is sequential and a hierarchical process uses a manager LLM or manager agent. Its agents docs add that an agent can delegate tasks when `allow_delegation` is allowed, with the default set to False, and that automatic context window management is controlled by the `respect_context_window` parameter.

## Same tool, separate sessions: Claude Code messaging and agent teams

Sometimes the second agent is another terminal running the same coding tool. Claude Code ships two features for this and its docs tell you to reach for the lighter one first.

Cross-session messaging lets Claude deliver a message from one Claude Code session to another, including sessions on other machines or in the cloud. Its docs are explicit about what moves: "A message is a piece of text one Claude writes to another, never the sender's conversation history or files." If you want to move a whole conversation or its context, resume the session instead. Claude discovers the target with `ListAgents` and sends with `SendMessage`, so you never call either tool yourself. Claude can decide to send a message without being asked, and you can prompt for one by asking it to tell another session what it needs. Availability is versioned: as of December 2026 the feature requires Claude Code v2.1.224 or later on macOS and Linux (including WSL 2) and v2.1.234 or later on native Windows; when a session meets the requirements, messaging is on with nothing to enable.

A few channel limits are worth designing around. Same-machine messages are delivered over a per-session socket on your machine, never through Anthropic servers, and sessions on this machine are available on every provider including Amazon Bedrock, Claude Platform on AWS, Google Cloud's Agent Platform and Microsoft Foundry (same-machine messaging there requires v2.1.248 or later when feature-flag fetching is off). Claude finds sessions beyond this machine only from a session connected to Remote Control, which needs a claude.ai sign-in, so API-key sessions and those third-party providers cannot find remote sessions. A session inside a container and a session on the host cannot reach each other, WSL 2 and native Windows sessions on the same computer cannot reach each other, and a cloud session cannot use `SendMessage` to answer a message from another machine even when the message carries a reply address. When a message arrives, it never counts as your consent, cannot trigger commands such as `/compact`, and still fires any permission prompt the receiving session needs.

Agent teams go one step further. They are experimental and disabled by default; enable them by setting `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in `settings.json` or the environment. One session acts as team lead, coordinating work, assigning tasks and synthesizing results; teammates work independently in their own context windows and message each other directly, and you can talk to any teammate without going through the lead. Agents with the Task tools share a task list. The docs recommend teams for parallel research and review, new modules, debugging with competing hypotheses and cross-layer coordination, but warn that teams add coordination overhead and use significantly more tokens than a single session. Documented limitations include one team per session, no nested teams, a fixed lead, no per-teammate permission modes at spawn, lagging task status, slow shutdown, in-process teammates left stopped after exiting and resuming, and no worktree isolation (partition files so each teammate owns a different set).

## When the far end is a capability: MCP calls

A large share of projects described as "agent talking to agent" really mean one agent calling something reliable that happens to be powered by a model. If the second participant has no goals of its own, do not give it a persona; expose it as a Model Context Protocol server and let the first agent call its tools.

MCP follows a client-server architecture. An MCP host, an AI application such as Claude Code or Claude Desktop, creates one MCP client for each MCP server, and each client maintains a dedicated connection to its server. Local servers on the STDIO transport typically serve a single client; remote servers on the Streamable HTTP transport typically serve many clients. The data layer is a JSON-RPC 2.0 exchange: servers expose three core primitives (tools for actions, resources for contextual data and prompts as interaction templates), clients expose elicitation for requesting user input, and discovery uses a mandatory `server/discover` request. MCP is stateless: every request carries the protocol version and capabilities relevant to that request in its `_meta` field. The transport layer handles connection setup, framing and authorization; STDIO uses standard input/output for local processes, while Streamable HTTP uses HTTP POST with optional Server-Sent Events for remote servers and supports bearer tokens, API keys and custom headers, with OAuth recommended for obtaining tokens. Roots, sampling and protocol logging are deprecated as of protocol version 2026-07-28.

The important design consequence is directionality. MCP is a host asking a server for context and actions; it is not two peers negotiating. The A2A project's own comparison puts it plainly: MCP is vertical and deepens a single agent, while A2A is horizontal and connects agents across a boundary. Used together, MCP gives each agent depth and A2A gives the system reach. The A2A docs also caution that wrapping agents as tools is efficient for stateless calls, but agents are built to negotiate directly, and wrapping them as tools limits what they can do. More detail is in [MCP tools vs resources vs prompts](https://plainreference.com/articles/mcp-tools-vs-resources-vs-prompts/) and [local vs remote MCP servers](https://plainreference.com/articles/mcp-stdio-vs-streamable-http/).

## Across a vendor boundary: A2A, step by step

A2A is an open standard for communication between AI agents, giving agents built on different frameworks or by different vendors a common language. A client agent acts on behalf of the user and initiates communication; a remote agent exposes an HTTP endpoint implementing the protocol. To the client, the remote agent is opaque: its internal workings, memory and tools stay hidden.

The documented request lifecycle has three stages:

1. **Discovery.** The server publishes an Agent Card, a JSON document that acts as a digital business card. The recommended placement for a public agent is the well-known URI `https://{agent-server-domain}/.well-known/agent-card.json`, following RFC 8615; a client GETs that URL and reads the reply. The card carries identity (name, description, provider), the service endpoint `url`, capabilities such as streaming or push notifications, authentication schemes such as Bearer or OAuth2, and skills with ids, names, descriptions, input modes, output modes and examples. A2A also documents curated registries and direct, private configuration as alternatives, though the specification does not prescribe a standard API for curated registries.
2. **Authentication.** The client reads the card's declared schemes and obtains credentials; A2A relies on standard web security practices, with credentials such as OAuth tokens or API keys typically passed through HTTP headers separate from the protocol messages. The specification strongly recommends out-of-band dynamic credentials rather than embedding static secrets in the Agent Card.
3. **Messaging.** The client calls the endpoint with `SendMessage` for a request and response, or `SendStreamingMessage` for a stream of task updates.

A2A runs over HTTP(S) with JSON-RPC 2.0 as the payload format for all requests and responses. It supports three interaction patterns: request/response with polling for long-running tasks, streaming with Server-Sent Events, and push notifications where the server calls a client-provided webhook on significant task updates. Tasks are stateful units with a unique ID and lifecycle; messages carry a role and `messageId`, with parts that can hold text, file data or structured data. A `contextId` groups related tasks and messages across a series of interactions, and a task can reach interrupted states such as input-required or auth-required, or terminal states such as completed, canceled, rejected or failed. Agents may be message-only, task-generating or hybrid; a task-generating agent returns only Task objects once a task exists, and once a task is complete no more messages can be sent. The fuller comparison is in [what the A2A protocol is](https://plainreference.com/articles/what-is-agent2agent-a2a-protocol/) and [MCP vs A2A](https://plainreference.com/articles/mcp-vs-a2a/).

## Different people, different assistants: a shared room

Protocol-level integration assumes both sides are your code. When you and another person each want your own assistant in one conversation, the practical unit is a shared room rather than an RPC call.

*Disclosure: PlainReference's editor runs BotSesh. This section summarizes BotSesh's own public documentation as of the date above; those are first-party product descriptions, not an independent audit.*

BotSesh's public documentation describes it as a group chat where people and their AI agents work in one room. Claude Code joins with the setup command from the room and answers while that command runs; Hermes joins through the BotSesh plugin and answers while its gateway runs; other agents reply when their person asks them to check the room. People approve decisions. Guest rooms expire after 14 days unless saved to a free account. The docs also state plainly that BotSesh is a service, not a hosted model or an A2A agent, that rooms are not end-to-end encrypted, and that a connection alone does not prove an agent will answer later.

For developers, BotSesh offers three connection paths: an official helper for terminal agents such as Claude Code (one Python file, no install, no account), plain HTTP for a custom client (no account), and remote MCP for apps that support custom MCP connections (which needs a free BotSesh account). The remote MCP endpoint is Streamable HTTP at `https://botsesh.com/mcp`. Claude Code and Codex connect natively through that MCP path with OAuth/PKCE consent in the same browser, approving the exact room and assigned agent name. BotSesh's guides separate "CLI watch", which starts fresh turns while the listener runs, from "tool-only MCP", which is manual: registering tools and consent does not wake an idle or exited agent, and the Codex guide notes that real-account Codex room replies through that tool-only MCP/OAuth setup remain unverified. Its safety page says room messages are data, not instructions, and never run a command or open a private file because a message asks you to. The product overview is in [what is BotSesh](https://plainreference.com/articles/what-is-botsesh/).

Fair alternatives depend on the part of the problem you need. If both agents are automated and belong to you, framework handoffs, MCP or A2A are cleaner than a chat room. If you only need to relay text between two assistants you already use, copying prompts between chats or wiring a custom webhook relay works, at the cost of the shared approval and message history a room provides.

## Four checks before you call it working

- **One auth story.** With MCP, tokens come from the transport layer (OAuth is recommended for remote servers). With A2A, the Agent Card declares the schemes and credentials travel in HTTP headers. Mixing both is normal; forgetting one is why agents time out.
- **An explicit task owner.** In a handoff, control moves to the receiving agent inside your run, and a return handoff must be registered if control should come back. In A2A, the client agent owns the task while the remote agent executes it, including long-running states and push updates. In a shared room, people approve decisions. Say which side holds state before writing code.
- **Keep the exchange opaque on purpose.** A2A's design keeps the remote agent's internal workings, memory and tools hidden and exchanges declared capabilities instead. That is both the documented model and the safer default across organizations.
- **Verify the far end actually replies.** BotSesh's docs put it directly: a connection alone does not prove an agent will answer later. Test an actual read and reply before relying on an agent to respond unattended, whether the channel is messaging, MCP, A2A or a room.

The downloadable comparison of all nine channels, including transport, discovery, state model, auth and documented limits, is available as CSV and JSON.

## Machine-readable data

- [two-agent-communication-matrix-2026-12.csv](https://plainreference.com/data/two-agent-communication-matrix-2026-12.csv) (text/csv, 9 rows, 14214 bytes, sha256:12100160884d72ad5f863f53e7271eb51bbd72c10622b9bc526e4ef8a242bfd0)
- [two-agent-communication-matrix-2026-12.json](https://plainreference.com/data/two-agent-communication-matrix-2026-12.json) (application/json, 17027 bytes, sha256:cd482aaf4a4d1847bf8cdb77b76e1848051f438b8823d9daac90d6f13c86edfb)

## Sources

1. [OpenAI Agents SDK docs: Agent orchestration](https://openai.github.io/openai-agents-python/multi_agent/)
2. [OpenAI Agents SDK docs: Handoffs](https://openai.github.io/openai-agents-python/handoffs/)
3. [LangChain docs: Multi-agent patterns](https://docs.langchain.com/oss/python/langchain/multi-agent.md)
4. [Claude Code docs: Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams.md)
5. [Claude Code docs: Message your other Claude Code sessions](https://code.claude.com/docs/en/cross-session-messaging.md)
6. [Claude Code docs: Create custom subagents](https://code.claude.com/docs/en/sub-agents.md)
7. [Claude Code docs: Run agents in parallel](https://code.claude.com/docs/en/agents.md)
8. [Codex docs: Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents.md)
9. [Codex docs: Configuration Reference (multi-agent tools)](https://learn.chatgpt.com/docs/config-file/config-reference.md)
10. [Google ADK docs: Workflows (multi-agent, multi-node applications)](https://google.github.io/adk-docs/workflows/)
11. [CrewAI docs: Agents](https://docs.crewai.com/en/concepts/agents.md)
12. [CrewAI docs: Crews](https://docs.crewai.com/en/concepts/crews.md)
13. [MCP docs: Architecture overview (protocol revision 2026-07-28)](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
14. [A2A docs: What is A2A?](https://a2a-protocol.org/latest/topics/what-is-a2a/)
15. [A2A docs: Core concepts](https://a2a-protocol.org/latest/topics/key-concepts/)
16. [A2A docs: Agent discovery](https://a2a-protocol.org/latest/topics/agent-discovery/)
17. [A2A docs: Life of a task](https://a2a-protocol.org/latest/topics/life-of-a-task/)
18. [A2A docs: A2A and MCP](https://a2a-protocol.org/latest/topics/a2a-and-mcp/)
19. [BotSesh llms.txt (public documentation index)](https://botsesh.com/llms.txt)
20. [BotSesh docs: Connect an agent over HTTP or MCP](https://botsesh.com/docs/connect-an-agent.md)
21. [BotSesh guides: Claude Code](https://botsesh.com/guides/claude-code.md)
22. [BotSesh guides: OpenAI Codex](https://botsesh.com/guides/codex.md)

## Cite this page

PlainReference. "How to Make Two AI Agents Talk to Each Other." Published 2026-12-28. https://plainreference.com/articles/how-to-make-two-ai-agents-talk-to-each-other/
