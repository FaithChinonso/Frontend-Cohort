# Lesson 02 — Setup & Config

**Goal:** Install Git, tell it who you are, and get your own copy of the sample project ready to practice on.

---

## 1. Check if Git is already installed

Open your terminal:

- **macOS** — open the **Terminal** app (Cmd+Space, type "Terminal").
- **Windows** — install **[Git for Windows](https://git-scm.com/download/win)** first, then use the **Git Bash** app it gives you.
- **Linux** — open your usual terminal.

Type this and press Enter:

```bash
git --version
```

If you see something like `git version 2.43.0`, you already have it — skip to step 3. If you see "command not found," install it in step 2.

---

## 2. Install Git

- **Windows:** download and run the installer from **[git-scm.com/download/win](https://git-scm.com/download/win)**. Click "Next" through all the defaults — they're fine. This also installs **Git Bash**, the terminal you'll use.
- **macOS:** the easiest way is to run `git --version` — if Git isn't installed, macOS pops up a dialog offering to install the developer tools. Click **Install**. (Or use [Homebrew](https://brew.sh): `brew install git`.)
- **Linux (Debian/Ubuntu):**
  ```bash
  sudo apt update && sudo apt install git
  ```

Run `git --version` again to confirm it worked.

---

## 3. Tell Git who you are

Every snapshot (commit) you take is stamped with your name and email, so history shows *who* changed *what*. You set this once, and it applies to every project on your computer. That's what `--global` means.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

> **Use the same email as your GitHub account.** That's how GitHub connects your commits to your profile later.

Check it worked:

```bash
git config --global user.name
git config --global user.email
```

---

## 4. Set your default branch name

Every repo starts on a default branch. The modern standard name is `main` (older Git used `master`). Set it once so all new repos use `main`:

```bash
git config --global init.defaultBranch main
```

Don't worry about what a "branch" is yet — Lesson 05 covers that. Just run this now.

---

## 5. (Optional) Set your editor

Sometimes Git opens a text editor to ask you for a message. By default it may open **Vim**, which is confusing for beginners (to exit Vim: press `Esc`, then type `:q!` and Enter). To use VS Code instead:

```bash
git config --global core.editor "code --wait"
```

---

## 6. Meet the sample project

For the rest of this section you'll practice on a tiny website. Look inside [../sample-project/](../sample-project/):

| File | What it is |
|------|-----------|
| `index.html` | A simple "link in bio" page — an avatar, a name, and a list of links. |
| `styles.css` | The styling (uses the same Tasty Bites color palette from Section 03). |
| `script.js` | A tiny script that adds a "dark mode" toggle button. |

**Set up your own copy to practice on** (so you never touch the course's own Git history):

1. Copy the `sample-project` folder somewhere outside this course — e.g. your **Desktop**. Rename it `my-bio-site`.
2. Open that folder in VS Code (`File → Open Folder`).
3. Open `index.html` in your browser by double-clicking it. You should see the page.

From here on, "your project folder" means this copy, `my-bio-site`.

---

## Recap

- `git --version` — check Git is installed.
- `git config --global user.name "..."` and `user.email "..."` — stamp your identity on commits.
- `git config --global init.defaultBranch main` — new repos start on `main`.
- You have your own copy of the sample site ready to track.

Next: actually start tracking it with Git.

---

**Previous:** [Lesson 01 — Foundations](01-foundations.md) &nbsp;|&nbsp; **Section index:** [Git & GitHub Workflows](../README.md) &nbsp;|&nbsp; **Next:** [Lesson 03 — The Core Workflow](03-core-workflow.md)
