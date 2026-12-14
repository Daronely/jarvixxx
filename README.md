<h1 align="center">Jarvixxx · جارویکس</h1>

<p align="center">نسخهٔ دوزبانهٔ صفحهٔ معرفی جارویکس و رزومه‌ساز رساکس.<br />A bilingual project directory built with HTML, Canvas and JavaScript.</p>

<p align="center"><a href="fa.html">سورس فارسی</a> &nbsp; · &nbsp; <a href="index.html">English source</a> &nbsp; · &nbsp; <a href="https://github.com/Daronely/resux">Resux</a> &nbsp; · &nbsp; <a href="https://github.com/Daronely/keepux">Keepux</a></p>

<p align="center"><a href="docs/images/home-fa.png"><img src="docs/images/home-fa.png" width="100%" alt="صفحهٔ فارسی جارویکس با حروف متحرک روی بوم و پیوندهای پروژه‌ها" /></a></p>

<details>
<summary><b>English home page</b></summary>

![Jarvixxx landing page in English](docs/images/home-en.png)

</details>

## شروع سریع

<p dir="rtl" align="right">از ریشهٔ پروژه یک سرور PHP اجرا کن. صفحهٔ اصلی انگلیسی است و نسخهٔ فارسی از مسیر <code>fa.html</code> باز می‌شود. برای فرم تماس، پشتیبانی SQLite را در PHP فعال کن.</p>

```sh
git clone https://github.com/Daronely/jarvixxx.git
cd jarvixxx
php -S 127.0.0.1:3035
```

[English](http://127.0.0.1:3035/) · [فارسی](http://127.0.0.1:3035/fa.html)

## راهنمای کد

| بخش | فایل |
| --- | --- |
| صفحهٔ انگلیسی و فارسی | [index.html](index.html) · [fa.html](fa.html) |
| حرکت ذرات، اسکرول و تعامل با کارت‌ها | [main.js](assets/js/main.js) |
| پردازش پیام‌های فرم تماس | [contact.php](api/contact.php) |

## معماری صفحه (چه چیزهایی داخلش است)

- **هیروی Canvas 2D ذره‌ای** — واژه‌ی JARVIXXX با فیزیک فنری (Float32Array، dithering honeycomb، دافعه‌ی ماوس، سقف DPR=2، توقف روی خارج‌شدن از دید)
- **شیشه‌ی مایع سه‌لایه** — Tier 0 fallback تخت / Tier 1 با `backdrop-filter` / Tier 2 انکسار نوری `feDisplacementMap` فقط برای Chromium (تشخیص با `userAgentData`، نه `@supports`)
- **سیستم رنگ OKLCH قفل‌شده** — بدون `#000000` خالص (جلوگیری از halation)، پس‌زمینه‌ی ابسیدینِ رنگ‌گرفته با hue متافلو
- **مانیفست اسکرولی** — هایلایت کلمه‌به‌کلمه با `ScrollTrigger` (word-level چون فارسی پیوسته است؛ هرگز char-level)
- **بنتو گریج سخت‌گیرانه** — math دقیق (`grid-template-areas`، یک کاشی فلاگشیپ 2x2، شعاع درونی `r-4px`)، فیلتر دو مسیره با state در URL
- **حرکات مغناطیسی** — `gsap.quickTo` (بدون تولد tween در mousemove)، اسپات‌لایت مرز کارت‌ها با `mask-composite: exclude`
- **تک‌RAF** — Lenis و ScrollTrigger هر دو در یک `gsap.ticker` با `lagSmoothing(0)`
- **ScrambleText** روی لینک‌های تماس (سلول‌های ثابت em، `aria-label` سالم)
- **فونت متغیر** — وزیرمتن + استعداد (فارسی)، Syne + JetBrains Mono (لاتین با `unicode-range`)
- **رعایت کامل** `prefers-reduced-motion` و `prefers-reduced-transparency` + honeypot و rate-limit در فرم تماس

## ساختار

```
├── index.html              # کل صفحه در یک فایل (۸ سکشن)
├── api/contact.php         # فرم تماس: SQLite + honeypot + rate-limit 5/h
├── assets/
│   ├── css/main.css        # توکن‌های OKLCH + Liquid Glass + بنتو + ...
│   ├── js/main.js          # موتور حرکت (هیرو، مانیفست، فیلتر، فرم)
│   ├── js/vendor/          # GSAP 3.13 + Lenis
│   ├── fonts/              # فونت‌های متغیر woff2 خودمیزبان
│   └── img/                # آیکون‌ها + OG cover (تولیدشده با OKLCH)
├── manifest.webmanifest    # PWA manifest
├── robots.txt / sitemap.xml
└── .htaccess               # کش + هدرهای امنیتی
```

## نقشه‌ی راه

- [x] **رساکس** — رزومه‌ساز آنلاین ([لایو](https://resux.jx3.ir/) · [گیت‌هاب](https://github.com/Daronely/resux))
- [ ] DevToolkit — مجموعه ابزارهای رایگان توسعه‌دهندگان
- [ ] Build Log — ثبت قدم‌به‌قدم ساخت پروژه‌ها برای یادگیری
- [ ] Studio Pack — بسته‌های تجاری آماده برای کسب‌وکارها

ایده‌ای داری که ارزش ساختن دارد؟ [بفرست](https://github.com/Daronely/jarvixxx/issues) — اگر از آزمایشگاه ما عبور کند، به محصول واقعی تبدیل می‌شود.

---

<div align="center">

**[🟢 jx3.ir](https://jx3.ir/)** · [resux.jx3.ir](https://resux.jx3.ir/) · MIT License

</div>
