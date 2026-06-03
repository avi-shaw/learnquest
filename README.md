# LearnQuest 🌱

A tiny single-page learning quest for Arika — Photosynthesis to start with, more coming.

This is the **early preview**: one static HTML file with no backend. It's a stopgap while the full app (a Python/FastAPI build at [avi-shaw/homeschool-companion](https://github.com/avi-shaw/homeschool-companion), private) is under construction.

## How to play

Visit the deployed site (once GitHub Pages is enabled): **https://avi-shaw.github.io/learnquest/**

Your XP, hearts, streak, and medals are stored in your **browser** (`localStorage`) — they won't sync between devices, and clearing site data wipes them.

## Heart mechanic

Hearts aren't lives — they're a mastery map. Each chapter has 3 hearts. A wrong answer dims one. **Come back later and answer that question correctly → the heart restores.** All 3 hearts full + chapter complete = 🥇 Gold.

## How to deploy locally / fork

It's a single `index.html`. Open it in any modern browser — that's it. No build step, no server.

To deploy your own copy:
1. Fork or copy `index.html` into a public GitHub repo.
2. Settings → Pages → Source = `main` branch, `/ (root)` folder. Save.
3. Wait a minute, visit `https://<your-user>.github.io/<repo>/`.
