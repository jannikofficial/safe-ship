# Companion skills

`safe-ship` is the security layer. The skills below cover the rest of the ship cycle. Each is installed from the original author's repo under the author's license — install individually so you get the latest version and the author's own support.

If a link below is stale or you know a canonical source I missed, open a PR.

| Skill | Author | Install |
|---|---|---|
| Engineering skills | Matt Pocock | <https://github.com/mattpocock> — search for `claude-skills` or `ai-rules` in his repos |
| Apple-style design | Emil Kowalski | <https://github.com/emilkowalski> |
| Humanizer | blader | <https://github.com/blader> |
| Lemo-Opuscar | Lemomo | <https://github.com/lemomo-ai/lemo-opuscar> — Claude Code skill for making short films in code with Opus 5.5 (MIT · CC BY 4.0). Install via `claude plugin marketplace add lemomo-ai/lemo-opuscar` then `claude plugin install lemo-opuscar@lemolab`. |
| Elephant-Goldfish | Google | <https://github.com/google/elephant-goldfish-model> — adversarial review pattern for coding agents (Apache-2.0). Install via `claude plugin marketplace add google/elephant-goldfish-model` then `claude plugin install egm@egm`. |
| Agent Reach | Panniantong | <https://github.com/Panniantong/Agent-Reach> — lets agents read YouTube, X, Reddit, GitHub etc. without API keys. English-language fork (MIT) at <https://github.com/Stephen-Garner/steves-agent-reach>. |
| Claude Code setup | Anthropic | <https://docs.claude.com/en/docs/claude-code> |
| Playwright | Microsoft | `npm i -D @playwright/test` — or Playwright's own MCP: <https://github.com/microsoft/playwright-mcp> |
| Headroom | chopratejas / roman-ryzenadvanced | Token-reduction for coding agents. Upstream library/proxy: <https://github.com/chopratejas/headroom>. Portable skill form (CLAUDE.md rules only): <https://github.com/roman-ryzenadvanced/headroom-skill>. |
| Marketing | Corey Haines | <https://github.com/coreyhaines31> |

## Why individual install, not bundle

Most of these skills live in their authors' repos without a redistribution license (or under one that doesn't permit rehosting). Linking to the source keeps attribution correct, gets you the latest version, and sends traffic to the people who did the work. If an author explicitly licenses their skill for redistribution and wants it mirrored here, open a PR.

## General install pattern

Most Claude skills install the same way:

```bash
# user-global
mkdir -p ~/.claude/skills/<skill-name>
# then copy SKILL.md (and any assets) from the author's repo
```

Or project-local under `.claude/skills/<skill-name>/`.
