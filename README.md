# GHOSTTAB 👻

**A clean, iPhone-friendly web launchpad.**

GHOSTTAB is a lightweight Progressive Web App (PWA) designed to be opened in Safari and added to an iPhone Home Screen.

## Features

- Search with Google, DuckDuckGo, or Bing
- Enter a website address
- Quick links to popular websites
- Dark, mobile-first interface
- Installable PWA manifest and app icon
- Basic offline caching for the launch page

## Run locally

Serve this folder with any static web server. Service workers require HTTPS or localhost.

## Deploy with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Wait for the Pages deployment. The site URL will be shown in Settings → Pages.

## Add to iPhone Home Screen

1. Open the deployed Pages URL in Safari.
2. Tap **Share**.
3. Choose **Add to Home Screen**.

## Important iOS note

GHOSTTAB is a web app / launchpad, not a replacement browser engine. iOS opens websites using the browser environment provided by the system. It does not bypass Screen Time, parental controls, website restrictions, or device policies.

## Project

- Version: 0.1.0
- License: MIT
