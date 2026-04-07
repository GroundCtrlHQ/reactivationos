---
name: reactivate
description: Interactive reactivation session - pick a segment and get AI-crafted messages for batch outreach
user-invocable: true
allowed-tools: Read Bash Glob Grep Write Edit
---

# Interactive Reactivation Session

Guide the user through batch reactivation of their network.

## Prerequisites

Check that `data/reactivation_queue.csv` exists. If not, tell user to run `/scan` first.

## Flow

### 1. Show segment picker

```
REACTIVATION SESSION
====================

Pick a segment to work on:

  1. Quick Wins       - People with existing context (easiest)
  2. Faded Friends    - Used to talk, drifted apart
  3. Ghost Town       - Connected but never spoken
  4. Industry Focus   - People in [user's industry]
  5. Has Email        - Can reach outside LinkedIn too
  6. Custom Filter    - Search by name, company, or keyword

Which segment? (1-6)
```

If user passed `$ARGUMENTS`, use that as filter/segment choice.

### 2. Show batch (5 at a time)

For the selected segment, show 5 connections at a time:

```
BATCH 1 of [N]
--------------

1. [First Last] - [Position] at [Company]
   Connected: [date] | Dormant: [X] days
   Context: [invitation note / last message snippet / endorsement]

2. ...

Draft messages for this batch? (y/n/skip to next batch)
```

### 3. Draft messages

For each person in the batch, generate a reactivation message following these rules:

**Message Rules:**
- 2-4 sentences MAX
- Reference specific shared context (past messages, invitation note, shared company, endorsement)
- If NO context exists, use something light: their current role, a genuine question about their work
- Mirror the user's natural tone (casual, warm, occasional emoji)
- NO "I hope this message finds you well"
- NO "I wanted to reach out because"
- NO corporate buzzwords
- NO pitching or selling
- The goal is to START a conversation, not close a deal
- End with a question or light call to action

**Message Templates by Context:**

- **Had past messages**: Pick up where you left off. Reference the last topic.
- **Personal invitation note**: "Hey! Just realized we connected back when [reference note] -- how's [thing] going?"
- **Endorsed you**: "Just noticed you endorsed me for [skill] a while back -- appreciate that! How's things at [company]?"
- **Same former company**: "Fellow [company] alum! How's life at [new company]?"
- **Zero context**: "Hey [name] -- been meaning to be better about actually talking to my connections instead of just collecting them. What are you working on at [company]?"

Show each drafted message and let the user approve, edit, or skip.

### 4. Log sent messages

When user approves a message, append to `data/sent_log.csv`:
```
Date,Name,Company,Message,Status
```

Status = "drafted" (user will copy-paste to LinkedIn themselves).

### 5. Show progress

After each batch:
```
SESSION PROGRESS
  Drafted: [N]
  Skipped: [N]
  Remaining in segment: [N]

  Continue with next batch? (y/n)
```
