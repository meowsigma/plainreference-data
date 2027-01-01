# AI Agent Observability and Evaluation Tools Compared (December 2026)

> How LangSmith, Langfuse, Arize Phoenix, Braintrust, W&B Weave, Helicone and AgentOps trace and evaluate AI agents as of December 2026 (CSV).

Published: 2026-12-27
Fact-checked against sources: 2026-12-27
Tags: ai-agents, agent-tools, dev-tools
Canonical: https://plainreference.com/articles/ai-observability-eval-tools-matrix/
Publisher: PlainReference (editorial policy: https://plainreference.com/about/)
Editor: Blake

AI agent observability records what happened during a request - prompts, model calls, tool calls, retrieval steps, token counts, cost and latency - and evaluation scores that evidence against curated datasets or live traffic. As of December 2026, LangSmith, Langfuse, Arize Phoenix, Braintrust, W&B Weave, Helicone and AgentOps each cover part or all of that loop, but they differ in where data is stored, how OpenTelemetry enters the pipeline and whether the platform runs evaluations itself or only stores scores reported by other frameworks. This reference compares those differences field by field, and the full table is downloadable as CSV and JSON at the end.

## Tracing, evaluation and prompt management are separate jobs

Langfuse's documentation separates the terms cleanly. Observability is "the broader capability of understanding the internal state of your system from its outputs" and encompasses tracing, metrics and logging. Tracing is a specific technique that records the flow of a request through a system "preserving causal relationships between operations." For LLM applications, Langfuse calls tracing the most important observability tool because it captures the full context of each request, including prompts, responses, tool calls and their relationships.

Evaluation builds on that evidence. LangSmith splits evaluation into two modes. Offline evaluations are for pre-deployment testing: benchmarking versions and comparing performers against datasets, which are curated test cases with reference outputs. Online evaluations are for production monitoring: tracking quality continuously on live traffic, where the targets are runs and threads from tracing, without reference outputs. LangSmith describes the lifecycle as offline evaluation during development, online evaluation after initial deployment, and continuous improvement, where online evaluations surface issues that become offline test cases.

Arize Phoenix describes a similar loop from the other direction: "Trace every agent run, and score it with evaluators, human annotation, and user feedback. Save the runs that fail as dataset examples, then run an experiment to evaluate a change to your agent on them. Ship the change when it passes." Phoenix project evaluators keep scoring new traffic so each change is measured against live behavior.

Braintrust frames the same cycle as a workflow: capture traces (requests, model and tool calls, outputs, cost and latency); find problems in traces or with Patterns, which surface recurring issues with supporting evidence; turn failures and successful requests into a dataset; write scorers; test changes against the dataset and compare experiments; and score new traces to monitor quality, cost and latency. Its online scoring runs asynchronously in the background without adding latency to the application.

W&B Weave lists six core capabilities: visibility into agent sessions and multi-turn conversations or into individual function calls, systematic evaluation against curated test cases, version tracking for prompts, models and data, experimentation with prompt and model comparisons, feedback collection for human judgments, and monitoring in production with guardrails and scorers.

Prompt management sits beside tracing and evaluation on most of these platforms. Langfuse versions prompts and runs experiments; Phoenix stores prompts with versions and tags and supports decisions; Braintrust treats prompts as versioned objects that can be authored, templated, tested and rolled out to production without redeploying the app; Helicone documents prompt management for deploying prompts without code changes.

## The vendor-neutral layer: OpenTelemetry GenAI conventions

The OpenTelemetry documentation page for Generative AI semantic conventions now states that the conventions have moved to the OpenTelemetry GenAI semantic conventions repository and that the page is no longer maintained in the main repository. The repository says it provides semantic conventions for Generative AI, including spans, metrics and events for GenAI clients, MCP (Model Context Protocol), and provider-specific conventions such as OpenAI. Its conventions are managed with Weaver and use a schema URL of the form `https://opentelemetry.io/schemas/semconv-genai-dev/X.Y.Z-dev`.

Most of the platforms covered here plug into that layer, though the entry points differ:

- Langfuse is built on OpenTelemetry, with Python and JS/TS SDKs. Its documentation index lists OTLP/HTTP ingest at `POST /api/public/otel/v1/traces`.
- Arize Phoenix is built on OpenTelemetry and serves its UI and OTLP HTTP on port 6006 and OTLP gRPC on port 4317. OpenInference instrumentors cover Python, TypeScript, Java, Go and .NET.
- W&B Weave's agent tracing is built on OpenTelemetry and the GenAI semantic conventions. It exposes a dedicated OTLP endpoint at `https://trace.wandb.ai/agents/otel/v1/traces` (POST, `application/x-protobuf`, gzip and deflate accepted) that ingests spans into the Agents view without installing the Weave SDK.
- LangSmith supports OpenTelemetry-based tracing, including the `LANGSMITH_OTEL_ENABLED` setting and an OpenTelemetry Collector fanout that routes one stream of spans to multiple observability backends.
- AgentOps is built on OpenTelemetry, and its self-hosted stack includes an OpenTelemetry Collector.
- Braintrust's integrations include OpenTelemetry: its docs describe sending traces from existing Langfuse instrumentation to Braintrust using OpenTelemetry.
- Helicone offers an OpenLLMetry async integration and a HeliconeAsyncLogger that log traces without placing Helicone in the app's critical path.

## What each platform records in traces

LangSmith records every unit of work an agent performs - a model call, a tool invocation, a retrieval - as a run, which it compares to an OpenTelemetry span. Runs for a single operation form a trace, bound by a unique trace ID. Multi-turn sessions are linked as threads by passing a `thread_id` metadata key. A trajectory flattens the session's messages into an ordered list. Each agent's traces land in one of four environments: Production, Staging, Development or Local. Feedback entries bind a tag and score to a run, and runs carry metadata, tags and user IDs. One hard limit stands out: each trace is limited to a maximum of 25,000 runs, after which LangSmith rejects additional runs for that trace.

Langfuse traces nested LLM calls, tool calls and retrieval steps, with token and cost tracking plus sessions and users. Its FAQ notes that SDKs send tracing data asynchronously in the background, queuing trace events locally and flushing them in batches so response time is not affected.

Arize Phoenix records one run of an agent step by step - model calls, retrievals, tool calls and custom code - and groups the traces of one conversation into a session. It adds up token cost per trace, session and project. Reviewers can annotate traces in the UI, and applications can log user feedback on the span that produced an answer.

Braintrust captures traces with model and tool calls, outputs, cost and latency, built on Brainstore, which its docs describe as the observability database. Patterns surface recurring problems with supporting evidence, and Loop is an in-app agent that can ask follow-up questions about production traces, create datasets and scorers from what it finds, compare experiments, configure monitoring and schedule recurring investigations.

W&B Weave's tracing system is built on four concepts: Ops, Calls, Traces and Threads. An Op is a versioned tracked function; decorating with `@weave.op()` in Python or wrapping with `weave.op()` in TypeScript captures code, inputs, outputs and execution metadata. Built-in agent integrations trace sessions, turns, LLM calls and tool calls in the Agents view. Note that Weave's agent tracing workflows are also available in CoreWeave Agent Lens, described as the successor to Weights & Biases Weave, and Ops and Calls recorded with `weave.op` appear only in the Weave Traces tab, not in Agent Lens or the Weave Agents tab.

Helicone takes a gateway-first approach: its AI Gateway offers access to 100+ models through a single unified API with zero markup credits, used by pointing the OpenAI SDK at the gateway URL, plus a bring-your-own-keys observability-only mode. Requests logged through the gateway appear with costs, latency and errors tracked; the platform documents session-based agent debugging, prompt management and cost tracking.

AgentOps records each execution of a program as a session. After two lines of SDK setup, `agentops.init()` automatically identifies installed LLM providers and instruments their API calls. The decorators system adds tracing to existing functions and creates hierarchical spans. Integrations listed in its docs cover AG2, Agno, AutoGen, CrewAI, Google ADK, Haystack, LangChain, OpenAI Agents (Python and TypeScript), Smolagents, Anthropic, Google Generative AI, OpenAI, LiteLLM, Watsonx, x.AI, Mem0 and Memori, with Python and TypeScript SDKs.

## How each platform scores outputs

LangSmith evaluators come in human, code, LLM-as-judge, decision model and pairwise forms. Offline evaluations run on datasets and examples; experiments capture outputs, evaluator scores and execution traces for every example, and experiments on the same dataset can be compared side by side. Online evaluators run on production runs and threads, and annotation queues let people label traces inline.

Langfuse supports both online evaluation of production traffic and offline experiments on datasets. Evaluator options include LLM-as-a-judge, code evaluators, decision-model evaluators and human annotation queues, plus scores submitted through its API or SDK. Its docs describe experiments that compare prompts, models, or code variants and CI/CD experiments that block deploys on regressions.

Arize Phoenix project evaluators score new spans, traces or sessions as they arrive, using an LLM, code, built-in or decision evaluator, with a filter and sampling rate choosing what gets scored. Each result is saved as an annotation (a label, score or both). Phoenix also runs experiments over datasets, compares two experiments to see which examples a change fixed or broke, tests prompt versions side by side in the playground, and writes evaluations as tests using pytest, Vitest or Jest, or Harbor tasks, with a failed test or pass rate below threshold failing the CI job.

Braintrust evaluators include scorers, classifiers and facets, pre-built Autoevals for tasks such as factuality checking, semantic similarity and format validation, custom code evaluators, and LLM-as-a-judge evaluators. Braintrust's datasets are versioned collections of test cases. Playgrounds prototype prompts, swap models and test scorers interactively. Online scoring runs evaluations asynchronously in the background without adding latency to the application.

W&B Weave centers evaluation on an Evaluation object that defines a Dataset or list of dictionaries for test examples plus one or more scoring functions, and can run against a Model object or a custom function wrapped with `weave.op`. Its docs cite a standardized `LLMJudge` class as an example evaluator, and Weave's capability list also covers prompt and model experimentation and feedback collection.

Helicone takes a different stance. Its Eval Scores page states plainly that Helicone does not run evaluations for you and is not an evaluation framework; instead it provides a centralized place to report and analyze evaluation results from frameworks such as Ragas, LangSmith or custom evaluations. Helicone also documents datasets for building evaluation sets and a Ragas integration for evaluating Retrieval-Augmented Generation pipelines.

AgentOps' pages fetched for this reference cover sessions, traces, spans, tags, decorators, dashboards and self-hosting; no standalone evaluation suite is documented there.

## Deployment, self-hosting and licensing

The hosting question matters most for teams that cannot send traces to a third-party service. Here is where each platform sits.

| Platform | Vendor | Deployment | Runs evaluations itself |
|---|---|---|---|
| LangSmith | LangChain | Hosted GCP/AWS endpoints, BYOC, or self-hosted Kubernetes as an Enterprise add-on | Yes - offline datasets and experiments plus online evaluators |
| Langfuse | Langfuse, ClickHouse | Cloud (US, EU, Japan or HIPAA-compliant US) or self-hosted Docker/Kubernetes, MIT core | Yes - online judges and code evaluators, datasets, experiments |
| Arize Phoenix | Arize AI | Free self-host from terminal to Kubernetes, Helm, AWS, Azure and one-click cloud templates | Yes - project evaluators, datasets, experiments, CI tests |
| Braintrust | Braintrust | Hosted SaaS; BYOC on Enterprise | Yes - scorers, Autoevals, LLM-as-judge, datasets, experiments, online scoring |
| W&B Weave | Weights & Biases / CoreWeave | CoreWeave Forge cloud; Agent Lens successor | Yes - Evaluation object with Dataset and scorers, run against a Model or weave.op function |
| Helicone | Helicone | Hosted AI Gateway or self-hosted manual, Docker, Kubernetes, cloud | No - stores scores reported from Ragas, LangSmith or custom frameworks |
| AgentOps | AgentOps | Hosted dashboard or self-hosted backend services | No standalone evaluation suite documented |
| OpenTelemetry GenAI conventions | OpenTelemetry | Specification, not hosted | Not applicable |

LangSmith's OpenTelemetry guide lists deployment-specific OTLP endpoints for GCP US, GCP EU, GCP APAC, AWS US, BYOC and self-hosted. The self-hosted docs describe self-hosted LangSmith as an add-on to the Enterprise plan that runs in the customer's own Kubernetes cluster, with observability, evaluation, prompt engineering, Insights and Engine chat included in the base installation and a license key required.

Langfuse's core platform is MIT-licensed under its self-hosted pricing page: "Open Source includes all core platform features under the MIT license with community support." Self-hosting runs on PostgreSQL, ClickHouse, Redis or Valkey and S3/blob storage, with Docker Compose for small single-VM deployments and Kubernetes Helm or AWS/Azure/GCP templates for production. Enterprise and Government license keys unlock add-ons such as project-level RBAC, data retention policies, audit logs, SCIM and organization management APIs. Cloud pricing lists Hobby as free with 50k units/month, Core at $29/month and Pro at $199/month. Langfuse pricing states that data is stored in the US, EU, Japan or the HIPAA-compliant US region depending on the selection.

Arize Phoenix is free to self-host, with "no license fees, no usage limits, no feature gates," and its self-hosting page says data stays in the infrastructure and can be fully air-gapped. Deployment cards cover terminal CLI, Docker/Compose, Kubernetes, Helm charts, AWS CloudFormation, Railway, Render, Google Cloud Run and Azure. Locally, `uvx arize-phoenix serve` or `docker run -p 6006:6006 -p 4317:4317 arizephoenix/phoenix:latest` starts it. Phoenix docs point to Arize AX for an on-premise or self-hosted enterprise option with Arize support.

Braintrust's plans page lists Starter at a $0 platform fee with usage limits, Pro at $249/month, and Enterprise at custom pricing with advanced security and compliance features, flexible deployment options including BYOC, and dedicated support. Starter and Pro are hosted plans.

W&B Weave is documented around CoreWeave Forge accounts and API keys, and the pages fetched for this reference do not document a self-hosted deployment option.

Helicone documents self-hosting through manual installation, Docker Compose, Kubernetes Helm charts and cloud deployment. AgentOps documents self-hosting through native development, Docker Compose and backend setup, with an architecture that includes a FastAPI API server, a Next.js dashboard, Supabase (PostgreSQL) and ClickHouse for analytics, an OpenTelemetry Collector, Supabase Auth and storage, and optional Payment processing via Stripe.

## Choosing by workflow and data constraints

Teams differ on which constraint dominates, and the docs make the trade-offs fairly clear.

For data that must stay inside your own infrastructure, Phoenix and Langfuse are the strongest documented options. Phoenix states that self-hosting is free with no feature gates and can be fully air-gapped. Langfuse self-hosting keeps traces, prompts and evaluation data in your own deployment while the core is MIT-licensed. Helicone and AgentOps also document self-hosted deployments, though Helicone's self-hosting support points to its Discord community and enterprise booking for dedicated support.

For teams that gate deploys on evaluation, Phoenix documents CI tests with pytest, Vitest or Jest and Harbor tasks, and Langfuse documents CI/CD experiments that block deploys on regressions. LangSmith supports running evaluations with pytest and Vitest/Jest, and its offline experiments capture outputs, evaluator scores and execution traces per example.

For teams already emitting OpenTelemetry spans, the ingest paths are concrete: Langfuse accepts OTLP/HTTP at `POST /api/public/otel/v1/traces`, Phoenix accepts OTLP HTTP on 6006 and gRPC on 4317, Weave exposes `https://trace.wandb.ai/agents/otel/v1/traces`, and LangSmith supports OpenTelemetry tracing with an optional Collector fanout. Weave's endpoint accepts protobuf payloads only, so a protobuf HTTP exporter is required.

For hosted evaluation-first workflows, Braintrust's Starter plan is free with usage limits, and its online scoring runs asynchronously in the background. LangSmith's online evaluators target production runs and threads, while its offline side covers datasets and experiments.

For instrumentation with automatic coverage of installed LLM providers, AgentOps stands out: `agentops.init()` auto-instruments installed providers, and decorators add hierarchical spans. Its fetched documentation does not describe a standalone evaluation suite, so teams that need built-in scoring should pair it with a platform that runs evaluators.

For teams that already run their own evaluation framework, Helicone is explicitly a reporting layer: it does not run evaluations and instead collects scores from frameworks such as Ragas, LangSmith or custom evaluations into one dashboard.

## Reading the matrix

The table above is a summary; the downloadable dataset keeps one row per platform with columns for deployment options, self-hosting, license and open-source status, OpenTelemetry and instrumentation, tracing model, evaluation features, prompt management, notable limits, verification date and primary source URLs.

Download the full table as [CSV](https://plainreference.com/data/ai-observability-eval-tools-matrix-2026-12.csv) or [JSON](https://plainreference.com/data/ai-observability-eval-tools-matrix-2026-12.json). For the broader reliability workflow these tools support, see the [AI agent reliability runbook](https://plainreference.com/articles/what-is-an-ai-agent-reliability-runbook/).

The dataset stores a verification date and primary source URLs for each row. Pricing figures and plan names are a December 2026 snapshot and can change. Where a page did not document a feature, the dataset says so rather than inferring it from other vendors.

## Machine-readable data

- [ai-observability-eval-tools-matrix-2026-12.csv](https://plainreference.com/data/ai-observability-eval-tools-matrix-2026-12.csv) (text/csv, 8 rows, 10704 bytes, sha256:38db15893a38a4a614452817a0fdf34289692ce486477cb251724e39bdb5a90a)
- [ai-observability-eval-tools-matrix-2026-12.json](https://plainreference.com/data/ai-observability-eval-tools-matrix-2026-12.json) (application/json, 13708 bytes, sha256:772ec942dde94eb7c374c20a52df06f3fe26824af046456f995e627476023400)

## Sources

1. [LangSmith docs: Observability concepts](https://docs.langchain.com/langsmith/observability-concepts)
2. [LangSmith docs: Evaluation concepts](https://docs.langchain.com/langsmith/evaluation-concepts)
3. [LangSmith docs: Trace with OpenTelemetry](https://docs.langchain.com/langsmith/trace-with-opentelemetry)
4. [LangSmith docs: Self-hosted LangSmith](https://docs.langchain.com/langsmith/self-hosted)
5. [Langfuse docs: LLM Observability and Application Tracing](https://langfuse.com/docs/observability/overview)
6. [Langfuse docs: Evaluation Overview](https://langfuse.com/docs/evaluation/overview)
7. [Langfuse docs: Self-host Langfuse](https://langfuse.com/self-hosting)
8. [Langfuse docs: License keys (self-hosted)](https://langfuse.com/self-hosting/license-key)
9. [Langfuse docs: Self-hosted pricing](https://langfuse.com/pricing-self-host)
10. [Langfuse pricing](https://langfuse.com/pricing)
11. [Langfuse docs index (llms.txt)](https://langfuse.com/llms.txt)
12. [Arize Phoenix docs: What is Arize Phoenix?](https://arize.com/docs/phoenix)
13. [Arize Phoenix docs: Self-Hosting](https://arize.com/docs/phoenix/self-hosting)
14. [Arize Phoenix docs: Start Phoenix](https://arize.com/docs/phoenix/get-started)
15. [Arize Phoenix docs: Setup Tracing](https://arize.com/docs/phoenix/tracing/how-to-tracing/setup-tracing)
16. [Braintrust docs](https://docs.braintrust.dev/)
17. [Braintrust docs: Plans and limits](https://docs.braintrust.dev/plans-and-limits)
18. [Braintrust docs: Instrument your application](https://docs.braintrust.dev/instrument)
19. [Braintrust docs: Score production traces](https://docs.braintrust.dev/evaluate/score-online)
20. [Braintrust docs: Prompts](https://docs.braintrust.dev/evaluate/prompts/index)
21. [Braintrust docs: Datasets](https://docs.braintrust.dev/annotate/datasets/index)
22. [Braintrust docs: Evaluate in playgrounds](https://docs.braintrust.dev/evaluate/playgrounds)
23. [Braintrust docs: Autoevals](https://docs.braintrust.dev/evaluate/autoevals)
24. [Braintrust docs: Write scorers](https://docs.braintrust.dev/evaluate/write-scorers)
25. [Braintrust docs: Langfuse integration via OpenTelemetry](https://docs.braintrust.dev/integrations/sdk-integrations/langfuse)
26. [W&B Weave docs](https://docs.coreweave.com/products/wandb/weave)
27. [W&B Weave docs: What is Weave?](https://docs.coreweave.com/products/wandb/weave/concepts/what-is-weave)
28. [W&B Weave docs: Send OpenTelemetry spans to the Agents view](https://docs.coreweave.com/products/wandb/weave/guides/tracking/trace-agents-otel)
29. [W&B Weave docs: Evaluations overview](https://docs.coreweave.com/products/wandb/weave/guides/core-types/evaluations)
30. [W&B Weave docs: Understand Ops, Calls, and Traces](https://docs.coreweave.com/products/wandb/weave/guides/tracking/tracing)
31. [Helicone docs: Platform Overview](https://docs.helicone.ai/getting-started/platform-overview)
32. [Helicone docs: Self-Hosting Helicone](https://docs.helicone.ai/getting-started/self-host/overview)
33. [Helicone docs: Eval Scores](https://docs.helicone.ai/features/advanced-usage/scores)
34. [Helicone docs: Datasets](https://docs.helicone.ai/features/datasets)
35. [Helicone docs: OpenLLMetry Async Integration](https://docs.helicone.ai/getting-started/integration-method/openllmetry)
36. [AgentOps docs: Introduction](https://docs.agentops.ai/v2/introduction)
37. [AgentOps docs: Core Concepts](https://docs.agentops.ai/v2/concepts/core-concepts)
38. [AgentOps docs: Self-Hosting Overview](https://docs.agentops.ai/v2/self-hosting/overview)
39. [OpenTelemetry docs: Generative AI semantic conventions (moved notice)](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
40. [OpenTelemetry GenAI semantic conventions repository](https://github.com/open-telemetry/semantic-conventions-genai)

## Cite this page

PlainReference. "AI Agent Observability and Evaluation Tools Compared (December 2026)." Published 2026-12-27. https://plainreference.com/articles/ai-observability-eval-tools-matrix/
