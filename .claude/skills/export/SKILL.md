---
name: export
description: Export a prioritized reactivation list as a clean CSV ready for outreach
user-invocable: true
allowed-tools: Read Bash Glob Grep Write
argument-hint: "[segment or 'all']"
---

# Export Reactivation Queue

Export a clean, actionable CSV of connections to reactivate.

## Prerequisites

Check `data/reactivation_queue.csv` exists. If not, tell user to run `/scan` first.

## Steps

### 1. Determine scope

If `$ARGUMENTS` is provided, filter by that segment/keyword. Otherwise export all.

Supported filters:
- `all` - Everything
- `quickwins` - Quick wins only
- `faded` - Faded connections
- `ghost` - Ghost town
- `hot` / `warm` - Active connections
- `[company name]` - Filter by company
- `[number]` - Top N connections by priority

### 2. Generate export

Create `data/reactivation_export_[date].csv` with these columns:

```
Priority,Name,Company,Position,LinkedIn URL,Email,Connected On,Days Dormant,Segment,Reactivation Angle,Suggested Message
```

For each row, include a pre-drafted short message in the Suggested Message column.

### 3. Report

```
EXPORTED: data/reactivation_export_[date].csv
----------------------------------------------
Total contacts: [N]
With email:     [N]
With messages:  [N]

Segments:
  Quick Wins:   [N]
  Faded:        [N]
  Ghost Town:   [N]
  Other:        [N]

Open the CSV in your spreadsheet app and start reaching out!
```
