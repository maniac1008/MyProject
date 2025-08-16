# MAYA — Static Website (GitHub Pages ready)

This repository contains a **static, responsive landing page** for the MAYA brand — a futuristic, mystical herbal brand.  
It is intentionally minimal so you can deploy quickly (GitHub Pages, Netlify, Vercel, etc.) and later add product pages or connect to a store.

## What’s included
- `index.html` — homepage
- `styles.css` — single stylesheet with design tokens and layout
- Images are SVG placeholders; replace with your product photography
- `README.md` — this file

## Quick local preview
Open `index.html` in your browser, or run a simple static server:

```bash
# Python 3
python -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages
1. Create a new GitHub repository (e.g. `maya-website`).
2. Commit all files and push to the repository.
3. On GitHub, go to *Settings → Pages*, choose branch `main` (or `gh-pages`) and folder `/ (root)`, save.
4. After a minute, your site will be available at `https://<your-username>.github.io/<repo>/`.

## Next steps I can help with
- Convert this static site into a React + Tailwind project (Next.js) and push to GitHub.
- Add e‑commerce hooks (Shopify Buy SDK / Stripe).
- Create product detail pages & SEO meta tags.
