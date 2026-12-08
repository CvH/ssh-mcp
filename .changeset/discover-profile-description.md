---
"ssh-mcp": minor
---

Add an optional single-line `description` to `[[profiles]]`. Clients can read the note in `list-connections`, `ssh://connections`, and `ssh://connections/{profile}`. After a config reload, the next discovery call shows the updated note without reconnecting.
