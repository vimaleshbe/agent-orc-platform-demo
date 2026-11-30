<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Console tour

The AgentOrch Console is the operator surface for the engine. It covers the
visual designer, workflow and version views, the versioned agent registry, LLM
connections and models, live instances, variables, failures, the human task
inbox, and the operations log.

The screenshots below were captured from the local demo stack after seeding the
nine demo workflows.

## Dashboard

![Dashboard with active instances and one open failure](../images/console-dashboard.png)

The dashboard answers three questions first: what is running, what is failing,
and which workflows are producing those states. The top bar shows the running
engine version.

## Workflows

![Workflow workspace with the workflow list and graph](../images/console-workflows.png)

The workflow workspace keeps the list on the left and the selected graph on the
right. Each workflow exposes its latest version, running instance count, open
failures, and last start time. **Start instance** opens a dialog for the input
variables.

![Start instance dialog](../images/console-start-instance.png)

## Designer

![Visual designer with a selected agent task](../images/console-designer.png)

The designer edits the workflow as a graph: tasks, gateways, ends, edges, and
node properties. Graphs can be imported and exported as JSON and deployed as a
new immutable version.

![Designer with edge routing](../images/console-designer-edge.png)

Node positions and edge routes are stored in the browser so the layout survives
reloads.

## Agentic

The top bar has one **Agentic** destination with five tabs:

```text
Agents   Skills   MCP Servers   Models   LLM Connections
```

### Agents

![Agent registry with version history](../images/console-agents.png)

The agent registry stores immutable, versioned definitions. The left list shows
the latest version of each agent; the detail pane shows the prompt, model,
skills, MCP selections, guardrails, and version history.

### Agent wizard

![Agent wizard on the basics step](../images/console-agent-wizard-basics.png)

Creating an agent or a new version uses a four-step flow: **Basics**, **Model**,
**Tools**, and **Review**. **Next** validates the current step; **Back** keeps
the draft.

![Agent wizard on the model step](../images/console-agent-model.png)

The model step selects an alias from the model registry. The engine supplies the
endpoint from the model's connection at deploy time.

![Agent wizard on the tools step](../images/console-agent-editor.png)

The tools step selects skills from the skills registry and individual MCP tools
from the MCP registry. Tools are grouped by server; the server is inferred from
the tool key.

![Agent wizard review step](../images/console-agent-review.png)

The review step shows the guardrail policy names and a summary before the new
agent version is created.

### Skills

![Skills split view with instructions](../images/console-skills.png)

Skills are reusable instruction blocks. They are selected by name in an agent
definition and expanded into the prompt at deploy time.

### MCP servers

![MCP server with its tool allowlist](../images/console-mcp-servers.png)

The MCP registry stores HTTP-streamable endpoints and an optional tool
allowlist. Agents select individual tools from that allowlist.

### Models

![Model registry with the default chat model](../images/console-models.png)

Models are the aliases agents select. Each model points at a connection and
records the upstream model ID, context window, and tool/reasoning capabilities.

### LLM connections

![LLM connection with a configured API key](../images/console-llm-connections.png)

Connections record the provider, base URL, and API key. The key is injected into
the job payload when an agent job is created; it is not written into the
workflow definition. Read APIs expose only whether a key is configured.

## Human tasks

![Human task inbox with an agent draft under review](../images/console-human-tasks.png)

The inbox is the queue for approvals, reviews, and escalations. A task can come
from a workflow `humanTask` node or from an agent's `request_human_review` tool.
The detail pane shows assignee, candidates, priority, form key, variables, and
the completion form.

## Instance detail

![Instance detail with variables and element history](../images/console-instance.png)

Every instance page shows its state, workflow version, variables, element
history, active jobs, failures, and event timeline. Agent outputs include the
audited conversation, tool calls, usage, model, and finish reason.

## Failures

![Failure queue with a declined payment](../images/console-failures.png)

Failures are first-class operational objects. An operator can inspect the
error, the failing element, and the job, then resolve or terminate the failure
with a reason.

## Operations log

![Operations log for a failed instance](../images/console-operations-log.png)

The operations log is an append-only view of instance events. It is the fastest
way to answer “what happened, in what order?” during an incident.

## Gateway patterns

| Parallel split | Inclusive routing |
| --- | --- |
| ![Parallel enrichment](../images/console-parallel.png) | ![Inclusive routing](../images/console-inclusive.png) |

Parallel gateways split work and wait for a durable join. Inclusive gateways
activate every branch whose condition matches, then continue when the activated
branches complete.

## What to look for

- Start an instance from **Workflows** and follow it through **Instance detail**.
- Open **Human Tasks** while an agent draft is waiting for review.
- Open **Failures** after the declined-payment demo and resolve it.
- Switch between agent versions in **Agentic → Agents** to see the immutable
  history.
- Open **Agentic → Models** and **LLM Connections** to see how infrastructure is
  separated from agent definitions.
