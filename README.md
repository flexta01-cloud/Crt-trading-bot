# CRT Signal Bot V1 (Android PWA)

## What this prototype does
- Installable web app for Android when hosted on HTTPS.
- Scans XAUUSD, USTEC (Nasdaq 100 proxy), US500 and EURUSD.
- Fetches closed H4, H1, M15 and M5 candles from the public Biquote API.
- Applies a deliberately strict, simplified CRT-inspired checklist.
- Displays qualifying signals inside the app only.
- No automatic trading, no broker login, no push notifications, and no background scanning.

## Important limitations
This is a prototype, not a validated trading strategy. The scoring rule is a mechanical first draft, not a claim of profitable CRT interpretation. It currently requires all six conditions, so a qualifying setup receives 100/100; the 85 threshold is retained for future scoring refinements.

Biquote quotes are indicative and may differ from Headway. The Nasdaq feed symbol is USTEC, which is only a proxy for the user's NAS100 symbol. Confirm symbol mapping, spread, price, contract size, tick value, minimum lot and stop-distance in Headway before using any signal.

No lot size is calculated. Do not use the displayed entry/SL/TP as an order instruction without checking the live Headway chart. Historical signals are not backtested or performance-verified.

## Install on Android for free
1. Upload the contents of this folder to a free HTTPS static host such as GitHub Pages.
2. Open the published HTTPS URL in Chrome on Android.
3. Open Chrome's menu and choose **Install app** or **Add to Home screen**.
4. Launch CRT Signal Bot from the home screen.
5. Tap **START SCANNING** and keep the app open.

A PWA needs HTTPS (or localhost) for service-worker installation. Opening `index.html` directly from Files will not provide the full installable-app experience.

## Hosting on GitHub Pages
1. Create/sign in to a GitHub account and create a public repository.
2. Upload `index.html`, `manifest.json`, `sw.js`, and `icon.svg` to the repository root.
3. In repository Settings → Pages, select deploy from branch, choose `main` and `/root`.
4. Wait for GitHub Pages to publish, then open the HTTPS URL on Android.

## Scanner logic (prototype)
- H4 candle direction as a simple directional bias.
- Latest closed H1 candle supplies the range.
- Recent closed M15 candle set must sweep and reclaim/reject the H1 range boundary.
- Latest closed M5 candle must break recent structure and show displacement.
- M5 fair-value gap check.
- Price must be in H1 discount for BUY or premium for SELL.
- SL is beyond the recent M15 sweep extreme; targets are fixed at 2R and 3R.

This is a first-pass mechanical approximation. It does not yet implement session-aware logic, news filters, spread checks against Headway, multi-candle CRT range selection, retest-entry confirmation, or broker-specific sizing.
