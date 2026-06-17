# Ruffwood.ai — Website

A single, self-contained static site. Everything (logo, fonts, runtime) is inlined
into `index.html` — there are no other files to deploy and no build step.

```
site/
└── index.html   ← the entire website
```

To update the site later: get a fresh export, replace `index.html`, commit/upload.

---

## Deploy — Option 1: Cloudflare Pages (recommended, free)

Your DNS is already on Cloudflare, so this is the least friction.

1. Push this folder to a GitHub repo (see "Push to GitHub" below), **or** skip Git
   entirely: Cloudflare dashboard → **Workers & Pages → Create → Pages →
   Upload assets**, then drag `index.html` in.
2. If using Git: **Create → Pages → Connect to Git**, pick the repo.
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: `/` (or `site` if you committed the parent folder)
3. After the first deploy, go to the project's **Custom domains** tab and add
   `ruffwood.ai` (and `www.ruffwood.ai`). Cloudflare wires the DNS automatically.
4. HTTPS is automatic.

---

## Deploy — Option 2: DigitalOcean App Platform (free static tier)

1. Push this folder to a GitHub repo (below).
2. DO dashboard → **Create → Apps → GitHub**, authorize, pick the repo.
3. DO detects a static site. Set:
   - Resource type: **Static Site**
   - Output directory: `/` (or `site`)
   - Build command: *(none)*
4. Deploy → you get a `*.ondigitalocean.app` URL.
5. **Settings → Domains → Add Domain** → `ruffwood.ai`. DO shows the exact
   DNS records — add them in Cloudflare (set those records to **DNS only /
   grey-cloud** so DO can issue the cert), then HTTPS provisions automatically.

---

## Deploy — Option 3: any static host

It's one file. Upload `index.html` to S3/Spaces, nginx, Vercel, Netlify, GitHub
Pages — anywhere that serves static files. Make sure it's served as the index
document at the domain root.

---

## Push to GitHub

From this folder:

```bash
git init
git add .
git commit -m "Ruffwood.ai site"
git branch -M main
git remote add origin https://github.com/<you>/ruffwood-site.git
git push -u origin main
```

No GitHub CLI? Create an empty repo on github.com, then use its **"uploading an
existing file"** link and drag `index.html` + `README.md` in.

---

## Notes

- The contact button is a `mailto:brett@ruffwood.ai` link. For a real contact
  **form**, you'll need a form service (Formspree, Cloudflare Pages Functions,
  etc.) or a small backend — ask and it can be added.
- This export is fully static and safe to host publicly as-is.
