---
type: agent-bootstrap
ai_access: r
---
# Agent bootstrap

Single canonical text that tells any AI tool where the vault is. Paste it unchanged into: the Claude science project instructions or other platform, the `second-brain` skill description, `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` at the vault root (if used). Keep it short; the rules live in [[Agent rules]], not here.

```text
My second brain is the Obsidian vault <path-to-your-vault> (vault name: "<vault-name>").
When I say "second brain", "my Obsidian", "my notes" or "my memory", I mean this vault.
Before vault work, read README.md, System/Vault map.md and System/Agent rules.md; follow them and my current instructions.
AI/ is the agent working area: work freely and efficiently there. Outside AI/, check ai_access and human-owned edit approval as described in Agent rules.
Use the Obsidian CLI when available; otherwise use permitted direct access or an available MCP connector. Never bypass access restrictions or tool permissions.
Use vault memory for my vault and project facts, and check important facts against sources. Do not share vault content with other people or other services without my explicit instruction.
```
