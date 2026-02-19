# Configuration Examples

**Example OpenClaw config files for different use cases.**

---

## Available Configs

| Config | Use Case | Features |
|--------|---------|----------|
| [minimal.json](minimal.json) | Quick start | Moonshot + Telegram only |
| [personal-assistant.json](personal-assistant.json) | Personal use | Telegram + WhatsApp, memory, 6h heartbeat |
| [business-bot.json](business-bot.json) | Business/clients | Professional tone, pairing DM policy, 4h heartbeat |

---

## How to Use

These are **reference examples**, not drop-in replacements. Use them to understand the config structure.

### Option 1: Start Fresh with the Wizard (Recommended)
```bash
docker compose run --rm openclaw-cli onboard
```
The wizard creates a valid config file. Then tweak settings in the dashboard.

### Option 2: Use as Reference
1. Open the example that matches your use case
2. Compare with your existing config at `~/.openclaw/openclaw.json`
3. Add or modify settings in the **dashboard** (Config section)

### Option 3: Manual Config (Advanced)
```bash
# Backup your current config
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup

# Edit directly (careful!)
nano ~/.openclaw/openclaw.json

# Fix permissions after editing
chown -R 1000:1000 ~/.openclaw

# Restart
docker compose down && docker compose up -d openclaw-gateway
```

---

## Config File Location

| Install Type | Config Path |
|-------------|-------------|
| VPS (Docker) | `/root/.openclaw/openclaw.json` |
| Local (Docker) | `~/.openclaw/openclaw.json` |
| Local (Node.js) | `~/.openclaw/openclaw.json` |

---

## Key Settings Explained

| Setting | What It Does | Recommended |
|---------|-------------|-------------|
| `agents.defaults.name` | Your bot's display name | Your preferred name |
| `agents.defaults.model` | Default LLM model | `moonshot/kimi-k2.5` (free) |
| `agents.defaults.systemPrompt` | Bot personality/behavior | See [prompts/](../prompts/) |
| `gateway.bind` | Network binding | `loopback` (most secure) |
| `gateway.port` | Dashboard/API port | `18789` (default) |
| `heartbeat.every` | Wake-up interval | `6h` (saves tokens) |
| `heartbeat.timezone` | Your timezone | Your local timezone |
| `memory.enabled` | Persistent memory | `true` |
| `memorySearch.provider` | Memory search method | `local` (no API cost) |
| `dmPolicy` | Who can DM the bot | `open` (personal) or `pairing` (shared) |

---

## Important Notes

1. **Never share your config file publicly** — it contains API keys and tokens
2. **Always fix permissions** after manually editing: `chown -R 1000:1000 ~/.openclaw`
3. **Always restart** after config changes: `docker compose down && docker compose up -d openclaw-gateway`
4. **Prefer the dashboard** for config changes — it validates your input
5. **Back up before editing** manually: `cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup`

---

**Questions? Reach out on [LinkedIn](https://www.linkedin.com/in/aiwithdhruv/)**
