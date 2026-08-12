# Meridian Estates — Real Estate Landing Page

A modern, fully responsive real estate landing page built with plain HTML, CSS, and vanilla JavaScript, using Font Awesome for icons.

## Files
- `index.html` — all page markup and content
- `style.css` — all styling (design tokens at the top of the file)
- `script.js` — mobile menu, scroll effects, form handling

## How to preview locally
Just double-click `index.html`, or open it in your browser directly. No build step needed.

## How to deploy on GitHub Pages (step by step)

1. **Create a new repository** on GitHub (e.g. `real-estate-landing-page`). Keep it Public.
2. **Upload these 3 files** (`index.html`, `style.css`, `script.js`) to the repository root — either via "Add file → Upload files" on GitHub's website, or with git:
   ```bash
   git init
   git add .
   git commit -m "Real estate landing page"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/real-estate-landing-page.git
   git push -u origin main
   ```
3. In your repository, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to `Deploy from a branch`.
5. Under "Branch", select `main` and folder `/ (root)`, then click **Save**.
6. Wait 1–2 minutes. GitHub will show you a live link like:
   `https://YOUR-USERNAME.github.io/real-estate-landing-page/`
7. Share both links with your mentor:
   - Live site: the link from step 6
   - Repository: `https://github.com/YOUR-USERNAME/real-estate-landing-page`

## Notes for your submission
- All images are loaded from Unsplash and randomuser.me — replace with your own images anytime by swapping the `src` URLs in `index.html`.
- Icons use Font Awesome via CDN (already linked in `index.html`, no install needed).
- Design tokens (colors, fonts) are declared as CSS variables at the top of `style.css` — change them there to re-theme the whole site at once.
