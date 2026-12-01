<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Roadmap

These are planned directions, not current capabilities and not delivery dates.
The public demo runs on the single-engine, registry-based implementation
described in the rest of these docs.

## 1. Engine scaling with a replicated Raft log

Today the engine is the single stateful application tier. PostgreSQL is the
source of truth and Redis carries wake-up hints.

The planned scaling path is a replicated command log:

- engine nodes replicate workflow commands, job state transitions, and human
  task changes through a Raft-backed log;
- a leader applies commands deterministically and followers stay warm for
  failover;
- job activation and completion remain idempotent, with the log providing
  ordering and replay;
- new engine nodes can join without splitting workflow ownership;
- operators get leader election, failover, and log compaction as first-class
  concerns instead of ad-hoc database coordination.

The goal is horizontal engine availability without weakening the durability or
audit guarantees the workflow model already provides. This is not implemented in
the current demo.

## 2. RAG implementation

Agents currently use prompts, skills, and MCP tools. The next step is native
retrieval:

- knowledge sources with ingestion, chunking, and embedding;
- per-agent retrieval scopes and permissions;
- retrieval as a first-class tool with citations and source metadata;
- freshness and re-indexing;
- evaluation of retrieval quality and answer grounding;
- clear separation between retrieved context and instructions, so untrusted
  documents cannot override agent policy.

The loan demo is a natural fit: policy documents, product terms, and credit
guidelines can become cited retrieval sources instead of static MCP responses.

This is not implemented in the current demo.

## 3. Telemetry

The Console and PostgreSQL already provide run-level audit. The planned
telemetry layer adds operational visibility:

- OpenTelemetry traces that follow an instance through gateways, jobs, agent
  turns, model calls, and MCP tool calls;
- metrics for queue depth, activation latency, run duration, retries, failures,
  token usage, and model cost;
- correlated logs with instance, job, agent, and tool identifiers;
- OTLP export to an existing observability stack;
- dashboards and alerts for stuck jobs, failure spikes, and model latency;
- redaction rules for prompts, customer data, and provider keys.

This is not implemented in the current demo.

## How to follow

For a walkthrough, access, or commercial licensing:

**Vimalesh Jeyavelmani** — [vimaleshbe@gmail.com](mailto:vimaleshbe@gmail.com)
