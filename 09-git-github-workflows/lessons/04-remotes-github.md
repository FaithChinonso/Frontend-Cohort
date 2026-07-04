# Lesson 04 — Remotes & GitHub

**Goal:** Put your project online. Create a GitHub repo, connect it to your local project, and push your commits up. Then learn `pull`, a good README, and `.gitignore`.

---

## 1. Create a GitHub repository

A **remote** repository is a copy of your project stored on GitHub. Let's make one.

1. Sign in at **[github.com](https://github.com)**.
2. Click the **+** in the top-right → **New repository**.
3. Fill in:
   - **Repository name:** `my-bio-site`
   - **Description:** (optional) "My link-in-bio practice site."
   - **Public** or **Private** — Public is fine for practice.
   - ⚠️ **Do NOT** check "Add a README" / "Add .gitignore" this time. You already have local files; adding them here creates a conflict. Leave the repo **empty**.
4. Click **Create repository**.

GitHub shows you a page with setup commands. We'll use the **"…or push an existing repository"** section. Keep this page open.

---

## 2. `git remote` — connect local to GitHub

Your local repo needs to know *where* GitHub lives. That address is called a **remote**, and by convention the main remote is named **`origin`**.

Copy the URL from your GitHub page (it looks like `https://github.com/yourname/my-bio-site.git`), then in your project terminal:

```bash
git remote add origin https://github.com/yourname/my-bio-site.git
```

Check it worked:

```bash
git remote -v
```

```
origin  https://github.com/yourname/my-bio-site.git (fetch)
origin  https://github.com/yourname/my-bio-site.git (push)
```

`origin` is just a nickname for that long URL so you don't have to type it every time.

---

## 3. `git push` — upload your commits

`push` sends your local commits up to the remote.

The **first** push uses `-u origin main` (this links your local `main` branch to the remote `main` so future pushes are just `git push`):

```bash
git push -u origin main
```

The **first time**, GitHub asks you to log in. The easiest way is to sign in through the **browser popup** that appears, or use a **Personal Access Token** as your password (GitHub no longer accepts your account password on the command line). Once you sign in, your computer remembers it — you won't be asked again. (Advanced users sometimes set up **SSH keys** to skip the prompt entirely; you don't need that for this course.)

After it finishes, **refresh your GitHub repo page** — your files are there! 🎉

From now on, every time you commit locally, just run:

```bash
git push
```

---

## 4. The README file

The `README.md` is the front page of your repo — it's what visitors see first on GitHub. Every good project has one. (You've been reading README files this whole course!)

Create a `README.md` in your project folder:

```markdown
# My Bio Site

A simple link-in-bio page I built while learning Git and GitHub.

## Features

- Avatar, name, and a list of links
- A dark-mode toggle button

## Run it

Open `index.html` in your browser.
```

It's written in **Markdown** — the same simple formatting language these lessons use (`#` for headings, `-` for bullets, backticks for `code`). Then commit and push it:

```bash
git add README.md
git commit -m "Add README"
git push
```

Refresh GitHub — your README now renders beautifully under the file list.

---

## 5. `git pull` — download changes

`pull` is the opposite of `push` — it brings **down** changes from GitHub into your local copy.

```bash
git pull
```

Why would GitHub have changes you don't? Two common reasons:

- You edited a file **directly on the GitHub website** (GitHub lets you edit files in the browser).
- A **teammate** pushed their work (this is the whole point of collaboration — Lesson 05).

**Golden rule:** `git pull` **before** you start working each day, so you begin from the latest version. Then `push` when you're done.

### Try it

1. On GitHub, click your `README.md` → the ✏️ pencil → add a line → **Commit changes**.
2. Back in your terminal: `git pull`. Your local README now has the new line.

---

## 6. The `.gitignore` file

Some files should **never** go into Git — secret keys, huge dependency folders, OS junk like `.DS_Store`. A `.gitignore` file lists patterns for Git to ignore.

We've included a starter for you: [../gitignore-example.txt](../gitignore-example.txt). To use it:

1. Copy its contents into a **new file named exactly `.gitignore`** in your project (the leading dot matters — Git only recognizes that exact name). On the command line:
   ```bash
   # macOS / Linux / Git Bash
   cp path/to/gitignore-example.txt .gitignore
   ```
   Or just create `.gitignore` in VS Code and paste the contents.

2. A minimal version for this project:
   ```gitignore
   # OS junk
   .DS_Store
   Thumbs.db

   # Secrets — never commit these
   .env

   # Dependencies
   node_modules/
   ```

3. Commit it:
   ```bash
   git add .gitignore
   git commit -m "Add .gitignore"
   git push
   ```

Now if a `.DS_Store` or `.env` appears in your folder, `git status` won't even mention it. **Add `.gitignore` before your first push on real projects** — once a secret is committed and pushed, it's in history forever.

---

## 7. GitHub interface basics

Spend two minutes exploring your repo page. The tabs you'll actually use:

- **Code** — the file browser and your README. The default view.
- **Commits** (click the "N commits" link) — your entire history, same as `git log` but visual. Click any commit to see exactly what changed.
- **Issues** — a to-do list / bug tracker for the project.
- **Pull requests** — where code review and merging happen (Lesson 05).
- **Settings** — rename the repo, make it private, delete it, etc.

Two handy features:

- **Blame** — open any file → click **Blame**. It shows, line by line, *who* last changed it and in *which commit*. Great for "why is this line here?"
- **History** — open any file → **History** shows every commit that touched just that file.

---

## Practice

1. Create an empty `my-bio-site` repo on GitHub.
2. `git remote add origin <your-url>`, then `git push -u origin main`.
3. Write a `README.md`, commit, and push it. Confirm it renders on GitHub.
4. Add a `.gitignore` (copy from the example), commit, and push.
5. Edit the README on GitHub in the browser, then `git pull` to bring the change down.

---

## Cheat sheet

```bash
git remote add origin <url>   # connect local repo to GitHub
git remote -v                 # show configured remotes
git push -u origin main       # first push (links branches)
git push                      # push after that
git pull                      # download remote changes
```

---

**Previous:** [Lesson 03 — The Core Workflow](03-core-workflow.md) &nbsp;|&nbsp; **Section index:** [Git & GitHub Workflows](../README.md) &nbsp;|&nbsp; **Next:** [Lesson 05 — Collaboration](05-collaboration.md)
