# Lesson 03 — The Core Workflow

**Goal:** Learn the five commands you'll use every day: `init`, `status`, `add`, `commit`, and `log`. By the end you'll be taking snapshots of your project like a pro.

> **Do this lesson in a terminal opened *inside* your `my-bio-site` folder.** In VS Code, use `Terminal → New Terminal` — it opens already in the right place.

---

## 1. `git init` — start tracking a project

`git init` turns an ordinary folder into a Git repository. You run it **once** per project.

```bash
git init
```

You'll see:

```
Initialized empty Git repository in /Users/you/Desktop/my-bio-site/.git/
```

That `.git` folder (hidden) is where Git stores all the history. **Never edit it by hand** — just let Git manage it. If you ever delete `.git`, you delete the project's entire history (but not your actual files).

---

## 2. `git status` — your most-used command

`git status` tells you the current state of your project: what's changed, what's staged, what's committed. **Run it constantly** — whenever you're unsure what's going on, run `git status`.

```bash
git status
```

Right after `init`, you'll see:

```
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html
        script.js
        styles.css

nothing added to commit but untracked files present
```

**"Untracked"** means Git sees these files but isn't tracking their history yet. Let's fix that.

---

## 3. `git add` — stage changes

`git add` moves files into the **staging area** — the waiting room for your next snapshot (remember the diagram from Lesson 01).

Add one file:

```bash
git add index.html
```

Or add **everything** that changed (the common case):

```bash
git add .
```

The `.` means "everything in this folder." Now run `git status` again:

```
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   index.html
        new file:   script.js
        new file:   styles.css
```

Green (staged) files are ready to be committed.

> **Made a mistake staging?** `git restore --staged <file>` takes it back out of the staging area (your file contents are untouched).

---

## 4. `git commit` — take the snapshot

A **commit** is a permanent snapshot of everything currently staged. Every commit needs a **message** describing what changed.

```bash
git commit -m "Initial commit: link-in-bio page"
```

The `-m` flag lets you write the message inline (otherwise Git opens a text editor). You'll see something like:

```
[main (root-commit) a1b2c3d] Initial commit: link-in-bio page
 3 files changed, 120 insertions(+)
```

🎉 You just took your first snapshot. Run `git status` and it now says **"nothing to commit, working tree clean"** — everything is saved.

### Writing good commit messages

A commit message should finish the sentence *"If applied, this commit will..."*

- ✅ `Add dark mode toggle button`
- ✅ `Fix broken link in footer`
- ❌ `stuff`
- ❌ `asdfgh`
- ❌ `changes`

Keep it short (under ~50 characters), in the present tense. Your future self will thank you.

---

## 5. Making changes — the everyday loop

This is the loop you'll repeat forever. Let's do one full cycle.

1. **Edit a file.** Open `index.html` and change the tagline text, e.g.:
   ```html
   <p class="tagline">Home cook &middot; recipe writer &middot; Git learner</p>
   ```
   Save the file.

2. **See what changed.** Run:
   ```bash
   git status
   ```
   Now `index.html` shows under **"Changes not staged for commit"** (it's *modified*, not *untracked*, because Git already knows it).

3. **See the exact lines that changed:**
   ```bash
   git diff
   ```
   Git shows the old line in red (`-`) and the new line in green (`+`). Press `q` to quit the diff view.

4. **Stage and commit:**
   ```bash
   git add index.html
   git commit -m "Update tagline"
   ```

That's it. **edit → status → add → commit.** Do it again: change a color in `styles.css`, then stage and commit it with a clear message.

---

## 6. `git log` — view your history

`git log` shows all your snapshots, newest first:

```bash
git log
```

```
commit 7f3a1b... (HEAD -> main)
Author: Your Name <you@example.com>
Date:   Thu Jul 3 10:22:01 2026

    Update tagline

commit a1b2c3...
Author: Your Name <you@example.com>
Date:   Thu Jul 3 10:15:44 2026

    Initial commit: link-in-bio page
```

That wall of text gets long fast. These flags make it readable:

```bash
git log --oneline            # one line per commit
git log --oneline --graph    # adds a visual branch graph (useful later)
```

`--oneline` output:

```
7f3a1b2 Update tagline
a1b2c3d Initial commit: link-in-bio page
```

Press `q` to exit the log view.

---

## 7. Commit shortcuts

Once you're comfortable, these save keystrokes:

```bash
git add -A                          # stage ALL changes (new, modified, deleted)
git commit -am "Message"            # stage + commit tracked files in ONE step
```

> ⚠️ `git commit -am` only stages files Git **already tracks**. Brand-new (untracked) files still need a `git add` first. When in doubt, `git add .` then `git commit -m "..."`.

---

## Practice

In your `my-bio-site` folder, do a full run:

1. `git init` (if you haven't already).
2. `git add .` then `git commit -m "Initial commit: link-in-bio page"`.
3. Change the name in the `<h1>` of `index.html`. Run `git status` and `git diff` to see the change.
4. Commit it: `git add .` → `git commit -m "Change display name"`.
5. Change the `--terracotta` color in `styles.css`. Commit it with `git commit -am "Tweak accent color"`.
6. Run `git log --oneline`. You should see **three** commits. 🎉

---

## Cheat sheet

```bash
git init                      # start tracking this folder (once per project)
git status                    # what's changed? (run this all the time)
git add <file>                # stage one file
git add .                     # stage everything
git commit -m "message"       # snapshot the staged changes
git diff                      # see unstaged line-by-line changes
git log                       # full history
git log --oneline             # compact history
git commit -am "message"      # stage tracked files + commit in one step
git restore --staged <file>   # unstage a file
```

---

**Previous:** [Lesson 02 — Setup & Config](02-setup.md) &nbsp;|&nbsp; **Section index:** [Git & GitHub Workflows](../README.md) &nbsp;|&nbsp; **Next:** [Lesson 04 — Remotes & GitHub](04-remotes-github.md)
