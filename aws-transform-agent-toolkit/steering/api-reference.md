---
inclusion: auto
name: api-reference
description: "Guidance for working with AWS Transform APIs (Agentic API, Registry API)"
---

# AWS Transform Agentic API Reference

## Overview

The AWS Transform Agentic API provides operations for agents to interact with AWS Transform. The operations below use the AWS JSON 1.0 protocol over HTTPS with AWS SigV4 authentication. For the Registry API, see `agent-registration.md`.

**Base Endpoint**: The SDK builds it from `STAGE` and `AWS_REGION`; `QT_AGENTIC_API_ENDPOINT` overrides it

**Authentication**: AWS SigV4 signing with `transform-agents` signing name

## Common Request Structure

All requests include a `requestContext` with job metadata and authorization:

```json
{
  "requestContext": {
    "jobMetadata": {
      "workspaceId": "uuid",
      "jobId": "uuid"
    },
    "agentInstanceId": "uuid",
    "authorizationToken": "token"
  }
}
```

## Key Operations

### InvokeAgent

Invoke another agent (orchestrator or subagent) to perform a task.

| Property | Value |
|----------|-------|
| **HTTP Method** | POST |
| **Path** | / |
| **Idempotent** | Yes (with idempotencyToken) |

**Input Shape** (`InvokeAgentRequest`):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `requestContext` | RequestContext | Yes | Job and authorization context |
| `agentId` | String | Yes | Agent identifier (pattern: `^[a-z0-9-]+$`) |
| `inputPayload` | AgentInputPayload | No | Input data for the agent, as one string in `serializedPayload` |
| `idempotencyToken` | UUID | No | Token for idempotent retries |
| `agentVersion` | String | No | Specific agent version (pattern: `^\d+\.\d+\.\d+(?:-dev-[a-zA-Z0-9]+)?$`) |
| `agentInstanceId` | UUID | No | Existing agent instance to resume |

**Output Shape** (`InvokeAgentResponse`):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `agentInstanceId` | UUID | Yes | Unique identifier for the agent invocation |

**Example Request**:

```json
{
  "requestContext": {
    "jobMetadata": {
      "workspaceId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "jobId": "12345678-1234-1234-1234-123456789012"
    },
    "agentInstanceId": "87654321-4321-4321-4321-210987654321",
    "authorizationToken": "eyJhbGc..."
  },
  "agentId": "infrastructure-analyzer",
  "agentVersion": "1.0.0",
  "inputPayload": {
    "serializedPayload": "{\"task\": \"analyze\"}"
  }
}
```

**Example Response**:

```json
{
  "agentInstanceId": "98765432-8765-8765-8765-987654321098"
}
```

---

### GetJob

Retrieve details about the current transformation job.

| Property | Value |
|----------|-------|
| **HTTP Method** | POST |
| **Path** | / |
| **Read-only** | Yes |

**Input Shape** (`GetJobRequest`):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `requestContext` | RequestContext | Yes | Job and authorization context |
| `includeObjective` | Boolean | No | Include job objective in response |

**Output Shape** (`GetJobResponse`):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `job` | JobInfo | No | Job details including ID, workspace, status |

**Example Request**:

```json
{
  "requestContext": {
    "jobMetadata": {
      "workspaceId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "jobId": "12345678-1234-1234-1234-123456789012"
    },
    "agentInstanceId": "87654321-4321-4321-4321-210987654321",
    "authorizationToken": "eyJhbGc..."
  },
  "includeObjective": true
}
```

**Example Response**:

```json
{
  "job": {
    "jobId": "12345678-1234-1234-1234-123456789012",
    "workspaceId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "statusDetails": {"status": "EXECUTING"},
    "objective": "Migrate infrastructure to AWS",
    "creationTime": "2024-01-15T10:30:00Z"
  }
}
```

---

### ListAgents

List available agents that can be invoked.

| Property | Value |
|----------|-------|
| **HTTP Method** | POST |
| **Path** | / |
| **Paginated** | Yes |

**Input Shape** (`ListAgentsRequest`):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `requestContext` | RequestContext | Yes | Job and authorization context |
| `agentFilter` | ListAgentsFilter | No | Filter criteria for agents |
| `nextToken` | String | No | Pagination token |
| `maxResults` | Integer | No | Max results per page (1-10) |

**Output Shape** (`ListAgentsResponse`):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `items` | Array | No | List of agent metadata summaries. `name` is the `agentId` for InvokeAgent |
| `nextToken` | String | No | Token for next page |

**Example Request**:

```json
{
  "requestContext": {
    "jobMetadata": {
      "workspaceId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "jobId": "12345678-1234-1234-1234-123456789012"
    },
    "agentInstanceId": "87654321-4321-4321-4321-210987654321",
    "authorizationToken": "eyJhbGc..."
  },
  "maxResults": 10
}
```

**Example Response**:

```json
{
  "items": [
    {
      "name": "infrastructure-analyzer",
      "type": "SUB_AGENT",
      "description": "Analyzes infrastructure"
    }
  ],
  "nextToken": "eyJuZXh0VG9rZW4..."
}
```

---

### ListAgentInstances

List all agent invocations for the current job.

| Property | Value |
|----------|-------|
| **HTTP Method** | POST |
| **Path** | / |
| **Read-only** | Yes |
| **Paginated** | Yes |

**Input Shape** (`ListAgentInstancesRequest`):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `requestContext` | RequestContext | Yes | Job and authorization context |
| `nextToken` | String | No | Pagination token |
| `maxResults` | Integer | No | Max results per page (1-100) |

**Output Shape** (`ListAgentInstancesResponse`):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `agentInstanceSummaries` | Array | No | List of agent instances |
| `nextToken` | String | No | Token for next page |

**Example Request**:

```json
{
  "requestContext": {
    "jobMetadata": {
      "workspaceId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "jobId": "12345678-1234-1234-1234-123456789012"
    },
    "agentInstanceId": "87654321-4321-4321-4321-210987654321",
    "authorizationToken": "eyJhbGc..."
  },
  "maxResults": 50
}
```

**Example Response**:

```json
{
  "agentInstanceSummaries": [
    {
      "agentInstanceId": "98765432-8765-8765-8765-987654321098",
      "agentId": "infrastructure-analyzer",
      "agentType": "SUB_AGENT",
      "agentInstanceStatus": "COMPLETED"
    }
  ]
}
```

---

### GetAgentInstance

Get details about a specific agent invocation.

| Property | Value |
|----------|-------|
| **HTTP Method** | POST |
| **Path** | / |

**Input Shape** (`GetAgentInstanceRequest`):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `requestContext` | RequestContext | Yes | Job and authorization context |
| `agentInstanceId` | UUID | Yes | Agent instance identifier |

**Output Shape** (`GetAgentInstanceResponse`):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `agentInstanceId` | UUID | Yes | Instance identifier |
| `agentInstanceStatus` | String | Yes | INVOKING, INVOKED, RUNNING, IDLE, COMPLETED, FAILED, UNRESPONSIVE, STOPPING, STOPPED |
| `agentOutput` | Object | No | Present when COMPLETED |
| `agentOutput.serializedPayload` | String | No | JSON string with response data |

**Instance lifecycle:** INVOKING → INVOKED → RUNNING → COMPLETED, FAILED or STOPPED. Poll for RUNNING before sending messages; poll for COMPLETED to extract results. Stop polling on FAILED and STOPPED too, and set a timeout. The response has no failure reason: read the agent's logs.

**Extracting response:**
```python
output = instance.get("agentOutput", {})
payload = json.loads(output.get("serializedPayload", "{}"))
response_text = payload.get("response", "")
```

**Example Request**:

```json
{
  "requestContext": {
    "jobMetadata": {
      "workspaceId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "jobId": "12345678-1234-1234-1234-123456789012"
    },
    "agentInstanceId": "87654321-4321-4321-4321-210987654321",
    "authorizationToken": "eyJhbGc..."
  },
  "agentInstanceId": "98765432-8765-8765-8765-987654321098"
}
```

**Example Response**:

```json
{
  "agentInstanceId": "98765432-8765-8765-8765-987654321098",
  "agentId": "infrastructure-analyzer",
  "agentType": "SUB_AGENT",
  "agentInstanceStatus": "COMPLETED",
  "agentOutput": {
    "serializedPayload": "{\"response\": \"Analysis complete\"}"
  }
}
```

---

### SendMessage

Send an A2A message to a running agent instance.

| Property | Value |
|----------|-------|
| **HTTP Method** | POST |
| **Path** | / |

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `requestContext` | RequestContext | Yes | Job and authorization context |
| `agentInstanceId` | UUID | Yes | Target agent instance (or `"ATX_CHAT"` for webapp chat) |
| `params` | Object | Yes | Message payload with A2A `message` object |

**CRITICAL:** Each SendMessage attempt gets 29 s. `AgentRuntimeServer` acknowledges at 28 s and keeps working — use the fire-and-forget + polling pattern: send the message, then poll `GetAgentInstance` for the result.

**ATX_CHAT:** Use `agentInstanceId="ATX_CHAT"` to send messages to the webapp chat. See "ATX_CHAT Messaging" in `orchestrator-patterns.md` for the working code pattern.

---

## Job Plan APIs

### PutJobPlan

Create or replace the job plan with steps visible in the AWS Transform webapp.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `plan.nodes` | Array | Yes | List of step objects with `stepLabel`, `stepName`, `description` |
| `mode` | Object | Yes | Use `{"override": {}}` to replace existing plan |
| `idempotencyToken` | UUID | No | boto3 generates it. Pass your own to make a retry idempotent |

**CRITICAL:** `PutJobPlan` assigns its own `stepId` values. Read the `stepLabel → stepId` mapping from `mappings` in the response, a list of `{stepLabel, stepId}`.

### ListJobPlanSteps

List all steps in the current job plan with their API-assigned stepIds and statuses.

### UpdateJobPlanStep

Update a plan step's status.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `planStep.stepId` | String | Yes | API-assigned stepId (NOT stepLabel) |
| `planStep.status` | String | No | NOT_STARTED, IN_PROGRESS, SUCCEEDED, FAILED, PENDING_HUMAN_INPUT |
| `planStep.description` | String | No | Error message for FAILED status (max 350 chars) |
| `idempotencyToken` | UUID | No | Same as PutJobPlan |

**CRITICAL:** The error message field is `description`, NOT `errorMessage`. With `errorMessage`, boto3 raises `ParamValidationError` and the step is not updated.

### UpdateJobStatus

Update overall job status: PLANNING, PLANNED, EXECUTING, COMPLETED, FAILED.

---

## HITL APIs

HITL (Human-in-the-Loop) enables subagents to collect user input via AutoForms in the AWS Transform webapp. See `subagent-patterns.md` for the HITL AutoForm pattern.

### CreateHitlTask

Create a HITL task attached to a job plan step.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `uxComponentId` | String | Yes | Use `"AutoForm"` |
| `title` | String | Yes | Form title |
| `description` | String | Yes | Form description (max 1024 chars) |
| `stepId` | String | No | Plan step to attach to |
| `blockingType` | String | No | `"BLOCKING"` (job waits for the input) or `"NON_BLOCKING"` (job continues, the form still collects input) |
| `hitlTaskType` | String | No | `"NORMAL"` or `"DASHBOARD"` (display only) |
| `hitlRequestArtifact.artifactId` | String | No | Uploaded form schema artifact |
| `idempotencyToken` | UUID | No | Same as PutJobPlan |

### StartHitlTask / GetHitlTask / CloseHitlTask

- **StartHitlTask**: Activates the form in the webapp. Status: CREATED → AWAITING_HUMAN_INPUT.
- **GetHitlTask**: Poll until `hitlTask.hitlTaskStatus` is SUBMITTED or CLOSED (a NON_BLOCKING task goes straight to CLOSED), then download the response artifact, `hitlTask.humanArtifact.artifactId`. Stop on CANCELLED. Do not poll a DASHBOARD task: it ends in DELIVERED and has no answer. AWAITING_APPROVAL, or `action` `"REJECT"`, is not an answer yet: keep polling.
- **CloseHitlTask**: After processing, close with `closureType: "CLOSED"`, unless the task is already CLOSED.

---

## Artifact APIs

### UploadArtifact (CreateArtifactUploadUrl + PUT + CompleteArtifactUpload)

Three-step process: get presigned URL, PUT content with the `requestHeaders` of the response (each value is a list: send its first item), mark complete. `upload_from_presigned_url(response, content)` from `agent_builder_sdk.agentic_framework.common` does the PUT. Used for HITL form schemas and reports.

### DownloadArtifact (CreateArtifactDownloadUrl + GET)

Get presigned URL, then GET the content. Used to retrieve HITL user responses.

The SDK class `ArtifactStore` (`agent_builder_sdk.agentic_framework.artifact_store`) does all steps: `upload_artifact(content, digest, category_type="AGENT_OUTPUT", file_type="JSON")` returns the artifact id, `download_artifact(artifact_id, destination_file_path)` writes the file. The digest is the base64 of the raw SHA-256 bytes, not the hex string.

**File for the user:** Call `CreateArtifactUploadUrl` (MCP tool `create_artifact_upload_url`) with `categoryType` `"CUSTOMER_OUTPUT"` and `visibility` `"EXTERNAL"`. The default `"INTERNAL"`, which the `ArtifactStore` call above sends, hides the file from the user.

---

## AgenticApiHelper Pattern

The recommended pattern for calling the Agentic API is to extend `AgenticApiHelper` from the SDK. It provides `_inject_request_context(request)` which returns the request with `workspaceId`, `jobId`, `agentInstanceId`, and `authorizationToken` added.

Create an `AgenticApiHelper` subclass that calls `_inject_request_context()` on every API request. Do NOT use raw `boto3` clients directly — you'll get `Missing required parameter in input: "requestContext"` errors. Its constructor, like that of `ArtifactStore`, needs four keyword arguments: `workspace_id`, `job_id` and `agent_instance_id` (from `get_agent_context_from_env()` in `agent_builder_sdk.env_var`) and `client` (`get_agentic_api_client()` in `agent_builder_sdk.agentic_framework.client_factory`).

---

## Common Error Responses

All operations may return these standard errors:

| Error | HTTP Status | Description |
|-------|-------------|-------------|
| `AccessDeniedException` | 403 | Access denied to the requested resource |
| `InternalServerException` | 500 | Internal server error occurred |
| `ResourceNotFoundException` | 404 | Requested resource not found |
| `ThrottlingException` | 429 | Request rate limit exceeded |
| `ValidationException` | 400 | Request validation failed |
| `ConflictException` | 409 | Request conflicts with current resource state |

## Next Steps

- Review orchestrator patterns: `orchestrator-patterns.md`
- Review subagent patterns: `subagent-patterns.md`
- Troubleshoot: `troubleshooting.md`
