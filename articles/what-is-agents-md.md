# What is AGENTS.md?

> AGENTS.md is an open Markdown format that gives AI coding agents a project's setup commands, tests and conventions: a README written for agents.

Published: 2026-12-15
Fact-checked against sources: 2026-12-15
Tags: dev-tools, ai-agents
Canonical: https://plainreference.com/articles/what-is-agents-md/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

AGENTS.md is a plain Markdown file, usually placed at the root of a repository, that gives AI coding agents the context and instructions they need to work on your project: setup commands, test commands, code style, and conventions. The official site describes it as "a README for agents," and as of December 2026 says it is used by over 60,000 open-source projects. It has no required fields or schema: any headings and text you write are parsed by the agent as instructions.

The format is maintained at [agents.md](https://agents.md/) and stewarded, as of December 2026, by the Agentic AI Foundation under the Linux Foundation. Coding agents that read it include OpenAI Codex, Google's Jules and Gemini CLI, Cursor, Aider, goose, opencode, Zed, Warp, Devin, Factory, RooCode, Amp, Windsurf and the GitHub Copilot coding agent.

## Why a separate file from README.md

README.md files are written for humans: quick starts, project descriptions, contribution guidelines. AGENTS.md complements them with the more detailed, sometimes repetitive context a coding agent needs — exact build steps, test invocations, lint commands, and style rules that would clutter a README or bore human contributors.

The project kept it as a separate file on purpose, for three reasons it states directly: agents get one clear, predictable place to look for instructions; READMEs stay concise and focused on human contributors; and the guidance can be precisely agent-focused while still complementing the existing README and docs. Rather than invent another proprietary filename, the authors chose a name and format any tool could adopt.

## What goes in the file

There are no required fields. It is standard Markdown, and agents simply parse the text you provide. The official site suggests covering:

- **Project overview** — what the project is and does
- **Build and test commands** — how to install dependencies, run the dev server, run the test suite
- **Code style guidelines** — language modes, formatting rules, patterns to prefer
- **Testing instructions** — which checks must pass before a commit
- **Security considerations** — gotchas an agent should not trip over

You can add anything you would tell a new teammate: commit message formats, pull request title conventions, deployment steps, where large datasets live. A minimal example from the official repo:

```markdown
## Setup commands
- Install deps: `pnpm install`
- Start dev server: `pnpm dev`
- Run tests: `pnpm test`

## Code style
- TypeScript strict mode
- Single quotes, no semicolons
- Use functional patterns where possible
```

One FAQ answer matters a lot for how the file behaves in practice: if the file lists test or check commands, the agent will attempt to execute those programmatic checks itself and fix failures before finishing the task. Instructions in AGENTS.md are also not absolute — explicit prompts you type in chat override the file, and when instructions conflict, the closest AGENTS.md to the edited file wins.

## Nested files in monorepos

Large repositories can place another AGENTS.md inside each package. Agents read the nearest file in the directory tree, so the closest one takes precedence and each subproject can ship tailored instructions. The official site notes (as of December 2026) that OpenAI's main repository alone contains 88 AGENTS.md files.

Codex makes the discovery order explicit in its docs. When a run starts, it builds an instruction chain:

1. **Global scope:** in the Codex home directory (default `~/.codex`), it reads `AGENTS.override.md` if present, otherwise `AGENTS.md` — the first non-empty file at that level.
2. **Project scope:** starting at the project root (typically the Git root), it walks down to your current working directory, checking each directory for `AGENTS.override.md`, then `AGENTS.md`, then any configured fallback filenames — at most one file per directory.
3. **Merge order:** files are concatenated from the root down, so files closer to your current directory override earlier guidance. Codex skips empty files and stops once the combined size reaches `project_doc_max_bytes` (32 KiB by default).

Other tools have their own knobs. To point Aider at the file, add `read: AGENTS.md` to `.aider.conf.yml`. For Gemini CLI, set `context.fileName` to `"AGENTS.md"` in `.gemini/settings.json`. Migrating from older single-agent filenames is mechanical: rename `AGENT.md` to `AGENTS.md` and create a symbolic link back for backward compatibility.

## Where the format came from

AGENTS.md emerged from collaboration across several AI coding tool vendors, including OpenAI Codex, Amp, Jules from Google, Cursor, and Factory. The format's repository, [agentsmd/agents.md](https://github.com/agentsmd/agents.md), was created in August 2025 under an MIT license and had roughly 26,000 stars by December 2026. The site states a commitment to maintaining it as an open format "regardless of which coding agent you use," now under Agentic AI Foundation (Linux Foundation) stewardship.

It is worth distinguishing AGENTS.md from [llms.txt](https://plainreference.com/articles/what-is-llms-txt/), a file that solves a similar discoverability problem on the other side of the fence: llms.txt tells AI systems what a *website* contains, while AGENTS.md tells a coding agent how to work inside a *repository*. Neither is a ratified standard from a formal standards body; both are conventions backed by primary specifications that tools can adopt freely.

## Should you add one

If humans and agents both touch your repository, yes — it is a low-cost file with immediate effect. Start with what you would tell a new teammate on day one: how to install, how to run tests, and what conventions will get their diff bounced. Keep it current as living documentation; the official FAQ explicitly invites that. Treat listed commands as things the agent may actually execute, so keep them accurate.

## Sources

1. [AGENTS.md official site](https://agents.md/)
2. [agentsmd/agents.md GitHub repository (MIT)](https://github.com/agentsmd/agents.md)
3. [OpenAI Codex docs: Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md)
4. [OpenAI Codex docs: Advanced config (project instructions discovery)](https://developers.openai.com/codex/config-advanced)

## Cite this page

PlainReference. "What is AGENTS.md?." Published 2026-12-15. https://plainreference.com/articles/what-is-agents-md/
