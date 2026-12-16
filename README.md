<div align="center">

# ⚔️ WoW Tools

**World of Warcraft helpers:** Auction House price intelligence, guild profession tracking, and talent loadouts pulled from the big build sites.

[![Gold Bot](https://img.shields.io/badge/gold%20bot-archived-c69b3a?style=flat-square)](#what-it-is)
[![Guild Professions](https://img.shields.io/badge/guild%20professions-archived-6a9fd8?style=flat-square)](#what-it-is)
[![Web Loadouts](https://img.shields.io/badge/web%20loadouts-archived-a07ad8?style=flat-square)](#what-it-is)
[![Status](https://img.shields.io/badge/status-archived-6e7681?style=flat-square)](#current-iteration)
[![Vibe coded](https://img.shields.io/badge/built%20with-AI%20from%20my%20prompts-8957e5?style=flat-square)](https://xianith.com/#projects)

[xianith.com](https://xianith.com/#projects) · <s>wow.xianith.com</s> (archived) · [WebLoadouts addon](https://github.com/Xianith/WebLoadouts) · [ProfKnowledge addon](https://github.com/Xianith/ProfKnowledge)

</div>

> [!NOTE]
> **This is a showcase repository.** The WoW Tools hub and its three apps live in private repositories. This page describes what they were and how they were built. The in-game addons are public: see [WebLoadouts](https://github.com/Xianith/WebLoadouts) and [ProfKnowledge](https://github.com/Xianith/ProfKnowledge).

## What it is

WoW Tools was a hub at wow.xianith.com with one Discord login and a shared dashboard for three apps.

<img src=".github/assets/gold-leaderboard.jpg" alt="Gold Bot profession leaderboard" width="100%">

### 💰 Gold Bot

Real-time Auction House intelligence: three data sources fused into confidence scores, with buy and sell signals.

- TSM, Blizzard's live Auction House and Auctionator prices combined.
- Buy signals when items list 30% or more below market.
- A crafting leaderboard ranked by profit margin, and per-character craft recommendations.
- Upload TSM CSV exports or Auctionator scans; Battle.net character and profession sync.
- A Discord bot with `/price`, `/recommend` and `/leaderboard`.

### ⚔️ Guild Professions

Your whole guild's crafting coverage at a glance.

- A profession matrix with colour-coded skill levels across every member and warband.
- Characters grouped by player across all their alts.
- A per-profession breakdown of who has what, and how skilled they are.

### 📋 Web Loadouts

Curated talent builds from the top community sources for every spec.

- Builds scraped from Wowhead, Icy Veins and Archon, refreshed on a schedule.
- Filter by spec, role, hero talent and content type; copy the talent string or open it on Wowhead.
- Feeds the [WebLoadouts](https://github.com/Xianith/WebLoadouts) addon, which puts the builds straight into the in-game loadout dropdown.

## Current iteration

| Part | Status | What it is |
| --- | --- | --- |
| Hub and dashboard | Archived | Landing page, Discord login, dashboard, background jobs and admin pages |
| Gold Bot | Archived | Auction House prices, signals, leaderboard and Discord bot |
| Guild Professions | Archived | Guild profession tracker |
| Web Loadouts | Archived | Talent build scraper and browser |

- **Started:** February 2026 with Gold Bot. Web Loadouts followed in March 2026, then Guild Professions and the shared hub.
- **Archived:** 1 December 2026. wow.xianith.com now shows an archive notice.

## Built with

- **Languages:** TypeScript, Lua, JavaScript, HTML, Dockerfile
- **Back end:** Node.js, Fastify, Zod, Prisma, PostgreSQL, Redis (ioredis)
- **Front end:** React and Vite
- **Data:** Blizzard Battle.net API, TSM and Auctionator exports, scraping with Playwright and Cheerio, scheduled jobs with node-cron
- **Integrations:** discord.js bot, Discord login
- **Hosting:** Docker and nginx

## Feedback

WoW Tools is archived and no longer running, so it isn't taking bug reports. For the addons, use the issues on [WebLoadouts](https://github.com/Xianith/WebLoadouts/issues) or [ProfKnowledge](https://github.com/Xianith/ProfKnowledge/issues).

---

<sub>WoW Tools is a fan project and is not affiliated with Blizzard Entertainment. World of Warcraft is a trademark of Blizzard Entertainment.</sub>
