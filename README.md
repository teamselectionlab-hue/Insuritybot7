# Insurity Bot 🤖

A Telegram bot ready for deployment on Railway.app.

---

## 🚀 Deploy to Railway

### Step 1 — Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/insurity-bot.git
git push -u origin main
```

### Step 2 — Create Railway Project

1. Go to [railway.app](https://railway.app) and sign in with GitHub
2. Click **New Project** → **Deploy from GitHub repo**
3. Select your `insurity-bot` repository
4. Railway will auto-detect Python and install dependencies

### Step 3 — Set Environment Variables

In your Railway project dashboard:

1. Go to your service → **Variables** tab
2. Add the following variable:

| Variable | Value |
|----------|-------|
| `BOT_TOKEN` | Your Telegram bot token from [@BotFather](https://t.me/BotFather) |

### Step 4 — Deploy

Railway will automatically deploy when you push to GitHub. You can also trigger a manual deploy from the dashboard.

---

## 📁 Project Structure

```
insurity-bot/
├── insurity_bot.py     # Main bot file (encrypted)
├── requirements.txt    # Python dependencies
├── Procfile            # Process definition for Railway
├── railway.json        # Railway configuration
├── .gitignore          # Git ignore rules
├── .env.example        # Environment variable template
└── README.md           # This file
```

---

## 🔧 Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Create your .env file
cp .env.example .env
# Edit .env and add your BOT_TOKEN

# Run the bot
python insurity_bot.py
```

---

## 🔍 View Bot Source (if encrypted)

```bash
python insurity_bot.py --viewsource
```

---

## 📋 Dependencies

- `python-telegram-bot==20.7` — Telegram Bot API wrapper
- `cryptography>=41.0.0` — Required for encrypted bot decryption

---

## 🔄 Auto-Deploy

Every `git push` to your connected branch will trigger an automatic redeploy on Railway. You can configure which branch triggers deploys under:

**Service → Settings → Source → Branch**
