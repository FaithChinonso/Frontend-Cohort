# Lesson 06 — Deployment (CI/CD)

**Goal:** Put your site on the real internet with a public URL. Connect your GitHub repo to **Vercel** so that every push automatically deploys — the final piece of the modern front-end workflow.

---

## 1. What is CI/CD?

**CI/CD** stands for **Continuous Integration / Continuous Deployment**. It sounds fancy but the idea is simple:

> **Every time you push code to GitHub, it automatically gets tested and deployed — no manual steps.**

- **Continuous Integration (CI)** — when you push, an automated system checks your code (runs tests, checks it builds). Catches broken code early.
- **Continuous Deployment (CD)** — if the checks pass, your changes go **live** automatically.

In the old days, "deploying" meant manually copying files onto a server via FTP — slow and error-prone. Today, tools like **Vercel** do it for you. You `git push`, and 20 seconds later your live site is updated. That's the payoff for everything you learned in this section.

---

## 2. What is Vercel?

**Vercel** is a free hosting platform built for front-end sites. It connects to your GitHub repo and:

- Gives your site a public URL (like `my-bio-site.vercel.app`).
- **Redeploys automatically** every time you push to `main`.
- Creates a **preview URL** for every pull request, so you can see changes before merging.

It's perfect for static sites like ours (just HTML/CSS/JS) and for React/Next.js apps later. Alternatives exist (**Netlify**, **GitHub Pages**, **Cloudflare Pages**) and work similarly — we'll use Vercel.

---

## 3. Deploy your site

Make sure your `my-bio-site` is pushed to GitHub (Lesson 04). Then:

1. Go to **[vercel.com](https://vercel.com)** and click **Sign Up**.
2. Choose **Continue with GitHub** — this links the two accounts. Authorize Vercel when asked.
3. On your Vercel dashboard, click **Add New… → Project**.
4. Find **`my-bio-site`** in the list of your repos and click **Import**.
5. Vercel auto-detects it's a static site. You don't need to change any settings — leave the defaults.
6. Click **Deploy**.

Wait ~20 seconds. You'll see confetti 🎉 and a live URL like `https://my-bio-site.vercel.app`. Click it — **your site is on the internet.** Share that link with anyone.

---

## 4. The magic: auto-deploy on push

This is where everything you learned clicks together. Try it:

1. On your computer, edit `index.html` — change your name or add a link.
2. Commit and push:
   ```bash
   git add .
   git commit -m "Update name on live site"
   git push
   ```
3. Watch your Vercel dashboard — a new deployment starts **automatically**. In ~20 seconds, refresh your live URL. Your change is live. 🚀

You didn't touch a server. You didn't upload anything manually. **You just wrote code and pushed it — Vercel did the rest.** That's CI/CD.

---

## 5. Preview deployments for pull requests

Remember pull requests from Lesson 05? Vercel makes them even better:

1. Create a branch, make a change, push it, and open a **pull request** (like Lesson 05).
2. Within a few seconds, **Vercel posts a comment on your PR** with a unique **preview URL**.
3. Open that URL — it's your change deployed in isolation, *before* it's merged into `main`.

This is huge for teams: reviewers can **click and test** your actual change, not just read the code. When the PR is merged into `main`, the change flows to your real live site automatically.

---

## 6. The complete workflow — you now know it all

Here's the full loop a professional front-end developer runs every day. You've learned every step in this section:

```
1. git pull                          # get the latest (Lesson 04)
2. git switch -c my-feature          # branch off (Lesson 05)
3. ...edit files...                  # do the work (Lesson 03)
4. git add . && git commit -m "..."  # snapshot it (Lesson 03)
5. git push -u origin my-feature     # push the branch (Lesson 04/05)
6. Open a Pull Request on GitHub     # propose it (Lesson 05)
      └─ Vercel builds a preview URL  # test it live (Lesson 06)
7. Review → Merge the PR             # combine into main (Lesson 05)
      └─ Vercel auto-deploys to prod  # it's live! (Lesson 06)
8. git switch main && git pull       # sync your machine (Lesson 04)
```

That's the modern front-end workflow, end to end. **This is how real software ships.**

---

## Practice

1. Sign up for Vercel with your GitHub account.
2. Import and deploy `my-bio-site`. Open your live `.vercel.app` URL.
3. Make a change locally, push it, and watch it auto-deploy.
4. Open a pull request on a branch and find Vercel's **preview URL** in the PR comments.
5. Merge the PR and confirm the change reaches your live production URL.

---

## Cheat sheet

```
CI/CD   = code automatically tested + deployed on every push
Vercel  = free host that redeploys your site when you push to GitHub

Deploy once:  vercel.com → Add Project → import repo → Deploy
After that:   git push  →  automatic redeploy (no manual steps)
Per PR:       Vercel posts a preview URL to test before merging
```

---

## 🎉 You finished the section!

You can now version-control any project, back it up on GitHub, collaborate through branches and pull requests, and ship it live with a professional CI/CD pipeline. This workflow will carry you through your entire career.

---

**Previous:** [Lesson 05 — Collaboration](05-collaboration.md) &nbsp;|&nbsp; **Section index:** [Git & GitHub Workflows](../README.md) &nbsp;|&nbsp; **Course home:** [Tasty Bites](../../README.md)
