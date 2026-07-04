# Lesson 05 — Collaboration

**Goal:** Work the way real teams work. Clone a repo, create branches, open a pull request, and merge it. This is where Git goes from "personal backup" to "team superpower."

---

## 1. `git clone` — copy a repo to your machine

So far you've *pushed* a project you already had. But usually you **start** by grabbing an existing repo from GitHub — a teammate's project, an open-source one, or your own on a new computer. That's what `clone` does: it downloads the full repo (all files **and** all history) in one command.

On any repo's GitHub page, click the green **Code** button and copy the **HTTPS** URL (it starts with `https://`). Then:

```bash
git clone https://github.com/yourname/my-bio-site.git
```

This creates a `my-bio-site` folder that's **already** connected to `origin` — no `git init`, no `git remote add` needed. Clone is how nearly every real project starts on your machine.

### A note on HTTPS and logging in

We use **HTTPS URLs** throughout this course because they're the simplest to start with — cloning a public repo needs no setup at all.

The one thing to know: the first time you **push** over HTTPS, GitHub asks you to prove it's you. As you saw in [Lesson 04](04-remotes-github.md#3-git-push-upload-your-commits), that's a **browser popup** or a **Personal Access Token** (GitHub no longer accepts your account password on the command line). Once you sign in, your computer remembers it and won't ask again.

> **Going further (optional):** teams often switch to **SSH keys** later — a one-time setup that skips the login prompt entirely. You don't need it for this course; when you're curious, GitHub's ["Connecting with SSH"](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) guide walks through it.

---

## 2. Branching — work without breaking `main`

A **branch** is a parallel copy of your project where you can experiment safely. Your stable code stays on `main`; you build new features on separate branches, then merge them back when they're ready.

**Why?** So `main` always works. You can have a half-finished feature on a branch without it affecting the live site.

```bash
git branch                       # list branches (* marks the current one)
git switch -c add-contact-link   # create a new branch AND switch to it
```

> Older tutorials use `git checkout -b add-contact-link` — it does the same thing. `switch` is the newer, clearer command.

Now you're on `add-contact-link`. Make a change — e.g. add a new link in `index.html`:

```html
<a class="link" href="mailto:ada@example.com">Email me</a>
```

Commit it as usual:

```bash
git add .
git commit -m "Add email link"
```

This commit lives **only** on your branch. Switch back to `main` and the change vanishes:

```bash
git switch main      # the email link is gone here
git switch add-contact-link   # ...and back
```

Same files, two parallel versions. That's the magic of branches.

Push the branch to GitHub:

```bash
git push -u origin add-contact-link
```

---

## 3. Pull requests — propose your changes

A **pull request** (PR) says: *"Here are my changes on this branch — please review them and merge them into `main`."* It's the heart of team collaboration and code review.

1. After pushing your branch, go to your repo on GitHub. A yellow banner appears: **"Compare & pull request."** Click it. (Or: **Pull requests** tab → **New pull request**.)
2. Set **base:** `main` ← **compare:** `add-contact-link`.
3. Write a **title** ("Add email link") and a **description** of what and why.
4. Click **Create pull request**.

Now anyone can:

- See the exact **diff** (what changed) under the **Files changed** tab.
- Leave **comments** on specific lines.
- **Approve** it or request changes.

On a real team, a teammate reviews your PR before it's merged. On a solo project, the PR is still useful — it's a clean record of each feature, and it's required for the Vercel preview deploys you'll see in Lesson 06.

---

## 4. Merging — combining branches

**Merging** takes the commits from your branch and folds them into `main`.

### The easy way — merge on GitHub

On your open pull request, once it's approved, click the green **Merge pull request** button → **Confirm merge**. GitHub offers a few styles:

- **Create a merge commit** — keeps every commit from the branch, adds one "merge" commit. The default.
- **Squash and merge** — combines all the branch's commits into **one** tidy commit on `main`. Great for keeping history clean. Popular on real teams.
- **Rebase and merge** — replays the commits onto `main` with no merge commit. (Advanced — skip for now.)

After merging, delete the branch (GitHub offers a button) — it's served its purpose.

Then bring the merged `main` back to your computer:

```bash
git switch main
git pull            # your local main now has the email link
```

### Merge conflicts

Sometimes two branches change the **same line** of the same file. Git can't guess which version wins, so it pauses and asks **you**. You'll see markers like this in the file:

```
<<<<<<< HEAD
<p class="tagline">Home cook and recipe writer</p>
=======
<p class="tagline">Home cook, baker, and Git learner</p>
>>>>>>> add-contact-link
```

To resolve: **edit the file** to what you actually want, **delete the `<<<<`, `====`, `>>>>` marker lines**, then:

```bash
git add index.html
git commit            # completes the merge
```

Conflicts feel scary the first time but they're just Git asking you to make a decision. Read the two versions, pick the right result, remove the markers, commit. Done.

---

## Practice

1. On `main`, create a branch: `git switch -c add-contact-link`.
2. Add a new link to `index.html`, commit it, and push the branch.
3. Open a **pull request** on GitHub. Look at the **Files changed** diff.
4. **Squash and merge** it. Delete the branch.
5. Locally: `git switch main` → `git pull`. Confirm your change is now on `main`.

> Bonus: `git clone` your repo into a *different* folder (e.g. on your Desktop) to prove clone gives you a complete, ready-to-work copy.

---

## Cheat sheet

```bash
git clone <https-url>                  # copy a repo to your machine
git branch                             # list branches
git switch -c <name>                   # create + switch to a new branch
git switch <name>                      # switch to an existing branch
git push -u origin <branch>            # push a new branch to GitHub
git merge <branch>                     # merge a branch into the current one
```

---

**Previous:** [Lesson 04 — Remotes & GitHub](04-remotes-github.md) &nbsp;|&nbsp; **Section index:** [Git & GitHub Workflows](../README.md) &nbsp;|&nbsp; **Next:** [Lesson 06 — Deployment (CI/CD)](06-deployment.md)
