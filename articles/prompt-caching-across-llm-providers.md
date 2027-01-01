# Prompt Caching Across LLM Providers: Anthropic, OpenAI, Gemini and DeepSeek

> Anthropic, OpenAI, Google Gemini and DeepSeek prompt caching as of December 2026: breakpoints, minimum lengths, TTLs, multipliers and cache pricing (CSV).

Published: 2026-12-30
Fact-checked against sources: 2026-12-30
Tags: llms, dev-tools
Canonical: https://plainreference.com/articles/prompt-caching-across-llm-providers/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

Prompt caching lets a provider reuse model state for an unchanged prompt prefix. Anthropic, OpenAI, Google and DeepSeek all expose it, but the mechanics differ: Anthropic opts in with `cache_control` breakpoints, OpenAI enables caching by default with 30-minute or 12-hour lifetimes on GPT-5.6 and later, Gemini relies on implicit caching for Gemini 4 with paid cache writes starting January 12, 2027, and DeepSeek runs a disk cache enabled by default. Gemini advertises 95 percent off cached reads on Gemini 4 and up to 90 percent on Gemini 3 and 2.5; OpenAI discounts cached input up to 95 percent; Anthropic publishes 0.1x read pricing with 0.025x and 0.05x exceptions; DeepSeek publishes cache-hit dollar rates. Anthropic, OpenAI and Gemini publish minimum cacheable lengths; DeepSeek states no fixed token floor.

## Two caching styles: implicit automatic and explicit breakpoints

The first split is whether the application places breakpoints or the provider does:

- **Implicit caching** lets the provider choose where to write entries. OpenAI places implicit breakpoints at the end of the latest eligible message; Gemini enables implicit caching by default on all Gemini 2.5 and newer models.
- **Explicit caching** lets the developer mark exact prefix boundaries. Anthropic uses `cache_control` on blocks or one top-level field; OpenAI offers `prompt_cache_options.mode` with `prompt_cache_breakpoint` on GPT-5.6 and later; Gemini keeps explicit `cachedContents` objects only on Gemini 3 and Gemini 2.5 models via `generateContent`.

The second split is what invalidates a prefix. Anthropic notes that modifying tool definitions invalidates the tools, system and messages caches, while Gemini serializes the JSON schema right before the latest user turn so changing only the schema keeps earlier prompt steps cached. For the structured-output side of that interaction, see [Structured Outputs Across LLM Providers](https://plainreference.com/articles/structured-outputs-across-llm-providers/). 

## Anthropic Claude: cache_control with 5-minute or 1-hour TTLs

Anthropic prompt caching covers the prefix in order: `tools`, `system`, then `messages`, up to the block designated with `cache_control`. Opt in through **automatic caching**, where one top-level `cache_control` field applies the breakpoint to the last cacheable block and moves it forward as conversations grow, or **explicit cache breakpoints**, where `cache_control` sits on individual content blocks.

Cacheable blocks include tool definitions, system content blocks, text messages for user and assistant turns, images and documents in user turns, and tool use and tool results. Thinking blocks cannot be cached directly with `cache_control`, though they can be cached alongside other content in previous assistant turns and count as input tokens when read from cache. Citations sub-content cannot be cached directly; cache the top-level document content block instead. Empty text blocks cannot be cached.

Minimum cacheable prompt lengths vary by model:

| Minimum prompt length | Models |
|---|---|
| 512 tokens | Claude Fable 5.2, Fable 5.1, Fable 5, Mythos 5.2, Mythos 5.1, Mythos 5, Opus 5.6, Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5, Haiku 5.5 |
| 1,024 tokens | Claude Opus 4.8, Opus 4.1, Sonnet 5, Sonnet 4.6 |
| 2,048 tokens | Claude Mythos Preview, Opus 4.7 |
| 4,096 tokens | Claude Opus 4.6, Opus 4.5, Haiku 4.5 |

A prompt below the minimum is processed without caching, even if marked, and returns no error; both `cache_creation_input_tokens` and `cache_read_input_tokens` at 0 indicate no cache. An entry becomes available only after the first response starts, so parallel requests wait for it before sending the rest. The default lifetime is 5 minutes, and a 1-hour duration is available at additional cost by setting `ttl` to `"1h"` inside the `cache_control` definition; the only supported cache type is `ephemeral`.

Breakpoints themselves add no cost. Pricing reflects three multipliers: cache writes with a 5-minute TTL cost 1.25 times base input, 1-hour cache writes cost 2 times base input, and cache reads cost 0.1 times base input with per-model exceptions. Those exceptions are 0.025x for Claude Fable 5.2, Mythos 5.2, Fable 5.1 and Mythos 5.1, and 0.05x for Opus 5.6, Opus 5.5, Sonnet 5.6 and Sonnet 5.5. Published prices show Claude Sonnet 5.6 at $2 base input, $2.50 5-minute writes, $4 1-hour writes, $0.10 cache hits and $10 output; Claude Opus 5.6 at $4 base, $5 5-minute writes, $8 1-hour writes, $0.20 cache hits and $20 output. Multipliers stack with the Batch API discount, long context pricing and data residency, and on a model priced by prompt length, cache reads and writes count toward the request's prompt length.

Mixing TTLs has an ordering constraint: cache entries with longer TTL must appear before shorter TTLs, so a 1-hour cache entry must appear before any 5-minute entries. Billing then splits at three positions: the last cache hit (A), the last 1-hour block after A (B), and the last block (C). A hit on an entry cached with a 5-minute TTL does not count if a 1-hour `cache_control` block after it is a cache miss, and reading a 5-minute entry restarts its 5-minute lifetime even if the request now sets `ttl` to 1h. Cache hits are not deducted against the rate limit. Usage reports `cache_creation_input_tokens`, `cache_read_input_tokens` and a `cache_creation` object with `ephemeral_5m_input_tokens` and `ephemeral_1h_input_tokens`; prompts and outputs are not stored, while KV cache representations and cryptographic hashes are held in memory for the cache TTL and promptly deleted after expiry.

## OpenAI: implicit caching by default and explicit mode on GPT-5.6 and later

OpenAI prompt caching is enabled by default for supported models, and cached input tokens are discounted up to 95 percent. The prompt cache stores key-value tensors rather than tokens themselves, and reuse requires the entire rendered prefix to match. Settings that can affect the cached prefix include `text.format` (Structured Outputs), `reasoning.effort` and `image.context_compression`; on supported GPT-6 and later models, appending a format update keeps the original schema in the prefix, and a configuration update can change reasoning effort while preserving the earlier prefix. For `image.context_compression`, WebSocket and HTTP requests can pick different settings for the same tool images under the `auto` default, so passing the same explicit value improves reuse.

For GPT-5.6 and later, the minimum cacheable prompt length is 1,024 visible input tokens; tokens in OpenAI's hidden system content do not count toward that minimum. Both implicit and explicit caching are supported:

- **Explicit mode** sets `prompt_cache_options.mode` to `explicit` and marks each desired breakpoint with `prompt_cache_breakpoint: {"mode": "explicit"}` on a supported content block inside an input message. With no explicit breakpoints, the request uses no prompt caching and creates no cache writes; explicit-only mode lets you choose where cache writes end, so content after the last selected breakpoint is processed at the uncached input rate.
- **Implicit mode** places a breakpoint at the end of the latest eligible message and uses one of the four cache write slots per request, leaving three usable explicit slots. `additional_tools` input items do not accept `prompt_cache_breakpoint`.

Cache lifetime on GPT-5.6 and later is controlled by `prompt_cache_options.ttl` in the Responses API:

| TTL value | Minimum lifetime | Cache-write rate |
|---|---|---|
| `"30m"` (default) | 30 minutes | 1.25x the uncached input-token rate |
| `"12h"` | 12 hours | 2.5x the uncached input-token rate |

These are total write rates, not surcharges on top of ordinary input. Cache-read rates are the same for both lifetimes: 0.1x the ordinary input rate on most GPT-5.6 and later models, and 0.05x on GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Sol and GPT-6.1 Terra. OpenAI may retain entries longer than the requested minimum, and `"12h"` does not set a deletion deadline. The request-level `ttl` applies to the implicit breakpoint and to explicit breakpoints without their own `ttl`, while `prompt_cache_breakpoint.ttl` overrides it for one explicit breakpoint; unsupported values return `400 invalid_request_error`.

Overlapping writes in one request are billed once per token at the longest lifetime covering it; a later 12-hour write also gives earlier selected breakpoints within that prefix 12-hour coverage. Upgrading valid 30-minute coverage to 12 hours charges a new 12-hour write without credit for the earlier write, while portions already covered by a valid 12-hour entry remain cache reads. A 30-minute read refreshes coverage to at least 30 minutes after that read and preserves a later 12-hour expiry without restarting the clock.

For models before GPT-5.6, the minimum cacheable input length varies with request settings including tools, images, output schemas, reasoning effort and verbosity. Only implicit caching is supported there, with breakpoints at model-dependent intervals counted from the beginning of the hidden system message; GPT-5.5 and GPT-5.5 Pro use regular 2,048-token intervals, and reported `cached_tokens` subtracts hidden system tokens and rounds down to a multiple of 128. Retention uses `prompt_cache_retention`: `in_memory` entries typically remain active around 5 to 10 minutes of inactivity, up to one hour, while `24h` extended retention typically keeps entries around 30 minutes and can retain them for up to 24 hours. Organizations without Zero Data Retention default to `24h`, and organizations with Zero Data Retention default to `in_memory`. Extended retention covers models including `gpt-5.5`, `gpt-5.5-pro`, `gpt-5.4`, `gpt-5.2`, the `gpt-5.1` family, `gpt-5`, `gpt-5-codex` and `gpt-4.1`.

Cached states live on individual machines, and traffic above 15 requests per minute can lead to overflow routing; a request can reuse a cached prefix only if it reaches a machine holding a matching entry that has not expired. Caches are not shared across organizations or regional processing boundaries. On models before GPT-5.6 a stable `prompt_cache_key` helps routing, aimed at about 15 requests per minute total across prefixes using each key; GPT-5.6 and later handles routing automatically and the key is optional for separate cache accounting. Models starting with GPT-6.2 append top-level `instructions` after `input` and bill those tokens uncached even on a cache hit, so reusable instructions belong in the first `developer` message in `input`.

## Google Gemini: implicit caching on Gemini 4 and paid cache writes from January 12, 2027

Gemini's implicit context caching is enabled by default on all Gemini 2.5 and newer models. When a request matches a cached prefix above the model's token floor, those tokens are billed at the cached input rate with no storage fees. Cached input tokens cost 95 percent less on Gemini 4 models and up to 90 percent less on Gemini 3 and 2.5 models. All Gemini 4 models support implicit caching only; explicit caching with `cachedContents` objects on `generateContent` remains for older Gemini 3 and Gemini 2.5 models.

Implicit caching floors and discounts by model:

| Model | Minimum input tokens | Cache discount | Storage fee |
|---|---|---|---|
| Gemini Neon, Gemini Carbon, Gemini Helium, Gemini Hydrogen | 4,096 | 95% all tiers | None |
| Gemini Live 1 | Automatic (session prefix) | 95% Standard; implicit only | None |
| Gemini Live Duplex 1 | Automatic (thinking tokens) | 95% Standard; implicit only | None |
| Gemini 3.8 Flash, Gemini 3.6 Flash | 4,096 | 90% all tiers | None |
| Gemini 3.1 Pro Preview | 4,096 | 90% Standard and Priority; 80% Flex and Batch | None |

Gemini states that implicit caching is opportunistic and offers no guaranteed retention window or cost savings. Entries remain isolated to the project with a best-effort TTL of up to 24 hours in memory, and the server evicts entries based on capacity and request routing. On Gemini 4 models, prefixes evicted from memory may stay in encrypted durable storage on SSD for up to 12 hours with no storage fee and the same 95 percent cached input discount, except for projects with an approved zero data retention exception, which remain on in-memory caching. Setting `store=False` on the Interactions API opts out of server-side conversation storage while still using implicit caching, including durable storage on Gemini 4.

A scheduled pricing change takes effect on January 12, 2027 for all Gemini 4 models. Cache writes will cost 1.25x the service tier's base input rate, and written context stays eligible for the 95 percent read discount (0.05x base input) for a default minimum window of 5 minutes. Gemini 3 and earlier models keep their behavior and pricing, and Batch jobs continue free implicit caching with no cache-write charges for now. Workloads that rarely repeat context pay 1.25x on cacheable input tokens unless cache writes are turned off with `cache_control: {"mode": "off"}`; on the Interactions API `cache_control` is input-only and not inherited across `previous_interaction_id` turns.

Gemini 4 serializes every request in a fixed order: model configuration and built-in tools (with `thinking_level` first), tools and function declarations before `system_instruction`, developer `system_instruction`, then conversation history with the `response_format` JSON schema and grounding context injected right before the latest user turn. Because tools serialize before `system_instruction`, adding, removing or reordering non-deferred tools invalidates both the system instruction and the entire conversation history, while changing the system instruction invalidates history below it.

Every Gemini 4 request recomputes a trailing 2,050-token window at the standard input rate. Gemini caches the full previous request only when the new turn adds at least 2,050 tokens; with fewer tokens added, cache lookup snaps back and the last 2,050 tokens of the previous turn are reprocessed at standard rates. `previous_interaction_id` persists conversation turns only, not `tools`, `system_instruction` or `generation_config`, so identical values must be resent on every follow-up turn. Usage reports `total_cached_tokens` and `total_input_tokens`; cached tokens count 1:1 toward tokens-per-minute limits and context window size, and multi-hop reasoning past 64K tokens resends the prompt plus everything generated so far, with implicit caching discounting those repeated hop prefixes by 95 percent. Requests need at least 4,096 input tokens on Gemini 4 and Gemini 3 models, or 2,048 tokens on Gemini 2.5 models, and there are no explicit caches on Gemini 4 or the Interactions API.

## DeepSeek: context caching on disk enabled by default

DeepSeek's API Context Caching on Disk is enabled by default for all users and needs no code changes: each request triggers construction of a hard disk cache, and subsequent requests with overlapping prefixes fetch the overlapping part from the cache as a cache hit. Due to Sliding Window Attention, each cached prefix is an independent, complete unit and a subsequent request can hit the cache only if it fully matches a cache prefix unit.

Cache prefixes are persisted at request boundaries - at the end position of the user input and the end position of the model output - through common prefix detection across multiple requests, and at fixed token intervals for long inputs or outputs. A request of A + B followed by A + B + C hits the cached prefix unit A + B; a request of A + C cannot hit A + B but causes the system to persist the shared prefix A for a later A + D request.

The response usage section reports `prompt_cache_hit_tokens` and `prompt_cache_miss_tokens`. The disk cache matches only the prefix part of the user input; output is still generated by computation and inference influenced by parameters such as temperature. The cache system is best-effort and does not guarantee a 100 percent hit rate; cache construction takes seconds, and unused caches are cleared automatically within a few hours to a few days.

DeepSeek publishes cache-hit and cache-miss prices on its Models and Pricing page. For `deepseek-flash`, per 1 million input tokens the cache-hit rate is $0.003 off-peak and $0.006 peak, the cache-miss rate is $0.15 off-peak and $0.3 peak, and output is $0.6 off-peak and $1.2 peak. For `deepseek-v4-pro`, cache-hit input is $0.022 off-peak and $0.044 peak, cache-miss input is $0.66 off-peak and $1.32 peak, and output is $1.98 off-peak and $3.96 peak. Off-peak rates are half the peak rates, and peak hours are 01:00 to 04:00 and 06:00 to 10:00 UTC, Monday through Friday, excluding Chinese public holidays; all other hours, including weekends and Chinese public holidays, are off-peak. Both models list a 1M token context length and a 384K maximum output.

## Cache pricing and multipliers compared

| Provider | Activation | Minimum cacheable prefix | Lifetime control | Cache write pricing | Cache read pricing |
|---|---|---|---|---|---|
| Anthropic Claude | Opt in with `cache_control`; automatic top-level field or explicit block breakpoints | 512 tokens on Fable/Mythos 5.x, Opus 5.x, Sonnet 5.6/5.5 and Haiku 5.5; 1,024 on Opus 4.8/4.1 and Sonnet 5/4.6; 2,048 on Mythos Preview and Opus 4.7; 4,096 on Opus 4.6/4.5 and Haiku 4.5 | 5 minutes default; `ttl: "1h"` for 1 hour; only `ephemeral` cache type | 1.25x base input for 5-minute writes; 2x base input for 1-hour writes | 0.1x base input; 0.025x on Fable/Mythos 5.2 and 5.1; 0.05x on Opus 5.6/5.5 and Sonnet 5.6/5.5 |
| OpenAI GPT-5.6 and later | Enabled by default; implicit breakpoint at latest eligible message or explicit mode with up to four cache writes per request | 1,024 visible input tokens | `prompt_cache_options.ttl`: `30m` default or `12h` in the Responses API | 1.25x uncached input for 30-minute minimum lifetime; 2.5x for 12-hour minimum lifetime | 0.1x ordinary input on most models; 0.05x on GPT-6.3 Astra, GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Sol, GPT-6.1 Terra |
| OpenAI GPT-5.5 and earlier models | Enabled by default; implicit breakpoints only, at model-dependent intervals; GPT-5.5/5.5 Pro at 2,048-token intervals | Varies by request settings | `prompt_cache_retention`: `in_memory` around 5-10 minutes inactivity up to 1 hour; `24h` typically around 30 minutes up to 24 hours | No additional cache-write charge on earlier models | Model-dependent cached-input rate |
| Gemini 4 and Gemini 3 implicit caching | Enabled by default on Gemini 2.5 and newer models; implicit only on Gemini 4 | 4,096 tokens on Gemini 4 and Gemini 3; 2,048 tokens on Gemini 2.5 | Best-effort up to 24 hours in RAM; Gemini 4 evicted prefixes up to 12 hours in encrypted SSD durable storage | No surcharge today; from January 12, 2027 Gemini 4 cache writes cost 1.25x base input | 95% off (0.05x) on Gemini 4; 90% on Gemini 3.8 Flash, 3.6 Flash and 3.1 Pro Preview |
| Gemini 3 explicit caching | `cachedContents` objects on `generateContent`, managed with `caches.create`/`update`/`list`/`delete` | Not stated as a fixed floor in the caching page fetched | Custom TTL configured on the cache object | Not stated as a multiplier in the caching page fetched | Discounted cached token rate; usage reports `cached_content_token_count` |
| DeepSeek disk caching | Enabled by default for all users; no code changes | Cache prefix units persisted at request boundaries, by common prefix detection and at fixed token intervals | Best-effort; cleared automatically within a few hours to a few days once unused | No cache-write charge documented; cache-miss input billed at the published miss rate | Cache-hit input billed at the published hit rate: $0.003 off-peak / $0.006 peak for deepseek-flash; $0.022 off-peak / $0.044 peak for deepseek-v4-pro |

## What invalidates a cache and how to measure it

Anthropic's invalidation rules are the most detailed. Modifying tool definitions invalidates the tools, system and messages caches entirely; enabling or disabling web search or citations modifies the system prompt; switching speed setting invalidates system and message caches; changing `tool_choice` affects message blocks only; adding or removing images affects message blocks; changing thinking parameters always invalidates message blocks and can invalidate tool and system caches on models that render the configuration ahead of them. To change instructions or tools during a conversation without losing the prefix on supported models, append a mid-conversation system message with the new instruction or a `tool_addition` block using the `inline-tools-2026-09-15` beta header.

Gemini documents six common cache-breaking patterns: changing `thinking_level` mid-session invalidates 100 percent of the prefix; mutating or reordering non-deferred tools invalidates tools, system instruction and all turns; putting timestamps, UUIDs or session IDs in `system_instruction` invalidates the system instruction and all turns; reordering JSON keys or file arrays breaks everything from the first differing key or file onward; omitting `tools`, `system_instruction` or `generation_config` on `previous_interaction_id` follow-ups changes the prefix on every turn; and stripping `thought` or tool `signature` fields in stateless mode breaks turn replay and prefix matching. Gemini recommends ordering every request from static to volatile, deferring large tool libraries with `{"type": "tool_search"}` and `defer_loading: true`, uploading reusable documents once with the Files API, grouping requests that share a prefix close together in time, and logging `total_cached_tokens / total_input_tokens` in production.

OpenAI's gotchas warn that a shared prefix is not always a cached prefix, explicit-only mode can miss an implicit cache write, extending a message can prevent reuse of its cached prefix, not all developer messages are automatic implicit lookup boundaries, minimum lengths vary by model, and compaction can reduce reuse. OpenAI provides a Prompt Caching Dashboard and a Prompt Cache Diagnostics tool to monitor hits and misses.

## Limits and migration notes

- **Gemini 4 is implicit-only.** Manual cache management on `generateContent` belongs to Gemini 3 and Gemini 2.5 models; migrating means removing `caches.create`/`update`/`list`/`delete`, moving cached instructions, tools and files into `interactions.create`, switching to a Gemini 4 model, and reading `interaction.usage.total_cached_tokens` instead of `response.usage_metadata.cached_content_token_count`.
- **Anthropic mixes TTLs with a strict ordering rule.** Longer TTL entries must precede shorter ones; a 1-hour miss after a 5-minute hit changes how A, B and C billing positions are charged.
- **OpenAI explicit mode does not write when no breakpoint is set.** Without explicit breakpoints a request uses no caching or cache writes, and `additional_tools` items do not accept `prompt_cache_breakpoint`.
- **DeepSeek caching is best-effort and prefix-only.** Hits apply to the prefix part of user input; output randomness is unaffected, and unused entries can be cleared within hours or days.
- **Monitoring differs by provider.** Anthropic reports `cache_creation_input_tokens` and `cache_read_input_tokens`; OpenAI reports `cached_tokens` and `cache_write_tokens`; Gemini reports `total_cached_tokens` and `total_input_tokens`; DeepSeek reports `prompt_cache_hit_tokens` and `prompt_cache_miss_tokens`. See [AI Agent Observability and Evaluation Tools Compared (December 2026)](https://plainreference.com/articles/ai-observability-eval-tools-matrix/) for pairing cache metrics with tracing.

Download the full comparison as [CSV](https://plainreference.com/data/prompt-caching-matrix-2026-12.csv) or [JSON](https://plainreference.com/data/prompt-caching-matrix-2026-12.json), with activation modes, minimum cacheable lengths, lifetimes, write and read pricing multipliers, invalidation rules, usage fields, primary source URLs and a verified date of December 2026.

## Machine-readable data

- [prompt-caching-matrix-2026-12.csv](https://plainreference.com/data/prompt-caching-matrix-2026-12.csv) (text/csv, 6 rows, 17385 bytes, sha256:647dd6b83e9703aa14fb062c4f548f71b1f2df934fa3b5d24738f374de570d3d)
- [prompt-caching-matrix-2026-12.json](https://plainreference.com/data/prompt-caching-matrix-2026-12.json) (application/json, 19697 bytes, sha256:48ca654df64d389839bcb5b96739cf1a70d0f651d9d37f83511f4e5e44eb58f8)

## Sources

1. [Anthropic docs: Prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching.md)
2. [OpenAI docs: Prompt caching](https://platform.openai.com/docs/guides/prompt-caching.md)
3. [Google Gemini API docs: Context caching](https://ai.google.dev/gemini-api/docs/caching)
4. [DeepSeek API docs: Context Caching](https://api-docs.deepseek.com/guides/kv_cache)
5. [DeepSeek API docs: Models and Pricing](https://api-docs.deepseek.com/quick_start/pricing)

## Cite this page

PlainReference. "Prompt Caching Across LLM Providers: Anthropic, OpenAI, Gemini and DeepSeek." Published 2026-12-30. https://plainreference.com/articles/prompt-caching-across-llm-providers/
