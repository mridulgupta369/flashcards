# Flashcards (React + Vite) — GitHub Pages Ready

A responsive flashcards web app with CSV import, localStorage, and swipe/keyboard controls.

## Local Dev
```bash
npm i
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Deploy to GitHub Pages (via GitHub Actions)
1. Create a GitHub repo and push this project.
2. Go to **Settings → Pages** and set **Source: GitHub Actions**.
3. Push to the `main` branch. The included workflow `.github/workflows/deploy.yml` will build and deploy.
4. Your site will be available at `https://<user>.github.io/<repo-name>/`.

The workflow sets `VITE_BASE` to `/<repo-name>/` so routing works correctly under the subpath.
