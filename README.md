# python-telegram-bot-mcp

> **Built on top of [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot)** (v22.6, LGPL-3.0) — the most widely used Python wrapper for the [Telegram Bot API](https://core.telegram.org/bots/api).

MCP (Model Context Protocol) server that exposes Telegram Bot API commands as MCP tools, providing a 1:1 interface between `python-telegram-bot` methods and MCP tool calls.

## Goal

Map every `telegram.Bot` method to an equivalent MCP tool, enabling AI agents to interact with Telegram bots through the standard MCP protocol. Commands are enabled incrementally as the project matures.

## Status

**Planning phase** — see [ADR.md](ADR.md) and [PDR.md](PDR.md) for architecture and implementation plans.

## License

MIT — see [LICENSE](LICENSE)

This project depends on `python-telegram-bot` which is licensed under LGPL-3.0. This MCP server is an independent interface layer and does not modify the underlying library.
