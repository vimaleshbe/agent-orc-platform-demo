<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Operations and security

AgentOrch is designed to be operated like a workflow engine: state is durable,
failures are explicit, and every action is visible in the Console.

## Health

The engine exposes health on its management port and through the container
health check. A healthy stack means:

- PostgreSQL is accepting connections;
- PgBouncer can reach PostgreSQL;
- Redis is authenticated and reachable;
- LiteLLM (when used) is ready;
- the engine can reach its database and Redis;
- workers are connected to the gRPC stream.

Check the Console version indicator or the platform info endpoint before running
a demo.

## Logs

- The engine logs structured ECS JSON.
- Java and Python workers log in their own formats.
- Container logs rotate with a bounded size and file count.
- The operations log in the Console is the instance-level audit trail; process
  logs are for infrastructure diagnosis.

## Scaling

- The engine is stateless apart from PostgreSQL and Redis; run one writer
  engine per environment unless the deployment is designed for multiple nodes.
- Service workers scale horizontally by job type.
- The agent worker scales separately because model calls dominate its cost.
- PostgreSQL and PgBouncer pool sizes should be sized together; adding workers
  without pool capacity creates connection pressure.
- Redis wake-ups are low-latency hints, not the source of truth.

## Reset

For a disposable local demo, stop the Compose project and remove its volumes:

```bash
docker compose -f deploy/compose.yaml down -v
```

This removes the database. Restart the stack and reseed to rebuild the demo.
Never run this against an environment with data you need.

## Credentials

| Secret | Where it lives |
| --- | --- |
| Database and Redis passwords | Deployment environment |
| LLM provider API keys | LLM connection registry, passed to the worker only in the agent job payload |
| MCP credentials | Per-workflow MCP headers |
| Model gateway master key | Gateway and seed configuration |

The LLM connection read API exposes only `apiKeyConfigured`, never the key.
Rotating a key applies to new agent jobs without redeploying the workflow.

Store keys in a secret manager or enable database encryption at rest for
production. Do not put real keys in workflow JSON, screenshots, issues, or this
public repository.

## Guardrails

Guardrail policy names are recorded on the agent definition. Enforcement happens
in the model gateway (for example LiteLLM), not in the workflow engine. Keep the
policy definitions and the agent names in sync; the engine records the name for
audit.

## Security posture

- Put the Console and API behind TLS and an authenticated reverse proxy.
- Connect an identity provider before using human tasks in production; the local
  "acting as" field is a development convenience.
- Restrict MCP endpoints to trusted networks.
- Scope MCP credentials per workflow.
- Apply least privilege to database and Redis roles.
- Keep container capabilities dropped and run as non-root.
- Treat agent output as untrusted input to downstream systems.
- Review tool allowlists before exposing a server to agents.

## Recovery

| Situation | Action |
| --- | --- |
| Worker lost during a job | The lock expires; the job is requeued |
| Job failed and retries remain | The engine retries with backoff |
| Retries exhausted | Inspect the failure; resolve to requeue or terminate |
| Instance stuck on a job type with no worker | Start a worker for that type or terminate the instance |
| Human task needs reassignment | Assign or unassign from the inbox or API |
| Agent side effect may have repeated | Inspect the checkpointed tool steps and the instance history |
| Database lost in a disposable demo | Reset the project and reseed |

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Console API calls fail | Engine is running and the dashboard profile is active |
| Instance stays `ACTIVE` | Its job type has a connected worker, or it is waiting on a human task |
| Workflow will not deploy | Validation list in the Designer: default branch, `jobType`, cycles, unreachable nodes |
| `Unknown skill` / `Unknown MCP server` / `Unknown model` | The referenced registry entry exists and is enabled |
| `401` from the model endpoint | The connection key matches the provider or gateway key |
| Agent output is empty | Inspect the session conversation and worker logs |
| Human task inbox is empty | Filter state; the task may be completed or the instance may not have reached it |
| Dashboard counts look stale | Refresh; the Console queries live engine state |

## Data and audit

- Workflow definitions and agent definitions are versioned and immutable.
- Instances keep variables, element history, jobs, failures, and events.
- Agent sessions keep the conversation, tool calls, usage, model, and finish
  reason.
- Completed jobs remove the LLM key from returned variables.
- Human tasks keep assignment and completion history.

## License

Documentation and images in this repository are AGPL-3.0. The AgentOrch name and
logo are trademarks; see `TRADEMARK.md`. For commercial licensing or a production
deployment, contact **[vimaleshbe@gmail.com](mailto:vimaleshbe@gmail.com)**.
