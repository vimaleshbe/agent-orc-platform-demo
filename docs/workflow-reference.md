<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Workflow reference

A workflow is a JSON DAG. Deploying the same `id` creates a new immutable
version. Instances stay on the version they started with.

## The loan graph

```text
start
  intake              agent
  normalize           service
  parallel checks
    credit bureau     service -> credit analyst        agent
    income            service -> income analyst        agent
    bank statements   service -> cash-flow analyst     agent
    fraud             service -> fraud analyst         agent
  join
  underwriting        agent
  apply credit policy service
  decision            exclusive gateway
    auto approve      service -> offer issued
    manual review     human -> officer decision
                        approve -> offer issued
                        counter -> counter-offer issued
                        decline -> declined after review
    decline           declined by policy
```

The deployed JSON has 26 nodes and 28 edges. It is available at
[`examples/workflows/unsecured-loan.json`](../examples/workflows/unsecured-loan.json).

## Root fields

| Field | Rules |
| --- | --- |
| `id` | Starts with a letter; letters, digits, `_` or `-` |
| `name` | Display name |
| `description` | Optional |
| `nodes` | Non-empty array |
| `edges` | Non-empty array |

Unknown fields are rejected.

## Node types

| Type | Purpose |
| --- | --- |
| `start` | One entry point; one outgoing edge |
| `serviceTask` | Deterministic job executed by a worker |
| `agentTask` | LLM agent job |
| `humanTask` | Durable approval or review |
| `exclusiveGateway` / `ifElse` | One branch |
| `parallelGateway` | Fork every branch; join all |
| `inclusiveGateway` | Fork matching branches; join selected |
| `end` | Terminal node; no outgoing edges |

Every node has `id`, `type`, `name`, and optional `x` and `y`.

## Service task

```json
{
  "id": "credit_pull",
  "type": "serviceTask",
  "name": "Pull credit bureau report",
  "jobType": "pull-credit-bureau",
  "retries": 3,
  "timeout": "PT2M",
  "input": { "pan": "=vars.pan" },
  "output": {
    "credit_score": "=result.score",
    "credit_summary": "=result.summary"
  }
}
```

Service tasks have exactly one incoming and one outgoing edge.

## Agent task

Agent tasks add:

| Field | Rules |
| --- | --- |
| `agent` | Agent id, optionally `id@version` |
| `agentVersion` | Optional explicit version |

The input normally contains `user_prompt`. The engine resolves the model,
connection, skills, and MCP tools and writes:

| Variable | Contents |
| --- | --- |
| `<node>_agent_details` | Resolved agent configuration |
| `<node>_agent_session` | Conversation, tool calls, usage |
| `<node>_output` | Final model text |

## Human task

```json
{
  "id": "officer_review",
  "type": "humanTask",
  "name": "Credit officer review",
  "description": "Review the checks and decide.",
  "candidateGroups": ["credit-officers"],
  "priority": 90,
  "formKey": "unsecured-loan-underwriting",
  "input": {
    "recommendation": "=vars.recommendation",
    "underwriting_output": "=vars.underwriting_output"
  }
}
```

Completion merges submitted variables into the instance and advances the graph.

## Gateways

```json
{ "from": "decision", "to": "auto_offer",
  "name": "Auto approve",
  "when": "=vars.recommendation == \"approve\"" }
```

```json
{ "from": "decision", "to": "officer_review",
  "name": "Manual review", "default": true }
```

- Conditions are allowed only on exclusive and inclusive gateway edges.
- An exclusive gateway has at least two outgoing edges and one default.
- Parallel gateway branches have no conditions.
- A gateway can fork, join, or both.

## Edges

| Field | Rules |
| --- | --- |
| `from`, `to` | Node ids |
| `name` | Optional label |
| `when` | CEL condition |
| `default` | Gateway default |
| `sourceHandle` / `targetHandle` | `handle-left`, `handle-right`, `handle-top`, `handle-bottom` |
| `waypoints` | Ordered absolute bend points: `[{ "x": number, "y": number }]` |

Waypoints are the canonical geometry. They make the diagram stable across
editors and deployments.

## Expressions

Expressions start with `=` and use CEL:

```text
=vars.recommendation == "review"
=vars.loan_amount > 200000 && vars.risk_grade == "C"
=result.score
```

| Scope | Values |
| --- | --- |
| Input and conditions | `vars` |
| Output mapping | `result`, `vars` |
| Human completion | submitted variables merge into `vars` |

## Validation

- Exactly one start and at least one end.
- Service, agent, and human tasks have one incoming and one outgoing edge.
- Every node is reachable from the start and can reach an end.
- Cycles are rejected.
- Gateway conditions are type-checked.
- Referenced agents and skills must exist.

## Next

- [Agentic assets](agentic-assets.md)
- [Console tour](console-tour.md)
- [API](api.md)
