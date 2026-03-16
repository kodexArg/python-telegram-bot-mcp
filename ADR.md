# ADR — Architecture Decision Record

## ADR-001: python-telegram-bot como interfaz MCP

**Estado:** Propuesto
**Fecha:** 2026-03-16
**Autor:** kodex

---

### Contexto

Los MCP servers existentes para Telegram (sparfenyuk/mcp-telegram, chigwell/telegram-mcp, etc.) usan **MTProto via Telethon** — es decir, actúan como cliente de usuario, no como bot. Esto requiere autenticación con número de teléfono, sesiones persistentes y expone la cuenta personal del usuario.

Queremos un MCP server que opere exclusivamente como **Telegram Bot**, usando la Bot API oficial a través de `python-telegram-bot` (v22.6, 28.9k stars, la librería Python más madura para bots de Telegram).

### Decisión

Construir un MCP server en Python que:

1. **Envuelva `telegram.Bot`** — cada método del Bot se mapea 1:1 a un MCP tool
2. **Use la Bot API** (no MTProto) — autenticación solo con bot token via @BotFather
3. **Transporte stdio** — para integración directa con Claude Code y otros clientes MCP
4. **Habilitación incremental** — los tools se activan por fases, no todos de golpe

### Arquitectura

```
┌─────────────┐     stdio/JSON-RPC      ┌──────────────────┐     HTTPS      ┌──────────────┐
│ Claude Code │ ◄──────────────────────► │  MCP Server      │ ◄────────────► │ Telegram API │
│ (MCP Client)│                          │  (python-tg-bot) │                │ api.telegram │
└─────────────┘                          └──────────────────┘                └──────────────┘
```

**Componentes:**

| Componente | Responsabilidad |
|---|---|
| `server.py` | Entry point, configura MCP server (FastMCP o mcp sdk) |
| `tools/` | Un módulo por categoría de tools (messaging, chat, media, etc.) |
| `bot.py` | Singleton de `telegram.Bot`, inicializado con token |
| `config.py` | Carga de token desde env var `TELEGRAM_BOT_TOKEN` |

### Dependencias

| Paquete | Versión | Propósito |
|---|---|---|
| `python-telegram-bot` | >=22.6 | Wrapper de Telegram Bot API |
| `mcp` | >=1.0 | SDK oficial de MCP (Anthropic) |
| Python | >=3.10 | Requerido por python-telegram-bot |

### Alternativas descartadas

| Alternativa | Razón de descarte |
|---|---|
| Telethon (MTProto) | Expone cuenta personal, requiere phone auth, no es bot-first |
| Bot API HTTP directo | Reimplementar lo que python-telegram-bot ya resuelve |
| Node.js (telegraf/grammY) | El usuario prefiere Python; python-telegram-bot es más maduro |
| Habilitar todos los tools de golpe | Riesgo de superficie de ataque grande sin testing |

### Consecuencias

- **Positivas:** Autenticación simple (token), sin sesiones de usuario, scope limitado a lo que el bot puede hacer, librería madura y bien documentada
- **Negativas:** Limitado a lo que la Bot API permite (no puede leer mensajes de otros usuarios en chats privados, no puede listar chats arbitrarios)
- **Riesgos:** El token del bot debe protegerse como credencial sensible (env var, nunca en código)

### Seguridad

- Token via `TELEGRAM_BOT_TOKEN` env var exclusivamente
- No almacenar mensajes ni media en disco
- Validar `chat_id` como parámetro obligatorio en tools que lo requieran
- Rate limiting delegado a la propia Bot API de Telegram

---

## ADR-002: Estrategia de mapeo Bot → MCP Tools

### Contexto

`telegram.Bot` expone ~80+ métodos. Mapearlos todos de golpe es inviable y riesgoso.

### Decisión

Organizar los tools en **categorías** y habilitarlos por fases:

| Categoría | Métodos | Fase |
|---|---|---|
| **info** | `get_me` | 1 |
| **messaging** | `send_message`, `edit_message_text`, `delete_message`, `forward_message`, `copy_message` | 1 |
| **media** | `send_photo`, `send_document`, `send_audio`, `send_video`, `send_voice`, `send_animation`, `send_media_group` | 2 |
| **interactive** | `send_poll`, `send_dice`, `send_location`, `send_venue`, `send_contact`, `send_sticker` | 2 |
| **chat_management** | `get_chat`, `get_chat_member`, `get_chat_administrators`, `ban_chat_member`, `unban_chat_member`, `set_chat_title`, `set_chat_description`, `set_chat_photo` | 3 |
| **chat_actions** | `send_chat_action`, `pin_chat_message`, `unpin_chat_message`, `leave_chat` | 3 |
| **inline** | `answer_inline_query`, `answer_callback_query` | 4 |
| **commands** | `set_my_commands`, `get_my_commands`, `delete_my_commands` | 4 |
| **webhooks** | `set_webhook`, `delete_webhook`, `get_webhook_info` | 5 |
| **files** | `get_file` | 5 |
| **payments** | `send_invoice`, `answer_shipping_query`, `answer_pre_checkout_query` | 6 |
| **forum** | `create_forum_topic`, `edit_forum_topic`, `delete_forum_topic` | 6 |

### Convención de nombres MCP

Cada tool MCP se nombra exactamente como el método de `telegram.Bot` en snake_case:

- `telegram.Bot.send_message()` → MCP tool `send_message`
- `telegram.Bot.get_me()` → MCP tool `get_me`

Los parámetros MCP replican los parámetros del método Python (tipos primitivos: str, int, float, bool). Objetos complejos como `InlineKeyboardMarkup` se reciben como JSON string y se deserializan internamente.

### Consecuencias

- El usuario puede consultar la [documentación de python-telegram-bot](https://docs.python-telegram-bot.org/en/stable/telegram.bot.html) directamente como referencia de los tools MCP
- Agregar un nuevo tool es mecánico: definir tool → llamar método → devolver resultado
