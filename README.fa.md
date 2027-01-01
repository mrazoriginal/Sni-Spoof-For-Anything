![SNI Spoof for Anything logo](images/logo.jpg)

# روش SNI برای صاحبان VPS — مستندات

[English](README.md)

پروژه مستنداتی برای **صاحبان VPS** که روی سرور خودشان راه‌اندازی VPN سخت‌فیلترشونده می‌خواهند و روی فیلترینگ واقعی DPI آزمایش شده است.

> **برای چه کسی است؟** کسانی که VPS دارند و پنلی مثل [3X-UI](https://github.com/MHSanaei/3x-ui) روی آن اجرا می‌کنند. روش عادی SNI هم کار می‌کند، اما اجرای آن روی VPS خودتان نکته‌ای است که سرعت و کنترل را بالا می‌برد: خروجی خودتان، دامنه و گواهی خودتان، بدون رله‌های اشتراکی اهدایی. اگر VPS ندارید، روش‌های دیگری برای کاربران عادی وجود دارد؛ این مخزن برای شما نیست.

## چه چیزی الان کار می‌کند

![Architecture: phone with Patt dialMode decoy, clean IP, VPS with WS-TLS 2053, Reality 443, XHTTP 8443](images/architecture.jpg)

![Line results: WS-TLS SNI method, TCP Reality and XHTTP Reality on Haraval and Irancell firewalls](images/line-results.jpg)

هر سه اینباند در زنجیره پروکسی هم کار می‌کنند.

پشتیبان‌ها وقتی مستقیم می‌میرد: [MeshGate](https://github.com/mrazoriginal/MeshGate-VPN) (خروجی [Tailscale](https://tailscale.com)) و زنجیره پروکسی عادی. ببینید [پشتیبان‌ها](docs/05-backups-meshgate-and-chain.fa.md).

## به این ترتیب بخوانید

1. [روش SNI چطور کار می‌کند](docs/01-sni-method-how-it-works.fa.md)
2. [دامنه رایگان و گواهی](docs/02-free-domain-and-cert.fa.md)
3. [اینباندها](docs/03-inbounds.fa.md)
4. [راه‌اندازی روش SNI](docs/04-sni-method-setup.fa.md)
5. [پشتیبان‌ها: MeshGate و زنجیره پروکسی](docs/05-backups-meshgate-and-chain.fa.md)
6. [چه چیزی کار نمی‌کند](docs/06-what-doesnt-work.fa.md)

## محدودیت‌های صادقانه

- هیچ چیزی فیلترنشدنی نیست. کانفیگ سالم می‌تواند ظرف حدود ۴۸ ساعت بمیرد؛ آزمایش بقای ۴۸ ساعته معیار واقعی قبولی است.
- نتایج به ISP و خط شما بستگی دارد. Haraval firewall و Irancell firewall متفاوت رفتار می‌کنند؛ روی خط خودتان آزمایش کنید.
- دامنه رایگان می‌تواند متوقف یا لغو شود. پشتیبان آماده داشته باشید.
- این فقط مستندات است. سرویس VPN اداره نمی‌کند و سرور، حساب یا کانفیگ مشتری ندارد.
- قبل از استفاده قوانین محل و شرایط ارائه‌دهنده را بررسی کنید.

## امنیت

هرگز اسکرین‌شات تب‌های Security/Advanced پنل، کلید خصوصی، UUID، مسیر مخفی، لینک پنل یا لینک اشتراک را به اشتراک نگذارید. همه مقادیر این مخزن مثال عمومی‌اند (`t.example.dpdns.org`، `<clean-ip>`، `<secret-path>`) که با مقادیر خودتان جایگزین می‌کنید. ببینید [SECURITY.md](SECURITY.md).

## مشارکت / مجوز

ببینید [CONTRIBUTING.md](CONTRIBUTING.md) و [LICENSE](LICENSE).
