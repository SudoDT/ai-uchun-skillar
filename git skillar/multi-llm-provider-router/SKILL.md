---
name: multi-llm-provider-router
description: >-
  Use when designing, debugging, or extending multi-provider LLM routers (OpenAI,
  Gemini, Claude, Groq, Cerebras, OpenRouter, DeepSeek, Ollama, FreeLLMAPI) with
  fallback chains, circuit breakers, rate-limit cooldowns, deadlines, and secret redaction.
---

# Multi-LLM Provider Router Patterns

## Provider Normalization & Routing
1. **Canonical Adapter Kinds:** Normalize providers into clean transport adapters (`openai`-compatible `/v1/chat/completions`, `gemini` `generateContent`, `claude` `/v1/messages`, `ollama` `/api/chat`). Normalize base URLs safely (append `/v1` when missing without duplicating `/v1/v1`).
2. **Task-Aware Selection:** Route requests by task profile (`command`, `chat`, `long`, `vision`, `code`, `translate`) using explicit capability flags (`vision`, `json_mode`, `long_ctx`, `local`, `quality`, `speed`).
3. **Structured Error Taxonomy:** Classify failures distinctly into `auth`, `rate`, `quota`, `server`, `network`, `model`, `bad_request`, `filtered`, and `empty` so the router knows whether to retry with another model, cool down the key, or fail fast.

## Resilience & Security
- **Circuit Breaker + Cooldown:** Put failing keys on exponential or `Retry-After` cooldown; allow a single probe request after cooldown before restoring full priority.
- **Global Deadline:** Enforce a total request deadline across fallback attempts so voice/UI loops never freeze if multiple providers fail sequentially.
- **Zero Secret Leakage:** Never hardcode API keys, never log Authorization/x-api-key headers, and redact key substrings from exception messages and tracebacks.
- **Key Storage:** Prefer OS credential stores (`keyring` / Windows Credential Manager) or encrypted storage over plaintext files.
