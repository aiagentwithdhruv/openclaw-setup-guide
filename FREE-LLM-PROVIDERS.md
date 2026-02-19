# Free & Cheap LLM Providers for OpenClaw

**Run OpenClaw for $0/month with these free AI providers.**

---

## Provider Comparison

| Provider | Free Tier | Context Window | Quality | Best For |
|----------|-----------|---------------|---------|----------|
| **Moonshot AI (Kimi K2.5)** | $0 pricing | 256K | Great | Primary model (recommended) |
| **Google Gemini** | 1,500 req/day | 1M | Great | Vision, images, long context |
| **Groq** | Rate-limited | 128K | Good | Fast responses |
| **Cerebras** | Rate-limited | 128K | Good | Fast inference |
| **OpenRouter** | 50 req/day (free models) | Varies | Varies | Backup |
| **Euri API (Euron)** | 200K tokens/day | Varies | Good | Secondary model |
| **Ollama (local)** | Unlimited | Varies | Good | Privacy, offline use |

---

## Moonshot AI (Kimi K2.5) — RECOMMENDED

**Cost:** $0 (currently free)
**Context:** 256K tokens
**Sign up:** [platform.moonshot.ai](https://platform.moonshot.ai)

### Setup:
1. Create account at platform.moonshot.ai
2. Go to **API Keys** > Create new key
3. Copy the key (starts with `sk-`)
4. During OpenClaw onboard, select **Moonshot AI (Kimi K2.5)**
5. Select **Kimi API key (.ai)**
6. Paste your key

### Why recommended:
- Completely free right now
- 256K context (huge — fits entire books)
- Quality comparable to GPT-4o
- Fast responses

---

## Google Gemini (Free Tier)

**Cost:** Free (1,500 requests/day)
**Context:** 1M tokens (largest available)
**Get key:** [makersuite.google.com/app/apikey](https://makersuite.google.com/app/apikey)

### Best models:
- `gemini-2.5-flash` — Fast, cheap, good quality
- `gemini-2.5-pro` — Higher quality, slower
- `gemini-2.0-flash-exp` — Vision capable (analyze images)

### Setup in OpenClaw:
During onboard, select **Google** as provider, paste your API key.

---

## Groq (Free Tier)

**Cost:** Free (rate-limited)
**Context:** 128K tokens
**Sign up:** [console.groq.com](https://console.groq.com)

### Why Groq:
- Extremely fast inference (fastest available)
- Good for quick Q&A
- Rate limits may throttle heavy use

---

## Euri API (Euron)

**Cost:** 200,000 free tokens per day (resets midnight UTC)
**Format:** OpenAI-compatible
**Portal:** [euron.one/euri](https://euron.one/euri)
**Base URL:** `https://api.euron.one/api/v1/euri`

### Available models:
- `gemini-2.5-flash` — Best default
- `gpt-4.1-nano` — Ultra fast, very cheap
- `gemini-2.5-pro` — Highest quality
- `gemini-2.5-flash-lite-preview-06-17` — Fastest

### Setup:
Use as **Custom Provider** in OpenClaw with the Euri base URL.

---

## Ollama (Local — Unlimited)

**Cost:** $0 (runs on your hardware)
**Context:** Depends on model
**Download:** [ollama.com](https://ollama.com)

Run AI models locally on your VPS or computer:

```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Download a model
ollama pull llama3.3

# It runs on localhost:11434
```

During OpenClaw onboard, select **vLLM** or configure Ollama endpoint manually.

### Recommended local models:
- `llama3.3` — Best open-source quality
- `llama3.1:8b` — Fast, lightweight
- `qwen2.5:32b` — Great multilingual

**Note:** Running local models on a 2-CPU/8GB VPS will be slow. Better for beefy machines (16GB+ RAM).

---

## Cost Optimization Tips

### 1. Use Moonshot as Primary ($0)
Set Moonshot Kimi K2.5 as your default model. It's free and handles 95% of tasks.

### 2. Set Heartbeat to 6h+
Each heartbeat is a full API call. Default may be every few minutes — that burns tokens fast.

### 3. Reset Sessions After Big Tasks
A 50-message conversation sends 100K+ tokens of context with each new message. Start fresh sessions for new topics.

### 4. Use Local Memory Search
In dashboard Config, set `memorySearch.provider` to `local` to avoid embedding API costs.

### 5. Monitor Usage
- In Telegram: `/status` — shows cost estimate
- In Telegram: `/usage full` — detailed breakdown
- Dashboard: **Usage** in sidebar

---

## Mixing Providers

You can use multiple providers for different tasks:

| Task | Best Provider | Why |
|------|--------------|-----|
| General chat | Moonshot (free) | Zero cost |
| Image analysis | Gemini (free tier) | Vision capable |
| Fast Q&A | Groq (free) | Fastest inference |
| Complex reasoning | Gemini Pro or Claude | Highest quality |
| Privacy-sensitive | Ollama (local) | Data stays local |

Configure multiple providers in the dashboard under **Config > Models**.

---

**Start with Moonshot (free), add others as needed. You can always change later.**
