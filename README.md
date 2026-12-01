# VISTAR — Shrismruti Burgul · Textile Designer portfolio

Static site: `index.html` + `img/`. No build step.

## Push to GitHub
1. Create an empty repo on github.com (e.g. `vistar-portfolio`).
2. In this folder:
   ```
   git init
   git add .
   git commit -m "VISTAR portfolio"
   git branch -M main
   git remote add origin https://github.com/<your-username>/vistar-portfolio.git
   git push -u origin main
   ```
   (Or use GitHub Desktop / "Upload files" on github.com and drag in everything from this folder.)

## Deploy on Vercel
1. vercel.com → Add New → Project → Import the GitHub repo.
2. Framework Preset: **Other**. Build Command: leave empty. Output Directory: leave empty (root).
3. Deploy. Every later `git push` redeploys automatically.

## Editing
- Contact details: search `const CONTACT` in `index.html`.
- Projects: search `const PROJECTS`; images live in `img/`.
- Fonts and GSAP load from Google Fonts / cdnjs, so the site needs internet.
