<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# AgentOrch documentation

This is the public documentation set for the **Unsecured Loan Underwriting**
demo. It explains the workflow, the agents and tools, the human decision, the
API, and the operating model. It contains no platform source code.

## Start here

| I want to... | Read |
| --- | --- |
| See the product in order | [Console tour](console-tour.md) |
| Understand the loan graph | [Workflow reference](workflow-reference.md) |
| Inspect the agents and tools | [Agentic assets](agentic-assets.md) |
| Understand durability and approval | [Durability and human tasks](durability-and-human-tasks.md) |
| Call the API | [API](api.md) |
| Understand the architecture | [Architecture](architecture.md) |
| See the two demo runs | [Demo scenarios](demo-scenarios.md) |
| Deploy and secure it | [Operations and security](operations-and-security.md) |
| Compare with other platforms | [Comparison](comparison.md) |
| See planned work | [Roadmap](roadmap.md) |
| Get quick answers | [FAQ](faq.md) |

## The demo in one paragraph

An applicant requests INR 300,000 for 24 months. AgentOrch normalizes the
application, runs credit, income, cash-flow, and fraud checks in parallel, joins
the findings, has an underwriting agent write a decision memo, applies a
deterministic credit policy, and routes the case. If the amount is above the
auto-approval limit, a credit officer reviews the evidence and approves,
counter-offers, or declines. The loan worker then issues the offer.

## Conventions

- Expressions in the workflow start with `=`.
- `vars` is the instance scope.
- `result` is the job result inside output mappings.
- Agent nodes write `<node>_agent_details`, `<node>_agent_session`, and
  `<node>_output`.
- Public screenshots are from the same JSON that ships in `examples/`.
