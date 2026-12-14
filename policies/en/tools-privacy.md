# tools â€” Privacy & Local Processing Policy

> **Applies to:** tools (tools.anace.dev) · **Version:** v1.0 · **Updated:** 2026-12-14  
> **Public Web URL:** [https://anace.dev/policies/tools-privacy/](https://anace.dev/policies/tools-privacy/)

---

**tools by anace.dev** (`tools.anace.dev`) is built so that your files, code, tokens, and text never leave your device.

## 1. 100% Client-Side Processing (Zero Upload)

All 89 utilities â€” including PDF manipulation, image compression, video/audio conversion, JWT inspection, AES file encryption, and data formatting â€” execute locally inside your browser using native Web APIs, Web Workers, and Origin Private File System (OPFS).

- No files, payloads, credentials, or text inputs are transmitted to `anace.dev` or third-party servers.
- Temporary buffers and worker queues are released automatically when you clear the workspace or close the tab.

## 2. Offline Cache (PWA) & Local Preferences

After your first visit, static application pages and assets are cached locally via a Service Worker so the suite can run offline. Non-sensitive UI preferences (such as color theme `app_theme` or language) are stored strictly in browser `localStorage`.

## 3. Contact

For security disclosures or privacy questions specific to **tools by anace.dev**, email [contact@anace.dev](mailto:contact@anace.dev).

