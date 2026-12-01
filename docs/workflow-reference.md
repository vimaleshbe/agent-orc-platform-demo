<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Workflow definition reference

A workflow is a versioned JSON DAG. Deploying the same definition again creates
a new version only when its checksum changes.

## Root object

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `$schema` | string | No | Accepted and ignored |
| `id` | string | Yes | `^[a-zA-Z][a-zA-Z0-9_-]{0,127}$` |
| `name` | string | Yes | Non-blank |
| `description` | string | No | Free text |
| `nodes` | array | Yes | Non-empty |
| `edges` | array | Yes | Non-empty |

Unknown root fields are rejected.

## Node types

| `type` | Purpose | Rules |
| --- | --- | --- |
| `start` | Entry point | Exactly one; no incoming edges; one outgoing edge |
| `serviceTask` | Deterministic worker job | One incoming and one outgoing edge; creates a job |
| `agentTask` | LLM agent job | Same fields as `serviceTask`, plus optional `agent` and `agentVersion` |
| `humanTask` | Durable human work | One incoming and one outgoing edge; creates a human task, not a worker job |
| `ifElse` / `exclusiveGateway` | Choose one branch | At least two outgoing edges; exactly one default |
| `parallelGateway` | Activate every branch | All outgoing branches run; a join waits for all incoming |
| `inclusiveGateway` | Activate matching branches | Every true condition runs; a join waits only for selected branches |
| `end` | Terminal node | At least one; no outgoing edges |

`name` defaults to `id`. Node ids use the same pattern as the workflow id.

Nodes may carry optional `x` and `y` numbers for their canvas position. They are
diagram metadata: the engine ignores them at execution time, and the Console
falls back to automatic layout when they are absent. The designer writes them
when a workflow is exported or deployed. Edges can persist their handles and
ordered orthogonal bend points through `sourceHandle`, `targetHandle`, and
`waypoints`.

## Service and agent task fields

| Field | Default | Rules |
| --- | --- | --- |
| `jobType` | required | `^[a-zA-Z][a-zA-Z0-9_.:-]{0,127}$` |
| `retries` | `3` | Integer 0–100 |
| `timeout` | `PT5M` | ISO-8601 duration, 1 second to 1 day |
| `input` | none | Object mapping; when omitted, the full instance variables are sent |
| `output` | none | Object mapping merged into the instance scope |
| `headers` | none | At most 20 keys; string values |

`agentTask` adds `agent` and optionally `agentVersion`. The reference accepts
`id` or `id@version`.

## Human task fields

| Field | Default | Rules |
| --- | --- | --- |
| `description` | none | Instructions shown in the inbox |
| `assignee` | none | Initial assignee; starts the task `ASSIGNED` |
| `candidateUsers` | `[]` | User ids or comma-separated string |
| `candidateGroups` | `[]` | Group ids or comma-separated string |
| `dueDate` | none | ISO-8601 timestamp or `=expression` |
| `followUpDate` | none | ISO-8601 timestamp or `=expression` |
| `priority` | `50` | Integer 0–100 |
| `formKey` | none | Application form reference |
| `input` | none | Snapshot of variables shown to the reviewer |
| `output` | none | Mapping applied when completed |

A human task pauses the instance without holding a worker. Completing it merges
variables, applies the output mapping, and resumes the graph.

## Agent task input contract

| Key | Required | Meaning |
| --- | --- | --- |
| `system_prompt` | yes | Agent instructions |
| `user_prompt` | yes | Current user turn |
| `llm_api` | no* | OpenAI-compatible endpoint; supplied by the model connection for registry-pinned agents |
| `llm_api_key` | no | Supplied from the connection at job creation; removed from completed variables |
| `model_name` | yes* | Model alias; supplied by the agent or model registry |
| `skills` | no | Skill names |
| `reasoning_effort` | no | `none`, `minimal`, `low`, `medium`, `high`, `xhigh`; default `low` |
| `mcp` | no | `{ server, tools?, headers? }` selections |
| `human_in_the_loop` | no | Enables `request_human_review` |

The engine expands skills and MCP selections before creating the job.

An agent-backed node writes three variables:

| Variable | Contents |
| --- | --- |
| `<elementId>_agent_details` | Inputs, skill names, MCP names/tools |
| `<elementId>_output` | Final assistant text |
| `<elementId>_agent_session` | Conversation, tool calls, usage, model, finish reason |

## Edges

| Field | Required | Notes |
| --- | --- | --- |
| `from` | yes | Source node |
| `to` | yes | Target node |
| `name` | no | Display label |
| `when` | no | CEL condition on non-default gateway branches |
| `default` | no | Exactly one default on an exclusive gateway |
| `sourceHandle` | no | Diagram handle: `handle-left`, `handle-right`, `handle-top`, or `handle-bottom` |
| `targetHandle` | no | Diagram handle for the target side |
| `waypoints` | no | Ordered absolute bend points: `[{ "x": number, "y": number }]` |

Graph rules:

- self-loops and duplicate edges are rejected;
- conditions/defaults are not allowed on `parallelGateway` edges;
- every non-default exclusive/inclusive branch needs `when`;
- the graph must be acyclic;
- every node must be reachable from `start` and reach an `end`.

## Mapping and expressions

Mapping values are evaluated recursively:

```json
{
  "orderId": "=vars.order.id",
  "label": "literal text",
  "escaped": "\\=starts with an equals sign",
  "nested": {
    "total": "=result.total"
  }
}
```

| Prefix | Meaning |
| --- | --- |
| `=` | Evaluate the remainder as CEL |
| `\=` | Literal string beginning with `=` |
| none | Literal value |

Expression scope:

| Name | Input mapping | Output mapping |
| --- | --- | --- |
| `vars` | Current instance variables | Variables before the completion merge |
| `result` | Empty | Worker completion variables |
| `context` | Instance/element metadata | Metadata plus `jobKey` |

`context` contains `instanceKey`, `workflowId`, `version`, `elementId`, and,
during completion, `jobKey`.

Expressions compile at deployment time. A missing runtime value resolves to JSON
null instead of failing the transition. Expressions are limited to 4,096
characters.

## Example: sequential workflow

```mermaid
flowchart LR
    S(["start"]) --> A["jw1\nserviceTask"]
    A --> B["jw2\nserviceTask"]
    B --> E(["end"])
```

```json
{
  "id": "sequential-demo",
  "name": "Start to JW1 to JW2",
  "nodes": [
    { "id": "start", "type": "start" },
    { "id": "jw1", "type": "serviceTask", "jobType": "jw1", "retries": 3, "timeout": "PT2M" },
    { "id": "jw2", "type": "serviceTask", "jobType": "jw2", "retries": 3, "timeout": "PT2M" },
    { "id": "end", "type": "end" }
  ],
  "edges": [
    { "from": "start", "to": "jw1" },
    { "from": "jw1", "to": "jw2" },
    { "from": "jw2", "to": "end" }
  ]
}
```

## Example: conditional workflow

```mermaid
flowchart LR
    S(["start"]) --> V["validate"]
    V --> Q{"ifElse\nvalid?"}
    Q -->|"when =vars.valid == true"| C["charge"]
    Q -->|"default"| R["reject"]
    C --> D(["done"])
    R --> X(["rejected"])
```

```json
{
  "id": "order-approval",
  "name": "Order Fulfillment",
  "nodes": [
    { "id": "start", "type": "start" },
    {
      "id": "validate",
      "type": "serviceTask",
      "jobType": "validate-order",
      "input": { "orderId": "=vars.order.id", "amount": "=vars.order.total" },
      "output": { "valid": "=result.validate.valid" }
    },
    { "id": "decision", "type": "ifElse", "name": "Order valid?" },
    { "id": "charge", "type": "serviceTask", "jobType": "charge-card" },
    { "id": "reject", "type": "serviceTask", "jobType": "reject-order" },
    { "id": "done", "type": "end" },
    { "id": "rejected", "type": "end" }
  ],
  "edges": [
    { "from": "start", "to": "validate" },
    { "from": "validate", "to": "decision" },
    { "from": "decision", "to": "charge", "when": "=vars.valid == true" },
    { "from": "decision", "to": "reject", "default": true },
    { "from": "charge", "to": "done" },
    { "from": "reject", "to": "rejected" }
  ]
}
```

## Example: agent workflow

```mermaid
flowchart LR
    S(["start"]) --> A["intake\nagentTask\nintake-analyst"]
    A --> R["review\nhumanTask"]
    R --> G{"Approved?"}
    G -->|"true"| E(["Approved"])
    G -->|"default"| X(["Rejected"])
```

```json
{
  "id": "customer-escalation",
  "name": "Agent Task with Human Review",
  "nodes": [
    { "id": "start", "type": "start" },
    {
      "id": "intake",
      "type": "agentTask",
      "jobType": "agent-task",
      "agent": "intake-analyst",
      "input": { "user_prompt": "=vars.request" }
    },
    {
      "id": "review",
      "type": "humanTask",
      "candidateGroups": ["reviewers"],
      "priority": 60,
      "formKey": "customer-escalation",
      "input": { "request": "=vars.request", "draft": "=vars.intake_output" }
    },
    { "id": "decision", "type": "exclusiveGateway", "name": "Approved?" },
    { "id": "approved", "type": "end" },
    { "id": "rejected", "type": "end" }
  ],
  "edges": [
    { "from": "start", "to": "intake" },
    { "from": "intake", "to": "review" },
    { "from": "review", "to": "decision" },
    { "from": "decision", "to": "approved", "when": "=vars.approved == true" },
    { "from": "decision", "to": "rejected", "default": true }
  ]
}
```

The full five-agent workflow is in
[`examples/workflows/customer-escalation.json`](../examples/workflows/customer-escalation.json).

## Limits

| Limit | Value |
| --- | --- |
| Definition size | 1 MiB |
| Nodes | 500 |
| Edges | 1,000 |
| Headers per task | 20 |
| Retries | 100 |
| Timeout minimum | 1 second |
| Timeout maximum | 1 day |
| Expression length | 4,096 characters |

Validation errors use stable codes such as `WF_JSON_INVALID`,
`WF_REQUIRED_FIELD`, `WF_UNKNOWN_FIELD`, `WF_CYCLE`, `WF_UNREACHABLE`,
`WF_NO_END_PATH`, `WF_IF_ELSE_DEFAULT`, `WF_EXPR_INVALID`, and
`WF_LIMIT_EXCEEDED`.
