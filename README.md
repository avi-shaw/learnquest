# LearnQuest 🌱

A single-file learning quest for Arika — Science & Math lessons in a Duolingo-style XP / hearts / streaks shell, all in one HTML file.

**Live:** https://avi-shaw.github.io/learnquest/

This is the **early preview** — a stopgap while the full Python/FastAPI app at [avi-shaw/homeschool-companion](https://github.com/avi-shaw/homeschool-companion) (private) is under construction.

## How to play

Just visit the URL above. Your XP, hearts, streak, and medals are stored in your **browser's localStorage** — they survive reloads on the same device but don't sync across devices, and clearing site data wipes them.

📱 Tip: open the URL on your iPad/iPhone in Safari → Share button → "Add to Home Screen" → LearnQuest gets a real-app-style icon.

## Heart mechanic

Hearts aren't lives — they're a mastery map. A wrong answer dims one. **Come back later and answer correctly → the heart restores.** Full hearts + chapter complete = top medal.

## Updating the live site

Edit `index.html`, commit, push — GitHub Pages auto-deploys in ~30 seconds.

For a beginner-friendly walkthrough of the GitHub Pages setup itself (account, repo, upload, enable Pages), see [`HOW-TO-PUBLISH.md`](./HOW-TO-PUBLISH.md).

## Files in this repo

| File | Purpose |
|---|---|
| `index.html` | The whole app. Self-contained: vanilla HTML/CSS/JS, Google Fonts CDN, YouTube embeds for lessons. No build step. |
| `HOW-TO-PUBLISH.md` | Step-by-step GitHub Pages setup guide (written for someone setting up their first Pages site). |
| `README.md` | This file. |
| `.gitignore` | OS / editor noise to ignore. |
