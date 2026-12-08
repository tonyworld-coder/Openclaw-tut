# OpenClaw Training Log — TUTORIAL.md

My daily log of learning OpenClaw — setup, commands, projects, and problems solved.

---

## Day 1 — Connected OpenAI + Built MarketWatch

### What I Did
1. Connected OpenAI key to OpenClaw
2. Built Onitsha Main Market Price Watch website

### What I Built
**Onitsha Main Market Price Watch**
- Helps traders and buyers know prices before entering the market
- Features: Search, Filter by market section, Sort, Favourites, Add Your Price, Price Alert
- Prices are sample data for demo

### Commands Used
- `openclaw` — start OpenClaw
- `git` / GitHub — push project to GitHub
- GitHub Pages — publish live site

### Result
- GitHub: https://github.com/tonyworld-coder/onitsha-market-price-watch
- Live Site: https://tonyworld-coder.github.io/onitsha-market-price-watch/

### What I Learned
- How to connect OpenAI key to OpenClaw
- How to build a real website with HTML/CSS/JS
- How to push to GitHub and publish with GitHub Pages

---

## Day 2 — Connected Telegram Bot to OpenClaw

### What I Did
Connected my OpenClaw agent to Telegram so I can chat with it from my phone.

### Steps
1. Opened Telegram, searched for @BotFather (with blue tick)
2. Sent `/newbot` to BotFather
3. Bot name: `TonyClaw Bot`
4. Bot username: `tonyworld_claw_bot`
5. Bot link: https://t.me/tonyworld_claw_bot
6. Copied botToken from BotFather and kept it secure

### Commands Used
- Opened config file: `notepad $env:USERPROFILE\.openclaw\openclaw.json`
- Added to openclaw.json:
```json
"channels": {
  "telegram": {
    "enabled": true,
    "botToken": "PASTE_YOUR_TOKEN_HERE"
  }
}
