---
title: "C'mon, Do Something: A Tiny Nudge for Unfinished Projects"
date: "2026-12-18"
readTime: "4 min read"
summary: "How a pool of abandoned 4 a.m. side projects led me to build a zero-dependency cron script that pings me on Telegram whenever a Git repository goes quiet."
tags: ["Build Log", "Automation"]
---

# C'mon, Do Something: A Tiny Nudge for Unfinished Projects

You know the feeling.

An idea arrives out of nowhere, and suddenly you have cracked the algorithm that will solve your problems, and probably everyone else's. Your ChatGPT agrees. (Of course it agrees.)

So you start building that very night. Things click. One feature turns into three, and by the time you glance at the clock it is 4 a.m. "I'll pick this up tomorrow."

Next day goes well too. More iterations, a couple of stubborn bugs fixed, and the codebase starts to feel real.

A week later, the dopamine fades. Two weeks later, a shinier idea walks through the door, and before you know it the old repo is quietly treading water in `~/code` while you are holding up a brand-new folder with both hands.

![Me enthusiastically holding up a shiny new project while ten unfinished projects struggle in the pool](/images/posts/cmon-do-something/unfinished-projects-meme.jpg)

Every one of those faces in the pool still has a half-written README and a mental promise that I am finishing it "this weekend." When I finally open one again a month later, I spend the first forty minutes just reconstructing what past-me was trying to build.

I have repeated this cycle often enough that I stopped trusting my memory and built a small nudge instead.

---

## Meet "C'mon, Do Something"

[C'mon, Do Something](https://github.com/OhYash/cmon_do_smthng) is a single-file, zero-dependency Python cron script that watches your Git repositories and pokes you on Telegram when one has been sitting untouched.

It runs on a schedule, fetches your remotes, checks the newest commit timestamp across local and remote-tracking branches, and sends one combined digest whenever any repo crosses your inactivity threshold. The default is five days, and you can override it per repo.

![The spirit of the whole script: poking a quiet repo with a stick until it moves](/images/posts/cmon-do-something/cmon-do-something.jpg)

When a couple of projects go stale, the message on my phone looks like this:

```text
C'mon, do something...
2 repos haven't seen a commit in a while:

• finance-compass — 11 days inactive
  Last: wip: statement anchor edge case by Yash (2026-12-07)

• terminal-toy — 6 days inactive
  Last: initial commit by Yash (2026-12-12)
```

That is the whole idea. Not another productivity dashboard, not a streak counter, just a polite poke when a folder has been gathering dust.

---

## Why build this?

AI makes starting a project almost free. When spinning up a working prototype takes an evening instead of a week, it becomes dangerously easy to keep five or six half-built experiments in flight at once.

I have tried plenty of ways to keep old work moving, from simple reminders to much heavier setups, including trying to drive development through a Telegram chat. The fancy workflows all failed for the same reason: the moment maintaining the system felt like extra work, I abandoned the system faster than the project.

The only rule for this tool was zero maintenance. It runs on Python 3.11+ using only the standard library (`tomllib`, `urllib`, `subprocess`), has no database to tend, and never asks me to update a status board. It checks my repos, nudges me once a day, and leaves the decision to me: pick it back up tonight, archive it cleanly, or let it sink in peace.

If you would rather get nudged over email than Telegram, [gar-cron](https://github.com/prahladyeri/gar-cron) already exists for that: it checks your GitHub commit activity on a schedule and sends an email alert via SMTP when things go quiet (by default after three days). I wanted to watch individual local repos with per-repo thresholds and get a single ping on Telegram instead.

---

## What it does under the hood

- Fetches remote updates first with `git fetch --all --prune` and `GIT_TERMINAL_PROMPT=0` so scheduled runs never hang waiting on credentials.
- Checks commit timestamps across both local and remote-tracking branches (`--branches --remotes`), so commits pushed from another machine count.
- Supports a global `days` threshold plus per-repo `days` and `authors` overrides in `config.toml` if you only want your own commits to reset the clock.
- Falls back to local Git history and flags the repo with `(fetch failed)` in the alert if you are offline or a remote is broken.
- Skips missing paths, non-Git folders, and zero-commit repositories with a warning to stderr instead of breaking the whole digest.
- Includes `--dry-run` to preview the Telegram output in your terminal and `--repo` for ad-hoc checks without editing config.

---

## Getting started

You need Python 3.11 or newer, `git` on your `PATH`, and a Telegram bot token and chat ID (from `@BotFather` and the bot's `getUpdates` endpoint).

Clone the repository and copy the example config files:

```bash
git clone https://github.com/OhYash/cmon_do_smthng.git
cd cmon_do_smthng
cp .env.example .env
cp config.example.toml config.toml
```

Add `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` to `.env`, then list the repositories you want to watch in `config.toml`:

```toml
days = 5
fetch_timeout = 30
authors = []

[[repos]]
path = "/home/you/code/that-weekend-idea"
name = "weekend-idea"
days = 5
```

Make the script executable, verify Telegram delivery, and run a dry run to check your repos:

```bash
chmod +x cmon_do_smthng.py
./cmon_do_smthng.py --test-telegram
./cmon_do_smthng.py --dry-run --verbose
```

From there, wire it to a daily `crontab` entry or the `systemd` user timer in the [repository README](https://github.com/OhYash/cmon_do_smthng#scheduling):

```cron
0 9 * * * /usr/bin/python3 /path/to/cmon_do_smthng/cmon_do_smthng.py >> /path/to/cmon_do_smthng/cron.log 2>&1
```

Now, at least when one of my 4 a.m. projects starts sinking in the pool, my phone calls me out on it. And if I ignore it three mornings in a row, I can archive the repo on purpose instead of pretending I am finishing it this weekend.
