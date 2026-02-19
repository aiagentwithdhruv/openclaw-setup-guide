# OpenClaw Complete Setup Guide

**Your personal AI assistant that actually does things — running 24/7 on a VPS, accessible via WhatsApp, Telegram, and more.**

By [AIwithDhruv](https://www.linkedin.com/in/aiwithdhruv/) | [YouTube Demo](https://www.youtube.com/live/jQqFbps-Z0k)

---

## What is OpenClaw?

OpenClaw is an open-source AI agent (200k+ GitHub stars) that:
- Runs on **your own server** (VPS or local machine)
- Works through **WhatsApp, Telegram, Discord, Slack, iMessage** — apps you already use
- Actually **does things** — sends emails, manages calendar, browses the web, runs code
- Has **persistent memory** — remembers your conversations across sessions
- Costs **$0/month** with free LLM providers

**Think of it as Jarvis, but real and self-hosted.**

---

## What's in This Guide

| File | What It Covers |
|------|---------------|
| [INSTALL.md](INSTALL.md) | Step-by-step VPS setup (beginner-friendly) |
| [LOCAL-INSTALL.md](LOCAL-INSTALL.md) | Run OpenClaw on your own computer |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Every error you'll hit + exact fixes |
| [CUSTOMIZATION.md](CUSTOMIZATION.md) | Change name, personality, add skills |
| [FREE-LLM-PROVIDERS.md](FREE-LLM-PROVIDERS.md) | All free/cheap AI model options |
| [prompts/](prompts/) | Ready-to-use prompt templates |
| [configs/](configs/) | Example configuration files |

---

## Quick Overview

### System Requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| CPU | 1 vCPU | 2+ vCPU |
| RAM | 2 GB | 4+ GB |
| Disk | 10 GB | 20+ GB |
| OS | Ubuntu 22.04+ | Ubuntu 24.04 LTS |
| Docker | Required | Latest |

### Cost Breakdown

| Item | Cost |
|------|------|
| VPS (Hostinger KVM 2) | ~$10-15/month |
| LLM (Moonshot Kimi K2.5) | $0 (free) |
| Telegram | $0 |
| WhatsApp | $0 |
| **Total** | **~$10-15/month** |

You can run it for **$0/month** if you already have a VPS or run locally.

---

## Quick Start (5 Minutes)

If you know what you're doing:

```bash
# On your VPS (Ubuntu 24.04)
sudo apt update && sudo apt upgrade -y
apt install docker-compose-plugin -y
git clone https://github.com/openclaw/openclaw.git
cd openclaw
./docker-setup.sh
# Follow the wizard: pick Moonshot AI, enter API key, pick Telegram
# Fix permissions
chown -R 1000:1000 ~/.openclaw
# Start
docker compose up -d openclaw-gateway
```

For the full detailed guide, see [INSTALL.md](INSTALL.md).

---

## Support

- **Questions?** Reach out on [LinkedIn](https://www.linkedin.com/in/aiwithdhruv/)
- **Want us to set it up for you?** Book a call: [calendly.com/aiwithdhruv/makeaiworkforyou](https://calendly.com/aiwithdhruv/makeaiworkforyou)
- **OpenClaw Docs:** [docs.openclaw.ai](https://docs.openclaw.ai)
- **OpenClaw GitHub:** [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)

---

**Built by [AIwithDhruv](https://www.linkedin.com/in/aiwithdhruv/) — We implement AI that actually works.**
