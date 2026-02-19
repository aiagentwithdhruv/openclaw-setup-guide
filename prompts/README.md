# Prompt Templates

**Ready-to-use personality templates for OpenClaw. Copy, customize, paste.**

---

## Available Templates

| Template | Best For | File |
|----------|---------|------|
| **Personal Assistant** | Daily productivity, task management | [personal-assistant.md](personal-assistant.md) |
| **Business Professional** | Entrepreneurs, client management, sales | [business-professional.md](business-professional.md) |
| **Coding Assistant** | Developers, debugging, building software | [coding-assistant.md](coding-assistant.md) |
| **Sales Coach** | Sales reps, call prep, objection handling | [sales-coach.md](sales-coach.md) |
| **Creative Writer** | Content creation, LinkedIn, email copy | [creative-writer.md](creative-writer.md) |
| **Research Analyst** | Market research, competitive analysis | [research-analyst.md](research-analyst.md) |

---

## How to Use Any Template

1. Open the template file
2. Copy the text inside the ` ``` ` code block
3. Replace all `[BRACKETED]` items with your info
4. Open your OpenClaw dashboard > **Config** > **System Prompt**
5. Paste and save
6. Restart the gateway: `docker compose down && docker compose up -d openclaw-gateway`

---

## Mix and Match

You can combine sections from different templates. For example:
- Use the **Personal Assistant** base + add the **Sales Coach** call prep section
- Use the **Business Professional** base + add the **Creative Writer** content framework
- Use the **Coding Assistant** base + add the **Research Analyst** technology research section

Just paste the relevant sections together into one system prompt.

---

## Create Your Own

Use this minimal template as a starting point:

```
You are [NAME], [ROLE].

## Communication Style
- [How you want the agent to talk]

## What You Know About Me
- [Key facts about you]

## Responsibilities
- [What the agent should help with]

## Rules
- Always: [things to always do]
- Never: [things to never do]
```

The more specific you are, the better your agent performs.

---

**Share your custom prompts! Reach out on [LinkedIn](https://www.linkedin.com/in/aiwithdhruv/)**
