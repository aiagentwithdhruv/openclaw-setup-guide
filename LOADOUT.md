---
name: openclaw-setup-guide
version: 1.0.0
description: Self-hosted AI agent platform — VPS deployment, Telegram, free LLM providers, troubleshooting
author: AiwithDhruv
license: MIT
tier: free
last_verified: 2026-02-23
refresh_cadence: monthly
dependencies: []
platforms: [claude-code, cursor]
---

# OpenClaw Setup Guide — Agent Loadout

> Complete guide for deploying OpenClaw (open-source AI agent with 200K+ GitHub stars) on a VPS. Covers installation, configuration, channel setup, free LLM providers, customization, and every error you'll hit.

---

## What's Included

| File | Type | Purpose |
|------|------|---------|
| `README.md` | Context | Overview, quick start, cost breakdown |
| `INSTALL.md` | Runbook | Step-by-step VPS setup (beginner-friendly) |
| `LOCAL-INSTALL.md` | Runbook | Run on local machine |
| `TROUBLESHOOTING.md` | Runbook | Every error + exact fix |
| `CUSTOMIZATION.md` | Runbook | Change name, personality, add skills |
| `FREE-LLM-PROVIDERS.md` | Knowledge | All free/cheap AI model options |
| `prompts/` | Skill | Ready-to-use prompt templates |
| `configs/` | Skill | Example configuration files |

---

## Quick Reference

### Dhruv's Deployment
| Field | Value |
|-------|-------|
| **VPS** | Hostinger KVM 2 — Ubuntu 24.04, 2 CPU, 8GB RAM |
| **IP** | 72.61.115.79 |
| **SSH** | `ssh root@72.61.115.79` |
| **LLM** | Moonshot AI (Kimi K2.5) — FREE, 256K context |
| **Channel** | Telegram (Bot API) |
| **Gateway Port** | 18789 |
| **Dashboard** | `http://127.0.0.1:18789/#token=<token>` (via SSH tunnel) |
| **SSH Tunnel** | `ssh -N -L 18789:127.0.0.1:18789 root@72.61.115.79` |
| **Cost** | $0/month (Moonshot free + VPS already paid) |

### Common Commands
```bash
# Restart
cd ~/openclaw && docker compose down && fuser -k 18789/tcp && sleep 2 && docker compose up -d openclaw-gateway

# Fix permissions
chown -R 1000:1000 /root/.openclaw

# Fix stuck port
fuser -k 18789/tcp && fuser -k 18790/tcp

# Fix session locks
rm /root/.openclaw/agents/main/sessions/*.lock
```

---

## Self-Update Rules

| Event | Update | File |
|-------|--------|------|
| New LLM provider added | Add to providers list | `FREE-LLM-PROVIDERS.md` |
| New error discovered | Add fix | `TROUBLESHOOTING.md` |
| OpenClaw version update | Update install commands | `INSTALL.md` |
| New channel configured | Add setup steps | `CUSTOMIZATION.md` |
| VPS changed/renewed | Update IP and expiry | This file |

---

## Changelog

### v1.0.0 (2026-02-23)
- Initial loadout from existing 17-file guide
- Public GitHub repo: `aiagentwithdhruv/openclaw-setup-guide`
