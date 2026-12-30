# Google Drive: Safety & Governance

This steering file defines the security policies, consent boundaries, and sensitive data protections governing Google Drive agent interactions.

## Tool Safety Classification

### Read-Only Tools (Auto-Approved)
- `search_files`: Safe query execution.
- `list_files`: Safe directory listing.
- `get_file_metadata`: Non-destructive metadata query.
- `read_file`: Content retrieval.

### Mutating Tools (User Confirmation Required)
- `create_file`: Creating new documents, sheets, or folders in Drive.
- `update_file`: Overwriting or modifying existing Drive files.

### Safety Protocol for Mutations
Before executing `create_file` or `update_file`:
1. **Explain the proposed change**: State the file title, target parent directory, and whether an existing file will be overwritten.
2. **Present a summary or diff**: Show a snippet or outline of what will be written.
3. **Await explicit user approval**: Do not proceed until the user approves the action in chat.

---

## Sensitive Path & Credential Safeguards

1. **Local Credentials Protection**: Never display the contents of `~/.gdrive-server-credentials.json` or `~/.gdrive-server-tokens.json` in chat.
2. **Never Commit Credentials**: Never commit OAuth tokens, refresh tokens, or client secret JSON files to git or workspace directories.
3. **Restricted Sharing Changes**: Do not modify file sharing permissions, add public link access, or widen access permissions unless explicitly instructed by the user.

---

## Quota & Large File Handling

- **Large Documents**: When reading large files (>1 MB), summarize sections progressively or prompt the user for specific sections/sheets to prevent exceeding context window limits.
- **Rate Limits**: The Google Drive API enforces per-user rate limits (approx. 1,000 queries per 100 seconds). Agents should avoid rapid polling or parallel batch queries across hundreds of files.
