---
'@openai/agents-core': patch
---

fix: keep the MCP tools cache per instance for servers created without an explicit `name`, so servers whose default names collide (such as two `npx`-launched stdio servers, both named `stdio: npx`) no longer receive each other's tool lists
