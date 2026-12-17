---
'@mastra/server': patch
---

Fixed A2A `historyLength` being ignored by `message/send` (`SendMessage`) and `tasks/get` (`GetTask`). With `historyLength: 0` the returned task no longer includes its history, and with a positive value it includes at most that many of the most recent messages, the same as `tasks/list` already does. The stored task keeps its full history. Fixes [#33695](https://github.com/mastra-ai/mastra/issues/33695).
