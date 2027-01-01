# Structured Outputs Across LLM Providers: JSON Schema and Strict Mode

> OpenAI, Anthropic Claude, Google Gemini, Mistral and DeepSeek structured-output APIs as of December 2026: schema rules, strict modes and limits (CSV).

Published: 2026-12-31
Fact-checked against sources: 2026-12-31
Tags: llms, dev-tools
Canonical: https://plainreference.com/articles/structured-outputs-across-llm-providers/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

Structured output is the promise that a model's answer can be parsed without guessing. In December 2026 every major provider ships some version of it, but the promises are not identical: OpenAI and Anthropic enforce a JSON Schema with strict modes, Gemini uses constrained decoding over a JSON Schema subset, Mistral offers schema-driven custom structured outputs alongside a looser JSON mode, and DeepSeek documents a JSON Output mode that guarantees valid JSON rather than schema adherence. Providers also differ sharply on which JSON Schema keywords they accept.

## JSON mode and schema adherence are different promises

Two levels are worth separating before comparing providers:

- **JSON mode** guarantees valid JSON in the response, but not that the object matches a particular schema. OpenAI, Mistral and DeepSeek all document this mode; Mistral's documentation recommends explicit instructions in the prompt and notes JSON mode does not guarantee adherence to a specific schema.
- **Schema-driven structured output** tells the model to follow a supplied schema and, in strict modes, raises errors or rejects unsupported schema features before generation.

For agent-facing tool arguments, strict tool use is the other half of the picture. See [Prompt Injection Defenses for Tool-Using Agents](https://plainreference.com/articles/prompt-injection-defenses-tool-using-agents/) for how tool inputs and approvals are constrained more broadly, and [How to Share Context Between Claude Code and Codex CLI](https://plainreference.com/articles/how-to-share-context-between-claude-code-and-codex-cli/) for where structured instructions live in coding agents.

## OpenAI: strict Structured Outputs and JSON mode

OpenAI's Structured Outputs constrain completed, non-refusal model output to a supplied JSON Schema. The guide warns that applications still need to handle refusals, incomplete responses and API errors, and validate any business rules the schema does not express. Structured Outputs is available in two forms: through function calling, and through a `json_schema` response format. Function calling is for connecting the model to tools; a structured `text.format` is for structuring the model's reply to the user.

In the Responses API, schema-driven output uses `text: { format: { type: "json_schema", "name": ..., "strict": true, "schema": ... } }`. JSON mode uses `text.format` set to `{ "type": "json_object" }` and guarantees valid JSON except in some edge cases the application must detect; OpenAI requires an explicit instruction to produce JSON somewhere in the conversation and throws an error if the string "JSON" does not appear in the context.

Schema-driven Structured Outputs is supported with the `gpt-4o-mini`, `gpt-4o-mini-2024-07-18` and `gpt-4o-2024-08-06` snapshots and later; older models such as `gpt-4-turbo` may use JSON mode. Structured Outputs and JSON mode are both supported in the Responses API, Chat Completions API, Fine-tuning API and Batch API.

The OpenAI schema subset is explicit:

- Supported types are `string`, `number`, `boolean`, `integer`, `object`, `array`, `enum` and `anyOf`.
- Supported string properties include `minLength`, `maxLength`, `pattern` and `format` (date-time, time, date, duration, email, hostname, ipv4, ipv6, uuid); number properties include `multipleOf`, `maximum`, `exclusiveMaximum`, `minimum` and `exclusiveMinimum`; array properties include `minItems` and `maxItems`.
- All fields must be listed as `required`, and optional values are represented by keeping the key required and allowing `null` in the type array and enum. Every object must set `additionalProperties: false`.
- Composition keywords `allOf`, `not`, `dependentRequired`, `dependentSchemas`, `if`, `then` and `else` are unsupported; an unsupported schema with `strict: true` returns an error. Fine-tuned models additionally do not support the string, number, object and array constraints listed above.

Size limits are documented: the root schema and each definition each allow 5,000 object properties (inline objects count toward their parent), nesting depth is up to 10 levels, property names, definition names and string values in `enum` and `const` can total 120,000 Unicode code points, and all enum values including `null` count toward 1,000 values per schema (if an enum exceeds 250 values, its string values can total up to 15,000 code points). Keys are emitted in schema order, though the Agents API can differ from request order, so read fields by name. JSON mode does not guarantee the output matches any specific schema.

## Anthropic Claude: JSON outputs and strict tool use

Anthropic documents two structured-output features: JSON outputs set through `output_config.format` with `type: "json_schema"`, and strict tool use with `strict: true` on tool definitions. They can be used independently or together; with both, Claude might call the tool first or respond with JSON, so check each block's type. The response schema applies only to Claude's direct output, not to tool calls, tool results or thinking.

Send the schema in `output_config.format`, and SDK helpers set the field and parse the response into your type. In rare cases a response might not match the schema, and on models later than Claude 5.5 a stop reason can report schema enforcement failure. The API compiles JSON schemas before Claude runs, which can add latency for a large schema, and Claude automatically receives an additional system prompt explaining the format that raises input token count slightly. Changing `output_config.format` invalidates any prompt cache for that conversation thread.

Anthropic's schema rules are stricter than OpenAI's in some places and looser in others:

- Supported: basic types, `enum` and `const` (strings, numbers, booleans or nulls only), `anyOf` and `allOf` except conflicting uses, `$ref`, `$defs` and `definitions`, `default`, `required` and `additionalProperties: false`, string formats (date-time, time, date, duration, email, hostname, uri, ipv4, ipv6, uuid), `pattern` with limited regex features, and array `minItems` only for values 0 and 1.
- Unsupported and returning a 400 error: recursive schemas, `oneOf`, `not`, `anyOf` alongside keywords such as `type` or `properties`, conflicting `allOf`, `allOf` with two or more schemas when one directly contains `$ref`, `anyOf` or `allOf`, complex enum types, external `$ref`, numerical constraints such as `minimum`, `maximum` or `multipleOf`, array constraints beyond `minItems` 0 or 1, `additionalProperties` other than `false`, and most non-JSON-Schema keywords such as OpenAPI `nullable` or a custom `x-order`.
- `minLength` and `maxLength` are accepted but not enforced, so string lengths need checking in application code.

Strict tool use guarantees type-safe parameters when the stop reason is `tool_use`; the documentation notes that without strict mode Claude might return `"2"` instead of `2` or omit required fields. The explicit complexity limit is 256 tools with `strict: true` per request; internal limits on compiled schema size can also return `400 Schema is too complex for compilation.`, and the API enforces a compilation timeout of 180 seconds.

Streaming structured outputs arrives in pieces. JSON outputs arrive one key and value at a time, and a long string value usually arrives word by word after its first 200 bytes; strict tool inputs can arrive all at once at the end of the call or one parameter at a time. Ping events can be 30 seconds apart, so idle timeouts should be higher than that. JSON outputs work with batch processing (a 50 percent discount), token counting and streaming; they are incompatible with citations (a 400 error when citations are enabled with `output_config.format`) and message prefilling. Structured outputs are available on every Claude model through the Messages API and are not available in Managed Agents. Prompts and outputs are not stored, but the JSON schema itself is cached for up to 24 hours since last use; PHI must not appear in schema property names, enum values, const values or pattern regular expressions.

## Google Gemini: response_format JSON Schema and constrained decoding

Gemini configures structured output through `response_format` with an object of type `text` and `mime_type` set to `application/json`; the schema is supplied in the `schema` field. The current documentation uses the Interactions API (`Api-Revision: 2026-05-20`) and models such as `gemini-helium`, `gemini-4-carbon` and `gemini-4-neon`. The Google GenAI SDKs also accept Pydantic and Zod schemas alongside raw JSON Schema.

Gemini's supported types are `string`, `number`, `integer`, `boolean`, `object`, `array` and `null`; to allow a nullable property, include `"null"` in the type array such as `{"type": ["string", "null"]}`. Descriptive `title` and `description` properties guide the model. Type-specific rules include:

- Objects: `properties`, `required` and `additionalProperties` are supported; `minProperties` and `maxProperties` are not enforced and ignored.
- Strings: `enum` and `format` are supported; `minLength` and `maxLength` are not enforced.
- Numbers and integers: `enum`, `minimum` and `maximum` are supported.
- Arrays: `items`, `prefixItems`, `minItems` and `maxItems` are supported; `uniqueItems`, `contains`, `minContains` and `maxContains` are not enforced and ignored.
- Combining schemas: `anyOf` matches at least one subschema and must be defined without a sibling `type` to enforce the union; `oneOf` behaves like `anyOf` without mutual exclusivity; `anyOf` or `oneOf` alongside a sibling `type` is ignored; `allOf` is ignored during schema compilation.

Very large or deeply nested schemas may be rejected. Gemini recommends flattening nested objects, making recursive references optional or nullable, marking properties required and allowing `null` where fields can be empty, trimming large enums and simplifying unions, shortening property names and dropping array or numeric bounds that enlarge the grammar. Output JSON is syntactically correct when constrained decoding applies, but values still need validation in application code, and documented best practices include clear descriptions and robust error handling.

## Mistral: custom structured outputs and JSON mode

Mistral documents two options: JSON mode with `response_format` set to `{"type": "json_object"}`, and custom structured outputs with `response_format` set to `{"type": "json_schema", "json_schema": {"schema": ..., "name": ..., "strict": true}}`. The custom form accepts Pydantic, Zod or raw JSON Schema; the `mistralai` SDK's `chat.parse` returns both raw JSON content and a parsed Pydantic object. Mistral notes that a system prompt line is always prepended when using this method: "Your output should be an instance of a JSON object following this schema: {{ json_schema }}", and recommends adding explanations to clarify the expected schema and behavior.

Mistral's model-feature table lists structured outputs on Mistral 5 Nano, Mistral 5 Flash, GLM-5.4, DeepSeek V4.1 Flash 1017, GLM 5.3 Flash, Mistral Large 4, GLM 5.3, Mistral Small 4, Ministral 3 (14B, 8B and 3B) and Voxtral Small.

Documented JSON-mode limitations are concrete: with `json_object` the model always returns valid JSON, but you must include "JSON" in the system or user prompt or the model may produce an infinite whitespace stream; JSON mode does not guarantee adherence to a specific schema, and Mistral recommends function calling for structured outputs. Function calling allows at most 128 tools per request, tool descriptions count toward tokens, parallel calls may return in any order, and `tool_choice: "any"` forces a call without guaranteeing which tool is selected.

## DeepSeek: JSON Output and tool calls

DeepSeek provides JSON Output rather than a strict schema-driven format. To enable it, set `response_format` to `{'type': 'json_object'}`, include the word "json" in the system or user prompt, provide an example of the desired JSON format, and set `max_tokens` reasonably to prevent the JSON string from being truncated midway. DeepSeek warns that when the model's output cannot be recognized as JSON, the API replaces non-JSON content with spaces (`U+0020`), so the returned content may be only spaces and appear empty even when `finish_reason` is stop; the documentation suggests prompt changes and handling blank content in code, such as retrying.

Tool Calls are supported separately through the `tools` parameter. The documented non-thinking-mode example uses `extra_body: {"thinking": {"type": "disabled"}}`; from DeepSeek-V3.2 the API supports tool use in thinking mode, and the documentation also notes deferred tool loading for some agent clients. DeepSeek's model page lists JSON Output and Tool Calls as features on both `deepseek-flash` and `deepseek-v4-pro`, with a 1M token context length and a 384K maximum output.

## Comparison table: entry point, strictness and schema subset

| Provider | Schema-driven entry point | JSON mode | Schema subset highlights | Documented limits |
|---|---|---|---|---|
| OpenAI | `text.format` `json_schema` with `strict: true`; function calling | `text.format` `{type: "json_object"}` | Types incl. enum and anyOf; minLength/maxLength/pattern/format; minItems/maxItems; no allOf/not/if-then-else; all fields required; `additionalProperties: false` mandatory | 5,000 properties per root schema and definition; 10 nesting levels; 120,000 code points of names and enum/const strings; 1,000 enum values per schema |
| Anthropic Claude | `output_config.format` `json_schema`; strict tool use `strict: true` | Not documented as a separate JSON mode | Basic types, enum/const, anyOf/allOf, $ref/$defs, formats, pattern, minItems 0/1; no oneOf, not, numeric constraints, recursive schemas; minLength/maxLength accepted but unenforced | 256 strict tools per request; internal compiled-size limits; 180-second compilation timeout; unsupported features return 400 |
| Google Gemini | `response_format` type `text`, `mime_type` `application/json`, `schema` | Not documented as a separate JSON mode | Types incl. null unions; properties/required/additionalProperties; enum/format/minimum/maximum; items/prefixItems/minItems/maxItems; anyOf enforced without sibling type; oneOf behaves like anyOf; allOf ignored | Very large or deeply nested schemas may be rejected; minLength/maxLength/minProperties/maxProperties/uniqueItems/contains ignored |
| Mistral | `response_format` `json_schema` with `schema`, `name`, `strict: true` | `response_format` `{type: "json_object"}` | Pydantic, Zod or JSON Schema; parsed or raw output via SDK; schema line prepended to system prompt | JSON mode needs "JSON" in prompt and does not guarantee schema adherence; max 128 tools per request |
| DeepSeek | No strict schema-driven format documented | `response_format` `{'type': 'json_object'}` | Prompt must include the word "json" and a format example | Set `max_tokens` to avoid truncation; unrecognized JSON replaced with spaces (U+0020) |

## Limits and implementation notes

- **Strictness differs by provider.** OpenAI and Anthropic document strict modes with explicit schema errors; Gemini uses constrained decoding but ignores several keywords; Mistral recommends schema-driven custom outputs over JSON mode; DeepSeek guarantees valid JSON but not schema adherence.
- **Unsupported schema features fail loudly or silently.** Anthropic returns 400 errors for unsupported features and unenforced string lengths; Gemini ignores `allOf` and several counting constraints; OpenAI errors on unsupported composition keywords when `strict: true` is set.
- **Schema changes interact with prompt caching.** On Anthropic, changing `output_config.format` invalidates any prompt cache for that conversation thread.
- **Structured output is not tool safety.** Strict tool use validates tool inputs, but tool approvals and sandboxing remain separate controls; see [MCP Server Authentication: OAuth 2.1, DCR and CIMD](https://plainreference.com/articles/mcp-server-authentication-oauth-cimd-dcr/) for the authorization side of tool use.

Download the full comparison as [CSV](https://plainreference.com/data/structured-outputs-matrix-2026-12.csv) or [JSON](https://plainreference.com/data/structured-outputs-matrix-2026-12.json), with entry points, JSON mode behavior, schema subsets, strict-mode limits, error handling, primary source URLs and a verified date of December 2026.

## Machine-readable data

- [structured-outputs-matrix-2026-12.csv](https://plainreference.com/data/structured-outputs-matrix-2026-12.csv) (text/csv, 5 rows, 13129 bytes, sha256:de66e28cc291d9fa0256cded03767671016f8843c254b1c2a64534b410be046b)
- [structured-outputs-matrix-2026-12.json](https://plainreference.com/data/structured-outputs-matrix-2026-12.json) (application/json, 14884 bytes, sha256:ccfc6836a98ad08ca5d9cfff8b65f82989d6dc5b9d3c9601ddcc25bf08452aa9)

## Sources

1. [OpenAI docs: Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs.md)
2. [Anthropic docs: Structured outputs](https://docs.anthropic.com/en/docs/build-with-claude/structured-outputs.md)
3. [Anthropic docs: Structured outputs schema rules](https://docs.anthropic.com/en/docs/build-with-claude/structured-outputs/schema-rules.md)
4. [Anthropic docs: Strict tool use](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/strict-tool-use.md)
5. [Anthropic docs: Structured outputs troubleshooting](https://docs.anthropic.com/en/docs/build-with-claude/structured-outputs/troubleshooting.md)
6. [Anthropic docs: Structured outputs on Claude 5.5 and earlier](https://docs.anthropic.com/en/docs/build-with-claude/structured-outputs/earlier-models.md)
7. [Google Gemini API docs: Structured outputs](https://ai.google.dev/gemini-api/docs/structured-output)
8. [Mistral docs: Structured Outputs overview](https://docs.mistral.ai/inference/conversations/structured-output.md)
9. [Mistral docs: Custom Structured Outputs](https://docs.mistral.ai/inference/conversations/structured-output/custom.md)
10. [Mistral docs: JSON Mode](https://docs.mistral.ai/inference/conversations/structured-output/json-mode.md)
11. [Mistral docs: Model features and specifications](https://docs.mistral.ai/inference/model-features.md)
12. [Mistral docs: Known limitations](https://docs.mistral.ai/resources/known-limitations.md)
13. [DeepSeek API docs: JSON Output](https://api-docs.deepseek.com/guides/json_mode)
14. [DeepSeek API docs: Tool Calls](https://api-docs.deepseek.com/guides/tool_calls)
15. [DeepSeek API docs: Models and Pricing](https://api-docs.deepseek.com/quick_start/pricing)

## Cite this page

PlainReference. "Structured Outputs Across LLM Providers: JSON Schema and Strict Mode." Published 2026-12-31. https://plainreference.com/articles/structured-outputs-across-llm-providers/
