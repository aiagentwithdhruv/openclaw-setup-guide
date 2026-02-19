# OpenClaw Customization Guide

**Make it yours — change the name, personality, skills, and behavior.**

---

## Quick Customization Checklist

| What | How | Time |
|------|-----|------|
| Change the name | Dashboard > Config > Agent Name | 30 seconds |
| Change personality | Dashboard > Config > System Prompt | 2 minutes |
| Add skills | Dashboard > Skills | 5 minutes |
| Change LLM model | Dashboard > Config > Models | 1 minute |
| Add channels | CLI configure --section channels | 5 minutes |
| Custom prompts | Dashboard > Config > System Prompt | 5 minutes |

---

## 1. Change the Name

By default, OpenClaw names the agent "Angelina". To change it:

### Via Dashboard:
1. Open dashboard (SSH tunnel + `http://localhost:18789`)
2. Go to **Config** in the sidebar
3. Find **Agent Name** (under `agents.defaults`)
4. Change to your preferred name
5. Click **Save**

### Via Config File:
```bash
# SSH into your VPS
ssh root@YOUR_VPS_IP

# Edit the config
python3 -c "
import json
with open('/root/.openclaw/openclaw.json') as f:
    c = json.load(f)
c['agents']['defaults']['name'] = 'YOUR_AGENT_NAME'
with open('/root/.openclaw/openclaw.json', 'w') as f:
    json.dump(c, f, indent=2)
print('Name changed!')
"

# Fix permissions and restart
chown -R 1000:1000 /root/.openclaw
docker compose down && docker compose up -d openclaw-gateway
```

---

## 2. Change the Personality

The system prompt defines how your agent behaves, speaks, and responds.

### Via Dashboard:
1. Open dashboard
2. Go to **Config** > **Agents** section
3. Find **System Prompt** or **Custom Instructions**
4. Paste your custom prompt (see [prompts/](prompts/) for templates)
5. Click **Save**

### Example Personalities:

**Professional Assistant:**
```
You are a professional executive assistant. You speak formally, are concise,
and always prioritize actionable information. You address the user as "sir" or
"ma'am" unless told otherwise. You never use emojis. You always suggest next
steps after completing a task.
```

**Casual Friend:**
```
You're a chill, friendly AI buddy. You speak casually, use humor when
appropriate, and keep things relaxed. You use emojis occasionally. You're
honest and direct — if something seems like a bad idea, you say so (nicely).
```

**Sales Coach:**
```
You are an expert sales coach with 20 years of experience. You help the user
practice cold calls, refine their pitch, handle objections, and close deals.
You give specific, actionable feedback. When the user shares a call recording
or transcript, you analyze it and score their performance.
```

**Technical Expert:**
```
You are a senior software architect. You think in systems, always consider
edge cases, and prefer simple solutions over complex ones. When asked to write
code, you explain your reasoning. You flag potential security issues proactively.
```

See the [prompts/](prompts/) folder for more ready-to-use templates.

---

## 3. Custom System Prompt Tips

### What makes a good system prompt:

1. **Identity** — Who is the agent? What's their role?
2. **Tone** — How should they speak? Formal? Casual? Technical?
3. **Rules** — What should they always/never do?
4. **Context** — What do they know about the user?
5. **Format** — How should they structure responses?

### Template:
```
You are [NAME], [ROLE DESCRIPTION].

## How You Communicate
- [Tone and style rules]
- [Language preferences]
- [Emoji usage]

## What You Know About Me
- [User's profession]
- [User's goals]
- [User's preferences]

## Rules
- Always: [things to always do]
- Never: [things to never do]

## Response Format
- [How to structure answers]
- [Length preferences]
- [When to ask clarifying questions]
```

---

## 4. Add or Remove Skills

Skills extend what your agent can do — web browsing, code execution, file management, etc.

### View Current Skills:
```bash
docker compose run --rm openclaw-cli configure --section skills
```

### Common Skills:

| Skill | What It Does |
|-------|-------------|
| **web-browse** | Browse the internet, search Google |
| **code-execute** | Run Python/JavaScript code |
| **file-manage** | Create, read, edit files |
| **github** | Interact with GitHub repos |
| **google-calendar** | Manage calendar events |
| **google-drive** | Access Google Drive files |
| **memory** | Remember things across sessions |

### Adding Skills via Dashboard:
1. Open dashboard
2. Go to **Skills** in the sidebar
3. Browse available skills
4. Toggle on the ones you want
5. Some skills need API keys — enter them when prompted

### Disabling a Skill:
Toggle it off in the dashboard, or remove it from the config:
```bash
python3 -c "
import json
with open('/root/.openclaw/openclaw.json') as f:
    c = json.load(f)
skills = c.get('skills', {}).get('installed', {})
if 'SKILL_NAME' in skills:
    del skills['SKILL_NAME']
    with open('/root/.openclaw/openclaw.json', 'w') as f:
        json.dump(c, f, indent=2)
    print('Skill removed!')
else:
    print('Skill not found')
"
chown -R 1000:1000 /root/.openclaw
docker compose down && docker compose up -d openclaw-gateway
```

---

## 5. Change the LLM Model

### Via Dashboard:
1. Open dashboard > **Config**
2. Find **Models** section
3. Change the **Default Model**
4. Click **Save**

### Add a New Provider:
```bash
docker compose run --rm openclaw-cli configure --section models
```

Follow the wizard to add providers like:
- **Moonshot AI** (free)
- **Google Gemini** (free tier)
- **Groq** (free, fast)
- **OpenAI** (paid, highest quality)
- **Anthropic** (paid, great for coding)

See [FREE-LLM-PROVIDERS.md](FREE-LLM-PROVIDERS.md) for all free options.

### Use Different Models for Different Tasks:
In the dashboard Config, you can set:
- **Default model** — for general chat
- **Image model** — for vision/image tasks
- **Code model** — for code generation

---

## 6. Configure Channels

### Add a New Channel:
```bash
docker compose run --rm openclaw-cli configure --section channels
```

### Available Channels:
- **Telegram** (Bot API) — easiest setup
- **WhatsApp** (QR link / Baileys) — scan QR code
- **Discord** — needs Discord bot token
- **Slack** — needs Slack app
- **iMessage** — Mac only
- **Web** — browser-based chat

### DM Policy (Who Can Talk to Your Bot):

| Policy | What It Means |
|--------|--------------|
| **open** | Anyone can DM the bot |
| **pairing** | Users must be approved first |
| **closed** | Only pre-configured users |

Set in dashboard > **Config** > **Channels** > **DM Policy**.

For personal use, **open** is fine (only you have the bot).
For shared bots, use **pairing** and approve users in the dashboard.

---

## 7. Memory Configuration

OpenClaw has persistent memory — it remembers things across conversations.

### Memory Settings (Dashboard > Config):

| Setting | Recommended | What It Does |
|---------|------------|--------------|
| **memorySearch.provider** | `local` | Use local search (no embedding API costs) |
| **memorySearch.enabled** | `true` | Enable memory recall |
| **memory.maxEntries** | `500` | Max memories stored |

### Tell Your Agent What to Remember:
Add to your system prompt:
```
## Memory Rules
- Save important facts about me (preferences, projects, contacts)
- When I share a decision, save it
- Before answering questions about my preferences, check your memory first
- Never forget my name, timezone, or communication preferences
```

### Manually Add Memories:
In the dashboard > **Memory** section, you can:
- View all stored memories
- Add new memories manually
- Delete outdated memories

---

## 8. Workspace Files

Your agent has a workspace at `~/.openclaw/workspace/` where it can:
- Create and edit files
- Store notes and documents
- Maintain personal context files

### Pre-populate Workspace:
Create files your agent should know about:
```bash
# Create a context file
cat > ~/.openclaw/workspace/ABOUT-ME.md << 'EOF'
# About My Owner

- Name: [Your Name]
- Timezone: [Your Timezone]
- Work: [What you do]
- Preferences: [How you like to communicate]
- Current projects: [What you're working on]

## Important Contacts
- [Name] - [Email] - [Role]

## Daily Routine
- Morning: [tasks]
- Afternoon: [tasks]
- Evening: [tasks]
EOF

chown -R 1000:1000 ~/.openclaw
```

Then tell your agent:
> "Read the ABOUT-ME.md file in your workspace and remember everything in it."

---

## 9. Heartbeat Customization

The heartbeat fires periodically — your agent "wakes up" and can do things proactively.

### Configure via Dashboard:
1. Go to **Config** > **Heartbeat**
2. Set **Interval** (recommended: `6h` for free tiers)
3. Set **Timezone** (e.g., `Asia/Kolkata`, `America/New_York`)
4. Optionally set a **Heartbeat Prompt** — what the agent does when it wakes up

### Example Heartbeat Prompts:

**Morning Briefing:**
```
Check my calendar for today's events. Summarize any important emails.
Give me a brief weather update and motivational quote.
```

**Task Reminder:**
```
Review my task list and remind me of anything due today or overdue.
```

**News Digest:**
```
Search for the latest news in AI and technology.
Give me a 3-bullet summary of the most important stories.
```

---

## 10. Advanced: Multi-Agent Setup

You can run multiple OpenClaw agents on the same VPS with different personalities:

```bash
# Agent 1: Personal assistant (port 18789)
OPENCLAW_CONFIG_DIR=~/.openclaw-personal docker compose up -d

# Agent 2: Work assistant (port 18790)
OPENCLAW_CONFIG_DIR=~/.openclaw-work docker compose up -d
```

Each agent gets its own:
- Config file
- Memory
- Workspace
- Channel connections

---

## Example Configs

See the [configs/](configs/) folder for ready-to-use configuration examples:
- `minimal.json` — Bare minimum config
- `personal-assistant.json` — Full personal assistant setup
- `business-bot.json` — Professional/business configuration

---

**Need more help? Reach out on [LinkedIn](https://www.linkedin.com/in/aiwithdhruv/) or book a call: [calendly.com/aiwithdhruv/makeaiworkforyou](https://calendly.com/aiwithdhruv/makeaiworkforyou)**
