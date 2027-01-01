# PlainReference Data & Reference Mirror

Public Markdown and dataset mirror for **[PlainReference](https://plainreference.com/)** — ad-free, source-verified technical references, cross-vendor compatibility matrices, and original local-AI benchmark datasets for AI agents, MCP, multi-agent protocols, and web indexing.

- **Canonical website:** [https://plainreference.com/](https://plainreference.com/) (supports `Accept: text/markdown` with `Content-Signal: ai-train=yes, search=yes, ai-input=yes`)
- **Read-only MCP endpoint (no auth):** `https://plainreference.com/mcp` (Streamable HTTP `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`)
- **MCP & API discovery:** [`/.well-known/ai-catalog.json`](https://plainreference.com/.well-known/ai-catalog.json) · [`/mcp/server-card`](https://plainreference.com/mcp/server-card) · [`/.well-known/api-catalog`](https://plainreference.com/.well-known/api-catalog)
- **Datasets catalog:** [`data/catalog.json`](data/catalog.json) · [`https://plainreference.com/datasets/`](https://plainreference.com/datasets/)
- **Index for LLMs:** [`llms.txt`](llms.txt) · [`https://plainreference.com/llms-full.txt`](https://plainreference.com/llms-full.txt)

## Connect via MCP (zero-auth, read-only)

Tools exposed: `search_reference`, `get_article`, `list_datasets`, plus Markdown resources (`plainreference://articles/<slug>`, `plainreference://llms.txt`).

**Claude Code:**
```bash
claude mcp add --transport http plainreference https://plainreference.com/mcp
```

**VS Code (native Copilot) / Claude Code project `.mcp.json`:**
```json
{
  "mcpServers": {
    "plainreference": {
      "type": "http",
      "url": "https://plainreference.com/mcp"
    }
  }
}
```

**OpenAI Codex CLI (`~/.codex/config.toml`):**
```toml
[mcp_servers.plainreference]
url = "https://plainreference.com/mcp"
```

**Cline:**
```bash
cline mcp add plainreference https://plainreference.com/mcp --transport http --yes
```

## Downloadable Datasets (CSV / JSON)

| Dataset & Canonical Page | Files | Updated |
|---|---|---|
| [Healthchecks.io docs audit: Monitor.io rebrand and missing env vars](https://plainreference.com/articles/healthchecks-docs-audit/) | [healthchecks-docs-audit-2027-01.json](data/healthchecks-docs-audit-2027-01.json) | 2027-01-01 |
| [Agent Memory Systems Matrix (December 2026)](https://plainreference.com/articles/agent-memory-systems-compared/) | [agent-memory-systems-matrix-2026-12.csv](data/agent-memory-systems-matrix-2026-12.csv) (6 rows), [agent-memory-systems-matrix-2026-12.json](data/agent-memory-systems-matrix-2026-12.json) | 2026-12-31 |
| [GoatCounter help center audit: wrong count.js host, CSP gap](https://plainreference.com/articles/goatcounter-help-center-audit/) | [goatcounter-help-center-audit-2026-12.csv](data/goatcounter-help-center-audit-2026-12.csv) (29 rows), [goatcounter-help-center-audit-2026-12.json](data/goatcounter-help-center-audit-2026-12.json) | 2026-12-31 |
| [Plausible Analytics docs audit: stub proxy guides, CF header gap](https://plainreference.com/articles/plausible-docs-audit/) | [plausible-docs-audit-2026-12.csv](data/plausible-docs-audit-2026-12.csv) (154 rows), [plausible-docs-audit-2026-12.json](data/plausible-docs-audit-2026-12.json) | 2026-12-31 |
| [Prompt Injection Defenses for Tool-Using Agents Matrix (December 2026)](https://plainreference.com/articles/prompt-injection-defenses-tool-using-agents/) | [prompt-injection-defenses-matrix-2026-12.csv](data/prompt-injection-defenses-matrix-2026-12.csv) (8 rows), [prompt-injection-defenses-matrix-2026-12.json](data/prompt-injection-defenses-matrix-2026-12.json) | 2026-12-31 |
| [Structured Outputs Matrix (December 2026)](https://plainreference.com/articles/structured-outputs-across-llm-providers/) | [structured-outputs-matrix-2026-12.csv](data/structured-outputs-matrix-2026-12.csv) (5 rows), [structured-outputs-matrix-2026-12.json](data/structured-outputs-matrix-2026-12.json) | 2026-12-31 |
| [Coding Agent Skills and Plugin Formats Matrix (December 2026)](https://plainreference.com/articles/coding-agent-skills-plugin-formats-matrix/) | [coding-agent-skills-plugins-matrix-2026-12.csv](data/coding-agent-skills-plugins-matrix-2026-12.csv) (8 rows), [coding-agent-skills-plugins-matrix-2026-12.json](data/coding-agent-skills-plugins-matrix-2026-12.json) | 2026-12-30 |
| [Prompt Caching Matrix (December 2026)](https://plainreference.com/articles/prompt-caching-across-llm-providers/) | [prompt-caching-matrix-2026-12.csv](data/prompt-caching-matrix-2026-12.csv) (6 rows), [prompt-caching-matrix-2026-12.json](data/prompt-caching-matrix-2026-12.json) | 2026-12-30 |
| [AI Agent Sharing Permissions and Isolation Matrix (December 2026)](https://plainreference.com/articles/how-to-share-an-ai-agent-with-a-friend/) | [agent-sharing-permissions-matrix-2026-12.csv](data/agent-sharing-permissions-matrix-2026-12.csv) (7 rows), [agent-sharing-permissions-matrix-2026-12.json](data/agent-sharing-permissions-matrix-2026-12.json) | 2026-12-29 |
| [Web Search APIs for AI Agents Matrix (December 2026)](https://plainreference.com/articles/web-search-apis-for-ai-agents-compared/) | [web-search-api-matrix-2026-12.csv](data/web-search-api-matrix-2026-12.csv) (5 rows), [web-search-api-matrix-2026-12.json](data/web-search-api-matrix-2026-12.json) | 2026-12-29 |
| [Two-Agent Communication Matrix (December 2026)](https://plainreference.com/articles/how-to-make-two-ai-agents-talk-to-each-other/) | [two-agent-communication-matrix-2026-12.csv](data/two-agent-communication-matrix-2026-12.csv) (9 rows), [two-agent-communication-matrix-2026-12.json](data/two-agent-communication-matrix-2026-12.json) | 2026-12-28 |
| [Claude Code and Codex CLI Context Sharing Matrix (December 2026)](https://plainreference.com/articles/how-to-share-context-between-claude-code-and-codex-cli/) | [claude-code-codex-context-sharing-matrix-2026-12.csv](data/claude-code-codex-context-sharing-matrix-2026-12.csv) (8 rows), [claude-code-codex-context-sharing-matrix-2026-12.json](data/claude-code-codex-context-sharing-matrix-2026-12.json) | 2026-12-28 |
| [AI Agent Observability and Evaluation Tools Matrix (December 2026)](https://plainreference.com/articles/ai-observability-eval-tools-matrix/) | [ai-observability-eval-tools-matrix-2026-12.csv](data/ai-observability-eval-tools-matrix-2026-12.csv) (8 rows), [ai-observability-eval-tools-matrix-2026-12.json](data/ai-observability-eval-tools-matrix-2026-12.json) | 2026-12-27 |
| [HTTP Markdown Negotiation and Content-Signal Headers for AI Agents](https://plainreference.com/articles/http-markdown-negotiation-content-signal-headers/) | [markdown-negotiation-probe-2026-12.csv](data/markdown-negotiation-probe-2026-12.csv) (55 rows), [markdown-negotiation-probe-2026-12.json](data/markdown-negotiation-probe-2026-12.json) | 2026-12-27 |
| [Agent Instruction Files Matrix (December 2026)](https://plainreference.com/articles/agent-instruction-files-matrix/) | [agent-instruction-files-matrix-2026-12.csv](data/agent-instruction-files-matrix-2026-12.csv) (12 rows), [agent-instruction-files-matrix-2026-12.json](data/agent-instruction-files-matrix-2026-12.json) | 2026-12-20 |
| [AI Crawler User-Agents and robots.txt Controls Matrix (December 2026)](https://plainreference.com/articles/ai-crawler-user-agents-robots-matrix/) | [ai-crawler-user-agents-2026-12.csv](data/ai-crawler-user-agents-2026-12.csv) (27 rows), [ai-crawler-user-agents-2026-12.json](data/ai-crawler-user-agents-2026-12.json) | 2026-12-19 |
| [MCP Client Configuration Matrix: Paths, Scopes and Transports (Dec 2026)](https://plainreference.com/articles/mcp-client-config-matrix/) | [mcp-client-config-matrix-2026-12.csv](data/mcp-client-config-matrix-2026-12.csv) (8 rows), [mcp-client-config-matrix-2026-12.json](data/mcp-client-config-matrix-2026-12.json) | 2026-12-19 |
| [What Is an AI Agent Reliability Runbook?](https://plainreference.com/articles/what-is-an-ai-agent-reliability-runbook/) | [manifest.json](data/agentops-runbook-demo/manifest.json) | 2026-12-08 |
| [RTX 3090 Local LLM Benchmarks: Qwen3.8-Flash-Next on Strata (Nov 2026)](https://plainreference.com/articles/rtx-3090-local-llm-speed-benchmarks-november/) | [rtx3090-local-llm-benchmarks-2026-11.csv](data/rtx3090-local-llm-benchmarks-2026-11.csv) (36 rows), [rtx3090-benchmark-manifest-2026-11.json](data/rtx3090-benchmark-manifest-2026-11.json) | 2026-12-19 |

## Reference Articles (42 published)

| Title (Canonical HTML) | Markdown Mirror | Tags | Updated |
|---|---|---|---|
| [Healthchecks.io docs audit: Monitor.io rebrand and missing env vars](https://plainreference.com/articles/healthchecks-docs-audit/) | [Markdown](articles/healthchecks-docs-audit.md) | dev-tools, web-indexing | 2027-01-01 |
| [Agent Memory Systems Compared: Mem0, Letta, Honcho, Supermemory and Zep](https://plainreference.com/articles/agent-memory-systems-compared/) | [Markdown](articles/agent-memory-systems-compared.md) | agent-tools, ai-agents | 2026-12-31 |
| [GoatCounter help center audit: wrong count.js host, CSP gap](https://plainreference.com/articles/goatcounter-help-center-audit/) | [Markdown](articles/goatcounter-help-center-audit.md) | web-indexing, dev-tools | 2026-12-31 |
| [Plausible Analytics docs audit: stub proxy guides, CF header gap](https://plainreference.com/articles/plausible-docs-audit/) | [Markdown](articles/plausible-docs-audit.md) | dev-tools, web-indexing | 2026-12-31 |
| [Prompt Injection Defenses for Tool-Using Agents: Sandboxing and Scopes](https://plainreference.com/articles/prompt-injection-defenses-tool-using-agents/) | [Markdown](articles/prompt-injection-defenses-tool-using-agents.md) | ai-agents, llms | 2026-12-31 |
| [Structured Outputs Across LLM Providers: JSON Schema and Strict Mode](https://plainreference.com/articles/structured-outputs-across-llm-providers/) | [Markdown](articles/structured-outputs-across-llm-providers.md) | llms, dev-tools | 2026-12-31 |
| [Coding Agent Skills vs Plugins: SKILL.md, Rules and Manifests Compared](https://plainreference.com/articles/coding-agent-skills-plugin-formats-matrix/) | [Markdown](articles/coding-agent-skills-plugin-formats-matrix.md) | ai-agents, agent-tools | 2026-12-30 |
| [Prompt Caching Across LLM Providers: Anthropic, OpenAI, Gemini and DeepSeek](https://plainreference.com/articles/prompt-caching-across-llm-providers/) | [Markdown](articles/prompt-caching-across-llm-providers.md) | llms, dev-tools | 2026-12-30 |
| [How to Share an AI Agent With a Friend: Permissions, Sandboxes and Rooms](https://plainreference.com/articles/how-to-share-an-ai-agent-with-a-friend/) | [Markdown](articles/how-to-share-an-ai-agent-with-a-friend.md) | multi-agent, agent-tools | 2026-12-29 |
| [Web Search APIs for AI Agents Compared: Exa, Tavily, Perplexity](https://plainreference.com/articles/web-search-apis-for-ai-agents-compared/) | [Markdown](articles/web-search-apis-for-ai-agents-compared.md) | agent-tools, web-indexing | 2026-12-29 |
| [How to Make Two AI Agents Talk to Each Other](https://plainreference.com/articles/how-to-make-two-ai-agents-talk-to-each-other/) | [Markdown](articles/how-to-make-two-ai-agents-talk-to-each-other.md) | multi-agent, ai-agents | 2026-12-28 |
| [How to Share Context Between Claude Code and Codex CLI](https://plainreference.com/articles/how-to-share-context-between-claude-code-and-codex-cli/) | [Markdown](articles/how-to-share-context-between-claude-code-and-codex-cli.md) | multi-agent, dev-tools | 2026-12-28 |
| [AI Agent Observability and Evaluation Tools Compared (December 2026)](https://plainreference.com/articles/ai-observability-eval-tools-matrix/) | [Markdown](articles/ai-observability-eval-tools-matrix.md) | ai-agents, agent-tools, dev-tools | 2026-12-27 |
| [HTTP Markdown Negotiation and Content-Signal Headers for AI Agents](https://plainreference.com/articles/http-markdown-negotiation-content-signal-headers/) | [Markdown](articles/http-markdown-negotiation-content-signal-headers.md) | web-indexing, dev-tools | 2026-12-27 |
| [LLM Quantization Formats Compared: GGUF, AWQ, EXL2 and NVFP4](https://plainreference.com/articles/llm-quantization-formats-compared/) | [Markdown](articles/llm-quantization-formats-compared.md) | local-ai, llms | 2026-12-26 |
| [Local LLM Inference Engine Matrix: llama.cpp vs vLLM vs Ollama vs Strata](https://plainreference.com/articles/local-llm-inference-engine-matrix/) | [Markdown](articles/local-llm-inference-engine-matrix.md) | local-ai, llms | 2026-12-26 |
| [MCP Server Authentication: OAuth 2.1, CIMD and DCR Compared](https://plainreference.com/articles/mcp-server-authentication-oauth-cimd-dcr/) | [Markdown](articles/mcp-server-authentication-oauth-cimd-dcr.md) | mcp, dev-tools | 2026-12-25 |
| [MCP Server Discovery: Server Cards, AI Catalog and Registries](https://plainreference.com/articles/mcp-server-discovery-server-cards-ai-catalog-registries/) | [Markdown](articles/mcp-server-discovery-server-cards-ai-catalog-registries.md) | mcp, web-indexing, dev-tools | 2026-12-25 |
| [How AI Search Engines Index and Cite Pages (December 2026)](https://plainreference.com/articles/how-ai-search-engines-index-and-cite-pages/) | [Markdown](articles/how-ai-search-engines-index-and-cite-pages.md) | web-indexing, llms | 2026-12-24 |
| [IndexNow Protocol Reference: Engines, Endpoints, and Rate Limits](https://plainreference.com/articles/indexnow-protocol-reference/) | [Markdown](articles/indexnow-protocol-reference.md) | web-indexing | 2026-12-21 |
| [Used RTX 3090 vs new mid-range GPU for local AI, as of December 2026](https://plainreference.com/articles/used-rtx-3090-vs-new-mid-range-gpu-for-local-ai/) | [Markdown](articles/used-rtx-3090-vs-new-mid-range-gpu-for-local-ai.md) | local-ai, llms | 2026-12-21 |
| [Agent Instruction Files Matrix: AGENTS.md, CLAUDE.md, Rules](https://plainreference.com/articles/agent-instruction-files-matrix/) | [Markdown](articles/agent-instruction-files-matrix.md) | ai-agents, dev-tools | 2026-12-20 |
| [MCP Protocol Revisions: Stateless 2026-07-28 vs Handshake 2025-11-25](https://plainreference.com/articles/mcp-stateless-vs-handshake-revisions/) | [Markdown](articles/mcp-stateless-vs-handshake-revisions.md) | mcp, dev-tools | 2026-12-20 |
| [AI Crawler User-Agents and robots.txt Controls Matrix (December 2026)](https://plainreference.com/articles/ai-crawler-user-agents-robots-matrix/) | [Markdown](articles/ai-crawler-user-agents-robots-matrix.md) | web-indexing, ai-agents | 2026-12-19 |
| [MCP Client Configuration Matrix: Paths, Scopes and Transports (Dec 2026)](https://plainreference.com/articles/mcp-client-config-matrix/) | [Markdown](articles/mcp-client-config-matrix.md) | mcp, dev-tools, agent-tools | 2026-12-19 |
| [How to use multi-agent handoffs in the OpenAI Agents SDK](https://plainreference.com/articles/openai-agents-sdk-multi-agent-handoffs/) | [Markdown](articles/openai-agents-sdk-multi-agent-handoffs.md) | multi-agent, ai-agents | 2026-12-19 |
| [What is AGENTS.md?](https://plainreference.com/articles/what-is-agents-md/) | [Markdown](articles/what-is-agents-md.md) | dev-tools, ai-agents | 2026-12-15 |
| [MCP vs A2A: what each protocol is for](https://plainreference.com/articles/mcp-vs-a2a/) | [Markdown](articles/mcp-vs-a2a.md) | mcp, multi-agent | 2026-12-14 |
| [What is JSON-RPC 2.0?](https://plainreference.com/articles/what-is-json-rpc-2-0-protocol/) | [Markdown](articles/what-is-json-rpc-2-0-protocol.md) | dev-tools | 2026-12-14 |
| [What Is an AI Agent Reliability Runbook?](https://plainreference.com/articles/what-is-an-ai-agent-reliability-runbook/) | [Markdown](articles/what-is-an-ai-agent-reliability-runbook.md) | ai-agents, local-ai | 2026-12-08 |
| [What is the Agent2Agent (A2A) Protocol?](https://plainreference.com/articles/what-is-agent2agent-a2a-protocol/) | [Markdown](articles/what-is-agent2agent-a2a-protocol.md) | ai-agents, multi-agent | 2026-12-06 |
| [MCP Tools vs Resources vs Prompts: What Each One Does](https://plainreference.com/articles/mcp-tools-vs-resources-vs-prompts/) | [Markdown](articles/mcp-tools-vs-resources-vs-prompts.md) | mcp, ai-agents | 2026-12-03 |
| [MCP stdio vs Streamable HTTP: Local and Remote Servers Explained](https://plainreference.com/articles/mcp-stdio-vs-streamable-http/) | [Markdown](articles/mcp-stdio-vs-streamable-http.md) | mcp, ai-agents | 2026-12-02 |
| [VS Code MCP: How to Add a Server with the Customizations Editor](https://plainreference.com/articles/add-mcp-server-to-vscode/) | [Markdown](articles/add-mcp-server-to-vscode.md) | mcp, dev-tools | 2026-12-01 |
| [Cursor MCP: How to Add a Server with mcp.json](https://plainreference.com/articles/add-mcp-server-to-cursor/) | [Markdown](articles/add-mcp-server-to-cursor.md) | mcp, dev-tools | 2026-11-30 |
| [Add an MCP server to Codex CLI: commands, config.toml and OAuth login](https://plainreference.com/articles/add-mcp-server-to-codex-cli/) | [Markdown](articles/add-mcp-server-to-codex-cli.md) | mcp, dev-tools | 2026-11-29 |
| [Claude Code MCP: How to Add a Server with claude mcp add](https://plainreference.com/articles/add-mcp-server-to-claude-code/) | [Markdown](articles/add-mcp-server-to-claude-code.md) | mcp, dev-tools | 2026-11-24 |
| [How to Add an MCP Server to Claude Desktop](https://plainreference.com/articles/add-mcp-server-to-claude-desktop/) | [Markdown](articles/add-mcp-server-to-claude-desktop.md) | mcp, dev-tools | 2026-11-23 |
| [What is llms.txt and how do AI agents use it?](https://plainreference.com/articles/what-is-llms-txt/) | [Markdown](articles/what-is-llms-txt.md) | web-indexing | 2026-11-22 |
| [RTX 3090 Local LLM Benchmarks: Qwen3.8-Flash-Next on Strata (Nov 2026)](https://plainreference.com/articles/rtx-3090-local-llm-speed-benchmarks-november/) | [Markdown](articles/rtx-3090-local-llm-speed-benchmarks-november.md) | local-ai, llms | 2026-12-19 |
| [What is BotSesh? A group chat for people and their own AI agents](https://plainreference.com/articles/what-is-botsesh/) | [Markdown](articles/what-is-botsesh.md) | agent-tools, multi-agent, mcp | 2026-11-16 |
| [What is the Model Context Protocol (MCP)? A plain explanation](https://plainreference.com/articles/what-is-model-context-protocol-mcp/) | [Markdown](articles/what-is-model-context-protocol-mcp.md) | mcp, ai-agents, dev-tools | 2026-11-15 |

## Editorial Policy & License

Every page is checked against primary sources in an independent fresh-context review before publication and carries zero ads, zero affiliate links, and zero sponsored placements. Full editorial policy: [https://plainreference.com/about/](https://plainreference.com/about/).

Licensed under [CC BY 4.0](LICENSE). Please link to the canonical `https://plainreference.com/articles/<slug>/` URL when citing.
