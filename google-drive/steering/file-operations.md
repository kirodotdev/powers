# Google Drive: File Operations Guide

This steering file provides guidance for Kiro agents interacting with Google Drive files, formats, and query conventions.

## Query Syntax for `search_files`

Google Drive API uses a structured query syntax for search filters:

| Search Target | Example Query Syntax |
|---|---|
| **By Name (exact)** | `name = 'Project Roadmap.docx'` |
| **By Name (prefix/contains)** | `name contains 'Architecture'` |
| **By MIME Type (Google Docs)** | `mimeType = 'application/vnd.google-apps.document'` |
| **By MIME Type (Google Sheets)** | `mimeType = 'application/vnd.google-apps.spreadsheet'` |
| **By Parent Folder** | `'<folder-id>' in parents` |
| **Exclude Trashed Files** | `trashed = false` |
| **Combined Filters** | `name contains 'Spec' and trashed = false and mimeType = 'application/vnd.google-apps.document'` |

### Best Practices for Searches:
- Always append `trashed = false` unless the user explicitly asks to check the Drive bin/trash.
- When searching for a document mentioned by partial title, use `name contains '<keyword>'`.
- Limit query results to avoid token flooding when exploring large shared drives.

---

## Document Export Handling

Google Workspace documents (Docs, Sheets, Slides) cannot be downloaded as raw binary without export conversion. The MCP server automatically exports them:

- **Google Docs (`application/vnd.google-apps.document`)**: Exported to plain text or markdown for easy LLM analysis.
- **Google Sheets (`application/vnd.google-apps.spreadsheet`)**: Exported as CSV or formatted tabular text.
- **Google Slides (`application/vnd.google-apps.presentation`)**: Exported as slide-by-slide text extracts.
- **Binary/Media Files (PDF, images, zip)**: Metadata is returned; text extracts are read when supported, otherwise the user is directed to view the file via `webViewLink`.

---

## Folder Navigation Patterns

To traverse a folder hierarchy:
1. Locate the root or target folder ID using `search_files(query="name = '<folder_name>' and mimeType = 'application/vnd.google-apps.folder' and trashed = false")`.
2. Inspect children using `list_files(folderId='<folder-id>')` or `search_files(query="'<folder-id>' in parents and trashed = false")`.
3. Never perform unbounded recursive crawls of shared company drives. Always confirm with the user before recursing beyond 2 directory levels.
