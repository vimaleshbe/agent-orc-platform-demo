<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Durability and human tasks

AgentOrch is built for work that must not disappear when a worker restarts or a
person takes a day to decide.

## Durable execution

- PostgreSQL is the source of truth for instances, elements, jobs, failures,
  human tasks, and event history.
- Redis carries wake-up hints only; losing it does not lose work.
- Jobs have a lock deadline. If a worker disappears, the job is reclaimed and
  retried.
- Every retry sees the same instance variables and the same pinned workflow
  version.
- Agent tool calls and sessions are checkpointed per job so a retry does not
  repeat completed tool calls or model turns.

## The loan example

The four checks run as independent jobs. The join does not start underwriting
until all four complete. If a worker dies during the credit check, the engine
reclaims the job; the other branches keep their results.

## Human tasks

A `humanTask` node creates a durable task and pauses the graph. The task has:

- a candidate group, priority, due date, and form key;
- input variables selected by the workflow;
- assignment and completion actions;
- a completion payload that merges into the instance.

The loan demo pauses at **Credit officer review** because the requested amount
is above the auto-approval limit. The officer sees the four specialist outputs,
the underwriting memo, the policy recommendation, the max eligible amount, and
the suggested rate.

Completion:

```json
{
  "officer_decision": "approve",
  "approved_amount": 300000,
  "approved_rate": 14.5,
  "approved_tenure": 24,
  "officer_note": "Approved after review."
}
```

The officer gateway then routes to `issue-loan-offer`.

## Why this matters

Most agent demos stop at a chat transcript. A durable workflow gives you:

- **recoverable work** after a crash or deploy;
- **an auditable decision trail** with the evidence attached;
- **a real pause** for people, not a prompt asking the model to wait;
- **repeatable execution** with pinned versions and idempotent jobs.

## Current limits

- No task listeners or SLA escalation.
- No built-in identity provider; candidate groups are labels, not authorization.
- Human task forms are referenced by `formKey`; the Console shows the input and
  a generic completion form.
