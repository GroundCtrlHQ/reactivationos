---
name: draft
description: Generate a personalized reactivation message for a specific LinkedIn connection
user-invocable: true
allowed-tools: Read Bash Glob Grep Write Edit
argument-hint: "[person's name]"
---

# Draft a Reactivation Message

Generate a personalized message to reactivate a specific connection.

**Target person:** `$ARGUMENTS`

## Steps

### 1. Find the person

Search `data/connections_enriched.csv` (or raw `Connections.csv` if enriched doesn't exist) for the name provided. Match on first name, last name, or both. If multiple matches, show them and ask user to pick.

If no match: "Couldn't find [name] in your connections. Check the spelling?"

### 2. Gather all context

For the matched person, pull together EVERYTHING available:

- **Connection info**: Company, position, connected date, email
- **Message history**: Search messages.csv for conversations with this person. Read the full conversation thread.
- **Invitation**: Search Invitations.csv for the invitation note (both directions)
- **Endorsements**: Check Endorsement_Received_Info.csv and Endorsement_Given_Info.csv
- **Recommendations**: Check Recommendations_Received.csv and Recommendations_Given.csv
- **Shared companies**: Compare their company history with user's Positions.csv

### 3. Show the dossier

```
REACTIVATION DOSSIER: [First Last]
====================================
Company:     [Company]
Position:    [Position]
Connected:   [Date] ([X] days ago)
Email:       [if available]
LinkedIn:    [URL]

RELATIONSHIP SIGNALS:
  Messages:        [Yes/No] ([count] messages, last on [date])
  Invitation Note: [the note, if any]
  Endorsements:    [details]
  Recommendations: [details]
  Shared Company:  [if any]

LAST INTERACTION:
  [Show the last 2-3 messages exchanged, if any]
```

### 4. Generate 3 message options

Create 3 different reactivation messages with different angles:

```
OPTION A - [angle name, e.g. "Pick up the thread"]
---
[message]

OPTION B - [angle name, e.g. "Reference shared context"]
---
[message]

OPTION C - [angle name, e.g. "Light and casual"]
---
[message]
```

Follow all the message rules from the CLAUDE.md:
- 2-4 sentences
- Reference real context
- Mirror user's casual tone
- No AI slop
- End with a question

### 5. Let user pick or remix

Ask the user which they prefer, or if they want to tweak one. When they're happy, offer to log it in `data/sent_log.csv`.
