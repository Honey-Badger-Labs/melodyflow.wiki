# Live URLs and running it

| What | URL |
|---|---|
| Live app (GitHub Pages, served from `main` /, no build) | https://honey-badger-labs.github.io/melodyflow/ |

## Run locally
- **Quick look:** open `index.html` in a browser (everything works except install to home screen).
- **Served:** `npm run serve` (`python3 -m http.server 8000`) → http://localhost:8000
- **On a phone:** serve over HTTPS (GitHub Pages, Cloudflare Pages or Netlify Drop) and *Add to home screen*.

## Test
```bash
npm test        # unit tests on node's own runner, no dependencies
npm run smoke   # loads the page in Chromium (skips if Playwright is absent); drives the mic through a fake microphone
```

## Deploy
Push to `main`. Pages builds from the branch root (legacy Pages build); there's no Actions workflow and no schedule. The service worker is network-first, so an installed app picks up a deploy on its next launch.

## Privacy
The microphone is on only while Listen or Capture is on, stops when the app goes to the background, and nothing is recorded or sent anywhere.
