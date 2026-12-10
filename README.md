[README.md](https://github.com/user-attachments/files/36182851/README.md)
<div align="center">
  <img src="./docs/icon-192.png" alt="TradeSizer Official Logo" width="96" height="96" />

  <h1>TradeSizer — Futures Position &amp; Leverage Calculator</h1>
  <p><strong>Precision Isolated-Margin Position Sizing, Reverse Leverage Calibration &amp; Risk Engineering PWA</strong></p>
  <p dir="rtl"><strong>تریدسایزر — محاسبه‌گر مهندسی‌شده پوزیشن، حجم پله‌ای و اهرم فیوچرز (۱۰۰٪ ایزوله)</strong></p>

  <p>
    <a href="https://idmohsen.github.io/TradeSizer/" target="_blank">
      <img src="https://img.shields.io/badge/Live%20Web%20App-Launch%20TradeSizer-05B971?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Launch Live App" />
    </a>
    <img src="https://img.shields.io/badge/Architecture-Zero--Dependency%20PWA-38BDF8?style=for-the-badge" alt="Zero Dependency PWA" />
    <img src="https://img.shields.io/badge/Languages-English%20%7C%20%D9%81%D8%A7%D8%B1%D8%B3%DB%8C%20(RTL)-818CF8?style=for-the-badge" alt="Bilingual EN / FA" />
    <img src="https://img.shields.io/badge/Offline--First-Service%20Worker-F59E0B?style=for-the-badge" alt="Offline First" />
  </p>

  <p>
    <a href="#-live-demo">Live Demo</a> ·
    <a href="#-key-features">Key Features</a> ·
    <a href="#-mathematical-engine--architecture">Math &amp; Architecture</a> ·
    <a href="#-tech-stack">Tech Stack</a> ·
    <a href="#-run-locally">Run Locally</a> ·
    <a href="#-معرفی-فارسی-پروژه">نسخه فارسی</a>
  </p>
</div>

---

## Overview

**TradeSizer** is a client-side, offline-capable fintech Progressive Web Application (PWA) built for cryptocurrency perpetual futures traders. It solves a core execution problem in leveraged trading: **locking exact dollar risk across 1 to 3 laddered entry orders** while accounting for exchange Maker/Taker fees, Maintenance Margin Rate (MMR), integer exchange leverage caps, and premature inter-step liquidation risks.

Instead of relying on traditional stop-loss orders that can suffer severe slippage or liquidity-wick hunting during high volatility, TradeSizer implements an **Isolated Liquidation Shield** engine alongside a **Classic Stop-Loss** mode—turning isolated margin itself into a deterministic risk boundary.

---

## Live Demo

- **Web App / PWA (Installable on Mobile & Desktop):** [https://idmohsen.github.io/TradeSizer/](https://idmohsen.github.io/TradeSizer/)
- **Source Repository:** [https://github.com/idmohsen/TradeSizer](https://github.com/idmohsen/TradeSizer)

---

## Key Features

### 1. Multi-Step Position & Leverage Calculator (1–3 Laddered Entries)
- **Isolated Liquidation Shield & Classic Stop-Loss Modes:** Calibrates exact isolated leverage and per-step USDT/coin order sizes so total loss at invalidation matches the trader's exact dollar risk—including round-trip fees and MMR.
- **Inter-Step Liquidation Guard:** Automatically detects whether an earlier entry step could get liquidated before subsequent ladder entries fill, and displays partial-fill liquidation trajectories.
- **Two-Way Account % Risk Calculator:** Syncs total futures balance and custom risk percentage (e.g., `1.5%` or quick presets) bidirectionally with USDT risk.
- **Interactive Draggable SVG Price Chart:** Drag entry, target liquidation/stop-loss, and take-profit handles directly on the chart to recalculate leverage, margin, and R:R in real time.
- **Integer Leverage Solver & Exchange Cap Slider:** Supports Auto-Safe vs. Max Leverage rounding with automatic cap-solver warnings when exchange max leverage limits are reached.
- **One-Tap Exchange Execution Ticket:** Copy exact price, leverage, and order sizes per step, export formatted Telegram trade plans, generate shareable setup URLs, or render a high-resolution **PNG Signal Card** via HTML5 Canvas.

### 2. Built-In Interactive Live Tour
- Optional 8-step **live spotlight walkthrough** on first visit to the calculator (and replayable anytime from the top bar), demonstrating real controls with a temporary demo setup that preserves the user's own inputs.

### 3. Position Rescue (Averaging Down / Breakeven Engine)
- Computes the exact additional position size and isolated margin required at current market price to bring net fee-adjusted breakeven to a desired pullback target.

### 4. Trade Journal & Setup Manager
- Save setups locally, log real outcomes (`Win` / `Loss` / `Breakeven`), monitor Win Rate, Net PnL, and Average R-multiple, attach notes, and export records to **CSV (Excel)**.

### 5. Market Coins Live Search & Offline Directory
- Search across market tickers online with live price fetching, browse a built-in Top 200 cryptocurrency catalog offline, manage favorites, and save custom pairs.

### 6. Exchange Fees Directory & Recommended Exchanges Hub
- Editable Maker/Taker fee and Base MMR table for major perpetual exchanges plus custom exchange creation.
- Categorized **Recommended Exchanges** hub with linked vector logos for both global futures platforms and domestic Iranian exchanges.

### 7. Bilingual Engineering (EN / FA) & Mobile-First UX
- Full **LTR (English)** and **RTL (Persian)** localization with bundled self-hosted `Yekan Bakh` WOFF2 font weights for consistent offline rendering.
- Responsive Bento-grid UI, Telegram WebApp SDK compatibility, sticky mobile metrics bar, and custom canvas/physics floating-bubble backdrop with a motion toggle.

---

## Mathematical Engine & Architecture

TradeSizer is engineered as a **zero-framework, zero-backend** application so that all calculations run instantaneously with complete user privacy:

- **Reverse Margin & Leverage Calibration:** Solves for exact effective leverage and per-step notional allocations given entry weights (USDT-weighted or coin-weighted), Maker/Taker fee schedules (supporting Step 1 Market vs. Limit), and exchange Maintenance Margin Rates.
- **Partial-Fill Risk Matrix:** Evaluates progressive fill scenarios (Step 1 only, Steps 1+2, All 3 Steps) to surface true average entry price, cumulative margin, and intermediate liquidation boundaries.
- **URL State Serialization:** Encodes trade setups into compact shareable query links while deliberately excluding the sender's private risk amount (`riskUsdt`) so recipients enter their own risk budget safely.
- **Offline PWA Caching:** Uses a versioned Service Worker (`docs/sw.js`) with a network-first strategy for HTML navigation and cache-first serving for static fonts and icons.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Core Frontend** | Semantic HTML5, Modern CSS3 (Custom Properties, Grid/Bento, Glassmorphism), Vanilla ES6+ JavaScript |
| **Data Visualization** | Custom Interactive SVG Chart Engine (pointer/touch drag physics) & HTML5 Canvas PNG Exporter |
| **PWA & Offline** | Web App Manifest (`manifest.json`), Service Worker (`sw.js`), LocalStorage State Persistence |
| **Typography & I18N** | Dynamic LTR/RTL Engine, Inter, JetBrains Mono, Self-Hosted Yekan Bakh WOFF2 Family |
| **Integrations** | Telegram Mini App (`Telegram.WebApp`) viewport support, Public Market Price APIs, CSV Export |

---

## Project Structure

```text
TradeSizer/
├── README.md
└── docs/                        # GitHub Pages deployment root
    ├── index.html               # Complete single-bundle PWA application
    ├── manifest.json            # PWA install & icon metadata
    ├── sw.js                    # Offline caching Service Worker
    ├── icon-192.png             # App icon (192x192)
    ├── icon-512.png             # App icon (512x512)
    └── fonts/                   # Self-hosted Yekan Bakh WOFF2 weights (100–950)
```

---

## Run Locally

Because TradeSizer requires no build step or package manager, you can run it locally in seconds:

```bash
# 1. Clone the repository
git clone https://github.com/idmohsen/TradeSizer.git
cd TradeSizer/docs

# 2. Serve locally (any static HTTP server works)
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

---

<div dir="rtl">

## معرفی فارسی پروژه

**تریدسایزر (TradeSizer)** یک وب‌اپلیکیشن پیش‌رونده (PWA) دو‌زبانه، سریع و قابل استفاده در حالت آفلاین برای مهندسی مدیریت ریسک در معاملات فیوچرز رمزارزهاست.

### امکانات کلیدی تریدسایزر
- **ماشین‌حساب پوزیشن و اهرم پله‌ای (۱ تا ۳ پله):** محاسبه دقیق اهرم ایزوله، میانگین ورود، حجم و مارجین هر پله با لحاظ کردن کارمزد Maker/Taker و نرخ نگهداری (MMR) در دو حالت «سپر لیکوئید ایزوله» و «حد ضرر کلاسیک».
- **محافظ لیکوئید زودرس بین‌پله‌ای:** بررسی ایمنی پله‌های اول و دوم پیش از فعال شدن پله‌های بعدی همراه با جدول سناریوهای پر شدن جزئی.
- **نمودار تعاملی کشیدنی (Draggable Chart):** جابه‌جایی مستقیم سطوح ورود، لیکوئید/حد ضرر و حد سود روی چارت و بازمحاسبه آنی اعداد.
- **تور تعاملی زنده (Live Spotlight Tour):** آموزش مرحله‌به‌مرحله روی بخش‌های واقعی ماشین‌حساب در اولین ورود و قابل اجرا در هر زمان از منوی بالا.
- **نجات پوزیشن در ضرر (Position Rescue):** محاسبه حجم و مارجین اضافه لازم برای رساندن نقطه سربه‌سر خالص به قیمت پولبک هدف.
- **ژورنال معاملاتی و خروجی اکسل (CSV):** ثبت ستاپ‌ها، پیگیری Win Rate، سود خالص، میانگین R، خروجی تلگرام، کارت تصویری PNG و لینک اشتراک‌گذاری.
- **جستجوی آنلاین کل بازار + معرفی صرافی‌ها و مرجع کارمزدها:** جستجوی قیمت لحظه‌ای رمزارزها، مدیریت کارمزد صرافی‌ها و معرفی صرافی‌های ایرانی و خارجی مناسب کاربران ایرانی.

**اجرای مستقیم نسخه وب:** [https://idmohsen.github.io/TradeSizer/](https://idmohsen.github.io/TradeSizer/)

</div>

---

## Disclaimer

TradeSizer is an educational and risk-calculation software tool. It does not provide financial, investment, or trading advice. Leveraged futures trading involves substantial risk of capital loss; always verify order parameters directly on your exchange before execution.

---

## Author

**Mohsen Mirhaj** — Fintech & Algorithmic Risk Builder
- GitHub: [@idmohsen](https://github.com/idmohsen)
- Live Project: [TradeSizer Web App](https://idmohsen.github.io/TradeSizer/)
