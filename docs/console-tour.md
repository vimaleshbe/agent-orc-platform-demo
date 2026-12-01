<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Console tour

A walkthrough of the **Unsecured Loan Underwriting** demo.

## Dashboard

![Dashboard with one active loan instance](../images/console-dashboard.png)

The dashboard shows active instances, failures, and work grouped by workflow.
The demo has one active loan instance and no open failures.

## Workflows

![Loan workflow and instance list](../images/console-workflows.png)

Select **Unsecured Loan Underwriting**. The sidebar dropdown switches between
all workflows and a single workflow. The graph shows the deployed JSON; the
table below lists instances for the selected workflow and version.

The graph is a versioned DAG:

- intake and normalization;
- four parallel checks;
- a join;
- the underwriting agent;
- the policy gate;
- the decision and officer branches;
- five possible endings.

## Designer

![Designer with the loan graph](../images/console-designer.png)

The Designer edits the same JSON. Nodes and edges carry explicit coordinates and
waypoints, so the layout is stable instead of auto-arranged on every open.

Key interactions:

- drag nodes and bendpoints; both snap to a 10 px grid;
- double-click an edge to add a bendpoint;
- drag a bendpoint to move it, double-click it to remove it;
- undo and redo from the toolbar or with `Ctrl+Z` / `Ctrl+Shift+Z`;
- import, export, auto-layout, and deploy.

## The running instance

![Loan instance with graph, history, and variables](../images/console-instance.png)

The instance page shows:

- the workflow, instance key, version, start time, and business key;
- the graph with live state;
- instance history;
- variables;
- failures;
- the operations log.

The divider between the graph and the lower panel is draggable. The graph has a
minimum height and cannot be collapsed completely.

In the demo the four parallel checks have completed and the instance is waiting
at **Credit officer review**.

## The human decision

![Credit officer review with evidence](../images/console-human-task.png)

The credit officer sees the task metadata, candidate group, priority, and the
variables passed by the workflow:

- the application summary;
- the intake details and session;
- the four specialist outputs;
- the underwriting memo;
- the policy recommendation, risk grade, eligible amount, and suggested rate.

The officer completes the task with:

```json
{
  "officer_decision": "approve",
  "approved_amount": 300000,
  "approved_rate": 14.5,
  "approved_tenure": 24,
  "officer_note": "Approved after review."
}
```

The officer gateway then routes to the offer path.

## Agents

![Six versioned loan agents](../images/console-agents.png)

Each agent is an immutable version. The detail pane shows the model, reasoning
effort, skills, MCP tools, guardrails, system prompt, and version history.

## Skills

![Loan skills](../images/console-skills.png)

Skills are reusable instruction blocks. Agents reference them by name; the engine
embeds the current text in the agent job.

## MCP tools

![Loan MCP server with nine discovered tools](../images/console-mcp.png)

The engine connects to the streamable-HTTP MCP server, performs the handshake,
and discovers the tools. The Console shows the tools read-only. Use **Refresh
tools** after the server changes.

## Models and connections

![Registered model](../images/console-models.png)

![Local LiteLLM connection](../images/console-connections.png)

A model has a name and a connection. A connection has a provider, base URL, and
API key. The key is stored server-side and sent only in the agent job payload.

## What to try

1. Open the instance and follow the four parallel lanes into the join.
2. Expand `underwriting_output` and compare it with the four specialist outputs.
3. Open the human task and complete it as approved.
4. Watch the officer gateway issue the offer.
5. Open the Agents tab and compare the tools assigned to each agent.
