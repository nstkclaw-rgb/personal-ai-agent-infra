# Personal AI Agent Infrastructure — Local LLM + Muse + Grok Build

Notes from building a personal AI agent setup in Japan, combining always-on local models with cloud agent tools.

## Setup

- **Local LLM server**: MacBook Pro 16" (M1 Max, 64GB RAM) in clamshell mode, serving open-weight models over an OpenAI-compatible API on my LAN
  - Main: Qwen4-35B-A3B (uncensored variant), MLX 4-bit via oMLX
  - Upper tier (switchable): Qwen3.8-Flash-Next via the Strata inference engine (Q2_0 pack for 64GB machines)
  - Consumer: Hermes Agent on another Mac (requires 64K+ context, tool calling)
- **Personal agent**: Meta's Muse, extended with community skills
  - X post/thread reading without a browser (muse-tan `custom.x_thread` + `x_post_fetch`)
  - FxTwitter API reader as a fallback route
  - Grok Build CLI 1.0.97 + `grok_x_search` skill, so Muse can search X in real time through Grok Build's `x_search`

## Why Grok

Local models are great for private, always-on work, but they can't see what's happening on X right now. Grok Build's `x_search` fills exactly that gap: reactions, discussion and breaking posts that no other tool in my stack can reach. I want to build a research workflow that routes questions between local models and Grok depending on whether they need real-time X data, and publish setup notes and pitfalls for the Japanese Muse / local-LLM community.

## Findings so far

- The standalone Grok Build CLI must stay on 1.x for `x_search`; the 2.x unified builds judge entitlement on the Cursor side and X search fails there
- `x_search` exposure appears to be account/plan dependent; verifying entitlement needs a probe search after sign-in
- Hermes Agent refuses contexts under 64K tokens unless the provider is declared as lmstudio with an explicit `context_length`

## Status

Actively building. I don't currently have a Grok subscription; applying to Grok for Builders to run this end to end with Ultra and report concrete findings back.
