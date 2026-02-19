# OpenClaw Troubleshooting Guide

**Every error you'll encounter + exact fix. Tested and verified.**

---

## Quick Reference

| Error | One-Line Fix |
|-------|-------------|
| Permission denied (EACCES) | `chown -R 1000:1000 ~/.openclaw` |
| Port already in use | `fuser -k 18789/tcp && fuser -k 18790/tcp` |
| Session file locked | `rm ~/.openclaw/agents/main/sessions/*.lock` |
| Container restarting | `docker compose logs --tail 20 openclaw-gateway` |
| docker compose not found | `apt install docker-compose-plugin -y` |
| Dashboard won't connect | Use SSH tunnel (see below) |
| Config invalid | `docker compose run --rm openclaw-cli configure` |

---

## Error 1: Permission Denied (EACCES)

### What it looks like:
```
Error: EACCES: permission denied, mkdir '/home/node/.openclaw/agents/main/agent'
```
or
```
Error: EPERM: operation not permitted, chmod '/home/node/.openclaw/agents/main/agent/auth-profiles.json'
```

### Why it happens:
OpenClaw runs inside Docker as the `node` user (UID 1000), but your files are owned by `root` (UID 0). The node user can't read/write root's files.

### Fix:
```bash
chown -R 1000:1000 ~/.openclaw
```

This changes ownership to match the Docker user. Run this **every time** you manually edit files in `~/.openclaw/`.

### Prevent it:
Always modify OpenClaw config through the dashboard or CLI, not by manually editing files as root.

---

## Error 2: Port Already in Use

### What it looks like:
```
Error response from daemon: failed to bind host port for 0.0.0.0:18789: address already in use
```

### Why it happens:
A previous OpenClaw instance (or another process) is still holding port 18789. Common after crashes.

### Fix:
```bash
# Kill whatever is on port 18789
fuser -k 18789/tcp
fuser -k 18790/tcp

# Wait a moment
sleep 2

# Start OpenClaw
docker compose up -d openclaw-gateway
```

### Nuclear option (if port keeps coming back):
```bash
# Find what's using the port
lsof -i :18789

# If it shows docker-pr, the container IS running — check with:
docker compose ps

# If it shows something else, kill by PID:
kill -9 <PID_NUMBER>
```

---

## Error 3: Session File Locked

### What it looks like:
```
Agent failed before reply: session file locked (timeout 10000ms): pid=7
/home/node/.openclaw/agents/main/sessions/xxxxx.jsonl.lock
```

### Why it happens:
A previous agent timed out but didn't release the lock file. Stale lock.

### Fix:
```bash
# Remove all lock files
rm ~/.openclaw/agents/main/sessions/*.lock

# Restart
docker compose down && docker compose up -d openclaw-gateway
```

---

## Error 4: Container Keeps Restarting

### What it looks like:
```
docker compose ps
STATUS: Restarting (1) 22 seconds ago
```

### Why it happens:
Usually an invalid config file. The container starts, reads bad config, crashes, Docker restarts it (loop).

### Fix:

**Step 1: Check the error**
```bash
docker compose logs --tail 20 openclaw-gateway
```

**Step 2: Common causes:**

If you see `models.providers.gemini.auth: Invalid input`:
```bash
# Remove the broken provider from config
python3 -c "
import json
with open('$HOME/.openclaw/openclaw.json') as f:
    c = json.load(f)
if 'gemini' in c.get('models', {}).get('providers', {}):
    del c['models']['providers']['gemini']
if 'gemini:default' in c.get('auth', {}).get('profiles', {}):
    del c['auth']['profiles']['gemini:default']
with open('$HOME/.openclaw/openclaw.json', 'w') as f:
    json.dump(c, f, indent=2)
print('Fixed!')
"
```

If you see `imageModel: expected object, received string`:
```bash
# Fix imageModel format in config
python3 -c "
import json
with open('$HOME/.openclaw/openclaw.json') as f:
    c = json.load(f)
img = c.get('agents', {}).get('defaults', {}).get('imageModel', '')
if isinstance(img, str) and img:
    c['agents']['defaults']['imageModel'] = {'primary': img}
    with open('$HOME/.openclaw/openclaw.json', 'w') as f:
        json.dump(c, f, indent=2)
    print('Fixed!')
else:
    print('imageModel looks OK')
"
```

**Step 3: Restart**
```bash
docker compose down && docker compose up -d openclaw-gateway
```

---

## Error 5: docker compose Not Found

### What it looks like:
```
docker: unknown command: docker compose
```

### Fix:
```bash
apt install docker-compose-plugin -y
```

Verify:
```bash
docker compose version
```

---

## Error 6: Dashboard Won't Connect

### What it looks like:
```
disconnected (1008): control ui requires HTTPS or localhost (secure context)
```

### Why it happens:
The dashboard uses WebSockets which require HTTPS when accessed over the internet. Plain HTTP (`http://YOUR_IP:18789`) doesn't work.

### Fix Options:

**Option A: SSH Tunnel (quick, always works)**

From your local machine (not the VPS):
```bash
ssh -N -L 18789:127.0.0.1:18789 root@YOUR_VPS_IP
```

Keep this terminal open. Access via:
```
http://localhost:18789/#token=YOUR_TOKEN
```

**Option B: Nginx + SSL (permanent)**

```bash
# Install nginx and certbot
apt install nginx certbot python3-certbot-nginx -y

# Point a domain to your VPS IP (e.g., openclaw.yourdomain.com)
# Then:
certbot --nginx -d openclaw.yourdomain.com
```

Configure nginx to proxy to port 18789.

---

## Error 7: Gateway Failed / Token Mismatch

### What it looks like:
```
Gateway failed: gateway closed (1008): unauthorized: device token mismatch
```

### Fix:
```bash
docker compose down && docker compose up -d openclaw-gateway
```

If persists, regenerate gateway token:
```bash
docker compose run --rm openclaw-cli configure --section gateway
```

---

## Error 8: WhatsApp "Unsupported channel"

### What it looks like:
```
Unknown channel: whatsapp
```
or
```
Channel login failed: Error: Unsupported channel: whatsapp
```

### Why it happens:
WhatsApp wasn't added during onboarding.

### Fix:
```bash
docker compose run --rm openclaw-cli configure --section channels
```

Select WhatsApp from the list, scan QR code, then restart:
```bash
docker compose down && fuser -k 18789/tcp && sleep 2 && docker compose up -d openclaw-gateway
```

---

## Error 9: Angelina Not Responding on Telegram

### Checklist:

1. **Is the container running?**
```bash
docker compose ps
# Should show "Up" status
```

2. **Check logs for errors:**
```bash
docker compose logs --tail 30 openclaw-gateway
```

3. **Is Telegram configured?**
```bash
cat ~/.openclaw/openclaw.json | python3 -c "import sys,json; c=json.load(sys.stdin); print(c.get('channels',{}).get('telegram',{}))"
```

4. **Bot token correct?** Go to @BotFather on Telegram, send `/mybots`, check the token matches.

5. **DM Policy?** If set to "pairing", you need to approve yourself first. In dashboard > Channels, approve your Telegram user ID.

---

## Error 10: "systemctl --user unavailable" in Docker

### What it looks like:
```
Error: systemctl --user unavailable: spawn systemctl EACCES
```

### Why it happens:
You ran a daemon/service command inside Docker. systemctl doesn't work in containers.

### Fix:
This is harmless — ignore it. Use `docker compose` commands instead of systemctl to manage OpenClaw.

---

## Master Restart Sequence

When all else fails, this restart sequence fixes 95% of issues:

```bash
# Stop everything
cd ~/openclaw
docker compose down

# Kill any stuck processes
fuser -k 18789/tcp 2>/dev/null
fuser -k 18790/tcp 2>/dev/null

# Clear stale locks
rm -f ~/.openclaw/agents/main/sessions/*.lock

# Fix permissions
chown -R 1000:1000 ~/.openclaw

# Wait
sleep 3

# Start fresh
docker compose up -d openclaw-gateway

# Verify
sleep 5
docker compose ps
docker compose logs --tail 10 openclaw-gateway
```

**Save this as a script on your VPS:**
```bash
cat > ~/restart-openclaw.sh << 'SCRIPT'
#!/bin/bash
cd ~/openclaw
docker compose down
fuser -k 18789/tcp 2>/dev/null
fuser -k 18790/tcp 2>/dev/null
rm -f ~/.openclaw/agents/main/sessions/*.lock
chown -R 1000:1000 ~/.openclaw
sleep 3
docker compose up -d openclaw-gateway
sleep 5
docker compose ps
echo "Done! Check status above."
SCRIPT
chmod +x ~/restart-openclaw.sh
```

Then whenever you need to restart:
```bash
~/restart-openclaw.sh
```

---

## Still Stuck?

1. Check [OpenClaw Docs](https://docs.openclaw.ai)
2. Search [OpenClaw GitHub Issues](https://github.com/openclaw/openclaw/issues)
3. Reach out on [LinkedIn](https://www.linkedin.com/in/aiwithdhruv/)
4. Book a setup call: [calendly.com/aiwithdhruv/makeaiworkforyou](https://calendly.com/aiwithdhruv/makeaiworkforyou)
