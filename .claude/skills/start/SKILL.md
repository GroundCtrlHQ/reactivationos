---
name: start
description: Show the ReactivationOS welcome menu and guide new users through setup
user-invocable: true
allowed-tools: Read Bash Glob Grep
---

# ReactivationOS -- Welcome Menu

Display the following welcome screen to the user. Use EXACTLY this formatting:

```
 ____                _   _            _   _              ___  ____  
|  _ \ ___  __ _  ___| |_(_)_   ____ _| |_(_) ___  _ __  / _ \/ ___| 
| |_) / _ \/ _` |/ __| __| \ \ / / _` | __| |/ _ \| '_ \| | | \___ \ 
|  _ <  __/ (_| | (__| |_| |\ V / (_| | |_| | (_) | | | | |_| |___) |
|_| \_\___|\__,_|\___|\__|_| \_/ \__,_|\__|_|\___/|_| |_|\___/|____/ 

  Turn your dormant LinkedIn connections into live conversations.
```

Then show this menu:

```
WHAT WOULD YOU LIKE TO DO?
--------------------------

  /load        Load your LinkedIn data export (.zip)
               Drop your zip in this folder first, then run this.

  /scan        Scan & analyze your network
               Find dormant connections, warm leads, and hidden gems.

  /reactivate  Start reactivating connections
               Interactive session -- pick a segment, get messages.

  /draft       Draft a message for one specific person
               e.g. /draft John Smith

  /export      Export your reactivation queue
               Get a prioritized CSV of who to reach out to.

  /stats       Network health dashboard
               See the numbers: connections, dormancy, segments.

--------------------------
HOW IT WORKS:

  1. Export your LinkedIn data (Settings > Data Privacy > Get a copy)
  2. Drop the .zip file into this repo folder
  3. Run /load to ingest it
  4. Run /scan to analyze your network
  5. Run /reactivate or /draft to start reaching out!

  Your data stays 100% local. Nothing leaves your machine.
```

After displaying the menu:

1. Check if `data/user_context.md` exists (meaning user has onboarded)
2. Check if there's already a LinkedIn export zip in the repo directory (glob for `*.zip` or directories matching `*LinkedInDataExport*`)
3. Check if `data/connections_enriched.csv` already exists (meaning data was already loaded)
4. Report the current status and next step:

**If no user_context.md exists (brand new user):**
```
FIRST TIME HERE?

Let's set you up! I need to know a bit about you and your 
goals before we dive into your LinkedIn data.

Run /onboard to get started (takes ~2 minutes)
```
Recommend they run `/onboard` first.

**If onboarded but no export found:**
"Profile set up! Now drop your LinkedIn .zip here and run /load"

**If export found but not loaded:**
"LinkedIn export found! Run /load to ingest it."

**If already loaded but not scanned:**
"Data loaded! Run /scan to analyze your network."

**If fully set up:**
"You're all set! Run /reactivate to start reaching out, or /draft [name] for a specific person."
