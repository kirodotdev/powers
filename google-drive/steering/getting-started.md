# Google Drive Power: Getting Started

This guide walks through initial setup and authentication for the Google Drive MCP server in Kiro.

## Prerequisites

1. **Google Cloud Project**: A Google Cloud project with the **Google Drive API** enabled.
2. **OAuth 2.0 Client ID**: Desktop Application credentials downloaded from the Google Cloud Console.
3. **Node.js**: Installed with `npx` available on PATH.

---

## Step 1: Set up Google Cloud Console

1. Navigate to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create or select your Google Cloud project.
3. Open **APIs & Services** → **Library**, search for **Google Drive API**, and click **Enable**.
4. Go to **APIs & Services** → **OAuth consent screen**:
   - Choose **External** (or **Internal** if using Google Workspace).
   - Enter App Name (e.g. `Kiro Assistant`) and User Support Email.
   - Add the scopes:
     - `.../auth/drive.readonly` (recommended for read-only access)
     - `.../auth/drive.file` (access to files created or opened by the app)
   - Add your Google account under **Test users**.
5. Go to **APIs & Services** → **Credentials**:
   - Click **Create Credentials** → **OAuth client ID**.
   - Select Application type: **Desktop App**.
   - Click **Create**, then download the client configuration JSON (`client_secret_*.json`).

---

## Step 2: Configure Credentials in Kiro

Place the downloaded credentials file in a safe location outside of your source repositories (e.g., in your home directory or `.kiro/credentials`):

- **Default path**: `~/.gdrive-server-credentials.json`
- Alternatively, set the environment variable:
  ```bash
  export GDRIVE_CREDENTIALS_PATH="/path/to/client_secret.json"
  ```

---

## Step 3: First-Run Authentication

When the MCP server runs for the first time:

1. The server opens a browser window prompting you to sign in with your Google account.
2. Grant the requested Drive permissions.
3. Once authorized, a token is stored locally (typically at `~/.gdrive-server-tokens.json`) for subsequent headless requests.

---

## Verification Checklist

Ask your Kiro agent:
```
"List the top 5 recent files in my Google Drive."
```
If configured properly, the agent calls `list_files` or `search_files` and displays recent items from your Drive.
