<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Demo scenario

One workflow, five agents, real tools, and a human decision.

## The situation

> “I was charged twice for my subscription and now I can’t reset my password.
> I need this fixed and I want to know what happened.”

A single general-purpose agent would have to classify, investigate billing,
debug access, check policy, and write the reply. AgentOrch splits the work and
keeps the orchestration, state, and audit in the engine.

## The graph

```mermaid
flowchart LR
    S([Escalation]) --> I[Intake Analyst]
    I --> F{{Parallel fan-out}}

    F --> B[Billing Analyst<br/>lookup_customer<br/>list_recent_orders<br/>check_refund_policy]
    F --> T[Technical Analyst<br/>lookup_customer<br/>search_knowledge]
    F --> P[Policy Analyst<br/>search_knowledge<br/>check_refund_policy]

    B --> J{{Join}}
    T --> J
    P --> J

    J --> R[Response Writer]
    R --> H[Human Review]
    H --> D{Approved?}
    D -->|yes| E([Reply approved])
    D -->|no| X([Escalated])
```

## What runs

1. **Intake Analyst** classifies the request as billing plus account access,
   sets urgency, and lists the questions the specialists should answer.
2. The parallel gateway activates **Billing**, **Technical**, and **Policy** at
   the same time.
3. Each specialist calls only its own MCP tools:
   - billing: customer profile, recent orders, refund policy;
   - technical: customer profile, knowledge search;
   - policy: knowledge search, refund policy.
4. The join waits for all three specialists.
5. **Response Writer** synthesizes the intake note and all three findings into a
   customer reply.
6. The workflow creates a durable human task with the request, findings, and
   draft.
7. Approval routes to **Reply approved**; rejection routes to an escalation
   end state.

During execution, the instance graph shows a green **Running** token above each
specialist at the same time. The token turns amber at the human task and red if
the element fails. See the
[Console tour](console-tour.md#live-execution-tokens).

## Two seeded runs

| Run | State | What it shows |
| --- | --- | --- |
| Waiting for review | `ACTIVE` | The full multi-agent analysis is complete and a person must decide |
| Approved | `COMPLETED` | The approval path and a finished, auditable instance |

## What to look for

- **Agents** — five versioned definitions, each with its own prompt, model,
  skills, MCP tools, and guardrails.
- **Billing Analyst** — three MCP tools selected individually.
- **Technical Analyst** — a different tool set.
- **Policy Analyst** — policy and knowledge tools.
- **Human Tasks** — the draft plus all specialist findings.
- **Instance** — element history, variables, agent sessions, and tool calls.
- **Agentic → Models / LLM Connections** — infrastructure stays outside the
  workflow JSON.

## Why it matters

The interesting part is not that an LLM can write a support reply. It is that
the platform can:

- run five agents in one durable instance;
- fan out and join without losing a branch;
- give each agent a different tool scope;
- survive retries and worker restarts;
- pause for a human without holding a thread;
- keep the model, endpoint, and key out of the graph; and
- show exactly what every agent did, in order.

See the [Console tour](console-tour.md) for screenshots of each step.
