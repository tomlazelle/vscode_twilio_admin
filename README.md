# Twilio Admin

A VS Code extension for managing Twilio phone numbers across multiple subaccounts — without leaving your editor.

Twilio Admin is a local, single-user tool. It requires no backend service, no Docker, and no database. All data is stored on your local filesystem, and auth tokens are encrypted at rest using your OS keychain.

## Features

- **Accounts** — add, edit, and delete Twilio subaccounts; credentials are never stored in plaintext
- **Number browsing** — list all incoming phone numbers for any subaccount, with a live filter box
- **Bookmarks** — pin important numbers with a label, notes, and tags for quick access; rename a bookmark or edit its tags right in the detail panel
- **Webhook editor** — view and update voice, SMS, and status callback URLs and HTTP methods
- **Call & SMS logs** — review recent activity for any bookmarked number, loaded on demand with **Load more** paging
- **Call detail** — inspect call metadata, errors and warnings, recordings, and the full request/response event sequence
- **Copy for AI tools** — copy a call's complete request/response trace as JSON with one click, ready to paste into an AI assistant
- **Recording playback** — open a call recording in your default audio player
- **Tag filtering** — filter your bookmarks by tag from the Tags tree view
- **Adjustable font sizes** — tune text size per panel and section for accessibility

## Requirements

- VS Code 1.85 or later
- A Twilio account with one or more subaccounts

## Installation

Download the latest `.vsix` from the [GitHub Releases page](https://github.com/tomlazelle/vscode_twilio_admin/releases), then install it:

1. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and run **Extensions: Install from VSIX...**.
2. Select the `.vsix` file.
3. Reload VS Code when prompted.

## Getting started

### 1. Add an account

Open the **Twilio Admin** panel in the Activity Bar (the icon in the left sidebar). In the **Accounts** view, click the **+** button or run **Twilio Admin: Add Account** from the Command Palette.

You will be prompted for:

| Field | Description |
|---|---|
| Friendly name | A display label — e.g. "Production" or "Staging" |
| Account SID | Your Twilio Account SID (starts with `AC`) |
| Auth Token | Your Twilio Auth Token — encrypted immediately, never logged |

### 2. Browse and bookmark numbers

Right-click an account in the **Accounts** tree and choose **Browse Numbers**. A webview panel opens listing all incoming phone numbers for that account. Type in the filter box to narrow the list by friendly name or phone number; matches are highlighted and the count shows how many numbers match (for example, `3 of 40`). Click **Bookmark** on any number, give it a label, and it appears in the **Bookmarks** tree.

### 3. Edit webhooks

Click a bookmark in the **Bookmarks** tree to open the detail panel. Click **Edit** on the webhook section to update the voice URL, voice method, SMS URL, SMS method, status callback URL, and status callback method directly from VS Code.

In the same panel you can click the bookmark's title to rename it, and add or remove tags.

### 4. View logs

In the bookmark detail panel, switch between the **Call Logs** and **SMS Logs** tabs. Logs are fetched when you first open a tab (use **Load Call Logs** or **Load SMS Logs**). Use **Refresh** to re-fetch the latest entries, and **Load more** to page further back.

Click any call row to open its detail view, which shows:

- call metadata
- **errors and warnings** drawn from Twilio notifications and failed requests
- **recordings**, each with a **Play** button that downloads the recording and opens it in your default external audio player
- the **event trace** — every request Twilio made to your webhooks, with the parameters it sent and the response it received

Use the **←** button to return to the log list.

#### Copy a call for an AI assistant

When a call is open and has events, a **Copy All** button appears above the event trace. It copies the whole request/response trace to your clipboard as JSON, so you can paste it into an AI chat to help debug a call flow:

```json
{
  "callSid": "CA...",
  "exportedAt": "2026-01-01T12:00:00.000Z",
  "eventCount": 2,
  "events": [
    {
      "index": 1,
      "requestMethod": "POST",
      "requestUrl": "https://example.com/voice",
      "requestParameters": { "...": "..." },
      "responseStatusCode": 200,
      "responseContent": "<Response>...</Response>"
    }
  ]
}
```

The export contains the full request parameters and response bodies for the call, which can include phone numbers and other customer data. Review it before sharing it outside your organization.

### 5. Lock and unlock credentials

Run **Twilio Admin: Lock Credentials** to clear auth tokens from memory. On next use, the extension re-reads them from the OS keychain (or prompts for your passphrase if the keychain is unavailable). Locking is automatic when VS Code closes.

## Privacy and security

Auth tokens are encrypted with AES-256-GCM and protected by your OS keychain (Windows Credential Manager, macOS Keychain, or Linux libsecret). If the keychain is unavailable, a passphrase you choose is used instead and is never saved. No data leaves your machine except direct HTTPS calls to `api.twilio.com`.

## Settings

| Setting | Default | Description |
|---|---|---|
| `twilioAdmin.logs.pageSize` | `50` | Number of log entries fetched per request |
| `twilioAdmin.cache.enabled` | `true` | Cache API responses to disk |
| `twilioAdmin.cache.ttlSeconds` | `120` | Cache time-to-live in seconds |
| `twilioAdmin.security.requireUnlockOnStartup` | `true` | Unlock credentials automatically when VS Code starts |
| `twilioAdmin.security.passphraseFallbackEnabled` | `true` | Allow passphrase-based unlock when OS keychain is unavailable |
| `twilioAdmin.ui.fontSize.*` | `0` | Font sizes for the extension's panels — see [Font sizes](#font-sizes) |

### Font sizes

All font size settings are in pixels, accept values from `0` to `32`, and default to `0`. A value of `0` means "inherit": a section setting falls back to the global base size, and the global base size falls back to your VS Code font size. Set `twilioAdmin.ui.fontSize.baseSize` to scale everything at once, then override individual sections as needed.

| Panel | Settings (prefix `twilioAdmin.ui.fontSize.`) |
|---|---|
| All panels | `baseSize` |
| Bookmark detail | `bookmarkDetail.headerSize`, `bookmarkDetail.metadataSize`, `bookmarkDetail.logsTableSize`, `bookmarkDetail.eventsSize`, `bookmarkDetail.jsonSize`, `bookmarkDetail.toolbarSize` |
| Number browser | `numberBrowser.headerSize`, `numberBrowser.filtersSize`, `numberBrowser.tableHeadersSize`, `numberBrowser.tableRowsSize`, `numberBrowser.metaTextSize` |
| Account form | `accountForm.headerSize`, `accountForm.labelsSize`, `accountForm.inputsSize`, `accountForm.helpTextSize`, `accountForm.buttonsSize` |

## Commands

All commands are available via the Command Palette (`Ctrl+Shift+P`) under the `Twilio Admin` category.

Some commands are also available from the view toolbars and right-click menus in the Twilio Admin sidebar.

| Command | Description |
|---|---|
| `Twilio Admin: Add Account` | Add a new Twilio subaccount |
| `Twilio Admin: Edit Account` | Update a subaccount's name, SID, or auth token |
| `Twilio Admin: Delete Account` | Remove an account and all its bookmarks |
| `Twilio Admin: Browse Numbers` | Open the number browser for an account |
| `Twilio Admin: Add Bookmark` | Bookmark a number (used by the **Bookmark** button in the number browser) |
| `Twilio Admin: Open Bookmark` | Open the detail panel for a bookmarked number |
| `Twilio Admin: Edit Webhooks` | Jump directly to the webhook form in the detail panel |
| `Twilio Admin: Filter by Tag` | Show only bookmarks with a tag; select the active tag again to clear the filter |
| `Twilio Admin: Refresh` | Refresh the Accounts or Bookmarks tree (toolbar button) |
| `Twilio Admin: Refresh Call Logs` | Force-refresh call logs in the open bookmark detail panel |
| `Twilio Admin: Refresh SMS Logs` | Force-refresh SMS logs in the open bookmark detail panel |
| `Twilio Admin: Play Recording` | Play a call recording (use the **Play** button in call detail) |
| `Twilio Admin: Lock Credentials` | Clear auth tokens from memory |
| `Twilio Admin: Unlock Credentials` | Reload auth tokens from the OS keychain or passphrase |

## Contributing and development

Build instructions, project structure, release process, and storage internals are in [docs/REFERENCE.md](docs/REFERENCE.md).

## Screenshot

![Twilio Admin in VS Code: accounts, bookmarks and tags in the sidebar, with webhook settings, call logs and call detail for a bookmarked number](mockup/twilio-admin-mockup.png)

*Illustrative mockup using sample data.*
