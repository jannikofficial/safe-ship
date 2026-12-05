# Companion skills

`safe-ship` is the security layer. The skills below cover the rest of the ship cycle. Each is installed from the original author's repo under the author's license — install individually so you get the latest version and the author's own support.

If a link below is stale or you know a canonical source I missed, open a PR.

| Skill | Author | Install |
|---|---|---|
| Engineering skills | Matt Pocock | <https://github.com/mattpocock> — search for `claude-skills` or `ai-rules` in his repos |
| Apple-style design | Emil Kowalski | <https://github.com/emilkowalski> |
| Humanizer | blader | <https://github.com/blader> |
| Lemo-Opuscar | (unresolved) | Author/repo not identified — if you have the link, open a PR and I'll add it |
| Elephant-Goldfish | (unresolved) | Author/repo not identified |
| Agent reach | (unresolved) | Author/repo not identified |
| Claude Code setup | Anthropic | <https://docs.claude.com/en/docs/claude-code> |
| Playwright | Microsoft | `npm i -D @playwright/test` — or Playwright's own MCP: <https://github.com/microsoft/playwright-mcp> |
| Headroom | (unresolved) | Could refer to several things — open a PR with the correct source |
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
