# Coding Agent Skills vs Plugins: SKILL.md, Rules and Manifests Compared

> How Claude Code, Copilot, Codex, Grok Build, Zed, Cline and Continue load SKILL.md skills, rules and plugin manifests as of December 2026 (CSV).

Published: 2026-12-30
Fact-checked against sources: 2026-12-30
Tags: ai-agents, agent-tools
Canonical: https://plainreference.com/articles/coding-agent-skills-plugin-formats-matrix/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

A coding-agent skill is a folder containing a `SKILL.md` file: YAML frontmatter that names the skill and describes when to use it, followed by Markdown instructions and optional scripts, references and assets. A plugin packages skills together with MCP servers, hooks, agents or rules into one installable unit under a vendor's manifest file. As of December 2026, Claude Code, GitHub Copilot in VS Code, OpenAI Codex, Grok Build (the renamed Cursor), Zed, Cline and Continue read skills or their own rule formats, but the directories, frontmatter extensions and manifests differ from product to product.

## The shared SKILL.md format

Agent Skills is an open standard [defined by agentskills.io](https://agentskills.io/specification). A skill directory contains, at minimum, a `SKILL.md` file, with optional `scripts/` for executable code, `references/` for documentation and `assets/` for templates and resources.

The specification requires two frontmatter fields:

- `name`: 1 to 64 characters, lowercase letters, numbers and hyphens only; it must not start or end with a hyphen or contain consecutive hyphens, and it must match the parent directory name.
- `description`: 1 to 1,024 characters, non-empty, describing both what the skill does and when to use it.

Optional specification fields are `license`, `compatibility` (up to 500 characters), `metadata` (a map from string keys to string values) and `allowed-tools` (a space-separated string of pre-approved tools, marked experimental).

The shared loading model is progressive disclosure: an agent sees only each skill's name and description in its catalog, then loads the full body when the skill is selected. Zed, OpenAI Codex and VS Code each document that catalog-then-body behavior; VS Code adds that referenced files load only when the instructions point to them.

Vendors extend this core with their own fields, and one vendor restricts uploads to the spec's six fields. The table below summarizes what each product documents.

| Product | Required SKILL.md fields | Documented vendor extensions |
| --- | --- | --- |
| Claude Code | All fields optional; `description` recommended | `name`, `when_to_use`, `argument-hint`, `arguments`, `disable-model-invocation`, `user-invocable`, `allowed-tools`, `disallowed-tools`, `model`, `effort`, `context`, `agent`, `background`, `hooks`, `paths`, `shell`, `metadata`, `license`, `compatibility` |
| VS Code Copilot harness | `name` and `description` | `argument-hint`, `user-invocable`, `disable-model-invocation`, `context` (forked context, experimental) |
| OpenAI Codex | `name` and `description` | Optional `agents/openai.yaml` metadata; `[[skills.config]]` enable/disable entries; `skills.max_context_tokens`; `omit_skill_descriptions` |
| Grok Build, Agents Window | `name` and `description` | `paths`, `disable-model-invocation`, `icon`, `color`, `metadata`; legacy `globs` accepted as a fallback |
| Grok Build, Terminal UI | `name` and `description` optional (directory name, first body paragraph) | `when-to-use` (alias `when_to_use`), `paths`, `allowed-tools`, `argument-hint`, `user-invocable`, `disable-model-invocation`, `metadata`; accepts `model`, `effort`, `license` and `compatibility` without applying them |
| Zed | `name` and `description` | `disable-model-invocation`; docs say other Agent Skills specification fields are planned |
| Cline | Rules page documents rules, not SKILL.md skills | Rules use YAML frontmatter with `paths` for conditional activation |
| Continue | Rules page documents rules, not SKILL.md skills | Rules use Markdown or YAML with `name`, `globs`, `regex`, `description`, `alwaysApply` |

Claude Code documents a long SKILL.md field list. All fields are optional, with `description` recommended; the combined `description` and `when_to_use` text is truncated at 1,536 characters in the skill listing. Claude Code reads frontmatter only when the opening `---` is the file's first line and ignores unrecognized fields without reporting an error. Portable uploads are stricter: claude.ai uploads, the Skills API and `package_skill.py` accept only `name`, `description`, `license`, `compatibility`, `metadata` and `allowed-tools`, and an unexpected key fails packaging or upload with a hard error. Claude Code-only body features such as dynamic context injection do not work in claude.ai chat or through the API.

VS Code's Copilot harness validates names strictly: lowercase letters, numbers and hyphens only, maximum 64 characters, no slashes, colons, dots or namespace prefixes, and the name must match the parent directory. Invalid names silently fail to load, and descriptions are capped at 1,024 characters. When a skill comes from a plugin, the harness adds the plugin prefix automatically (for example `/my-plugin:test-runner`); manually adding a prefix to the `name` field makes the skill silently fail.

OpenAI Codex changed how much skill metadata appears in the initial prompt. Codex CLI 0.175.0 included each skill's name, location and description in the model's initial list; starting in 0.176.0 the default list includes only names and locations. Setting `omit_skill_descriptions = false` under `[features]` in `~/.codex/config.toml` restores descriptions. The initial list uses up to 2% of the model's context window, or 8,000 characters when the context window size is unknown, and `skills.max_context_tokens` can raise the limit to up to 10,000 tokens. Explicit invocation runs `/skills` or mentions a skill with `$` in Codex CLI and the IDE extension.

Grok Build documents two surfaces with different rules. In the Agents Window, `name` must use lowercase letters, numbers and hyphens and match the parent folder name, `description` is required, and `paths` scopes a skill to matching files; Cloud Agents warn when a `SKILL.md` cannot be read, its frontmatter does not parse, or its description is missing. In the Terminal UI, extra keys are ignored, `user-invocable` counts only the literal `true`, and `allowed-tools` neither grants nor restricts tools.

Zed requires `name` (lowercase letters, numbers and hyphens, maximum 64 characters, no leading or trailing hyphen, no consecutive hyphens) and `description` (keep it at 1,024 characters or fewer; longer descriptions still load with a warning). Invalid names fail to load and show an error in the UI. Zed recommends keeping the body under 500 lines and moving detailed material to `references/` or `scripts/`.

## Where each agent loads skills

Skill directories vary by product and, in VS Code, by the selected agent harness. The harness determines which instruction and skill files the editor reads; choosing a Claude model in a Copilot session does not switch to the Claude harness.

| Agent or harness | Project location | Personal or global location | Notes |
| --- | --- | --- | --- |
| Claude Code | `.claude/skills/<skill-name>/SKILL.md`; nested `<subdir>/.claude/skills/<skill-name>/SKILL.md` | `~/.claude/skills/<skill-name>/SKILL.md` | Plugin skills at `<plugin>/skills/<skill-name>/SKILL.md`; enterprise managed settings directory; `--add-dir` directories; claude.ai account skills sync to `~/.claude/skills/synced/` |
| VS Code, Copilot harness | `.github/skills/` | `~/.copilot/skills/` | Codex harness in VS Code also discovers workspace skills in `.github/skills/` before the first prompt |
| VS Code, Anthropic Claude harness | `.claude/skills/` | `~/.claude/skills/` | Documented harness-specific location |
| VS Code, OpenAI Codex harness | `.agents/skills/` | `~/.agents/skills/` | Native Codex discovery |
| VS Code, Local harness (deprecated, removed February 2027) | `.github/skills/`, `.claude/skills/`, `.agents/skills/` | `~/.copilot/skills/`, `~/.claude/skills/`, `~/.agents/skills/` | Local sessions read the cross-tool directories too |
| OpenAI Codex | `$CWD/.agents/skills`, `$CWD/../.agents/skills`, `$REPO_ROOT/.agents/skills` | `$HOME/.agents/skills`; `/etc/codex/skills` (admin); bundled system skills | Scans upward from the working directory to the repository root; symlinked skill folders are followed |
| Grok Build, Agents Window | `.agents/skills/`, `.cursor/skills/` | `~/.agents/skills/`, `~/.cursor/skills/` | Also loads `.claude/skills/`, `.codex/skills/`, `~/.claude/skills/` and `~/.codex/skills/` for compatibility |
| Grok Build, Terminal UI | `./.grok/skills/`, walked up to the repository root | `~/.grok/skills/`, `~/.agents/skills/` | Enabled plugins' `skills/` directories; extra paths in `[skills] paths` in `~/.grok/config.toml` |
| Zed | `<worktree>/.agents/skills/` | `~/.agents/skills/` | Flat layout only; nested folders are not discovered |
| Cline | `.clinerules/` or `.cline/rules/` (rules, not skills) | `~/Documents/Cline/Rules` on macOS and Linux; `Documents\Cline\Rules` on Windows; also `~/.cline/rules`, `~/Cline/Rules` | Rules page documents rules; SKILL.md skill directories not covered |
| Continue | `.continue/rules/` at the workspace root (rules, not skills) | Rules page documents rules; user skill directory not covered | Rules files load in lexicographical order |

Several details decide which skill wins and what loads when:

- Claude Code resolves a same-named skill from enterprise, personal and project locations in that order: enterprise over personal, and personal over project. Plugin skills are namespaced as `/plugin-name:skill-name` and load alongside skills at the other locations. Nested subdirectory skills below the starting directory load only when Claude reads or edits a file there, unless the directory is added with `/add-dir` or `--add-dir`.
- VS Code's Codex harness, when workspace roots hold duplicate skill names in `.github/skills/`, gives the primary root precedence.
- OpenAI Codex does not merge two skills that share a name; both can appear in skill selectors. The CLI can disable a skill with a `[[skills.config]]` entry selecting a path or name, and when more than one entry matches, the last matching entry wins.
- Grok Build walks skill roots recursively and takes each skill's identity from the folder containing its `SKILL.md`, not from a parent category folder. Skills in nested project directories are automatically scoped to files inside that directory. `~/.agents/skills/` is the only directory the Agents Window and Terminal UI both read.
- Zed loads a project-local skill over a global skill of the same name. Project-local skills load only from trusted worktrees, and global skills in remote projects come from the remote machine's `~/.agents/skills/`, not the local machine. Zed also installs skills from the skills.sh community registry by copying a folder into `~/.agents/skills/` or `.agents/skills/`.

## Rules and instruction files beside skills

Instructions and skills serve different jobs. Zed's docs put always-on guidance (repository conventions, tone, constraints) in instructions and reusable task workflows (review checklists, release workflows, migration helpers) in skills. VS Code makes a similar split: custom instructions define coding standards and guidelines, while skills teach specialized capabilities and workflows and can include scripts, examples and resources. Both formats coexist, and the rules pages for Cline and Continue cover rule files rather than skill packages.

VS Code's instruction reference maps instruction formats by harness:

| Harness | Project instructions | Targeted instructions | Personal guidance |
| --- | --- | --- | --- |
| Copilot | `.github/copilot-instructions.md` or `AGENTS.md` | `.github/instructions/**/*.instructions.md` or nested `AGENTS.md` files | `~/.copilot/copilot-instructions.md`; `~/.copilot/instructions/**/*.instructions.md` |
| Anthropic Claude | `CLAUDE.md` or `.claude/CLAUDE.md` | Markdown files in `.claude/rules` | `~/.claude/CLAUDE.md`; `~/.claude/rules` |
| OpenAI Codex | `AGENTS.md` | `AGENTS.md` files along the path to the session's working directory | `AGENTS.md` in the Codex home directory, which defaults to `~/.codex` |
| Local (deprecated) | `.github/copilot-instructions.md`, `AGENTS.md` or `CLAUDE.md` | `.github/instructions/**/*.instructions.md` or Markdown files in `.claude/rules` | VS Code user profile instructions |

Project files such as `.github/copilot-instructions.md`, `AGENTS.md` and `CLAUDE.md` need no YAML frontmatter. An `.instructions.md` file accepts optional `name`, `description` and `applyTo` fields, where `applyTo` is one or more comma-separated glob patterns relative to the workspace root. Claude rules in `.claude/rules` use `paths` instead of `applyTo`; omitting `paths` makes a rule apply generally. VS Code states there is no precedence rule that applies across all harnesses: Copilot combines applicable instructions without a general precedence order, Codex places more specific guidance later in its root-to-working-directory chain, and Claude uses its own loading rules.

The native products document more vendor-specific detail:

- OpenAI Codex builds an instruction chain once per run. It reads `AGENTS.override.md` in the Codex home directory if present, otherwise `AGENTS.md`, using only the first non-empty file at that level. For the project scope it walks from the repository root down to the working directory, checking `AGENTS.override.md`, then `AGENTS.md`, then any names in `project_doc_fallback_filenames`, at most one file per directory. Files concatenate from the root down, so files closer to the working directory override earlier guidance. Codex skips empty files and stops at `project_doc_max_bytes`, which defaults to 32 KiB. For GitHub code review, a `## Code Review Rules` section in the closest `AGENTS.md` supplies the rules.
- Codex also reads command policy `.rules` files, documented as experimental. A `.rules` file lives under a `rules/` folder next to an active config layer, such as `~/.codex/rules/default.rules`, and uses Starlark `prefix_rule()` with a required `pattern` list, a `decision` of `allow`, `prompt` or `forbidden` (default `allow`), an optional `justification` and optional `match`/`not_match` examples. When rules conflict, the most restrictive wins: forbidden over prompt over allow. Codex scans `rules/` under every active config layer at startup; project-local rules under `<repo>/.codex/rules/` load only when the project `.codex/` layer is trusted. Approvals written in the TUI go to `~/.codex/rules/default.rules`, and `codex execpolicy check` tests rules against a command.
- Grok Build's Agents Window reads project rules from `.cursor/rules` as `.mdc` files; a plain `.md` file there is ignored because it lacks frontmatter for `description`, `globs` and `alwaysApply`. Four rule behaviors exist: always apply, apply intelligently from `description`, apply to specific files via `globs`, and apply manually by `@`-mention. Under the hood, `alwaysApply: true` includes the rule in every session; `alwaysApply: false` with `globs` auto-attaches it when a matching file is in context; `alwaysApply: false` with `description` lets the agent pull it in when relevant; and `alwaysApply: false` with neither includes it only on `@`-mention. User rules are global, Team Rules are managed from the dashboard on Team and Enterprise plans, and `AGENTS.md` is the simpler alternative. The Terminal UI reads every `*.md` in `.grok/rules/`, reads `.md` and `.mdc` in `.cursor/rules` and `.md` in `.claude/rules` for compatibility, reads `.mdc` rules except those in subfolders, and treats plain `.md` in `.cursor/rules` as read. The activation docs say `.md` and always-apply `.mdc` rules load every session in full; `.mdc` rules with `globs` or a description load as a pointer to the file, and manual ones do not load. Grok also reads the `AGENTS.md` family (`AGENTS.md`, `Agents.md`, `AGENT.md`) from the working directory to the repository root, and reads Claude Code instruction files (`CLAUDE.md`, `Claude.md`, `CLAUDE.local.md`, `.claude/rules/`) without extra setup.
- Zed supports `AGENTS.md` as the primary instruction file. Personal instructions live at `~/.config/zed/AGENTS.md` (or `%APPDATA%\Zed\AGENTS.md` on Windows). Project instructions use the first matching file in this order: `.rules`, `.cursorrules`, `.windsurfrules`, `.clinerules`, `.github/copilot-instructions.md`, `AGENT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`. Project instructions override personal `AGENTS.md` when they conflict. Rules have been replaced by Skills and Instructions: reusable on-demand rules become skills, always-on rules become personal `AGENTS.md`, and project `.rules` files remain as compatibility project instruction files.
- Cline reads rules from `.clinerules/` and `.cline/rules/`, recognizes `.cursorrules`, `.windsurfrules` and `AGENTS.md` (including `~/.agents/AGENTS.md`) from other tools, and combines workspace and global rules, with workspace rules taking precedence on conflict. Conditional rules use YAML frontmatter with a `paths` array of globs; a rule activates when any pattern matches a file in context. Rules without frontmatter are always active, `paths: []` means the rule never activates, and invalid YAML makes Cline fail open, activating the rule with raw content visible for debugging.
- Continue reads rules from `.continue/rules` at the workspace root. Markdown is recommended while YAML is still supported. Rules can set `name` (required for YAML), `globs`, `regex`, `description` and `alwaysApply`: `true` means always included; `false` means included if globs exist and match file context, or the agent pulls the rule in from its description; undefined means included if no globs exist or globs match. Rules load in lexicographical order, so numeric prefixes control order, and they are not included in autocomplete or apply requests.

## Plugin formats compared

A plugin bundles related customizations so they can be installed together. Claude Code, VS Code, Grok Build and OpenAI Codex all document plugin packages, but they read different manifests and component layouts.

| Product | Manifest and formats | Default component layout | Notes |
| --- | --- | --- | --- |
| Claude Code | `.claude-plugin/plugin.json` (optional); marketplaces use `.claude-plugin/marketplace.json` | `skills/`, `commands/`, `agents/`, `hooks/hooks.json`, MCP servers; also output styles, themes, workflows, monitors and executable components | Manifest can add inline components or relocate component folders; `commands/` is the older format that skills supersede |
| VS Code Copilot harness | Agent Plugins 1.0: root `plugin.json` with `$schema` set to `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`; Copilot `plugin.json`; Claude `.claude-plugin/plugin.json`; Legacy OpenPlugin `.plugin/plugin.json` | Agent Plugins: `skills/`, `mcp.json`, `hooks.json`; client-specific files under `com.github.copilot/` | VS Code auto-detects the format from the root manifest; Copilot format is the default when no marker is found |
| OpenAI Codex and ChatGPT | No single manifest path documented on the plugin pages reviewed; plugins distribute reusable skills and connectors through the universal plugin directory shared by ChatGPT and Codex | One or more skills; optionally registered MCP server connections, bundled MCP server configuration and presentation assets | Available in ChatGPT on web, desktop and mobile, in Codex in the ChatGPT desktop app, and through Codex CLI |
| Grok Build, Agents Window | Agent Plugins root `plugin.json`; Grok Build Plugins `.cursor-plugin/plugin.json` | Agent Plugins: `skills/`, `mcp.json`. Grok Build: `rules/`, `skills/`, `agents/`, `commands/`, `hooks/hooks.json`, `mcp.json`, `assets/`, `scripts/` | Grok Build Plugins also support a `variables` schema for user-supplied tokens |
| Grok Build, Terminal UI | Plugins from `./.grok/plugins/`, `~/.grok/plugins/`, marketplace installs under `~/.grok/plugins/marketplaces/`, `[plugins] paths` and `--plugin-dir` | Skills, agents, hooks, MCP servers and LSP servers | Marketplace sources come from `[[marketplace.sources]]` in `~/.grok/config.toml` and `~/.grok/plugins/known_marketplaces.json` |
| Zed | Git repository with `extension.toml` manifest | Languages, debuggers, themes, icon themes, snippets and MCP servers | Procedural parts are written in Rust and compiled to WebAssembly |

Claude Code's manifest is optional: without `.claude-plugin/plugin.json`, it loads components found in the standard layout, and the plugin name comes from the marketplace entry or the directory name with `--plugin-dir`. Every other plugin file sits at the plugin root, not inside `.claude-plugin/`, including `skills/`, `commands/` and `hooks/`. Install scopes are user (every project on the computer), project (everyone in the repository through committed `.claude/settings.json`) and local (one user in one repository). Installed plugins live under `~/.claude/plugins/`, and an enabled plugin is part of every session: the name and description of each skill, agent and command Claude can invoke enter the context on every turn, while full text loads only when used. Anthropic's official marketplace is added at the first interactive terminal session unless a managed policy blocks it, and plugin paths use `${CLAUDE_PLUGIN_ROOT}`.

VS Code implements the Agent Plugins open standard alongside its existing formats. Agent Plugins defines skills and MCP servers as portable component types; other capabilities use reverse-domain client extension namespaces, and VS Code reads Copilot-specific components from `com.github.copilot` while ignoring namespaces owned by other clients. A conformant package uses a root `plugin.json`, puts skills in `skills/` and MCP server configuration in `mcp.json`, without listing those folders in the manifest. Root tokens differ by format: Agent Plugins 1.0 uses `${PLUGIN_ROOT}` and `${PLUGIN_DATA}`, Claude format uses `${CLAUDE_PLUGIN_ROOT}`, and Copilot format accepts either `${PLUGIN_ROOT}` or `${CLAUDE_PLUGIN_ROOT}`. Plugins installed with GitHub Copilot CLI are discovered from `~/.copilot/installed-plugins/`. VS Code installs plugins from a Git repository or local folder, configured marketplaces (shorthand `owner/repo`, HTTPS or SCP git remotes, or a file URI), and `vscode://chat-plugin/install` deep links; the `chat.plugins.enabled` setting controls support. The Agent Plugins specification now states version 1.1.0, while VS Code's documented `$schema` identifier targets the 1.0.0 schema path.

Grok Build loads plugins in two formats identified by manifest location. Agent Plugins use `plugin.json` at the plugin root and carry skills and MCP servers. Grok Build Plugins use `.cursor-plugin/plugin.json` and carry skills, MCP servers, rules, agents, commands, hooks and variables. Grok Build does not expand the standard's `${PLUGIN_ROOT}` and `${PLUGIN_DATA}` variables in `mcp.json`; it expands `${CURSOR_PLUGIN_ROOT}` and `${CLAUDE_PLUGIN_ROOT}` in `command`, `args`, `env` values and `cwd`. Without explicit manifest paths, the parser discovers components by folder: `skills/` subdirectories containing `SKILL.md`, `rules/`, `agents/` and `commands/` files, `hooks/hooks.json`, `mcp.json`, and a root `SKILL.md` as a single-skill plugin when no `skills/` directory exists. A manifest path replaces folder discovery for that component type rather than adding to it. The Terminal UI is fully compatible with Claude Code and automatically reads Claude Code marketplaces, plugins, skills, MCPs, agents, hooks and instruction files alongside `.grok/`; plugin hooks receive `GROK_PLUGIN_ROOT` and `GROK_PLUGIN_DATA`.

OpenAI Codex and ChatGPT describe plugins at the component level. Plugins distribute reusable skills and connectors through the universal plugin directory shared by ChatGPT and Codex, and a plugin can bundle one or more skills plus registered MCP server connections, bundled MCP server configuration and presentation assets. Skills are the authoring format for reusable workflows; plugins are the distribution layer. Codex's optional `agents/openai.yaml` configures interface metadata (`display_name`, `short_description`, `icon_small`, `icon_large`, `brand_color`, `default_prompt`), invocation policy (`allow_implicit_invocation`, default true) and tool dependencies, such as an MCP server entry with a streamable HTTP URL.

Zed's extensibility uses a different layer: extensions are Git repositories with an `extension.toml` manifest, providing languages, debuggers, themes, icon themes, snippets and MCP servers and installable as dev extensions from a local folder. Zed's skills travel separately as folders under `.agents/skills/` or `~/.agents/skills/`, from repositories, the skills.sh registry, or self-contained `zed://skill` links that embed the `SKILL.md` contents so a teammate can review and save the skill without a registry or repository.

## How MCP servers sit inside plugin packages

MCP server definitions are part of the plugin package, not a separate setup step. Claude Code plugins can hold MCP servers as a component; while the plugin is enabled, its MCP servers run alongside each session, and disabling the plugin makes them unavailable. Claude-format plugins place definitions in `.mcp.json` at the plugin root with a top-level `mcpServers` object, and `${CLAUDE_PLUGIN_ROOT}` expands in `command`, `args`, `cwd`, `env`, `envFile`, `url` and `headers`. VS Code delivers plugin MCP servers with the plugin rather than forwarding them as editor-managed definitions, and Agent Plugins 1.0 packages use the portable `mcp.json` format. Grok Build uses `mcp.json` at the plugin root for both formats, and OpenAI Codex plugins can bundle registered MCP server connections and bundled MCP server configuration alongside skills.

The package layout carries security weight. VS Code warns that plugins can include hooks and MCP servers that run code on the machine, so review contents and publisher before installing, especially from community marketplaces. Claude Code notes a plugin installed from any marketplace tier can run code with the user's privileges. For server configuration paths, see the [MCP Client Configuration Matrix](https://plainreference.com/articles/mcp-client-config-matrix/).

## Choosing between instructions, skills and plugins

The practical split follows what each mechanism solves:

- Always-on project conventions and constraints belong in instruction files: `AGENTS.md` or `.github/copilot-instructions.md` for Copilot, `CLAUDE.md` and `.claude/rules` for the Claude harness, `AGENTS.md` for Codex, `.cursor/rules/*.mdc` or `AGENTS.md` for Grok Build, and `AGENTS.md` or a compatibility file such as `.cursorrules` for Zed and Cline.
- Reusable workflows that should load on demand belong in skills: a `SKILL.md` folder with a clear `description`. For multi-step procedures, keep the body concise and put scripts and detailed references in the skill directory.
- Bundles that should install together belong in plugins: skills plus MCP servers, hooks, agents or rules under one manifest.

For portability, the vendor docs point to two shared conventions. `AGENTS.md` is a cross-agent instruction format read by Copilot, Codex, Grok Build and Zed, though discovery rules differ by harness. Skills under `.agents/skills/` are read by Codex, Grok Build (both surfaces) and Zed; VS Code's Codex harness also reads `.github/skills/`. Claude Code reads `.claude/skills/`, and Grok Build reads Claude Code skill directories for compatibility. Writing skills against the Agent Skills specification's six fields avoids the unexpected-key error in claude.ai uploads and keeps Claude Code loading them without changes. Check each product's supported locations and optional features before assuming a skill directory copied from one agent will load in another.

Security considerations differ by mechanism too. Zed's agent cannot edit `SKILL.md` files or bundled resources without explicit authorization, and Zed prompts before allowing or denying a skill it did not build in. Continue rules are not included in autocomplete or apply requests. Cline's conditional rules fail open on invalid YAML. Hooks and MCP servers packaged in plugins execute code, so their contents deserve a review before enabling the plugin.

Downloadable copies of these tables are available as [CSV](https://plainreference.com/data/coding-agent-skills-plugins-matrix-2026-12.csv) and [JSON](https://plainreference.com/data/coding-agent-skills-plugins-matrix-2026-12.json). For the broader instruction-file comparison across more tools, see the [Agent Instruction Files Matrix](https://plainreference.com/articles/agent-instruction-files-matrix/).

## Machine-readable data

- [coding-agent-skills-plugins-matrix-2026-12.csv](https://plainreference.com/data/coding-agent-skills-plugins-matrix-2026-12.csv) (text/csv, 8 rows, 9241 bytes, sha256:ced5cec4a0ed69ab43114857e87f6fba0837a140be8d69b9d67da750e9b1ba34)
- [coding-agent-skills-plugins-matrix-2026-12.json](https://plainreference.com/data/coding-agent-skills-plugins-matrix-2026-12.json) (application/json, 12566 bytes, sha256:212758aea6696b07f46015002a9dfdcfb3ee04b78844dcb929e670d2a56cd588)

## Sources

1. [Agent Skills specification](https://agentskills.io/specification)
2. [Agent Skills overview](https://agentskills.io/)
3. [Agent Plugins homepage](https://agent-plugins.org/)
4. [Agent Plugins specification](https://agent-plugins.org/specification)
5. [Claude Code docs: Extend Claude with skills](https://code.claude.com/docs/en/skills)
6. [Claude Code docs: Plugins overview](https://code.claude.com/docs/en/plugins/overview)
7. [Claude Code docs: Plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference)
8. [Claude Code docs: Add components to a plugin](https://code.claude.com/docs/en/plugins/components)
9. [VS Code docs: Agent Skills reference](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)
10. [VS Code docs: Agent plugin authoring reference](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference)
11. [VS Code docs: Custom instructions reference](https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference)
12. [VS Code docs: Use Agent Skills in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)
13. [VS Code docs: Agent plugins in VS Code](https://code.visualstudio.com/docs/agent-customization/agent-plugins)
14. [OpenAI Codex docs: Build skills](https://learn.chatgpt.com/codex/build-skills)
15. [OpenAI Codex docs: Custom instructions with AGENTS.md](https://learn.chatgpt.com/codex/agent-configuration/agents-md)
16. [OpenAI Codex docs: Rules](https://learn.chatgpt.com/codex/agent-configuration/rules)
17. [OpenAI Codex docs: Build plugins](https://learn.chatgpt.com/codex/build-plugins)
18. [Grok Build docs: Agent skills](https://docs.grok.com/build/agents-window/skills)
19. [Grok Build docs: Plugins reference](https://docs.grok.com/build/agents-window/reference/plugins)
20. [Grok Build docs: Rules](https://docs.grok.com/build/agents-window/rules)
21. [Grok Build docs: Skills, plugins and marketplaces in the Terminal UI](https://docs.grok.com/build/features/skills-plugins-marketplaces)
22. [Zed docs: Skills](https://zed.dev/docs/ai/skills)
23. [Zed docs: Instructions](https://zed.dev/docs/ai/instructions)
24. [Zed docs: Developing extensions](https://zed.dev/docs/extensions/developing-extensions)
25. [Cline docs: Rules](https://docs.cline.bot/customization/cline-rules)
26. [Continue docs: How to create and manage rules](https://docs.continue.dev/customize/deep-dives/rules)
27. [Cursor blog (Grok Build banner and acquisition post)](https://cursor.com/blog)

## Cite this page

PlainReference. "Coding Agent Skills vs Plugins: SKILL.md, Rules and Manifests Compared." Published 2026-12-30. https://plainreference.com/articles/coding-agent-skills-plugin-formats-matrix/
