# PDR — Project Decision Record

## Plan de implementación: python-telegram-bot-mcp

**Estado:** Propuesto
**Fecha:** 2026-03-16
**Autor:** kodex

---

### Objetivo

Crear un MCP server que exponga los métodos de `telegram.Bot` como MCP tools, habilitándolos incrementalmente por fases.

---

### Fase 0 — Scaffolding

**Entregable:** Proyecto funcional sin tools, MCP server que arranca y responde a `initialize`.

- [ ] Estructura de directorios:
  ```
  python-telegram-bot-mcp/
  ├── README.md
  ├── ADR.md
  ├── PDR.md
  ├── LICENSE
  ├── pyproject.toml
  ├── .env.example          # TELEGRAM_BOT_TOKEN=
  ├── .gitignore
  └── src/
      └── telegram_mcp/
          ├── __init__.py
          ├── __main__.py    # entry: python -m telegram_mcp
          ├── server.py      # FastMCP server setup
          ├── bot.py         # Bot singleton, lazy init
          ├── config.py      # env var loading
          └── tools/
              └── __init__.py
  ```
- [ ] `pyproject.toml` con dependencias: `python-telegram-bot>=22.6`, `mcp[cli]>=1.0`
- [ ] `.gitignore` para Python + `.env`
- [ ] `.env.example` documentando `TELEGRAM_BOT_TOKEN`
- [ ] Verificar que `python -m telegram_mcp` arranca el server MCP via stdio

**Criterio de éxito:** `mcp dev` o Claude Code conecta al server y recibe capabilities.

---

### Fase 1 — Core messaging

**Entregable:** El agente puede enviar, editar, borrar y reenviar mensajes de texto.

- [ ] `tools/info.py` → tool `get_me`
- [ ] `tools/messaging.py` → tools:
  - `send_message(chat_id, text, parse_mode?, reply_to_message_id?, disable_notification?)`
  - `edit_message_text(chat_id, message_id, text, parse_mode?)`
  - `delete_message(chat_id, message_id)`
  - `forward_message(chat_id, from_chat_id, message_id)`
  - `copy_message(chat_id, from_chat_id, message_id)`
- [ ] Configurar en `~/.claude.json` como MCP server
- [ ] Test manual: enviar mensaje a chat conocido desde Claude Code

**Criterio de éxito:** Claude Code envía un mensaje a un chat de Telegram y recibe confirmación con `message_id`.

---

### Fase 2 — Media e interactivos

**Entregable:** Envío de fotos, documentos, audio, video, polls, ubicación.

- [ ] `tools/media.py` → tools:
  - `send_photo(chat_id, photo, caption?)`
  - `send_document(chat_id, document, caption?)`
  - `send_audio(chat_id, audio, caption?)`
  - `send_video(chat_id, video, caption?)`
  - `send_voice(chat_id, voice)`
  - `send_animation(chat_id, animation)`
  - `send_media_group(chat_id, media)` — media como JSON array
- [ ] `tools/interactive.py` → tools:
  - `send_poll(chat_id, question, options)`
  - `send_dice(chat_id, emoji?)`
  - `send_location(chat_id, latitude, longitude)`
  - `send_venue(chat_id, latitude, longitude, title, address)`
  - `send_contact(chat_id, phone_number, first_name)`
  - `send_sticker(chat_id, sticker)`

**Criterio de éxito:** Claude Code puede enviar una foto y un poll a un chat.

**Decisión pendiente:** Cómo manejar archivos — ¿URL, file_id, o path local? Probablemente URL y file_id primero, path local requiere acceso al filesystem del host.

---

### Fase 3 — Gestión de chats

**Entregable:** Consultar info de chats, gestionar miembros, acciones de chat.

- [ ] `tools/chat_management.py`
- [ ] `tools/chat_actions.py`
- [ ] Detalles en ADR-002

---

### Fase 4 — Inline y comandos del bot

- [ ] `tools/inline.py`
- [ ] `tools/commands.py`
- [ ] Detalles en ADR-002

---

### Fase 5 — Webhooks y archivos

- [ ] `tools/webhooks.py`
- [ ] `tools/files.py`
- [ ] Detalles en ADR-002

---

### Fase 6 — Payments y foros

- [ ] `tools/payments.py`
- [ ] `tools/forum.py`
- [ ] Detalles en ADR-002

---

### Decisiones técnicas pendientes

| Decisión | Opciones | Notas |
|---|---|---|
| SDK de MCP | `mcp` (Anthropic oficial) vs `fastmcp` | Evaluar API ergonomics al iniciar fase 0 |
| Manejo de archivos en media | URL / file_id / path local | URL y file_id son seguros; path local implica acceso fs |
| Respuesta de tools | JSON completo del response vs resumen | JSON completo es más fiel al 1:1, pero puede ser verboso |
| Polling / Webhooks | ¿El MCP server necesita recibir updates? | Inicialmente no — solo envía. Recibir updates es fase futura |
| Tipos complejos | JSON string vs parámetros planos | `InlineKeyboardMarkup` y similares como JSON string |

---

### Convenciones

- **Naming:** tools MCP = métodos `telegram.Bot` en snake_case, sin prefijo
- **Errores:** Capturar `telegram.error.TelegramError` y devolver error MCP con mensaje descriptivo
- **Logs:** `logging` estándar de Python, nivel configurable via env var `LOG_LEVEL`
- **No persistencia:** El server no almacena estado entre llamadas — cada tool es stateless
- **No handlers:** Este MCP server NO usa `Application` ni handlers de python-telegram-bot. Usa `telegram.Bot` directamente para llamadas individuales a la API. La recepción de updates (polling/webhook) es una funcionalidad futura separada.
