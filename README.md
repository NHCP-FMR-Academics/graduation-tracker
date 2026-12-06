# Residency Logbook — Owner's Guide & Handoff

This guide explains how to run, update, and hand off the Residency Logbook app.
It assumes **no prior experience** with GitHub or Claude. Follow it step by step.

---

## 1. What this app is (read this first)

- It is **two files**: `index.html` (the entire app) and `sw.js` (a small helper that lets
  the app open **offline**). Both must be in the repo for offline to work.
- It is hosted for **free** on **GitHub Pages** (GitHub's free website hosting).
- There is **no login, no server, and no central database.**
- Each person's data is saved **only in their own phone's web browser.** It is never
  sent anywhere and no one else can see it.
- The **only** way data leaves a phone is when that user taps **Export** to create an
  Excel file (which they can then email or hand to faculty).

**What this means for you as the manager:** you are only responsible for the *app file*.
You are **not** responsible for anyone's data, backups, or privacy — there is no shared
data to manage. Your whole job is: keep the one file online, and replace it when you
want to update the app.

---

## 2. Fill in your specifics (write these down here)

| Thing | Value |
|---|---|
| GitHub organization name | ____________________ |
| Repository (repo) name | ____________________ |
| **Live app URL** | ____________________ |
| Custom domain (if any) | ____________________ |
| GitHub account(s) that can manage it | ____________________ |

> The live URL is the link everyone saves to their phone. **Never rename the org or
> repo after launch** — doing so changes the URL, which breaks everyone's home-screen
> icons *and* erases their saved data (data is tied to the exact web address).

---

## 3. Glossary (plain English)

- **GitHub** — a free website where the app file is stored and hosted.
- **Organization (org)** — a shared "account" that owns the app so it doesn't belong to
  one person. People are added or removed as the program changes.
- **Repository (repo)** — the folder inside GitHub that holds `index.html`.
- **Commit** — a saved change. Every commit is kept forever and can be undone.
- **GitHub Pages** — the free feature that turns the repo into a live website.
- **Claude** — the AI assistant (claude.ai) that can edit the app file for you if you
  describe what you want changed.
- **Add to Home Screen** — saving the web link as an app icon on a phone.

---

## 4. Getting access (one time)

1. Create a free GitHub account at **github.com** if you don't have one.
2. Ask the current owner to **add you to the organization** (see Section 8 for how they
   do it). Make sure you're added as an **Owner** if you'll be managing the app.
3. Check your email for the invitation and click **Accept**.

You now have access. Nothing is installed on your computer — everything is done in a web
browser.

---

## 5. What to tell new users (residents)

1. On your phone, open the app's URL (Section 2) in **Safari** (iPhone) or **Chrome**
   (Android).
2. Tap the **Share** button (iPhone) or the **⋮ menu** (Android), then
   **Add to Home Screen**. The app icon now appears on your phone.
3. Open it from that icon and start entering data. It **saves automatically** on your
   phone.
4. **Important:** tap **Export** regularly to save an Excel backup. Your data lives only
   on this phone — if you clear your browser, switch phones, or delete the app, it's gone
   unless you exported it. Export is also how you share your progress with faculty.
5. To restore from a backup (e.g., on a new phone), tap **Open…** and pick your Excel file.

---

## 6. How to UPDATE the app

There are two ways. Use Option A for tiny text fixes; use Option B for anything real.

### Option A — Edit the file directly on GitHub (small text changes only)

1. Go to your repo on github.com.
2. Click on **`index.html`**.
3. Click the **pencil icon** (Edit this file), top right.
4. Make your change, then click **Commit changes** (green button).
5. Wait about **1 minute**. The live app updates automatically. Users get the new
   version the next time they open it.

### Option B — Have Claude make the change (recommended)

Use this for anything beyond fixing a typo — new fields, new requirements, layout
changes, bug fixes.

1. **Download the current app file from GitHub:**
   - Go to the repo → click **`index.html`** → click the **download icon**
     ("Download raw file"). Save it to your computer.
2. **Go to claude.ai** and sign in (any free account works).
3. **Upload** that `index.html` into the chat and describe, in plain English, exactly
   what you want changed. Example: *"Add a new requirement line called X with a goal of
   5"* or *"Fix the bug where the date field resets."*
4. Claude returns a **new `index.html`**. Download it.
   - The app is `index.html` plus `sw.js`. Normally only `index.html` changes; leave
     `sw.js` in the repo as-is unless Claude specifically gives you a new one.
5. **Upload the new file back to GitHub:**
   - In the repo, click **Add file → Upload files** → drag in the new `index.html`
     (it will replace the old one) → **Commit changes**.
6. Wait about **1 minute**. Done.

### Bump the version number each time you publish a change

The app shows a version and date in the top-left header (e.g. "v1.1 · updated
December 6, 2026"). When you publish a change, update it so users can tell they're on the
new version:

- Near the **top of `index.html`** there are two lines:
  `const APP_VERSION = "1.1";` and `const APP_UPDATED = "December 6, 2026";`
- Increase the version (e.g. `"1.2"`) and set the date to today, then commit.
- If Claude made the change for you, just ask it to "bump the version and date" and it
  will do it in the file.

Also write a clear **commit message** describing what changed — that message log is your
permanent, readable history of every version (see "Backups" below).

---

## 7. If the website ever stops working

- **Nothing shows up after an update:** wait 2–3 minutes, then refresh. In the repo,
  check **Settings → Pages** — it should say *"Your site is live at …"*.
- **Phone shows the old version:** fully close the app and reopen it; the phone may have
  cached the old page briefly.
- **You broke the app with a bad change:** every version is saved. In the repo, click
  **Commits** (the clock/history icon), find a working earlier version, and restore it —
  or download a known-good `index.html` and re-upload it. You can also hand the broken
  file to Claude and ask it to fix it.
- **Pages got turned off somehow:** repo → **Settings → Pages** → set **Source** to
  *Deploy from a branch*, **Branch** = `main`, folder `/ (root)` → **Save**.

---

## 8. Handing the app to the next person

1. In the org, go to **People** → **Invite member** → enter their GitHub username or
   email. Make them an **Owner** if they'll manage the app.
2. Have them accept the email invite.
3. Walk them through this README.
4. Once they're set up and comfortable, **remove yourself** (or stay on as a backup):
   org → **People** → your name → **Remove**.

Because the app belongs to the **organization**, not to any one person, handoff is just
adding and removing members. The URL never changes.

---

## 9. Backups

- **The repo is the backup.** Every change is saved forever and can be undone from the
  **Commits** history.
- Optional extra safety: keep a copy of the latest `index.html` somewhere like Google
  Drive.
- Remember: **user data is not on GitHub** — it's on each person's phone. The Excel
  export is the only backup of a user's own data, which is their responsibility.

---

## 10. Costs

- GitHub organization, repository, and Pages hosting: **$0** (free, as long as the repo
  is **public** — which is fine, since the app file contains no personal data).
- Optional: a **custom domain** (a nicer web address like `yourprogramlogbook.org`) costs
  about **$10–15/year** from a domain registrar. Not required.

---

## 11. Good to know

- **The app works offline.** The first time someone opens it (online), their phone caches
  it; after that it launches with no connection. When they're online it automatically
  picks up any updates you've published. This offline ability is what `sw.js` provides —
  if that file is ever missing from the repo, the app still works but only while online.
- Keep the app to its **two files** (`index.html` + `sw.js`). That simplicity is what makes
  it free, reliable, and easy to move to another host if GitHub ever changes.

---

*End of guide. Keep this file (`README.md`) in the repository alongside `index.html` and
`sw.js` so the next person always has it.*
