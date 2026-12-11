# TradeSizer v4.0 (v39) — Futures & Spot Position Risk Calculator

**Live App (GitHub Pages):** https://idmohsen.github.io/TradeSizer/

TradeSizer is an offline-capable, bilingual (English / فارسی) Progressive Web App (PWA) for precision isolated-margin futures and spot position sizing, laddered entries (1–3 steps), integer leverage calibration, position rescue, volatility wick simulation, and behavioral trade journaling.

---

## Key Capabilities (v4.0.39)

* **Exchange-Accurate Math Core:** Tiered Maintenance Margin Rate (MMR) brackets with continuity `cum`, forward bankruptcy-fee liquidation solver (`Taker × Bankruptcy Price`), per-coin contract tick/step floor quantization (`BTC`, `ETH`, `SOL`, `1000PEPE`, etc.), and funding-rate carry impact.
* **Direct-to-Calculator UX & Quick Focus Mode:** Auto-detects browser language, launches straight into the calculator, and offers **Quick Focus** (`⚡`), **Guided Wizard** (`🧭`), and **One-Screen Pro Terminal** (`🖥️`) layouts plus 1-tap in-place language toggle.
* **Real ATR Volatility & Stop-Hunt Wick Simulator:** Extracts live 24h High/Low range to estimate 1h ATR, renders High/Low candlestick wick envelopes, tests `FLASH_WICK` stop-hunt sweeps under `1× / 1.8× / 2.8×` volatility regimes, and audits liquidation distance vs. expected wick noise.
* **Offline-First PWA & Adaptive Eco GPU Mode:** Static `manifest.json`, Network-First `sw.js` Service Worker, non-blocking fonts with offline metric-matched fallbacks, and automatic `Eco GPU` mode for Telegram WebViews and mid-range mobile devices.
* **Quantitative & Behavioral Trade Journal:** Tracks Win Rate, Net PnL, Avg R, Profit Factor, Expectancy, Max Drawdown, SVG Equity Curve, Mindset/FOMO cost analytics, Long vs. Short & Ladder-Fill edge, persistent storage requests, and 3-mode JSON backup/restore (`Smart Merge`, `Append Only`, `Clean Replace`).

---

## Files Included for GitHub Pages Deployment

| File | Purpose |
| :--- | :--- |
| `index.html` | Main single-file TradeSizer v4.0.39 application |
| `sw.js` | Offline-capable Service Worker (Network-First HTML + cache fallback) |
| `manifest.json` | Web App Manifest for Android / iOS / Desktop PWA installation |
| `icon-192.png` | Official 192×192 PWA app icon |
| `icon-512.png` | Official 512×512 PWA & OpenGraph social preview icon |
| `.nojekyll` | Disables Jekyll build step on GitHub Pages for faster deploys |
