# Lesson 01 — Foundations

**Goal:** Understand what Git is, what GitHub is (they're not the same thing!), and get a clear mental picture of the workflow before you type a single command.

---

## 1. The problem Git solves

Imagine you're writing an essay. You make a copy called `essay-final.doc`. Then you change something and save `essay-final-v2.doc`. Then `essay-FINAL-real.doc`. Then `essay-FINAL-real-USE-THIS-ONE.doc`.

Sound familiar? That's what coding without version control feels like — except worse, because a website is dozens of files that all depend on each other.

Now imagine a magic notebook that:

- Remembers **every version** of your project, forever.
- Lets you **go back in time** to any earlier version if you break something.
- Shows you **exactly what changed**, line by line, and when.
- Lets **multiple people** work on the same project without overwriting each other.

That magic notebook is **Git**.

---

## 2. What is Git?

**Git** is a _version control system_ — a tool that runs on your computer and tracks the history of a project.

Key facts to hold onto:

- Git is a **program you install** on your machine (Lesson 02).
- It works **entirely offline**. No internet needed to use it.
- It tracks a folder (your project) and every change you make inside it.
- A folder that Git is tracking is called a **repository** (or "repo" for short).

Think of Git as a camera. Every time you're happy with your work, you take a **snapshot** (called a _commit_). Git stores all your snapshots, so you can flip back through them any time.

---

## 3. What is GitHub? (a different thing!)

Beginners constantly mix these up, so let's be crystal clear:

|                    | Git                            | GitHub                                                                   |
| ------------------ | ------------------------------ | ------------------------------------------------------------------------ |
| What is it?        | A **program** on your computer | A **website** (github.com)                                               |
| Where does it run? | Offline, on your machine       | Online, in the cloud                                                     |
| What does it do?   | Tracks your project's history  | **Stores a copy** of your repo online so you can back it up and share it |
| Made by            | Linus Torvalds (2005)          | A company (now owned by Microsoft)                                       |

**Analogy:** Git is like the _camera_ that takes the photos. GitHub is like _Google Photos_ — the online place you upload them to back them up and share with others.

You can use Git with **no GitHub at all**. But GitHub is where teams collaborate, so we use both together. (Alternatives to GitHub exist — GitLab, Bitbucket — but GitHub is the most popular by far.)

---

## 4. The workflow overview

Here's the whole journey your code takes. Don't worry about memorizing the commands yet — just get the shape in your head.

```
   YOUR COMPUTER                                    THE CLOUD
   ┌───────────────────────────────────────┐       ┌──────────────┐
   │                                        │       │              │
   │  Working      Staging      Local       │       │   GitHub     │
   │  Directory    Area         Repository  │       │   (remote)   │
   │                                        │       │              │
   │  [edit] ─add─> [ ✓ ] ─commit─> [ ● ● ● ]│─push─>│  [ ● ● ● ]   │
   │  files                         history  │       │   backup     │
   │                                        │<─pull─│              │
   └───────────────────────────────────────┘       └──────────────┘
```

Three places live on **your computer**:

1. **Working Directory** — the actual files you edit. Your normal folder.
2. **Staging Area** — a "waiting room" where you gather the changes you want to save next. (`git add` puts things here.)
3. **Local Repository** — the saved history of snapshots. (`git commit` moves staged changes here.)

And one place lives **in the cloud**:

1. **Remote (GitHub)** — an online copy of your repository. (`git push` uploads; `git pull` downloads.)

The everyday loop is:

> **edit → `add` → `commit` → `push`**

You'll do that thousands of times in your career. This section drills it until it's automatic.

---

## 5. Why the "staging area" exists

New learners often ask: _why two steps (`add` then `commit`)? Why not save directly?_

Because the staging area lets you **choose exactly what goes into each snapshot**. Say you fixed a bug _and_ changed some colors. You can commit the bug fix by itself ("Fix login button"), then commit the colors separately ("Update brand palette"). Two clean, meaningful snapshots instead of one messy one.

You'll appreciate this later. For now, just know: **`add` = "include this in my next snapshot"**, **`commit` = "take the snapshot."**

---

## Recap

- **Git** = version-control program on your computer. **GitHub** = website that stores repos online.
- A tracked project is a **repository**.
- A saved snapshot is a **commit**.
- Code flows: **Working Directory → (add) → Staging Area → (commit) → Local Repo → (push) → GitHub**.

Next up: install Git and set it up.

---

**Section index:** [Git & GitHub Workflows](../README.md) &nbsp;|&nbsp; **Next:** [Lesson 02 — Setup & Config](02-setup.md)
