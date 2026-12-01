<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Example assets

These files are registrations, not platform source. They show the exact JSON
behind the public screenshots.

| File | Purpose |
| --- | --- |
| `workflows/unsecured-loan.json` | 26-node loan workflow with coordinates and edge waypoints |
| `agents/*.json` | Six versioned agents |
| `skills/*.json` | Six reusable skills |
| `registry/unsecured-loan-mcp.json` | MCP server registration; tools are discovered from the server |
| `registry/litellm-local.json` | Example LLM connection |
| `registry/opencode-chat.json` | Example model on that connection |

## Register them

1. Add the LLM connection and model in **Agentic -> LLM Connections** and
   **Agentic -> Models**.
2. Add the MCP server with **Agentic -> MCP Servers**. The engine discovers its
   nine tools.
3. Create the skills and agents from the JSON files, or use the seed script in
   the platform repository.
4. Deploy `workflows/unsecured-loan.json` from the Designer or the API.

The workflow references the agents and MCP server by name. If you rename a
registry entry, update the workflow and agent JSON to match.

## What is intentionally missing

- No provider keys. Keys live on the LLM connection and are configured at
  runtime.
- No platform source code.
- No benchmark data or performance claims.
