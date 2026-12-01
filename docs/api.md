<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# API

Base URL: `http://localhost:8080/api/v1`. JSON in, JSON out. Errors use Problem
Details with `status`, `title`, and `detail`.

## Deploy the workflow

```bash
curl -X POST http://localhost:8080/api/v1/workflows \
  -H 'Content-Type: application/json' \
  --data-binary @examples/workflows/unsecured-loan.json
```

Response:

```json
{
  "id": "unsecured-loan-underwriting",
  "version": 2,
  "checksum": "...",
  "state": "ACTIVE",
  "deployedAt": "2026-12-01T13:15:17Z"
}
```

## Start an instance

```bash
curl -X POST http://localhost:8080/api/v1/instances \
  -H 'Content-Type: application/json' \
  -d '{
    "workflowId": "unsecured-loan-underwriting",
    "businessKey": "LOAN-DEMO-1001",
    "variables": {
      "customer_id": "CUS-1001",
      "full_name": "Aarav Mehta",
      "pan": "ABCDE1234F",
      "employer": "Northwind Systems",
      "monthly_income": 85000,
      "loan_amount": 300000,
      "tenure_months": 24,
      "purpose": "Home renovation",
      "existing_emi": 12000,
      "city": "Pune"
    }
  }'
```

Response:

```json
{
  "key": "018a4087-45eb-488a-aafc-209fa6f015ff",
  "workflowId": "unsecured-loan-underwriting",
  "version": 2,
  "state": "ACTIVE"
}
```

## Read the instance

```bash
curl http://localhost:8080/api/v1/instances/<key>
curl http://localhost:8080/api/v1/instances/<key>/events
curl 'http://localhost:8080/api/v1/jobs?instanceKey=<key>'
```

The detail contains elements, variables, and failures. Elements show state and
timestamps; variables include the agent outputs and the underwriting memo.

## Human tasks

```bash
# List
curl 'http://localhost:8080/api/v1/human-tasks?instanceKey=<key>'

# Assign
curl -X POST http://localhost:8080/api/v1/human-tasks/<taskKey>/assign \
  -H 'Content-Type: application/json' \
  -d '{"assignee":"credit-officer-1"}'

# Complete
curl -X POST http://localhost:8080/api/v1/human-tasks/<taskKey>/complete \
  -H 'Content-Type: application/json' \
  -d '{
    "completedBy": "credit-officer-1",
    "variables": {
      "officer_decision": "approve",
      "approved_amount": 300000,
      "approved_rate": 14.5,
      "approved_tenure": 24,
      "officer_note": "Approved after review."
    }
  }'
```

## Registries

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` / `POST` | `/agents` | List or create an agent version |
| `GET` | `/agents/{agentId}/versions` | Version history |
| `GET` / `POST` | `/skills` | List or create skills |
| `PUT` | `/skills/{name}` | Update a skill |
| `GET` / `POST` | `/mcp-servers` | List or add an MCP server |
| `PUT` | `/mcp-servers/{name}` | Change URL and refresh tools |
| `POST` | `/mcp-servers/{name}/tools/refresh` | Refresh discovered tools |
| `GET` / `POST` | `/models` | List or create models |
| `PUT` | `/models/{name}` | Update a model |
| `GET` / `POST` | `/llm-connections` | List or create connections |
| `PUT` | `/llm-connections/{name}` | Update a connection |

## Operations

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/workflows` | Workflow list |
| `GET` | `/instances` | Instance list |
| `GET` | `/jobs` | Job list |
| `POST` | `/instances/{key}/cancel` | Cancel |
| `POST` | `/instances/{key}/failures/{failureKey}/resolve` | Retry a failure |
| `POST` | `/instances/{key}/failures/{failureKey}/terminate` | Terminate a failure |

## States

| Object | States |
| --- | --- |
| Instance | `ACTIVE`, `COMPLETED`, `TERMINATED` |
| Element | `PENDING`, `ACTIVE`, `COMPLETED`, `FAILED`, `TERMINATED` |
| Job | `CREATED`, `ACTIVATED`, `COMPLETED`, `FAILED`, `RETRIES_PENDING`, `TIMED_OUT`, `CANCELED` |
| Human task | `CREATED`, `ASSIGNED`, `COMPLETED`, `CANCELED` |

## Notes

- The public demo is expected to run behind a gateway that provides
  authentication.
- Provider keys are configured on the LLM connection and never appear in these
  responses.
- MCP tool names are discovered from the server; they are not supplied by the
  client.
