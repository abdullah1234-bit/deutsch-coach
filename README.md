# 🇩🇪 Deutsch Coach

Your personal AI German coach — A1 to B2.

## Deploy on Railway (FREE, 5 minutes)

1. Go to **railway.app** → Sign up free with GitHub
2. Click **New Project** → **Deploy from GitHub repo**
3. Upload these files OR connect your GitHub repo
4. Add environment variable: `ANTHROPIC_API_KEY` = your key
5. Railway gives you a live URL like `deutsch-coach.up.railway.app`
6. Open on phone → Safari → Share → **Add to Home Screen** ✅

## Deploy on Render (FREE)

1. Go to **render.com** → New → Web Service
2. Connect GitHub repo with these files
3. Build command: (leave empty)
4. Start command: `node server.js`
5. Add env var: `ANTHROPIC_API_KEY`
6. Free tier URL works perfectly

## Local testing

```bash
ANTHROPIC_API_KEY=sk-ant-xxx node server.js
# Open http://localhost:3000
```
