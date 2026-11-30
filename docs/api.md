<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# API reference

The engine exposes a REST API at `/api/v1` and plaintext gRPC on `26500` with
server reflection enabled. The Console uses the same REST API.

All REST requests and responses are JSON. Errors use RFC 7807 `ProblemDetail`.
Bad input returns `400`; missing resources `404`; conflicts `409`; unexpected
failures `500`.

## REST endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/workflows?q=&limit=` | List workflow summaries |
| `POST` | `/workflows?allowDuplicate=false` | Deploy a workflow JSON body |
| `GET` | `/workflows/{workflowId}?version=` | Get a definition, latest when omitted |
| `GET` | `/instances?workflowId=&version=&state=&hasFailure=&businessKey=&cursor=&limit=` | List instances |
| `POST` | `/instances` | Start an instance |
| `GET` | `/instances/{key}` | Instance detail: elements, jobs, failures, variables |
| `GET` | `/instances/{key}/events?limit=` | Instance event log |
| `POST` | `/instances/{key}/cancel` | Cancel an active instance |
| `POST` | `/instances/{key}/failures/{failureKey}/resolve` | Resolve a failure and requeue |
| `POST` | `/instances/{key}/failures/{failureKey}/terminate` | Terminate through a failure |
| `GET` | `/jobs?jobType=&state=&workerId=&instanceKey=&limit=` | List jobs |
| `GET` | `/failures?state=&workflowId=&from=&to=&limit=` | List failures |
| `GET` | `/human-tasks?state=&assignee=&candidateGroup=&workflowId=&instanceKey=&limit=` | Human task inbox |
| `GET` | `/human-tasks/{key}` | One task and its variables |
| `POST` | `/human-tasks` | Create an agent tool task |
| `POST` | `/human-tasks/{key}/assign` | Assign or claim a task |
| `POST` | `/human-tasks/{key}/unassign` | Return a task to the pool |
| `POST` | `/human-tasks/{key}/complete` | Complete with variables |
| `POST` | `/human-tasks/{key}/update` | Update schedule, priority, or candidates |
| `GET` | `/console/summary` | Dashboard counters |
| `GET` | `/console/workflows?limit=` | Dashboard workflow rows |
| `GET` | `/agents` | Latest version of every agent |
| `GET` | `/agents/{agentId}?version=` | One agent version |
| `GET` | `/agents/{agentId}/versions` | Version history |
| `POST` | `/agents` | Create the next agent version |
| `GET` | `/agent-steps?jobKey=` | List agent tool checkpoints |
| `GET` | `/agent-steps/{jobKey}/{stepKey}` | Read one checkpoint |
| `POST` | `/agent-steps` | Record a checkpoint |
| `GET` | `/skills` | List skills |
| `GET` | `/skills/{name}` | One skill |
| `POST` | `/skills` | Create a skill |
| `PUT` | `/skills/{name}` | Update a skill |
| `DELETE` | `/skills/{name}` | Delete a skill |
| `GET` | `/mcp-servers` | List MCP servers |
| `GET` | `/mcp-servers/{name}` | One MCP server |
| `POST` | `/mcp-servers` | Register an MCP server |
| `PUT` | `/mcp-servers/{name}` | Update an MCP server |
| `DELETE` | `/mcp-servers/{name}` | Delete an MCP server |
| `GET` | `/llm-connections` | List LLM connections |
| `GET` | `/llm-connections/{name}` | One connection |
| `POST` | `/llm-connections` | Create a connection |
| `PUT` | `/llm-connections/{name}` | Update a connection |
| `DELETE` | `/llm-connections/{name}` | Delete an unused connection |
| `GET` | `/models` | List models |
| `GET` | `/models/{name}` | One model |
| `POST` | `/models` | Register a model |
| `PUT` | `/models/{name}` | Update a model |
| `DELETE` | `/models/{name}` | Delete an unused model |

Pagination uses `{ "items": [...], "nextCursor": "..." }`. `limit` is clamped to
1–200; the default is 50. Pass `nextCursor` as `cursor` where supported.

## Deploy a workflow

```bash
curl -X POST 'http://localhost:8080/api/v1/workflows?allowDuplicate=true' \
  -H 'Content-Type: application/json' \
  --data-binary @examples/workflows/customer-escalation.json
```

Response:

```json
{
  "id": "customer-escalation",
  "workflowKey": "6f24b1d0-6a0e-4a1d-bd25-6d9f0f6f6b3a",
  "version": 1,
  "checksum": "…",
  "state": "ACTIVE",
  "deployedAt": "2026-11-30T16:55:00Z"
}
```

`allowDuplicate=false` returns the existing version when the checksum is
unchanged.

## Start an instance

```bash
curl -X POST 'http://localhost:8080/api/v1/instances' \
  -H 'Content-Type: application/json' \
  -d '{"workflowId":"customer-escalation","variables":{"customer_id":"CUS-2201","request":"I was charged twice for my subscription and now I cannot reset my password."}}'
```

Response (`201 Created`):

```json
{
  "key": "53d25465-32c8-40ba-a072-931195bb6254",
  "workflowId": "customer-escalation",
  "version": 1,
  "state": "ACTIVE"
}
```

An optional `businessKey` is stored for lookup. The API always starts the latest
deployed version.

## Read an instance

```bash
curl 'http://localhost:8080/api/v1/instances/<instance-key>'
```

The response includes `state`, `hasFailure`, `variables`, `startedAt`,
`endedAt`, and arrays of `elements`, `jobs`, and `failures`.

## Cancel and failure actions

```bash
curl -X POST 'http://localhost:8080/api/v1/instances/<key>/cancel' \
  -H 'Content-Type: application/json' \
  -d '{"reason":"operator request"}'

curl -X POST 'http://localhost:8080/api/v1/instances/<key>/failures/<failure>/resolve' \
  -H 'Content-Type: application/json' \
  -d '{"retries":1}'

curl -X POST 'http://localhost:8080/api/v1/instances/<key>/failures/<failure>/terminate' \
  -H 'Content-Type: application/json' \
  -d '{"reason":"cannot recover"}'
```

Cancel, resolve, and terminate return `202 Accepted`.

## Register an agent

```bash
curl -X POST http://localhost:8080/api/v1/agents \
  -H 'Content-Type: application/json' \
  --data-binary @examples/agents/billing-analyst.json
```

Agent definitions are immutable. Posting an existing `agentId` creates the next
version. The response contains the assigned `version`.

## Register a connection

```bash
curl -X POST http://localhost:8080/api/v1/llm-connections \
  -H 'Content-Type: application/json' \
  --data-binary @examples/registry/litellm-local.json
```

`apiKey` is accepted on create and update. Read responses return
`apiKeyConfigured` instead of the key. Sending an empty key on update keeps the
existing value.

## Register a model

```bash
curl -X POST http://localhost:8080/api/v1/models \
  -H 'Content-Type: application/json' \
  --data-binary @examples/registry/opencode-chat.json
```

A model must reference an existing connection. Deleting a model is rejected
while an agent definition uses it.

## Human tasks

| Method | Path | Body |
| --- | --- | --- |
| `POST` | `/human-tasks` | `{ instanceKey, jobKey, name, description, candidateUsers, candidateGroups, priority, formKey }` |
| `POST` | `/human-tasks/{key}/assign` | `{ assignee }` |
| `POST` | `/human-tasks/{key}/unassign` | — |
| `POST` | `/human-tasks/{key}/complete` | `{ completedBy, variables }` |
| `POST` | `/human-tasks/{key}/update` | `{ dueDate, followUpDate, priority, candidateUsers, candidateGroups }` |

Completing a task resumes the workflow and applies the configured output
mapping.

## gRPC

The gRPC API is plaintext on `26500` with reflection enabled.

| Service | Methods |
| --- | --- |
| `WorkflowService` | `DeployWorkflow`, `GetWorkflow`, `ListWorkflows` |
| `InstanceService` | `CreateInstance`, `CancelInstance`, `GetInstance` |
| `JobService` | `ActivateJobs`, `StreamActivatedJobs`, `CompleteJob`, `FailJob`, `ThrowError`, `UpdateJobTimeout`, `UpdateJobRetries` |

Workers can use long polling or a server stream. Activation parameters include
`type`, `worker`, lock `timeout`, `maxJobsToActivate`, `fetchVariable`, and
`requestTimeout`.

Terminal job commands succeed only while the job is `ACTIVATED`. Later commands
return `NOT_FOUND` or `FAILED_PRECONDITION` and do not change state.

## Job lifecycle

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> ACTIVATED: claim
    ACTIVATED --> COMPLETED: CompleteJob
    ACTIVATED --> RETRIES_PENDING: FailJob with retries
    RETRIES_PENDING --> CREATED: available again
    ACTIVATED --> FAILED: retries exhausted
    ACTIVATED --> CANCELED: instance cancelled
    COMPLETED --> [*]
    FAILED --> [*]
    CANCELED --> [*]
```

## Authentication

The local demo uses a development identity for human tasks. Put the API behind
an authenticated gateway and connect a real identity provider before production.
Human task claim and completion should use the authenticated subject, not the
console's local "acting as" field.
