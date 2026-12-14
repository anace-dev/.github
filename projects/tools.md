# tools

> **89 offline browser utilities for development, text, security, design, PDF, image, and media — zero uploads, no limits, PWA-ready.**

- **Live App:** [https://tools.anace.dev](https://tools.anace.dev)
- **Web Showcase:** [https://anace.dev/projects/tools/](https://anace.dev/projects/tools/) ([PT-BR](https://anace.dev/pt-br/projects/tools/) · [ES](https://anace.dev/es/projects/tools/))
- **Privacy Policy:** [English](../policies/en/tools-privacy.md) · [Português](../policies/pt-br/tools-privacy.md) · [Español](../policies/es/tools-privacy.md)

---

## About

**tools** is a complete suite of web utilities designed to solve daily technical and creative tasks right inside your browser tab. Unlike traditional online converters and validators, **no file, code, token, or text is ever sent to external servers** — all processing runs locally on your device using native Browser APIs, Web Workers, and Origin Private File System (OPFS).

After the first visit, the app works as a **Progressive Web App (PWA)** — installable on desktop or mobile and usable even offline.

## Key Highlights

- **Absolute Privacy (Zero Upload):** PDFs, contracts, JWT tokens, SSH keys, and spreadsheets never leave your machine.
- **100% Offline (PWA):** Pages and assets are cached via Service Worker after the first load.
- **Background Processing:** Heavy tasks (video, audio, large PDFs, email lists) run in Web Worker queues without freezing the UI.
- **Smart File Routing:** Drop any file anywhere on the site to automatically detect its type and jump to compatible tools.
- **Instant Search (`Ctrl + K`):** Keyboard-driven command palette across all 89 tools.
- **Multilingual & No Barriers:** Available in **EN / PT / ES**, with no sign-up, no watermarks, and no artificial daily limits.

## 89 Tools Across 7 Categories

1. **Development (`26 tools`):** Beauty Code, Code Viewer, Regex Validator, Markdown Editor, UUID, cURL Converter, Cron Generator, SQL/XML/YAML Formatters, HTML/CSS Minifier, Number Base Converter, JSON Formatter & Diff, JSON ↔ YAML/CSV, CSV ↔ Parquet, JSON to TypeScript, Mock Data, CIDR & Chmod Calculators, URL/UTM Inspector, HTTP Codes, Unix Timestamp, Date Diff, World Clock.
2. **Text & Productivity (`12 tools`):** Word & Character Counter, Text Diff, Whitespace Cleaner, Deduplicate Lines, Sort Lines, Find & Replace, Case Converter, Email & URL Extractor, Slug Generator, Markdown ⇄ HTML, Lorem Ipsum, Email List Validator & Cleaner.
3. **Security & Encoding (`9 tools`):** JWT Inspector & Validator (HMAC), AES File Encryption, TOTP (2FA), SSH Key Generator, Password & Passphrase Generators, Hash (MD5/SHA), Base64 & URL Encoders.
4. **Design & Web (`5 tools`):** Styled QR Code Generator, Color Picker, CSS Gradient Generator, CSS Box-Shadow Generator, Email HTML Validator.
5. **PDF & Documents (`12 tools`):** Merge, Split, Reorder, Compress, Word ⇄ PDF, PDF to PowerPoint, PDF to Image, Image to PDF, PDF to Text, Watermark, Page Numbering, Sign PDF.
6. **Image (`9 tools`):** Format Converter (PNG/JPG/WebP), Compressor, Resize, Crop, Social Media Presets, EXIF Remover, Watermark, Favicon Generator, Color Palette Extractor.
7. **Audio & Video (`16 tools`):** Video & Audio Converter/Compressor, Video to GIF, Extract Audio, Trim, Mute, Rotate, Extract Frames, Merge Audio, Normalize Volume, plus Screen, Webcam & Voice Recorders.

## Technical Summary

- **Frontend:** Next.js 15 (100% static App Router export), React 19, TypeScript, Tailwind CSS.
- **Performance & Local-First:** Web Workers, Origin Private File System (OPFS), Service Worker PWA cache.
- **Design System:** Warm Graphite UI (`IBM Plex Sans` + `IBM Plex Mono`, zero-FOUC light/dark theme).
- **Languages:** English, Português (BR), Español.
