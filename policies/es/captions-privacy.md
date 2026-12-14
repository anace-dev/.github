# captions â€” PolÃ­tica de Privacidad

> **Applies to:** captions (ExtensiÃ³n Chrome y Edge) · **Version:** v1.0 · **Updated:** 2026-12-14  
> **Public Web URL:** [https://anace.dev/es/policies/captions-privacy/](https://anace.dev/es/policies/captions-privacy/)

---

**captions_ by anace.dev** es una extensiÃ³n para Chrome y Edge diseÃ±ada para transcribir reuniones localmente sin bots ni servidor propio.

## 1. Arquitectura Sin Servidor

- **Bot en la llamada:** No.
- **GrabaciÃ³n de audio:** No (solo lee los subtÃ­tulos en pantalla de Google Meet y Microsoft Teams).
- **Servidor de Captions:** Ninguno. Sin cuenta, sin base de datos en la nube y sin analÃ­tica.
- **DÃ³nde viven las transcripciones:** Guardadas localmente en tu navegador (`IndexedDB`).
- **Desinstalar:** Al eliminar la extensiÃ³n se borran todos los datos locales.

## 2. QuÃ© Sale de Tu Equipo (Solo Cuando TÃº Lo Pides)

Las transcripciones nunca salen de tu equipo salvo cuando activas o solicitas explÃ­citamente:

- **Tu proveedor de IA (BYOK):** Las solicitudes van directamente desde tu navegador al proveedor configurado (OpenAI, Anthropic Claude, Google Gemini, Ollama local o endpoint compatible con OpenAI).
- **Tu Google Drive (opcional):** Sube transcripciones en Markdown a `Mi Unidad / Captions / <Proyecto> / <Fecha> / meeting.md`. Captions solo solicita el alcance limitado `drive.file`, accediendo Ãºnicamente a los archivos que crea.

## 3. Aviso sobre Credenciales Locales

Las claves de IA y el token de Google Drive se guardan localmente en el perfil del navegador sin cifrado para conectar directamente con esos servicios sin servidor intermedio. Usa un perfil de confianza.

## 4. Contacto

Para consultas de privacidad o seguridad sobre **captions_**, escribe a [contact@anace.dev](mailto:contact@anace.dev).

