# How to use multi-agent handoffs in the OpenAI Agents SDK

> A handoff in the OpenAI Agents SDK moves the conversation from one agent to another with a special tool call. How they work, with code, and when to use them.

Published: 2026-12-15 · Updated: 2026-12-19
Fact-checked against sources: 2026-12-19
Tags: multi-agent, ai-agents
Canonical: https://plainreference.com/articles/openai-agents-sdk-multi-agent-handoffs/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

A handoff in the OpenAI Agents SDK is a way for one agent to pass an ongoing conversation to a different agent. Instead of the first agent answering everything, it recognizes the task belongs to a specialist — a billing agent, a sales agent, a code-review agent — and transfers control. From that point, the specialist stays active until another handoff or the end of the run.

The OpenAI Agents SDK is OpenAI's open-source framework for building agent applications, available for Python and for JavaScript/TypeScript. Its multi-agent docs contrast orchestrating via code with letting the LLM make decisions; under LLM-driven orchestration, they highlight two core SDK patterns: **handoffs**, where control of the conversation moves to another agent, and **agents-as-tools**, where a coordinating agent stays in charge and calls other agents as tools. This article covers handoffs: what they are, how to set one up, and when to pick them over the alternative.

## What a handoff actually is under the hood

A handoff is implemented as a special tool call. When you attach a handoff to an agent, the SDK exposes it to the model as a callable tool whose default name follows the pattern `transfer_to_<agent_name>` unless overridden. By default, a handoff returns the target agent (running any configured `on_handoff` / `onHandoff` callback and `input_type` / `inputType` schema parsing, validated locally in Python or in JS/TS when using a Zod or supported Standard Schema rather than raw JSON Schema) and passes the full conversation history unless modified (in Python, via `input_filter`, `RunConfig.handoff_input_filter`, or `nest_handoff_history` — optionally with `RunConfig.handoff_history_mapper` when `nest_handoff_history=True`; in JS/TS, via `inputFilter` or `Runner` `handoffInputFilter`).

That single design choice has two practical consequences:

- **The model decides.** Because the handoff is a tool the LLM can call, the triage agent chooses when to transfer based on its instructions and the user's message. You steer the decision with prompt text ("If the user asks about refunds, transfer to the refunds agent").
- **The conversation is shared.** The receiving agent sees the exchange that happened before the transfer, so the user does not have to repeat themselves.

## A minimal handoff in Python

The Python package is `openai-agents` (imported as `agents`). The smallest useful handoff needs two agents and a Runner:

```python
from agents import Agent, Runner

billing_agent = Agent(
    name="Billing agent",
    instructions="You answer questions about invoices and payments.",
)

triage_agent = Agent(
    name="Triage agent",
    instructions=(
        "You route user questions. If the question is about billing, "
        "transfer to the Billing agent. Otherwise answer briefly yourself."
    ),
    handoffs=[billing_agent],
)

result = Runner.run_sync(triage_agent, "Why was I charged twice last month?")
print(result.final_output)
```

Passing an agent into the `handoffs=[...]` list is shorthand: every agent's `handoffs` param takes an `Agent` directly or a customized `Handoff` object. The run result's `last_agent` field contains the last agent that ran — often the best agent to reuse for the next user turn — so after a transfer it reports the billing agent, not the triage agent. A handoff does not automatically return control to the previous agent: register a handoff back if you want the specialist to be able to transfer back. Once an agent produces final output, the run ends.

## Customizing a handoff with handoff()

For more control, wrap the target in the `handoff()` helper, which accepts the receiving agent plus options:

- **`tool_name_override` / `tool_description_override`** — rename the generated tool and supply your own description to guide when the model picks that handoff.
- **`on_handoff`** — a callback that fires when the handoff is invoked, useful for kicking off data fetching as soon as you know a transfer is happening. It receives the agent context and, when you set `input_type`, a parsed payload validated from the model's JSON arguments against that schema (for example, a Pydantic model instance in Python carrying a `reason` or `priority` supplied by the triage model).
- **`input_filter`** — controls how much of the prior conversation history the receiving agent sees. By default the new agent gets to see the entire previous conversation history; an input filter receives that history as a `HandoffInputData` object and returns a new one, so you can prune or reshape what the specialist starts with (the SDK ships helpers such as `remove_all_tools`, which removes structured tool items without redacting text already copied into ordinary messages). In Python, handoff input filters do not apply to server-managed conversations (`conversation_id`, `previous_response_id`, or `auto_previous_response_id`).
- **`is_enabled`** — a boolean or function that exposes the handoff only when it should be available, letting you enable or disable a route at runtime.

The `handoff()` helper always transfers control to the specific agent you wrapped; if there are multiple possible destinations, register one handoff per destination and let the model choose among them.

## Handoffs vs agents-as-tools: which one to use

The SDK's orchestration guide frames the choice as who keeps control of the conversation:

| | Handoff | Agent as tool |
|---|---|---|
| Who replies to the user after the call | The receiving agent | The original orchestrator |
| How it's triggered | Model calls `transfer_to_<agent_name>` (by default) | Model calls a normal-looking tool |
| Conversation history | Shared with the new agent | The sub-agent works on what the orchestrator passes it |
| Good for | Specialist conversations (support triage → billing) | Translation, sub-tasks, keeping one voice |

Use a **handoff** when the specialist should speak to the user directly with its own instructions and persona — the classic case is a triage agent routing to a domain expert. Use **agents-as-tools** (in Python, expose an agent via its `as_tool()` helper; in JavaScript/TypeScript, `agent.asTool()`) when a coordinator should stay responsible for the final answer and just borrow another agent's work. The JavaScript/TypeScript SDK (`@openai/agents`) mirrors this: every agent accepts a `handoffs` option containing `Agent` instances or `Handoff` objects returned by its own `handoff()` helper, with matching options (`toolNameOverride`, `toolDescriptionOverride`, `onHandoff`, `inputFilter`, `inputType`, `isEnabled`).

Handoffs are worth reaching for even in small apps. They keep each agent's instructions narrow, making routing behavior easier to evaluate with fixed test cases — the kind of evaluation set tracked in a [reliability runbook](https://plainreference.com/articles/what-is-an-ai-agent-reliability-runbook/) for agent systems. And unlike cross-vendor protocols such as [A2A](https://plainreference.com/articles/what-is-agent2agent-a2a-protocol/), a handoff stays inside one run of one SDK: no separate agent-to-agent network hop and no agent card, just a tool call that swaps which agent handles the next turn.

## Practical tips from the docs

- **Be explicit about when to transfer.** The model routes based on your instructions, so make it clear which handoffs are available and when to use each one.
- **Keep each specialist focused.** The docs' basic examples pair a triage agent with narrowly focused specialists (such as billing, refund, or FAQ agents).
- **Watch the history the specialist gets.** Full history is the default; reach for `input_filter` (Python) or `inputFilter` (JS/TS) when a specialist should not receive prior tool calls or unrelated turns, keeping in mind Python's server-managed conversation limitation above.
- **Check which agent handled each step.** After a run completes, inspect `result.last_agent` (Python) or `result.lastAgent` (JS/TS) to see the final active agent, and inspect `HandoffOutputItem.target_agent` in `result.new_items` (Python) or items with `item.type === "handoff_output_item"` (`RunHandoffOutputItem`) and `item.targetAgent` in `result.newItems` (JS/TS) to verify completed handoffs.

Names and API behavior above are as of December 2026, from the Python and JS/TS SDK documentation; the SDK moves quickly, so re-check the docs pages cited in this article's sources when you implement.

## Sources

1. [OpenAI Agents SDK (Python) docs: Orchestration and multi-agent](https://openai.github.io/openai-agents-python/multi_agent/)
2. [OpenAI Agents SDK (Python) docs: Handoffs](https://openai.github.io/openai-agents-python/handoffs/)
3. [OpenAI Agents SDK (Python) docs: Tools](https://openai.github.io/openai-agents-python/tools/)
4. [OpenAI Agents SDK (Python) docs: Results](https://openai.github.io/openai-agents-python/results/)
5. [OpenAI Agents SDK (JS/TS) docs: Multi-agent orchestration](https://openai.github.io/openai-agents-js/guides/multi-agent/)
6. [OpenAI Agents SDK (JS/TS) docs: Handoffs](https://openai.github.io/openai-agents-js/guides/handoffs/)
7. [OpenAI Agents SDK (JS/TS) docs: Tools](https://openai.github.io/openai-agents-js/guides/tools/)
8. [OpenAI Agents SDK (JS/TS) docs: Results](https://openai.github.io/openai-agents-js/guides/results/)
9. [openai/openai-agents-python GitHub repository](https://github.com/openai/openai-agents-python)

## Cite this page

PlainReference. "How to use multi-agent handoffs in the OpenAI Agents SDK." Published 2026-12-15, updated 2026-12-19. https://plainreference.com/articles/openai-agents-sdk-multi-agent-handoffs/
