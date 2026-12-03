---
'@openai/agents-extensions': patch
---

fix: drop reasoning items without text when converting history for AI SDK models, so handoffs from Responses agents no longer fail with "Unknown item type: reasoning"
