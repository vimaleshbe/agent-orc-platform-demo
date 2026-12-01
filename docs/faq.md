<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# FAQ

## Is this the platform source?

No. This repository is the public showcase: documentation, screenshots, and
example JSON. The platform source is separate. Email
[vimaleshbe@gmail.com](mailto:vimaleshbe@gmail.com) for access or licensing.

## What is the demo about?

Unsecured loan underwriting. Four specialist agents run in parallel, their
findings are joined and synthesized, a deterministic credit policy routes the
case, and a credit officer approves, counter-offers, or declines when manual
review is required.

## Is this a chatbot?

No. It is a durable workflow engine. Agents are steps in a versioned graph, with
parallel branches, gateways, retries, human tasks, and an audit trail.

## Where does the human fit?

A `humanTask` pauses the graph and creates a durable inbox item. The credit
officer sees the four specialist outputs, the underwriting memo, the policy
recommendation, and the eligible terms. Completion resumes the graph.

## How are agents and models configured?

Agents are versioned definitions with a model, prompt, skills, MCP tools, and
guardrails. Models and LLM connections live in registries. Provider keys are
sent only in the agent job payload.

## How do MCP tools work?

Register a streamable-HTTP MCP server. The engine connects, performs the
handshake, and discovers the tools. Agents select from the discovered set. Tools
are read-only in the Console; use Refresh after the server changes.

## What happens if a worker crashes?

Jobs have a lock deadline. The engine reclaims expired jobs and retries them.
Completed agent tool calls are checkpointed so a retry does not repeat them.

## Can the model decide the branch?

No. Gateways evaluate deterministic CEL conditions over instance variables. The
model writes evidence and recommendations; the policy service and gateway decide
the route.

## Is there a benchmark?

No benchmark claims are made here. The public material describes behavior and
scope, not performance comparisons.

## Does it support RAG?

Not natively yet. Agents use prompts, skills, and MCP tools today. Native RAG is
on the roadmap.

## Does it scale across multiple engines?

The current design runs one stateful engine with horizontally scalable workers.
Multi-engine availability through a replicated Raft log is planned.

## Is telemetry included?

Run-level audit is in the Console and PostgreSQL. OpenTelemetry traces, metrics,
and correlated logs are planned.

## What is the license?

AGPL-3.0-only. See [LICENSE](../LICENSE), [NOTICE](../NOTICE),
[TRADEMARK.md](../TRADEMARK.md), and [AI-POLICY.md](../AI-POLICY.md).
