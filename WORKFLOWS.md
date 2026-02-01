# WORKFLOWS.md — gog-skills Workflow Examples

Advanced workflows and integration patterns for AI agents using `gog` (gogcli).

> ℹ️ For core reference, safety guidelines, and quick start, see [SKILL.md](./SKILL.md)

---

# 🌅 Daily Workflows

## Morning Briefing

Generate a morning summary of today's schedule and urgent emails.

```bash
#!/bin/bash
# morning-briefing.sh

echo "📅 Today's Schedule"
echo "==================="
gog calendar events primary --today --json | jq -r '.events[] | "• \(.startLocal[11:16]) - \(.summary)"'

echo ""
echo "📧 Urgent Unread Emails (last 24h)"
echo "==================================="
gog gmail search 'is:unread newer_than:1d (is:important OR label:urgent)' --max 10 --json | \
  jq -r '.threads[] | "• [\(.messages[0].from | split("<")[0] | rtrimstr(" "))] \(.messages[0].subject)"'

echo ""
echo "✅ Today's Tasks"
echo "================"
gog tasks list @default --json | jq -r '.tasks[] | select(.due != null) | select(.due[:10] == (now | strftime("%Y-%m-%d"))) | "• \(.title)"'
```

**Agent usage:**
```
User: "What's on my plate today?"
Agent: Run morning briefing, summarize key meetings and action items
```

## End-of-Day Wrap-up

Log completed work and prepare for tomorrow.

```bash
# Check what meetings happened today
gog calendar events primary --today --json | jq -r '.events[] | select(.status == "confirmed") | .summary'

# Mark completed tasks
gog tasks done @default <taskId>

# Draft tomorrow's priority email (🟡 CONFIRM before sending)
gog gmail drafts create --to team@company.com \
  --subject "Tomorrow's Priorities" \
  --body "Based on today's progress..."
```

---

# 📧 Email Automation

## Smart Email Triage

Categorize and prioritize incoming emails.

```bash
# Find emails needing response (from VIPs, no reply yet) - 🟢 READ
gog gmail search 'is:unread from:(ceo@company.com OR client@important.com) -has:userlabels' --max 20 --json | \
  jq -r '.threads[] | {
    id: .id,
    from: .messages[0].from,
    subject: .messages[0].subject,
    snippet: .messages[0].snippet[:100]
  }'

# Auto-label newsletters (🔴 MODIFY - confirm batch operation)
THREADS=$(gog gmail search 'is:unread (from:newsletter@ OR from:noreply@) -label:Newsletters' --json | jq -r '.threads[].id')
for id in $THREADS; do
  gog gmail thread modify $id --add "Newsletters" --remove "INBOX"
done
```

**Agent pattern:**
```
User: "Check my email and tell me what needs my attention"
Agent:
1. Search unread emails from last 24h
2. Categorize by: urgent (needs reply today), FYI (informational), newsletter (auto-archive)
3. Summarize urgent items with recommended actions
4. 🔴 Ask: "Should I archive X newsletters and label Y emails?"
```

## Email Response Assistant

Help draft contextual replies.

```bash
# Get full thread context - 🟢 READ
THREAD_ID="18d5a3b2c4e5f6a7"
gog gmail thread get $THREAD_ID --json | jq '{
  subject: .messages[0].subject,
  participants: [.messages[].from] | unique,
  messageCount: (.messages | length),
  latestMessage: .messages[-1].body[:500],
  attachments: [.messages[].attachments[]?.filename] | unique
}'

# Draft reply - 🟡 CREATE (show draft first)
gog gmail drafts create \
  --to "sender@example.com" \
  --subject "Re: Original Subject" \
  --in-reply-to "$THREAD_ID" \
  --body "Thanks for your email. Here's my response..."
```

## Bulk Email Operations

Handle email at scale.

```bash
# Archive all promotional emails older than 30 days (🔴 MODIFY - confirm count first)
COUNT=$(gog gmail search 'category:promotions older_than:30d' --json | jq '.threads | length')
echo "Found $COUNT promotional emails to archive. Proceed? [y/N]"

gog gmail search 'category:promotions older_than:30d' --max 100 --json | \
  jq -r '.threads[].id' | \
  while read id; do
    gog gmail thread modify "$id" --remove "INBOX" --add "ARCHIVED"
  done

# Export important emails to Drive - 🟢 READ
gog gmail search 'label:important-contracts' --json | \
  jq -r '.threads[].id' | \
  while read id; do
    gog gmail thread get "$id" --download --out-dir ./email-exports/
  done
```

---

# 📅 Calendar Intelligence

## Meeting Preparation

Gather context before meetings.

```bash
# Get next meeting details - 🟢 READ
NEXT_MEETING=$(gog calendar events primary --days 1 --json | jq -r '.events[0]')
ATTENDEES=$(echo $NEXT_MEETING | jq -r '.attendees[]?.email' | tr '\n' ' ')

echo "Meeting: $(echo $NEXT_MEETING | jq -r '.summary')"
echo "Time: $(echo $NEXT_MEETING | jq -r '.startLocal')"
echo "Attendees: $ATTENDEES"

# Search related emails from attendees - 🟢 READ
for email in $ATTENDEES; do
  echo "--- Recent from $email ---"
  gog gmail search "from:$email newer_than:7d" --max 3 --json | \
    jq -r '.threads[].messages[0].subject'
done

# Find related documents - 🟢 READ
TOPIC=$(echo $NEXT_MEETING | jq -r '.summary')
gog drive search "$TOPIC" --max 5 --json | jq -r '.files[] | "📄 \(.name)"'
```

**Agent pattern:**
```
User: "Prepare me for my next meeting"
Agent:
1. Get next meeting details (time, attendees, description)
2. Search recent emails from each attendee
3. Find related documents in Drive
4. Summarize key context and talking points
```

## Smart Scheduling

Find optimal meeting times.

```bash
# Check free/busy for multiple people - 🟢 READ
gog calendar freebusy \
  --calendars "me@company.com,colleague@company.com,client@external.com" \
  --from "2026-01-20T09:00:00+09:00" \
  --to "2026-01-20T18:00:00+09:00" \
  --json | jq '.calendars | to_entries[] | {email: .key, busy: .value.busy}'

# Find gaps in my schedule this week - 🟢 READ
gog calendar events primary --week --json | jq -r '
  .events | sort_by(.start) | 
  . as $events |
  range(length - 1) |
  {
    gap_start: $events[.].endLocal,
    gap_end: $events[. + 1].startLocal,
    duration_minutes: ((($events[. + 1].start | fromdateiso8601) - ($events[.].end | fromdateiso8601)) / 60)
  } |
  select(.duration_minutes >= 30)
'

# Create meeting with conflict check (🟡 CREATE - confirm details first)
gog calendar create primary \
  --summary "Project Review" \
  --from "2026-01-20T14:00:00+09:00" \
  --to "2026-01-20T15:00:00+09:00" \
  --attendees "team@company.com" \
  --check-conflicts
```

## Recurring Meeting Management

Handle series and exceptions.

```bash
# Create weekly team standup (🟡 CREATE - confirm schedule)
gog calendar create primary \
  --summary "Team Standup" \
  --from "2026-01-20T10:00:00+09:00" \
  --to "2026-01-20T10:15:00+09:00" \
  --rrule "RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR" \
  --location "Zoom" \
  --description "Quick sync on blockers and progress"

# Cancel specific instance (🔴 DELETE - confirm which instance)
gog calendar delete primary <eventId> --instance "2026-01-22T10:00:00+09:00"

# Reschedule entire series (🔴 MODIFY - confirm change)
gog calendar update primary <eventId> \
  --from "2026-01-20T11:00:00+09:00" \
  --to "2026-01-20T11:15:00+09:00" \
  --update-all
```

---

# 📊 Data & Reporting

## Automated Report Generation

Create weekly reports from various sources.

```bash
#!/bin/bash
# weekly-report.sh

SHEET_ID="1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms"

# Cross-platform date handling
if command -v gdate &> /dev/null; then
  DATE_CMD="gdate"  # macOS with coreutils
else
  DATE_CMD="date"   # Linux
fi

WEEK_START=$($DATE_CMD -d "last monday" +%Y-%m-%d)
WEEK_END=$($DATE_CMD +%Y-%m-%d)

# Collect metrics - 🟢 READ
EMAILS_SENT=$(gog gmail search "from:me after:$WEEK_START" --json | jq '.threads | length')
MEETINGS=$(gog calendar events primary --from "$WEEK_START" --to "$WEEK_END" --json | jq '.events | length')
TASKS_COMPLETED=$(gog tasks list @default --json | jq '[.tasks[] | select(.completed != null)] | length')

# Append to tracking spreadsheet (🟡 CREATE - confirm data)
echo "Appending to spreadsheet:"
echo "  Week: $WEEK_END"
echo "  Emails: $EMAILS_SENT, Meetings: $MEETINGS, Tasks: $TASKS_COMPLETED"
read -p "Proceed? [y/N] " confirm
if [[ $confirm == [yY] ]]; then
  gog sheets append "$SHEET_ID" \
    --range "WeeklyMetrics!A:E" \
    --values "$WEEK_END,$EMAILS_SENT,$MEETINGS,$TASKS_COMPLETED,=$(B:B+C:C)"
fi
```

## Spreadsheet Automation

Read, process, and update sheets.

```bash
# Read data for analysis - 🟢 READ
gog sheets get "$SHEET_ID" --range "Sales!A2:D100" --json | jq '
  .values | 
  map({date: .[0], product: .[1], quantity: (.[2] | tonumber), revenue: (.[3] | tonumber)}) |
  group_by(.product) |
  map({product: .[0].product, total_revenue: (map(.revenue) | add)})
'

# Update specific cells based on conditions (🔴 MODIFY - show current vs new)
gog sheets update "$SHEET_ID" --range "Dashboard!B2" --values "$(date +%Y-%m-%d)"
gog sheets update "$SHEET_ID" --range "Dashboard!B3" --values "$TOTAL_REVENUE"

# Create new sheet from template (🟡 CREATE)
TEMPLATE_ID="template_sheet_id"
NEW_SHEET=$(gog sheets copy "$TEMPLATE_ID" "Report - $(date +%Y-%m)")
echo "Created: $NEW_SHEET"
```

---

# 🔄 Integration Patterns

## Email-to-Task Pipeline

Convert actionable emails into tasks.

```bash
# Find emails with action items - 🟢 READ
ACTION_EMAILS=$(gog gmail search 'is:unread (subject:action OR subject:todo OR subject:please)' --json)

echo "$ACTION_EMAILS" | jq -r '.threads[] | {
  subject: .messages[0].subject,
  from: .messages[0].from,
  snippet: .messages[0].snippet[:200]
}' | while read -r email; do
  SUBJECT=$(echo "$email" | jq -r '.subject')
  FROM=$(echo "$email" | jq -r '.from')
  
  # Create task from email (🟡 CREATE - confirm each or batch)
  gog tasks add @default "Follow up: $SUBJECT" --notes "From: $FROM"
done
```

**Agent pattern:**
```
User: "Create tasks from my action emails"
Agent:
1. Search emails containing action keywords
2. Extract key action items from each email
3. 🟡 Show list: "Found 5 action emails. Create these tasks?"
4. On confirm: Create tasks with due dates
5. Label emails as processed
```

## Drive-Calendar Sync

Link documents to calendar events.

```bash
# Before meeting: find and link relevant docs - 🟢 READ
MEETING_TOPIC="Q1 Planning"
DOCS=$(gog drive search "$MEETING_TOPIC" --max 5 --json | jq -r '.files[] | "• \(.name): \(.webViewLink)"')

# Update meeting description with links (🔴 MODIFY - show preview)
echo "Adding to event description:"
echo "$DOCS"
gog calendar update primary "$EVENT_ID" \
  --description "Related documents:\n$DOCS"
```

## Cross-Service Notifications

Coordinate across services.

```bash
# When important email arrives, create calendar reminder
URGENT_EMAIL=$(gog gmail search 'is:unread is:important newer_than:1h' --max 1 --json | jq '.threads[0]')

if [ -n "$URGENT_EMAIL" ] && [ "$URGENT_EMAIL" != "null" ]; then
  SUBJECT=$(echo "$URGENT_EMAIL" | jq -r '.messages[0].subject')
  
  # Cross-platform date handling
  if command -v gdate &> /dev/null; then
    REMINDER_TIME=$(gdate -d '+1 hour' +%Y-%m-%dT%H:%M:%S%z)
    REMINDER_END=$(gdate -d '+1 hour 15 minutes' +%Y-%m-%dT%H:%M:%S%z)
  else
    REMINDER_TIME=$(date -d '+1 hour' +%Y-%m-%dT%H:%M:%S%z)
    REMINDER_END=$(date -d '+1 hour 15 minutes' +%Y-%m-%dT%H:%M:%S%z)
  fi
  
  # Create reminder event (🟡 CREATE - auto or confirm based on settings)
  gog calendar create primary \
    --summary "📧 Respond to: $SUBJECT" \
    --from "$REMINDER_TIME" \
    --to "$REMINDER_END" \
    --reminder "popup:0"
fi
```

---

# 🛠 Agent Recipes

## Recipe: Inbox Zero Assistant

```
Goal: Process inbox to zero unread

Steps:
1. 🟢 gog gmail search 'is:unread' --max 50 --json
2. For each thread, categorize:
   - Needs reply → Keep in inbox, add "needs-reply" label
   - FYI/Newsletter → Archive, add appropriate label
   - Actionable → Create task, archive email
   - Spam/Unwanted → Delete or unsubscribe
3. 🟡🔴 Show summary: "Found X emails: Y need reply, Z can archive, W for tasks"
4. Get confirmation before modifying
5. Report: "Processed X emails: Y kept, Z archived, W tasks created"
```

## Recipe: Meeting Scheduler

```
Goal: Find time and schedule meeting with multiple people

Steps:
1. Get attendee list from user
2. 🟢 gog calendar freebusy for all attendees for next 2 weeks
3. Find overlapping free slots of required duration
4. Present top 3 options to user
5. 🟡 On selection, confirm: "Create meeting for [time] with [attendees]?"
6. gog calendar create with all attendees
7. Confirm: "Meeting scheduled. Invites sent to [attendees]"
```

## Recipe: Weekly Review Generator

```
Goal: Generate weekly review document

Steps:
1. 🟢 gog calendar events primary --week → list meetings attended
2. 🟢 gog gmail search 'from:me' → count emails sent
3. 🟢 gog tasks list → identify completed tasks
4. 🟢 gog drive search 'modifiedTime > last week' → files worked on
5. Compile into summary document
6. 🟡 Show preview: "Create 'Weekly Review - [date]' with this content?"
7. gog docs create with content
8. Optional: Share with manager if requested
```

## Recipe: Client Communication Tracker

```
Goal: Track all communication with a specific client

Steps:
1. 🟢 gog gmail search 'from:client@company.com OR to:client@company.com'
2. 🟢 gog calendar search 'client name'
3. 🟢 gog drive search 'client name'
4. Compile timeline of all interactions
5. Identify gaps (no contact > 2 weeks)
6. Suggest follow-up actions
```
