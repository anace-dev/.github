# captions

> **Transcribe Google Meet and Microsoft Teams from on-screen captions, with no bot in the call and no audio recording. Summaries, decisions, and action items with your own AI.**

- **Chrome Web Store:** [Install on Chrome Web Store](https://chromewebstore.google.com/detail/captions-notas-de-reuni%C3%A3o/cajlgindbphlghjnncaielbkaeiohibk)
- **Repository:** [https://github.com/anace-dev/captions](https://github.com/anace-dev/captions)
- **Releases:** [https://github.com/anace-dev/captions/releases](https://github.com/anace-dev/captions/releases)
- **Web Showcase:** [https://anace.dev/projects/captions/](https://anace.dev/projects/captions/) ([PT-BR](https://anace.dev/pt-br/projects/captions/) · [ES](https://anace.dev/es/projects/captions/))
- **Privacy Policy:** [English](../policies/en/captions-privacy.md) · [Português](../policies/pt-br/captions-privacy.md) · [Español](../policies/es/captions-privacy.md)

---

## About

**captions** is a browser extension for Chrome and Edge. It reads the captions that Google Meet and Microsoft Teams already display and turns them into a clean, searchable transcript recording who said what and when.

There is **no bot** joining the meeting, **no audio capture**, and **no Captions server**. Everything is stored locally in your browser (`IndexedDB`). Transcripts only leave your computer when you ask: to your chosen AI provider (with your own API key) or to your own Google Drive.

## Key Features

- **During the meeting:** Live side-panel transcript with speakers and timestamps, one-click marks (Action, Decision, Question), participation view, and mid-call AI questions.
- **Captions Studio:** Every meeting organized by day and searchable, executive summaries with decisions and action items, chat with the transcript, speaker/mark filters, and export to Markdown, plain text, or JSON.
- **Google Drive Backup (Optional):** Upload automatically or on demand to `My Drive / Captions / <Project> / <Date> / meeting.md`, with title-based routing rules for recurring meetings using the limited `drive.file` scope.
- **Bring Your Own AI:** OpenAI, Anthropic Claude, Google Gemini, local **Ollama**, or any OpenAI-compatible endpoint.

## How It Works

1. **Install** the extension directly from the [Chrome Web Store](https://chromewebstore.google.com/detail/captions-notas-de-reuni%C3%A3o/cajlgindbphlghjnncaielbkaeiohibk) (or build from source at [anace-dev/captions](https://github.com/anace-dev/captions)).
2. **Join** a Google Meet or Microsoft Teams call in the browser and **turn on captions**.
3. **Transcribe & mark** key moments automatically in the side panel.
4. **Review** in Captions Studio: read the summary, chat with the transcript, export, or back up to Drive.

## Privacy Summary

| Aspect | Behavior |
| :--- | :--- |
| Bot in the call | No |
| Audio recording | No (on-screen captions only) |
| Captions server | None — no account, no analytics |
| Transcript storage | Your browser (`IndexedDB`) |
| External data transfer | Only when you send to your AI provider or your Google Drive |
| Uninstall | Deletes all local data |

---

<sub>Captions is not affiliated with Google or Microsoft. Google Meet and Google Drive are trademarks of Google LLC; Microsoft Teams is a trademark of Microsoft Corporation.</sub>
