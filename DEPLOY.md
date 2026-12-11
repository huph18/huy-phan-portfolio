# Deploying to huph18.github.io/huy-phan-portfolio

## 1. Create the repo
Repo: github.com/huph18/huy-phan-portfolio (already created).

## 2. Upload the site (pick one)

**Browser (no terminal):** on the empty repo page, click "uploading an existing file", drag in everything from this folder
(index.html and the css, js, projects, assets folders), then Commit.

**Terminal:**
```
cd path/to/this/folder
git init
git add .
git commit -m "Portfolio site"
git branch -M main
git remote add origin https://github.com/huph18/huy-phan-portfolio.git
git push -u origin main
```

## 3. Turn on Pages
Repo → Settings → Pages → Source: "Deploy from a branch" → Branch: main, folder: / (root) → Save.
After about a minute the site is live at https://huph18.github.io/huy-phan-portfolio/

## Later
- New resume: replace assets/Huy_Phan_Resume.pdf and assets/resume-preview.png (same filenames).
- Moto Market screenshots: see the commented-out <figure> in projects/moto-market.html.
- When the Moto Market repo is public: swap the "Request code access" button (comment in projects/moto-market.html).
- Old site: phanhuy18.github.io still exists. Delete or archive that repo, or point it here, so recruiters don't find two portfolios.
