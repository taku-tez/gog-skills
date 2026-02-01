---
name: gog-skills
description: Google Workspace automation for AI agents — practical workflows for Gmail, Calendar, Drive, Sheets, and more
homepage: https://github.com/steipete/gogcli
metadata:
  clawdbot:
    emoji: "📧"
  openclaw:
    category: productivity
    tags: [google, gmail, calendar, drive, sheets, automation, workflow]
---

# gog-skills — Google Workspace Automation

Practical workflows and automation patterns using `gog` (gogcli) for AI agents.

---

## 🚀 Quick Start (5 minutes)

```bash
# 1. Install gogcli
brew install steipete/tap/gogcli

# 2. Add your Google OAuth credentials (download from Google Cloud Console)
gog auth credentials ~/Downloads/client_secret_....json

# 3. Authenticate your account
gog auth add you@gmail.com

# 4. Set default account
export GOG_ACCOUNT=you@gmail.com

# 5. Test it works!
gog gmail search 'is:unread' --max 5
gog calendar events primary --today
```

**That's it!** You're ready to automate Google Workspace.

---

## Prerequisites

```bash
# Install
brew install steipete/tap/gogcli

# Authenticate
gog auth credentials ~/Downloads/client_secret_....json
gog auth add you@gmail.com
export GOG_ACCOUNT=you@gmail.com
```

### Authentication Management

```bash
# Check authentication status
gog auth status

# Refresh tokens (if expired)
gog auth refresh

# List authenticated accounts
gog auth list

# Remove account
gog auth remove you@gmail.com
```

---

## 🤖 Agent Guidelines

### Destructive Operation Confirmation

**Always confirm with the user before:**
- 📧 Sending emails (`gog gmail send`)
- 📅 Creating/modifying/deleting calendar events
- 🗑️ Deleting emails or threads
- ✏️ Modifying labels or thread states

**Recommended two-step workflow:**
1. **Draft first:** Create draft or show preview
2. **Confirm:** Get user approval
3. **Execute:** Send/create/delete

**Example agent dialogue:**
```
User: "Send an email to John about the meeting"
Agent: "I'll draft the email first:

To: john@example.com
Subject: Meeting Follow-up
Body: ...

Should I send this? [Yes/No]"
```

---

## ⚠️ Command Safety Levels

### 🟢 READ (Safe - No confirmation needed)

| Command | Description |
|---------|-------------|
| `gog gmail search` | Search emails |
| `gog gmail thread get` | Read thread |
| `gog calendar events` | List events |
| `gog calendar freebusy` | Check availability |
| `gog drive list` | List files |
| `gog drive search` | Search files |
| `gog tasks list` | List tasks |
| `gog sheets get` | Read spreadsheet |
| `gog auth status` | Check auth status |

### 🟡 CREATE (Confirm before executing)

| Command | Description |
|---------|-------------|
| `gog gmail send` | Send email |
| `gog gmail drafts create` | Create draft |
| `gog calendar create` | Create event |
| `gog tasks add` | Add task |
| `gog drive upload` | Upload file |
| `gog sheets append` | Add rows |

### 🔴 DELETE/MODIFY (Always confirm with details)

| Command | Description |
|---------|-------------|
| `gog gmail delete` | Delete email |
| `gog gmail thread modify` | Modify thread labels |
| `gog calendar delete` | Delete event |
| `gog calendar update` | Update event |
| `gog tasks done` | Complete task |
| `gog drive delete` | Delete file |
| `gog sheets update` | Overwrite cells |

---

## 📋 Quick Reference

### Common Search Queries

| Use Case | Gmail Query |
|----------|-------------|
| Unread from VIPs | `is:unread from:(boss OR client)` |
| Has attachments | `has:attachment larger:1M` |
| Needs follow-up | `is:starred is:unread older_than:3d` |
| Sent last week | `from:me newer_than:7d` |
| In thread | `rfc822msgid:<message-id>` |

### Date Formats

```bash
# Calendar (ISO 8601 with timezone)
--from "2026-01-20T10:00:00+09:00"
--from "2026-01-20T01:00:00Z"

# Gmail search
newer_than:1d
older_than:7d
after:2026/01/01
before:2026/01/31
```

### Output Parsing

```bash
# Pretty print
gog calendar events primary --today --json | jq '.'

# Extract specific field
gog gmail search 'is:unread' --json | jq -r '.threads[].messages[0].subject'

# Count results
gog drive search 'report' --json | jq '.files | length'

# Filter and transform
gog calendar events primary --week --json | jq '[.events[] | select(.attendees != null) | .summary]'
```

---

## 📦 Response Schemas

### Gmail Search Response

```json
{
  "threads": [
    {
      "id": "18d5a3b2c4e5f6a7",
      "messages": [
        {
          "id": "18d5a3b2c4e5f6a8",
          "threadId": "18d5a3b2c4e5f6a7",
          "from": "sender@example.com",
          "to": "you@gmail.com",
          "subject": "Meeting Tomorrow",
          "date": "2026-01-20T10:30:00Z",
          "snippet": "Hi, just wanted to confirm...",
          "body": "Full email body...",
          "attachments": [
            {
              "filename": "agenda.pdf",
              "mimeType": "application/pdf",
              "size": 102400
            }
          ],
          "labels": ["INBOX", "UNREAD", "IMPORTANT"]
        }
      ]
    }
  ],
  "resultCount": 1
}
```

### Calendar Events Response

```json
{
  "events": [
    {
      "id": "abc123xyz",
      "summary": "Team Standup",
      "description": "Daily sync meeting",
      "location": "Zoom",
      "start": "2026-01-20T10:00:00Z",
      "end": "2026-01-20T10:30:00Z",
      "startLocal": "2026-01-20T19:00:00+09:00",
      "endLocal": "2026-01-20T19:30:00+09:00",
      "status": "confirmed",
      "creator": "organizer@example.com",
      "attendees": [
        {
          "email": "colleague@example.com",
          "responseStatus": "accepted"
        }
      ],
      "recurrence": ["RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR"],
      "htmlLink": "https://calendar.google.com/event?eid=..."
    }
  ],
  "calendar": "primary"
}
```

---

## ❌ Error Handling

### Common Errors and Solutions

```bash
# Error: "Token expired"
gog auth refresh
# or re-authenticate
gog auth add you@gmail.com

# Error: "Rate limit exceeded"
# Wait and retry with exponential backoff
sleep 60 && gog gmail search '...'

# Error: "Not found" (404)
# Check if the resource exists
gog gmail thread get THREAD_ID 2>/dev/null || echo "Thread not found"

# Error: "Permission denied"
# Verify OAuth scopes
gog auth status
# Re-authenticate with required scopes
gog auth add you@gmail.com --scopes gmail,calendar,drive
```

### Robust Script Pattern

```bash
#!/bin/bash
set -e

# Check auth before operations
if ! gog auth status &>/dev/null; then
  echo "Authentication required. Run: gog auth add"
  exit 1
fi

# Retry with backoff
retry_with_backoff() {
  local max_attempts=3
  local delay=5
  local attempt=1
  
  while [ $attempt -le $max_attempts ]; do
    if "$@"; then
      return 0
    fi
    echo "Attempt $attempt failed. Retrying in ${delay}s..."
    sleep $delay
    delay=$((delay * 2))
    attempt=$((attempt + 1))
  done
  return 1
}

retry_with_backoff gog gmail search 'is:unread' --json
```

---

## ⚡ Rate Limits

| Service | Limit | Notes |
|---------|-------|-------|
| Gmail | 250 quota units/user/sec | Search=5, Get=5, Send=100 units |
| Calendar | 1,000,000 queries/day | Per project |
| Drive | 12,000 queries/min | Per project |
| Sheets | 300 read/min, 300 write/min | Per project per user |

**Best practices:**
- Batch operations when possible
- Cache frequently accessed data
- Use exponential backoff on 429 errors

---

## 🖥️ Platform Compatibility

### Date Command Differences

```bash
# Linux (GNU date)
date -d "last monday" +%Y-%m-%d
date -d "+1 hour" +%Y-%m-%dT%H:%M:%S%z

# macOS (BSD date)  
date -v-monday +%Y-%m-%d
date -v+1H +%Y-%m-%dT%H:%M:%S%z

# Cross-platform (using gdate on macOS)
# Install: brew install coreutils
gdate -d "last monday" +%Y-%m-%d
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `GOG_ACCOUNT` | Default account email |
| `GOG_JSON` | Always output JSON |
| `GOG_TIMEZONE` | Timezone (e.g., `Asia/Tokyo`) |
| `GOG_ENABLE_COMMANDS` | Allowlist for sandboxing |

---

## Further Reading

- **[WORKFLOWS.md](./WORKFLOWS.md)** — Daily workflows, email automation, calendar intelligence, and integration patterns
- **[gogcli documentation](https://github.com/steipete/gogcli)** — Official CLI documentation
