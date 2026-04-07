---
name: load
description: Load and ingest a LinkedIn data export folder into ReactivationOS
user-invocable: true
allowed-tools: Read Bash Glob Grep Write Edit
---

# Load LinkedIn Data Export

Your job is to find and ingest the user's LinkedIn data export folder.

## Steps

### 1. Find the export folder

The user should have dumped their unzipped LinkedIn export folder into this repo directory. Look for:
- Any subdirectory containing `Connections.csv` (the key file)
- Common patterns: directories with "LinkedIn" or "DataExport" in the name
- If the user passed an argument: `$ARGUMENTS` -- use that as the folder path

Search strategy:
```bash
find . -maxdepth 2 -name "Connections.csv" -type f
```

If nothing found, tell the user:
```
NO LINKEDIN DATA FOUND

I need your LinkedIn export folder. Here's what to do:

  1. Go to LinkedIn > Settings > Data Privacy > Get a copy of your data
  2. Request the FULL archive (so Messages are included)
  3. Wait for the email (~10 min), download the .zip
  4. Unzip it -- you'll get a folder with CSVs inside
  5. Drag that whole folder into this project directory
  6. Run /load again

I'm looking for a folder that contains Connections.csv, messages.csv, etc.
```

### 2. Validate the export

Check which of these files exist in the found folder:
- `Connections.csv` (REQUIRED - abort without this)
- `messages.csv` (optional but highly valuable)
- `Invitations.csv` (optional but valuable)
- `Profile.csv` (optional)
- `Positions.csv` (optional)
- `Skills.csv` (optional)
- `Endorsement_Received_Info.csv` (optional)
- `Recommendations_Received.csv` (optional)

Report what was found and what's missing. Don't abort for optional files -- just note they're missing.

### 3. Parse and create enriched connections

Read `Connections.csv`. Note: it has 3 header lines (2 lines of notes + blank line, then the real CSV header on line 4).

The real columns are: `First Name,Last Name,URL,Email Address,Company,Position,Connected On`

Create `data/connections_enriched.csv` with these columns:
```
First Name,Last Name,URL,Email Address,Company,Position,Connected On,Days Since Connected,Has Messages,Has Invitation Context,Relationship Score
```

To enrich:
- **Days Since Connected**: Calculate from "Connected On" date (format: "DD Mon YYYY") to today
- **Has Messages**: Check if their name appears in messages.csv (check FROM column)
- **Has Invitation Context**: Check if their name appears in Invitations.csv with a non-empty Message field
- **Relationship Score**: 1-10 based on:
  - Has messages back and forth: +3
  - Has invitation with personal note: +2
  - Connected recently (< 90 days): +1
  - Has email address: +1
  - Works at a company (not empty): +1
  - Endorsed you or you endorsed them: +1
  - Recommended you: +1

Write the enriched CSV to `data/connections_enriched.csv`.

### 4. Extract user profile

Read Profile.csv and Positions.csv. Create a summary at `data/user_profile.txt` with:
- Name, headline, current company/role, summary
- Key skills (from Skills.csv)

### 5. Parse message history index

Create `data/message_contacts.csv` listing each unique person the user has messaged with:
```
Name,Profile URL,Last Message Date,Message Count
```

### 6. Report results

```
LOADED SUCCESSFULLY
-------------------
Connections:            [count]
With email:             [count]  
With message history:   [count]
With invitation context: [count]

LinkedIn folder: [folder name]

Your data is ready. Run /scan to analyze your network.
```
