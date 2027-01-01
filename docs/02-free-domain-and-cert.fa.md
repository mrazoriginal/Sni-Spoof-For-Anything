# دامنه رایگان و گواهی — خودتان انجام دهید

[English](02-free-domain-and-cert.md)

هدف: دامنه خودتان، DNS تحت کنترل شما و گواهی واقعی برای زیردامنه `t` که اینباند WS-TLS استفاده می‌کند.

![Domain and certificate: DigitalPlat free dpdns.org domain, Cloudflare DNS only, Let's Encrypt certificate on VPS](../images/domain-certificate.jpg)

## پیش‌نیازها

- VPS با IPv4 عمومی و دسترسی SSH با root/sudo.
- پورت‌های باز در فایروال VPS: 80 (صدور گواهی)، 443، 8443، 2053، پورت پنل، پورت اشتراک.
- پنل [3X-UI](https://github.com/MHSanaei/3x-ui) نصب‌شده (یا اول از پروژه رسمی‌اش نصب کنید؛ پورت پنل و مسیر پایه مخفی بگذارید و خصوصی نگه دارید).

## گام ۱ — ثبت دامنه رایگان در DigitalPlat

1. به [DigitalPlat](https://domain.digitalplat.org) FreeDomain بروید: `domain.digitalplat.org`.
2. حساب بسازید. ممکن است مشخصات تماس واقعی و احتمالاً تأیید GitHub خواسته شود.
3. زیردامنه رایگان واگذارشده ثبت کنید. **`dpdns.org`** را ترجیح دهید چون در Public Suffix List است و [Cloudflare](https://www.cloudflare.com) آن را زون واقعی قبول می‌کند.
4. برچسب کوتاه تصادفی انتخاب کنید، نه نام یا هویت‌تان. شکل مثال: `example.dpdns.org`.
5. مدت را یادداشت کنید: دامنه رایگان انقضا و پنجره تمدید دارد. تاریخ تمدید را در تقویم بگذارید؛ دامنه منقضی روش را می‌کشد.

## گام ۲ — DNS روی Cloudflare

1. حساب رایگان Cloudflare بسازید.
2. دامنه را به‌عنوان زون (پلن Free) اضافه کنید. Cloudflare دو نیم‌سرور نشان می‌دهد.
3. در DigitalPlat همان دو نیم‌سرور را نیم‌سرور خارجی دامنه بگذارید.
4. صبر کنید وضعیت زون Cloudflare **Active** شود.
5. در DNS کلودفلر دقیقاً یک رکورد برای این روش بسازید:
   - نوع: `A`
   - نام: `t`
   - آدرس IPv4: IP VPS شما
   - وضعیت پروکسی: **DNS only (ابر خاکستری)** — هرگز پروکسی/نارنجی برای این روش
6. قانون origin یا cache اضافه نکنید. لازم نیستند و گونه‌های فرانت CDN مستقیم مرده آزمایش شدند.

**بررسی:** از هر شبکه‌ای، `t.<your-domain>` به IP VPS شما و فقط همان IP resolve شود.

## گام ۳ — صدور گواهی روی VPS

گواهی [Let's Encrypt](https://letsencrypt.org) برای زیردامنه `t` روی خود VPS صادر کنید. مثال با [certbot](https://certbot.eff.org) standalone (اول هر چه روی پورت 80 است متوقف کنید، یا از جریان ACME پنل استفاده کنید):

```bash
sudo apt update && sudo apt install -y certbot
sudo certbot certonly --standalone -d t.<your-domain>
```

فایل‌های گواهی زیر `/etc/letsencrypt/live/t.<your-domain>/` قرار می‌گیرند (`fullchain.pem` و `privkey.pem`). اگر پنل گواهی‌ها را در پوشه خودش مدیریت می‌کند، آنجا صادر یا کپی کنید؛ مهم این است اینباند WS-TLS به فایل‌های fullchain و privkey نام `t` اشاره کند.

تمدید را طوری تنظیم کنید که بعد از تمدید [Xray](https://github.com/XTLS/Xray-core) دوباره بارگذاری شود، مثلاً deploy hook در certbot که x-ui/Xray را ری‌استارت کند:

```bash
sudo certbot renew --dry-run
```

**بررسی:** dry-run موفق شود و بدانید کدام دستور روی سیستم شما Xray را دوباره بارگذاری می‌کند.

## ⚠️ قانون حیاتی: این گواهی را برای پنل نگذارید

گواهی دامنه `t` **فقط برای اینباند WS-TLS** است. آن را گواهی پنل نکنید و گواهی اشتراک نکنید. پنل/اشتراک تنظیم خودشان را نگه می‌دارند. قاطی‌کردن آن‌ها پنل را پشت نامی که باید تمیز بماند آشکار می‌کند و جدایی‌ای که این روش به آن تکیه دارد را می‌شکند.

## اگر شکست خورد

| نشانه | علت ← رفع |
|---|---|
| زون Cloudflare روی Pending گیر کرده | نیم‌سرورها در DigitalPlat تنظیم نشده یا انتظار انتشار |
| رکورد `t` به IPهای Cloudflare resolve می‌شود | رکورد پروکسی است؛ DNS only کنید |
| چالش certbot شکست | پورت 80 مسدود یا DNS هنوز به VPS اشاره نمی‌کند |
| خطای TLS مرورگر روی نام `t` | ناهماهنگی نام گواهی؛ برای زیردامنه دقیق `t` دوباره صادر کنید |

بعدی: [اینباندها](03-inbounds.fa.md).
