# Capturing real workflow screenshots

The README currently uses an illustrative mockup. Replace or supplement it with real captures (or a short GIF) of the call-debugging workflow. Capture on a machine where you can use a Twilio **test or sandbox account**, or redact thoroughly.

## Shots needed

1. **Account selected** — Twilio Admin sidebar with an account and a bookmarked number.
2. **Call logs** — the bookmark detail panel on the **Call Logs** tab.
3. **Call detail** — an opened call showing the event trace and the **Copy All** button.
4. **Paste into an assistant** — the copied JSON pasted into an AI chat with a diagnostic question.

## Redaction rules

Nothing in a committed image may show:

- auth tokens or full Account SIDs
- real phone numbers or customer names
- recording URLs or recording SIDs tied to real calls
- webhook URLs or parameters that identify real systems

Use synthetic data (for example Twilio's test numbers, `example.com` webhooks) wherever possible. Check for sensitive data in the window title, tabs, and the AI chat history too.

## Format

- PNG, about 1200px wide or more, light and dark theme optional.
- GIF or short video: under about 15 seconds, no more than a few MB.
- Save under `docs/images/`, and give each image descriptive alt text in the README. Both `docs/` and `mockup/` are excluded from the extension package (see `.vscodeignore`), so images there do not bloat the VSIX.
- Reference images by relative path; the Marketplace resolves them through the repository URL.
