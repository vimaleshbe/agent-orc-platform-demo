<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Examples

The JSON assets for the **Customer Escalation Triage** demo: one workflow, five
agents, one skill, one MCP registration, and the model and connection payloads.
No platform source.

## Registration order

```text
connection → model → skills → MCP server → agents → workflow → instances
```

| File | Purpose |
| --- | --- |
| [`registry/litellm-local.json`](registry/litellm-local.json) | LLM connection. Replace `sk-changeme` with your key. |
| [`registry/opencode-chat.json`](registry/opencode-chat.json) | Model alias used by every agent. |
| [`skills/support-triage.json`](skills/support-triage.json) | Shared triage skill. |
| [`registry/mcp-example.json`](registry/mcp-example.json) | MCP server and tool allowlist. |
| [`agents/intake-analyst.json`](agents/intake-analyst.json) | Classifies the escalation. |
| [`agents/billing-analyst.json`](agents/billing-analyst.json) | Duplicate charge and refund analysis. |
| [`agents/technical-analyst.json`](agents/technical-analyst.json) | Access and reset diagnostics. |
| [`agents/policy-analyst.json`](agents/policy-analyst.json) | Policy, privacy, and risk constraints. |
| [`agents/response-writer.json`](agents/response-writer.json) | Synthesizes the customer reply. |
| [`workflows/customer-escalation.json`](workflows/customer-escalation.json) | The five-agent workflow. |

## Agents and tools

| Agent | Skills | MCP tools |
| --- | --- | --- |
| Intake Analyst | `support-triage` | — |
| Billing Analyst | — | `lookup_customer`, `list_recent_orders`, `check_refund_policy` |
| Technical Analyst | — | `lookup_customer`, `search_knowledge` |
| Policy Analyst | — | `search_knowledge`, `check_refund_policy` |
| Response Writer | `support-triage` | — |

## Register the assets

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

curl -X POST http://localhost:8080/api/v1/mcp-servers \
  -H 'Content-Type: application/json' \
  --data-binary @examples/registry/mcp-example.json
```

Register the five agents:

```bash
for agent in intake-analyst billing-analyst technical-analyst policy-analyst response-writer; do
  curl -X POST http://localhost:8080/api/v1/agents \
    -H 'Content-Type: application/json' \
    --data-binary @examples/agents/$agent.json
done
```

## Deploy and run

```bash
curl -X POST http://localhost:8080/api/v1/workflows \
  -H 'Content-Type: application/json' \
  --data-binary @examples/workflows/customer-escalation.json

curl -X POST http://localhost:8080/api/v1/instances \
  -H 'Content-Type: application/json' \
  -d '{
    "workflowId": "customer-escalation",
    "variables": {
      "customer_id": "CUS-2201",
      "request": "I was charged twice for my subscription and now I cannot reset my password. I need this fixed and I want to know what happened."
    }
  }'
```

The instance runs intake, three parallel specialists, and the response writer,
then waits at **Review escalation reply**.

## Approve the run

Find the task:

```bash
curl 'http://localhost:8080/api/v1/human-tasks?instanceKey=<instance-key>&limit=1'
```

Assign and complete it:

```bash
curl -X POST http://localhost:8080/api/v1/human-tasks/<task-key>/assign \
  -H 'Content-Type: application/json' \
  -d '{"assignee":"demo-reviewer"}'

curl -X POST http://localhost:8080/api/v1/human-tasks/<task-key>/complete \
  -H 'Content-Type: application/json' \
  -d '{"completedBy":"demo-reviewer","variables":{"approved":true}}'
```

The approval routes the workflow to **Reply approved** and completes the
instance.

## Notes

- `litellm-local.json` has the placeholder `sk-changeme`; never commit a real
  key.
- The MCP server's tool list must include every tool an agent selects.
- Agents are immutable. Registering an existing `agentId` creates the next
  version.
- The workflow JSON contains no model endpoint or key. The engine resolves them
  from the agent's model and connection at deploy and job-creation time.
