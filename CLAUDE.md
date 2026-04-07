# ReactivationOS

**LinkedIn Network Reactivation Machine** -- Turn dormant connections into live conversations.

## What This Is

ReactivationOS is a Claude Code-powered system that ingests a user's LinkedIn data export (.zip) and helps them systematically reactivate their network. It analyzes connections, message history, endorsements, and invitations to identify who to reconnect with and crafts personalized, non-cringe outreach messages.

## How It Works

Users drop their LinkedIn export zip into this repo directory and run `/start` to see the welcome menu. From there:

1. `/load` - Extracts and ingests the LinkedIn zip into `data/`
2. `/scan` - Analyzes the network: identifies dormant connections, warm leads, and relationship strength
3. `/reactivate` - Interactive reactivation session: pick a segment, get AI-crafted messages
4. `/draft` - Generate a single personalized reactivation message for a specific connection
5. `/export` - Export a prioritized reactivation list as CSV
6. `/stats` - Dashboard view of network health and reactivation progress

## Key Data Files (After Load)

All processed data lives in `data/`. Raw LinkedIn export stays in its original zip directory.

- `data/connections_enriched.csv` - Connections with relationship scores
- `data/reactivation_queue.csv` - Prioritized list of who to reach out to
- `data/sent_log.csv` - Track what's been sent (user maintains manually)

## Architecture

- **No external dependencies.** Everything runs inside Claude Code using CSV parsing via bash/python one-liners.
- **No API calls.** All analysis and message generation happens locally via Claude.
- **Privacy first.** Data never leaves the machine. No uploads, no external services.

## Important Rules

- NEVER fabricate connection data. Only use what's in the LinkedIn export.
- NEVER generate messages that sound like AI slop. Messages must feel human, casual, and specific to the relationship.
- ALWAYS reference real shared context (past messages, shared company, connection date, mutual endorsements) when drafting messages.
- Keep messages SHORT. 2-4 sentences max. No one reads walls of text on LinkedIn.
- NEVER be salesy in reactivation messages. The goal is to restart a conversation, not pitch.
- When a connection has NO message history and NO invitation context, be honest about that -- draft a lighter touch message.
- Respect the user's voice. Mirror their tone from their own sent messages and invitations.

## CSV Parsing Notes

LinkedIn CSVs use UTF-8 with BOM sometimes. The `Connections.csv` has 3 header lines (notes + blank + actual headers). Messages.csv uses quoted fields with embedded newlines. Handle accordingly.

## Tone Guide

Each user's tone is captured during `/onboard` and saved to `data/user_context.md`. Before drafting any message:
1. Read `data/user_context.md` for their style, goals, and avoid list
2. Read their actual sent invitations and messages from the LinkedIn export to match their voice
3. If no user context exists, run `/onboard` first

The tone should always feel human, not corporate, not robotic. Real.
