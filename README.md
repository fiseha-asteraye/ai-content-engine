# AI Content Engine (n8n + Claude)

An automated social media content system built with **n8n**. It finds trending topics, writes on-brand posts for several platforms with **Claude**, creates a matching image, asks a human for approval on **Telegram**, and publishes to **LinkedIn**. A second workflow delivers up to 6 daily **Reddit** post drafts from different fields, written to start discussions.

Built by **Fiseha Asteraye** ([HubX Digital](#about)) as a real working system for the agency's own brand, in December 2026.

---

## What it does

| Step | What happens | Tools |
|---|---|---|
| 1. Find topics | Reads 4 industry news feeds, keeps fresh articles it hasn't used, and Claude picks the 3 most useful ideas | RSS, Claude |
| 2. Write | One AI call writes a LinkedIn post, an X post, an Instagram caption, a Reddit draft and an image prompt in the brand voice | Claude + Structured Output Parser |
| 3. Create image | Generates a 1024x1024 image and saves it to Google Drive | OpenAI GPT-Image-2.5 Flare, Google Drive |
| 4. Approve | Sends the image and posts to Telegram with Approve / Decline buttons, then waits for the human decision | Telegram bot (human-in-the-loop) |
| 5. Publish | Publishes approved posts to LinkedIn with the image, then records the date and post link | LinkedIn |
| 6. Track | Every topic moves through `New → Drafted → Approved / Rejected → Published` in Google Sheets | Google Sheets |
| 7. Alert | Any failure sends a Telegram message with the workflow, node, error and a link | n8n Error Trigger |

## Workflows

| File | Schedule | Purpose |
|---|---|---|
| `workflows/topic-finder.json` | Mon & Thu, 7:00 | Collects news and adds 3 new topics to the Sheet |
| `workflows/content-engine-main.json` | Mon-Fri, 9:00 | Writes, illustrates, gets approval and publishes 1 post per day |
| `workflows/reddit-ideas.json` | Daily, 8:00 | Reads 6 news feeds (AI, tech, science, business, pop culture, entertainment) and sends up to 6 Reddit drafts from different fields for manual posting |
| `workflows/error-alerts.json` | On error | Telegram alert when any workflow fails |

### Architecture

```
Topic Finder ──adds rows (New)──▶ Google Sheet ──reads 1 New row──▶ Content Engine
                                                                     │
      Claude writes posts ◀──────────────────────────────────────────┘
            │
            ▼
   OpenAI image ─▶ Google Drive ─▶ Sheet (Drafted) ─▶ Telegram: Approve / Decline
                                                         │
                         ┌───────────────────────────────┴───────────────┐
                         ▼                                               ▼
           Approved ─▶ LinkedIn post ─▶ Sheet (Published)      Declined ─▶ Sheet (Rejected)
```

## Key techniques

- **Structured output:** Claude returns named fields (`linkedin_post`, `x_post`, `instagram_caption`, `reddit_post`, `image_prompt`) through n8n's Structured Output Parser, so each piece lands in its own Sheet column.
- **Brand voice in the system prompt:** role, audience, tone, "sound human" rules, a banned-phrase list and per-platform rules. It also has an honesty rule: no invented clients, stories or statistics.
- **Code-node JSON parsing:** for long multi-draft answers, Claude returns raw JSON and a small JavaScript Code node parses it into one item per draft (more reliable than the parser for long outputs).
- **Deduplication:** the "Remove Items Processed in Previous Executions" node remembers article links, so topics never repeat.
- **Human-in-the-loop:** Telegram "send and wait" with in-chat approval, restricted to one approver ID.
- **Loop Over Items (batch size 1):** drafts are approved one at a time, so each answer matches the right post.
- **Data handling across nodes:** `$('Node').item`, `$('Node').all()[$itemIndex]` and `$('Node').first()`, each used where pairing breaks (after image generation and wait nodes).
- **Binary data:** images are generated, uploaded, downloaded again and sent as files to Telegram and LinkedIn.
- **Error workflow** and **version-named publishing** for safe operation.

## Tech stack

n8n Cloud · Anthropic Claude (Haiku) · OpenAI image API · Google Sheets · Google Drive · Telegram Bot API · LinkedIn API · RSS

## Setup

1. Import the JSON files in `workflows/` into n8n (**Workflows → Import from file**).
2. Create these credentials in n8n and select them in the nodes:
   - Google Sheets and Google Drive (Sign in with Google)
   - Anthropic API key
   - OpenAI API key (image models)
   - Telegram bot token (from @BotFather)
   - LinkedIn ("Connect my account" on n8n Cloud)
3. Create a Google Sheet with a **Posts** tab:
   `ID | Date Added | Topic | Pillar | Source | Status | LinkedIn Post | X Post | Instagram Caption | Image Prompt | Image URL | Feedback | Publish Date | Post URL | Reddit Post`
   and a **Reddit Ideas** tab:
   `Date | Field | Title | Body | Suggested Subreddits | Source | Status`
4. Create a Google Drive folder for images.
5. Replace the placeholders in the nodes: `YOUR_SHEET_ID`, `YOUR_DRIVE_FOLDER_ID`, `YOUR_TELEGRAM_CHAT_ID`.
6. Set each workflow's time zone (**⋯ → Settings**), select the Error Alerts workflow as the error workflow, then publish.

> No API keys or personal IDs are included in this repository. Credentials are stored in n8n and are not exported with workflows.

## Documentation

Step-by-step build reports (what was built each day, why, every node's settings, problems and fixes) are in [`docs/`](docs/):

1. Project summary
2. Brand voice and multi-platform output
3. Topic Finder (RSS + AI topic selection)
4. AI images
5. Telegram approval
6. LinkedIn publishing, schedules, error alerts and Reddit Ideas
7. **Content Engine: full documentation** (every node, field and expression explained)

## Results

- First automated LinkedIn post published with its AI image on 18 December 2026, after Telegram approval.
- The Reddit Ideas workflow's first run produced 4 drafts in 4 fields (AI, cybersecurity, astronomy, embedded hardware).
- The schedule produces one post per weekday morning, and each one needs a single tap to approve.

## Screenshots

**Content Engine**

![Content Engine workflow](screenshots/content-engine-canvas.png)

**Topic Finder**

![Topic Finder workflow](screenshots/topic-finder-canvas.png)

**Reddit Ideas**

![Reddit Ideas workflow](screenshots/reddit-ideas-canvas.png)

**Error Alerts**

![Error Alerts workflow](screenshots/error-alerts-canvas.png)

## About

**Fiseha Asteraye**, founder of HubX Digital (branding, AI automation, online reputation and digital marketing).
Available for n8n and AI automation projects.
