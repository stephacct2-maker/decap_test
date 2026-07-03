# Try Workflow 1 yourself (Decap + GitHub)

This tiny project lets you experience Workflow 1 end to end with your own GitHub
account. You will: edit a page in a browser editor → click Publish → watch it save
to GitHub → watch the live page rebuild and update by itself.

You do NOT need to write any code. Everything you need is in this folder.

Files in here:
- `index.html`        the page that shows the content
- `content/home.md`   the text you will edit
- `admin/index.html`  the Decap editor
- `admin/config.yml`  editor settings (you edit ONE line: the repo name)

---

## Step 1 — Put this folder on GitHub

1. Go to https://github.com/new and create a repository named **decap-github-test**.
   - Keep it Public (simplest for a test).
   - Do NOT add a README — we already have files.
2. On the new repo page, use **"uploading an existing file"** and drag in
   everything from this folder (index.html, the admin folder, the content folder).
   Commit.
   - (If you know Git, you can `git init` / push instead — same result.)

## Step 2 — Point the editor at your repo

1. Open `admin/config.yml`.
2. Change this line to your own username:
   `repo: YOUR-GITHUB-USERNAME/decap-github-test`
3. Commit that change (edit it right on GitHub, pencil icon → Commit).

## Step 3 — Host it on Netlify (free) — this is the "rebuild" stand-in

1. Sign up at https://www.netlify.com using **"Log in with GitHub"**.
2. Click **Add new site → Import an existing project → GitHub**.
3. Pick your **decap-github-test** repo. Leave build settings empty. Click **Deploy**.
4. Netlify gives you a live address like `https://random-name.netlify.app`.
   Open it — you should see the "Hello from Decap" page.

## Step 4 — Turn on GitHub login for the editor

The editor needs permission to save to GitHub on your behalf. Netlify provides this.

1. Register a GitHub OAuth app:
   - Go to https://github.com/settings/developers → **New OAuth App**.
   - Application name: anything (e.g. "Decap test").
   - Homepage URL: your Netlify address.
   - **Authorization callback URL:** `https://api.netlify.com/auth/done`
   - Click Register, then **Generate a new client secret**. Keep the Client ID and
     Secret handy.
2. In Netlify: **Site configuration → Access & security → OAuth →
   Install provider → GitHub**, and paste the Client ID and Secret. Save.

## Step 5 — Edit and publish 🎉

1. Open `https://YOUR-SITE.netlify.app/admin/`.
2. Click **Login with GitHub** and approve.
3. Open **Pages → Home page**, change the text, click **Publish**.
4. Now watch the whole Workflow 1 loop happen:
   - Open your GitHub repo → you'll see a **new commit** with your change.
   - Netlify automatically **rebuilds and redeploys** (see it under "Deploys").
   - Refresh your site's main page → your edit is live.

That commit-then-rebuild is exactly Workflow 1. In the real SMS Platform the
"rebuild" is the JAR being repackaged instead of Netlify redeploying — same idea.

---

## What this proves (and what it doesn't)

- ✅ Proves: the editor, the GitHub save, version history (every edit is a commit),
  and the automatic rebuild-and-publish loop all work.
- ⚠️ Does not cover: the real SMS Platform JAR build pipeline and reusing the SMS
  admin login — those are the engineering team's pieces. Your test uses Netlify's
  hosting and GitHub login as stand-ins.

## If anything gets stuck
Tell me which step and what you saw, and I'll walk you through it.
