---
paths:
  - "**/*.csv"
  - "data/**"
---

# CSV Parsing Rules for LinkedIn Data

## Connections.csv
- First 3 lines are metadata (notes about email visibility + blank line)
- Real header starts on line 4: `First Name,Last Name,URL,Email Address,Company,Position,Connected On`
- Date format: "DD Mon YYYY" (e.g., "30 Mar 2026")

## messages.csv
- Columns: `CONVERSATION ID,CONVERSATION TITLE,FROM,SENDER PROFILE URL,TO,RECIPIENT PROFILE URLS,DATE,SUBJECT,CONTENT,FOLDER,ATTACHMENTS`
- Fields are quoted with double quotes
- CONTENT field can contain embedded newlines within quotes
- DATE format: "YYYY-MM-DD HH:MM:SS UTC"
- Use Python csv module or careful parsing -- do NOT split on commas naively

## Invitations.csv
- Columns: `From,To,Sent At,Message,Direction,inviterProfileUrl,inviteeProfileUrl`
- Sent At format: "M/DD/YY, H:MM AM/PM"
- Message field may be empty (no personal note)
- Direction: OUTGOING or INCOMING

## General
- All files are UTF-8, may have BOM
- Use Python's csv module when possible for robust parsing
- When counting rows, subtract header lines
- When searching for a person, match on both first+last name and handle partial matches
