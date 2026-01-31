---
name: gog-skills
description: Google Workspace CLI (gogcli) for Gmail, Calendar, Drive, Docs, Sheets, Tasks, Contacts, and Chat operations
homepage: https://github.com/steipete/gogcli
metadata:
  clawdbot:
    emoji: "📧"
  openclaw:
    category: productivity
    tags: [google, gmail, calendar, drive, sheets, docs, tasks, workspace]
---

# gog-skills — Google Workspace CLI

Use `gog` (gogcli) to interact with Google Workspace services: Gmail, Calendar, Drive, Docs, Sheets, Tasks, Contacts, and Chat.

## Prerequisites

### Installation

```bash
# Homebrew (recommended)
brew install steipete/tap/gogcli

# Or build from source
git clone https://github.com/steipete/gogcli.git && cd gogcli && make
```

### Authentication Setup

1. Create OAuth credentials in [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
2. Enable required APIs (Gmail, Calendar, Drive, Sheets, Tasks, People, Chat)
3. Create Desktop app OAuth client and download JSON

```bash
# Store OAuth credentials
gog auth credentials ~/Downloads/client_secret_....json

# Authorize account (opens browser)
gog auth add you@gmail.com

# Set default account
export GOG_ACCOUNT=you@gmail.com
```

## Output Formats

- Default: Human-readable table
- `--json`: JSON output (recommended for parsing)
- `--plain`: TSV output (pipe-friendly)

**Always use `--json` when parsing output programmatically.**

---

## Gmail

### Search & Read

```bash
# Recent emails (last 7 days)
gog gmail search 'newer_than:7d' --max 10

# Unread emails
gog gmail search 'is:unread' --max 20

# From specific sender
gog gmail search 'from:boss@company.com'

# Thread details
gog gmail thread get <threadId>

# Download attachments
gog gmail thread get <threadId> --download --out-dir ./attachments
```

### Send Email

```bash
# Simple send
gog gmail send --to recipient@example.com --subject "Subject" --body "Body text"

# HTML email
gog gmail send --to recipient@example.com --subject "Subject" \
  --body "Plain text" --body-html "<p>HTML content</p>"

# With CC/BCC
gog gmail send --to a@example.com --cc b@example.com --bcc c@example.com \
  --subject "Subject" --body "Body"

# From file
gog gmail send --to recipient@example.com --subject "Subject" --body-file ./message.txt
```

### Labels & Drafts

```bash
# List labels
gog gmail labels list

# Create label
gog gmail labels create "My Label"

# Modify thread labels
gog gmail thread modify <threadId> --add "STARRED" --remove "INBOX"

# List drafts
gog gmail drafts list

# Create draft
gog gmail drafts create --to recipient@example.com --subject "Draft" --body "Content"

# Send draft
gog gmail drafts send <draftId>
```

---

## Calendar

### View Events

```bash
# Today's events
gog calendar events primary --today

# Tomorrow
gog calendar events primary --tomorrow

# This week
gog calendar events primary --week

# Next N days
gog calendar events primary --days 7

# Date range
gog calendar events primary --from 2026-01-01 --to 2026-01-31

# Search events
gog calendar search "meeting" --days 30
```

### Create Events

```bash
# Basic event
gog calendar create primary \
  --summary "Meeting" \
  --from 2026-01-15T10:00:00+09:00 \
  --to 2026-01-15T11:00:00+09:00

# With attendees and location
gog calendar create primary \
  --summary "Team Sync" \
  --from 2026-01-15T14:00:00+09:00 \
  --to 2026-01-15T15:00:00+09:00 \
  --attendees "alice@example.com,bob@example.com" \
  --location "Meeting Room A"

# Recurring event
gog calendar create primary \
  --summary "Weekly Standup" \
  --from 2026-01-15T10:00:00+09:00 \
  --to 2026-01-15T10:30:00+09:00 \
  --rrule "RRULE:FREQ=WEEKLY;BYDAY=MO"

# With reminders
gog calendar create primary \
  --summary "Deadline" \
  --from 2026-01-15T09:00:00+09:00 \
  --to 2026-01-15T09:15:00+09:00 \
  --reminder "email:1d" \
  --reminder "popup:30m"
```

### Update & Delete

```bash
# Update event
gog calendar update primary <eventId> \
  --summary "Updated Title" \
  --from 2026-01-15T11:00:00+09:00

# Add attendee
gog calendar update primary <eventId> --add-attendee "new@example.com"

# Delete event
gog calendar delete primary <eventId>

# Respond to invitation
gog calendar respond primary <eventId> --status accepted
gog calendar respond primary <eventId> --status declined
gog calendar respond primary <eventId> --status tentative
```

### Free/Busy Check

```bash
gog calendar freebusy --calendars "primary,work@example.com" \
  --from 2026-01-15T00:00:00+09:00 \
  --to 2026-01-16T00:00:00+09:00
```

---

## Drive

### List & Search

```bash
# List files
gog drive ls --max 20

# List folder contents
gog drive ls --parent <folderId>

# Search files
gog drive search "report" --max 20

# Get file info
gog drive get <fileId>
```

### Upload & Download

```bash
# Upload
gog drive upload ./document.pdf --parent <folderId>

# Download
gog drive download <fileId> --out ./downloaded.pdf

# Export Google Docs/Sheets/Slides
gog drive download <fileId> --format pdf --out ./export.pdf
gog drive download <fileId> --format docx --out ./document.docx
gog drive download <fileId> --format xlsx --out ./spreadsheet.xlsx
gog drive download <fileId> --format csv --out ./data.csv
```

### Folder Management

```bash
# Create folder
gog drive mkdir "New Folder"
gog drive mkdir "Subfolder" --parent <parentFolderId>

# Rename
gog drive rename <fileId> "New Name"

# Move
gog drive move <fileId> --parent <newParentId>

# Delete (to trash)
gog drive delete <fileId>
```

### Sharing

```bash
# List permissions
gog drive permissions <fileId>

# Share with user
gog drive share <fileId> --email user@example.com --role writer
gog drive share <fileId> --email user@example.com --role reader

# Remove sharing
gog drive unshare <fileId> --email user@example.com
```

---

## Sheets

```bash
# Read spreadsheet
gog sheets get <spreadsheetId>
gog sheets get <spreadsheetId> --range "Sheet1!A1:D10"

# Write to cells
gog sheets update <spreadsheetId> --range "Sheet1!A1" --values "Hello,World"

# Append row
gog sheets append <spreadsheetId> --range "Sheet1!A:D" --values "val1,val2,val3,val4"

# Create new spreadsheet
gog sheets create "New Spreadsheet"
```

---

## Docs & Slides

```bash
# Get document as text
gog docs text <documentId>

# Export to PDF
gog drive download <documentId> --format pdf --out ./document.pdf

# Export to Word
gog drive download <documentId> --format docx --out ./document.docx

# Create new doc
gog docs create "New Document"

# Copy doc
gog docs copy <documentId> "Copy of Document"
```

---

## Tasks

```bash
# List task lists
gog tasks lists

# List tasks
gog tasks list <tasklistId>

# Create task
gog tasks add <tasklistId> "New Task"
gog tasks add <tasklistId> "Task with due date" --due 2026-01-20

# Complete task
gog tasks done <tasklistId> <taskId>

# Delete task
gog tasks delete <tasklistId> <taskId>
```

---

## Contacts

```bash
# Search contacts
gog contacts search "Smith"

# Create contact
gog contacts create --name "John Doe" --email "john@example.com" --phone "+1-555-1234"

# Update contact
gog contacts update <resourceName> --email "newemail@example.com"

# Workspace directory search
gog contacts directory "john"
```

---

## Chat (Workspace Only)

```bash
# List spaces
gog chat spaces

# Send message
gog chat send <spaceId> "Hello team!"

# Send DM
gog chat dm user@example.com "Direct message"

# List messages
gog chat messages <spaceId> --max 20
```

---

## Common Patterns

### Today's Schedule Summary

```bash
gog calendar events primary --today --json | jq '.events[] | {summary, start: .startLocal, end: .endLocal}'
```

### Unread Email Subjects

```bash
gog gmail search 'is:unread' --max 20 --json | jq '.threads[].messages[0].subject'
```

### Recent Files

```bash
gog drive search "modifiedTime > '2026-01-01'" --max 10 --json
```

### Quick Email Reply Check

```bash
gog gmail search 'is:unread from:important@company.com' --max 5 --json
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `GOG_ACCOUNT` | Default account email |
| `GOG_JSON` | Default to JSON output |
| `GOG_PLAIN` | Default to TSV output |
| `GOG_TIMEZONE` | Timezone (e.g., `Asia/Tokyo`) |
| `GOG_ENABLE_COMMANDS` | Allowed commands (for sandboxing) |
| `GOG_KEYRING_PASSWORD` | Keyring password (non-interactive) |

---

## Tips

1. **Always use `--json`** when parsing output programmatically
2. **Include timezone** in calendar times (e.g., `+09:00`, `Z`)
3. **Mind API rate limits** for bulk operations
4. **Workspace-only features** (Chat, Keep, Groups) require Google Workspace account
5. **Use `jq`** for JSON parsing: `gog ... --json | jq '.field'`
