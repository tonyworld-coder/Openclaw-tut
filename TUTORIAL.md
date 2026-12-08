\# OpenClaw Tut - Daily Training Log

By Anthony | Trainer: Prof



\## Day 1 - Dec 8, 2026

\### Task 1: Connect OpenAI API Key to OpenClaw



Steps I took:

1\. Opened PowerShell normal (not as administrator)

2\. Ran openclaw onboard

3\. Chose: Ask first - check with me before looking around

4\. Chose: No - I'll configure it manually

5\. Chose: OpenAI

6\. Chose: OpenAI API Key

7\. Pasted company API key (kept private, never shared on GitHub)

8\. Chose: No for memory embeddings

9\. Ran openclaw (not onboard again)

10\. Tested: Asked "what model are you using?"



Commands Used:

openclaw onboard

openclaw



Result:

Verified: openai/gpt-6-astra. AI replied correctly.



What I Learned:

\- OpenClaw needs a provider + API key to work

\- Ask-first mode is safer

\- Onboard is only once, after that just run openclaw

\- Never share API key publicly



\### Task 2: Creative Project - Onitsha Main Market Price Watch

Date: Dec 8, 2026
Task: Build Onitsha Main Market Price Watch website

What I Built:
- Single-page website in one index.html file
- Hero: "Know the price before you enter the market"
- 18 items with name, market section, price in Naira, last updated, Price Up / Down / Stable badge
- Search bar, Filter by market section: Main Market, Ochanja, Head Bridge, Electronics, Fabric/Textile, Provisions, Building Materials
- Sort by Lowest Price, Highest Price, Name
- Favourites saved with localStorage
- Add Your Price form, Price Alert box
- Mobile responsive, orange and dark green, Poppins font
- Upgraded UI v2: sticky blur navbar, gradient hero, 3 stat cards, hover lift cards

Commands Used:
mkdir MarketWatch
cd MarketWatch
openclaw
git init
git add .
git commit -m "Onitsha Main Market Price Watch"
git push -u origin main

Result:
- Pushed to: https://github.com/tonyworld-coder/onitsha-market-price-watch
- 
- Live Site: https://tonyworld-coder.github.io/onitsha-market-price-watch/

What I Learned:
- Create folder with mkdir BEFORE cd into it
- Don't type commands inside OpenClaw TUI, exit first
- OpenClaw can timeout on long prompts - split into small prompts
- git remote set-url fixes wrong username
- 1 project = 1 repo

