<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Demo scenarios

The local demo seeds nine workflows and starts fifteen instances. Together they
exercise deterministic tasks, gateways, agent tasks, MCP tools, retries,
failures, and human work.

![Workflow workspace](../images/console-workflows.png)

## What the seed does

1. Registers the local LLM connection and `opencode-chat` model.
2. Registers the example MCP server and the demo skills.
3. Creates the `support-drafter` agent and pins it in the agent workflow.
4. Deploys all nine workflows.
5. Starts the demo instances.

## The nine workflows

| Workflow | Pattern | Expected demo state |
| --- | --- | --- |
| **Sequential work** (`start-jw1-jw2-end`) | Two service tasks across two workers | Two completed instances |
| **Order fulfillment** (`order-fulfillment`) | Exclusive gateway, validation, payment | Three completed, one active failure (declined payment) |
| **Parallel enrichment** (`parallel-enrichment`) | Parallel split and durable join | Two completed instances |
| **Inclusive routing** (`inclusive-routing`) | Multiple conditional branches | Two completed instances |
| **Coin flip** (`coin-flip`) | Agent plus skill | One completed instance |
| **MCP agent** (`mcp-agent`) | Agent discovers and calls an MCP tool | One completed instance |
| **Agent draft review** (`agent-review`) | Agent registry, MCP tool, guardrails, human review | One active instance with an open human task |
| **Agent approval tool** (`agent-approval-tool`) | Agent calls `request_human_review` | One active instance with an open human task |
| **Manager approval** (`approval-wait`) | Durable service task waiting for an external worker | One active instance |

## What each one proves

### Sequential work

The simplest graph: start, a Java worker task, a Python worker task, end. It
proves that two different worker runtimes can participate in one instance and
that output mappings flow between tasks.

### Order fulfillment

![Failure queue](../images/console-failures.png)

Validation routes a bad order to a rejection branch, a valid order to payment
and completion, and a declined payment to an operator-visible failure. It shows
an exclusive gateway, a failure record, and the operations log.

### Parallel enrichment

![Parallel enrichment](../images/console-parallel.png)

Two branches run at the same time and join before the final task. The join is
durable: a restart does not lose one branch's completion.

### Inclusive routing

![Inclusive routing](../images/console-inclusive.png)

Every branch whose condition matches runs. The instance continues when the
activated branches complete, not when all possible branches complete.

### Coin flip

A small agent task with a skill. It shows the agent worker loading instructions
from the skills registry and writing a final output.

### MCP agent

The agent is asked to add two numbers. It discovers the `add` tool from the
example MCP server, calls it, and answers with the result. The workflow does not
tell the model the tool name.

### Agent draft review

![Agent registry](../images/console-agents.png)

The workflow references `support-drafter`. At deploy time the engine pins the
agent version, resolves `opencode-chat`, expands `support-triage`, adds the
`example` MCP tool `add`, and records the `prompt-injection` guardrail policy
name. The agent drafts a reply; a human reviews it in the inbox.

![Human task inbox](../images/console-human-tasks.png)

### Agent approval tool

The agent calls `request_human_review` before finalizing. The workflow pauses
without holding a thread. Completing the human task resumes the same agent
conversation with the decision.

### Manager approval

The instance reaches a `manager-approval` service task. No worker consumes that
job type in the demo, so the instance stays active. It demonstrates that a
long-running wait is durable and visible without occupying a worker.

## What to explore in the Console

1. Open **Dashboard** and compare active instances with the open failure.
2. Open **Workflows** and inspect the graph for each scenario.
3. Open **Human Tasks** and inspect the agent draft and approval tool tasks.
4. Open **Failures** and resolve or terminate the declined payment.
5. Open **Agentic → Agents** and compare versions of `support-drafter`.
6. Open **Models** and **LLM Connections** to see how agent infrastructure is
   resolved outside the workflow.
7. Open an instance and follow its variables, elements, jobs, and operations log.
