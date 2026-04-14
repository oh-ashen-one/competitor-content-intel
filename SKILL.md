---
name: competitor-content-intel
description: "Weekly competitor tracking and content pipeline. Scans YouTube channels and X accounts for creators in a specified niche, identifies top trending topics from the last 7 days, writes video scripts matching the user's voice and style, drafts one long-form X article, creates Todoist tasks, and posts a summary to Discord. Use when the user wants to automate weekly competitor research, generate content ideas from trending topics, build a content calendar from competitor activity, or run a full content pipeline across YouTube, X, Notion, Todoist, and Discord."
---

# Competitor Content Intel — Full Content Pipeline

Scrapes competitor YouTube channels and X accounts, identifies the top 3 trending topics from the last 7 days, writes 3 video scripts in the user's voice to Notion, drafts one long-form X article, creates Todoist tasks, and posts a Discord summary.

## Setup

Configure the following environment variables before running:

```bash
# Required API keys (set in .secrets/ directory or as env vars)
X_BEARER_TOKEN=           # Twitter/X API v2 bearer token (developer.twitter.com)
NOTION_API_KEY=           # Notion integration token (notion.so/my-integrations)
TODOIST_API_KEY=          # Todoist REST API token (todoist.com/app/settings/integrations)
DISCORD_CHANNEL_ID=       # Discord channel ID to post summaries to
NOTION_SCRIPTS_PARENT_ID= # Notion page ID where video scripts will be created
NOTION_SWIPE_FILE_ID=     # Notion page ID containing voice/style swipe files (optional)
TODOIST_PROJECT_ID=       # Todoist project ID for content tasks
TODOIST_SECTION_ID=       # Todoist section ID (optional)
```

## Competitors to Track

Edit the competitor list to match the target niche. See [competitors.md](competitors.md) for the default list of AI/coding/indie hacking creators.

The competitor list should be a markdown table with columns: Creator, YouTube Channel, X Handle. The more targeted the list, the better the topic recommendations.

## Channel Profile

Update this section with the target channel's details before running:

```
Channel: YOUTUBE_HANDLE
Subscribers: COUNT
Niche: [e.g. AI tools, SaaS, coding tutorials, crypto]
Top performing content: [e.g. tool comparisons, hands-on builds, tutorials]
Style: [e.g. casual, technical, documentary]
X handle: X_HANDLE
X followers: COUNT
```

The agent uses this profile to match the creator's voice and competitive position when writing scripts.

---

## Step 1 — YouTube Research (last 7 days only)

For each competitor, use `web_fetch` on their YouTube channel's videos tab:
`https://www.youtube.com/@{handle}/videos`

Extract: video title, view count, publish date, URL. **Only include videos published in the last 7 days.** Skip anything older.

Pick the 1-2 highest-view videos per creator. If a creator posted nothing in the last 7 days, skip them.

**Validation**: Confirm at least 1 competitor returned results. If all fetches fail, log the error to `./state/errors.json` and halt — downstream steps depend on this data.

## Step 2 — X Research (last 7 days, X API only)

**Use the X API directly. Do NOT use web_search for X data — it returns unreliable results.**

```bash
# Broad topic sweep — customize keywords for the target niche
curl -s -X GET "https://api.twitter.com/2/tweets/search/recent?query=KEYWORD_1%20OR%20KEYWORD_2%20OR%20KEYWORD_3&max_results=50&tweet.fields=public_metrics,created_at,author_id&sort_order=relevancy" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"

# Per-creator lookup
curl -s -X GET "https://api.twitter.com/2/tweets/search/recent?query=from%3A{handle}&max_results=10&tweet.fields=public_metrics,created_at&sort_order=relevancy" \
  -H "Authorization: Bearer $X_BEARER_TOKEN"
```

Pull top posts by likes. Note topic, engagement, and why it performed.

**Validation**: Check HTTP status on each API call. If `$X_BEARER_TOKEN` is missing or the API returns 401/403, halt with an error — do not proceed with partial X data.

## Step 3 — Identify Top 3 Topics

After pulling YouTube + X data, identify the 3 topics with the most engagement this week. For each:
- What is the specific angle?
- Why is it performing? (novelty, controversy, tutorial demand)
- What is the creator's unique version? (what do they have that competitors don't — access, receipts, live builds, real numbers)

Write to a local state file for handoff to downstream steps:

```bash
mkdir -p ./state
python3 << PYEOF
import json, datetime
topics = [
    {"title": "TOPIC_1", "source": "SOURCE / PLATFORM", "url": "URL"},
    {"title": "TOPIC_2", "source": "SOURCE / PLATFORM", "url": "URL"},
    {"title": "TOPIC_3", "source": "SOURCE / PLATFORM", "url": "URL"},
]
data = {"updatedAt": datetime.datetime.utcnow().strftime('%Y-%m-%dT%H:%M:%SZ'), "topics": topics}
json.dump(data, open('./state/trending-topics.json', 'w'), indent=2)
print("Written")
PYEOF
```

## Step 4 — Load Creator Voice (MANDATORY before writing anything)

Before writing a single word:

1. Read the creator's voice/style guide (a SKILL.md or markdown file describing tone, vocabulary, sentence structure, hooks, and what to avoid)
2. Pull swipe files — examples of the creator's best performing content

```bash
# If stored in Notion:
curl -s "https://api.notion.com/v1/blocks/$NOTION_SWIPE_FILE_ID/children" \
  -H "Authorization: Bearer $NOTION_API_KEY" \
  -H "Notion-Version: 2022-06-28"
```

Apply hook patterns and structural patterns from the swipe files. Skipping this step produces generic scripts — the pipeline's value is content that matches the creator's voice.

## Step 5 — Write Video Scripts in Notion (3 scripts)

For each of the 3 topics, create a Notion page under `$NOTION_SCRIPTS_PARENT_ID`.

**Script page structure:**
- **Date + Why Now** — today's date, why this topic is hot this specific week
- **Title** — punchy, search-optimized YouTube title
- **Hook (first 30 seconds)** — must match a pattern from the swipe files. Never generic.
- **Outline** — 6-8 bullet points (talking points, not word-for-word)
- **CTA** — what to say at the end
- **Thumbnail concept** — one sentence
- **Why it'll perform** — the creator's unique angle vs the competitor version
- **Original inspiration** — embed the competitor video/tweet that sparked the idea

### Embedding Links (MANDATORY for tweets and YouTube links)

Never paste raw URLs. Use Notion embed blocks:

```json
{
  "object": "block",
  "type": "embed",
  "embed": { "url": "TWEET_OR_YOUTUBE_URL" }
}
```

Use `"type": "embed"` for Twitter/X posts and YouTube videos.
Use plain paragraph text for regular article links.

### Notion API — Create Script Page:
```bash
curl -s -X POST "https://api.notion.com/v1/pages" \
  -H "Authorization: Bearer $NOTION_API_KEY" \
  -H "Notion-Version: 2022-06-28" \
  -H "Content-Type: application/json" \
  -d '{
    "parent": {"page_id": "'"$NOTION_SCRIPTS_PARENT_ID"'"},
    "properties": {"title": {"title": [{"text": {"content": "TITLE"}}]}},
    "children": [BLOCKS]
  }'
```

Save the returned page ID for each script.

**Validation**: Verify each Notion API response returns a valid page `id`. Save all IDs to `./state/script-ids.json` immediately — if the session dies mid-run, completed scripts are recoverable.

## Step 6 — Write X Article Draft (ONE only — best topic)

Pick the ONE topic with the most depth, strongest opinion, or clearest how-to. The test: "could someone learn something real just from reading this?"

### X Article Rules:
- **Single long-form post** — never a thread, never hashtags, never links in the body
- **Match the creator's voice** from the swipe files exactly — no corporate language or hedging
- **Hook first line**, short paragraphs, technical but readable, real numbers/examples
- **Minimum 800 characters** — go deep technically, teach something concrete, punchy closer

### Paid Tier Suggestion (optional)

If the creator has a paid subscription tier, add a callout at the bottom of each script page suggesting what to put behind the paywall. Rule: 99% is free (concept, explanation, how-to). Paid = the actual artifact (file, template, config, exact prompt).

### Create X article as child page under the chosen script page:

```bash
curl -s -X POST "https://api.notion.com/v1/pages" \
  -H "Authorization: Bearer $NOTION_API_KEY" \
  -H "Notion-Version: 2022-06-28" \
  -H "Content-Type: application/json" \
  -d '{
    "parent": {"page_id": "CHOSEN_SCRIPT_PAGE_ID"},
    "properties": {"title": {"title": [{"text": {"content": "[X ARTICLE] TITLE"}}]}},
    "children": [BLOCKS]
  }'
```

## Step 7 — Create Todoist Tasks

```bash
# 3 script tasks (one per video):
curl -s -X POST "https://api.todoist.com/rest/v2/tasks" \
  -H "Authorization: Bearer $TODOIST_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "🎬 TITLE",
    "description": "Script: NOTION_URL",
    "project_id": "'"$TODOIST_PROJECT_ID"'",
    "section_id": "'"$TODOIST_SECTION_ID"'",
    "due_string": "today"
  }'

# 1 X article review task:
curl -s -X POST "https://api.todoist.com/rest/v2/tasks" \
  -H "Authorization: Bearer $TODOIST_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "🐦 review x article — CHOSEN_TITLE",
    "description": "X article draft: X_DRAFT_URL",
    "project_id": "'"$TODOIST_PROJECT_ID"'",
    "due_string": "today"
  }'
```

## Step 8 — Post to Discord

Post a single message to `$DISCORD_CHANNEL_ID`.

**Format — links only, no content dumped into Discord:**

```
content pipeline ran ✅

**{topic 1 title}** — 📝 {notion_url}
**{topic 2 title}** — 📝 {notion_url}
**{topic 3 title}** — 📝 {notion_url} + 🐦 x article: {x_draft_url}

nothing posted. x article ready for review.
```

---

## Rules

- **7 days max** — nothing older. Trending content is perishable.
- **X API only** — never use web_search for X/Twitter data.
- **Load creator voice before writing** — every single run, no exceptions.
- **Embed tweets and YouTube links** — never raw URLs in Notion.
- **Never write a thread** — one X post only, always.
- **Never post to X directly** — Notion drafts only. Human reviews and approves.
- **Max 3 topics per run** — quality over quantity.
- **One X article draft** — pick the best topic, write one post.
- **Save script IDs to state file** before posting to Discord — ensures output is recoverable if the session dies.
- **One message to Discord** — combine all output into a single message.
- **10 minute hard limit** — if not done in 10 minutes, post whatever is completed and stop.

## Running as a Cron

This skill is designed to run daily via a cron job. Example OpenClaw cron config:

```json
{
  "name": "competitor-content-intel",
  "schedule": { "kind": "cron", "expr": "0 10 * * *", "tz": "America/Chicago" },
  "payload": {
    "kind": "agentTurn",
    "message": "Run the competitor-content-intel skill. Research competitors, identify top 3 topics from the last 7 days, write 3 video scripts and 1 X article draft to Notion, create Todoist tasks, post summary to Discord.",
    "timeoutSeconds": 600
  },
  "sessionTarget": "isolated"
}
```

## File Structure

```
competitor-content-intel/
├── SKILL.md            ← this file
├── competitors.md      ← editable competitor list (YouTube + X handles)
└── state/
    ├── trending-topics.json   ← output from Step 3, input to content-factory
    ├── script-ids.json        ← Notion page IDs written after Step 5
    └── errors.json            ← logged errors from failed API calls
```

The `state/trending-topics.json` file is designed to be consumed by a downstream content-factory skill or cron for chaining pipelines.
