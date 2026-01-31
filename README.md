# gog-skills

> Google Workspace CLI skill for AI agents (OpenClaw, Clawdbot, Claude Code, etc.)

A skill that enables AI agents to interact with Google Workspace services using [gogcli](https://github.com/steipete/gogcli).

## Supported Services

- 📧 **Gmail** — Search, send, manage labels and drafts
- 📅 **Calendar** — Events, invitations, free/busy check
- 📁 **Drive** — Upload, download, share files
- 📝 **Docs** — Create, export documents
- 📊 **Sheets** — Read, write, append data
- ✅ **Tasks** — Manage task lists and tasks
- 👥 **Contacts** — Search and manage contacts
- 💬 **Chat** — Spaces and messages (Workspace only)

## Installation

### For OpenClaw/Clawdbot

Add to your skills directory:

```bash
cd ~/.openclaw/skills  # or your skills directory
git clone https://github.com/taku-tez/gog-skills.git
```

Or add to your config:

```yaml
skills:
  - path: https://github.com/taku-tez/gog-skills
```

### Prerequisites

1. Install gogcli:
   ```bash
   brew install steipete/tap/gogcli
   ```

2. Set up OAuth credentials (see [SKILL.md](./SKILL.md) for details)

3. Authorize your account:
   ```bash
   gog auth add you@gmail.com
   export GOG_ACCOUNT=you@gmail.com
   ```

## Quick Examples

```bash
# Check today's calendar
gog calendar events primary --today

# Search unread emails
gog gmail search 'is:unread' --max 10

# Upload a file to Drive
gog drive upload ./report.pdf

# Send an email
gog gmail send --to team@example.com --subject "Update" --body "Here's the update"
```

## Documentation

See [SKILL.md](./SKILL.md) for complete documentation and examples.

## Related

- [gogcli](https://github.com/steipete/gogcli) — The underlying CLI tool
- [OpenClaw](https://github.com/openclaw/openclaw) — AI agent framework

## License

MIT
