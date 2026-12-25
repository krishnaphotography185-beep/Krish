# JARVIS Web Companion (PWA)

This is the mobile-first website and installable Progressive Web App companion for the native Android client.

## Run locally
1. Start the Node backend: `cd backend && cp .env.example .env`, add your AI provider key to the backend environment, then `npm install && npm start`.
2. Open `http://localhost:3000` in Chrome. The Express server serves this `web/` folder and the API from the same origin.

## Install on Android
Open the HTTPS website in Chrome on Android, use the browser menu, and choose **Install app** or **Add to Home screen**. The service worker caches the app shell; AI chat and live weather still require a network connection and configured backend.

## Deploy
Deploy the Node backend with this repository and set `AI_API_KEY` in the host's secret/environment settings. Serve the site over HTTPS. Do not place API keys in browser code, the PWA settings, or the Android APK.

The native Android app remains in the repository root's `app/` module. GitHub Actions builds a debug APK on pushes to `main` and stores it as a downloadable workflow artifact when the build succeeds.
