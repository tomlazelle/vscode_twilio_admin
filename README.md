# Twilio Admin — Manage and Debug Twilio Directly in VS Code

Inspect Twilio calls and SMS logs, troubleshoot call failures, browse phone numbers, and configure webhooks without leaving VS Code.

Copy call diagnostics as JSON and paste them into Claude, GitHub Copilot, ChatGPT, or your preferred AI coding assistant for faster troubleshooting.

Supports multiple Twilio accounts and subaccounts, secure credential storage, and local-first operation with no backend service required.

![Twilio Admin in VS Code: accounts, bookmarks and tags in the sidebar, with webhook settings, call logs and call detail for a bookmarked number](mockup/twilio-admin-mockup.png)

*Illustrative mockup using sample data.*

Twilio Admin is a local, single-user tool. It needs no backend service, Docker, or database. Your data stays on your machine, and auth tokens are encrypted at rest using your OS keychain.

> Twilio Admin is an independent project and is not affiliated with, endorsed by, or sponsored by Twilio Inc. Twilio is a trademark of Twilio Inc.

## Quick start

### Install

1. Open the **Extensions** view in VS Code (`Ctrl+Shift+X` / `Cmd+Shift+X`).
2. Search for **Twilio Admin**, check that the publisher is **ThomasLaZelle**, and select **Install**.

Or install from the command line:

```bash
code --install-extension ThomasLaZelle.twilio-admin
```

Requires VS Code 1.85 or later and a Twilio account. To install a downloaded `.vsix` instead, see [Manual installation](#manual-installation).

### Add an account

Open the **Twilio Admin** panel in the Activity Bar. In the **Accounts** view, click **+** or run **Twilio Admin: Add Account** from the Command Palette, then enter:

| Field | Description |
|---|---|
| Friendly name | A display label — e.g. "Production" or "Staging" |
| Account SID | Your Twilio Account SID (starts with `AC`) |
| Auth Token | Your Twilio Auth Token — encrypted immediately, never logged |

### Find a call

1. Right-click an account and choose **Browse Numbers**, then use **Bookmark** on a number you work with.
2. Click the bookmark to open its detail panel and switch to the **Call Logs** tab.
3. Click a call to open its detail view.

## Debugging a Twilio call with an AI assistant

Twilio Admin has no built-in AI integration and does not send anything to an AI service. What it gives you is a fast way to get a call's full webhook trace out of Twilio and onto your clipboard, so you can paste it into whichever assistant you already use.

1. Open a call from the **Call Logs** tab of a bookmark.
2. In the call detail view, select **Copy All** above the request/response event trace. The button appears when the call has events.
3. Review the copied JSON (see [Before you paste](#before-you-paste)).
4. Paste it into your AI assistant along with your question.

### What Copy All copies

**Copy All** copies the call's request/response events as a JSON document:

```json
{
  "callSid": "CA00000000000000000000000000000000",
  "exportedAt": "2026-01-01T12:00:00.000Z",
  "eventCount": 2,
  "events": [
    {
      "index": 1,
      "requestMethod": "POST",
      "requestUrl": "https://example.com/voice",
      "requestParameters": [{ "name": "CallStatus", "value": "ringing" }],
      "responseStatusCode": 200,
      "responseContent": "<Response><Say>Hello</Say></Response>"
    }
  ]
}
```

Each event includes the HTTP method and URL Twilio requested, the parameters it sent, and the response status code and body your webhook returned. The sample above is synthetic.

Copy All covers the event trace only. It does **not** include the call's metadata (from, to, duration, price and so on), its recordings, or the errors and warnings shown in the detail view. If your assistant needs those, copy them from the detail view yourself.

### Example prompt

```text
Analyze the following Twilio call diagnostic JSON. Summarize the call outcome,
identify any error codes or suspicious events present, distinguish facts from
hypotheses, and suggest next troubleshooting steps. Do not invent missing data.

[Paste reviewed/redacted JSON here]
```

### Before you paste

Copying places the JSON on your clipboard. The extension does not send it anywhere, but **what you paste into a third-party service is shared with that service**.

- The JSON contains the full request parameters and response bodies from the call. These can include phone numbers, caller details, message content, webhook URLs and other customer data.
- Twilio Admin does **not** redact anything automatically. Review the JSON and remove anything sensitive before you paste it.
- Follow your organization's policies on sharing customer or production data with AI services.

## Features

- **Accounts** — add, edit, and delete Twilio accounts and subaccounts; credentials are never stored in plaintext
- **Number browsing** — list all incoming phone numbers for an account, with a live filter box
- **Bookmarks** — pin important numbers with a label, notes, and tags; rename a bookmark or edit its tags in the detail panel
- **Webhook editor** — view and update voice, SMS, and status callback URLs and HTTP methods
- **Call & SMS logs** — review recent activity for any bookmarked number, loaded on demand with **Load more** paging
- **Call detail** — inspect call metadata, errors and warnings, recordings, and the full request/response event sequence
- **Copy All** — copy a call's request/response trace as JSON (see above)
- **Recording playback** — open a call recording in your default audio player
- **Tag filtering** — filter bookmarks by tag from the Tags tree view
- **Adjustable font sizes** — tune text size per panel and section

### Browse numbers and bookmark them

Right-click an account in the **Accounts** tree and choose **Browse Numbers**. Type in the filter box to narrow the list by friendly name or phone number; matches are highlighted and the count shows how many match (for example, `3 of 40`). Click **Bookmark** on a number, give it a label, and it appears in the **Bookmarks** tree.

### Edit webhooks

Click a bookmark to open the detail panel. Click **Edit** on the webhook section to update the voice URL, voice method, SMS URL, SMS method, status callback URL, and status callback method. In the same panel you can click the bookmark's title to rename it, and add or remove tags.

### View call and SMS logs

In the detail panel, switch between the **Call Logs** and **SMS Logs** tabs. Logs are fetched when you first open a tab (use **Load Call Logs** or **Load SMS Logs**). Use **Refresh** to re-fetch the latest entries and **Load more** to page further back.

A call's detail view shows:

- call metadata
- **errors and warnings** drawn from Twilio notifications and failed requests
- **recordings**, each with a **Play** button that downloads the recording and opens it in your default external audio player
- the **event trace** — every request Twilio made to your webhooks, with the parameters it sent and the response it received

Use the **←** button to return to the log list.

### Lock and unlock credentials

Run **Twilio Admin: Lock Credentials** to clear auth tokens from memory. On next use, the extension re-reads them from the OS keychain (or prompts for your passphrase if the keychain is unavailable). Locking is automatic when VS Code closes.

## Account configuration and credential storage

- Account details (friendly name, Account SID) are stored as JSON in VS Code's global storage on your machine.
- Auth tokens are encrypted with AES-256-GCM before being written to disk. The encryption key is held in VS Code's secret storage, which uses your OS keychain (Windows Credential Manager, macOS Keychain, or Linux libsecret).
- If the keychain is unavailable, a passphrase you choose derives the key instead. The passphrase is never saved.
- Log responses can be cached on disk for a short time (see `twilioAdmin.cache.*` below).

More detail is in [docs/REFERENCE.md](docs/REFERENCE.md).

## Privacy and security

- No telemetry is collected.
- The only network calls the extension makes are direct HTTPS requests to `api.twilio.com`, using the credentials you provide.
- Auth tokens are encrypted at rest, and the extension redacts known secret patterns from its log output.
- The extension does not send data to any AI service. Anything you paste into one is your choice; see [Before you paste](#before-you-paste).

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

## Manual installation

Download a `.vsix` from the [GitHub Releases page](https://github.com/tomlazelle/vscode_twilio_admin/releases), then in VS Code run **Extensions: Install from VSIX...** from the Command Palette, select the file, and reload when prompted.

## Support and contributing

- Report bugs or request features: [GitHub Issues](https://github.com/tomlazelle/vscode_twilio_admin/issues)
- Source code: [github.com/tomlazelle/vscode_twilio_admin](https://github.com/tomlazelle/vscode_twilio_admin)
- Build instructions, project structure, release process, and storage internals: [docs/REFERENCE.md](docs/REFERENCE.md)

Please do not post real call data, phone numbers, or credentials in issues.
