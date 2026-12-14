# captions â€” Privacy Policy

> **Applies to:** captions (Chrome & Edge Extension) · **Version:** v1.0 · **Updated:** 2026-12-14  
> **Public Web URL:** [https://anace.dev/policies/captions-privacy/](https://anace.dev/policies/captions-privacy/)

---

**captions_ by anace.dev** is a browser extension for Chrome and Edge designed for local-first meeting transcription without bots or backend servers.

## 1. Zero Server Architecture

- **Bot in the call:** No.
- **Audio recording:** No (reads on-screen captions from Google Meet and Microsoft Teams only).
- **Captions server:** None. No user account, no cloud database, and no analytics/telemetry.
- **Where transcripts live:** Stored locally inside your browser (`IndexedDB`).
- **Uninstall:** Removing the extension deletes all locally stored transcript data.

## 2. What Leaves Your Computer (Only on Your Action)

Transcripts and meeting text never leave your device unless you explicitly enable or trigger one of the following:

- **Your chosen AI provider (BYOK):** Requests are sent directly from your browser to the provider you configure (OpenAI, Anthropic Claude, Google Gemini, local Ollama, or an OpenAI-compatible endpoint).
- **Your own Google Drive (optional):** Uploads Markdown transcripts to `My Drive / Captions / <Project> / <Date> / meeting.md`. Captions requests only the limited `drive.file` OAuth scope, meaning it can only view and manage files that Captions itself creates.

## 3. Local Credentials Notice

Your AI API keys and Google Drive OAuth token are stored locally in your browser profile in plain text so the extension can communicate directly with those services without an intermediary server. Use Captions only in a browser profile you trust.

## 4. Contact

For privacy inquiries or security disclosures regarding **captions_**, contact [contact@anace.dev](mailto:contact@anace.dev).

