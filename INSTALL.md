# OpenClaw VPS Installation — Complete Step-by-Step Guide

**Beginner-friendly. Every step explained. Every error covered.**

---

## Step 0: Get a VPS

You need a Virtual Private Server. Recommended providers:

| Provider | Plan | Price | Specs |
|----------|------|-------|-------|
| **Hostinger** (recommended) | KVM 2 | ~$10-15/mo | 2 CPU, 8GB RAM, 100GB disk |
| DigitalOcean | Basic Droplet | $12/mo | 2 CPU, 2GB RAM, 50GB disk |
| Hetzner | CX22 | ~$5/mo | 2 CPU, 4GB RAM, 40GB disk |
| Vultr | Cloud Compute | $12/mo | 2 CPU, 2GB RAM, 55GB disk |

**Choose:** Ubuntu 24.04 LTS as the OS.

Once created, note your:
- **IP address** (e.g., `72.61.115.79`)
- **Root password** or SSH key

---

## Step 1: Connect to Your VPS

**Option A: SSH from terminal (Mac/Linux)**
```bash
ssh root@YOUR_VPS_IP
```

**Option B: Web terminal**
Most VPS providers have a browser-based terminal. Use that if SSH feels intimidating.

---

## Step 2: Update the System

```bash
sudo apt update && sudo apt upgrade -y
```

This takes 1-2 minutes. If it asks about a **kernel upgrade**, say yes.

**If you see "Pending kernel upgrade":**
```bash
reboot
```
Wait 30-60 seconds, then reconnect:
```bash
ssh root@YOUR_VPS_IP
```

---

## Step 3: Install Docker

Check if Docker is already installed:
```bash
docker --version
```

If not installed:
```bash
curl -fsSL https://get.docker.com | sh
```

If it says "Docker already exists", press `Ctrl+C` to cancel — you're good.

**Install Docker Compose plugin** (often missing):
```bash
apt install docker-compose-plugin -y
```

**Verify both work:**
```bash
docker --version
docker compose version
```

You should see version numbers for both. If `docker compose` says "unknown command", the plugin didn't install — run the `apt install` line again.

---

## Step 4: Clone OpenClaw

```bash
cd ~
git clone https://github.com/openclaw/openclaw.git
cd openclaw
```

This downloads the OpenClaw code. Takes about 30 seconds.

---

## Step 5: Run the Setup Wizard

```bash
./docker-setup.sh
```

This does three things:
1. Builds the Docker image (takes 2-5 minutes)
2. Runs the onboarding wizard
3. Generates your security tokens

### During the wizard:

**"I understand this is powerful and inherently risky. Continue?"**
- Select **Yes**

**"Onboarding mode"**
- Select **QuickStart**

**"Model/auth provider"**
- Select **Moonshot AI (Kimi K2.5)** — this is FREE
- You'll need a Moonshot API key (see [FREE-LLM-PROVIDERS.md](FREE-LLM-PROVIDERS.md))

**"Moonshot AI auth method"**
- Select **Kimi API key (.ai)**

**"Enter Moonshot API key"**
- Paste your API key from [platform.moonshot.ai](https://platform.moonshot.ai)

**"Default model"**
- Select **Keep current (moonshot/kimi-k2.5)**

**"Select channel"**
- Select **Telegram (Bot API)** to start
- Enter your Telegram bot token (see Step 6 below)

**"Show Homebrew install command?"**
- Select **No** (Homebrew is for Mac, not VPS)

**"Configure skills?"**
- Select **Yes** (some may fail — that's OK)

**For any optional API keys (Google Places, etc.):**
- Select **No** for all — add them later

### If you hit a permission error:

```
Error: EACCES: permission denied, mkdir '/home/node/.openclaw/agents/main/agent'
```

**Fix it:**
```bash
mkdir -p /root/.openclaw/agents/main/agent
mkdir -p /root/.openclaw/workspace
chown -R 1000:1000 /root/.openclaw
```

Then run the wizard again:
```bash
docker compose run --rm openclaw-cli onboard
```

---

## Step 6: Create a Telegram Bot

1. Open Telegram on your phone
2. Search for **@BotFather** and message it
3. Send `/newbot`
4. Choose a name (e.g., "My AI Assistant")
5. Choose a username (must end in "bot", e.g., "myai_assistant_bot")
6. **Copy the bot token** it gives you (looks like `1234567890:ABCdefGhIjKlMnOpQrStUvWxYz`)
7. Paste this token when the wizard asks

---

## Step 7: Fix Permissions (Important!)

After the wizard completes, always run:

```bash
chown -R 1000:1000 /root/.openclaw
```

This is the #1 reason OpenClaw crashes. The Docker container runs as user `node` (UID 1000) but the files are owned by `root`. This command fixes that.

---

## Step 8: Start OpenClaw

```bash
docker compose up -d openclaw-gateway
```

**If you get "address already in use":**
```bash
fuser -k 18789/tcp && fuser -k 18790/tcp && sleep 2
docker compose up -d openclaw-gateway
```

**Verify it's running:**
```bash
docker compose ps
```

You should see:
```
STATUS: Up X seconds
```

If it says "Restarting", see [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

---

## Step 9: Test It!

Open Telegram, find your bot, and send **"Hello"**.

It should reply! If it doesn't, wait 30 seconds and try again. If still nothing:
```bash
docker compose logs --tail 20 openclaw-gateway
```

---

## Step 10: Access the Dashboard

The dashboard lets you configure everything via a web UI.

**From your local computer (Mac/Linux):**
```bash
ssh -N -L 18789:127.0.0.1:18789 root@YOUR_VPS_IP
```

Keep this terminal open. Then open your browser:
```
http://localhost:18789
```

It will ask for a token — this was generated during setup. Find it:
```bash
cat ~/openclaw/.env | grep OPENCLAW_GATEWAY_TOKEN
```

The dashboard URL with token looks like:
```
http://localhost:18789/#token=YOUR_TOKEN_HERE
```

---

## Step 11: Add WhatsApp (Optional)

```bash
docker compose run --rm openclaw-cli configure --section channels
```

Select **WhatsApp (QR link)** from the list. It will show a QR code in your terminal.

On your phone: **WhatsApp > Settings > Linked Devices > Link a Device** > Scan the QR code.

After linking, restart the gateway:
```bash
docker compose down && fuser -k 18789/tcp && sleep 2 && docker compose up -d openclaw-gateway
```

---

## Step 12: Configure Heartbeat (Save Tokens)

The heartbeat fires periodically and uses tokens. Set it to every 6 hours:

1. Open the dashboard (Step 10)
2. Go to **Config** in the sidebar
3. Search for **Heartbeat**
4. Set **Every** to `6h`
5. Set **Timezone** to your timezone (e.g., `Asia/Kolkata`)
6. Click **Save**

---

## You're Done!

Your AI assistant is now running 24/7. It will:
- Respond on Telegram (and WhatsApp if connected)
- Remember conversations across sessions
- Run even when your computer is off

### Useful commands to remember:

```bash
# Check if OpenClaw is running
docker compose ps

# View recent logs
docker compose logs --tail 30 openclaw-gateway

# Restart OpenClaw (safe method)
docker compose down && fuser -k 18789/tcp && sleep 2 && docker compose up -d openclaw-gateway

# Open configuration
docker compose run --rm openclaw-cli configure
```

---

## What's Next?

- [CUSTOMIZATION.md](CUSTOMIZATION.md) — Change the name, personality, add skills
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — Fix common issues
- [FREE-LLM-PROVIDERS.md](FREE-LLM-PROVIDERS.md) — Explore free AI model options
- [prompts/](prompts/) — Ready-to-use prompt templates

---

**Need help? Reach out on [LinkedIn](https://www.linkedin.com/in/aiwithdhruv/) or book a call: [calendly.com/aiwithdhruv/makeaiworkforyou](https://calendly.com/aiwithdhruv/makeaiworkforyou)**
