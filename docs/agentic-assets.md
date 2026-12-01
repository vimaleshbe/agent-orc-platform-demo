<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Agentic assets

The loan demo is assembled from versioned agents, reusable skills, a scoped MCP
server, a model, and a connection.

## Agents

Every agent is an immutable version with its own model, prompt, skills, MCP
tools, and guardrails.

| Agent | Responsibility | Skill | MCP tools |
| --- | --- | --- | --- |
| **Loan Intake** | Normalizes the application, flags missing or inconsistent data | `loan-intake` | `get_product_terms`, `get_required_documents` |
| **Credit Analyst** | Interprets the bureau report against policy | `credit-bureau-analysis` | `get_credit_policy`, `get_risk_bands` |
| **Income Analyst** | Verifies income and employment confidence | `income-verification` | `get_income_guidelines` |
| **Cash-Flow Analyst** | Assesses statements, obligations, affordable EMI | `cashflow-analysis` | `get_affordability_rules` |
| **Fraud Analyst** | Reviews identity, watchlist, velocity, mismatch | `fraud-screening` | `get_fraud_rules`, `check_watchlist` |
| **Loan Underwriter** | Combines all findings into a decision memo | `unsecured-loan-underwriting` | `get_credit_policy`, `get_risk_bands`, `get_product_terms`, `calculate_affordability` |

Definitions: [`examples/agents`](../examples/agents).

### What each agent returns

Every agent task writes three variables into the instance:

- `<node>_agent_details` — the resolved prompt, model, skills, and tools;
- `<node>_agent_session` — the conversation and tool trace;
- `<node>_output` — the final text.

For example, `intake_output`, `credit_output`, `income_output`,
`cashflow_output`, `fraud_output`, and `underwriting_output`.

## Skills

Skills are reusable instruction blocks. The engine embeds the current skill text
in the agent job.

| Skill | Used by |
| --- | --- |
| `loan-intake` | Loan Intake |
| `credit-bureau-analysis` | Credit Analyst |
| `income-verification` | Income Analyst |
| `cashflow-analysis` | Cash-Flow Analyst |
| `fraud-screening` | Fraud Analyst |
| `unsecured-loan-underwriting` | Loan Underwriter |

Definitions: [`examples/skills`](../examples/skills).

## MCP server

The demo uses `unsecured-loan-mcp`, a streamable-HTTP policy server.

| Tool | Purpose |
| --- | --- |
| `get_product_terms` | Amount, tenure, rate, fee, and auto-approval limits |
| `get_required_documents` | Documents by employment type |
| `get_credit_policy` | Score bands, utilization, hard-decline rules |
| `get_risk_bands` | A–E grades and rate ranges |
| `get_income_guidelines` | Income verification and FOIR guidance |
| `get_affordability_rules` | FOIR cap, max EMI, residual income |
| `get_fraud_rules` | Velocity, watchlist, identity, employer rules |
| `check_watchlist` | Mock PAN watchlist lookup |
| `calculate_affordability` | Max EMI and eligible principal |

The engine discovers these tools from the server; the Console shows them
read-only. Registration: [`examples/registry/unsecured-loan-mcp.json`](../examples/registry/unsecured-loan-mcp.json).

## Model and connection

The workflow does not contain provider details. The engine resolves:

- a **connection**: provider, base URL, and key;
- a **model**: the name sent to the gateway.

Example registrations:

- [`examples/registry/litellm-local.json`](../examples/registry/litellm-local.json)
- [`examples/registry/opencode-chat.json`](../examples/registry/opencode-chat.json)

The key is configured at runtime and sent only in the agent job payload.

## Versioning

Creating a new agent version does not rewrite deployed workflows. A deployment
pins the agent version it referenced. Change an agent, publish a new version,
then deploy a new workflow version when you want instances to use it.
