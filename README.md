# competitor-content-intel

A YouTube + X competitor tracking skill for Claude Code / OpenClaw agents. Scans creators in your niche, finds top trending topics from the last 7 days, writes full video scripts in your voice, drafts an X article, creates Todoist tasks, and posts a Discord summary — all in one run.

## What it does

1. **Scrapes YouTube** — visits each competitor's channel, extracts videos from the last 7 days
2. **Searches X/Twitter** — pulls top posts by engagement using the X API v2
3. **Identifies top 3 topics** — ranks by engagement + novelty + your unique angle
4. **Writes 3 video scripts** — in YOUR voice, saved to Notion with hooks, outlines, thumbnail concepts
5. **Drafts 1 X article** — long-form, best topic, ready for review
6. **Creates Todoist tasks** — one per script + one for the X article review
7. **Posts Discord summary** — links only, no content dumped into chat

## Setup

You'll need:
- X/Twitter API v2 bearer token
- Notion integration token + a parent page ID for scripts
- Todoist API key + project ID
- Discord webhook or channel ID

See `SKILL.md` for full configuration and usage instructions.

## Running as a cron

Designed to run daily at 10 AM. The `state/trending-topics.json` output can feed into a downstream content-factory skill.

## Competitor list

Comes pre-loaded with 22 AI/coding/indie hacking creators. Edit the table in `SKILL.md` to match your niche.

## License

MIT
