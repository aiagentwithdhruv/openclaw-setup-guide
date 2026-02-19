# OpenClaw Local Installation — Run on Your Computer

**No VPS needed. Run OpenClaw directly on your Mac, Linux, or Windows machine.**

---

## When to Use Local vs VPS

| | Local | VPS |
|---|---|---|
| **Always on** | Only when your computer is on | 24/7 |
| **Cost** | $0 | $5-15/month |
| **Speed** | Fast (no network latency) | Slight delay |
| **Setup** | Easier | More steps |
| **Best for** | Testing, personal use | Production, demos, clients |

---

## Option A: Docker (Recommended)

### Prerequisites
- Docker Desktop installed ([docker.com](https://www.docker.com/products/docker-desktop/))
- Git installed

### Steps

```bash
# 1. Clone the repo
git clone https://github.com/openclaw/openclaw.git
cd openclaw

# 2. Run setup
./docker-setup.sh
```

Follow the same wizard as VPS install:
- Accept security warning: **Yes**
- Onboarding mode: **QuickStart**
- Provider: **Moonshot AI (Kimi K2.5)** (free)
- Channel: **Telegram** (easiest to start)

```bash
# 3. Start the gateway
docker compose up -d openclaw-gateway

# 4. Open dashboard
# It will automatically open in your browser, or go to:
# http://localhost:18789
```

### Stop/Start

```bash
# Stop
docker compose down

# Start again
docker compose up -d openclaw-gateway
```

---

## Option B: Node.js (Without Docker)

### Prerequisites
- Node.js 22+ ([nodejs.org](https://nodejs.org))
- Git installed

### Steps

```bash
# 1. Clone
git clone https://github.com/openclaw/openclaw.git
cd openclaw

# 2. Install dependencies
npm install

# 3. Build
npm run build

# 4. Run onboarding
node dist/index.js onboard

# 5. Start gateway
node dist/index.js gateway
```

---

## Accessing the Dashboard

When running locally, the dashboard opens automatically at:
```
http://localhost:18789
```

No SSH tunnel needed since you're on the same machine.

---

## WhatsApp on Local

```bash
# Docker method
docker compose run --rm openclaw-cli configure --section channels

# Node.js method
node dist/index.js configure --section channels
```

Select WhatsApp, scan the QR code with your phone.

**Note:** WhatsApp connection may drop when your computer sleeps. For always-on WhatsApp, use a VPS.

---

## Moving from Local to VPS Later

If you start locally and want to move to a VPS:

1. Copy your config: `~/.openclaw/` folder
2. Copy your workspace: `~/.openclaw/workspace/`
3. Set up VPS following [INSTALL.md](INSTALL.md)
4. Paste configs in the VPS `/root/.openclaw/`
5. Start the gateway

Your conversations, memory, and settings transfer with you.

---

**Need 24/7 uptime? Follow the [VPS Install Guide](INSTALL.md) instead.**
