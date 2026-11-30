<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# FAQ

## Is the platform source in this repository?

No. This repository is the public showcase: documentation and screenshots only.
The platform source, deployment configuration, and example workers are not
published here. Email **[vimaleshbe@gmail.com](mailto:vimaleshbe@gmail.com)** for
a walkthrough, access, or commercial licensing.

## Why is there no code?

The goal is a clean public view of the product: what it does, how the Console
feels, how agents and infrastructure are separated, and what a demo run proves.
Source access is a separate conversation.

## Is AgentOrch a workflow engine or an agent framework?

Both, in one control plane. It executes versioned JSON DAGs and includes a
first-class agent worker. Deterministic tasks, LLM agents, MCP tools, gateways,
and human approvals live in the same durable instance.

## Which model providers are supported?

The agent worker calls an OpenAI-compatible endpoint. LiteLLM is the supported
multi-provider gateway: configure provider models in LiteLLM, register a LiteLLM
connection, and expose aliases in the model registry. OpenAI-compatible
endpoints such as OpenAI, Azure OpenAI, and Ollama can also be used directly.

Direct Anthropic or Google SDK adapters would be a worker-side addition. The
connection registry records the provider so the model is not tied to one
gateway, but the client implementation still needs the matching adapter.

## How are API keys handled?

- A connection stores the key.
- Read APIs return only whether a key is configured.
- The engine adds the key to the agent job payload when the job is created.
- The key is not written into the workflow definition.
- The worker removes it from the variables it returns.

For production, use database encryption at rest or a secret-manager-backed
resolver.

## What happens when an agent retries?

Tool calls are checkpointed with a deterministic key. A retry replays a
completed tool result instead of repeating the side effect. The checkpoint
boundary is the tool call, not an individual model turn.

## How does human-in-the-loop work?

An agent can call `request_human_review`. The engine creates a durable human
task and pauses the workflow without holding a worker. Completing the task
resumes the same agent conversation with the decision.

## Can a workflow override the agent?

Yes. Node input wins over the agent definition and the model registry, so one
task can override the prompt, model, endpoint, or key without forking the agent.

## Does a skill change affect running workflows?

No. Skill instructions and MCP selections are expanded when the workflow is
deployed. A running instance keeps its pinned definition. Create a new
deployment to pick up changes.

## Does a connection key change require redeploying?

No. The key is injected at job creation, so new jobs use the current connection
key. Running jobs keep the key they started with.

## Can I use multiple agents in one workflow?

Yes. A graph can contain multiple `agentTask` nodes, each referencing a
different agent or version. The demo runs five agents in one workflow: intake,
three parallel specialists, and a response writer.

## Is there a hosted demo?

The current demo runs locally. For a guided walkthrough or a hosted demo,
contact **[vimaleshbe@gmail.com](mailto:vimaleshbe@gmail.com)**.

## Can I use the name or logo?

AgentOrch and the AgentOrch logo are trademarks. See `TRADEMARK.md`. Do not use
the name or logo to imply endorsement or to brand a derived product without
permission.

## What is the license?

Documentation and images in this repository are licensed under AGPL-3.0. See
`LICENSE`, `NOTICE`, and `PROVENANCE.md`.
