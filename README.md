<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

<div align="center">

# AgentOrch

### The agentic orchestration platform for production AI agents

**Five agents. One customer escalation. One durable, auditable workflow.**

[Console tour](docs/console-tour.md) · [Agentic assets](docs/agentic-assets.md) ·
[Workflow reference](docs/workflow-reference.md) · [API](docs/api.md) ·
[Comparison](docs/comparison.md) · [Request a demo](mailto:vimaleshbe@gmail.com)

</div>

<p align="center">
  <img src="media/agentorch-console-tour.gif" alt="AgentOrch Console tour: a five-agent customer escalation workflow" width="100%" />
</p>

<p align="center">
  <a href="media/agentorch-console-tour.mp4">Watch the full-quality recording</a>
</p>

> **This is the public showcase repository.** It contains documentation, images,
> a recording, and example JSON — not the platform source. For a walkthrough,
> access, or commercial licensing, email
> **[vimaleshbe@gmail.com](mailto:vimaleshbe@gmail.com)**.

## The use case

A customer was charged twice and cannot reset their password. Instead of one
general-purpose agent, AgentOrch fans the work out to specialists, joins their
findings, drafts the reply, and sends it to a human reviewer.

```mermaid
flowchart LR
    S([Escalation]) --> I[Intake Analyst<br/>classify + triage]
    I --> F{{Parallel fan-out}}

    F --> B[Billing Analyst<br/>charges + refund policy]
    F --> T[Technical Analyst<br/>access + troubleshooting]
    F --> P[Policy Analyst<br/>risk + compliance]

    B --> J{{Join findings}}
    T --> J
    P --> J

    J --> R[Response Writer<br/>synthesize reply]
    R --> H[Human Review<br/>reviewers]
    H --> D{Approved?}
    D -->|yes| E([Send reply])
    D -->|no| X([Escalate])
```

### Five agents

| Agent | Responsibility | Skills | MCP tools |
| --- | --- | --- | --- |
| **Intake Analyst** | Classifies the request, urgency, impact, and what specialists should investigate | `support-triage` | — |
| **Billing Analyst** | Duplicate charge, refund eligibility, invoice and subscription context | — | `lookup_customer`, `list_recent_orders`, `check_refund_policy` |
| **Technical Analyst** | Access, password reset, likely technical causes, diagnostics | — | `lookup_customer`, `search_knowledge` |
| **Policy Analyst** | Refund/credit policy, privacy, security, promises the reply must not make | — | `search_knowledge`, `check_refund_policy` |
| **Response Writer** | Synthesizes all findings into one careful customer reply | `support-triage` | — |

Each agent gets only the tools it needs. The MCP server is not exposed as a
single all-or-nothing integration.

## What the demo proves

| Capability | In this workflow |
| --- | --- |
| **Multi-agent orchestration** | Five agents in one durable instance |
| **Parallel fan-out and join** | Billing, technical, and policy run concurrently; the join waits for all three |
| **Agent registry** | Five versioned definitions with prompts, models, skills, MCP tools, and guardrails |
| **Skills registry** | `support-triage` loaded into intake and response writing |
| **MCP tool scoping** | Each specialist sees only its own tools |
| **Model and connection registry** | `opencode-chat` served by `litellm-local`; no provider details in the workflow JSON |
| **Human-in-the-loop** | A reviewer sees all findings and the draft before approval |
| **Audit** | Every agent turn, tool call, usage record, and instance event is persisted |

The demo seeds two runs:

- one **waiting for human review**
- one **approved and completed**

## Screenshots

### The workflow

![Customer Escalation Triage workflow graph](images/console-workflows.png)

The graph is a versioned JSON DAG. Intake runs first, three specialists run in
parallel, and the join waits for all of them before the response writer starts.

### The agents

![Five versioned agents in the Agentic registry](images/console-agents.png)

Each agent is an immutable version with its own model, prompt, skills, MCP
tools, and guardrails. Deployments pin the resolved version.

### Scoped MCP tools

![Billing agent wizard with three MCP tools selected](images/console-agent-editor.png)

The billing agent gets `lookup_customer`, `list_recent_orders`, and
`check_refund_policy`. The technical and policy agents get different tools.

### Human review with full context

![Human review task with specialist findings and the draft](images/console-human-tasks.png)

The reviewer sees the request, the intake agent's init props and session, all
three specialist outputs, and the drafted reply before approving or rejecting.
Long values are truncated to three lines; the eye icon opens the full value and
pretty-prints JSON.

![Expanded intake agent session as formatted JSON](images/console-human-variable-expanded.png)

### Live execution tokens

![Three parallel agents running with green tokens](images/console-instance-running.png)

The instance graph shows execution directly above each task:

- **green Running** — the task is executing right now
- **amber Waiting for human** — a durable human task is open
- **gray Completed** — the task is finished, not live
- **red Incident** — the task failed

The three specialists show green tokens at the same time because the parallel
gateway activates all three jobs together.

![Failed task with a red Incident token](images/console-instance-incident.png)

### Auditable execution

![Completed multi-agent instance with variables and history](images/console-instance.png)

Every element, variable, agent session, tool call, and event is available on the
instance page.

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
separate processes. PostgreSQL is the source of truth; Redis provides
low-latency dispatch wake-ups.

See [Architecture](docs/architecture.md).

## How AgentOrch compares

AgentOrch is not a drop-in replacement for a graph library, a tracing service,
or an automation canvas. It combines the execution model, agent registry,
model/connection registry, tool governance, durable human work, and run-level
audit in one deployable control plane.

The [comparison guide](docs/comparison.md) covers **LangGraph + LangSmith**,
**n8n**, **Temporal**, **CrewAI / AutoGen**, and **Dify / Flowise** — where each
is strong, and where AgentOrch fits.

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
| [Demo scenarios](docs/demo-scenarios.md) | The customer escalation workflow and its two runs |
| [Comparison](docs/comparison.md) | AgentOrch vs other agentic orchestration platforms |
| [Examples](examples/README.md) | The workflow, five agents, skill, MCP, model, and connection JSON |
| [FAQ](docs/faq.md) | Source access, providers, secrets, licensing, and contact |

## About this repository

This repository is intentionally **documentation, images, a recording, and
example JSON only**. It is the public-facing view of AgentOrch. The platform
source, deployment configuration, and worker applications are not published
here.

## Contact

For a demo, architecture walkthrough, access to the source, or commercial
licensing:

**Vimalesh Jeyavelmani**  
**[vimaleshbe@gmail.com](mailto:vimaleshbe@gmail.com)**  
GitHub: [@vibe-coderr](https://github.com/vibe-coderr)

## License and trademark

Documentation, images, and the recording are licensed under the **GNU Affero
General Public License v3.0** (`LICENSE`). See `NOTICE`, `PROVENANCE.md`, and
`TRADEMARK.md`.

AgentOrch and the AgentOrch logo are trademarks of the project owner. The name
and logo may not be used to imply endorsement or to brand a derived product
without permission.
