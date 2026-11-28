# FNATA God-Mode Bot — Railway deploy pack

## Files
- bot.py
- requirements.txt
- Procfile
- runtime.txt
- railway.toml
- panel.html (optional local panel)
- .gitignore

## 1. Edit before deploy
Open bot.py and set your Telegram user id:
```python
ADMIN_IDS = {123456789}   # your numeric id from @userinfobot
```

## 2. Deploy on Railway
### Option A — GitHub
1. Create private repo, push this folder
2. railway.app → New Project → Deploy from GitHub
3. Variables → add:
   BOT_TOKEN = 123456:AAF...
4. Service type should run as worker (startCommand = python bot.py)
5. Deploy → check logs for "FNATA god-mode bot online"

### Option B — CLI
```bash
npm i -g @railway/cli
railway login
cd this-folder
railway init
railway variables set BOT_TOKEN=123456:AAF...
railway up
railway logs
```

## 3. After live
Telegram → /start
/upload https://YOUR-PROJECT.firebaseio.com
tap keyboard:
  📡 STATUS · 📱 DEVICES · 🔢 GEN NUMBER · 📜 LAST 5 SMS
  👁 SMS WATCH ON (polls every 10s, forwards with mobile id)

## Env vars
| Name      | Required | Example              |
|-----------|----------|----------------------|
| BOT_TOKEN | yes      | 123456:AAF...        |

ADMIN_IDS stays in code (or you can later move it to env).

## Notes
- Free Railway web services sleep — this is a long-poll worker; use Hobby or keep as always-on worker.
- State file fnata_state.json is created at runtime (urls, history, seen ids).
- Unlimited Firebase URLs via /upload.
