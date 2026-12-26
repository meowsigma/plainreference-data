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
| [Agent Instruction Files Matrix (December 2026)](https://plainreference.com/articles/agent-instruction-files-matrix/) | [agent-instruction-files-matrix-2026-12.csv](data/agent-instruction-files-matrix-2026-12.csv) (12 rows), [agent-instruction-files-matrix-2026-12.json](data/agent-instruction-files-matrix-2026-12.json) | 2026-12-20 |
| [AI Crawler User-Agents and robots.txt Controls Matrix (December 2026)](https://plainreference.com/articles/ai-crawler-user-agents-robots-matrix/) | [ai-crawler-user-agents-2026-12.csv](data/ai-crawler-user-agents-2026-12.csv) (27 rows), [ai-crawler-user-agents-2026-12.json](data/ai-crawler-user-agents-2026-12.json) | 2026-12-19 |
| [MCP Client Configuration Matrix: Paths, Scopes and Transports (Dec 2026)](https://plainreference.com/articles/mcp-client-config-matrix/) | [mcp-client-config-matrix-2026-12.csv](data/mcp-client-config-matrix-2026-12.csv) (8 rows), [mcp-client-config-matrix-2026-12.json](data/mcp-client-config-matrix-2026-12.json) | 2026-12-19 |
| [What Is an AI Agent Reliability Runbook?](https://plainreference.com/articles/what-is-an-ai-agent-reliability-runbook/) | [manifest.json](data/agentops-runbook-demo/manifest.json) | 2026-12-08 |
| [RTX 3090 Local LLM Benchmarks: Qwen3.8-Flash-Next on Strata (Nov 2026)](https://plainreference.com/articles/rtx-3090-local-llm-speed-benchmarks-november/) | [rtx3090-local-llm-benchmarks-2026-11.csv](data/rtx3090-local-llm-benchmarks-2026-11.csv) (36 rows), [rtx3090-benchmark-manifest-2026-11.json](data/rtx3090-benchmark-manifest-2026-11.json) | 2026-12-19 |

## Reference Articles (28 published)

| Title (Canonical HTML) | Markdown Mirror | Tags | Updated |
|---|---|---|---|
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
