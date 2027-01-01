---
name: "aws-transform-agent-toolkit"
displayName: "AWS Transform Agent Toolkit"
description: "Build agents to run in AWS Transform. This power provides a self-service agent lifecycle from inception to development to production. Build modernization and migration agents with citation-backed AWS Transform documentation search, package agents as containers, deploy to Bedrock AgentCore across platforms (Windows/macOS/Linux), and register with AWS Transform."
author: "AWS"
keywords: ["aws transform", "agent development", "composability", "modernization", "migration"]
---

## Onboarding

### Step 1: Validate tools and access

Before using this power, ensure the following are installed and configured:

- **Python 3.11, 3.12 or 3.13**: Required for AWS Transform Agent SDK
  - Verify with: `python3 --version`
  - **CRITICAL**: The SDK does not install on 3.14 or on versions before 3.11. If your default Python is one of these, create the virtual environment in Step 2 with `python3.13` (Windows: `py -3.13`).

- **uv**: Required to start the MCP server (`mcp.json` runs it with `uvx`)
  - Verify with: `uvx --version`

- **AWS CLI**: Required for deploying to Bedrock AgentCore and accessing AWS Transform registry
  - Verify with: `aws --version`
  - **CRITICAL**: Must be configured with credentials that have access to your AWS account.
  - Test access: `aws sts get-caller-identity`

- **Finch or Docker** (macOS/Linux): Required for building ARM64 container images
  - Verify Finch: `finch --version`
  - Or Docker: `docker --version`
  - **CRITICAL**: Container runtime must be running before building images.

- **AWS Transform Account Allowlisting**: Your AWS account must be allowlisted by AWS Transform team if you want to publish to registry.
  - **CRITICAL**: Contact your Solutions Architect to request allowlisting before proceeding with agent registration.
  - Without allowlisting, agent registration will fail.

### Step 2: Install AWS Transform Agent SDK

Install the SDK from PyPI into a virtual environment. The `--upgrade` flag pulls an older install forward to the latest stable release. The version floors rule out releases that lack APIs these steering files use, and the v0.0.1 name-reservation placeholder.

macOS/Linux:
```bash
cd <user-project>
python3 -m venv .venv && source .venv/bin/activate
pip install --upgrade \
    'agent-builder-sdk-aws-transform>=1.2.0' \
    'agent-builder-agentic-mcp-aws-transform>=1.1.0' \
    'agent-builder-types-aws-transform>=1.0.0' \
    'agent-builder-mcp-client-aws-transform>=1.0.0'
```

Windows PowerShell:
```powershell
cd <user-project>
py -3 -m venv .venv; .venv\Scripts\Activate.ps1
pip install --upgrade `
    'agent-builder-sdk-aws-transform>=1.2.0' `
    'agent-builder-agentic-mcp-aws-transform>=1.1.0' `
    'agent-builder-types-aws-transform>=1.0.0' `
    'agent-builder-mcp-client-aws-transform>=1.0.0'
```

**Verify installation and version** (on Windows, type `python` instead of `python3` here and below):

```bash
python3 -c "import agent_builder_sdk; print('SDK OK')"
python3 -c "from importlib.metadata import version; print('SDK version:', version('agent-builder-sdk-aws-transform'))"
```

The printed version must be `1.2.0` or higher. If it is lower, re-run the install command above; `0.0.1` is a placeholder and ships without the botocore models.

**Register botocore service models:**

The SDK ships with custom botocore service models that must be registered on the host. `aws configure add-model` writes the JSONs to `~/.aws/models/`, which boto3 reads regardless of which virtualenv (or `uvx` environment) the client runs in — host registration is sufficient for the MCP server too. Run both `add-model` commands again after every SDK upgrade: the copies in `~/.aws/models/` win over the packaged models.

macOS/Linux:
```bash
SDK_MODELS=$(python3 -c "from importlib.resources import files; print(files('agent_builder_sdk').joinpath('botocore_models'))")
aws configure add-model --service-name atxagentregistryexternal \
  --service-model "file://${SDK_MODELS}/atxagentregistryexternal/2022-07-26/service-2.json"
aws configure add-model --service-name transformagenticservice \
  --service-model "file://${SDK_MODELS}/transformagenticservice/2018-05-10/service-2.json"
```

Windows PowerShell:
```powershell
$SDK_MODELS = python -c "from importlib.resources import files; print(files('agent_builder_sdk').joinpath('botocore_models'))"
aws configure add-model --service-name atxagentregistryexternal --service-model "file://$SDK_MODELS\atxagentregistryexternal\2022-07-26\service-2.json"
aws configure add-model --service-name transformagenticservice --service-model "file://$SDK_MODELS\transformagenticservice\2018-05-10\service-2.json"
```

**Confirm both models are resolvable by boto3:**

```bash
python3 -c "import boto3; boto3.client('transformagenticservice', region_name='us-east-1'); boto3.client('atxagentregistryexternal', region_name='us-east-1'); print('Models OK')"
```

This forces boto3 to load each service model. If the JSONs aren't in `~/.aws/models/` or the SDK install was the placeholder, this raises `UnknownServiceError` immediately — surface it now rather than discover it during a real registration call.

**CRITICAL**: Without these models, the Agentic MCP server, the registry tools of this power's MCP server and boto3 scripts without the SDK fail with `Unknown service: 'transformagenticservice'` (or `'atxagentregistryexternal'`), and the AWS CLI does not know the commands. Only the SDK's own client loads the packaged models itself. See `steering/troubleshooting.md` for recovery steps if either verification command fails.

### Step 3: Set up IAM roles

AWS Transform agent deployment requires two IAM roles in your AWS account:

- **`AgentCoreExecutionRole`** — used by Bedrock AgentCore to run your agent container. Needs Bedrock model access, `transform-agents:*`, ECR pull, CloudWatch Logs, and X-Ray permissions.
- **`AWSTransformAgentInvokeRole`** — assumed by the AWS Transform compute service to invoke your Bedrock AgentCore runtime. Needs the seven `bedrock-agentcore` actions listed in the CloudFormation template below.

**Missing or incorrectly configured roles are the single most common cause of silent deployment failures** — the runtime reaches READY but jobs fail ~8 minutes after creation with "Failed to start the job" in the AWS Transform webapp.

**Check if the roles already exist:**

```bash
aws iam get-role --role-name AgentCoreExecutionRole --query 'Role.Arn' --output text
aws iam get-role --role-name AWSTransformAgentInvokeRole --query 'Role.Arn' --output text
```

If either command returns `NoSuchEntity`, you need to create the roles.

**Create both roles using the provided CloudFormation template:**

A CloudFormation template with both roles, their permissions, and their trust policies is provided in [steering/deployment-pipeline-guide.md](./steering/deployment-pipeline-guide.md#section-2-complete-cloudformation-template).

Save the template as `iam-roles.yaml` and deploy it:

```bash
aws cloudformation deploy \
  --template-file iam-roles.yaml \
  --stack-name aws-transform-agent-iam-roles \
  --capabilities CAPABILITY_NAMED_IAM \
  --region us-east-1
```

**CRITICAL — Trust policy:** `AWSTransformAgentInvokeRole` MUST trust `prod.us-east-1.compute.elastic-gumby.aws.internal`. The template handles this correctly.

**Regional scope:** The AWS Transform Compute principal format is `prod.{region}.compute.elastic-gumby.aws.internal`, and AWS Transform is available in several regions. This power, its CloudFormation template, and the deployment tooling assume us-east-1 only. Using a non us-east-1 AWS Transform region requires swapping the region segment in the `AWSTransformAgentInvokeRole` principal, passing `region` explicitly to `deploy_agent_full_pipeline`, and setting `AWS_REGION` for the MCP server (Step 5): the registry tools take their region and endpoint from it. In AWS CLI and boto3 calls to the registry, change the region and the endpoint URL too.

**If your roles have non-default names** (e.g., set up via the AWS console or Bedrock AgentCore SDK which creates roles like `AmazonBedrockAgentCoreSDKRuntime-...`):

- `AgentCoreExecutionRole`: the MCP deployment tool builds the ARN of this name from your account id and does not check that the role exists. If your role has another name, pass `execution_role_arn`.
- `AWSTransformAgentInvokeRole`: put the ARN of your role in `atxAccessRoleArn` of the configuration you publish. The deployment tool does not need this role when you pass `skip_registry=True` (see [steering/deploy-agent-workflow.md](./steering/deploy-agent-workflow.md)).

### Step 4: Add workspace hooks

Add a hook to validate deployment prerequisites before deploying agents:

`.kiro/hooks/validate-deployment.kiro.hook`
```json
{
  "enabled": true,
  "name": "Validate AWS Transform Deployment Prerequisites",
  "description": "Check IAM roles, container runtime, and AWS access before deployment",
  "version": "1",
  "when": {
    "type": "userTriggered"
  },
  "then": {
    "type": "askAgent",
    "prompt": "Before deploying AWS Transform agents, verify: 1) AWS credentials are valid (aws sts get-caller-identity), 2) finch or docker is running (macOS/Linux), 3) IAM roles exist and have correct permissions (AgentCoreExecutionRole with bedrock:InvokeModel and transform-agents:*; AWSTransformAgentInvokeRole with bedrock-agentcore:InvokeAgentRuntime). Report any missing prerequisites."
  }
}
```

This hook helps catch common deployment issues before they cause failures in the pipeline.

### Step 5: Configure MCP Server Environment (Optional)

The MCP server is installed via `uvx` (see `mcp.json`). To pass environment variables, edit the `mcp.json` in your power directory:

```json
{
  "mcpServers": {
    "aws-transform-agent-toolkit": {
      "command": "uvx",
      "args": ["--from", "agent-builder-mcp-aws-transform>=1.0.0", "agent-builder-mcp"],
      "env": {
        "AWS_PROFILE": "my-profile",
        "AWS_REGION": "us-east-1"
      }
    }
  }
}
```

**Environment variables:**
- `AWS_PROFILE`: AWS CLI profile to use for credentials (set via `aws configure` or `aws sso login`)
- `AWS_REGION`: AWS region of the registry and CloudWatch tools (defaults to us-east-1). The deployment tools take a `region` argument instead.

The `>=1.0.0` floor on the package spec prevents `uvx` from resolving to the v0.0.1 placeholder. After you change the spec, `uvx` re-resolves on the next launch, so a Kiro restart is enough.

If a previous resolution is still cached and you suspect the MCP server is stuck on an old version, evict it and restart Kiro:

```bash
uv cache clean --force agent-builder-mcp-aws-transform
```

Then quit and relaunch Kiro. `--force` removes cache files while Kiro's MCP server may still reference them; the in-memory server keeps working but may fail on a lazy load, which the relaunch resolves. If you'd prefer not to use `--force`, quit Kiro first, then run `uv cache clean agent-builder-mcp-aws-transform` (without `--force`).

Restart Kiro after making changes.

## Deployment Automation

Kiro can generate complete deployment pipelines covering:
- Docker image building (with SDK and MCP runtime)
- ECR repository setup and image push
- Bedrock AgentCore runtime creation with `bedrock-agentcore-control`
- AWS Transform agent registration with correct API parameters
- IAM role CloudFormation templates

See [steering/deployment-pipeline-guide.md](./steering/deployment-pipeline-guide.md) for detailed patterns and best practices.

**Example reference implementation:** See the `pipeline/` directory in the AWS Transform demo project for a working deployment pipeline.

**Platform Compatibility:**
- **Windows**: Uses AWS CodeBuild for container builds (finch not available). The tool starts an existing project named `atx-agent-builder`; it does not create it and does not upload the source.
- **macOS/Linux**: Uses finch or docker for local builds
- **All platforms**: MCP deployment tools automatically detect best approach

For conversational deployment workflow, see [steering/deploy-agent-workflow.md](./steering/deploy-agent-workflow.md).

## MCP Tools Available

This power includes an MCP server with search and registration tools:

### Search Tools
- **keyword_search(query, top_k)** - Search AWS Transform documentation using keyword matching (recommended)
- **search_by_source(query, source, top_k)** - Search filtered by source (dev-guide, sdk, agentic-api, registry-api, and the hitl-* sources in the tool description)

### Agent Deployment Tools
- **build_agent_image** - Build AWS Transform agent Docker image for ARM64 platform
  - Supports three build methods: local finch, local Docker, or AWS CodeBuild (required for Windows)
  - Automatically detects best runtime for current platform
  - Pushes image to ECR (creates repository if needed)
- **deploy_agent_to_agentcore** - Deploy agent image to Bedrock AgentCore
  - Creates Bedrock AgentCore runtime and polls until READY
  - Generates unique runtime names with timestamp to avoid conflicts
- **deploy_agent_full_pipeline** - Build, push and deploy in one call
  - Pass `owner_contact_info=""` and `skip_registry=True`: in `agent-builder-mcp-aws-transform` 1.1.4 and older, the registry refuses the version that the tool's register phase publishes; on every version, the tool reports success even when that phase fails. Register with the registry tools below; see [steering/deploy-agent-workflow.md](./steering/deploy-agent-workflow.md)
  - Uses the role `AgentCoreExecutionRole` unless you pass `execution_role_arn`
  - Platform-aware: Windows users automatically use CodeBuild, macOS/Linux prefer local finch/Docker

### Agent Registry Tools
- **register_agent** - Register a new agent with AWS Transform Agent Registry (calls RegisterAgent only)
  - Then call `publish_agent_version` and `update_publisher_access_control`
- **deregister_agent** - Remove an agent from the registry; call it without `force` first; `force=True` stops running instances, so follow the two-step flow in [steering/agent-registration.md](./steering/agent-registration.md#two-step-safety-flow-required)
- **get_agent** - Get details of a registered agent
- **get_agent_version** - Get a specific version of a registered agent
- **update_agent** - Change an agent's `customerConfiguredAgentDependencies`, `marketplaceMetadata` or `deprecated` flag; other fields are refused
- **list_agents_by_publisher** - List all agents published by the current account
- **publish_agent_version** - Publish a version of a registered agent; needs `name`, `version` and the full `configuration`
  - To change one field, read the current configuration with `get_agent_version`, edit it, and pass all of it
- **list_agent_access_control** - List the accounts that have access to an agent
- **update_publisher_access_control** - Grant or revoke the access of an account to an agent

### Debugging Tools
- **fetch_logs** - Fetch CloudWatch logs for an agent runtime
- **list_log_streams** - List available log streams for an agent runtime
- **validate_agent_setup** - Check that a published agent version is set up correctly and reachable (use it after registration)

### HITL Tools
- **get_hitl_generation_prompt** - Get the full HITL UI generation rules and component schema

The MCP server provides access to:
- AWS Transform Developer Guide (architecture, workflows, testing)
- BaseAgent SDK documentation (AsyncBaseOrchestrator, AsyncBaseSubagent)
- Agentic API and Agent Registry API specifications

## Verification Guidelines

When answering AWS Transform questions:
1. **Use MCP tools first** - Search indexed docs before answering
2. **Verify CLI commands** - The service names are the ones registered in Step 2: `atxagentregistryexternal` and `transformagenticservice`
3. **Verify API names** - Use `search_by_source(query, "registry-api")` or `search_by_source(query, "agentic-api")` to confirm operation names
4. **Cross-reference** - Check steering files for patterns after MCP search

Never guess: CLI commands, API operation names, service endpoints, or registration steps.

### Search → Read → Generate (IMPORTANT)

Search results are **truncated previews** (500 chars). Before generating code from a search result, read the full source to get complete signatures, parameters, and implementation details.

When a search result includes a `file` field (e.g., `"file": "agent_builder_sdk/orchestrator_strands/base_orchestrator.py"`):

1. **Find** the installed package location:
   ```bash
   python3 -c "import agent_builder_sdk; print(agent_builder_sdk.__file__)"
   ```
2. **Grep** for the class or function in that location:
   ```bash
   grep -r "class BaseOrchestrator" $(python3 -c "import agent_builder_sdk, os; print(os.path.dirname(agent_builder_sdk.__file__))")
   ```
3. **Read** the matched file for full signatures and docstrings
4. **Generate** code using the complete source — not the truncated preview

## Grounding Rules (CRITICAL)

**ALWAYS cite your sources.** Every answer must include citation tags from search results.

1. **NEVER answer from memory** - Always search first using MCP tools
2. **If not found, say so** - Respond with "I don't have information about X in the AWS Transform documentation"
3. **Cite sources in EVERY response** - Include the citation tag from search results:
   - Copy the `citation` field as returned, e.g., `[AgentBuilderSDK:AsyncBaseOrchestrator]`, `[AWSTransform-Developer-Guide:dev-guide]`
   - Place citations inline or at the end of relevant statements
   - If multiple sources, cite all of them
4. **Low confidence = search again** - Try different queries before guessing
5. **Consolidate code snippets** - When search returns code examples:
   - Verify API operations: `search_by_source("RegisterAgent", "registry-api")`, `search_by_source("InvokeAgent", "agentic-api")`
   - Verify SDK classes: `search_by_source("ClassName", "sdk")`
6. **Iterate if needed** - If first search results are insufficient:
   - Start broad: `keyword_search("orchestrator")`
   - Then narrow: `keyword_search("orchestrator invoke subagent")`
   - Evaluate results before answering - if low relevance, search again
7. **Low-score results** — If top result BM25 score is very low or results seem
   irrelevant, try: (a) different terminology, (b) `search_by_source` to narrow scope,
   (c) read the SDK source directly via filesystem. Do NOT generate code from
   low-confidence search results.

Example workflow:
1. User asks about agent registration
2. Call `keyword_search("agent registration")` or `search_by_source("RegisterAgent", "registry-api")`
3. If results found → Answer using ONLY retrieved content + include citation tag from results
4. If not found → Say "I don't have this in the indexed docs" and suggest checking the Developer Guide or contacting your SA

# When to Load Steering Files

- Getting started with AWS Transform or building your first agent → `steering/getting-started.md`
- Building a new agent from scratch (orchestrator or subagent) → `steering/orchestrator-patterns.md` or `steering/subagent-patterns.md`
- Creating or modifying orchestrator agents → `steering/orchestrator-patterns.md`
- Building or updating subagents → `steering/subagent-patterns.md`
- Working with the Agentic API → `steering/api-reference.md`
- Registering agents, publishing versions, understanding agentCard schema for composability → `steering/agent-registration.md`
- Deploying agents (Docker, ECR, Bedrock AgentCore, pipeline automation) → `steering/deployment-pipeline-guide.md`
- Working with skills that are already in the skill registry → `steering/skill-operations.md` (the skill tools of the MCP server are deprecated and will be removed; do not build new workflows on them)
- Troubleshooting agent deployment or runtime issues → `steering/troubleshooting.md`
- Adding an agent to an existing workflow → `steering/workflow-integration.md`
- Streaming a turn live, or serving several users of one orchestrator concurrently → `steering/streaming.md`
- Reading or writing files in a customer's S3 bucket (platform S3 connector, temporary credentials) → `steering/connectors.md`
- **Deploying agents through Kiro (recommended workflow)** → `steering/deploy-agent-workflow.md`

## Next Steps

1. Read the architecture overview in `getting-started.md`
2. Follow the patterns in `orchestrator-patterns.md` or `subagent-patterns.md`
3. Use the inline code examples to scaffold your agent, then customize
4. Test locally before deploying to Bedrock AgentCore

## License
AWS Service Terms. This power is provided by AWS and is subject to the AWS Customer Agreement and applicable AWS service terms.

This power integrates with [agent-builder-mcp-aws-transform](https://github.com/awslabs/agent-builder-toolkit-aws-transform) (Apache-2.0 license).
