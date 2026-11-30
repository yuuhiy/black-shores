<div align="center">

# YUUHI · COMMUNITY BOT

**A private Discord control center for gaming communities.**

![Version](https://img.shields.io/badge/version-4.2-5865F2?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![discord.py](https://img.shields.io/badge/discord.py-2.6%2B-5865F2?style=flat-square&logo=discord&logoColor=white)
![Database](https://img.shields.io/badge/SQLite-persistent-334155?style=flat-square&logo=sqlite)
![Languages](https://img.shields.io/badge/languages-EN%20%2F%20ES-A78BFA?style=flat-square)

*Developed by yuuhi · Discord: `yuuhi.yo`*

[Features](#features) · [Quick start](#quick-start) · [Commands](#command-map) · [Security](#security--persistence)

</div>

---

## Overview

Yuuhi Community Bot is a single-server Discord management application built with Python, discord.py, asynchronous SQLite and Discord Components V2. Manage the community through a private, interactive administration panel without editing source code for routine tasks.

> **Start with `/panel`.** Choose English or Spanish from the interface footer or use `/language`. Language preferences are individual and persistent.

## Features

| Module | What it does |
| :--- | :--- |
| 🎨 **Embed Studio** | Design, preview, publish and schedule rich messages; edit fields, links, images and multiple embeds; save templates, recover drafts, import/export compatible JSON and publish attachments or temporary webhooks. |
| 🎁 **Giveaway Manager** | Create reaction/button giveaways with role and age requirements, weighted secure random draws or openly disclosed manual selection; pause, extend, cancel, end, reroll and export participants. Winner DMs, prize claims and deadlines are supported. |
| 🎫 **Ticket Studio** | Build public ticket buttons or category menus, design panels and welcome embeds, configure intake forms (up to 20 questions), opening hours, limits and staff roles. |
| 🛟 **Ticket Manager** | Private ticket channels, member-initiated closure, staff claims, priorities, transfers, guest access, notes, response reminders, escalation, reopen, transcripts and ratings. |
| 📢 **Announcements** | Publish now or schedule one-time messages to up to three channels per command; optional attachments, role mentions, pinning, discussion threads and announcement crossposting. |
| ✉️ **DM Studio** | Customize automatic ticket, prize and ban notices. Send community announcements only to opted-in members, with unsubscribe controls and delivery tracking. |
| 🛰️ **Social Tracker** | Optional official X API tracking with per-account channels, filtering, intervals, test posts and basic delivery state. Advanced X improvements are deferred. |
| ⚙️ **Automation** | Inspect scheduled publications, review uncertain operations, process ticket inactivity and archive rules, prize reminders and private delivery queues. |
| 🔐 **Permissions & audit** | Owner, role-bound delegated full administrator and module allowlists; private responses, audit history and export. |
| 📊 **System & basic statistics** | Gateway latency, database integrity, uptime, background tasks, resource information, member/ticket counts and local backups. |

## Quick start

### Requirements

- [Python](https://www.python.org/downloads/) 3.12 or newer (3.13 recommended on Windows).
- A bot application from the [Discord Developer Portal](https://discord.com/developers/applications).
- A Discord server where you can install the application. An X API token is optional.

### 1 · Configure Discord

Enable **Server Members Intent** and **Message Content Intent** in the application Bot settings. Install the application into your server using the `bot` and `applications.commands` scopes. Grant the bot only the channel and management permissions needed by the enabled modules, including View Audit Log for native ban notifications. Do not grant Administrator unnecessarily. Check role hierarchy and private ticket permissions.

### 2 · Install

On Windows, extract the archive and run `setup-windows.bat`. Alternatively, open CMD in the project directory:

```bat
py -3.13 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
copy .env.example .env
```

On Linux:

```sh
python3.12 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
chmod 600 .env
```

Do not overwrite an existing `.env` when upgrading.

### 3 · Configure `.env`

```dotenv
DISCORD_TOKEN=
OWNER_ID=
GUILD_ID=
X_BEARER_TOKEN=
DATABASE_PATH=data/bot.db
LOG_LEVEL=INFO
TIMEZONE=Europe/Madrid
```

Set the Discord bot token, owner ID and guild ID. Leave X credentials empty until the tracker is needed. The supplied `.env.example` contains the existing delegated administrator IDs; retain them for the original deployment or configure appropriate IDs for your own server. Set `FULL_ADMIN_USER_ID` and `FULL_ADMIN_ROLE_ID` to numeric IDs if overriding the supplied configuration; do not leave these variables blank. Both ID and role must match to grant delegated full access. Never commit your token or live `.env`.

### 4 · Start

Run `start-windows.bat`, or use the environment's Python:

```sh
python main.py
```

For Docker hosting, configure `.env` first:

```sh
docker compose up -d --build
docker compose logs -f bot
```

Use a single running instance per database. Preserve the data volume when upgrading.

## Command map

> Command identifiers remain in English; private interfaces support English and Spanish. Use Discord's command picker to select parameters.

| Area | Commands |
| :--- | :--- |
| Administration | `/panel`, `/language`, `/admin-access`, `/audit`, `/analytics` |
| Embed Studio | `/embed`, `/embed-session`, `/embed-bundle`, `/embed-publish-file`, `/embed-export`, `/embed-template`, `/embed-copy`, `/embed-webhook` |
| Giveaways | `/giveaway create`, `configure`, `design`, `bonuses`, `manage`, `list`, `participants`, `inspect`, `edit`, `state`, `end`, `reroll`, `history`, `claim-status` |
| Ticket setup | `/ticket setup`, `configure`, `workflow`, `form`, `design`, `apply-design`, `publish`, `panel-menu`, `panel-edit`, `panel-list`, `panel-delete`, `transcript-settings`, `blacklist` |
| Ticket support | `/ticket staff-panel`, `claim`, `manage`, `close`, `confirm-close`, `reopen`, `transcript`, `list`, `rate` |
| Announcements | `/announce create`, `template`, `publish`, `schedule`, `jobs`, `history`, `edit`, `cancel`, `review` |
| Private messages | `/dm studio`, `save-template`, `announce`, `subscribe`, `unsubscribe`, `status`, `cancel`, `outbox`, `ban-notify` |
| Social tracker | `/tracker add`, `list`, `edit`, `remove`, `configure`, `test`, `status`, `sync` |
| System | `/system status`, `health`, `uptime`, `resources`, `backup`, `recovery`, `logs`, `sync`, `shutdown` |

In grouped rows, the slash command prefix applies to every listed subcommand.

## Typical workflows

- **Publish an embed:** `/embed` → Content & design → Preview → Publish → confirm destination.
- **Run a giveaway:** `/giveaway configure` → `/giveaway create` → confirm → `/giveaway manage`.
- **Open support:** `/ticket setup` → `/ticket design` (optional) → `/ticket publish` → member opens a private ticket → staff or creator closes it.
- **Send a private announcement:** members run `/dm subscribe` → administrator creates a draft with `/announce create` → `/dm announce` → confirm → `/dm status`.
- **Schedule a channel announcement:** create a draft → `/announce schedule` → verify destination and local date/time → monitor `/announce jobs`.

## Security & persistence

- Administrative actions are checked independently of Discord command visibility. Only the designated delegated administrator with the configured role receives full delegated access.
- Public ticket and giveaway controls are designed to survive restarts. Private sessions expire and should be reopened after restarting.
- Ticket transcripts and attachment archives are local/private; never expose them via public links. Internal staff notes are not exported in transcripts.
- SQLite backups are created automatically and via `/system backup`. Stop the bot before restoring with `restore_backup.py`. Preserve the entire data directory, including attachments and transcripts.
- Normal message publication suppresses mass mentions. DM campaigns require consent, allow unsubscribe and are rate-controlled. Discord privacy settings can block service DMs.
- Inspect uncertain publications before retrying; delivery is not guaranteed to be exactly once across external API failures.

## Documentation & status

- [Spanish administration manual](MANUAL-ES.pdf) — step-by-step guide to every module.
- [Editable Spanish manual](MANUAL-ES.md) — source version.
- The original project also includes `SCOPE.md`, `LIVE_CHECKLIST.md` and `TEST_RESULTS.txt`.

**V4.2 validation:** the recorded build results are 53 passed tests, with one runtime test module skipped because dependencies were unavailable in that environment. Live Discord interaction, permission isolation and X delivery still require testing in a private server. Some advanced settings use slash commands or JSON; translations do not cover every technical output. Advanced X work is deferred.

Intentionally excluded: general moderation/AutoMod (except individual ban notices), anti-raid, role assignment, welcome/leave automation, redeem codes, game calendars, suggestions/polls, recurring announcements, advanced analytics and YouTube/Twitch integrations.

---

<div align="center">

**YUUHI · COMMUNITY BOT**  
Private by design. Built for community management.

Developed by **yuuhi** · Discord: `yuuhi.yo`

</div>
