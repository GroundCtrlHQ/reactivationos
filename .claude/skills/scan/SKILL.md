---
name: scan
description: Analyze your LinkedIn network to identify reactivation opportunities and segments
user-invocable: true
allowed-tools: Read Bash Glob Grep Write Edit
---

# Scan & Analyze Network

Analyze the loaded LinkedIn data to create a reactivation strategy.

## Prerequisites

Check that `data/connections_enriched.csv` exists. If not, tell the user to run `/load` first.

## Analysis Steps

### 1. Segment connections into buckets

Read `data/connections_enriched.csv` and segment into:

**By Dormancy:**
- **Ghost Town** (2+ years, no messages): Connected long ago, never talked
- **Faded** (1-2 years, no recent messages): Used to know, drifted apart
- **Cooling Off** (6-12 months, no recent messages): Still somewhat fresh
- **Warm** (< 6 months or recent messages): Active-ish relationship
- **Hot** (recent messages + invitation context): Strong existing connection

**By Value Signals:**
- **Has Email**: Can reach outside LinkedIn
- **Same Industry**: Likely relevant to current work
- **Endorsed You**: Already showed social proof
- **Recommended You**: Wrote something nice -- strong relationship signal
- **Personal Invite**: Connected with a personal note -- not a random add

### 2. Identify quick wins

Find connections that are easiest to reactivate:
- Had messages in the past but went quiet (conversation to resume)
- Connected with a personal note (context to reference)
- Endorsed or recommended you (goodwill to leverage)
- Work at companies relevant to user's current role

### 3. Create reactivation queue

Write `data/reactivation_queue.csv`:
```
Priority,First Name,Last Name,Company,Position,Segment,Reactivation Angle,Days Dormant,URL
```

Priority 1 = easiest/highest value to reactivate. Sort by priority.

**Reactivation Angle** should be a short phrase describing HOW to reactivate:
- "Resume old conversation about [topic]"
- "Reference their endorsement of your [skill]"
- "Mention shared time at [company]"
- "Follow up on invitation note: [snippet]"
- "Comment on their current role at [company]"
- "Cold but in [relevant industry]"

### 4. Display dashboard

Show the user a visual summary:

```
NETWORK SCAN COMPLETE
=====================

Total Connections: [N]

DORMANCY BREAKDOWN:
  Hot          [N] [bar]
  Warm         [N] [bar]
  Cooling Off  [N] [bar]
  Faded        [N] [bar]
  Ghost Town   [N] [bar]

VALUE SIGNALS:
  Has Email           [N]
  Has Messages        [N]
  Endorsed You        [N]
  Recommended You     [N]
  Personal Invite     [N]

TOP REACTIVATION TARGETS:
  1. [Name] - [Company] - [Angle]
  2. [Name] - [Company] - [Angle]
  3. [Name] - [Company] - [Angle]
  4. [Name] - [Company] - [Angle]
  5. [Name] - [Company] - [Angle]

Ready to reactivate? Run /reactivate to start, or /draft [name] for a specific person.
```

Use simple text bars like `[========    ]` for the dormancy breakdown, proportional to count.
