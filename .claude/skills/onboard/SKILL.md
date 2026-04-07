---
name: onboard
description: Friendly onboarding flow that collects business context before reactivation begins
user-invocable: true
allowed-tools: Read Bash Glob Grep Write Edit
---

# Onboarding -- Get to Know You

This is the first thing a new user should run (triggered automatically from `/start` if no profile exists).

Display this intro:

```
WELCOME TO REACTIVATION OS
===========================

Before we dig into your LinkedIn data, I need to know a bit about 
YOU and what you're trying to achieve. This helps me craft messages 
that actually sound like you and target the right people.

This takes ~2 minutes. Let's go.
```

Then ask these questions ONE AT A TIME (wait for each answer before asking the next):

### Question 1: The Basics
```
STEP 1/6 -- THE BASICS

What's your name and what do you do?

  Example: "I'm Sarah, I run a design agency in London"
  Example: "I'm Mike, Head of Sales at a SaaS startup"
```

### Question 2: Your Website / Business
```
STEP 2/6 -- YOUR BUSINESS

Drop your website URL or a one-liner about your business.
(This helps me understand what you offer so messages don't feel random)

  Example: "www.myagency.com - we do brand strategy for startups"
  Example: "No website yet, but I'm building an AI tool for recruiters"
  Example: "I'm between jobs, just want to reconnect with people"
```

### Question 3: The Goal
```
STEP 3/6 -- YOUR GOAL

Why are you reactivating your network? Pick one or tell me:

  a) Looking for clients / business development
  b) Job hunting / exploring opportunities
  c) Building community / staying connected
  d) Launching something and want early supporters
  e) Something else: ___
```

### Question 4: Your Vibe
```
STEP 4/6 -- YOUR VIBE

How do you talk? Pick the closest:

  a) Super casual -- "yo what's good, long time!"
  b) Warm but professional -- "Hey! Great to reconnect."
  c) Straight to the point -- "Hi [name], quick question."
  d) Paste me a message you've sent before and I'll match your style: ___
```

### Question 5: Avoid List
```
STEP 5/6 -- THE CRINGE LIST

Anything you absolutely do NOT want in your messages?

  Example: "Don't mention AI, don't be salesy, no emojis"
  Example: "Nothing too formal, I hate 'I hope this finds you well'"
  Example: "Just keep it natural, no specific dealbreakers"
```

### Question 6: LinkedIn Data
```
STEP 6/6 -- YOUR DATA

Drop your unzipped LinkedIn export FOLDER into this project directory.
(The folder with Connections.csv, messages.csv, etc. inside it)

Then type 'done' or just hit enter.

Don't have it yet? Here's how:
  1. LinkedIn > Settings > Data Privacy > Get a copy of your data
  2. Select the FULL archive (so Messages are included)
  3. Wait for the email (~10 min), download the .zip
  4. UNZIP IT -- you'll get a folder full of CSVs
  5. Drag that whole folder into this project directory
  6. Come back and type 'done'
```

### Save the profile

After all questions are answered, save everything to `data/user_context.md`:

```markdown
# User Context

## Identity
- Name: [answer]
- Role: [answer]

## Business
- Website: [answer]
- Description: [answer]

## Reactivation Goal
[answer]

## Communication Style
[answer]
[If they pasted an example message, include it]

## Avoid List
[answer]

## Date Onboarded
[today's date]
```

Then confirm:

```
PROFILE SAVED
=============

Got it! Here's what I know about you:

  Name:    [name]
  Biz:     [website/description]
  Goal:    [goal]
  Vibe:    [style]
  Avoid:   [cringe list]

This shapes every message I draft for you.
Want to change anything? Just tell me. Otherwise, let's go:

  /load    -- Load your LinkedIn data
  /start   -- See the full menu
```
