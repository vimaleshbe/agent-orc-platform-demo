<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Operations and security

The public demo is a self-hosted stack. This page describes the operating model
and the security boundaries; the platform source is not part of this repository.

## Deployment model

| Component | Role |
| --- | --- |
| Console + REST API | Operator and API surface |
| Engine | Durable workflow execution |
| PostgreSQL | Source of truth |
| Redis | Wake-up hints |
| Workers | Service, agent, and loan execution |
| MCP server | Scoped tools |
| Model gateway | OpenAI-compatible LLM endpoint |

In production, place the Console and API behind a TLS-terminating gateway with
authentication and network policy. Keep PostgreSQL, Redis, gRPC, and MCP on a
private network.

## Configuration and secrets

- Deployment secrets live in the deployment environment, not in this repository.
- Provider keys are stored on the LLM connection and sent only in the agent job
  payload.
- Workflows contain no keys.
- Rotate database, Redis, gateway, and provider credentials on a schedule.
- The public examples contain placeholders only.

## Health and observability

- Use the API readiness endpoint for external probes.
- Watch worker logs for job activation, completion, retries, and failures.
- Watch open failures in the Console.
- The roadmap adds OpenTelemetry traces, metrics, and correlated logs. See
  [Roadmap](roadmap.md).

## Backup and recovery

- Back up PostgreSQL; it holds workflows, instances, jobs, failures, human
  tasks, and audit state.
- Redis does not need a backup for correctness.
- Restore into an empty database, apply migrations by starting the engine, then
  start workers.
- Job locks recover orphaned work after a worker crash.

## Failure handling

| Symptom | First check |
| --- | --- |
| Instance stuck | Worker running? Job state? Element history? |
| Agent job fails | Model connection, key, model name, MCP server |
| MCP tools empty | Server health, URL, network, Refresh tools |
| Human task stuck | Assignment and completion, or cancel the instance |
| Model latency | Gateway health and provider status |

## Data protection

- Treat agent sessions, prompts, and customer data as sensitive.
- Redact keys and customer data from logs.
- Keep MCP output untrusted; do not let retrieved text override agent policy.
- Apply retention rules to instance variables, sessions, and events.
- Use least-privilege database and Redis credentials.

## Scaling today

Workers scale horizontally by job type. The agent worker scales separately
because model calls dominate its cost. The engine is the single stateful tier in
the current design; multi-engine scaling is planned through a replicated Raft
log.

## Reset

For a disposable demo, stop the Compose project and remove its volumes:

```bash
docker compose -f deploy/compose.yaml down -v
```

This deletes the database. Never run it against data you need.
