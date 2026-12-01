<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Comparison

AgentOrch is not a graph library, a tracing service, an automation canvas, or a
single-agent framework. It is a **control plane** for durable agentic work:
workflow versions, job execution, retries, human tasks, agent/model/tool
registries, and run-level audit in one system.

This comparison is based on public positioning and common usage. It is
qualitative, not a benchmark. Verify current vendor documentation before making
a decision.

## At a glance

| Platform | Primary strength | Where AgentOrch differs |
| --- | --- | --- |
| **LangGraph + LangSmith** | Code-first agent graphs, checkpointing, tracing, and evaluation | AgentOrch adds a visual operations Console, versioned agent/model/tool registries, deploy-time pinning, and a human task inbox |
| **n8n** | Low-code automation and a large integration catalogue | AgentOrch is not an integration catalogue; it focuses on durable multi-agent execution, versioning, and auditable human work |
| **Temporal** | General-purpose durable execution with strong reliability primitives | AgentOrch is domain-specific: agents, skills, MCP tools, models, human tasks, and their registry and audit model are built in |
| **CrewAI / AutoGen** | Multi-agent collaboration patterns and fast prototyping | AgentOrch adds a durable DAG around the agents, pinned versions, human work, and operator-grade state |
| **Dify / Flowise** | Fast LLM app, RAG, and visual agent building | AgentOrch focuses on long-running orchestration and operations rather than prompt/app authoring |
| **Custom glue** | Maximum flexibility | AgentOrch provides the state model, retries, recovery, registries, Console, and audit out of the box |

## Capability matrix

Legend: **●** native, **◐** partial or via a companion product, **○** different
scope, **—** not a focus.

| Capability | AgentOrch | LangGraph + LangSmith | n8n | Temporal | CrewAI / AutoGen | Dify / Flowise |
| --- | --- | --- | --- | --- | --- | --- |
| Visual workflow canvas | ● | ○ | ● | ○ | ○ | ● |
| Code-first / JSON graph authoring | ● | ● | ◐ | ● | ● | ◐ |
| Durable execution | ● | ◐ | ◐ | ● | ○ | ○ |
| Versioned workflows + pinning | ● | ◐ | ◐ | ◐ | ○ | ◐ |
| Versioned agent definitions | ● | ○ | ○ | ○ | ◐ | ◐ |
| Model / connection registry | ● | ○ | ◐ | ○ | ○ | ◐ |
| Skills registry | ● | ○ | ○ | ○ | ◐ | ◐ |
| MCP tool allowlists per agent | ● | ◐ | ◐ | ○ | ◐ | ◐ |
| Parallel fan-out + durable join | ● | ● | ● | ● | ◐ | ◐ |
| Human task inbox + claim/complete | ● | ○ | ◐ | ◐ | ◐ | ◐ |
| Agent HITL that resumes the conversation | ● | ◐ | ○ | ○ | ◐ | ○ |
| Tool-call checkpoint replay | ● | ◐ | ○ | ◐ | ○ | ○ |
| Run-level conversation/tool audit | ● | ● | ◐ | ◐ | ◐ | ◐ |
| Self-hosted control plane | ● | ◐ | ● | ● | ● | ● |
| Broad SaaS integration catalogue | ○ | ○ | ● | ○ | ○ | ○ |
| Tracing / evaluation depth | ◐ | ● | ○ | ○ | ○ | ◐ |
| Native RAG | ○ (roadmap) | ◐ | ◐ | ○ | ◐ | ● |

## LangGraph + LangSmith

**Strong when:** the team wants code-first graphs, fine-grained state control,
and mature tracing/evaluation.

**AgentOrch difference:**

- graph, agents, skills, models, and tools are console-managed assets with
  version history;
- deployments pin the agent version and resolve model/connection details;
- human tasks are durable engine objects with an operator inbox;
- the Console is the primary operator surface.

**Tradeoff:** LangSmith's evaluation and observability depth is ahead of
AgentOrch's current tracing surface.

## n8n

**Strong when:** the problem is mostly SaaS integration plumbing and a large
connector catalogue is the fastest path.

**AgentOrch difference:** long-running agent instances with pinned definitions,
retry state, model and connection registries, and durable human approval.

**Tradeoff:** n8n has a much broader connector catalogue.

## Temporal

**Strong when:** the team needs a general-purpose durable execution platform and
already has engineering capacity to build the agent, model, tool, and human
layers.

**AgentOrch difference:** those layers are built in, including the Console,
registries, MCP discovery, and human task inbox.

**Tradeoff:** Temporal is a stronger general workflow substrate and has a larger
operations ecosystem.

## CrewAI / AutoGen

**Strong when:** the team is prototyping multi-agent collaboration and wants
framework-level agent ergonomics.

**AgentOrch difference:** a durable graph, pinned versions, a policy gate,
human approval, and operator audit around the agents.

**Tradeoff:** CrewAI and AutoGen are lighter to start for pure prototyping.

## Dify / Flowise

**Strong when:** the goal is a fast LLM app, prompt/RAG authoring, or a visual
prototype.

**AgentOrch difference:** durable long-running orchestration, human work, model
and tool governance, and run-level operations.

**Tradeoff:** Dify and Flowise are ahead on app-building ergonomics and, for
Dify, native RAG.

## Where AgentOrch fits

- Agentic decisions with real money, risk, or compliance impact.
- Work that must pause for a person and resume later.
- Multiple specialist agents whose evidence must be joined and audited.
- Teams that need versioned agents, models, and tools rather than prompts in
  code.
- Self-hosted deployments with private data and tools.

## Where it does not fit

- Simple single-prompt apps.
- Pure SaaS integration plumbing.
- Teams that want a hosted evaluation platform first and foremost.
- Workloads that need native RAG today; that is on the roadmap.

## Related

- [Roadmap](roadmap.md)
- [Architecture](architecture.md)
- [Agentic assets](agentic-assets.md)
