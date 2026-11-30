<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

<div align="center">

# AgentOrch

### The agentic orchestration platform for production AI agents

**Design, run, and audit agentic workflows** on versioned JSON DAGs — deterministic
tasks, LLM agents, MCP tools, gateways, and human approvals in one durable engine.

[Console tour](docs/console-tour.md) · [Agentic assets](docs/agentic-assets.md) ·
[Workflow reference](docs/workflow-reference.md) · [API](docs/api.md) ·
[Architecture](docs/architecture.md) · [Demo scenarios](docs/demo-scenarios.md) ·
[Request a demo](mailto:vimaleshbe@gmail.com)

</div>

![AgentOrch visual workflow designer](images/console-designer.png)

> **This is the public showcase repository.** It contains documentation and
> screenshots, not the platform source. For a walkthrough, access, or commercial
> licensing, email **[vimaleshbe@gmail.com](mailto:vimaleshbe@gmail.com)**.

## What is AgentOrch?

AgentOrch is a self-hosted control plane for agentic systems. It executes
versioned JSON DAGs that mix:

- **deterministic service tasks** for ordinary business logic;
- **LLM agent tasks** with versioned prompts, skills, MCP tools, reasoning, and
  an audited conversation;
- **human tasks** for approvals, reviews, and escalations that wait durably
  without holding a worker.

The engine owns state, versioning, retries, failures, dispatch, and recovery.
A dedicated agent worker owns the model loop. The Console gives operators one
place to inspect definitions, instances, variables, failures, and human work.

## Why teams look at it

| Problem | AgentOrch approach |
| --- | --- |
| Agent configuration is scattered across graphs and prompt files | A versioned agent registry with prompts, models, skills, MCP tools, guardrails, and immutable history |
| Provider keys and endpoints leak into workflow JSON | LLM connections and model aliases keep infrastructure out of workflow definitions |
| A retried agent repeats side effects | Tool-step checkpoints replay completed tool calls instead of re-executing them |
| Approvals lose the agent's context | Durable human tasks pause the workflow and resume the same agent conversation |
| Operations are a black box | Instance timelines, variables, failures, human tasks, and an operations log in one Console |
| One model provider becomes a lock-in | Provider-neutral connections and model registry; LiteLLM can act as the multi-provider gateway |

## A tour in five screens

### Versioned agents

The **Agentic → Agents** tab keeps one definition for model, prompt, reasoning,
skills, MCP tools, and guardrails. Definitions are immutable; changing an agent
creates the next version, and deployments pin the version they resolve.

![Agent registry with version history](images/console-agents.png)

### A guided agent wizard

Basics, model, tools, and review. Models come from the registry; skills and MCP
tools come from their own registries; each MCP tool is selected individually.

![Agent wizard on the model step](images/console-agent-model.png)

### Models and connections

A **model** is the alias an agent selects. A **connection** is where it is
served — provider, base URL, and API key. The engine passes endpoint, model, and
key to the worker only when it creates the job.

![Model registry](images/console-models.png)

![LLM connections](images/console-llm-connections.png)

### Human work that does not lose state

An agent can call `request_human_review`. The workflow pauses without holding a
thread; the task appears in the Human Tasks inbox; completing it resumes the
same conversation with the decision.

![Human task inbox with an agent draft under review](images/console-human-tasks.png)

### Run-level audit

Every agent task persists its conversation, tool calls, usage, model, and
output. Every instance keeps its variables, element history, failures, and
operations events.

![Instance detail with variables and history](images/console-instance.png)

## Agentic assets

AgentOrch separates the reusable pieces of an agent:

| Asset | What it answers | Where it lives |
| --- | --- | --- |
| **Agent** | Which prompt, model, tools, and guardrails define this agent? | Agent registry |
| **Skill** | Which reusable instructions should be loaded? | Skills registry |
| **MCP server** | Which tools can this agent call? | MCP registry with a tool allowlist |
| **Model** | Which model alias can agents select? | Model registry |
| **Connection** | Which endpoint and key serve that model? | LLM connection registry |

The chain is deliberate:

```text
workflow node → agent → model → connection
```

A workflow only references an agent. At deploy time the engine pins the agent
version and resolves the model and connection. The API key is injected into the
job payload at job creation; it is not written into the workflow definition.

See [Agentic assets](docs/agentic-assets.md) for the full model.

## Durable execution by design

PostgreSQL is the source of truth. Redis provides low-latency dispatch
wake-ups. Workers receive durable jobs over gRPC.

- Workflows and agent definitions are versioned; running instances stay pinned.
- Retries use backoff and classify failures.
- Agent tool calls are checkpointed, so a retry can replay a completed step
  without repeating the side effect.
- Human tasks and failed jobs survive restarts and worker loss.
- Operators can resolve failures, cancel instances, and inspect every event.

See [Durability and human tasks](docs/durability-and-human-tasks.md).

## Architecture at a glance

```mermaid
flowchart LR
    Console["React Console"] --> Engine["Spring Boot engine"]
    SDK["REST + gRPC SDKs"] --> Engine
    Engine --> PG[(PostgreSQL)]
    Engine --> Redis[(Redis)]
    Engine <--> Workers["Durable workers"]
    Workers --> LLM["LLM endpoint<br/>LiteLLM or OpenAI-compatible provider"]
    Workers --> MCP["MCP tools"]
    Workers --> Engine
```

One engine serves the REST API, Console, and gRPC job streams. Workers are
separate processes: Spring Boot, Python, and a dedicated Microsoft Agent
Framework worker for `agent-task`.

See [Architecture](docs/architecture.md).

## Demo scenarios

The local demo seeds nine workflows that exercise the platform end to end:

| Scenario | What it demonstrates |
| --- | --- |
| **Sequential work** | Deterministic service tasks across two workers |
| **Order fulfillment** | Exclusive gateways, branches, and a declined-payment failure |
| **Parallel enrichment** | Parallel split and durable join |
| **Inclusive routing** | Multiple conditional branches |
| **Coin flip** | Agent + skill |
| **MCP agent** | Agent tool discovery and an MCP call |
| **Agent draft review** | Agent registry, MCP tool, guardrails, and human approval |
| **Agent approval tool** | Human-in-the-loop tool call that resumes the same conversation |
| **Manager approval** | Standalone durable human task |

See [Demo scenarios](docs/demo-scenarios.md) for the expected states and what to
look for in the Console.

## Documentation

| Document | What it covers |
| --- | --- |
| [Console tour](docs/console-tour.md) | Every major Console screen, with screenshots |
| [Agentic assets](docs/agentic-assets.md) | Agents, skills, MCP tools, models, connections, and pinning |
| [Workflow reference](docs/workflow-reference.md) | The JSON DAG, node types, mappings, expressions, and limits |
| [API reference](docs/api.md) | REST endpoints, gRPC services, and job lifecycle |
| [Durability and human tasks](docs/durability-and-human-tasks.md) | Checkpoints, retries, durable waits, and agent HITL |
| [Operations and security](docs/operations-and-security.md) | Health, scaling, credentials, recovery, and hardening |
| [Architecture](docs/architecture.md) | Components, execution flow, and operational model |
| [Demo scenarios](docs/demo-scenarios.md) | The nine demo workflows and what each proves |
| [Examples](examples/README.md) | Workflow, skill, agent, model, and connection JSON |
| [FAQ](docs/faq.md) | Source access, providers, secrets, licensing, and contact |

## About this repository

This repository is intentionally **documentation, images, and example JSON only**.
It is the public-facing view of AgentOrch: a place to understand the product,
review the Console experience, and decide whether to go deeper. The
[`examples/`](examples/README.md) folder contains the workflow and registry
payloads used by the demo; it does not contain platform source.

The platform source, deployment configuration, and example applications are not
published here.

## Contact

For a demo, architecture walkthrough, access to the source, or commercial
licensing:

**Vimalesh Jeyavelmani**  
**[vimaleshbe@gmail.com](mailto:vimaleshbe@gmail.com)**  
GitHub: [@vibe-coderr](https://github.com/vibe-coderr)

## License and trademark

Documentation and images in this repository are licensed under the
**GNU Affero General Public License v3.0** (`LICENSE`). See `NOTICE`,
`PROVENANCE.md`, and `TRADEMARK.md`.

AgentOrch and the AgentOrch logo are trademarks of the project owner. The name
and logo may not be used to imply endorsement or to brand a derived product
without permission.
