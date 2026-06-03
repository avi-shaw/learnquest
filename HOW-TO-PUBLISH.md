# How to Put LearnQuest on the Internet (GitHub Pages)

A step-by-step guide for Arika 🐘

You'll end up with a real web address like:
**`https://arika.github.io/learnquest/`**

…that works on your iPad, phone, mum's laptop — any device with a browser. Free, forever.

**Time needed:** About 10–15 minutes the first time. After that, updating it takes 1 minute.

**You will need:** Your mum's help for the first few steps (just to set up the account safely), a computer with a browser, and the `learnquest.html` file.

---

## Step 1 — Make a free GitHub account 👤

GitHub is a website used by millions of programmers to store their code. It's owned by Microsoft, so it's safe and reliable.

1. Go to **https://github.com**
2. Click the green **"Sign up"** button (top right).
3. Enter:
   - **An email address** (ask your mum which one to use — maybe a shared family email).
   - **A password** (write it down somewhere safe!).
   - **A username** — this becomes part of your website's URL! Pick something simple like `arika-learns` or `arika-mb` (no spaces, no special characters). Whatever you choose, it'll be in your final URL.
4. Solve the little puzzle they show you (it's a test to check you're a human, not a robot 🤖).
5. Check your email inbox — GitHub will send you a code. Enter it on the website.
6. When it asks "How many team members?" and similar setup questions, just click **"Skip personalization"** at the bottom or pick the free options. You don't need anything fancy.

✅ **You should now be looking at your empty GitHub home page.** It'll say something like "Welcome to GitHub, [your username]!"

---

## Step 2 — Make your project (called a "repository") 📁

A "repository" (or "repo" for short) is just a folder for your project on GitHub.

1. On your GitHub home page, look for a green button that says **"New"** or **"Create repository"** (usually top-left or middle of the page).
2. Fill in the form:
   - **Repository name:** Type `learnquest` (all lowercase, no spaces).
   - **Description (optional):** Type something like "My science and math learning site" — or leave it blank.
   - **Public or Private?** → Choose **Public** ✅. (GitHub Pages free version needs this. It just means people *could* find it if they knew the URL — it's not advertised anywhere.)
   - **Add a README file:** ✅ Check this box (it just creates a starter file so the repo isn't empty).
   - Leave everything else as the default.
3. Click the green **"Create repository"** button at the bottom.

✅ **You should now see your empty `learnquest` repo page**, with one file in it called `README.md`.

---

## Step 3 — Upload the LearnQuest file 📤

1. On your `learnquest` repo page, look for a button or link that says **"Add file"** (near the top, just above the file list).
2. Click it and choose **"Upload files"** from the dropdown.
3. Drag your `learnquest.html` file into the big drop zone on the page (or click "choose your files" and pick it from your computer).
4. **VERY IMPORTANT:** Before clicking commit, **rename the file to `index.html`** ⚠️
   - Why? GitHub Pages automatically shows a file called `index.html` when someone visits your site. If it's called `learnquest.html` you'd need to type the full filename in the URL every time — ugly!
   - **How to rename:** Easiest way is to rename the file on your computer BEFORE uploading. Right-click `learnquest.html` → Rename → change to `index.html`. Then upload it.
5. Once the file has uploaded (you'll see it listed), scroll down. There's a "Commit changes" section.
6. You can leave the commit message as the default, or type something like "Add LearnQuest".
7. Click the green **"Commit changes"** button.

✅ **You should now see `index.html` in your repo's file list**, alongside the `README.md`.

---

## Step 4 — Turn on GitHub Pages ✨

This is the magic step that turns your repo into a real website.

1. On your `learnquest` repo page, click the **"Settings"** tab (it's near the top, on the right).
2. On the left sidebar of the Settings page, scroll down and click **"Pages"** (under "Code and automation").
3. Under **"Build and deployment"**, find the **"Source"** dropdown. It probably says "Deploy from a branch" already — good.
4. Below that, you'll see **"Branch"**. Change the dropdown from `None` to **`main`**. Leave the folder dropdown as **`/ (root)`**.
5. Click the **"Save"** button.

A blue or green box will appear at the top saying something like *"Your site is live at https://YOUR-USERNAME.github.io/learnquest/"*.

⏰ **Wait 1–2 minutes** for GitHub to build your site. (You can refresh the Pages settings page; when it's ready, the box will turn green and show your URL clearly.)

---

## Step 5 — Visit your website! 🎉

Type your URL into any browser:

**`https://YOUR-USERNAME.github.io/learnquest/`**

(Replace `YOUR-USERNAME` with the username you picked in Step 1.)

It should load LearnQuest exactly like the file on your computer — same Bobby, same Blobb, same lessons. But now it works from your iPad, phone, or anywhere!

### 📱 Tip: Save it to your home screen

On your iPad or phone:
- **iPad/iPhone:** Open the URL in Safari. Tap the share button (⬆️ box with arrow). Scroll down. Tap **"Add to Home Screen"**. Now LearnQuest has an icon like a real app!
- **Android phone:** Open the URL in Chrome. Tap the three dots menu. Tap **"Add to Home Screen"**.

---

## How to update LearnQuest later (super quick!) 🔄

When I send you a new version, here's how to update your website:

1. Go to your repo at `https://github.com/YOUR-USERNAME/learnquest`.
2. Click on the `index.html` file in the file list.
3. Click the **pencil icon ✏️** (top right, "Edit this file").
4. Delete everything inside.
5. Open the new `learnquest.html` file on your computer in a text editor (or Notepad), select all (Ctrl+A or Cmd+A), copy (Ctrl+C or Cmd+C), and paste into GitHub (Ctrl+V or Cmd+V).
6. Scroll down, click the green **"Commit changes"** button.
7. Done! The new version is live in about 1 minute. Just refresh the URL on your iPad.

OR (slightly easier): delete the old `index.html` file, then upload the new one (renamed to `index.html`).

---

## Troubleshooting 🔧

**"I can't see my site after 2 minutes"**
- Refresh the Pages settings page. Sometimes it takes up to 10 minutes the very first time. Make sure the Source is `Deploy from a branch`, the Branch is `main`, and the folder is `/ (root)`.

**"The page loads but I see code instead of LearnQuest"**
- Your file is probably still called `learnquest.html`, not `index.html`. Rename it in the repo (click the file → pencil ✏️ → there's usually a rename option, or delete and re-upload with the correct name).

**"My progress disappeared on the iPad!"**
- This is expected. Each device's browser keeps its own progress. Your iPad's progress and your mum's laptop progress are separate. Sorry — there's no fix for this without a paid server, but it does mean you can't accidentally lose your iPad progress by using mum's laptop.

**"My streak resets when I switch devices"**
- Same reason as above — each device tracks its own streak. Pick your favourite device (probably the iPad) as your "main" one and try to use it most days.

---

## Important things to know 💡

- **Anyone with the URL can visit your site.** That's how public hosting works. But your URL is hard to guess, and there's nothing personal in LearnQuest — no name, no school, just the learning content. So it's safe.
- **You can have multiple sites on one GitHub account.** If you ever make another project (a homepage, a game, whatever), it can live alongside LearnQuest.
- **It's free forever for public repos.** GitHub doesn't charge for this. You'll never get a bill.
- **Your file is backed up safely on GitHub's servers.** Even if your laptop dies, your work is safe.

---

## If you get stuck 🆘

If anything doesn't work, your mum can:
- Read this guide together with you.
- Search YouTube for "github pages tutorial" — there are tons of 3-minute videos.
- Ask me (Claude) in another chat to help debug whatever's going wrong! Just say "I'm following Arika's GitHub Pages guide and got stuck at step X."

Good luck Arika! Once it's set up, you'll have a real website you built yourself. That's actually a pretty cool thing to put in your CV one day. 🚀🐘

— Your AI helper
