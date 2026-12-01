<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

<div align="center">

# AgentOrch

### Durable agentic workflows for decisions that need more than one agent

**Four specialist agents. One underwriting decision. A human in control.**

[Console tour](docs/console-tour.md) · [Workflow](docs/workflow-reference.md) ·
[Agents](docs/agentic-assets.md) · [API](docs/api.md) ·
[Comparison](docs/comparison.md) · [Request a demo](mailto:vimaleshbe@gmail.com)

</div>

> **This is the public showcase repository.** It contains documentation,
> screenshots, and example JSON — not the platform source. For a walkthrough,
> access, or commercial licensing, email
> **[vimaleshbe@gmail.com](mailto:vimaleshbe@gmail.com)**.

![Unsecured loan workflow and instance list](images/console-workflows.png)

## The demo: unsecured loan underwriting

An applicant asks for INR 300,000 over 24 months. Four specialists investigate
the application in parallel. Their findings are joined, synthesized into an
underwriting memo, checked against credit policy, and routed to a credit officer
because the amount is above the auto-approval limit.

```mermaid
flowchart LR
    S([Application]) --> I[Intake agent]
    I --> N[Normalize application]
    N --> F{Parallel checks}

    F --> CB[Credit bureau]
    CB --> CA[Credit analyst]
    F --> IN[Income]
    IN --> IA[Income analyst]
    F --> BS[Bank statements]
    BS --> CFA[Cash-flow analyst]
    F --> FR[Fraud]
    FR --> FA[Fraud analyst]

    CA --> J{Join all checks}
    IA --> J
    CFA --> J
    FA --> J

    J --> U[Underwriting agent]
    U --> P[Apply credit policy]
    P --> D{Decision}

    D -->|Auto approve| O[Issue offer]
    D -->|Manual review| H[Credit officer]
    D -->|Decline| X([Declined])

    H --> OD{Officer decision}
    OD -->|Approve| O
    OD -->|Counter| C[Issue counter-offer]
    OD -->|Decline| X
```

This is not a single prompt with four labels. Every branch is a durable task, the
join waits for all four, and the graph pauses at a real human task when the
policy says a person must decide.

## Six agents, one decision

| Agent | Responsibility | Skill | MCP tools |
| --- | --- | --- | --- |
| **Loan Intake** | Normalizes the application and flags missing or inconsistent data | `loan-intake` | product terms, required documents |
| **Credit Analyst** | Interprets the bureau report against credit policy | `credit-bureau-analysis` | credit policy, risk bands |
| **Income Analyst** | Verifies income, employment, and confidence | `income-verification` | income guidelines |
| **Cash-Flow Analyst** | Assesses statements, obligations, and affordable EMI | `cashflow-analysis` | affordability rules |
| **Fraud Analyst** | Reviews identity, watchlist, velocity, and mismatch signals | `fraud-screening` | fraud rules, watchlist |
| **Loan Underwriter** | Combines all findings into a decision memo | `unsecured-loan-underwriting` | policy, risk bands, product terms, affordability calculator |

Each agent gets only the tools it needs. The MCP server exposes nine policy and
calculation tools, not one all-or-nothing integration.

## What the demo proves

| Capability | In this workflow |
| --- | --- |
| **Parallel agents** | Four independent checks run at the same time |
| **Durable join** | The underwriting agent starts only after all four complete |
| **Agent registry** | Six versioned agents with prompts, models, skills, MCP tools, and guardrails |
| **Skills registry** | Reusable instruction blocks loaded into agents |
| **MCP tool scoping** | Each agent sees only its allowed tools |
| **Model and connection registry** | The model and key are resolved at run time; no provider details in the workflow |
| **Policy gateway** | A deterministic service applies credit policy before the branch |
| **Human approval** | A credit officer reviews the evidence and approves, counters, or declines |
| **Audit** | Every agent turn, tool call, usage record, and instance event is persisted |
| **Explicit geometry** | Node positions and edge waypoints are part of the workflow JSON |

## Screenshots

### The workflow

![Loan workflow graph](images/console-workflows.png)

The graph is a versioned JSON DAG. Four lanes run in parallel; the join waits for
all of them before underwriting.

### The running instance

![Loan instance with history and variables](images/console-instance.png)

The instance page shows live element state, the graph, history, variables, and
the operations log. The graph is resizable so the evidence below stays usable.

### The human decision

![Credit officer review task](images/console-human-task.png)

The credit officer sees the four specialist outputs, the underwriting memo, the
policy recommendation, the eligible amount, and the suggested rate before
approving.

### The agents

![Six versioned loan agents](images/console-agents.png)

Every agent is an immutable version with its own model, prompt, skills, MCP
tools, and guardrails.

### Discovered MCP tools

![Loan MCP server with nine discovered tools](images/console-mcp.png)

The engine connects to the MCP server, performs the handshake, and discovers the
tools. The Console shows them read-only.

## Architecture at a glance

```mermaid
flowchart LR
    Console["React Console"] --> Engine["Spring Boot engine"]
    SDK["REST + gRPC workers"] --> Engine
    Engine --> PG[(PostgreSQL)]
    Engine --> Redis[(Redis)]
    Engine --> LLM["Model gateway"]
    Engine --> MCP["MCP servers"]
    Agent["Agent worker"] --> Engine
    Agent --> LLM
    Agent --> MCP
    Worker["Loan worker"] --> Engine
```

| Layer | Responsibility |
| --- | --- |
| Engine | Workflow state, jobs, retries, human tasks, gateways, registries |
| PostgreSQL | Source of truth for every instance, element, job, and task |
| Redis | Wake-up hints only; not durable state |
| Workers | Stateless execution over gRPC |
| Agent worker | LLM loop with skills and MCP tools |
| Loan worker | Deterministic credit, income, cash-flow, fraud, policy, and offer logic |
| MCP server | Product, credit, income, affordability, and fraud tools |
| Model gateway | OpenAI-compatible endpoint; LiteLLM in the local stack |

## Example JSON

| Asset | File |
| --- | --- |
| Workflow | [`examples/workflows/unsecured-loan.json`](examples/workflows/unsecured-loan.json) |
| Agents | [`examples/agents`](examples/agents) |
| Skills | [`examples/skills`](examples/skills) |
| MCP registration | [`examples/registry/unsecured-loan-mcp.json`](examples/registry/unsecured-loan-mcp.json) |
| LLM connection | [`examples/registry/litellm-local.json`](examples/registry/litellm-local.json) |
| Model | [`examples/registry/opencode-chat.json`](examples/registry/opencode-chat.json) |

## How to explore the demo

1. Open **Workflows** and select **Unsecured Loan Underwriting**.
2. Open the running instance. Follow the parallel lanes into the join.
3. Open **Human Tasks → Credit officer review**. Inspect the specialist
   evidence and the underwriting memo.
4. Complete the task with `officer_decision: approve` and the approved terms.
5. Watch the officer gateway issue the offer through the loan worker.
6. Open **Agentic** to inspect the agents, skills, MCP tools, model, and
   connection.

The full walkthrough is in [Console tour](docs/console-tour.md).

## Documentation

| Topic | Doc |
| --- | --- |
| Console walkthrough | [Console tour](docs/console-tour.md) |
| Workflow schema and graph | [Workflow reference](docs/workflow-reference.md) |
| Agents, skills, MCP, models | [Agentic assets](docs/agentic-assets.md) |
| Durability and human tasks | [Durability and human tasks](docs/durability-and-human-tasks.md) |
| REST API | [API](docs/api.md) |
| Architecture | [Architecture](docs/architecture.md) |
| Demo scenarios | [Demo scenarios](docs/demo-scenarios.md) |
| Operations and security | [Operations and security](docs/operations-and-security.md) |
| FAQ | [FAQ](docs/faq.md) |
| Comparison | [Comparison](docs/comparison.md) |
| Planned work | [Roadmap](docs/roadmap.md) |

## Who it is for

- Teams that need agentic work to survive restarts and human waits.
- Operations and risk teams that need evidence, not just a chat transcript.
- Platform teams that want a self-hosted control plane with versioned agents,
  models, tools, and workflows.
- Teams replacing ad-hoc scripts and one-off agent demos with a durable graph.

## Roadmap

Planned, not implemented:

1. **Engine scaling with a replicated Raft log** — replicate workflow commands
   and job transitions across engine nodes for leader-based failover.
2. **Native RAG** — ingestion, per-agent retrieval scopes, cited sources, and
   retrieval evaluation.
3. **Telemetry** — OpenTelemetry traces, job/model/tool metrics, correlated logs,
   and OTLP export.

See [Roadmap](docs/roadmap.md) for scope and non-goals.

## Contact

For a walkthrough, access, or commercial licensing:

**Vimalesh Jeyavelmani** — [vimaleshbe@gmail.com](mailto:vimaleshbe@gmail.com)

## License

AGPL-3.0-only. See [LICENSE](LICENSE), [NOTICE](NOTICE),
[TRADEMARK.md](TRADEMARK.md), and [AI-POLICY.md](AI-POLICY.md).
