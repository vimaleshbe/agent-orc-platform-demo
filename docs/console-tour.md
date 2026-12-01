<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Console tour

The AgentOrch Console is the operator surface for the engine. This tour follows
the **Customer Escalation Triage** demo: five agents, three scoped MCP tool
sets, a synthesis step, and a human approval.

<p align="center">
  <a href="../media/agentorch-console-tour.mp4">Watch the recording</a>
</p>

![AgentOrch Console tour](../media/agentorch-console-tour.gif)

## Dashboard

![Dashboard with the multi-agent run](../images/console-dashboard.png)

The dashboard shows running and finished instances and any open failures. The
demo has one run waiting at human review and one completed run.

## Workflows

![Customer Escalation Triage graph and instances](../images/console-workflows.png)

The workflow workspace keeps the list on the left and the selected graph on the
right. The graph shows intake, the parallel fan-out to three specialists, the
join, the response writer, and the human decision.

## Designer

![Visual designer with the escalation graph](../images/console-designer.png)

The designer edits the same graph visually: tasks, gateways, ends, edges, and
node properties. Graphs are imported and exported as JSON and deployed as a new
immutable version. Nodes and edges keep their positions in the JSON, so a
deployed graph opens exactly as authored. Edges support drag-to-move bendpoints:
double-click an edge to add one, drag it to reposition, and double-click it to
remove it. **Undo** and **Redo** in the toolbar (or `Ctrl+Z` / `Ctrl+Shift+Z`)
step through canvas edits, and nodes and bendpoints snap to a 10px grid.

![Edge selected with bendpoints and the Waypoints panel](../images/console-designer-waypoints.png)

## Agentic → Agents

![Five versioned agents](../images/console-agents.png)

Every specialist is its own immutable agent definition. The list shows the
latest version of each; the detail pane shows the model, skills, MCP tools,
guardrails, prompt, and version history.

## Agent wizard

![Billing agent with three scoped MCP tools open](../images/console-agent-editor.png)

The **Tools** step selects skills from the skills registry and individual MCP
tools from the server allowlist. The billing agent gets exactly three tools:
customer lookup, recent orders, and refund policy.

## Skills

![Support triage skill](../images/console-skills.png)

Skills are reusable instruction blocks. The intake and response writer agents
load `support-triage`; the specialists rely on their prompts and tools.

## MCP servers

![MCP server with five tools](../images/console-mcp-servers.png)

The example MCP server exposes five tools. Agents select individual tools from
this list; a server is never granted wholesale.

## Models

![OpenCode Chat model](../images/console-models.png)

Models are aliases agents select. This model points at the local connection and
records its tool and reasoning capabilities.

## LLM connections

![Local LiteLLM connection](../images/console-llm-connections.png)

The connection stores the provider, base URL, and API key. The key is sent to
the worker only in the agent job payload; it is not written into the workflow
definition. Read APIs expose only whether a key is configured.

## Human tasks

![Review escalation reply with specialist findings](../images/console-human-tasks.png)

The human task includes the request, customer ID, the intake agent's init props
and session, the specialist outputs, and the drafted reply. The reviewer can
claim, approve, or reject.

Long values are truncated to three lines. Click the eye icon to open the full
value; JSON is pretty-printed.

![The intake agent session as formatted JSON](../images/console-human-variable-expanded.png)

The variable contract is explicit:

- `<agent>_agent_details` — model, prompt, skills, MCP selection, guardrails,
  connection.
- `<agent>_agent_session` — session, conversation, tool calls, usage, model, and
  finish reason.
- `<agent>_output` — the agent's final text.

## Instance detail

![Completed multi-agent instance](../images/console-instance.png)

The instance page shows the graph, element history, variables, agent outputs,
and the operations log. Every agent session and tool call is persisted.

## Live execution tokens

The instance graph puts a token above every task that needs attention:

| Token | Meaning |
| --- | --- |
| **Green Running** | The task is executing right now |
| **Amber Waiting for human** | A durable human task is open |
| **Gray Completed** | The task is finished; it is not live |
| **Red Incident** | The task failed |

![Three parallel specialists running at the same time](../images/console-instance-running.png)

The three specialists show green tokens simultaneously because the parallel
gateway activates all three jobs. This is the fastest way to see which component
is live.

![Waiting for human review](../images/console-instance-waiting.png)

When the workflow reaches the human task, the token changes to amber. The
instance is still active, but no worker is running.

![Failed task with a red Incident token](../images/console-instance-incident.png)

A failed task gets a red Incident token and a red node outline. Green is reserved
for live execution.

## Operations log

![Instance event log](../images/console-operations-log.png)

The operations log is the append-only event timeline for the instance. It is the
fastest way to answer “what happened, in what order?”

## What to look for

- Open **Agentic → Agents** and compare the five definitions.
- Open **Billing Analyst → Tools** to see the three selected MCP tools.
- Open **Human Tasks** and read the specialist findings and draft.
- Open the completed instance and inspect the variables and event log.
- Open **Models** and **LLM Connections** to see what stays out of the workflow
  JSON.
