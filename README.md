# TradeSizer — Crypto Futures Position Size & Isolated Leverage Calculator (تریدسایزر)

**🚀 Launch Live Web App (PWA):** **[https://idmohsen.github.io/TradeSizer/](https://idmohsen.github.io/TradeSizer/)**

**TradeSizer** is a precision, bilingual (**English / فارسی**) **Crypto Futures & Spot Position Size Calculator** and **Isolated Margin Risk Management Terminal** built as an offline-capable Progressive Web App (PWA). Designed for active perpetual futures and spot traders, it solves exact position sizing, integer exchange leverage calibration, tiered maintenance margin liquidation prices, multi-step DCA entries, and position rescue scenarios with zero server tracking.

---

## Key Features & Risk Management Tools

- **Inverse Isolated-Margin & Leverage Calibration:** Automatically computes the exact position size (in USDT and base coin units) and safe integer leverage (`1x–125x+`) so your maximum dollar loss at stop-loss or liquidation never exceeds your predefined risk budget.
- **1-Step, 2-Step & 3-Step Laddered DCA Entries:** Plan single entries or multi-step scaled entries (`Equal`, `Pyramid`, `Martingale`, or custom weights) with an **Inter-Step Guard** that prevents invalid price ordering before execution.
- **Spot Position Sizing Mode:** Dedicated Spot calculator without leverage distortion, accounting for maker/taker trading fees and exact take-profit R-multiples.
- **Tiered Maintenance Margin Rate (MMR) & Fee Engine:** Models real-world exchange fee structures (`Maker` / `Taker`), bankruptcy fee buffers, and notional risk tiers across major crypto exchanges (**Binance, Bybit, OKX, Bitget, BingX, KuCoin, Gate.io, MEXC, CoinEx, Nobitex, Wallex, Tabdeal**, and custom profiles).
- **Interactive Price Movement Simulator:** Drag entry, stop-loss, liquidation, and take-profit levels directly on a live visual price path chart to stress-test drawdowns, partial fills, and net R-multiples (`1R` to `5R+`).
- **Position Rescue & Liquidation Recovery Calculator:** Calculate the exact additional margin or average-down size required to push a live position's liquidation price to a safer level.
- **Local Trade Journal & Setup Archive:** Save setups, log real trade outcomes (`Win`, `Loss`, `Break-Even`), export one-click formatted execution tickets for Telegram, or generate shareable PNG setup cards — stored 100% locally in your browser (`localStorage`).
- **Bilingual RTL/LTR & Offline PWA Support:** Full English (LTR) and Persian / فارسی (RTL) interface with live market price lookup and offline Service Worker caching.

---

## معرفی کوتاه (فارسی)

**تریدسایزر (TradeSizer)** یک ترمینال و ماشین‌حساب تخصصی **مدیریت ریسک، محاسبه حجم معامله و کالیبراسیون اهرم ایزوله (Isolated Margin)** در بازارهای **فیوچرز (Futures)** و **اسپات (Spot)** است که به‌صورت اپلیکیشن تحت وب پیش‌رونده (**PWA**) با پشتیبانی کامل از زبان **فارسی (راست‌به‌چپ)** و **انگلیسی** ارائه شده است.

### امکانات کلیدی تریدسایزر:
- **محاسبه دقیق حجم و اهرم مجاز صرافی:** تعیین خودکار حجم معامله (تتر و تعداد کوین) و اهرم صحیح بر اساس سقف ریسک دلاری یا درصدی شما.
- **ورود پله‌ای (۱، ۲ و ۳ پله‌ای):** تقسیم هوشمند سرمایه بین پله‌های ورود با گارد جلوگیری از خطای ترتیب قیمت‌ها.
- **ماشین‌حساب نجات پوزیشن (Position Rescue):** محاسبه مارجین مورد نیاز برای جابه‌جایی قیمت لیکوئیدیشن در معاملات باز.
- **شبیه‌ساز گرافیکی مسیر قیمت و ژورنال معاملاتی:** بررسی بصری نقاط ورود، حد ضرر، لیکوئیدیشن، تارگت‌های سود (R:R) و ثبت نتایج معاملات در حافظه محلی مرورگر.

---

## Frequently Asked Questions (FAQ)

### How does TradeSizer calculate isolated futures position size and leverage?
Given your entry price(s), stop-loss or target liquidation boundary, exchange fee rates, and maximum dollar risk (`USDT`), TradeSizer solves for the exact contract quantity and calibrates the highest safe integer leverage supported by your chosen exchange's maintenance margin tier.

### Does TradeSizer store my portfolio or trading data on a server?
No. All balances, custom exchange fee profiles, saved setups, and trade journal entries remain strictly on your device in browser `localStorage`.

### Can I install TradeSizer on Android, iOS, or Desktop?
Yes. Open **[https://idmohsen.github.io/TradeSizer/](https://idmohsen.github.io/TradeSizer/)** in Chrome, Safari, Edge, or Brave and choose **Add to Home Screen** or **Install App** to run it offline as a standalone app.

---

## Disclaimer & Copyright Notice

> **Disclaimer:** TradeSizer is strictly a mathematical risk-management and position-sizing calculator. It does not provide financial advice, trading signals, portfolio management, or brokerage services.

**Copyright © 2026 Mohsen Mirhaj ([@idmohsen](https://github.com/idmohsen)). All Rights Reserved.**  
Unauthorized copying, cloning, redistribution, or commercial reuse of this software, its source code, UI design, or mathematical risk-calibration engine is strictly prohibited without prior written permission from the author.
