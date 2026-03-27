# RankForge — Cloudflare Pages Deployment Guide

## What's in this folder

```
rankforge/
├── index.html          ← Frontend (all HTML, CSS, JS)
├── functions/
│   └── api.js          ← Serverless function (secure API proxy)
├── wrangler.toml       ← Cloudflare config
└── DEPLOY.md           ← This guide
```

---

## Step 1 — Create a free GitHub repository

1. Go to https://github.com/new
2. Name it `rankforge` (or anything you like)
3. Set it to **Public** or **Private** (both work)
4. Click **Create repository**
5. Upload the three files: `index.html`, `wrangler.toml`, and the `functions/api.js` file
   - Make sure `functions/api.js` is inside a folder called `functions`
   - Your repo should look like:
     ```
     /index.html
     /wrangler.toml
     /functions/api.js
     ```

---

## Step 2 — Connect to Cloudflare Pages (free)

1. Go to https://pages.cloudflare.com and sign up free
2. Click **Create a project** → **Connect to Git**
3. Authorize GitHub and select your `rankforge` repo
4. Configure build settings:
   - **Framework preset:** None
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/` (just a slash)
5. Click **Save and Deploy**

Cloudflare will deploy your site to a URL like:
`https://rankforge.pages.dev`

---

## Step 3 — Add your Anthropic API Key (CRITICAL)

This is the most important step. Without it the app cannot call Claude AI.

1. In Cloudflare Pages dashboard → your project → **Settings**
2. Click **Environment Variables**
3. Click **Add variable**
4. Set:
   - **Variable name:** `ANTHROPIC_API_KEY`
   - **Value:** `sk-ant-api03-xxxxxxxxxxxxxxxx` ← your real key
5. Set environment to **Production** (and optionally **Preview**)
6. Click **Save**
7. Go to **Deployments** → click **Retry deployment** (to pick up the new variable)

Get your API key at: https://console.anthropic.com/

---

## Step 4 — Test it

Visit your Cloudflare Pages URL, enter some keywords, and click Generate.

If you see an error like `ANTHROPIC_API_KEY is not set`, re-check Step 3.

---

## How it works (architecture)

```
User Browser  →  index.html  →  POST /api  →  functions/api.js  →  Anthropic API
                 (frontend)      (same domain,   (Cloudflare Worker,    (Claude AI)
                                  no CORS issue)  key stays secret)
```

The key difference from your local file:
- **Local file:** Browser → Anthropic API directly → BLOCKED by CORS
- **Cloudflare:** Browser → Your Worker → Anthropic API → Works perfectly

Your API key is NEVER in the frontend code. It lives only in Cloudflare's encrypted environment.

---

## Custom domain (optional)

In Cloudflare Pages → your project → **Custom domains** → Add your domain.
It will auto-provision SSL for free.

---

## Costs

- Cloudflare Pages: **Free** (unlimited requests on free plan)
- Anthropic API: Pay per use (~$0.003 per blueprint generated with Claude Sonnet)
