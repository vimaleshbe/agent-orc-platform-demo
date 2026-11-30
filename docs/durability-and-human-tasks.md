<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Durability and human tasks

Agentic workflows are long-running. Models are slow, tools fail, workers
restart, and people take time to respond. AgentOrch keeps all of that state in
PostgreSQL so an instance can survive process loss without losing its place.

## Durable state

- PostgreSQL is the source of truth for workflows, instances, elements, jobs,
  failures, human tasks, agent steps, and events.
- Redis provides low-latency dispatch wake-ups, not durable state.
- Workers receive jobs over gRPC and send completion, failure, or checkpoint
  commands back to the engine.
- Job locks expire and are recovered, so a lost worker does not strand work.

## Retries

A failed service or agent job can be retried with backoff. The instance records
each attempt, the error, and the resulting state. Failures that exhaust retries
become operator-visible failures.

![Failure queue](../images/console-failures.png)

An operator can resolve a failure to requeue the job, or terminate it with a
reason. Every action is recorded in the operations log.

## Agent tool-step checkpoints

During an agent run, each tool call is checkpointed with a deterministic step
key derived from the tool name, arguments, and occurrence count.

On a retry:

1. the worker recomputes the step key;
2. if the checkpoint exists, the stored result is replayed;
3. otherwise the tool executes and the result is stored.

This prevents a retry from repeating a side effect such as a payment, a ticket
update, or an external write. The model turn itself is not replayed from a
checkpoint; the checkpoint boundary is the tool call. The human review tool is
intentionally excluded because it creates a durable task.

## Human tasks

A `humanTask` node creates a durable task and pauses the instance without holding
a worker thread. The task appears in the inbox with:

- workflow and instance links;
- assignee, candidates, priority, due date, and follow-up date;
- form key and variables;
- source (workflow node or agent tool).

![Human task inbox](../images/console-human-tasks.png)

Completing a task merges the submitted variables, applies the output mapping,
and resumes the graph. The task remains in history with who completed it and
when.

## Agent human-in-the-loop

An agent can call `request_human_review` before sending consequential output.
The workflow creates a durable human task and pauses the agent run. When the
person responds, the same conversation resumes with the decision as the next
message.

This is deliberately shaped like a tool call:

- the agent does not hold a thread while waiting;
- the waiting state is durable;
- the resumed run receives the human decision;
- the conversation stays auditable.

## What is and is not checkpointed

| Checkpointed | Not checkpointed |
| --- | --- |
| Completed tool calls and their results | Individual model turns |
| Job state and retry counters | Provider-side session state |
| Human task creation and completion | In-memory worker state |
| Instance variables and element history | External system state |

The result is at-least-once execution with idempotent replay at the tool
boundary, not a full deterministic replay of the model.
