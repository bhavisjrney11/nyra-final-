# Shop Bot — Railway Deployment Guide

## Deploy to Railway via GitHub

### Step 1 — Push to GitHub
1. Create a new GitHub repo (private recommended)
2. Copy all files from this zip into the repo root
3. Push to GitHub

### Step 2 — Create Railway Project
1. Go to https://railway.app → New Project
2. Choose **Deploy from GitHub repo**
3. Select your repo → Railway auto-detects Python via nixpacks

### Step 3 — Set Environment Variable
In Railway → your service → **Variables** tab, add:
```
SHOP_BOT_TOKEN = your_bot_token_here
```
Get your token from @BotFather on Telegram.

### Step 4 — Deploy
Railway will build and start the bot automatically.
The bot runs as a **worker** (no HTTP port needed).

---

## Files
| File | Purpose |
|------|---------|
| `bot.py` | Main bot code |
| `requirements.txt` | Python dependencies |
| `Procfile` | Tells Railway to run `python bot.py` |
| `railway.toml` | Railway build/deploy config |
| `.gitignore` | Excludes data files from git |

## Notes
- `bot_data.json` is created automatically at runtime — Railway's ephemeral filesystem means data resets on redeploy. For persistence, use Railway's **Volume** feature and point `DATA_FILE` to `/data/bot_data.json`.
- Never commit your bot token to GitHub.
