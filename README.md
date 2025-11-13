# viscious

## Preview the little site

I added a tiny static page in `index.html` plus `styles.css`. To preview locally run:

```bash
cd /workspaces/viscious
python3 -m http.server 8000
# then open http://localhost:8000 in your browser
```

If you'd like, I can customize the lines, add a photo, or make it deployable (GitHub Pages). 
The page now includes a placeholder SVG photo at `assets/photo.svg`. To replace it with a real photo:

```bash
# put your image at /workspaces/viscious/assets/photo.jpg (or .png)
# and update the `src` in index.html to the new filename, e.g.:
#   <img src="assets/photo.jpg" alt="Her smiling face" class="avatar">
```

If you want, I can update the HTML to accept different image filenames automatically or convert your uploaded image to a correctly sized avatar.

## Deploying to GitHub Pages

I added a GitHub Actions workflow (`.github/workflows/deploy.yml`) that publishes a `public/` folder to the `gh-pages` branch when you push to `main`.

How it works:
- On `push` to `main`, the workflow copies `index.html`, `styles.css`, and the `assets/` folder into a temporary `public/` folder.
- It then uses `peaceiris/actions-gh-pages` to push `public/` to the `gh-pages` branch.

To enable deployment yourself:

1. Commit and push the new workflow and site files:

```bash
cd /workspaces/viscious
git add .github/workflows/deploy.yml
git add index.html styles.css assets
git commit -m "Add GitHub Pages deployment workflow"
git push origin main
```

2. Wait a few minutes for the Actions workflow to finish. You can watch the run at `https://github.com/<owner>/<repo>/actions` (replace `<owner>` and `<repo>`).

3. After the workflow completes, your site will be available at:

```
https://<owner>.github.io/<repo>/
```

Replace `<owner>` and `<repo>` with your GitHub username and repository name (for this repo the URL will be `https://njerivictor040-svg.github.io/viscious/`).

Notes:
- The workflow uses the built-in `GITHUB_TOKEN`, so no extra secrets are required.
- If you prefer publishing from the `main` branch's `/docs` folder instead, I can update the workflow accordingly.
