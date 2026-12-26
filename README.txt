PREDICTX PWA — PHONE-FIRST PROTOTYPE

WHAT'S INCLUDED
- Responsive dark football dashboard
- Sample upcoming fixtures (clearly shown as samples)
- Competition filters
- Match result, BTTS, Over/Under and exact-score picks
- Local prediction history
- Personal scoring framework (points only)
- Optional football-data.org API connection
- PWA manifest and offline service worker

IMPORTANT
This is a web app source package, not an APK and not yet hosted.
To install it from Chrome as an app, it must be published on an HTTPS static host.
A practical route is to upload these files to a static hosting service such as GitHub Pages or Cloudflare Pages, then open the HTTPS URL in Chrome and choose "Install app" / "Add to Home screen".

LIVE DATA
The prototype calls football-data.org v4. API access and competition coverage depend on that provider's current plan and terms. The API token is stored in browser localStorage on this device and sent from the browser. This is acceptable only for a personal prototype; do not publish a shared token in a public app. A production version should use a backend proxy.

NO BETTING
This app has no odds, stakes, deposits, payouts or wagering. Picks are tracked for personal sports knowledge and accuracy only.

FILES
index.html — app
manifest.webmanifest — install metadata
sw.js — offline cache
icon.svg — app icon
