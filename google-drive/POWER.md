---
name: "google-drive"
displayName: "Google Drive"
description: "Search, read, create, and manage files and folders in Google Drive directly from your Kiro AI assistant."
keywords: ["google-drive", "gdrive", "google-workspace", "docs", "sheets", "slides", "cloud-storage", "files", "mcp", "productivity"]
author: "Google Workspace Community"
---

# Google Drive Power

## Overview

Connect your Kiro AI assistant to Google Drive to discover, read, create, and manage files and folders directly within your agentic development workflows. Whether pulling design specifications from Google Docs, inspecting data dumps in Google Sheets, referencing architecture diagrams, or writing project deliverables to shared team folders, the Google Drive Power bridges your cloud workspace and code environment seamlessly.

**Key capabilities:**

- **Full-Text & Metadata Search**: Find files across My Drive and Shared Drives using file names, MIME types, or full-text content queries.
- **Document & Spreadsheet Reading**: Read text and markdown files directly, and automatically export Google Docs, Sheets, and Slides into clean text representations.
- **Folder Navigation & Listing**: Explore directory trees, inspect file hierarchies, and locate project assets.
- **File Creation & Updates**: Scaffold new documentation or update existing Drive files while strictly adhering to safety approval boundaries.
- **Security & Scoped Permissions**: Safe read actions are auto-approved, while file modifications require explicit developer confirmation.

## When to Use This Power

Activate this Power when the user:

- Asks to search or find documents, specifications, or spreadsheets stored in Google Drive.
- Wants to read or summarize content from a Google Doc, Sheet, or file by name or URL.
- Needs to export or reference team documentation stored in a shared Google Drive folder.
- Requests creating or syncing notes, project roadmaps, or sprint summaries to Google Drive.
- Mentions Google Drive file links (`drive.google.com/file/d/...`) in chat.

## Available Steering Files

| File | Purpose |
|---|---|
| [`steering/getting-started.md`](./steering/getting-started.md) | Setup, Google Cloud OAuth 2.0 credentials configuration, and connection verification |
| [`steering/file-operations.md`](./steering/file-operations.md) | Query syntax, document export handling (Docs/Sheets/Slides), and folder traversal patterns |
| [`steering/safety-and-permissions.md`](./steering/safety-and-permissions.md) | Safety boundaries, approval gates for writes, sensitive path protection, and quota handling |

## Available MCP Servers

### google-drive
**Package:** `@modelcontextprotocol/server-gdrive` | **Connection:** stdio (`npx`)

**Tools Reference:**

| Tool | Purpose | Returns |
|---|---|---|
| `search_files` | Search for files by query string, name, or MIME type | Matching file objects with IDs, names, MIME types, and web links |
| `read_file` | Read the content of a file by its Google Drive File ID | Text content or exported document content |
| `list_files` | List files inside a specific folder (or root drive) | Page of file items with pagination token support |
| `get_file_metadata` | Retrieve detailed metadata for a specific file | File size, owners, modified time, parent folders, and sharing permissions |
| `create_file` | Create a new file or folder in Google Drive | Created file metadata including File ID and web view link |
| `update_file` | Update the content or metadata of an existing file | Updated file metadata confirmation |

## Quick Start Workflows

### 1. Searching for Project Specs
```markdown
"Find the architecture RFC document in Google Drive for our authentication service."
```
1. Agent invokes `search_files` with `name contains 'RFC' and mimeType = 'application/vnd.google-apps.document'`.
2. Agent identifies matching document IDs and asks the user or proceeds to read the relevant specification.

### 2. Reading a Google Sheet or Doc
```markdown
"Read the API endpoints table from the sprint planning doc in Drive."
```
1. Agent retrieves document content via `read_file(fileId)`.
2. Synthesizes and extracts the requested table or endpoints directly into the conversation.

### 3. Writing Deliverables to Drive
```markdown
"Save our migration plan summary to a new document in the 'Engineering' Drive folder."
```
1. Agent locates or verifies the destination folder via `search_files`.
2. Prompts the user with a preview before calling `create_file` to ensure explicit write consent.

## Safety & Governance Model

- **Read Operations (`search_files`, `read_file`, `list_files`, `get_file_metadata`)**: Safe read-only inspection operations designed to run seamlessly.
- **Write Operations (`create_file`, `update_file`)**: Require confirmation prior to execution, specifying target file names and destination folders.
- **Secret Redaction**: Agent never commits or logs OAuth tokens or credentials files into project repositories or chat history.
