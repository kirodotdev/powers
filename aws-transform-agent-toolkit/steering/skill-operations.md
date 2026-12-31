---
inclusion: auto
name: skill-operations
description: "Guidance for managing AWS Transform skills — upload, download, access control, metadata"
---

# AWS Transform Skill Operations Guide

## Related Guides

- For agent registration and publishing, see [agent-registration.md](./agent-registration.md)
- For full deployment automation, see [deployment-pipeline-guide.md](./deployment-pipeline-guide.md)

## Overview

Skills expand an agent's capabilities on the AWS Transform. The **skill registry** is a central repository where developers can choose from or contribute to a bank of skills to plug and play with their agents.

These tools interact with the skill registry and come from the AWS Transform Agent Toolkit MCP server (`agent-builder-mcp-aws-transform`). **They are deprecated and will be removed in a future release: do not build new workflows on them.** Use them for existing skill registry work, when a developer needs to:
- **Upload** a skill they've authored to the registry so other agents can use it
- **Download** an existing skill from the registry to inspect, iterate on, or plug into their agent
- **Share** skills across AWS accounts so other developers' agents can use them
- **Manage** skill metadata, visibility, and lifecycle (activate, deprecate)

## Skill Lifecycle

```
upload_skill → (auto-zip, auto-activate)
  → get_skill_metadata → update_skill_metadata
  → update_skill_access_control → list_skills
  → download_skill
```

## Tool Reference

### list_skills

List skills in the registry. Auto-paginates internally — returns all results in one call.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `filter` | object | No | One of the two filters below, not both |
| `filter.accessFilter` | enum | No | `PUBLIC` or `PRIVATE` |
| `filter.statusFilter` | enum | No | `ACTIVE`, `DELETED`, `DEPRECATED`, `PENDING_UPLOAD`, or `UPDATE_IN_PROGRESS` |

**Returns:** `{ skills: [{ skillName, description, visibility, status }] }`

### get_skill_metadata

Get metadata for a specific skill.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `skill_name` | string | Yes | Name of the skill |

**Returns:** `{ skillName, description, visibility, version, versionStatus, createdAt, updatedAt }`

### update_skill_metadata

Update a skill's metadata. Uses idempotency tokens for safe retries.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `skill_name` | string | Yes | Name of the skill to update |
| `description` | string | No | Updated description |
| `skill_version_data` | object | No | `{"version": "1.0.0", "status": "ACTIVE"}`. `ACTIVE` is the only status (use `deprecate` flag to deprecate) |
| `visibility` | enum | No | `PRIVATE` or `PUBLIC` |
| `deprecate` | boolean | No | Set to `true` to deprecate the skill |

### upload_skill

Upload a skill artifact. Handles zipping and activation automatically.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `skill_name` | string | Yes | Name for the skill |
| `description` | string | Yes | Description of the skill artifact |
| `file_path` | string | Yes | Local path to the skill directory or file |
| `version` | string | No | Skill version (default `1.0.0`). Pass a new one for a changed skill |
| `visibility` | enum | No | `PRIVATE` or `PUBLIC`. The tool has no default: pass it |

**Returns:** `{ message: "Skill '<skill_name>' uploaded and activated" }`, or `{ error }` on failure (all tools)

**Key behaviors:**
- **Auto-zip:** Directories and non-zip files are automatically zipped before upload
- **Auto-activate:** Skill status is set to `ACTIVE` immediately after upload
- **No access grant:** The tool grants no access. Call `update_skill_access_control` for each account that needs the skill

### download_skill

Download a skill artifact. Optionally extract the zip contents.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `skill_name` | string | Yes | Name of the skill to download |
| `file_path` | string | Yes | Path of the zip file to write. With `unzip=true`, the parent directory |
| `unzip` | boolean | No | If `true`, extract to `<file_path>/<skill_name>/` |

**Returns:**
- If `unzip=true`: `{ message: "Extracted skill to ...", files: [<extracted filenames>] }`
- If `unzip=false`: `{ message: "Downloaded skill to ..." }`

### list_skill_access_control

List AWS accounts that have access to a skill.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `skill_name` | string | Yes | Name of the skill |

**Returns:** `{ accountIds: [...] }`, the accounts that have access.

### update_skill_access_control

Grant or revoke access to a skill for a specific AWS account. Uses idempotency tokens for safe retries.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `skill_name` | string | Yes | Name of the skill |
| `skill_user_account_id` | string | Yes | 12-digit AWS account ID |
| `access_status` | enum | Yes | `ENABLED` to grant, `DISABLED` to revoke |

## Common Workflows

### Publishing a New Skill

```
1. Prepare skill directory (SKILL.md + templates/ + examples/)
2. upload_skill(skill_name, description, file_path, visibility="PRIVATE")
   → auto-zips, auto-activates
3. get_skill_metadata(skill_name) to verify
4. update_skill_access_control(skill_name, target_account_id, "ENABLED") to share
```

### Downloading and Inspecting a Skill

```
1. list_skills() to find available skills
2. download_skill(skill_name, file_path, unzip=true)
   → extracts to <file_path>/<skill_name>/
3. Review SKILL.md, templates/, examples/
```

### Sharing a Skill With Another Account

```
1. upload_skill(skill_name, description, file_path, visibility="PRIVATE")
2. update_skill_access_control(skill_name, "123456789012", "ENABLED")
3. list_skill_access_control(skill_name) to verify
```

### Deprecating a Skill

```
1. update_skill_metadata(skill_name, deprecate=true)
2. list_skills(filter={"statusFilter": "DEPRECATED"}) to verify
```

## Common Errors

| Error | Cause | Solution |
|-------|-------|----------|
| Upload fails with `No such file or directory` | `file_path` doesn't exist | Pass an existing file or directory |
| Skill not visible after upload | Access not granted to consuming account | Use `update_skill_access_control` to grant access |
| Account ID validation error | `skill_user_account_id` is not 12 digits | Provide exactly 12 numeric digits |
| Status update rejected | Tried to set status to something other than `ACTIVE` | Use `deprecate=true` to deprecate; only `ACTIVE` is valid for `status` in `skill_version_data` |
