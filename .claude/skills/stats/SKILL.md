---
name: stats
description: Show network health dashboard with reactivation progress stats
user-invocable: true
allowed-tools: Read Bash Glob Grep
---

# Network Health Dashboard

Display a comprehensive view of the user's LinkedIn network health and reactivation progress.

## Prerequisites

Check if data files exist. Adapt display based on what's available.

## Display

Read available data files and show:

```
REACTIVATION OS -- NETWORK DASHBOARD
=====================================

YOUR PROFILE
  [Name] | [Headline]
  [Current Company] | [Current Position]
  
NETWORK OVERVIEW
  Total Connections:    [N]
  With Email Address:   [N] ([%])
  With Message History: [N] ([%])
  Average Connection Age: [X] days

CONNECTION TIMELINE
  Last 30 days:   [N] new connections
  Last 90 days:   [N] new connections  
  Last 365 days:  [N] new connections
  1-2 years ago:  [N]
  2+ years ago:   [N]

DORMANCY HEALTH
  Active (messaged in 90 days):  [N] [=========         ] [%]
  Dormant (no messages 90+ days):[N] [=======           ] [%]
  Never contacted:               [N] [================  ] [%]

TOP COMPANIES IN YOUR NETWORK
  1. [Company] - [N] connections
  2. [Company] - [N] connections
  3. [Company] - [N] connections
  4. [Company] - [N] connections
  5. [Company] - [N] connections

REACTIVATION PROGRESS (if sent_log.csv exists)
  Messages Drafted: [N]
  This Week:        [N]
  This Month:       [N]

  Ready to reactivate more? Run /reactivate
```

Scale the text bars proportionally. Show percentages rounded to whole numbers.

If `data/connections_enriched.csv` doesn't exist, fall back to reading raw CSVs directly and show what's possible with a note to run `/load` for full analysis.
