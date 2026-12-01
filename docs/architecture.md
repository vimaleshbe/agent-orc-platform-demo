<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Architecture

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
    Loan["Loan worker"] --> Engine
```

## Components

| Component | Responsibility |
| --- | --- |
| Engine | Workflow versions, instance state, jobs, retries, gateways, human tasks, registries, REST and gRPC |
| Console | Dashboard, workflow list, Designer, instance detail, Agentic registry, human task inbox |
| PostgreSQL | Source of truth for every durable object |
| Redis | Wake-up hints; not durable state |
| Workers | Stateless processes that activate and execute jobs |
| Agent worker | LLM loop with skills and MCP tools |
| Loan worker | Deterministic loan checks and offer issuance |
| MCP server | Policy, product, affordability, and fraud tools |
| Model gateway | OpenAI-compatible endpoint; LiteLLM in the local stack |

## Execution

1. A workflow JSON is validated and stored as an immutable version.
2. Starting an instance writes the initial variables and activates the start
   node.
3. The engine advances ready nodes:
   - service and agent tasks create durable jobs;
   - human tasks create durable tasks;
   - gateways evaluate conditions;
   - joins wait for their required branches.
4. Workers activate jobs with a lock and complete them with variables.
5. Completion applies the node output mapping and advances outgoing edges.
6. The instance ends when all reachable work is complete.

The engine evaluates expressions; it does not execute user code. Workers are
where model calls, tool calls, and deterministic business logic run.

## Durability

- Every state transition is committed to PostgreSQL.
- Job locks expire; a reclaimer retries orphaned jobs.
- Handlers are idempotent because a retry may repeat side effects.
- Human tasks are durable engine objects, so the graph waits without a worker.
- Agent tool calls are checkpointed per job.

## Parallelism

The loan workflow uses a parallel gateway to fan out to four branches and a
second parallel gateway to join them. The underwriting agent starts only when all
four branches complete.

Exclusive gateways choose one branch using CEL conditions and a default. Inclusive
gateways activate every matching branch and join only the selected ones.

## Registries

Agents, skills, MCP servers, models, and LLM connections are control-plane data.
Workflow versions are immutable. A deployment pins the agent version it
referenced; changing an agent does not rewrite an existing deployment.

## MCP discovery

When a server is registered, the engine:

1. performs the MCP initialize handshake;
2. sends `notifications/initialized`;
3. calls `tools/list`, including pagination;
4. stores the discovered names.

Agents select from the discovered tools. The Console shows them read-only.

## Model resolution

The agent definition names a model. The engine resolves the model and its
connection, then sends the endpoint, model name, and key to the agent worker in
the job payload. Keys are never embedded in workflows.

## Deployment

The local stack runs one engine, PostgreSQL, PgBouncer, Redis, a model gateway,
one MCP server, an agent worker, and the loan worker. Workers scale
independently. See [Operations and security](operations-and-security.md).

## Planned scaling

The roadmap adds a replicated Raft log for multi-engine availability. See
[Roadmap](roadmap.md).
