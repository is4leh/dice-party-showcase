<p align="center">
  <a href="https://dice-party-amber.vercel.app">
    <img src="images/banner.png" alt="Dice Party, a two-player online dice game" width="100%">
  </a>
</p>

<p align="center">
  <b><a href="#english">English</a></b> &nbsp;|&nbsp; <b><a href="#persian">فارسی</a></b>
</p>

<p align="center">
  <a href="https://dice-party-amber.vercel.app"><img src="https://img.shields.io/badge/PLAY_NOW-dice--party--amber.vercel.app-ffc845?style=for-the-badge&labelColor=172147" alt="Play now"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/React_19-20232a?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/Supabase-1c1c1c?style=flat-square&logo=supabase&logoColor=3FCF8E" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel">
</p>

---

<a id="english"></a>

## Dice Party

**Five dice, thirteen rounds, one friend to beat.**

Dice Party is a two-player dice game that runs in your browser. Create a private room, send the link to a friend, and play against each other live. There is nothing to install, and it works on phones, tablets and computers, in English and Persian.

### ▶ [Play it here: dice-party-amber.vercel.app](https://dice-party-amber.vercel.app)

<img src="images/en-board.png" alt="The game table on a computer: players, activity, dice and scorecard" width="100%">

### Start a match in four steps

1. **Create an account** with a username, an email and a password.
2. Press **Create private room** and send the link to one friend.
3. Your friend presses **I'm ready**, then you press **Start game**.
4. On your turn, roll up to **three times**, keep the dice you like, and write the result into one box. After 13 rounds, the higher total wins.

<img src="images/en-phones.png" alt="On a phone: the invitation room, a match in progress and the result screen" width="100%">

### What you get

| Feature | What it includes |
|---|---|
| **Play with a friend** | Private rooms with an invitation link or room code, live turns, a 60-second turn timer, rematch |
| **Practice** | Play the computer, or two players on one device |
| **Progress** | XP and levels, match history, a leaderboard and luck statistics |
| **Make it yours** | Profile picture, three table colours, sound effects and music, reduced animation |
| **Two languages** | English (left to right) and Persian (right to left) |
| **Learn** | A built-in interactive tutorial for every scoring box |

### More screens

| Lobby | Sign up |
|:---:|:---:|
| <img src="images/en-lobby.png" alt="Lobby"> | <img src="images/en-auth.png" alt="Sign-up page"> |
| **How to play** | **Profile** |
| <img src="images/en-howto.png" alt="Tutorial"> | <img src="images/en-profile.png" alt="Profile and statistics"> |

### Written in

| Language | Share | Used for |
|---|---:|---|
| **TypeScript** | 86% | The interface, the game rules and the game server |
| **CSS** | 10% | The design, phone and desktop layouts, right-to-left support |
| **SQL** | 3% | Database tables and security rules |
| **HTML** | 1% | The page that loads the game |

<sub>Share of source code lines, not counting tests.</sub>

### Built with

| Tool | Job |
|---|---|
| **React 19** and **React Router** | Screens and navigation |
| **Vite** | Building the website |
| **Supabase** | Accounts, PostgreSQL database, live updates, profile pictures |
| **Supabase Edge Functions** (Deno) | The game server |
| **Vercel** | Hosting the website |
| **GitHub Actions** | Deploying the game server |
| **Vitest** | Automated tests |
| **Web Audio API** | Music and sound effects, generated in the browser |
| **Outfit** and **Vazirmatn** | English and Persian fonts |

### Fair play

The dice are rolled **on the server**, not on your device. The server checks every move (whose turn it is, how many rolls were used, which dice were kept, which box was chosen) and calculates every score and all XP itself.

### About

**Created by [is4leh](https://github.com/is4leh).**

This is an independent project inspired by the Dice Party game on Plato. It is not affiliated with or endorsed by Plato. This repository presents the game only; the source code is private. The screenshots use demo accounts.

---

<a id="persian"></a>

<div dir="rtl">

## دایس پارتی

**پنج تاس، سیزده دور، و دوستی که باید شکستش بدهی.**

دایس پارتی یک بازی تاس دونفره است که داخل مرورگر اجرا می‌شود. یک اتاق خصوصی بساز، لینکش را برای دوستت بفرست و زنده با هم بازی کنید. نیازی به نصب نیست و روی موبایل، تبلت و کامپیوتر، به دو زبان فارسی و انگلیسی کار می‌کند.

### ▶ [همین حالا بازی کن](https://dice-party-amber.vercel.app)

<img src="images/fa-board.png" alt="میز بازی روی کامپیوتر: بازیکن‌ها، رویدادها، تاس‌ها و برگهٔ امتیاز" width="100%">

### شروع بازی در چهار قدم

1. با نام کاربری، ایمیل و رمز عبور **حساب بساز**.
2. دکمهٔ **ساخت اتاق خصوصی** را بزن و لینک را برای یک دوست بفرست.
3. دوستت **آماده‌ام** را می‌زند و تو **شروع بازی** را.
4. در نوبت خودت تا **سه بار** تاس بریز، تاس‌های دلخواه را نگه دار و نتیجه را در یک خانه ثبت کن. بعد از ۱۳ دور، هر کس جمعش بیشتر باشد برنده است.

<img src="images/fa-phones.png" alt="روی موبایل: اتاق دعوت، بازی در جریان و صفحهٔ نتیجه" width="100%">

### امکانات

| بخش | شامل |
|---|---|
| **بازی با دوست** | اتاق خصوصی با لینک یا کد دعوت، نوبت‌های زنده، زمان‌سنج ۶۰ ثانیه‌ای، بازی دوباره |
| **تمرین** | بازی با کامپیوتر، یا دو نفره روی یک دستگاه |
| **پیشرفت** | امتیاز تجربه و سطح، تاریخچهٔ بازی‌ها، جدول برترین‌ها و آمار شانس |
| **شخصی‌سازی** | عکس پروفایل، سه رنگ میز، صدا و موسیقی، کاهش حرکت‌ها |
| **دوزبانه** | فارسی (راست به چپ) و انگلیسی (چپ به راست) |
| **آموزش** | راهنمای تعاملی داخل بازی برای همهٔ خانه‌های امتیاز |

### صفحه‌های دیگر

| خانه | ساخت حساب |
|:---:|:---:|
| <img src="images/fa-lobby.png" alt="صفحهٔ خانه"> | <img src="images/fa-auth.png" alt="صفحهٔ ساخت حساب"> |
| **آموزش بازی** | **پروفایل** |
| <img src="images/fa-howto.png" alt="صفحهٔ آموزش"> | <img src="images/fa-profile.png" alt="پروفایل و آمار"> |

### با چه زبانی نوشته شده

| زبان | سهم | کاربرد |
|---|---:|---|
| **TypeScript** | ۸۶٪ | ظاهر بازی، قوانین بازی و سرور بازی |
| **CSS** | ۱۰٪ | طراحی، چیدمان موبایل و دسکتاپ، نمایش راست به چپ |
| **SQL** | ۳٪ | جدول‌های دیتابیس و قوانین امنیتی |
| **HTML** | ۱٪ | صفحه‌ای که بازی را بارگذاری می‌کند |

<sub>سهم از خط‌های کد اصلی، بدون احتساب تست‌ها.</sub>

### ابزارها

| ابزار | کار |
|---|---|
| **React 19** و **React Router** | صفحه‌ها و جابه‌جایی بین آن‌ها |
| **Vite** | ساخت نسخهٔ نهایی سایت |
| **Supabase** | حساب کاربری، دیتابیس PostgreSQL، به‌روزرسانی زنده، عکس پروفایل |
| **Supabase Edge Functions** (Deno) | سرور بازی |
| **Vercel** | میزبانی سایت |
| **GitHub Actions** | نصب خودکار سرور بازی |
| **Vitest** | تست‌های خودکار |
| **Web Audio API** | موسیقی و صداها، ساخته‌شده داخل خود مرورگر |
| **Vazirmatn** و **Outfit** | قلم فارسی و انگلیسی |

### بازی منصفانه

تاس‌ها **روی سرور** ریخته می‌شوند، نه روی دستگاه تو. سرور هر حرکت را بررسی می‌کند (نوبت چه کسی است، چند بار تاس ریخته شده، کدام تاس‌ها نگه داشته شده و کدام خانه انتخاب شده) و همهٔ امتیازها و تجربه‌ها را خودش حساب می‌کند.

### دربارهٔ پروژه

**ساختهٔ [is4leh](https://github.com/is4leh).**

این یک پروژهٔ مستقل است که از بازی Dice Party در Plato الهام گرفته و هیچ وابستگی یا تأییدی از طرف Plato ندارد. این مخزن فقط برای معرفی بازی است و کد منبع آن خصوصی است. در عکس‌ها از حساب‌های نمایشی استفاده شده است.

</div>

<p align="center">
  <a href="https://dice-party-amber.vercel.app"><img src="https://img.shields.io/badge/PLAY_NOW-ffc845?style=for-the-badge" alt="Play now"></a>
</p>
