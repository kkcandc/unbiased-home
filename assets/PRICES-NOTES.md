# Price verification notes — 2026-07-07

- OpenAI https://platform.openai.com/docs/pricing — 301 redirect to developers.openai.com/api/docs/pricing
- OpenAI https://developers.openai.com/api/docs/pricing — fetched OK (gpt-5.5, gpt-5.4, mini, nano recorded)
- Anthropic https://www.anthropic.com/pricing — 301 redirect to claude.com/pricing
- Anthropic https://claude.com/pricing — fetched but content truncated before API price table; NOT used for numbers
- Anthropic https://platform.claude.com/docs/en/about-claude/pricing — fetched OK (Fable 5, Opus 4.8, Sonnet 5 intro, Haiku 4.5 recorded)
- Google https://ai.google.dev/pricing — fetched OK (Gemini 3.1 Pro Preview, 3.5 Flash, 3 Flash Preview, 3.1 Flash-Lite recorded; Pro is context-tiered at 200k)
- xAI https://docs.x.ai/docs/models — fetched OK (grok-4.3, grok-build-0.1 recorded; grok-4.20 variants also listed at $1.25/$2.50)
- DeepSeek https://api-docs.deepseek.com/quick_start/pricing — fetched OK (v4-pro, v4-flash recorded; cache-hit input prices noted)

Ambiguous/omitted: gpt-5.5-pro and gpt-5.4-pro ($30/$180) omitted from JSON as specialty tiers; Gemini >200k-prompt tier noted, not a separate entry.
