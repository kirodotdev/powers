---
inclusion: auto
name: subagent-patterns
description: "Guidance for building or updating subagents"
---

# Building Subagents

## What is a Subagent?

A subagent performs specialized, focused tasks within an orchestrator's workflow. It responds to A2A messages from orchestrators, collects user input via HITL AutoForms, processes data with domain-specific tools, and reports results back. Each subagent instance processes exactly one message.

## How to Build a Subagent

### Step 1: Understand the Subagent Base Class

Your subagent will extend `AsyncBaseSubagent`. Key points:
- Use `AsyncBaseSubagent` (not the synchronous version)
- Provide a focused `system_prompt` for the specific task
- Keep implementation simple and stateless
- **CRITICAL**: The subagent class MUST be defined inside `agent_factory()` — module-level subclasses hang in production containers. See Step 4 for the full pattern.

### Step 2: Configure System Prompt

The system prompt defines your subagent's specific task:

```python
system_prompt = """You are a specialized subagent for analyzing AWS infrastructure configurations.

Your specific task:
- Parse infrastructure configuration files (JSON, YAML, Terraform)
- Identify security vulnerabilities and misconfigurations
- Return structured analysis results

Constraints:
- Process one configuration at a time
- Return results in JSON format
- Do not maintain conversation history
"""
```

**Best Practices**:
- Be very specific about the single task
- Define input/output formats clearly
- Emphasize stateless operation
- Keep scope narrow and focused

### Step 3: Create Custom Tools (Optional)

Define specialized tools for your subagent's task:

```python
# custom_subagent_tools.py
from strands.tools import tool


@tool
def parse_terraform_config(config: str) -> dict:
    """Parse Terraform configuration and extract resource definitions.
    
    Args:
        config: Terraform configuration as string
        
    Returns:
        Dictionary with parsed resources and their properties
    """
    # Your parsing logic here
    return {
        "resources": ["aws_instance", "aws_s3_bucket"],
        "count": 2
    }


@tool
def validate_security_rules(rules: list) -> dict:
    """Validate security group rules against best practices.
    
    Args:
        rules: List of security group rules
        
    Returns:
        Validation results with issues found
    """
    return {
        "valid": True,
        "issues": [],
        "recommendations": ["Restrict SSH to specific IPs"]
    }
```

**Tool Guidelines**:
- Keep tools focused on the subagent's specific domain
- Ensure tools are stateless (no side effects)
- Return structured data for easy processing
- Include comprehensive docstrings

### Step 4: Create Your Entry Point

Use `AgentRuntimeServer` with `delayed_timeout=3600` (NOT `StatelessAgentRuntimeServer` — it has a hard 28s timeout that kills HITL polling and long-running tools):

```python
# my_subagent_cli.py
import argparse
import logging
from agent_builder_sdk.server.agent_runtime_server import AgentRuntimeServer

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s",
)
logger = logging.getLogger(__name__)


def create_parser() -> argparse.ArgumentParser:
    """Create command line argument parser."""
    parser = argparse.ArgumentParser(description="Run Agent Runtime Server")
    parser.add_argument("--host", default="0.0.0.0", help="Host to bind server to")
    parser.add_argument("--port", type=int, default=8080, help="Port to bind server to")
    parser.add_argument(
        "--binary-location",
        default="/home/amazon/AgentBuilderAgenticMCP/bin/agent-builder-agentic-mcp",
        help="Path to the agentic MCP server binary",
    )
    return parser


def main():
    """Main entry point."""
    parser = create_parser()
    args = parser.parse_args()

    # Create agent factory with default configuration
    def agent_factory(mcp_client, storage_dir=None):
        from agent_builder_sdk.base_subagent.base_subagent import AsyncBaseSubagent

        # Define subagent class INSIDE agent_factory (module-level hangs in containers)
        class MySubagent(AsyncBaseSubagent):
            pass  # REQUIRED: the method from "process_message_async Override" (below)

        return MySubagent(
            system_prompt="You are a specialized subagent for infrastructure analysis...",
            mcp_clients=[mcp_client] if mcp_client is not None else None,
            region_name="us-east-1",
            model_id="us.anthropic.claude-sonnet-4-5-20250929-v1:0",
        )

    logger.info("Starting Agent Runtime Server...")
    # This server is buffered: set capabilities.streaming: false on the agent card. To stream
    # instead, see "Subagents" in streaming.md.
    server = AgentRuntimeServer(
        agent_factory=agent_factory,
        host=args.host,
        port=args.port,
        binary_location=args.binary_location,
        delayed_timeout=3600,
    )
    
    # This will set up everything and run the server
    server.start()


if __name__ == "__main__":
    main()
```

**Key Features**:
- **Queue-based server**: Acks after 28s, continues processing in background for up to `delayed_timeout`
- **Class inside factory**: Avoids module-level subclass hang in production containers
- **Agent factory pattern**: Pluggable agent creation
- **Compatible protocols**: Supports both Bedrock AgentCore and AWS Transform compute service endpoints

#### Custom Agent Factory

For more control, create a custom agent factory with custom tools:

```python
from custom_subagent_tools import parse_terraform_config, validate_security_rules  # Step 3


def agent_factory(mcp_client, storage_dir=None):
    """Create custom subagent with specific tools and configuration."""
    from agent_builder_sdk.base_subagent.base_subagent import AsyncBaseSubagent
    
    class MySubagent(AsyncBaseSubagent):
        pass  # the same override as in Step 4

    return MySubagent(
        system_prompt="You are a specialized infrastructure analysis subagent...",
        mcp_clients=[mcp_client] if mcp_client is not None else None,
        region_name="us-east-1",
        custom_tools=[parse_terraform_config, validate_security_rules],
        model_id="us.anthropic.claude-sonnet-4-5-20250929-v1:0",
    )
```

### Step 5: Local Testing

Set up environment variables and test your subagent, with the ids and the token of a real job:

```bash
# Required environment variables (plus AWS credentials that allow Bedrock calls and transform-agents:*)
export WORKSPACE_ID=your-workspace-id
export JOB_ID=your-job-id
export AGENT_INSTANCE_ID=your-agent-instance-id
export AUTHORIZATION_TOKEN=your-token
export STAGE=prod
export AWS_REGION=us-east-1

# Start local server for API testing. Send the same curl requests as in orchestrator-patterns.md, Step 5
python src/my_custom_subagent/my_subagent_cli.py \
  --binary-location agent-builder-agentic-mcp
```

## Orchestrator vs Subagent Decision Guide

| Feature | Orchestrator | Subagent |
|---------|-------------|----------|
| **Base Class** | `AsyncBaseOrchestrator` | `AsyncBaseSubagent` |
| **Server** | AgentRuntimeServer + delayed_timeout | AgentRuntimeServer + delayed_timeout |
| **Visibility** | RESTRICTED: grant accounts access. `jobOrchestrator: true` offers it in the webapp chat | RESTRICTED: grant accounts access. Orchestrator-invoked |
| **Status Management** | Automatic (the server sets RUNNING and STOPPED) | Manual (must set COMPLETED/FAILED) |
| **State** | Stateful (episodic memory) | Stateless (no memory between requests) |
| **MCP Client** | Optional (disable if A2A-only) | Optional (disable if using @tool functions) |

**Use Orchestrator when:** coordinating multiple agents, maintaining conversation context, building user-facing agents.
**Use Subagent when:** performing focused tasks, responding only to orchestrator requests, no conversation history needed.

## Project Structure

```
my-subagent/
├── __init__.py
├── subagent_cli.py          # Entry point + subagent class (INSIDE agent_factory)
├── agent_client.py          # HITL + artifact client (AgenticApiHelper subclass)
├── tools/
│   ├── __init__.py
│   ├── custom_tools.py      # CUSTOMIZE: domain-specific tools
│   ├── hitl_tools.py        # HITL AutoForm tools
│   └── s3_tools.py          # Direct S3 upload/download: the agent's own buckets, never the customer's
├── prompts/
│   └── subagent_prompt.md   # CUSTOMIZE: domain-specific system prompt
├── requirements.txt         # Your own packages; the Dockerfile installs the SDK
└── Dockerfile
```

## Dockerfile (REQUIRED — do NOT scaffold from scratch)

**You MUST use the canonical Dockerfile template from [dockerfile-subagent.md](./dockerfile-subagent.md).** Copy its contents verbatim as your `Dockerfile`. Adapt the `COPY` source lines and `ENTRYPOINT` to match your source layout.

A minimal Dockerfile will fail on first invocation — see [orchestrator-patterns.md](./orchestrator-patterns.md#dockerfile-required--do-not-scaffold-from-scratch) for the full explanation of the two bugs this prevents.

## Architecture Decisions (must-know)

### CRITICAL: AgentRuntimeServer, NOT StatelessAgentRuntimeServer

`StatelessAgentRuntimeServer` has a hard 28s `asyncio.timeout` around the entire `process_message` call. A turn that takes longer (like `poll_hitl_response` waiting for user input) is cancelled, and the caller gets an error reply. Use `AgentRuntimeServer` with `delayed_timeout=3600` — it acks after 28s and continues processing in the background.

### Subagent Class Defined INSIDE agent_factory

Module-level subclasses of `AsyncBaseSubagent` hang in production containers. Always define the subagent class inside the `agent_factory()` function, as in Step 4.

### process_message_async Override

The base class answers the message but does not set COMPLETED or FAILED, so an orchestrator that polls the subagent waits forever. The override must:
1. Extract the text: `request.message` is a string, the JSON text of the A2A parts list. A HITL notification is plain text: leave it to the base class
2. Call `self._process_message(text)`
3. Set COMPLETED with `agent_output`, or FAILED with a reason
4. Return the result: the server reads the reply text from it

```python
# At the top of the file (not in the class body)
import json
from agent_builder_sdk.agentic_framework.agent_lifecycle import get_agent_instance_manager


# In the class, inside agent_factory()
async def process_message_async(self, request):
    if not request.message.startswith("["):  # "HITL Task <id> is submitted"
        return await super().process_message_async(request)
    manager = get_agent_instance_manager()
    try:
        text = "\n".join(p["text"] for p in json.loads(request.message) if "text" in p)
        result = await self._process_message(text)
        manager.update_status(
            manager.agent_instance_id,
            "COMPLETED",
            agent_output={"serializedPayload": json.dumps({"response": str(result)})},
        )
        return result
    except Exception as e:
        manager.set_failed(manager.agent_instance_id, reason=str(e))
        raise
```

### HITL AutoForm Pattern

The orchestrator passes `step_id` in the A2A message. The subagent:
1. Extracts `step_id` from the message text
2. Calls `create_hitl_autoform(step_id, title, description, fields)` — uploads form schema, creates task, starts it, sets step to `PENDING_HUMAN_INPUT`
3. Calls `poll_hitl_response(hitl_task_id)` — polls until SUBMITTED or CLOSED, downloads response artifact, closes task if it is still open
4. Processes the user's input with domain-specific tools

The `description` field in HITL tasks has a max length of 1024 characters — truncate before passing.

### S3 Access: Platform Connector

To read or write files in a customer's S3 bucket, ask the user for the platform S3 connector with the MCP tool `create_platform_connector_hitl_task`, then get temporary credentials for it with the SDK class `ConnectorClient`. See `connectors.md` for the flow, the code sample and the limits.

The tool needs a `step_id` of the job plan. A subagent gets it from its orchestrator, as in the HITL AutoForm pattern above.

### mcp_clients Must Be Plural (List) or None

```python
# WRONG
MySubagent(mcp_client=mcp_client)
# CORRECT
MySubagent(system_prompt=system_prompt, model_id=model_id, mcp_clients=[mcp_client] if mcp_client else None)
```

### Cross-Region Inference Profile Required

Use `model_id="us.anthropic.claude-sonnet-4-5-20250929-v1:0"` — bare model IDs fail with `ValidationException`.

## Common Errors Reference

| Error | Cause | Fix |
|-------|-------|-----|
| `Agent processing timed out after 28 seconds` | Using `StatelessAgentRuntimeServer` | Switch to `AgentRuntimeServer` with `delayed_timeout=3600` |
| Never reaches COMPLETED | Missing `update_status()` | Set COMPLETED with `agent_output` in `process_message_async` |
| Orchestrator can't get response | Bad `agent_output` format | Include `serializedPayload` as JSON string |
| Model gets raw JSON | A2A parts not extracted | Join the `text` of the parts in `request.message` in the override |
| Constructor hangs in container | Module-level subclass | Define class inside `agent_factory()` |
| `unexpected keyword argument 'mcp_client'` | Singular not plural | Use `mcp_clients=[client]` or `None` |
| HITL display_report fails | Description exceeds 1024 chars | Truncate to < 1024 chars |
| `TerminalResourceException: status is not valid: COMPLETED` | Container reuse (AWS Transform bug) | Re-run job for fresh container |

## Next Steps

- Build orchestrator: see `orchestrator-patterns.md`
- Deploy: see `deploy-agent-workflow.md`
- Register: see `agent-registration.md`
- Troubleshoot: see `troubleshooting.md`
