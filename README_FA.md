# قالب ساده Netlify Edge

یک پروژه کم‌حجم Netlify Edge Function برای هدایت درخواست‌ها به بک‌اندی که مالک آن هستی یا اجازه استفاده از آن را داری.

## راهنمای انگلیسی

نسخه انگلیسی: [README.md](./README.md)

## نکته مهم

فقط برای دامنه/سرور خودت یا جایی که مجوز داری استفاده کن. از دامنه‌های شخص ثالث برای `address`، `host` یا `sni` استفاده نکن مگر اینکه اجازه داشته باشی.

## ویژگی‌ها

- هندلر مسیر با Netlify Edge Function
- راه‌اندازی ساده با سایت Netlify و Netlify CLI
- تنظیم مقصد با Environment Variable
- پشتیبانی از دامنه مقصد همراه با پورت

## ساختار پروژه

```txt
.
├── netlify/
│   └── edge-functions/
│       └── relay.js
├── public/
│   └── index.html
├── netlify.toml
├── package.json
├── README.md
└── README_FA.md
```

## Environment Variable ضروری

این مقدار را تنظیم کن:

```txt
TARGET_DOMAIN=https://your-domain.com:443
```

مقدار باید هم پروتکل داشته باشد و هم پورت.

نمونه درست:

```txt
https://example.com:443
https://sub.example.com:443
https://api.example.com:8443
```

نمونه اشتباه:

```txt
https://example.com
example.com:443
http://example.com:443
localhost:443
127.0.0.1:443
```

## دیپلوی با سایت Netlify

1. وارد Netlify شو: `https://app.netlify.com`
2. گزینه `Add new project → Import an existing project` را بزن
3. ریپوی پروژه را انتخاب کن
4. تنظیمات Build را این‌طور بگذار:

| تنظیم | مقدار |
|---|---|
| Build command | `npm run build` |
| Publish directory | `public` |

5. Environment Variable را اضافه کن:

```txt
Key: TARGET_DOMAIN
Value: https://your-domain.com:443
```

6. بعد از تغییر Environment Variable دوباره Deploy کن:

```txt
Deploys → Trigger deploy → Deploy site
```

## دیپلوی با Netlify CLI

```bash
npm install -g netlify-cli
cd path/to/project
netlify login
netlify init
netlify env:set TARGET_DOMAIN "https://your-domain.com:443" --scope functions --context production
netlify deploy --prod
```

اگر سایت از قبل در Netlify ساخته شده، به جای `netlify init` از `netlify link` استفاده کن.

## دیباگ

دیدن لاگ Deploy:

```txt
Site → Deploys → Latest deploy → View logs
```

دیدن لاگ Edge Function:

```txt
Site → Edge Functions → relay → Logs
```

چک کردن Environment Variable:

```bash
netlify env:list
netlify env:get TARGET_DOMAIN --context production
```

اول بک‌اند را تست کن:

```bash
curl -I "https://your-domain.com:443"
```

## خطاهای رایج

| خطا | دلیل | راه‌حل |
|---|---|---|
| `dns error` | دامنه resolve نمی‌شود | DNS را چک کن |
| `connection refused` | پورت بسته است | پورت درست را باز کن |
| `SSL/TLS error` | مشکل گواهی یا SNI | دامنه و SSL معتبر استفاده کن |
| هنوز مقصد قبلی را می‌خواند | env یا deploy قدیمی است | env را دوباره ست کن و redeploy بزن |
| `404` | مشکل route | فایل `netlify.toml` را چک کن |

## چک‌لیست

- [ ] `TARGET_DOMAIN` تنظیم شده
- [ ] `TARGET_DOMAIN` با `https://` شروع می‌شود
- [ ] `TARGET_DOMAIN` پورت دارد
- [ ] دامنه مقصد عمومی resolve می‌شود
- [ ] پورت مقصد باز است
- [ ] بعد از تغییر env دوباره deploy شده

## لایسنس

MIT License
