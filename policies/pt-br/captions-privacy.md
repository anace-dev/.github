# captions â€” PolÃ­tica de Privacidade

> **Applies to:** captions (ExtensÃ£o Chrome & Edge) · **Version:** v1.0 · **Updated:** 2026-12-14  
> **Public Web URL:** [https://anace.dev/pt-br/policies/captions-privacy/](https://anace.dev/pt-br/policies/captions-privacy/)

---

O **captions_ by anace.dev** Ã© uma extensÃ£o para Chrome e Edge construÃ­da para transcriÃ§Ã£o local de reuniÃµes sem bots e sem servidor prÃ³prio.

## 1. Arquitetura Zero Servidor

- **Bot na chamada:** NÃ£o.
- **GravaÃ§Ã£o de Ã¡udio:** NÃ£o (lÃª apenas as legendas exibidas na tela do Google Meet e Microsoft Teams).
- **Servidor do Captions:** Nenhum. Sem conta, sem banco em nuvem e sem mÃ©tricas/telemetria.
- **Onde ficam as transcriÃ§Ãµes:** Salvas localmente no seu navegador (`IndexedDB`).
- **Desinstalar:** Remover a extensÃ£o apaga todos os dados locais armazenados.

## 2. O Que Sai do Seu Computador (Apenas Sob Sua AÃ§Ã£o)

As transcriÃ§Ãµes nunca saem do seu dispositivo, exceto quando vocÃª solicita ou ativa explicitamente:

- **Seu provedor de IA (BYOK):** As requisiÃ§Ãµes vÃ£o direto do seu navegador para o provedor configurado por vocÃª (OpenAI, Anthropic Claude, Google Gemini, Ollama local ou endpoint compatÃ­vel com OpenAI).
- **Seu Google Drive (opcional):** Envia transcriÃ§Ãµes em Markdown para `Meu Drive / Captions / <Projeto> / <Data> / reuniao.md`. O Captions solicita apenas o escopo limitado `drive.file`, enxergando exclusivamente os arquivos que ele mesmo cria.

## 3. Aviso sobre Credenciais Locais

As chaves de API de IA e o token do Google Drive ficam salvos localmente no perfil do seu navegador, sem criptografia, para permitir comunicaÃ§Ã£o direta sem servidor intermediÃ¡rio. Utilize a extensÃ£o em um perfil de navegador de sua confianÃ§a.

## 4. Contato

Para dÃºvidas de privacidade ou relatos de seguranÃ§a sobre o **captions_**, escreva para [contact@anace.dev](mailto:contact@anace.dev).

