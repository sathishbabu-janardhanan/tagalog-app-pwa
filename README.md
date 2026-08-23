# Tagalog Para sa Araw-araw

A small installable progressive web app for practicing practical Tagalog through flashcards, quizzes, pronunciation, and live voice translation.

## Features

- Daily Tagalog phrase flashcards
- Quick quizzes with progress tracking
- Browser text-to-speech pronunciation
- Voice input and live translation through the MyMemory API
- Offline caching through a service worker
- Installable on supported mobile and desktop browsers

## Run locally

Because service workers only work on secure origins or localhost, serve the files with a local web server rather than opening `index.html` directly.

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> in a browser.

## Deploy with Netlify

The repository includes `netlify.toml` for a no-build static deployment from the repository root.

1. In Netlify, choose **Add new site > Import an existing project**.
2. Select the GitHub repository `sathishbabu-janardhanan/tagalog-app-pwa`.
3. Keep the detected settings: no build command and `.` as the publish directory.
4. Set the production branch to `main` and deploy.

After the repository is linked, pushes to `main` trigger a new Netlify deploy automatically. Pull requests can be configured to create deploy previews.

## Continuous integration

GitHub Actions runs `.github/workflows/ci.yml` on every push to `main` and every pull request targeting `main`. It validates the manifest, required PWA assets, and the HTML references to the manifest and service worker.

The site must be served over HTTPS for installation, service-worker caching, microphone access, and speech features to work reliably.

## Browser support

The core flashcards and quizzes work without external services. Voice features depend on browser support for the Web Speech API, and live translation requires network access to `api.mymemory.translated.net`.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Application markup, styles, and client-side logic |
| `manifest.json` | PWA installation metadata |
| `service-worker.js` | Offline asset caching |
| `icon-192.png`, `icon-512.png` | Application icons |
