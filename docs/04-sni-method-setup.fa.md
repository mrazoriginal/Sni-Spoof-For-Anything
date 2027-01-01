# راه‌اندازی روش SNI — خودتان انجام دهید

[English](04-sni-method-setup.md)

پیش‌نیازها: [دامنه + گواهی](02-free-domain-and-cert.fa.md) تمام، [اینباند WS-TLS](03-inbounds.fa.md) ساخته و در حالت زنجیره ثابت‌شده، [PattN](https://github.com/patterniha/PattN) یا [PattNG](https://github.com/patterniha/PattNG) روی گوشی نصب.

## گام ۱ — IP تمیز پیدا کنید

IP تمیز آدرسی است که ISP شما برای این شکل مسدود نکرده. قوانین:

- از خط خودتان آزمایش کنید. Haraval firewall و Irancell firewall متفاوت‌اند؛ IP تمیز روی یکی می‌تواند روی دیگری مرده باشد.
- پینگ تمیز ثابت نمی‌کند TLS/وب‌سوکت قابل استفاده است. آزمایش واقعی وصل‌شدن کانفیگ کامل و ردشدن ترافیک است.
- انتظار مرگ IP تمیز را داشته باشید. فهرست کوتاهی از یدک‌های آزمایش‌شده نگه دارید.

### IP تمیزی که پیدا کردیم — و چطور مال خودتان را پیدا کنید

IP تمیز استفاده‌شده در آزمایش با اسکن آدرس‌های نامزد anycast CDN از خود خط آزمایش پیدا شد و فقط آدرس‌هایی نگه داشته شدند که آزمایش کامل TLS + وب‌سوکت + ترافیک را تمام کردند، نه فقط پینگ. IP تمیز سالم برای هر ISP جداست: یکی که روی Haraval firewall پیدا شده ممکن است روی Irancell firewall مرده باشد و برعکس.

IP تمیز / بازه آزمایش‌شده:

```text
188.114.99.0
dialMode=Decoy222.auto.chatgpt.com
```

از `188.114.99.0` به‌عنوان نقطه شروع IP تمیز / بازه اسکن برای خط‌تان استفاده کنید، با مقدار decoy بالا. IPهای تمیز می‌میرند و برای هر ISP جدا هستند، پس اگر این روی خط شما مرده بود، مال خودتان را این‌طور پیدا کنید:

1. بازه‌های نامزد IP تمیز را از اسکنرها/ابزارهای جامعه برای ISP خودتان بگیرید، یا آدرس‌هایی که کانفیگ‌های مقاوم فعلی‌تان استفاده می‌کنند.
2. هر نامزد را به‌عنوان آدرس `SNI-WS` با SNI/Host دامنه `t` و decoy در `dialMode` اضافه‌شده آزمایش کنید.
3. فقط نامزدهایی را نگه دارید که وصل می‌شوند، آپلود + دانلود رد می‌کنند و ساعت اوج ۱۰ دقیقه پایدار می‌مانند.
4. ۳ تا ۵ یدک خصوصی ذخیره کنید. وقتی فعال مرد، `dest` را عوض کنید (گام ۵) به‌جای بازسازی.

## گام ۲ — IP تمیز را External Proxy بگذارید

![External Proxy example: remark, dest clean IP, port 2053, forceTls tls](../images/external-proxy.jpg)

در نسخه‌های فعلی [3X-UI](https://github.com/MHSanaei/3x-ui) این فیلد UI ندارد؛ در JSON تب Advanced زندگی می‌کند.

1. پنل ← Inbounds ← `Vless-WS-TLS` ← Edit ← تب **Advanced**.
2. به پایین اسکرول کنید، `externalProxy` را پیدا کنید.
3. دقیقاً یک ورودی بگذارید:

```json
"externalProxy": [
  {
    "remark": "SNI-WS",
    "dest": "<clean-ip>",
    "port": 2053,
    "forceTls": "tls"
  }
]
```

4. نقل‌قول و ویرگول‌ها دقیق بمانند. Save Changes.

این فقط آدرس نوشته‌شده در لینک کانفیگ‌های تولیدشده را عوض می‌کند. ترافیک را پروکسی نمی‌کند و مسیریابی سرور را عوض نمی‌کند.

**بررسی:** اشتراک را در Patt به‌روز کنید؛ کانفیگی با نام `SNI-WS` ظاهر شود، آدرسش IP تمیز، SNI/Host هنوز دامنه `t` شما.

## گام ۳ — پارامتر decoy در Patt را اضافه کنید

![Patt steps: update subscription, append dialMode decoy, connect direct with chain off](../images/patt-steps.jpg)

1. در Patt کانفیگ `SNI-WS` را کلون/ویرایش کنید.
2. دقیقاً اضافه کنید، D بزرگ:

```text
dialMode=Decoy222.auto.chatgpt.com
```

3. مستقیم وصل شوید، زنجیره خاموش، اول روی Haraval firewall.

**بررسی:** وصل شود، IP خروجی VPS شما باشد، سرعت قابل استفاده، جلسه دست‌کم ۱۰ دقیقه پایدار شامل آپلود.

## گام ۴ — آزمایش بقای ۴۸ ساعته

موفقیت همان ساعت کم ثابت می‌کند؛ شکل‌ها طبقه‌بندی می‌شوند. کانفیگ را عادی استفاده و در ۲۴ و ۴۸ ساعت، ساعت اوج شامل، Haraval firewall و Irancell firewall جدا دوباره آزمایش کنید. بقای ۴۸ ساعته روی خط شما معیار قبولی است. اگر مرد، هر بار یک متغیر عوض کنید: اول IP تمیز، بعد کلاس نام decoy، بعد مسیر. همه را با هم بازسازی نکنید.

## ترکیب‌های تمیز — جفت‌های آزمایش‌شده آدرس + dialMode

همه این‌ها را به‌عنوان ورودی External Proxy روی اینباند WS-TLS اضافه کنید (پورت 2053، Force TLS برابر `tls`). remark را دقیق استفاده کنید: می‌گوید بعد از به‌روزرسانی اشتراک کدام `dialMode` را دستی در Patt اضافه کنید. هر کدام را مستقیم روی خط‌تان آزمایش کنید و بازمانده‌ها را نگه دارید؛ ترکیب‌های تمیز می‌میرند و برای هر ISP جدا هستند.

| آدرس | dialMode | Remark |
|---|---|---|
| `188.114.99.0` | `Decoy222.auto.chatgpt.com` | `SNI-188-dialMode-chatgpt` |
| `188.114.99.0` | `Decoy222.auto.hcaptcha.com` | `SNI-188-dialMode-hcaptcha` |
| `images.chesscomfiles.com` | `Decoy222.auto.images.chesscomfiles.com` | `SNI-chesscom-dialMode-chesscomfiles` |
| `grok.com` | `Decoy222.auto.grok.com` | `SNI-grok-dialMode-grok` |
| `chatgpt.com` | `Decoy222.auto.chatgpt.com` | `SNI-chatgpt-dialMode-chatgpt` |
| `162.159.229.194` | `Decoy222.auto.hcaptcha.com` | `SNI-162-229-dialMode-hcaptcha` |
| `103.21.244.78` | `Decoy222.auto.hcaptcha.com` | `SNI-103-244-dialMode-hcaptcha` |
| `198.41.211.129` | `Decoy222.auto.hcaptcha.com` | `SNI-198-41-dialMode-hcaptcha` |
| `162.159.0.83` | `Decoy222.auto.hcaptcha.com` | `SNI-162-0-dialMode-hcaptcha` |
| `108.162.195.120` | `Decoy222.auto.hcaptcha.com` | `SNI-108-162-dialMode-hcaptcha` |

شکل لینک قالب (UUID، دامنه و مسیر را با مال خودتان جایگزین کنید):

```text
vless://<uuid>@<address>:2053?encryption=none&security=tls&sni=t.example.dpdns.org&fp=chrome&alpn=http%2F1.1&dialMode=Decoy222.auto.<decoy>&type=ws&host=t.example.dpdns.org&path=%2F<secret-path>#<remark>
```

## گام ۵ — وقتی IP تمیز می‌میرد

1. IP تمیز یدک را از خط‌تان آزمایش کنید.
2. پنل ← `Vless-WS-TLS` ← Edit ← Advanced ← فقط `dest` در `externalProxy` را عوض کنید ← Save.
3. اشتراک را در Patt به‌روز کنید، `dialMode` را دوباره اضافه کنید، مستقیم دوباره آزمایش کنید.

## اگر شکست خورد

| نشانه | علت ← رفع |
|---|---|
| کانفیگ `SNI-WS` نیست | JSON مربوط به External Proxy نامعتبر یا اشتراک به‌روز نشده |
| فقط در زنجیره وصل | IP تمیز یا شکل مستقیم فیلتر؛ IP تمیز جدید، املای `dialMode` را بررسی کنید |
| خطای TLS | ناهماهنگی SNI/Host/گواهی؛ مقادیر گام ۲ را با نام گواهی دوباره بررسی کنید |
| Irancell firewall کار، Haraval firewall مرده | تفاوت عادی خط؛ Haraval firewall IP تمیز + decoy دقیقاً درست می‌خواهد، یا از پشتیبان استفاده کنید |

پشتیبان‌ها: [MeshGate و زنجیره پروکسی](05-backups-meshgate-and-chain.fa.md). مسیرهای مرده برای پرهیز: [چه چیزی کار نمی‌کند](06-what-doesnt-work.fa.md).
