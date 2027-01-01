# اینباندها — خودتان انجام دهید

[English](03-inbounds.md)

<div dir="rtl">

‏سه اینباند VLESS در [3X-UI](https://github.com/MHSanaei/3x-ui) بسازید. مقادیر دقیق‌اند؛ مثال‌ها (`t.example.dpdns.org`، `<secret-path>`، `<clean-ip>`) را با مقادیر خودتان جایگزین کنید. همه کلیدها، UUIDها و Short IDها را تازه در پنل خودتان تولید کنید. هرگز کلید از اسکرین‌شات یا سند کپی نکنید.

‏مشترک هر سه: encryption/decryption برابر `none`، آدرس خالی (گوش‌دادن همه IPها)، راهبرد آدرس اشتراک `Inbound listen`، حذف از اشتراک خاموش، جریان کل 0، ریست ترافیک Never، sniffing فعال (`http, tls, quic, fakedns`، routeOnly درست)، sockopt خاموش، بدون ماسک TCP/UDP.

‏## اینباند ۱ — `Vless-WS-TLS`، پورت 2053 (روش اصلی SNI)

‏1. پنل ← Inbounds ← Add Inbound. نام `Vless-WS-TLS`، پروتکل VLESS، پورت `2053`، فعال روشن.
‏2. **Basics:** Disable XTLS flow روشن (وب‌سوکت Vision استفاده نمی‌کند).
‏3. **Protocol:** Decryption برابر `none`، Encryption برابر `none`. اینجا هرگز Generate نزنید؛ TLS خودش رمز می‌کند.
‏4. **Stream:** انتقال `WebSocket`، Proxy Protocol خاموش، Host برابر `t.<your-domain>`، Path برابر `/<secret-path>` (تصادفی بلند)، Heartbeat Period برابر `30`، Headers هیچ، Sockopt خاموش، TCP Masks هیچ.
‏5. **Security:** برابر `TLS`، SNI برابر `t.<your-domain>`، Cipher Suites برابر `Auto`، نسخه کم/زیاد `1.2` / `1.3`، uTLS برابر `chrome`، ALPN فقط `http/1.1`، Curve Preferences خالی، Reject Unknown SNI خاموش، Disable System Root خاموش، Session Resumption خاموش، مسیر فایل گواهی = fullchain + privkey دامنه `t`، OCSP Stapling برابر `0`، One Time Loading خاموش، Usage برابر `encipherment`، فیلدهای ECH خالی، فیلدهای Pinned/Verify خالی.
‏6. **Sniffing:** فعال، http/tls/quic/fakedns، routeOnly روشن.
‏7. مشتری‌تان را اضافه کنید. ذخیره.

‏**بررسی:** اینباند فعال، [Xray](https://github.com/XTLS/Xray-core) در حال اجرا، کانفیگ اشتراک ساده این اینباند اول در حالت زنجیره وصل شود (درستی سرور قبل از آزمایش مستقیم ثابت شود).

‏## اینباند ۲ — `VLESS-TCP-REALITY`، پورت 443 (خروجی پایدار)

‏1. Add Inbound. نام `VLESS-TCP-REALITY`، VLESS، پورت `443`، فعال روشن.
‏2. **Basics:** Disable XTLS flow خاموش.
‏3. **Protocol:** Decryption/Encryption برابر `none`، بدون fallback. مشتری‌ها flow برابر `xtls-rprx-vision` استفاده می‌کنند.
‏4. **Stream:** انتقال `RAW`، Proxy Protocol خاموش، HTTP Obfuscation خاموش (header برابر `none`)، Sockopt خاموش، TCP Masks هیچ.
‏5. **Security:** برابر `Reality`، Show خاموش، Xver برابر `0`، uTLS برابر `chrome`، Target برابر `aws.amazon.com:443`، SNI تکی `aws.amazon.com`، Max Time Diff برابر `0`، Min/Max Client Ver خالی، جفت کلید + Short ID در پنل تولید کنید، فیلدهای ML-DSA خالی، Limit Fallback همه `0`.
‏   - چرا Amazon: اگر VPS شما روی AWS است، IP آمازون + SNI آمازون داستان سازگار است. روی ارائه‌دهنده دیگر، هدفی شدنی با گواهی دقیق انتخاب کنید که با داستان صاحب IP شما جور باشد؛ از اسکن Find Targets پنل استفاده و هدف‌های گواهی‌دقیق، TLS 1.3، h2 را ترجیح دهید.
‏6. **Keep REALITY working (RealityWatch):** جایگزینی خودکار روشن، یدک‌ها به ترتیب `www.amazon.com:443`، `www.microsoft.com:443`، `www.samsung.com:443` (خانواده را با داستان ارائه‌دهنده‌تان تنظیم کنید). از هدف‌هایی که نام گواهی‌شان جور نیست پرهیز کنید.
‏7. **Sniffing:** استاندارد روشن، routeOnly درست. ذخیره.

‏**بررسی:** وضعیت RealityWatch سالم، هدف دسترس‌پذیر، مشتری روی Irancell firewall یا در زنجیره وصل شود.

‏## اینباند ۳ — `Vless-XHTTP-REALITY`، پورت 8443 (آزمایشی)

‏1. Add Inbound. نام `Vless-XHTTP-REALITY`، VLESS، پورت `8443`، فعال روشن.
‏2. **Basics:** Disable XTLS flow روشن.
‏3. **Protocol:** برابر `none` / `none`، مشتری‌ها flow خالی.
‏4. **Stream:** انتقال `XHTTP`، Host خالی، Path برابر `/<secret-path>`، Mode برابر `stream-up`، Stream-Up Server برابر `20-80`، Padding Bytes برابر `100-1000`، بقیه پیش‌فرض/خاموش (XMUX خاموش، دانلود جدا خاموش، ماسک هیچ).
‏5. **Security:** Reality، همان target/SNI/ترتیب یدک اینباند ۲، ML-DSA خالی، uTLS برابر `chrome`.
‏6. **Sniffing:** استاندارد روشن. ذخیره.

‏**بررسی:** در زنجیره وصل شود. بقای مستقیم آزمایش جداست؛ تنظیمات XHTTP داخل رمز Reality زندگی می‌کنند، پس دستکاری stream هندشیک کشته‌شده را نجات نمی‌دهد.

‏## اشتراک و مشتری‌ها

‏1. سرور اشتراک را (raw + JSON + Clash) روی پورت خودش فعال کنید.
‏2. مشتری بسازید، به اینباندها وصل کنید، اگر اشتراک می‌دهید محدودیت IP/ترافیک هر مشتری بگذارید.
‏3. به هر مشتری فقط لینک اشتراک خودش را بدهید.
‏4. بعد از هر تغییر encryption، نوع header، SNI یا target، هر مشتری باید یک بار اشتراک را به‌روز کند؛ کانفیگ‌های قدیمی عمداً می‌شکنند.

‏## اگر شکست خورد

‏| نشانه | علت ← رفع |
|---|---|
‏| Xray شروع نمی‌شود | تعارض پورت یا مسیر گواهی بد؛ لاگ Xray پنل را بخوانید |
‏| WS در زنجیره وصل، مستقیم مرده | فیلتر شکل/IP؛ به راه‌اندازی SNI ادامه دهید، تنظیمات stream را تصادفی دست نزنید |
‏| بررسی هدف Reality شکست | هدف مسدود/پایین؛ یدک RealityWatch یا Find Targets دستی |
‏| مشتری‌ها بعد از پاکسازی شکستند | اشتراک را به‌روز نکردند |

‏بعدی: [راه‌اندازی روش SNI](04-sni-method-setup.fa.md).

</div>
