# samimi Gems Bot

ربات شخصی تلگرام روی Cloudflare Workers. مثل Gem های جمینای: چند دستیار شخصی با دستور (system prompt) دلخواه می سازی و با هر کدام چت می کنی. پاسخ ها از مدل های رایگان روتر Nara می آید. فقط مالک ربات (یک user id) می تواند با آن کار کند.

## امکانات

- ساخت دستیار با دستور `/newgem` (متن مستقیم یا فایل `.txt` / `.md`)
- دانش ضمیمه برای هر دستیار (ارسال فایل به دانش دستیار فعال اضافه می شود)
- حافظه مکالمه (۲۰ پیام آخر) با دستور `/reset`
- دکمه کپی تک ضربه ای زیر هر پاسخ (متن پاسخ تغییر نمی کند)
- ترکیب پیام های طولانی پشت سر هم در یک پاسخ واحد
- به روزرسانی هفتگی خودکار فهرست مدل های رایگان (cron)

## پیش نیازها

- Node.js نسخه 18 یا بالاتر
- حساب Cloudflare (پلن رایگان کافی است)
- ابزار wrangler:

```
npm i -g wrangler
wrangler login
```

- یک ربات تلگرام ساخته شده با BotFather به همراه توکن آن
- کلید روتر Nara (متغیر `NARA_KEY`)

## راه اندازی

۱. ریپو را کلون کن و وارد آن شو:

```
git clone https://github.com/Mar-mir/samimi-gems-bot.git
cd samimi-gems-bot
npm install
```

۲. یک KV namespace بساز (فقط یک بار) و id را در `wrangler.toml` بگذار:

```
wrangler kv namespace create GEMS_KV
```

خروجی دو id می دهد (production و preview). id اصلی را جایگزین `id` فعلی در بخش `kv_namespaces` فایل `wrangler.toml` کن.

۳. سکرت ها را ست کن (توکن هرگز داخل کد یا گیت نمی رود):

```
wrangler secret put TOKEN
wrangler secret put NARA_KEY
```

۴. آیدی عددی تلگرام خودت را در `wrangler.toml` بگذار:

```toml
ALLOWED_USER_ID = "93255700"
```

آیدی عددی را می توانی از userinfobot در تلگرام بگیری.

۵. دیپلوی:

```
npm run deploy
```

خروجی یک URL می دهد مثل:

```
https://samimi-gems-bot.<subdomain>.workers.dev
```

۶. وبهوک را یک بار ست کن:

```
curl "https://api.telegram.org/bot<TOKEN>/setWebhook?url=https://samimi-gems-bot.<subdomain>.workers.dev"
```

۷. تست: در تلگرام به ربات دستور `/start` بده. وضعیت سلامت هم باید ok باشد:

```
curl https://samimi-gems-bot.<subdomain>.workers.dev/health
```

## دستورها

| دستور | کار |
|---|---|
| `/newgem اسم \| دستور` | ساخت دستیار جدید (متن بعد از `\|` اختیاری است؛ اگر ندهی، پیام بعدی دستور می شود) |
| `/mygems` | فهرست دستیارها |
| `/use اسم` | انتخاب دستیار فعال |
| `/delgem اسم` | حذف دستیار |
| `/reset` | پاک کردن حافظه مکالمه |
| `/model` | دیدن مدل فعلی |
| `/help` | راهنما |

هر پیام عادی یعنی چت با دستیار فعال. اگر فایل `.txt` یا `.md` بفرستی به دانش دستیار فعال اضافه می شود.

## تنظیم مدل

در `wrangler.toml`:

```toml
MODEL = "muse-spark-1.3-contributor"
NARA_BASE = "https://router.bynara.id/v1"
```

اگر مدل اصلی خطا بدهد، ربات خودش سراغ بقیه مدل های رایگان می رود. فهرست مدل ها هر دوشنبه ساعت ۶ صبح UTC تازه می شود (بخش `triggers`).

به روزرسانی دستی:

```
curl https://samimi-gems-bot.<subdomain>.workers.dev/refresh-models
```

## اجرای لوکال (polling، بدون Workers)

اگر نمی خواهی دیپلوی کنی، همان ورکر با polling هم کار می کند:

```
TOKEN=xxx NARA_KEY=yyy node bot-polling.mjs
```

این حالت وبهوک را پاک می کند و آپدیت ها را با getUpdates می گیرد. برای برگشتن به Workers، مرحله ۶ (setWebhook) را دوباره اجرا کن.

## ساختار پروژه

```
src/worker.js      # کل منطق ربات (تلگرام + Nara + KV)
bot-polling.mjs    # اجرای لوکال با polling (سکرت فقط از env)
wrangler.toml      # کانفیگ Workers (متغیرها، KV، cron هفتگی)
package.json       # فقط wrangler به عنوان devDependency
```

## امنیت

- توکن تلگرام و `NARA_KEY` فقط با `wrangler secret put` ست می شوند و داخل ریپو نیستند.
- ربات فقط به یک `ALLOWED_USER_ID` جواب می دهد؛ بقیه پیام «ربات شخصی است» می گیرند.
- اگر توکن جایی لو رفت، در BotFather دستور `/revoke` را بزن، توکن جدید بگیر و `wrangler secret put TOKEN` را تکرار کن.
