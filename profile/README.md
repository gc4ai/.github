<div align="center">

# gc4.ai

### Frontier AI inference, paid for with gift cards.

A single, OpenAI-compatible API to frontier and open-source models.
Fund a prepaid balance with a gift card and start building.

[**Website**](https://gc4.ai) · [**API Reference**](https://gc4.ai/docs) · [**For Developers**](https://gc4.ai/developers)

</div>

---

## What is gc4.ai?

gc4.ai is a unified inference API for frontier and open-source language models, billed from a
prepaid balance you fund with a gift card. The surface is **OpenAI-compatible**, so the tools you
already use work unchanged — point your base URL at `https://gc4.ai/v1` and go.

- **OpenAI-compatible** — `/v1/chat/completions`, `/v1/completions`, `/v1/models`. Drop-in for the OpenAI SDKs.
- **Frontier + open models** — Anthropic, Google, OpenAI (gpt-oss), Meta, Qwen, DeepSeek, and more, through one endpoint.
- **Prepaid** — fund your balance with a gift card; pay only for what you use.
- **Streaming** — Server-Sent Events with token-usage accounting.

## Quick start

Use any OpenAI-compatible client — just change the base URL:

```bash
curl https://gc4.ai/v1/chat/completions \
  -H "Authorization: Bearer $GC4AI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "google/gemini-2.5-flash",
    "messages": [{ "role": "user", "content": "Hello!" }]
  }'
```

Prefer a typed client? Grab one of the SDKs below.

## SDKs &amp; tooling

Every SDK is generated from one **OpenAPI 3.1 contract**, so they stay in lockstep with the live API.

| Repository | What it is |
| --- | --- |
| [**typescript-sdk**](https://github.com/gc4ai/typescript-sdk) | Type-safe TypeScript SDK + MCP server, with typed SSE streaming. |
| [**python-sdk**](https://github.com/gc4ai/python-sdk) | Python SDK for the gc4.ai API. |
| [**openapi**](https://github.com/gc4ai/openapi) | The OpenAPI 3.1 contract — the source of truth behind every SDK. |

---

<div align="center">
<sub>Built by PRVN Labs, LLC · <a href="https://gc4.ai">gc4.ai</a></sub>
</div>
