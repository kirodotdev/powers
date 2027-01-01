---
inclusion: auto
name: streaming
description: "Concurrent streaming for AWS Transform orchestrators and subagents: on by default for scaffolded orchestrators, an SDK-level switch (StreamingConfig, the AG-UI/A2A stream, the subagent relay tools)"
---

# Streaming

AWS Transform agents answer in two ways. In a **buffered** turn the agent runs to completion and the
final answer is persisted and delivered. With **streaming** the agent's turn is emitted live as a
stream of events (reasoning, tool calls, text) while it runs, and several users of the same
orchestrator can have their turns run concurrently.

At the SDK level streaming is off until you pass a `StreamingConfig`; this power scaffolds new
orchestrators with it on and new subagents without it. It stays a switch: you can turn it off for a
simple request/response agent, and then nothing in this file applies.

## When to turn it off

Keep streaming on (the default) when users should see the answer appear as it is produced, or when
one orchestrator serves several users at once. Turn it off only for a simple request/response agent
that wants neither — the buffered path needs none of the concurrency rules below. If you turn it
off, also set `capabilities.streaming: false` on the agent card (see the caveat below); the two must
agree.

## Enabling it

Pass a `StreamingConfig` to `AgentRuntimeServer`. With no `StreamingConfig` the server does not
stream: a `message/stream` request returns JSON-RPC error `-32601` on `/invocations`, the route that
Bedrock AgentCore calls, and HTTP 404 on the REST route `/message/stream`.

```python
from agent_builder_sdk.server.agent_runtime_server import AgentRuntimeServer
from agent_builder_sdk.streaming import StreamingConfig

server = AgentRuntimeServer(
    agent_factory=agent_factory,
    delayed_timeout=3600,
    streaming_config=StreamingConfig(),   # opt in
)
server.start()
```

A scaffolded orchestrator enables streaming in its own entry point (the `StreamingConfig()` above),
so the Dockerfile `ENTRYPOINT` needs no change — do not add a `--concurrent-streaming` flag there.
That flag exists only on the SDK's samples `simple_cli_agent_core.py` and `simple_subagent_cli.py`
(which also take `--emit-reasoning/--no-emit-reasoning` and `--emit-tool-calls/--no-emit-tool-calls`);
it applies only if your `ENTRYPOINT` runs a sample module instead of your own entry point.

**The agent card flag must match the server.** AWS Transform decides whether to stream to an agent
from its registered agent card's `capabilities.streaming`. Set it `true` only when the server
actually runs the streaming path (a `StreamingConfig` is passed, as above). The two must agree:

- card `true` + server has `StreamingConfig` → streaming works (the orchestrator scaffold).
- card `false` (or absent) + no `StreamingConfig` → buffered (the subagent scaffold).
- card `true` but server has **no** `StreamingConfig` → the platform streams to an agent that
  answers `message/stream` with error `-32601`, so the turn fails. Do not ship this combination.
- card `false` but server has `StreamingConfig` → the platform never streams; users only get
  buffered answers even though the server could stream.

See `agent-registration.md` for where this flag lives in the card.

## How it works

Strands runs one invocation at a time per `Agent`, so with streaming on the server keeps a pool with
one agent per source (a user, or another agent that streams to yours). Agents are built on first use
and evicted after an idle TTL.

- Each pooled agent builds its **own** model client from your factory. The MCP client, the
  conversation repository, and the memory manager are **shared**, so a user's buffered and streamed
  turns see the same history.
- A synchronous factory is run on a worker thread, one build at a time, so building a new user's
  agent does not stall live streams.

## Requirements for your factory

The factory of an orchestrator must take `**kwargs` and forward `conversation_repository` and
`memory_manager`, so the pooled agents share one history and memory store. Use the factory in
`orchestrator-patterns.md`, Step 4. The server checks only that a synchronous factory takes
`**kwargs`; it cannot tell whether you forward the two values.

## Concurrency contract (important)

With streaming on, several users' turns run concurrently on one event loop. Tools and hooks MUST NOT
keep per-request state in module-level or class-level mutable globals — that state would leak between
users. Use a `contextvars.ContextVar`, or the per-request `ToolContext` / `invocation_state`,
instead.

## Subagents

A subagent can stream too, but only an async subagent is `StreamingCapable`: extend
`AsyncBaseSubagent`, or call `create_default_async_subagent` with
`model="us.anthropic.claude-sonnet-4-5-20250929-v1:0"` (it ignores `model_id`). The subagent's own
server must also be given a `StreamingConfig` and a factory that takes `**kwargs`. Its agent card
must set `capabilities.streaming: true`; otherwise the agentic API's ConverseStream rejects the relay
with `ValidationException: Streaming is not supported for the requested agent`.

A streamed turn does not call `process_message_async`, so the override in `subagent-patterns.md` does
not run and nothing sets COMPLETED or FAILED. Take the answer from the tools below. If anything polls
`get_agent_instance`, set the final status elsewhere, for example in a tool of the subagent.

An orchestrator reaches a streaming subagent through one of two opt-in tools, added via
`custom_tools`:

- `send_message_to_subagent_and_relay` — streams the subagent's answer to the user **as the
  orchestrator's own final answer**, and ends the orchestrator's turn. Use it when the subagent's
  answer is exactly what the user should get and the orchestrator has nothing to add.
- `stream_message_to_subagent` — returns the subagent's answer (its last model cycle) to the
  orchestrator without streaming it to the user, so the orchestrator can reason over it and keep
  working. Like `send_message_to_subagent`, but streamed under the hood.

## Interrupted turns

A streamed turn that is cut short (client disconnect, the turn's time budget, a crash) is closed out
when the conversation is next loaded: the unanswered user message gets a placeholder reply so the
next turn answers its own prompt, and a turn ended by a terminating tool keeps that tool's response
as the reply. You do not need to handle this yourself; it keeps the stored history valid for the
next turn.
