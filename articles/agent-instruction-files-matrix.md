# Agent Instruction Files Matrix: AGENTS.md, CLAUDE.md, Rules

> Side-by-side AGENTS.md, CLAUDE.md, global paths, scoped rules frontmatter, and precedence limits for 12 coding agents as of December 2026 (CSV/JSON).

Published: 2026-12-20
Fact-checked against sources: 2026-12-20
Tags: ai-agents, dev-tools
Canonical: https://plainreference.com/articles/agent-instruction-files-matrix/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

AI coding agents do not load repository instructions through one uniform file layout. As of December 2026, most of the 12 harnesses documented below read [AGENTS.md](https://plainreference.com/articles/what-is-agents-md/) natively or via a built-in plugin, while Gemini CLI requires a configuration key (`context.fileName`) and Aider requires explicit file selection (`read: AGENTS.md`, `--read`, or `/read`). Beyond the root file, agents diverge sharply on global paths, scoped rules directories, YAML frontmatter keys, nested directory discovery, precedence rules, and byte or token limits.

The full 12-tool matrix is downloadable as [CSV](https://plainreference.com/data/agent-instruction-files-matrix-2026-12.csv) and [JSON](https://plainreference.com/data/agent-instruction-files-matrix-2026-12.json) and indexed in [PlainReference Datasets](https://plainreference.com/datasets/). Every row was checked against the live official documentation URLs in Sources on December 19, 2026.

## AGENTS.md standardization status

OpenAI released `AGENTS.md` in August 2025 as an MIT-licensed convention for repository-level agent instructions. On December 9, 2025, OpenAI contributed `AGENTS.md` to the Linux Foundation's Agentic AI Foundation (AAIF) alongside Anthropic's Model Context Protocol (MCP) and Block's goose. Platinum members of the AAIF include AWS, Anthropic, Block, Bloomberg, Cloudflare, Google, Microsoft, and OpenAI.

Both the official `agents.md` site and the December 9, 2025 Linux Foundation press release state adoption across more than 60,000 open-source projects. The specification stays deliberately minimal: plain Markdown with no required frontmatter, where the closest `AGENTS.md` to the edited file takes priority and explicit user prompts override repository instructions. Unlike [MCP client configuration files](https://plainreference.com/articles/mcp-client-config-matrix/), which wire up external tool servers, instruction files tell the coding agent about repository conventions, commands, and constraints.

## Project, global, and AGENTS.md support matrix

The table below compares project-level instruction files, global user paths, native `AGENTS.md` status, and cross-tool or legacy fallbacks across 12 coding agents as of December 2026.

| Tool | Project files | Global files | `AGENTS.md` support | Cross-tool and legacy fallbacks |
|---|---|---|---|---|
| OpenAI Codex CLI | `AGENTS.md`, `AGENTS.override.md` | `~/.codex/AGENTS.md`, `~/.codex/AGENTS.override.md` (respects `CODEX_HOME`) | Primary native | Custom filenames via `project_doc_fallback_filenames` in `~/.codex/config.toml` |
| Claude Code | `CLAUDE.md`, `.claude/CLAUDE.md`, `CLAUDE.local.md` | `~/.claude/CLAUDE.md`, `~/.claude/rules/*.md` (respects `CLAUDE_CONFIG_DIR`) | Native since v2.1.277 via built-in plugin (`cc-plugin-agents-md@builtin`; named `agents-md@builtin` before v2.1.285; default `claude-md-or-agents-md`; also `claude-md-and-agents-md`, `claude-md`, `managed-only`) | Reads `AGENTS.md` and `.claude/AGENTS.md` when no `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` exists in CWD or above; ignores `AGENTS.local.md`, `AGENTS.override.md`, and `.agents/` |
| Cursor / Grok Build | `AGENTS.md`, `.cursor/rules/*.mdc` (Agents Window), `.grok/rules/*.md` (TUI) | User Rules in Customize -> Rules (Agents Window); `~/.grok/` (TUI) | Native (root and nested subdirectories) | TUI reads `Agents.md`, `AGENT.md`, `CLAUDE.md`, `Claude.md`, `CLAUDE.local.md`, flat `.claude/rules/*.md`, flat `.cursor/rules/*.{md,mdc}`; live docs no longer document `.cursorrules` |
| GitHub Copilot (VS Code & CLI) | `.github/copilot-instructions.md` | `~/.copilot/copilot-instructions.md`, `~/.copilot/instructions/**/*.instructions.md` (`COPILOT_HOME` overrides); VS Code Local profile instructions | Native across Cloud Agent, Code Review, CLI, VS Code (`chat.useAgentsMdFile` default `true`) | Cloud Agent, Code Review, and CLI read `CLAUDE.md` and `GEMINI.md`; VS Code Local reads `CLAUDE.md`, `.claude/CLAUDE.md`, `~/.claude/CLAUDE.md`, `CLAUDE.local.md` (`chat.useClaudeMdFile` default `true`), and `.claude/rules` (`paths:`) |
| Gemini CLI | `GEMINI.md` | `~/.gemini/GEMINI.md` | Configurable via `context.fileName` (for example `["AGENTS.md", "GEMINI.md"]`) in `settings.json` (default `GEMINI.md`) | Custom filenames via `context.fileName` in `settings.json` |
| Google Antigravity | `AGENTS.md`, `GEMINI.md`, `.agents/AGENTS.md`, `.agents/GEMINI.md` | `~/.gemini/{AGENTS,GEMINI}.md`, `~/.gemini/config/{AGENTS,GEMINI}.md`, `~/.gemini/config/rules/*.md` | Primary native alongside `GEMINI.md` | `GEMINI.md`, `.agents/GEMINI.md`, legacy `.agent/rules/*.md` |
| Windsurf / Devin (Cognition) | `AGENTS.md`, `AGENTS.local.md`, `AGENT.md`, `.devin/rules/*.md`, `.devin/global_rules.md` | `~/.config/devin/AGENTS.md`, `~/.devin/rules/*.md`, `~/.devin/global_rules.md`, `~/.claude/CLAUDE.md` | Primary native (toggleable via `read_config_from.agents_standard`) | Legacy `.windsurf/rules/*.md`, `.windsurf/global_rules.md`, `.windsurfrules`; `CLAUDE.md`, `.claude/`, `.cursor/rules/*.{md,mdc}` |
| Cline | `.clinerules/`, `.cline/rules/`, `AGENTS.md` | `~/.cline/rules`, `~/Documents/Cline/Rules`, `~/Cline/Rules`, `~/.agents/AGENTS.md` | Native (root and `~/.agents/AGENTS.md`) | Auto-detects `.cursorrules` and `.windsurfrules` |
| Roo Code | `.roo/rules/`, `.roo/rules-{modeSlug}/` | `~/.roo/rules/`, `~/.roo/rules-{modeSlug}/` | Native (`AGENTS.md`, fallback `AGENT.md` at workspace root; toggle `roo-cline.useAgentRules` default `true`) | Legacy `.roorules` and `.roorules-{modeSlug}`; `AGENT.md` fallback |
| OpenCode | `AGENTS.md` | `~/.config/opencode/AGENTS.md` (falls back to `~/.claude/CLAUDE.md`) | Primary native | `CLAUDE.md` fallback per directory and `~/.claude/CLAUDE.md` (disable with `OPENCODE_DISABLE_CLAUDE_CODE_PROMPT=1` or `OPENCODE_DISABLE_CLAUDE_CODE=1`) |
| Zed | First-matching file among `.rules`, `.cursorrules`, `.windsurfrules`, `.clinerules`, `.github/copilot-instructions.md`, `AGENT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` | `~/.config/zed/AGENTS.md` (`%APPDATA%\Zed\AGENTS.md` on Windows) | Primary native (personal and project compatibility list) | `.rules`, `.cursorrules`, `.windsurfrules`, `.clinerules`, `.github/copilot-instructions.md`, `AGENT.md`, `CLAUDE.md`, `GEMINI.md` |
| Aider | None auto-loaded (convention `CONVENTIONS.md`) | Configured via `.aider.conf.yml` | Manual/config only (`read: AGENTS.md` in `.aider.conf.yml`, `--read AGENTS.md`, or `/read AGENTS.md`) | Any explicit file passed via `read:`, `--read`, or `/read` |

## Scoped rules directories and YAML frontmatter keys

While root `AGENTS.md` stays frontmatter-free, path-scoped or trigger-scoped rule directories use incompatible file extensions, folder nesting behavior, and YAML frontmatter schemas across vendors. A rule written for one client's directory generally cannot be symlinked directly into another client's rules folder without adjusting its frontmatter keys.

| Tool | Scoped rules directory | Nesting behavior | Supported YAML frontmatter |
|---|---|---|---|
| Claude Code | `.claude/rules/**/*.md` | Recursive | `paths:` (list or comma-separated string; only frontmatter key read) |
| Cursor / Grok Build | `.cursor/rules/*.mdc` (Agents Window); `.grok/rules/*.md` (TUI) | `.md` ignored in Agents Window, loaded flat in TUI | `alwaysApply`, `description`, `globs` (comma-separated) |
| GitHub Copilot (VS Code & CLI) | `.github/instructions/**/*.instructions.md` | Recursive | `name`, `description`, `applyTo` (comma-separated globs), `excludeAgent` (Copilot CLI also ignores `excludeAgent: "cloud-agent"`) |
| Google Antigravity | `.agents/rules/*.md` (legacy `.agent/rules/*.md`) | Flat scan (nested dirs require `.agents/rules.json`) | Required `trigger:` (`always_on`, `model_decision`, `glob`, `manual`), `description`, `globs:` (or `glob:`) |
| Windsurf / Devin (Cognition) | `.devin/rules/*.md` and legacy `.windsurf/rules/*.md` | Directory scan | `trigger:` (`always_on`, `glob`, `model_decision`, `manual`; CLI also lists `agent`), `globs:`, `description` |
| Cline | `.clinerules/*.md`, `.cline/rules/*.md` | Workspace root directories | `paths:` array of globs (fails open on YAML parse error) |
| Roo Code | `.roo/rules-{modeSlug}/` (for example `.roo/rules-code/`) | Mode-scoped directories | None (no YAML glob frontmatter) |
| OpenCode | None built-in (`instructions` array in `opencode.jsonc`) | Globs, local files, and HTTP(S) URLs | None |
| OpenAI Codex CLI | None (nested `AGENTS.md` / `AGENTS.override.md`) | Walks Git root to CWD | None |
| Gemini CLI | None built-in (`@file.md` imports and nested `GEMINI.md`) | Imports up to 5 levels | None |
| Zed | Replaced by Skills in Zed v1.4.0 (`~/.agents/skills/`) | Not applicable to scoped rules | None (Skills replaced scoped rules in Zed v1.4.0) |
| Aider | None built-in | Manual read-only list | None |

Notice the three separate names used for glob matching alone: `paths:` in Claude Code and Cline, `globs:` in Cursor / Grok Build, Devin, and Google Antigravity (which also accepts singular `glob:`), and `applyTo:` in GitHub Copilot. Meanwhile, Antigravity requires `trigger:`, whereas Claude Code ignores every frontmatter key except `paths:`.

## Precedence, nested discovery, and documented limits

Harnesses also differ in how they walk directory trees, combine conflicting files, and enforce size, depth, or timeout budgets.

| Tool | Nested discovery | Precedence and merge order | Documented limits |
|---|---|---|---|
| OpenAI Codex CLI | Walks Git root down to CWD; max 1 file per dir | Root-to-CWD concatenation (deeper wins); per dir `AGENTS.override.md` > `AGENTS.md` > `project_doc_fallback_filenames` | `project_doc_max_bytes` default 32 KiB combined; skips empty files |
| Claude Code | Ancestors at launch; subdirectories lazy on read/write/edit | Concatenated Managed policy -> User -> Project (`CLAUDE.md` before `CLAUDE.local.md` per dir; `CLAUDE.md` before `AGENTS.md` in `claude-md-and-agents-md`) | `@path` import max depth 4 hops; skips `CLAUDE.md` over 4 MiB; on-demand subdir/path-scoped rules capped at 40,000 chars (200K context) or 150,000-200,000 chars (1M context); auto-memory `MEMORY.md` 200 lines / 25 KB |
| Cursor / Grok Build | Root and nested subdirectories | Agents Window: Team Rules -> Project Rules -> User Rules (earlier wins); TUI: deeper files take precedence | TUI docs state no size cap (loaded in full) |
| GitHub Copilot (VS Code & CLI) | Copilot/CLI: root, CWD, intermediate dirs, worked-file paths; VS Code Local nested `AGENTS.md` requires `chat.useNestedAgentsMdFiles` (experimental, default `false`) | Combined; docs state no general precedence order between files | Not specified in official docs |
| Gemini CLI | Global -> workspace and parent dirs (up to `context.memoryBoundaryMarkers`) -> JIT scan on accessed dir and ancestors | Concatenated Global -> Workspace/parents -> JIT | `@file.md` import max depth 5 levels; `context.discoveryMaxDirs` default 200 |
| Google Antigravity | Workspace and parent folders up to repo root; does not search subfolders below workspace | Cumulative | 24,000 bytes (24 KB) per-file truncation after `@[label](path)` inline expansion; 20,000-token aggregate budget across active global and `always_on` rules |
| Windsurf / Devin (Cognition) | Root at session start; subdirectories lazy when accessed | `.devin/` preferred over `.windsurf/` (`global_rules.md` only loads `.devin/` if both exist; `rules/*.md` in both load); global and project combined | Not specified in current redirected Devin docs |
| Cline | Workspace root directories | Combined; workspace rules take precedence over global rules | Not specified |
| Roo Code | Workspace root only for `AGENTS.md` | Global then workspace (workspace wins); mode-specific before general; `AGENTS.md` loads after mode-specific and `.rooignore` and before generic rules; directory rules beat legacy `.roorules` | Symlink resolution max depth 5 |
| OpenCode | Upward from workspace to home (stops at project root if outside home) plus lazy downward on read/list | Global -> workspace upward (nearest-first); `AGENTS.md` beats `CLAUDE.md` per dir; `instructions` loads after `AGENTS.md` | 5-second timeout for remote HTTP(S) instruction URLs |
| Zed | Project root only (first matching file) | First matching file in the 9-file list wins (a stale `.cursorrules` shadows `AGENTS.md`); project overrides personal `AGENTS.md` | Not specified |
| Aider | No automatic discovery | Explicit read-only context list | Not specified |

## Vendor rebrands and documentation redirects

Several widely linked instruction-file URLs changed during 2025 and 2026:

- **Cursor to Grok Build.** Cursor's blog announces that Cursor was acquired by SpaceX and is now Grok Build, and `cursor.com/docs/context/rules` redirects via HTTP 308 to `docs.grok.com/build/agents-window/rules`. Agents Window still reads `.cursor/rules/*.mdc` alongside `AGENTS.md`, while the Terminal UI uses `.grok/rules/*.md` and also checks flat `.cursor/rules/*.{md,mdc}` and `.claude/rules/*.md`. Live docs no longer document `.cursorrules`.
- **Windsurf to Devin (Cognition).** `docs.windsurf.com/windsurf/cascade/memories` and `/agents-md` redirect to `docs.devin.ai/desktop/devin-local/customizations`. Devin Local and Devin CLI still read legacy `.windsurf/rules/*.md`, `.windsurf/global_rules.md`, and `.windsurfrules`, with `.devin/` preferred when both exist. The redirected docs no longer specify a character or byte cap.
- **Zed scoped rules to Skills.** Zed replaced scoped rules with Skills in Zed v1.4.0 (`~/.agents/skills/`), leaving the 9-file root instruction compatibility list and `~/.config/zed/AGENTS.md` as the primary instruction-file mechanism.
- **Claude Code built-in `AGENTS.md` plugin.** Starting in v2.1.277, Claude Code ships a built-in plugin for native `AGENTS.md` loading (`cc-plugin-agents-md@builtin`; named `agents-md@builtin` before v2.1.285). Its default mode (`claude-md-or-agents-md`) loads `AGENTS.md` only when no `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` exists in the current directory or above it.

## Cross-agent compatibility pitfalls

1. **A stale legacy file silently shadows `AGENTS.md` in Zed.** Zed picks only the first matching file from `.rules`, `.cursorrules`, `.windsurfrules`, `.clinerules`, `.github/copilot-instructions.md`, `AGENT.md`, `AGENTS.md`, `CLAUDE.md`, and `GEMINI.md`. Because `.cursorrules`, `.windsurfrules`, `.clinerules`, `.github/copilot-instructions.md`, and `AGENT.md` all sit ahead of `AGENTS.md`, leaving any of them in the repo root prevents Zed from reading `AGENTS.md` at all.
2. **Claude Code skips `AGENTS.md` by default when any `CLAUDE.md` exists above CWD.** Under the default `claude-md-or-agents-md` mode, having any `CLAUDE.md`, `.claude/CLAUDE.md`, or `CLAUDE.local.md` in CWD or an ancestor directory suppresses `AGENTS.md` and `.claude/AGENTS.md` at session start as well as subdirectory `AGENTS.md` loading, unless the plugin is switched to `claude-md-and-agents-md`. Claude Code also ignores `AGENTS.override.md`, `AGENTS.local.md`, and `.agents/`.
3. **Nested `AGENTS.md` behavior is not uniform across GitHub Copilot surfaces.** GitHub Copilot Cloud Agent, Code Review, and CLI automatically discover root, CWD, intermediate, and worked-file `AGENTS.md` paths. VS Code Local keeps nested `AGENTS.md` discovery behind the experimental setting `chat.useNestedAgentsMdFiles` (default `false`).
4. **Hard truncation and skip limits vary by two orders of magnitude.** OpenAI Codex CLI caps combined instruction files at `project_doc_max_bytes` (32 KiB default). Google Antigravity truncates each file at 24,000 bytes (24 KB) after inline `@[label](path)` expansion and enforces a 20,000-token aggregate budget across active global and `always_on` rules. Claude Code skips a `CLAUDE.md` larger than 4 MiB and caps on-demand subdirectory and path-scoped rules at 40,000 characters (200K context) or 150,000 to 200,000 characters (1M context). By contrast, Grok Build Terminal UI docs state there is no size cap and files are loaded in full.
5. **Silent directory-scan differences break monorepo rules.** Google Antigravity does not scan subfolders below the workspace and scans `.agents/rules/*.md` flat unless `.agents/rules.json` lists nested directories. Cursor / Grok Build Agents Window ignores `.md` files inside `.cursor/rules/` and only loads `.mdc`, whereas the Terminal UI loads both extensions flat.
6. **YAML parsing and fallback toggles behave asymmetrically.** Cline fails open when a rule file's `paths:` YAML frontmatter fails to parse, meaning a malformed header can apply a rule broadly instead of rejecting it. OpenCode falls back to `CLAUDE.md` per directory and `~/.claude/CLAUDE.md` unless `OPENCODE_DISABLE_CLAUDE_CODE_PROMPT=1` or `OPENCODE_DISABLE_CLAUDE_CODE=1` is set.

## Structuring a repository for multiple coding agents

For teams working across multiple harnesses, the official vendor docs above point to a simple baseline that avoids duplicating guidance:

- Keep canonical, plain-Markdown build, test, and convention instructions in root `AGENTS.md` (and nested `AGENTS.md` files for subpackages if you use Codex CLI, Grok Build, OpenCode, or Copilot CLI). Keep combined root-to-leaf files under 24 KB to stay below both Antigravity's 24,000-byte per-file truncation and Codex CLI's 32 KiB combined default.
- Remove stale `.cursorrules`, `.windsurfrules`, `.clinerules`, and `AGENT.md` files once migrated, so Zed's first-match list reaches `AGENTS.md` and other tools do not merge obsolete rules.
- For Gemini CLI, set `context.fileName` to `["AGENTS.md", "GEMINI.md"]` in `settings.json` so it loads `AGENTS.md` without duplicating content into `GEMINI.md`.
- For Aider, add `read: AGENTS.md` to `.aider.conf.yml` (or pass `--read AGENTS.md` / `/read AGENTS.md` per session).
- For Claude Code repositories that intentionally maintain both `CLAUDE.md` and `AGENTS.md`, note that the default `claude-md-or-agents-md` mode suppresses `AGENTS.md`; either consolidate into `AGENTS.md` or switch the built-in plugin (`cc-plugin-agents-md@builtin`, or `agents-md@builtin` before v2.1.285) to `claude-md-and-agents-md`.
- Keep path-scoped rules minimal and check each harness's frontmatter key (`paths:` vs `globs:` vs `applyTo:` and required `trigger:`) before sharing rule files across directories.

## Related references

- [What is AGENTS.md?](https://plainreference.com/articles/what-is-agents-md/) — overview of the format, why it stays separate from `README.md`, and how it compares to `llms.txt`.
- [MCP Client Configuration Matrix: Paths, Scopes and Transports (Dec 2026)](https://plainreference.com/articles/mcp-client-config-matrix/) — side-by-side MCP server configuration paths, TOML/JSON keys, transports, and OAuth behavior.
- [PlainReference Datasets](https://plainreference.com/datasets/) — downloadable CSV/JSON editions and SHA-256 checksums for all published reference matrices.

## Machine-readable data

- [agent-instruction-files-matrix-2026-12.csv](https://plainreference.com/data/agent-instruction-files-matrix-2026-12.csv) (text/csv, 12 rows, 8963 bytes, sha256:abf79adf2df6841cda1ec745570a83e170eefb763d6b68cbe0543b3d7592aa91)
- [agent-instruction-files-matrix-2026-12.json](https://plainreference.com/data/agent-instruction-files-matrix-2026-12.json) (application/json, 13087 bytes, sha256:ae0e95f8629b28607ccec67eb32e23a2d69f24aeee4a53ed9d2b33a77e7e726c)

## Sources

1. [AGENTS.md official site](https://agents.md/)
2. [agentsmd/agents.md repository README](https://raw.githubusercontent.com/agentsmd/agents.md/main/README.md)
3. [agentsmd/agents.md MIT License](https://raw.githubusercontent.com/agentsmd/agents.md/main/LICENSE)
4. [Linux Foundation: Formation of the Agentic AI Foundation (AAIF)](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)
5. [OpenAI Codex docs: Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md.md)
6. [OpenAI Codex docs: Advanced configuration](https://learn.chatgpt.com/docs/config-file/config-advanced.md)
7. [Claude Code docs: Memory and CLAUDE.md](https://code.claude.com/docs/en/memory.md)
8. [Grok Build (Cursor) docs: Agents Window rules](https://docs.grok.com/build/agents-window/rules.md)
9. [Grok Build docs: Terminal UI project rules](https://docs.grok.com/build/features/project-rules.md)
10. [Cursor blog: Cursor is now Grok Build](https://cursor.com/blog)
11. [VS Code docs: Custom instructions reference](https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/reference/custom-instructions-reference.md)
12. [VS Code docs: AI settings reference](https://raw.githubusercontent.com/microsoft/vscode-docs/main/docs/agents/reference/ai-settings.md)
13. [GitHub Docs: Custom instructions support](https://docs.github.com/en/copilot/reference/custom-instructions-support)
14. [GitHub Docs: Add custom instructions to Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions)
15. [Gemini CLI docs: GEMINI.md context files](https://raw.githubusercontent.com/google-gemini/gemini-cli/main/docs/cli/gemini-md.md)
16. [Gemini CLI docs: Memory imports (memport)](https://raw.githubusercontent.com/google-gemini/gemini-cli/main/docs/reference/memport.md)
17. [Gemini CLI docs: Configuration reference](https://raw.githubusercontent.com/google-gemini/gemini-cli/main/docs/reference/configuration.md)
18. [Google Antigravity docs: Rules](https://antigravity.google/docs/rules/)
19. [Google Antigravity docs: Customization discovery](https://antigravity.google/docs/customization-discovery/)
20. [Devin Local (Windsurf) docs: Customizations](https://docs.devin.ai/desktop/devin-local/customizations.md)
21. [Devin CLI docs: Rules](https://docs.devin.ai/cli/extensibility/rules.md)
22. [Cline docs: Cline rules](https://docs.cline.bot/customization/cline-rules.md)
23. [Cline docs: Configuration](https://docs.cline.bot/getting-started/config.md)
24. [Roo Code docs: Custom instructions](https://roocodeinc.github.io/Roo-Code/features/custom-instructions/)
25. [OpenCode docs: Instructions](https://opencode.ai/docs/instructions.md)
26. [Zed docs: AI instructions](https://raw.githubusercontent.com/zed-industries/zed/main/docs/src/ai/instructions.md)
27. [Zed docs: AI rules (replaced by Skills in v1.4.0)](https://raw.githubusercontent.com/zed-industries/zed/main/docs/src/ai/rules.md)
28. [Aider docs: Conventions](https://raw.githubusercontent.com/Aider-AI/aider/main/aider/website/docs/usage/conventions.md)

## Cite this page

PlainReference. "Agent Instruction Files Matrix: AGENTS.md, CLAUDE.md, Rules." Published 2026-12-20. https://plainreference.com/articles/agent-instruction-files-matrix/
