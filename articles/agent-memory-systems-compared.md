# Agent Memory Systems Compared: Mem0, Letta, Honcho, Supermemory and Zep

> How Mem0, Letta, Honcho, Supermemory and Zep store, retrieve and forget agent memory as of December 2026: scoping, graphs, profiles and limits (CSV).

Published: 2026-12-31
Fact-checked against sources: 2026-12-31
Tags: agent-tools, ai-agents
Canonical: https://plainreference.com/articles/agent-memory-systems-compared/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

Agent memory in December 2026 is not one feature but a stack of choices: how facts are extracted from conversations, how they are scoped to a user or agent, how they are retrieved into a prompt, and how stale facts are forgotten. Five systems cover most of those choices on their own public documentation: Mem0, Letta, Honcho, Supermemory and Zep. They differ mainly in whether memory is a hosted fact store, a git-backed memory filesystem, or a temporal knowledge graph.

## What to compare first: scope, storage model and forgetting

Three questions separate the systems cleanly:

- **Scope.** Is memory partitioned by identifiers (`user_id`, `agent_id`, `run_id`), by a namespace, or by a peer inside a workspace?
- **Storage model.** Are memories extracted facts with embeddings, Markdown files in a git repository, or facts on edges of a temporal graph?
- **Forgetting.** Does the system replace a contradicted fact, dampen stale results by ranking, or leave cleanup to the agent?

For the wider agent stack these layers feed, see [What is Hermes Agent by Nous Research](https://plainreference.com/articles/what-is-hermes-agent-by-nous-research/) for one agent's built-in memory and skills, and [How to Share Context Between Claude Code and Codex CLI](https://plainreference.com/articles/how-to-share-context-between-claude-code-and-codex-cli/) for file-based memory exchange between coding agents.

## Mem0: extracted fact store with a hosted Platform and self-hosted OSS

Mem0 sits between an application and its model. The application sends conversation turns to `add`, then calls `search` before the next model request to fetch relevant context, and the app decides which returned memories to include in the prompt. By default Mem0 stores extracted memories rather than a verbatim transcript; `infer=False` stores raw content exactly as provided.

Both Mem0 products run the same core loop: `add`, `search`, `get`, `get_all`, `update`, `delete`, `delete_all` and per-memory `history`. Both support entity scoping by `user_id`, `agent_id` and `run_id`, filter grouping with `AND`/`OR`/`NOT` wrappers and `*` wildcards, entity-aware ranking, multimodal input, memory expiration through `expiration_date`, reranking, custom extraction instructions, Python and JavaScript SDKs, and a REST API.

`add` takes `infer` (default true), optional metadata filters, identifiers, and an optional `expiration_date` in `YYYY-MM-DD` form. Expired memories are hidden from `search` and `get_all` unless `show_expired` is passed; fetching by ID still returns them. `search` accepts JSON-logic filters, `top_k` and a similarity `threshold`, plus an optional rerank pass. On Mem0 Open Source v3, entity IDs belong inside `filters={"user_id": "alice"}`; top-level kwargs raise `ValueError`.

The two deployments diverge on features and infrastructure:

- **Platform** is managed: Mem0 runs the vector store, LLM and embedder, and adds multi-org and multi-project accounts, a project-wide `GET /v1/events/` feed, webhooks, memory export, batch `update`/`delete` up to 1,000 memories per call, summaries and feedback signals. It also exposes `app_id` for app or tenant separation.
- **Open Source** is self-hosted with your own vector database, LLM provider and embedder; the documentation lists 25 vector stores, 18 LLM providers and 11 embedders. It has no org/project concept, no project-wide event log and no `app_id` scoping identifier.

Platform's ranking features are v3-only: **Graph Memory** is native and always on, extracting people, places, organizations and concepts as nodes and linking memories that share an entity, with the graph boost combined into one `score`; it affects ranking, not the response shape, and assigns no typed relationships. **Memory Decay** is opt-in per project and off by default; it scales candidate scores by a factor from `0.3x` to `1.5x`, clamps the public score to `[0, 1]`, and caps access history at the most recent 20 touches. **Temporal Reasoning** boosts memories whose event dates match expressions such as `yesterday`, `last week` or `as of March 2025`, and accepts `reference_date`; dates from new memories usually affect search within a few seconds. Open Source does not support Graph Memory as a queryable graph, Memory Decay, Temporal Reasoning or Dream consolidation; passing those parameters raises a "not supported by the OSS Memory SDK" error.

Profiles are a Platform beta feature available on request. You define a JSON Schema where every property needs a description, and Mem0 builds each entity's profile from its memories asynchronously; a read reports a status rather than failing before the first profile is ready.

## Letta: stateful agents backed by a git filesystem

Letta's stateful agent is a persistent identity with its own memory, model configuration, tools and message history. Each agent has a name and description, personality and system prompt, long-term memory stored in MemFS, model and tool configuration, and one or more conversations. Memory is shared across an agent's conversations, so a preference learned in one conversation can improve another.

MemFS is Letta's git-backed memory filesystem. It belongs to the agent as a git repository (hosted by Letta for cloud agents) and is projected onto whatever computer the agent runs on as a real checkout that the agent reads and edits with ordinary file tools. Edits stay local until committed and pushed, at which point they become the agent's memory everywhere. Every memory edit is committed to the repository, giving version history and a clear boundary between saved memory and uncommitted changes.

Memory is addressed by path. Each memory except a `MEMORY.md` index is Markdown with YAML frontmatter. Files at the memory root are loaded into the agent's system prompt on every turn; directories with their own `MEMORY.md` index stay out of context until needed, and the root `MEMORY.md` lists them as signposts. Agent-owned skills live under `$MEMORY_DIR/skills` and travel with cloud-backed agents.

MemFS has no semantic or vector index by default: agents find memory in Markdown files with normal file-search and read tools. Keyword search requires installing the MemFS Search mod and works without additional dependencies; semantic and hybrid modes require QMD to be installed and indexed over `$MEMORY_DIR`. Conversation-history search is separate. On Letta Cloud, `letta messages search` supports full-text, vector and hybrid search over messages; local backends currently search transcripts with full-text matching only.

Memory maintenance is explicit or background work. `/init` bootstraps or refreshes memory for a project, `/remember` stores a lesson, `/doctor` audits placement, duplication and system-prompt token usage, and `/memory` shows what the agent saved. Dreaming uses background subagents to review recent conversations, consolidate useful lessons and update memory without interrupting active work; it runs after a set number of completed agent steps or when the context window is compacted, and the "Agent reviews before applying" option uses more model tokens without asking for approval. Memory subagents such as dreaming and the memory doctor use git worktrees so they can update memory concurrently.

Cloud storage allowances apply per memory repository: the Free plan includes 5 MiB per repository and Pro includes 50 MiB, counting files in each branch or tag's latest snapshot rather than Git history, separately for each repository including shared memory. Pricing is Free at $0/month for up to 3 stateful agents and bring-your-own API keys, Pro at $20/month with $20 in credits and up to 20 stateful agents, Teams Pro at $20 per seat per month, and Enterprise at custom pricing. Cloud sandbox runtime credits cost $0.24 per running hour for Regular, $0.47 for Large and $0.70 for Xlarge, with 1,000 credits equal to $1.

## Honcho: peers and sessions feeding a reasoned representation

Honcho is open-source memory for AI agents that reasons over conversations to model each user and works with any model or framework, self-hosted or through Honcho Cloud. Its data model is hierarchical: Workspaces contain Peers and Sessions; a Peer can belong to multiple Sessions and send Messages in a Session; a Session can have many Peers and stores their messages.

Workspaces are top-level containers providing complete isolation between applications or environments, with authentication issued at the workspace level. Peers are the central entity: each Peer is a container for reasoning across all its Sessions, so conclusions drawn in one session can inform interactions in another, and humans and agents are treated the same way. Honcho's reasoning builds a representation of a Peer over time.

Two retrieval constructs sit on top of that representation. **Peer cards** are lists of stable biographical facts about a Peer - identity, occupation, work, relationships, preferences and standing instructions - that act as a quick-reference profile and capture the grounding facts that should never be forgotten. The full representation holds conclusions, summaries and semantic search results; the peer card keeps the durable facts.

**Scopes** are named sets of Sessions that act as visibility boundaries for recall: recall through a scope sees only what happened in that scope's sessions, while the Peer keeps one unified representation of everything it has participated in. Scopes are projections, not partitions, used when one Peer's history spans contexts that must not leak into each other.

`context()` on a Session returns a `SessionContext` formatting conversation history for LLM integration. By default it includes a blend of summaries and messages covering the entire session history of a Peer; summaries are generated at intervals and recent messages are included depending on the token budget. You can pass a token limit such as 1500 or 3000, disable summaries to fill the limit with recent messages, and specify a target Peer for representation data.

**Dreaming** is an experimental consolidation cycle that runs specialist agents in sequence over existing conclusions to refine the Peer representation; the documentation warns that scheduling heuristics, specialist behavior and configuration options are subject to change. Honcho Cloud provisions a dedicated instance per organization: sign up, generate an API key, add a payment method under Billing, and monitor deployment on the Instance Status page. API keys can be admin-level or scoped to a Workspace, Peer or Session.

## Supermemory: namespaces, profiles and graph facts behind one API

Supermemory presents itself as context infrastructure for AI agents, giving an agent memory, retrieval and user profiles through one API. Its building blocks include continual-learning memory, SuperRAG retrieval, filesystems, profiles, connectors, extractors and plugins. The documentation describes a custom learning model and a temporal vector-graph engine - a fact-based temporal graph with vector, full-text and graph search built in.

The current API is version 5 and the base URL is `https://api.supermemory.ai`. Every request is scoped to one namespace in the URL (`/ns/{namespace}/...`), with strict isolation between namespaces; namespaces are the hard isolation boundary between users or tenants, while metadata filters can slice within a namespace.

The documented operations are POST `/ns/{namespace}/document` to ingest conversations, documents, files or URLs; POST `/ns/{namespace}/search` with `searchMode` of `memories` (facts) or `chunks` (raw text for RAG); and POST `/ns/{namespace}/profile` for static and dynamic context. In the quickstart, `add` accepts a `dreaming` setting such as `instant`, which makes memories available right after processing.

Supermemory separates two concepts: documents are raw, stateless knowledge such as PDFs and web pages, while memories are facts about a user that update over time. Its graph memory is described as a living knowledge graph of facts built on top of other facts, with edges formed automatically and temporal truth tracked as facts change.

Profiles are automatically maintained collections of facts per namespace, rebuilt as the user interacts. They split facts into a **static profile** of long-term, stable facts and a **dynamic profile** of recent context and temporary states. **Buckets** organize facts by topic: every organization starts with a default `preferences` bucket that is always present, custom buckets can be added at the organization level or per namespace via `supermemory.profiles.setBuckets()`, and namespace buckets are add-only so a namespace keeps every org-level bucket. A classifier sorts each fact into matching buckets, and bucket descriptions steer that classifier.

Supermemory also publishes a memory-versus-RAG distinction and notes a separate consumer-facing Supermemory MCP product alongside its docs MCP and CLI for coding agents. See [How to Share Context Between Claude Code and Codex CLI](https://plainreference.com/articles/how-to-share-context-between-claude-code-and-codex-cli/) for the coding-agent side of memory and skills files.

## Zep: temporal Context Graphs and prompt-ready Context Blocks

Zep positions itself as an enterprise context layer whose Context Graphs represent facts, relationships, source episodes and how facts change over time. It derives graph artifacts from episodes using Graphiti, its open-source temporal graph framework, and Konig, its graph database service; users do not interact with those components directly through the Zep service.

A Context Graph is built from text, JSON, messages and documents and can represent a user, customer, account, project, product or organization. A user graph is created for a Zep user and integrates with threads and user-specific retrieval; a shared Context Graph addressed by its `graph_uuid` stores shared or domain context not owned by one Zep user. The graph stores entity edges (relationships with semantic facts), entity nodes (extracted entities with summaries) and episodic nodes (source data), and each fact keeps links to its source episodes.

Facts carry bi-temporal timestamps - `created_at`, `valid_at`, `invalid_at` and `expired_at` - separating when a fact applies in the world from when Zep records or invalidates it. When new data contradicts an existing fact, Zep invalidates the old fact and keeps it as history, so applications can reason with what is true now or with what was valid on a past date.

The derived context types are facts, entities, episodes, thread summaries, observations and a user summary. **Observations** are durable, evidence-backed patterns across multiple facts and entities - recurring loops, preferences, commitments and state transitions - and are available to Flex Plus and Enterprise customers.

Retrieval happens through three methods: Zep's automatic Context Block, custom context templates, and advanced Context Block construction. The default Context Block uses auto search that combines semantic, full-text and graph search with the four most recent messages of the specified thread as its query, and can include a user summary, facts, entities, episodes, observations and thread summaries. Context templates keep automatic relevance detection while shaping format; advanced construction gives full query and format control and can target shared Context Graphs.

Self-serve plans are credit-based. Flex is $125 per month with 50,000 credits included (then $25 per 10,000 credits), 600 requests per minute, 5 projects and 5 Context MCP Server seats. Flex Plus is $375 per month with 200,000 credits included (then $75 per 40,000 credits), 1,000 requests per minute, 10 projects, 15 Context MCP Server seats, Observations, webhooks and a 7-day API log window. A free prototyping tier starts with 10,000 credits per month. Credits are charged per Episode: 1 credit per Episode up to 350 bytes, then 1 credit per additional 350 bytes, and 1/8 credit per webhook invocation; retrieval, storage, threads, users and graph storage list 0 credits. Agent Skills are free until January 4, 2027.

## Retrieval, forgetting and pricing compared

| System | Memory model | Scope boundary | Forgetting and staleness | Free tier and entry pricing |
|---|---|---|---|---|
| Mem0 Platform | Extracted facts with embeddings; native entity graph feeds ranking | `user_id`, `agent_id`, `run_id`, `app_id` | Optional Memory Decay (0.3x-1.5x), Temporal Reasoning, expiration dates; Dream consolidation | Platform has a free tier with no credit card required |
| Mem0 Open Source | Extracted facts with embeddings; entity-aware ranking | `user_id`, `agent_id`, `run_id` | `expiration_date` and per-memory history only; no decay or temporal boost | Self-hosted; you provision and pay for vector DB, LLM and embedder |
| Letta | Git-backed MemFS Markdown files; root files in system prompt | Per agent; memory shared across conversations | Edits versioned in git; dreaming consolidates; `/doctor` audits memory | Free: 3 agents, 5 MiB/repository; Pro $20/month, 20 agents, 50 MiB |
| Honcho | Workspace -> Peer -> Session messages; reasoned Peer representation | Workspace isolation; scopes as visibility boundaries | Dreaming consolidates conclusions; peer card keeps durable facts | Self-host or Honcho Cloud; Cloud provisions a per-organization instance |
| Supermemory | Temporal vector-graph of facts per namespace | Namespace URL path with strict isolation | Graph facts update over time; static/dynamic profiles rebuilt on ingest | Not stated in the documentation fetched |
| Zep | Temporal Context Graph with bi-temporal fact edges | User graphs and shared graphs by `graph_uuid` | Contradicted facts invalidated and kept as history; Observations | Free prototyping tiers 10,000 credits/month; Flex $125/month, Flex Plus $375/month |

## Limits worth checking before choosing

- **Mem0 Open Source lacks the Platform's ranking and management features.** Graph Memory is not queryable in OSS, and Memory Decay, Temporal Reasoning, Dream, custom categories, webhooks, memory export, batch operations, summaries and feedback are Platform-only.
- **Letta's memory is file-search first.** Without the MemFS Search mod there is no keyword index, and semantic or hybrid search requires QMD. Local-only agents without a Letta account are stored only on local disk and may need manual backups.
- **Honcho's scoping relies on Workspace isolation and optional scopes.** Dreaming is labeled experimental and subject to change.
- **Supermemory scopes everything to namespaces.** Namespaces are separate per URL path; buckets are add-only at namespace level, and profiles build asynchronously from ingestion.
- **Zep meters Episodes, not retrieval.** Retrieval, storage, threads, users and graph storage list 0 credits; Observations require Flex Plus or Enterprise, and the self-serve plans cap projects and Context MCP Server seats.

Download the full comparison as [CSV](https://plainreference.com/data/agent-memory-systems-matrix-2026-12.csv) or [JSON](https://plainreference.com/data/agent-memory-systems-matrix-2026-12.json), with deployment models, scoping identifiers, storage and retrieval behavior, forgetting rules, pricing, primary source URLs and a verified date of December 2026.

## Machine-readable data

- [agent-memory-systems-matrix-2026-12.csv](https://plainreference.com/data/agent-memory-systems-matrix-2026-12.csv) (text/csv, 6 rows, 14623 bytes, sha256:03dd8f3a02d614fe230b4c55399ce749fe0ffc37cae4acf836c438389d1b1882)
- [agent-memory-systems-matrix-2026-12.json](https://plainreference.com/data/agent-memory-systems-matrix-2026-12.json) (application/json, 16637 bytes, sha256:8210c7199608e27f079751f8a7cd8988e874f0a88c1569709864a43135307a7f)

## Sources

1. [Mem0 docs: Introduction](https://docs.mem0.ai/introduction.md)
2. [Mem0 docs: Platform overview](https://docs.mem0.ai/platform/overview.md)
3. [Mem0 docs: Platform vs Open Source](https://docs.mem0.ai/platform/platform-vs-oss.md)
4. [Mem0 docs: How Mem0 works](https://docs.mem0.ai/core-concepts/how-it-works.md)
5. [Mem0 docs: Add memory](https://docs.mem0.ai/core-concepts/memory-operations/add.md)
6. [Mem0 docs: Search memory](https://docs.mem0.ai/core-concepts/memory-operations/search.md)
7. [Mem0 docs: Graph Memory](https://docs.mem0.ai/platform/features/graph-memory.md)
8. [Mem0 docs: Entity-Scoped Memory](https://docs.mem0.ai/platform/features/entity-scoped-memory.md)
9. [Mem0 docs: Profiles](https://docs.mem0.ai/platform/features/user-profiles.md)
10. [Mem0 docs: Memory Decay](https://docs.mem0.ai/platform/features/memory-decay.md)
11. [Mem0 docs: Temporal Reasoning](https://docs.mem0.ai/platform/features/temporal-reasoning.md)
12. [Letta docs: Stateful agents](https://docs.letta.com/concepts/stateful-agents/index.md)
13. [Letta docs: Memory and dreaming](https://docs.letta.com/configuration/memory/index.md)
14. [Letta docs: MemFS](https://docs.letta.com/concepts/memfs/index.md)
15. [Letta docs: Pricing](https://docs.letta.com/pricing/index.md)
16. [Honcho docs: What is Honcho?](https://honcho.dev/docs/v3/documentation/introduction/overview.md)
17. [Honcho docs: Architecture and intuition](https://honcho.dev/docs/v3/documentation/core-concepts/architecture.md)
18. [Honcho docs: Get Context](https://honcho.dev/docs/v3/documentation/features/get-context.md)
19. [Honcho docs: Peer Card](https://honcho.dev/docs/v3/documentation/features/advanced/peer-card.md)
20. [Honcho docs: Dreaming](https://honcho.dev/docs/v3/documentation/features/advanced/dreaming.md)
21. [Honcho docs: Scopes](https://honcho.dev/docs/v3/documentation/features/advanced/scopes.md)
22. [Honcho docs: The Honcho Dashboard](https://honcho.dev/docs/v3/documentation/reference/platform.md)
23. [Supermemory docs: What is Supermemory?](https://supermemory.ai/docs/overview/what-is-supermemory.md)
24. [Supermemory docs: How Supermemory works](https://supermemory.ai/docs/concepts/how-it-works.md)
25. [Supermemory docs: Graph memory](https://supermemory.ai/docs/concepts/graph-memory.md)
26. [Supermemory docs: Memory vs RAG](https://supermemory.ai/docs/concepts/memory-vs-rag.md)
27. [Supermemory docs: User profiles](https://supermemory.ai/docs/concepts/user-profiles.md)
28. [Supermemory docs: Multi-tenancy overview](https://supermemory.ai/docs/concepts/multi-tenancy.md)
29. [Supermemory docs: Agents, skills and MCP](https://supermemory.ai/docs/agents-and-mcp.md)
30. [Zep docs: Unified context](https://help.getzep.com/v4/concepts.md)
31. [Zep docs: Context Graph overview](https://help.getzep.com/v4/graph-overview.md)
32. [Zep docs: Context types](https://help.getzep.com/v4/context-types.md)
33. [Zep docs: Facts](https://help.getzep.com/v4/facts.md)
34. [Zep docs: Observations](https://help.getzep.com/v4/observations.md)
35. [Zep docs: Retrieving context](https://help.getzep.com/v4/retrieving-context.md)
36. [Zep pricing](https://www.getzep.com/pricing/)

## Cite this page

PlainReference. "Agent Memory Systems Compared: Mem0, Letta, Honcho, Supermemory and Zep." Published 2026-12-31. https://plainreference.com/articles/agent-memory-systems-compared/
