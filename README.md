# danny-resume-website

A single self-contained `index.html` — no build step, no dependencies, no CDN calls.
Open it directly in a browser, or host it anywhere for free.

## View it locally
Just double-click `index.html`, or:
```
python3 -m http.server 8000
```
then open http://localhost:8000

## Deploy to GitHub Pages (free)

1. Create a new repo on github.com (public, **no** README/gitignore/license — this folder already has files):
   https://github.com/new

2. From this folder, point it at your new repo and push (replace `YOUR-USERNAME`):
   ```
   git remote add origin https://github.com/YOUR-USERNAME/danny-resume-website.git
   git branch -M main
   git push -u origin main
   ```

3. On GitHub: go to the repo → **Settings** → **Pages** → under "Build and deployment" set
   **Source: Deploy from a branch**, branch **main**, folder **/ (root)** → Save.

4. Your site will be live in a minute or two at:
   `https://YOUR-USERNAME.github.io/danny-resume-website/`

No account beyond the free GitHub account is needed, and GitHub Pages hosting itself is free.
