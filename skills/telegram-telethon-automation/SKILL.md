---
name: telegram-telethon-automation
description: >-
  Use when building or debugging Telegram automation, userbots, or bots in Python
  using Telethon or aiogram 3: event loop integration with desktop GUIs,
  FloodWait handling, session security, and message routing.
---

# Telegram Automation (`Telethon` & `aiogram`)

## Event Loop & Desktop GUI Integration
- Run the Telegram client in a dedicated background thread with its own `asyncio` event loop (`asyncio.new_event_loop()`), never on the Tkinter/CustomTkinter main UI thread.
- Bridge UI -> Telegram actions via `asyncio.run_coroutine_threadsafe(coro, tg_loop)` and Telegram -> UI updates via thread-safe `queue.Queue` or `root.after(...)`.

## Reliability & Rate Limits
- **Handle `FloodWaitError`:** Catch `telethon.errors.FloodWaitError` and sleep/reschedule for `e.seconds + 1` rather than crashing or immediately retrying.
- **Reconnect Safely:** Handle `ConnectionError` / `ServerError` with bounded backoff and clean shutdown (`await client.disconnect()`) on app exit.
- **Media & Temp Cleanup:** Stream large downloads safely and clean temporary files after processing.

## Session & Credential Security
- Store `api_id`, `api_hash`, bot tokens, and session strings in `keyring` or encrypted config (`cryptography.Fernet`) inside `%LOCALAPPDATA%` — never commit `.session` files or credentials to git.
- Gate destructive Telegram actions (mass messaging, deleting messages, joining groups) behind explicit user confirmation.
