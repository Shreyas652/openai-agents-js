---
'@openai/agents-extensions': patch
---

fix: report provider-executed AI SDK tool calls (such as OpenAI web search through `aisdk(openai(...))`) as hosted tool calls with their results, instead of function calls that fail with "Tool web_search not found", and replay them to the same model on later turns
