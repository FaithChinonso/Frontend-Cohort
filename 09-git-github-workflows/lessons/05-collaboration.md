# Lesson 05 — Collaboration

**Goal:** Work the way real teams work. Set up SSH keys, clone a repo, create branches, open a pull request, and merge it. This is where Git goes from "personal backup" to "team superpower."

---

## 1. SSH keys — stop typing passwords

Until now, pushing may have prompted you to log in. **SSH keys** fix that: they're a pair of cryptographic files that prove it's you, so GitHub trusts your machine automatically.

You create a **key pair**: a **private key** (stays secret on your computer, never share it) and a **public key** (you give this to GitHub).

### Step 1 — Check for existing keys

```bash
ls ~/.ssh
```

If you see `id_ed25519` and `id_ed25519.pub`, you already have keys — skip to Step 3.

### Step 2 — Generate a key

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Press **Enter** at every prompt to accept the defaults (no passphrase is fine for practice). This creates the two files above.

### Step 3 — Copy your PUBLIC key

```bash
# macOS
pbcopy < ~/.ssh/id_ed25519.pub

# Windows (Git Bash)
cat ~/.ssh/id_ed25519.pub | clip

# Linux
cat ~/.ssh/id_ed25519.pub    # then select + copy the output
```

⚠️ Copy the `.pub` file — the **public** one. Never share the file without `.pub`.

### Step 4 — Add it to GitHub

1. GitHub → click your avatar → **Settings** → **SSH and GPG keys**.
2. **New SSH key** → paste → **Add SSH key**.

### Step 5 — Test it

```bash
ssh -T git@github.com
```

You should see: `Hi yourname! You've successfully authenticated...`

Now use **SSH URLs** for remotes (they start with `git@github.com:` instead of `https://`). You can switch an existing repo:

```bash
git remote set-url origin git@github.com:yourname/my-bio-site.git
```

Pushes now happen with no password prompt. 🔑

---

## 2. `git clone` — copy a repo to your machine

`clone` downloads a full repo (all files + all history) from GitHub to your computer. This is how you get *someone else's* project, or your own on a new machine.

```bash
git clone git@github.com:yourname/my-bio-site.git
```

This creates a `my-bio-site` folder, already connected to `origin` — no `git init` or `git remote add` needed. Clone is how every real project starts on your machine.

---

## 3. Branching — work without breaking `main`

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

## 4. Pull requests — propose your changes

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

## 5. Merging — combining branches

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

### The command-line way

You can also merge locally:

```bash
git switch main
git merge add-contact-link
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

1. Set up SSH keys and confirm `ssh -T git@github.com` greets you by name.
2. On `main`, create a branch: `git switch -c add-contact-link`.
3. Add a new link to `index.html`, commit it, and push the branch.
4. Open a **pull request** on GitHub. Look at the **Files changed** diff.
5. **Squash and merge** it. Delete the branch.
6. Locally: `git switch main` → `git pull`. Confirm your change is now on `main`.

---

## Cheat sheet

```bash
ssh-keygen -t ed25519 -C "you@email"   # make an SSH key pair
ssh -T git@github.com                  # test SSH auth

git clone <url>                        # copy a repo to your machine
git branch                             # list branches
git switch -c <name>                   # create + switch to a new branch
git switch <name>                      # switch to an existing branch
git push -u origin <branch>            # push a new branch to GitHub
git merge <branch>                     # merge a branch into the current one
```

---

**Previous:** [Lesson 04 — Remotes & GitHub](04-remotes-github.md) &nbsp;|&nbsp; **Section index:** [Git & GitHub Workflows](../README.md) &nbsp;|&nbsp; **Next:** [Lesson 06 — Deployment (CI/CD)](06-deployment.md)
