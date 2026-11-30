<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Examples

These are the JSON assets used by the AgentOrch demo. They are data, not source
code: nine workflow definitions, three skills, one agent definition, and the
model/connection registry payloads.

## Order matters

Register infrastructure before agents, and agents before workflows that
reference them:

```text
connection → model → skills → MCP server → agent → workflows → instances
```

## Registry payloads

| File | Purpose |
| --- | --- |
| [`registry/litellm-local.json`](registry/litellm-local.json) | Local LiteLLM connection. Replace `sk-changeme` with your key. |
| [`registry/opencode-chat.json`](registry/opencode-chat.json) | Model alias used by the demo agent. |
| [`agents/support-drafter.json`](agents/support-drafter.json) | Versioned agent definition. |
| [`skills/coin-flip.json`](skills/coin-flip.json) | Minimal skill. |
| [`skills/order-review.json`](skills/order-review.json) | Order review instructions. |
| [`skills/support-triage.json`](skills/support-triage.json) | Support triage instructions. |

Register them through the Console or the API:

```bash
curl -X POST http://localhost:8080/api/v1/llm-connections \
  -H 'Content-Type: application/json' \
  --data-binary @examples/registry/litellm-local.json

curl -X POST http://localhost:8080/api/v1/models \
  -H 'Content-Type: application/json' \
  --data-binary @examples/registry/opencode-chat.json

curl -X POST http://localhost:8080/api/v1/skills \
  -H 'Content-Type: application/json' \
  --data-binary @examples/skills/support-triage.json

curl -X POST http://localhost:8080/api/v1/agents \
  -H 'Content-Type: application/json' \
  --data-binary @examples/agents/support-drafter.json
```

The MCP server registration is simpler as a small payload:

```bash
curl -X POST http://localhost:8080/api/v1/mcp-servers \
  -H 'Content-Type: application/json' \
  -d '{"name":"example","url":"http://mcp-example:8000/mcp","enabled":true,"tools":["add"]}'
```

## Workflows

| File | Pattern | Suggested input | Expected demo state |
| --- | --- | --- | --- |
| [`workflows/start-jw1-jw2-end.json`](workflows/start-jw1-jw2-end.json) | Two deterministic service tasks | `{"demo":true}` | `COMPLETED` |
| [`workflows/order-fulfillment.json`](workflows/order-fulfillment.json) | Exclusive gateway + failure | `{"order":{"id":"ORD-1042","total":249.5}}` | `COMPLETED` |
| [`workflows/parallel-enrichment.json`](workflows/parallel-enrichment.json) | Parallel split and join | `{"customerId":"CUS-2201"}` | `COMPLETED` |
| [`workflows/inclusive-routing.json`](workflows/inclusive-routing.json) | Inclusive routing | `{"email":true,"sms":true}` | `COMPLETED` |
| [`workflows/coin-flip.json`](workflows/coin-flip.json) | Agent + skill | `{}` | `COMPLETED` |
| [`workflows/mcp-agent.json`](workflows/mcp-agent.json) | Agent + MCP tool | `{}` | `COMPLETED` |
| [`workflows/agent-review.json`](workflows/agent-review.json) | Agent registry + human review | `{"request":"A customer cannot reset their password."}` | `ACTIVE` with a human task |
| [`workflows/agent-approval-tool.json`](workflows/agent-approval-tool.json) | Agent human-in-the-loop tool | `{"request":"A customer was charged twice."}` | `ACTIVE` with a human task |
| [`workflows/approval-wait.json`](workflows/approval-wait.json) | Durable service-task wait | `{"requestId":"REQ-77"}` | `ACTIVE` |

## Deploy a workflow

```bash
curl -X POST http://localhost:8080/api/v1/workflows \
  -H 'Content-Type: application/json' \
  --data-binary @examples/workflows/agent-review.json
```

## Start an instance

```bash
curl -X POST http://localhost:8080/api/v1/instances \
  -H 'Content-Type: application/json' \
  -d '{"workflowId":"agent-review","variables":{"request":"A customer cannot reset their password."}}'
```

Read it back:

```bash
curl http://localhost:8080/api/v1/instances/<instance-key>
```

## Agent workflow shape

The agent workflow only references the agent:

```json
{
  "id": "draft",
  "type": "agentTask",
  "jobType": "agent-task",
  "agent": "support-drafter",
  "input": {
    "user_prompt": "=vars.request"
  }
}
```

At deploy time the engine pins the agent version and resolves the model and
connection. At job creation it adds the connection's current API key to the job
payload. The workflow JSON stays free of provider details.

## Notes

- `litellm-local.json` contains the placeholder `sk-changeme`; never commit a
  real key.
- `support-drafter.json` expects the `support-triage` skill and the `example`
  MCP server to exist first.
- Agent-backed workflows need a reachable model endpoint. Direct agent tasks
  (`coin-flip`, `mcp-agent`, `agent-approval-tool`) carry their own endpoint and
  key in the demo files.
- Human task and failure states are intentional demo data, not errors in the
  workflow engine.
