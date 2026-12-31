---
inclusion: auto
name: deploy-agent
description: Deploy AWS Transform agent using Docker/finch/CodeBuild pipeline (build, push, deploy, register)
---

# AWS Transform Agent Deployment Workflow

This workflow deploys an AWS Transform agent through the complete pipeline: build → push → deploy → register.

## When to Use

Invoke this workflow when the user wants to:
- Deploy an AWS Transform agent to production
- Build and register a new agent
- Update an existing agent with a new version
- Push agent changes to Bedrock AgentCore

## First-time setup: IAM roles

**If this is the first time you're deploying an AWS Transform agent in this AWS account, you likely need to create IAM roles first.** Skipping this step is the single most common cause of silent deployment failures: the runtime reaches READY but jobs fail ~8 minutes after creation with "Failed to start the job" in the AWS Transform webapp.

AWS Transform agent deployment requires two IAM roles:

- **`AgentCoreExecutionRole`** — runs your agent container. Needs `bedrock:InvokeModel`, `bedrock:InvokeModelWithResponseStream`, `transform-agents:*`, ECR pull, CloudWatch Logs (with `logs:DescribeLogGroups` and `logs:DescribeLogStreams`: without them no logs appear), and X-Ray permissions. Trust principal: `bedrock-agentcore.amazonaws.com`.
- **`AWSTransformAgentInvokeRole`** — assumed by AWS Transform to invoke your runtime. Needs the seven `bedrock-agentcore` actions in the CloudFormation template below. Trust principal: `prod.us-east-1.compute.elastic-gumby.aws.internal`.

> **Regional scope:** The AWS Transform Compute principal format is `{stage}.{region}.compute.elastic-gumby.aws.internal`, and AWS Transform runs in several prod regions. This workflow, the CloudFormation template, and `deploy_agent_full_pipeline` assume us-east-1 only. For a non-us-east-1 AWS Transform region, swap the region segment in the `AWSTransformAgentInvokeRole` principal (the other principal has no region), pass `region` explicitly to the pipeline tool, and set `AWS_REGION` in the `env` block of the MCP server: the registry tools take their region and endpoint from it.

### Check if roles exist

```bash
aws iam get-role --role-name AgentCoreExecutionRole --query 'Role.Arn' --output text
aws iam get-role --role-name AWSTransformAgentInvokeRole --query 'Role.Arn' --output text
```

If either returns `NoSuchEntity`, create them using the CloudFormation template below.

### Create roles with CloudFormation

A CloudFormation template for both roles is in [deployment-pipeline-guide.md Section 2](./deployment-pipeline-guide.md#section-2-complete-cloudformation-template). Save it as `iam-roles.yaml` and deploy:

```bash
aws cloudformation deploy \
  --template-file iam-roles.yaml \
  --stack-name aws-transform-agent-iam-roles \
  --capabilities CAPABILITY_NAMED_IAM \
  --region us-east-1
```

### Using non-default role names

If you already have Bedrock AgentCore roles with different names (common when Bedrock AgentCore was set up via the AWS console or SDK, which creates roles like `AmazonBedrockAgentCoreSDKRuntime-us-east-1-d4f0bc5a29`):

- **`AgentCoreExecutionRole`** — `deploy_agent_full_pipeline` builds the ARN of this name from your account ID and does not check that the role exists. If your role has another name, pass `execution_role_arn`.
- **`AWSTransformAgentInvokeRole`** — the deploy does not need it. Put the ARN of your role into `atxAccessRoleArn` when you publish the version (Step 3).

## Prerequisites Check

Before deploying, verify:
1. The agent directory is the build context: it contains the `Dockerfile`, `requirements.txt` and every path that the Dockerfile copies
2. AWS credentials are configured (`aws sts get-caller-identity`)
3. IAM roles exist with correct permissions (see "First-time setup" above)
4. AWS account is allowlisted by AWS Transform team
5. The service models are registered on this machine (`POWER.md` Step 2): the registry tools need them

## Deployment Steps

### Step 1: Gather Information

Ask the user these questions in order:

1. **Agent directory path**: "Where is the agent code?" (e.g., `/home/me/agents/modernization`)
   - Pass the absolute path. The MCP server resolves a relative path against its own working directory, not the user's project.

2. **Agent name**: "What should this agent be called?" (e.g., `modernization-orchestrator`)
   - **CRITICAL:** The name is used in the ECR repository name and in the registry. Use lowercase letters, digits and hyphens, start and end with a letter or digit, at most 64 characters. `myOrchestrator` and `my_agent` fail.

3. **Agent version**: "What version?" (default: `1.0.0`; for a redeploy, a version that was never published)

4. **Owner** (required): "Which team owns this agent, and what email should receive notifications about it?" (e.g., `my-team`, `team@example.com`)

5. **IMPORTANT - Agent type**: "Will this agent be the main orchestrator that users interact with in the AWS Transform WebApp?"
   - If user says **YES** → This is a job orchestrator (`ORCHESTRATOR_AGENT`, `jobOrchestrator` true)
   - If user says **NO** → This is a subagent (`SUB_AGENT`, `jobOrchestrator` false)
   - You cannot change this after registration

6. **If YES to question 5**, also ask: "What should the display name be in the chat UI?" (e.g., "Modernization Orchestrator")

7. **Build method**: "Use CodeBuild?" (Windows always uses it; it needs an existing project, see "Platform-Specific Guidance")

### Step 2: Use deploy_agent_full_pipeline Tool

Call `deploy_agent_full_pipeline` with `skip_registry=True`:

```python
deploy_agent_full_pipeline(
    agent_path="/home/me/agents/modernization",
    agent_name="modernization-orchestrator",
    owner_contact_info="",  # must be passed, but only the register phase uses it
    skip_registry=True,
    use_codebuild=False  # True if the user wants CodeBuild
)
```

**Why `skip_registry=True`:** in `agent-builder-mcp-aws-transform` 1.1.4 and older, the register phase of this tool does not send `allowChatWhenJobTerminated`, a capability flag that the registry requires, so the registry refuses the version. On every version, the tool returns `"success": true` even when its register phase fails. So register the agent yourself in Step 3.

The tool will automatically:
- Detect platform (Windows → CodeBuild, macOS/Linux → finch, else docker, else CodeBuild)
- Build ARM64 Docker image
- Push to ECR
- Deploy to Bedrock AgentCore as a new runtime, and wait up to 120 s until it is READY

Keep `phases.deploy.runtime_arn` from the result for Step 3.

### Step 3: Register, Publish, Grant Access

For a new agent, make the three calls in this order. For a redeploy, only publish a new version, which points the agent to the new runtime: read the current `configuration` with `get_agent_version`, change `runtimeArn` and `agentCard.version`, add `"allowChatWhenJobTerminated": false` to the card's `capabilities` if it is missing, and remove `stopAgentConfiguration` if it is empty.

```python
register_agent(
    name="modernization-orchestrator",
    metadata={
        "type": "ORCHESTRATOR_AGENT",  # subagent: "SUB_AGENT"
        "description": "Coordinates code modernization workflow",
        "ownerName": "my-team",  # at most 30 characters
        "ownerContactInfo": "team@example.com",
        "ownerType": "DIRECT_AGENT",
        "customerConfigurationRequired": False,
        "jobOrchestrator": True,  # subagent: False, without jobOrchestratorMetadata
        "jobOrchestratorMetadata": {
            "chatUILabel": "Modernization Orchestrator",  # display name from Step 1
            "chatAgentIdentifier": "modernization-orchestrator",
            "a2aSupported": True
        }
    }
)
publish_agent_version(
    name="modernization-orchestrator",
    version="1.0.0",
    configuration=configuration  # see below
)
update_publisher_access_control(
    agent_name="modernization-orchestrator",
    customer_account_id="111122223333",  # your account; repeat for each account that uses the agent
    access_control="ENABLED"
)
```

**`configuration`:** take the `configuration` object from the publish [Complete Example](agent-registration.md#complete-example) and the card from [Minimal agentCard Example](agent-registration.md#minimal-agentcard-example), and set these values:
- `runtimeArn`: `phases.deploy.runtime_arn` from Step 2
- `atxAccessRoleArn`: the ARN of `AWSTransformAgentInvokeRole`
- `agentCard.id` and `agentCard.version`: the agent name and the version that you publish
- `shortDescription`, `agentCard.name` and `agentCard.description`: the display name and the description of your agent
- `agentCard.capabilities`: all seven required flags, with `"allowChatWhenJobTerminated": false`. Set `streaming` to true only if the server has a `StreamingConfig`; without the flag the agent does not stream.
- `Agent Provider` extension: your account ID, team name and contact email
- `Agent Dependencies` extension: for an orchestrator, one entry for each subagent that it invokes, as in the [Orchestrator agentCard Example](agent-registration.md#orchestrator-agentcard-example). It is not the metadata field `customerConfiguredAgentDependencies`, which needs `customerConfigurationRequired` true

Then call `get_agent_version` until `status` is `ACTIVE`. Pass the `version` that you published: without it, the call returns the latest active version. If the status is `VERIFICATION_FAILED`, read `statusMessage`.

### Step 4: Report Results

Check each result for an error first: the deploy tool returns `"success": false`, a registry tool returns an `error` field. If there is one, report its text instead of success. Otherwise report to the user:

```
✓ Agent deployed successfully!

Build Phase:
  - Method: {build_method}
  - Image URI: {image_uri}

Deploy Phase:
  - Runtime ARN: {runtime_arn}
  - Status: READY

Register Phase:
  - Agent: {agent_name}
  - Version: {agent_version} ({status})
  - Access: enabled for {customer_account_id}

Your agent is ready to use!
```

## Platform-Specific Guidance

**Windows Users**:
- Tool automatically uses CodeBuild (finch not available on Windows)
- Requires AWS credentials with CodeBuild permissions and an existing CodeBuild project named `atx-agent-builder`
- The tool starts this project. It does not create it and does not upload the source: the project must get your source itself, build the ARM64 image and push it to the ECR repository `$ECR_REPO` with the tag `$IMAGE_TAG` (the tool sets both variables)

**macOS/Linux Users**:
- Tool uses local finch, or docker if finch is not installed
- Without both, or with `use_codebuild=True`, it uses CodeBuild and needs the same project

## Error Handling

Common errors and solutions:

1. **"Agent directory not found" or "Dockerfile not found"**
   - Pass `agent_path` as an absolute path
   - Check that the Dockerfile is at the top level of that directory

2. **"Ensure atx-agent-builder CodeBuild project exists"** (`CodeBuildError`)
   - Read `error` first: the tool gives this hint for every AWS error in the CodeBuild path, such as a missing permission
   - If the project does not exist, create it (see "Platform-Specific Guidance"). On macOS/Linux you can install finch or docker instead

3. **"Runtime deployment timeout after 120s"**
   - The runtime is still CREATING, or it failed: the tool does not know the status `CREATE_FAILED`. See "Deployment Issues" below.

4. **A registry tool returns an `error`**
   - `Unknown service: 'atxagentregistryexternal'`: register the service models (`POWER.md` Step 2)
   - `AccessDeniedException`: the account is not allowlisted, or AWS Transform cannot assume the role in `atxAccessRoleArn` (check its trust policy)
   - `ValidationException`: compare your `metadata` or `configuration` with `agent-registration.md`
   - `ConflictException`: this agent name or this version already exists. Publish a new version.

## Advanced Usage

### Individual Phase Tools

For more control, use individual tools:

**Build only:**
```python
build_agent_image(
    agent_path="/home/me/agents/modernization",
    agent_name="modernization-orchestrator",
    use_codebuild=False
)
```

**Deploy only (after building manually):**
```python
deploy_agent_to_agentcore(
    image_uri="111122223333.dkr.ecr.us-east-1.amazonaws.com/aws-transform-agents/modernization-orchestrator:latest",
    agent_name="modernization-orchestrator",
    execution_role_arn="arn:aws:iam::111122223333:role/AgentCoreExecutionRole"
)
```

## Related Documentation

- [Deployment Pipeline Guide](deployment-pipeline-guide.md) - Detailed pipeline patterns and IAM setup
- [Agent Registration](agent-registration.md) - Registry API details and manual registration
- [Orchestrator Patterns](orchestrator-patterns.md) - Agent architecture patterns

## Troubleshooting

### Build Issues

**Image build fails with "permission denied":**
- Check that Dockerfile exists and is readable
- Verify finch/docker is running
- Try `finch system prune` to clean up space

**ECR push fails:**
- Verify AWS credentials: `aws sts get-caller-identity`
- Check ECR permissions in your IAM policy
- Ensure ECR repository exists or can be created

### Deployment Issues

**Bedrock AgentCore runtime stuck in CREATING, or the tool reports a timeout:**
- Find the runtime ID: `aws bedrock-agentcore-control list-agent-runtimes --region us-east-1` (the name starts with `atx_ws_`)
- Read `status` and `failureReason`: `aws bedrock-agentcore-control get-agent-runtime --agent-runtime-id {runtime-id} --region us-east-1`
- Check CloudWatch logs: `/aws/bedrock-agentcore/runtimes/{runtime-id}-DEFAULT`
- Common causes:
  - Container health check failing (the container must answer `GET /ping` on port 8080)
  - Container crashes on startup (check application logs)
  - ECR image not accessible (verify execution role permissions)

**Bedrock AgentCore runtime has the status `CREATE_FAILED`:**
- Read `failureReason`, then the CloudWatch logs
- Verify container image is ARM64 architecture

### Registry Issues

**"Account not allowlisted":**
- Contact AWS Transform team to allowlist your AWS account ID
- Provide account ID from `aws sts get-caller-identity`

**"Agent already registered":**
- Agent names must be unique across all publishers
- If the agent is yours, skip `register_agent` and publish a new version with `publish_agent_version`
- Otherwise try a different agent name

**Registration succeeds but agent not visible:**
- Agents are RESTRICTED: check that the account has access with `list_agent_access_control`, and grant it with `update_publisher_access_control`
- Verify your registry endpoint points to prod (`iad.prod.agent-registry-external.elastic-gumby.ai.aws.dev`)
- Allow a few minutes for registry propagation
