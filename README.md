# safe-ship

A Claude skill that runs a pre-ship security review on web apps and auto-fixes the common holes.

It covers the stuff that breaks when a real user shows up: scripts in usernames, changing an id in the URL to see someone else's data, `/admin` being reachable, API keys in `src/`, promoting yourself to admin at signup, editing the price before checkout, faking payment, redeeming more than you paid for, ordering `-1` items, brute-forcing a 6-digit email code, SQL injection, `.env` and `.git` served over HTTP, uploading anything that isn't actually a photo, double-tapping the pay button, 40-letter names, images the app can't decode, phone numbers with two dashes, two tabs open at once, delete + re-signup, negative ages, birthdays in the future, share links to signed-out friends, apartments in addresses, and clicking a button before the page has hydrated.

## Install

### Option A — drop it into your Claude config

```bash
mkdir -p ~/.claude/skills/safe-ship
curl -fsSL https://raw.githubusercontent.com/jannikofficial/safe-ship/main/SKILL.md \
  -o ~/.claude/skills/safe-ship/SKILL.md
```

Claude Code picks it up next session.

### Option B — project-local

```bash
mkdir -p .claude/skills/safe-ship
cp SKILL.md .claude/skills/safe-ship/SKILL.md
```

Checks in with the repo, runs for everyone on the project.

## Use

Say any of these to Claude and the skill triggers automatically:

- "review this for security"
- "is this safe to ship"
- "audit my app"
- "harden this before deploy"

Or invoke it directly:

```
/safe-ship
```

## Companion skills

`safe-ship` is the security layer. It's designed to sit next to skills that cover other parts of shipping — engineering craft, design, copy, testing. See [INSTALL.md](INSTALL.md) for recommended companions (each installed from the original author's repo, under their own license).

## License

MIT — see [LICENSE](LICENSE).

## Contributors

See [CONTRIBUTORS.md](CONTRIBUTORS.md).
