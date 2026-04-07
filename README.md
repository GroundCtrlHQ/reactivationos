```
 ____                _   _            _   _              ___  ____  
|  _ \ ___  __ _  ___| |_(_)_   ____ _| |_(_) ___  _ __  / _ \/ ___| 
| |_) / _ \/ _` |/ __| __| \ \ / / _` | __| |/ _ \| '_ \| | | \___ \ 
|  _ <  __/ (_| | (__| |_| |\ V / (_| | |_| | (_) | | | | |_| |___) |
|_| \_\___|\__,_|\___|\__|_| \_/ \__,_|\__|_|\___/|_| |_|\___/|____/ 
```

**Turn your dormant LinkedIn connections into live conversations.**

You have hundreds (maybe thousands) of LinkedIn connections you've never spoken to. ReactivationOS uses [Claude Code](https://claude.ai/code) to analyze your entire LinkedIn export and help you systematically reconnect with the right people -- with messages that actually sound like you.

No code. No API keys. No installs. Just your LinkedIn data and Claude Code.

---

## What You Need

1. **Claude Code** -- available with Claude Pro ($20/mo) or Max at [claude.ai/code](https://claude.ai/code)
2. **Your LinkedIn data export** -- free, takes 10 minutes

That's it.

---

## Get Started

### 1. Get your LinkedIn data

1. Go to LinkedIn > **Settings & Privacy** > **Data Privacy** > **Get a copy of your data**
2. Select **"Download larger data archive"** (this ensures Messages are included)
3. Wait for the email (~10 minutes), download the `.zip`
4. **Unzip it** -- you'll get a folder full of CSV files

### 2. Clone this repo

```bash
git clone https://github.com/GroundCtrlHQ/reactivationos.git
cd reactivationos
```

### 3. Drop your LinkedIn folder in

Copy or move your **unzipped** LinkedIn export folder into the repo:

```bash
cp -r ~/Downloads/Basic_LinkedInDataExport_* .
```

You should now have a folder containing `Connections.csv`, `messages.csv`, etc.

### 4. Launch Claude Code

```bash
claude
```

### 5. Type `/start`

```
/start
```

The system walks you through everything from there. It'll ask about your business, your goals, your vibe -- then analyze your network and start drafting messages.

---

## Commands

| Command | What it does |
|---------|-------------|
| `/start` | Welcome menu + status check |
| `/onboard` | Set up your profile -- name, business, goals, communication style |
| `/load` | Ingest your LinkedIn data and enrich connections |
| `/scan` | Segment your network -- find dormant connections, warm leads, quick wins |
| `/reactivate` | Batch outreach -- get draft messages for 5 people at a time |
| `/draft [name]` | Deep dive on one person -- full dossier + 3 message options |
| `/export` | Export a prioritized CSV of who to reach out to |
| `/stats` | Network health dashboard |

---

## How It Works

```
  Unzipped LinkedIn folder
           |
           v
    /onboard (tell me about you + your goals)
           |
           v
    /load (ingest & enrich 
           connections with relationship scores)
           |
           v
    /scan (segment into Hot / Warm / 
           Faded / Ghost Town + prioritize)
           |
           v
    /reactivate or /draft [name]
           |
           v
    Copy message --> Paste in LinkedIn --> Conversation restarted
```

**What it reads from your export:**
- **Connections** -- who you know, when you connected, where they work
- **Messages** -- full conversation history (warm vs cold signals)
- **Invitations** -- the notes you/they wrote when connecting (context gold)
- **Endorsements & Recommendations** -- relationship strength signals

**What it does with it:**
- Scores every connection on relationship strength (1-10)
- Segments by dormancy: Hot, Warm, Cooling Off, Faded, Ghost Town
- Identifies quick wins: people who endorsed you, wrote recommendations, or had real conversations
- Drafts messages grounded in *real shared context* -- not generic AI slop
- Matches YOUR communication style (learned from your actual sent messages)

---

## Example Output

```
NETWORK SCAN COMPLETE
=====================

Total Connections: 2,120

DORMANCY BREAKDOWN:
  Hot            61  [==                              ]   3%
  Warm        1,172  [====================            ]  55%
  Cooling Off   184  [===                             ]   9%
  Faded         169  [===                             ]   8%
  Ghost Town    534  [=========                       ]  25%

TOP REACTIVATION TARGETS:
  1. Sam R. - Euromonitor - Wrote you a recommendation
  2. Ella B. - SiteWizard - Endorsed your skills
  3. Vadym H. - Video Igniter - Endorsed you for RFP Generation
```

---

## Privacy

- Your data **never leaves your machine**
- No external APIs, no uploads, no cloud processing
- LinkedIn export folders are `.gitignored` by default
- All analysis runs locally inside Claude Code
- Processed data (`data/`) is also gitignored

---

## FAQ

**Do I need to know how to code?**
No. Just type the slash commands. Claude does everything.

**How long does the whole thing take?**
Setup: ~2 minutes. Loading: ~1 minute. Scanning: ~2 minutes. Then reactivate at your own pace -- about 30 seconds per person.

**Will people know these messages are AI-generated?**
Not if you use it right. Every message references real shared context from your actual LinkedIn history and matches your personal style. Always review before sending.

**Can I use this for sales outreach?**
It's designed for genuine reconnection, not cold pitching. Warm relationships lead to warm opportunities. Reactivate first, pitch never (or way later).

**What LinkedIn export options do I need?**
Select the **"larger data archive"** option. The basic export doesn't include Messages, which are critical for identifying warm contacts.

---

Built with [Claude Code](https://claude.ai/code) by [GroundCtrl](https://groundctrl.space)
