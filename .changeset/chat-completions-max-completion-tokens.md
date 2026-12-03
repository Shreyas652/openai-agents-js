---
'@openai/agents-openai': patch
---

fix: send `max_completion_tokens` instead of the deprecated `max_tokens` when Chat Completions requests go to the official OpenAI API, so `maxTokens` works with reasoning models
