---
inclusion: auto
name: troubleshooting
description: "Field-tested troubleshooting guide for common AWS Transform agent issues"
---

# AWS Transform Agent Troubleshooting Guide

## Quick Reference

| # | Issue | Symptom | Fix |
|---|-------|---------|-----|
| 1 | Wrong agent type registered | Orchestrator shows as SUB_AGENT | Set `type: ORCHESTRATOR_AGENT` in the `register_agent` metadata |
| 2 | MCP credentials not inherited | Auth errors in MCP tools | Add creds to `~/.kiro/settings/mcp.json` env block |
| 3 | MCP server slow startup | `MCP error -32001: Request timed out` | Retry 2-3 times after config changes |
| 4 | Relative agent_path | `FileNotFoundError` in `build_agent_image` | Use absolute path |
| 5 | Workspace MCP overrides power | Power servers disabled | Only use `~/.kiro/settings/mcp.json` for power servers |
| 6 | Python version mismatch | SDK install fails | Create the venv with Python 3.11, 3.12 or 3.13 |
| 7 | Publish config gaps | Agent missing resiliency/schemas | Include all required fields (see agent-registration.md) |
| 8 | agentCard field | The registry refuses the version | Include all required fields and seven capability flags — see Minimal agentCard Example in agent-registration.md |
| 9 | Large publish payload | "tool does not exist" error | Publish minimal config first, add fields in later versions |
| 10 | Orchestrator not in webapp | Agent registered but not visible | Set `jobOrchestrator: true` + `jobOrchestratorMetadata` at registration |
| 11 | customerConfigurationRequired trade-off | Can't have compute config + dependencies | Choose based on priority (see details) |
| 12 | Bare model ID fails | `ValidationException: Invocation of model ID...` | Use `us.` prefix (cross-region inference profile) |
| 13 | agent_factory signature | `takes 1 positional argument but 2 were given` | Add the `storage_dir=None` and `**kwargs` params |
| 14 | Published configuration includes compute | Rejected for `customerConfigurationRequired: true` | Omit `computeConfiguration` from the `configuration` you pass to `publish_agent_version` |
| 15 | Stale registration after redeploy | New runtime gets zero invocations | Publish new version or re-register with `customerConfigurationRequired: false` |
| 16 | computeConfiguration schema change | Flat `agentRuntimeArn` rejected | Use nested `provisionedComputeConfiguration.agentCoreConfiguration.runtimeArn` |
| 17 | Expired STS tokens | `get_caller_identity()` fails | Use `TARGET_ACCOUNT_ID` from `.env` |
| 18 | Symlinked SDK dir | Build fails or SDK missing | `cp -r` not `ln -s` |
| 19 | Wrong role in agent registration | Chat never enables, zero invocations | Use `AWSTransformAgentInvokeRole` not `AgentCoreExecutionRole` |
| 20 | StatelessAgentRuntimeServer timeout | HITL polling killed after 28s | Use `AgentRuntimeServer` with `delayed_timeout=3600` |
| 21 | Container reuse stale instance | Subagent COMPLETED without doing work | Re-run job (AWS Transform bug) |
| 22 | HITL description too long | display_report fails | Truncate to < 1024 chars |
| 23 | Post-COMPLETED operations fail | `TerminalResourceException` after second message | Design one message per subagent instance |
| 24 | SendMessage -32603 timeout | Orchestrator thinks subagent failed | Poll `get_agent_instance` until COMPLETED, FAILED or STOPPED |
| 25 | PutJobPlan stepId mismatch | 404 on UpdateJobPlanStep | Use the stepIds in `mappings` of the `put_job_plan` response |
| 26 | JobManager auto-transitions status | Job goes EXECUTING→PLANNING→PLANNED→EXECUTING | Harmless; SDK auto-transitions during init |
| 27 | ATX_CHAT message format | Chat messages don't appear | Use `send_message` of the SDK with `target_agent_instance_id="ATX_CHAT"` (see orchestrator-patterns.md) |
| 28 | Background execution undocumented | Orchestrator exceeds delayed_timeout | Spawn daemon thread from LLM tool |
| 29 | S3 connector auth denied | `Partner not authorized to access this type of connector` | Ask for the platform connector with `create_platform_connector_hitl_task` (see connectors.md) |
| 30 | Stale SDK install or `uvx` cache | `Models OK` check raises `UnknownServiceError`, MCP server reports placeholder v0.0.1, or boto3 rejects a field that the installed SDK has | Re-run upgrade install + `aws configure add-model`; for the MCP server, bust the `uvx` cache once |

## Detailed Issues

### 1. Agent Registered as Wrong Type

**Symptom:** An orchestrator is registered as SUB_AGENT.
**Cause:** `deploy_agent_full_pipeline` registers SUB_AGENT unless you pass `job_orchestrator=True`.
**Fix:** Deploy with `skip_registry=True`, then call `register_agent` with `type: ORCHESTRATOR_AGENT` and the fields of issue 10. See `deploy-agent-workflow.md`. `update_agent` cannot change the type of a registered agent: use a new name and deregister the old agent.

### 2. MCP Server Credentials Not Inherited

**Symptom:** Auth errors from `agent-builder-mcp-aws-transform` MCP server.
**Fix:** Add `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` to the `env` block in `~/.kiro/settings/mcp.json`. Tokens expire — update when credentials refresh.

### 3. MCP Server Slow Startup

**Symptom:** `MCP error -32001: Request timed out` on connect.
**Fix:** Retry 2-3 times. The MCP server may be slower on first connect.

### 4. Relative Path in deploy_agent_full_pipeline

**Symptom:** `FileNotFoundError` when using relative `agent_path`.
**Fix:** Use absolute path: `/Users/username/projects/my-agent/`.

### 5. Workspace MCP Overrides Power Config

**Symptom:** Power servers disabled after creating `.kiro/settings/mcp.json` in workspace.
**Fix:** Don't duplicate power server entries in workspace-level MCP config. Use only `~/.kiro/settings/mcp.json`.

### 6. SDK Requires Python 3.11, 3.12 or 3.13

**Symptom:** `agent-builder-sdk-aws-transform` fails to install.
**Fix:** Create venv with correct Python, for example `/opt/homebrew/bin/python3.11 -m venv .venv`.

### 7. Publish Configuration Gaps

**Symptom:** Agent missing `objectiveNegotiationPrompt`, `agentResiliencyConfiguration`, proper schemas.
**Fix:** Include all required publish configuration fields. Add `partnerControllerRetryWindowMinutes: 6`, `recoveryWaitTimeSeconds: 60`. See `agent-registration.md` for the complete configuration structure.

### 8. agentCard Field

Forward-looking field for A2A agent discovery. Required by `PublishAgentVersion`. boto3 does not check its content: an incomplete card fails with an error from the service. Must contain at least the required fields (id, name, description, version, capabilities with seven flags and the extensions). See the Minimal agentCard Example in `agent-registration.md`.

In `agent-builder-mcp-aws-transform` 1.1.4 and older, `deploy_agent_full_pipeline` leaves out the flag `allowChatWhenJobTerminated`, so the registry refuses its version. On every version, the tool returns `success: true` even when the registration fails (the error is in `phases.register`). Publish with `publish_agent_version` instead: see `deploy-agent-workflow.md`.

### 9. Large Publish Payload Fails

**Symptom:** `publish_agent_version` via MCP returns "tool does not exist".
**Fix:** Publish v1.0.0 with minimal config, add fields in v1.0.1, v1.0.2, etc.

### 10. Orchestrator Not Visible in Webapp

**Symptom:** Registered orchestrator doesn't appear in workspace agent list.
**Fix:** Must set `jobOrchestrator: true` AND `jobOrchestratorMetadata` (chatUILabel, chatAgentIdentifier, a2aSupported) at registration time. These fields cannot be updated after registration.

### 11. customerConfigurationRequired Trade-Off

`true` blocks `computeConfiguration` in publish but allows `customerConfiguredAgentDependencies`. `false` allows compute config but blocks dependencies. See `agent-registration.md` for the full trade-off matrix.

### 12. Cross-Region Inference Profile Required

**Symptom:** `ValidationException: Invocation of model ID ... with on-demand throughput isn't supported`.
**Fix:** Use `us.anthropic.claude-sonnet-4-5-20250929-v1:0` (cross-region inference profile).

### 13. agent_factory Signature Mismatch

**Symptom:** `agent_factory() takes 1 positional argument but 2 were given`, or `streaming requires an agent_factory that accepts **kwargs`.
**Fix:** `def agent_factory(mcp_client, storage_dir=None, **kwargs):` — for an orchestrator with a `StreamingConfig`, also forward `conversation_repository` and `memory_manager` from `kwargs` to `create_default_async_orchestrator`. See Step 4 in `orchestrator-patterns.md`. Do not forward them to the constructor of a subagent class: it raises `TypeError`.

### 14. Compute Configuration Rejected for customerConfigurationRequired

**Symptom:** `Agent marked as customer configurable, compute configuration cannot be provided`.
**Fix:** Call the `publish_agent_version` MCP tool with a `configuration` that has no `computeConfiguration` key. The tool sends the configuration unchanged.

### 15. Stale Registration After Redeploy

**Symptom:** New runtime is READY but gets zero invocations; old runtime still receives traffic.
**Fix:** Publish a new agent version pointing to the new runtime ARN, or re-register under a new name with `customerConfigurationRequired: false` to embed runtime ARN directly.

### 16. computeConfiguration Schema Change

**Symptom:** Flat `agentRuntimeArn` rejected.
**Fix:** Use nested structure: `computeConfiguration.provisionedComputeConfiguration.agentCoreConfiguration.runtimeArn`.

### 17. Expired STS Tokens in Scripts

**Symptom:** `boto3.client("sts").get_caller_identity()` fails.
**Fix:** Read account ID from environment: `os.environ.get("TARGET_ACCOUNT_ID")`. Set in `.env` file.

### 18. Symlinked SDK Directory

**Symptom:** Docker/finch build fails — build context doesn't follow symlinks.
**Fix:** Copy the SDK into the project directory (don't symlink): `pip install agent-builder-sdk-aws-transform --target <your-project>/sdk/`.

### 19. Wrong Role in Agent Registration

**Symptom:** Chat input never enables, zero invocations, no error.
**Cause:** Used `AgentCoreExecutionRole` instead of `AWSTransformAgentInvokeRole` in the `atxAccessRoleArn` field during registration.
**Fix:** Use `AWSTransformAgentInvokeRole` (it trusts `prod.us-east-1.compute.elastic-gumby.aws.internal`).

### 20. StatelessAgentRuntimeServer 28s Timeout

**Symptom:** Subagent processing killed after 28 seconds; HITL polling never completes.
**Cause:** `StatelessAgentRuntimeServer` uses `asyncio.timeout(28)` on entire `process_message`.
**Fix:** Use `AgentRuntimeServer` with `delayed_timeout=3600`. Must also override `process_message_async` to set COMPLETED/FAILED. See `subagent-patterns.md` for the override pattern.

### 21. Container Reuse Stale Instance (AWS Transform Bug)

**Symptom:** `TerminalResourceException: Agent instance status is not valid: COMPLETED` on first invocation.
**Cause:** AWS Transform reuses container from previous job without resetting instance state.
**Fix:** Re-run the job. Service-level issue — no code workaround.

### 22. HITL Description Exceeds 1024 Characters

**Symptom:** `display_report` HITL task creation fails.
**Fix:** Truncate: `description = description[:1000] + "\n\n[Truncated]"` before passing.

### 23. Post-COMPLETED Operations Fail

**Symptom:** After COMPLETED, all API calls on that instance return `TerminalResourceException`.
**Fix:** Subagents are single-use. Design orchestrators to send all work in a single message per invocation.

### 24. SendMessage -32603 Internal Timeout

**Symptom:** SendMessage returns `error.code: "-32603"` with HTTP 200.
**Cause:** No reply arrived within 29 s, the limit of each attempt. The subagent can still be processing. `AgentRuntimeServer` acknowledges at 28 s: do not set its `timeout` higher. A failed turn returns the same code.
**Fix:** Fire-and-forget pattern — send message, immediately poll `get_agent_instance` until COMPLETED, FAILED or STOPPED, with a time limit. See `orchestrator-patterns.md` for the polling pattern.

### 25. PutJobPlan Assigns Its Own Step IDs

**Symptom:** `ResourceNotFoundException` when calling `UpdateJobPlanStep` with `stepLabel`.
**Fix:** Build a `stepLabel → stepId` mapping from `mappings` in the `put_job_plan` response, or call `list_job_plan_steps()`.

### 26. JobManager Auto-Transitions Status

**Symptom:** Job status goes EXECUTING→PLANNING→PLANNED→EXECUTING during startup.
**Cause:** SDK's `JobManager` auto-transitions to EXECUTING during init. Your tool then sets PLANNING.
**Impact:** Harmless. Status settles to correct value.

### 27. ATX_CHAT Messages Do Not Appear

**Symptom:** Chat messages don't appear in webapp.
**Fix:** Send them with `send_message` from `agent_builder_sdk.messages.a2a_message_helper`, with a new UUID as `context_id` and `target_agent_instance_id="ATX_CHAT"`. See "ATX_CHAT Messaging" in `orchestrator-patterns.md` for the code.

### 28. Background Thread Execution Pattern

**Symptom:** Orchestrator exceeds `delayed_timeout` during multi-step execution.
**Fix:** Spawn a `threading.Thread(daemon=True)` from the LLM tool, return immediately. The thread handles step execution, polling, status updates, and ATX_CHAT progress. See `orchestrator-patterns.md` for the background execution architecture.

### 29. S3 Connector Authorization Denied

**Symptom:** `ValidationException: Partner 'X' is not authorized to access this type of connector`.
**Cause:** The connector has a workload-owned type (`mainframe_modernization|s3|1` or `dotnet_modernization|s3|1`). These types are allowlisted per agent publisher, and this agent is not on the list. The connector can still be created and become ACTIVE; only the credential call (`GetTemporaryCredentialsForConnector`) fails.
**Fix:** Ask the user for the platform connector (type `platform|s3|1`, works for every agent, no allowlisting) with the MCP tool `create_platform_connector_hitl_task`, then use the new connector id. See `connectors.md`.

### 30. Stale SDK Install or `uvx` Cache

**Symptom:** Any of the following:
- The `Models OK` verification command in onboarding raises `botocore.exceptions.UnknownServiceError: Unknown service: 'transformagenticservice'` (or `'atxagentregistryexternal'`).
- `python3 -c "from importlib.metadata import version; print(version('agent-builder-sdk-aws-transform'))"` prints `0.0.1`.
- The MCP server reports the placeholder version.
- boto3 rejects or drops a field that the service model in the installed SDK has.

**Cause:** `pip` or `uvx` kept an old version (`0.0.1` is a placeholder without the service models), or `~/.aws/models` holds old copies of the service models. Those copies win over the models in the SDK package.

**Fix:**

1. Re-run the upgrade install from `POWER.md` Step 2, with `'agent-builder-sdk-aws-transform>=1.2.0'` and `'agent-builder-agentic-mcp-aws-transform>=1.1.0'`.
2. Re-run `aws configure add-model` for both services. Do this after every SDK upgrade.
3. Re-run the `Models OK` boto3 sanity check.
4. For the MCP server, evict the cached resolution and restart Kiro:
   ```bash
   uv cache clean --force agent-builder-mcp-aws-transform
   ```
   Then quit and relaunch Kiro — `uvx` resolves the package again on startup. To run it without `--force`, quit Kiro first.
5. In an agent image, change the `pip install` line of the Dockerfile and rebuild. An unchanged line can keep the old versions. See Minimum versions in `connectors.md`.

**Note:** `uvx` runs the MCP server in its own environment, so `pip show agent-builder-mcp-aws-transform` finds nothing in your venv: that is normal. boto3 in that environment still reads service models from `~/.aws/models/`. Host-level `aws configure add-model` is sufficient — there is no need to register models inside the `uvx` environment.

## Debugging Techniques

### CloudWatch Logs

```bash
# Tail logs in real-time (the runtime id is the last part of the runtime ARN: <name>-<10 characters>)
aws logs tail /aws/bedrock-agentcore/runtimes/<runtime-id>-DEFAULT --follow --region us-east-1

# Filter for errors
aws logs tail /aws/bedrock-agentcore/runtimes/<runtime-id>-DEFAULT --filter-pattern "ERROR" --region us-east-1
```

Also use `fetch_logs` and `list_log_streams` MCP tools from `agent-builder-mcp-aws-transform`.

### Local Docker Testing

```bash
docker build -t my-agent .
docker rm -f my-agent 2>/dev/null  # the container of the last run
docker run -d --name my-agent -p 8080:8080 \
  -e WORKSPACE_ID=test -e JOB_ID=test -e AGENT_INSTANCE_ID=test my-agent
sleep 5; curl http://localhost:8080/ping
docker logs my-agent
```

For debug logs, set `level=logging.DEBUG` in the `logging.basicConfig` call of the entry point. Do this only locally: debug lines can hold prompts and credentials.
