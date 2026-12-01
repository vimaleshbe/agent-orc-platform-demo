<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Architecture

AgentOrch is a single control plane with separate execution workers. The engine
owns durable state and orchestration; workers own task execution; the Console
and APIs are the operator interface.

## System context

```mermaid
flowchart LR
    Operator["Operator"] --> Console["React Console"]
    Client["REST / gRPC clients"] --> Engine["Spring Boot engine"]
    Console --> Engine

    Engine --> PG[(PostgreSQL)]
    Engine --> Redis[(Redis)]
    Engine <--> Workers["Service and agent workers"]
    Workers --> MCP["MCP tool servers"]
    Workers --> LLM["LLM endpoint<br/>LiteLLM or OpenAI-compatible provider"]
    Workers --> Engine
```

### Engine

The engine serves the REST API, the Console, and the gRPC job streams. It
persists workflows, instances, jobs, failures, human tasks, agent definitions,
skills, MCP servers, models, connections, and events.

### Workers

Workers are separate processes with their own scaling and failure domains.

- **Spring Boot worker** and **Python worker** handle deterministic service
  tasks.
- **Agent worker** handles `agent-task` jobs with Microsoft Agent Framework,
  skills, MCP tools, reasoning, and conversation state.

### Data

- **PostgreSQL** is the source of truth.
- **PgBouncer** pools application connections.
- **Redis** provides low-latency dispatch wake-ups.
- The engine stores a pinned workflow definition for every deployed version.

### Model gateway

LiteLLM normally sits between the agent worker and model providers. It gives one
OpenAI-compatible endpoint and central policy enforcement. The model registry
also allows an OpenAI-compatible provider endpoint directly.

## Workflow execution

```mermaid
sequenceDiagram
    participant C as Console / API
    participant E as Engine
    participant PG as PostgreSQL
    participant W as Worker

    C->>E: Start instance
    E->>PG: Persist instance + active element + job
    E->>W: Dispatch job over gRPC
    W->>W: Execute task
    W->>E: Complete or fail
    E->>PG: Update variables, element, job
    E->>E: Advance graph
    E->>PG: Persist next element/job
    E->>W: Dispatch next job
```

The engine never parses model output for control flow. Branches use CEL
expressions over variables written by tasks. An agent task writes its output and
session under predictable variable names, so a gateway can route on
`vars.<element>_output` or structured output without knowing about the model.

## Agent execution

The engine expands skill names and MCP selections before creating the job. The
worker receives a ready-to-run payload:

```text
system_prompt, user_prompt, model_name, llm_api, llm_api_key,
reasoning_effort, skills, mcp, human_in_the_loop
```

The worker builds the agent loop, calls the endpoint, records the conversation,
and returns:

- `<elementId>_agent_details` — inputs, skill names, MCP names/tools;
- `<elementId>_output` — final text;
- `<elementId>_agent_session` — conversation, tool calls, usage, model, finish reason.

## Versioning and pinning

- Workflow definitions are immutable versions.
- Agent definitions are immutable `(agentId, version)` rows.
- Deployments pin the resolved workflow and agent versions.
- Running instances keep the version they started with.
- Node input can override a field without forking the agent.

## Failure model

| State | Meaning |
| --- | --- |
| `ACTIVE` | Instance is running or waiting on a durable task |
| `COMPLETED` | All paths reached an end |
| `TERMINATED` | Operator or system ended the instance |
| `OPEN` failure | An operator-visible failure needs action |
| `RESOLVED` failure | The job was requeued |

Jobs can be `CREATED`, `ACTIVATED`, `COMPLETED`, `FAILED`, `RETRIES_PENDING`,
`TIMED_OUT`, or `CANCELED`. Human tasks are `CREATED`, `ASSIGNED`, `COMPLETED`,
or `CANCELED`.

## Security posture

- Provider keys and model endpoints are registry assets, not workflow fields.
- Connection read APIs expose only whether a key is configured.
- The engine passes the key to the worker only in the agent job payload.
- MCP credentials are scoped per workflow.
- Guardrail policy names are recorded on the agent and enforced by the model
  gateway.
- The local Console identity is a development convenience; connect an identity
  provider before production.

This page describes the architecture at a product level. The platform source and
deployment configuration are not part of this showcase repository.
