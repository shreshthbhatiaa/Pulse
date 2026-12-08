# Pulse — Blood pressure tracker

A responsive, local-first blood pressure tracking web app built with HTML, CSS, and JavaScript.

## Run locally

Open `index.html` in a modern browser. Chart.js and on-device OCR are loaded from CDNs, so those features need an internet connection. Bluetooth support depends on browser and monitor compatibility and generally requires HTTPS or localhost.

## Publish with GitHub Pages

This project is a static site and can be published from the repository root:

1. Push the project files to a GitHub repository.
2. Open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
4. Wait for the Pages deployment and open the URL shown in that settings panel.

GitHub Pages sites are publicly accessible. With GitHub Free, Pages requires a public repository. The app stores readings in each visitor's browser LocalStorage; it does not upload them to GitHub or synchronize them across devices. Caregiver sharing and remote alerts need a backend.

## Data and medical use

This app is for personal tracking and does not diagnose or replace medical care. Use the review prompts for concerning readings and contact a healthcare professional when needed. Clearing browser storage removes locally saved readings, so export or back up records you want to keep.
