---
title: "LLM API Key - Choosing a Free Provider"
date: "2026-08-11"
description: "Selecting one free LLM API for FalconUp and the Spotify project, and creating Groq API keys"
---

need llm api for 1. falconup and 2. spotify

both projects use the LLM as constrained, background reworder/tagger with a validator and a deterministic fallback, never a chatbot

→ Use the same one free LLM for both

- Structured/constrained text output (both need JSON-ish or tightly-scoped text)
- Low volume (personal apps, batch/background — any free tier's rate limits are irrelevant)
- Text-only (neither needs image/audio, so the multimodal models are wasted)
- Errors are caught — this is the big one. Both have a validator + deterministic fallback, so an occasional weak LLM output gets rejected, not shipped. That means you do not need a frontier model. A mid-tier free model is plenty for both.

The tiebreaker isn't capability (both tasks are easy and validated) — it's data training. FalconUp involves portfolio/financial reasoning, so you don't want a provider that trains on your prompts.

That rules Google Gemini's free tier slightly down (it trains on free-tier prompts outside the EU) despite being otherwise excellent.

Claude's recommendation: **Groq**

- No credit card, no training on your data, OpenAI-compatible endpoint.
- Llama 3.3 70B is more than enough for constrained rewording/tagging.
- 1,000 requests/day dwarfs what two personal apps generate.

Cerebras and OpenRouter's no-training routes are fine alternatives;

local Ollama is the maximally-private option if you'd rather nothing leave your Mac.

use the OpenAI SDK with a base_url swap in both projects

(Groq is OpenAI-compatible)

Same pattern, same code shape,

one env var per project (GROQ_API_KEY).

Bonus !!  that pattern lets you add a second free provider as automatic failover later with ~10 lines, if a rate limit ever bites.

---

# steps !!

1. go to [`https://console.groq.com/home`](https://console.groq.com/home)

2. create an account / sign in

    → i signed in with google on my personal account

3. create API key

    [`https://console.groq.com/keys`](https://console.groq.com/keys)

    COPY IT AND SAVE IT SOMEWHERE ; it will disappear immediately

one key per project (`spotify`, `falconup`), each saved as `GROQ_API_KEY` in that project's env

![Groq console API keys page](/blog-images/llm-api-key/image.png)
