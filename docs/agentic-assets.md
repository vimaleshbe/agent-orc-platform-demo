<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Agentic assets

AgentOrch treats the parts of an agent as registry assets rather than fields
copied into every workflow. This keeps agent versions stable, makes reuse
explicit, and keeps provider infrastructure out of graph JSON.

```text
workflow node → agent → model → connection
                    ├── skills
                    └── MCP tools
```

## Agents

An agent definition contains:

| Field | Meaning |
| --- | --- |
| `agentId` | Stable identifier, for example `billing-analyst` |
| `version` | Immutable integer assigned by the server |
| `name`, `description` | Display metadata |
| `model` | Alias selected from the model registry |
| `systemPrompt` | Instructions for the model |
| `reasoningEffort` | `none`, `minimal`, `low`, `medium`, `high`, `xhigh` |
| `skills` | Skill names from the skills registry |
| `mcp` | Individual MCP tools grouped by server |
| `guardrails` | Policy names enforced by the model gateway |
| `status`, `createdAt`, `createdBy` | Lifecycle metadata |

Definitions are immutable. Creating with an existing `agentId` adds the next
version. A workflow can reference an agent by ID or pin a version explicitly.

## Deployment pinning

A workflow node can stay small:

```json
{
  "type": "agentTask",
  "jobType": "agent-task",
  "agent": "billing-analyst",
  "input": {
    "user_prompt": "=vars.request"
  }
}
```

At deploy time the engine:

1. resolves the agent reference (latest or explicit version);
2. writes `agentVersion` onto the node;
3. fills missing input from the definition: prompt, model, reasoning, skills,
   MCP selections, guardrails, agent ID, and version;
4. resolves the model and its connection;
5. stores the pinned graph and checksum.

Node input wins, so a workflow can override a single field without forking the
agent. Running instances stay on the definition they were deployed with.

## Skills

Skills are reusable instruction blocks with a name, description, and
instructions. Agents select them by name; the engine expands the names into full
skill objects before the job is created.

![Skills registry](../images/console-skills.png)

## MCP tools

MCP servers are HTTP-streamable tool servers. Each server can expose an
allowlist of tool names. Agent definitions select individual tools from that
list, not the server as a whole.

![MCP server registry](../images/console-mcp-servers.png)

The worker connects one MCP client per selected server and restricts it to the
selected tools. A retry replays completed tool calls from checkpoints instead of
repeating them.

## Models

A model is the alias an agent selects. It records:

- the alias sent to the model endpoint;
- the connection that serves it;
- the provider-side model ID;
- an optional context window;
- whether it supports tools and reasoning.

![Model registry](../images/console-models.png)

## Connections

A connection is where models are served:

- provider name;
- base URL;
- API key;
- enabled flag;
- description.

![LLM connection](../images/console-llm-connections.png)

The connection is deliberately provider-neutral. LiteLLM can act as the
multi-provider gateway, or an OpenAI-compatible endpoint can be used directly.
Direct provider-specific SDK adapters would be a worker-side addition.

## How the key reaches the worker

The key is stored with the connection, not in the workflow definition.

At deploy time the engine writes the `llm_connection` name into the pinned node.
At job creation it loads the current key and adds `llm_api_key` to the job
payload. The worker receives:

```text
llm_api      = connection base URL
llm_api_key  = current connection key
model_name   = model alias
```

The worker has no provider-specific environment configuration. Rotating a key
applies to new jobs without redeploying the workflow.

## Direct agent tasks

A node without an `agent` reference still supplies its own model and endpoint.
The registry-backed form is recommended for new workflows because it keeps
infrastructure out of the graph and gives every change a version.

## Run variables

Each agent task writes three groups, prefixed by its element ID:

| Variable | Contents |
| --- | --- |
| `<agent>_agent_details` | Resolved model, prompt, skills, MCP selection, guardrails, connection, agent ID/version |
| `<agent>_agent_session` | Session, conversation, tool calls, usage, result, model, finish reason |
| `<agent>_output` | Final assistant text |

Engine routing fields stay inside the element scope. They do not leak into the
top-level instance variables, so a multi-agent run stays readable.

The Console truncates long values in the variable tables. Click the eye icon to
open the full value; JSON is pretty-printed.

## Console

All five asset types live under one **Agentic** top-level destination, so the
relationships are visible in one place:

- which skills an agent uses;
- which MCP tools an agent can call;
- which model an agent selects;
- which connection serves that model.
