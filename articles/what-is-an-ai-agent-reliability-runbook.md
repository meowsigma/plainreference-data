# What Is an AI Agent Reliability Runbook?

> An AI agent reliability runbook is the document that says how you know an agent is working, how you detect failure, and what to do when it breaks.

Published: 2026-12-08
Fact-checked against sources: 2026-12-08
Tags: ai-agents, local-ai
Canonical: https://plainreference.com/articles/what-is-an-ai-agent-reliability-runbook/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

An AI agent reliability runbook is the operating document behind an AI agent in production: it defines what "working correctly" means (an evaluation set), how failure gets noticed (monitoring and probes), and who does what when it breaks (escalation steps with named commands and owners). The word borrows from site-reliability practice, where an incident response process exists so that a human does not have to invent the next step under pressure, as the Google SRE Workbook describes for incidents generally.

The term shows up in job posts and proposals for AI agent operations work. As of December 2026, the Agent Ops Jobs board alone lists 49 fractional and contract agent-operations roles, and its own skill tags lean that way: 17 roles tagged evals, 5 tagged agent reliability, 6 tagged guardrails. Whatever the wording, the ask reduces to three things: a test you trust, an alarm you can hear, and a written next move.

## The three parts

**1. An evaluation set (the eval set).** A fixed set of inputs with known-good outputs that the agent is re-run against on a schedule. OpenAI's evaluation best-practices guide lays out this shape directly: define the eval objective, collect a dataset, define eval metrics, run and compare evals, and "continuously evaluate", running evals on every change and "grow the eval set over time". For an agent, the set covers both model behavior (does it still answer correctly) and tool behavior (do its integrations still return what it expects). An eval set is what lets you say "the agent is fine" as a measured fact instead of a feeling.

**2. Monitoring and probes.** Continuous signals that something changed: error rates, latency, refusals, silent stalls, and the failure classes specific to LLM applications that OWASP catalogs in its Top 10 for LLM Applications, such as output handling failures and excessive agency. Monitoring differs from evals in one important way: evals answer "does the agent still do the task," while probes answer "is anything on fire right now." A production agent needs both, on clocks, not on call.

**3. The written next move.** The runbook proper: for each detected failure class, a named action, the exact command or person it goes to, and a stopping rule (when to roll back, when to page a human). The SRE Workbook's incident-response guidance is the template: prepare the process before the incident, so the response is a step from a list rather than improvisation. For AI agents this includes model- and hardware-specific moves: fall back to the last known-good configuration, reload a pinned version, drain traffic, and record what happened.

## What a real one looks like

A concrete skeleton, the kind that satisfies the "eval set, monitoring, runbook" ask:

| Section | Question it answers | Example entry |
|---|---|---|
| Eval set | Does it still do the job? | 3 fixed probes (arithmetic, OCR codeword, long-context codeword) run every round; pass/fail stored per round |
| Monitoring | Is anything on fire? | Engine log watched for out-of-memory events; GPU watched for hardware errors; a timer check that probes actually fired |
| Escalation | Who moves, and how? | Red round: re-run once to rule out contention; still red: page the owner with the last passing round and the failing probe name |
| Stopping rule | When do we stop touching it? | Never restart a loading engine; keep a pinned known-good configuration and a one-command rollback |

The bar that separates a real runbook from a slide: every entry is executable or nameable. "Monitor the model" is not a runbook entry. "Run probe set X every round; on fail, re-run once; on second fail, page the owner with the round id" is.

## A worked example with public records

The editor runs one of these on a single RTX 3090 box serving a resident local inference engine 24/7 (the hardware setup is described in this site's [RTX 3090 local LLM speed benchmarks](https://plainreference.com/articles/rtx-3090-local-llm-speed-benchmarks-november/)). The reliability runbook there is three fixed probes (arithmetic, image OCR of a codeword, long-context codeword recall) plus log watches, armed on timers. The retained records for two rounds on 2026-12-06, including the commands used and a SHA-256 pin for each retained result file, are published as a dataset at [/data/agentops-runbook-demo/manifest.json](https://plainreference.com/data/agentops-runbook-demo/manifest.json). One round exited `all_pass=false` on the cache-reuse gate while all content probes passed; the runbook's escalation step (re-run once to rule out contention) produced a green rerun with no human on the box, and the red run's verbatim journal lines ship with the dataset as `incident-292-journal-excerpt.txt`. That is the whole point of the document: the response was written down before the failure.

The same discipline applies when the agent talks to tools and other agents over protocols like MCP (see [What is the Model Context Protocol?](https://plainreference.com/articles/what-is-model-context-protocol-mcp/)): each integration is its own probe, because a silent tool failure looks exactly like a model failure from the outside.

## Why buyers ask for it

Contract postings for agent-operations roles are easy to evaluate because the three deliverables are checkable: an evaluator can ask "show me the eval set," "what did the alarm fire on last week," and "what did the runbook say to do," and get a concrete answer or a blank look. Unlike a model ranking, the runbook survives model changes: swap the model, re-run the probes, read the alarms. The editor's view: when hiring for agent reliability, ask to see the document, not a brand name.

If you are writing your first one, start small: three probes that answer "is it up, is it correct, is it fast enough," one clock that fires them, and one page that tells a human what the last passing round was. Everything else is refinement.

## Machine-readable data

- [manifest.json](https://plainreference.com/data/agentops-runbook-demo/manifest.json) (application/json, 2249 bytes, sha256:9ceb87717f889d1bad988e9b522137f79e3da82442d8438ce4a0159da7780a36)

## Sources

1. [OpenAI Platform documentation: Evaluation best practices](https://platform.openai.com/docs/guides/evaluation-best-practices)
2. [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
3. [OWASP GenAI: LLM Top 10 (canonical list)](https://genai.owasp.org/llm-top-10/)
4. [Google SRE Workbook: Incident Response](https://sre.google/workbook/incident-response/)
5. [Agent Ops Jobs: fractional Agent Ops, LLM ops and automation contract board](https://agentopsboard.com)

## Cite this page

PlainReference. "What Is an AI Agent Reliability Runbook?." Published 2026-12-08. https://plainreference.com/articles/what-is-an-ai-agent-reliability-runbook/
