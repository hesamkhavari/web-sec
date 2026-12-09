### گزارش جامع ارزیابی امنیتی و اقدامات اصلاحی (Hardening Report)

* **دامنه هدف:** `Zouchan.com`
* **آدرس سرور:** `91.186.193.108` (`cloud.ohanaa.net`)
* **وب‌سرور:** LiteSpeed
* **ثبت‌کننده دامنه:** 1API GmbH / HEXONET

---

### بخش اول: جمع‌بندی وضعیت امنیتی (خلاصه ریسک‌ها)

| حوزه | وضعیت فعلی | سطح ریسک |
| :--- | :--- | :--- |
| **DNS / Domain** | فعال نبودن DNSSEC، مغایرت NSهای WHOIS با پاسخ سرور، TTL بحرانی (۵ ثانیه) | **متوسط** |
| **ایمیل (Anti-Spoofing)** | نبود رکورد DMARC و DKIM، استفاده از SoftFail (`~all`) در SPF | **بالا** |
| **پیکربندی وب‌سرور** | Directory Listing باز روی ۴۴۳، ریدایرکت ناقص HTTP به HTTPS، بنر LiteSpeed | **بالا** |
| **SSL / TLS** | نبود پشتیبانی از دست‌دهی بدون SNI، فقدان هدر HSTS | **بالا** |
| **هدرهای HTTP** | فقدان CSP و Permissions-Policy، اعمال نامتقارن هدرها بین HTTP/1 و HTTP/2 | **متوسط به بالا** |

---

### بخش دوم: نیازمندی‌های تغییر و دستورالعمل امن‌سازی (Remediation Plan)

#### ۱. لایه دامنه و DNS

* **مشکل ۱: فعال نبودن DNSSEC و قفل‌های انتقالی ناکافی**
  * **ریسک:** جعل پاسخ‌های DNS (DNS Poisoning) و خطر ربوده شدن دامنه.
  * **اقدام:** فعال‌سازی **DNSSEC** و اضافه کردن رکورد `DS` در پنل رجیسترار؛ فعال‌سازی وضعیت‌های `clientUpdateProhibited` و `clientDeleteProhibited`.
* **مشکل ۲: مغایرت کارگزاران نام (Nameservers) و TTL پایین**
  * **ریسک:** در WHOIS نام‌های `ns1/ns2.ohanaa.net` ثبت شده ولی پاسخ‌ها از `ns3/ns4.ohanaa.net` می‌آید. همچنین مقدار `TTL=5` بار شدید و غیرضروری به سرور وارد می‌کند.
  * **اقدام:** تطبیق NSها در پنل دامنه و افزایش مقدار TTL به مقادیر استاندارد (حداقل `3600` تا `86400` ثانیه).

---

#### ۲. لایه امنیت ایمیل و جعل هویت (Email Hardening)

* **مشکل: فقدان DMARC و تنظیم ضعیف SPF**
  * **ریسک:** جعل هویت نام دامنه (Email Spoofing / Phishing) به نام سازمان شما.
  * **اقدام ۱ (SPF):** سیاست را از حالت آزمایشی (`~all`) به حالت انسداد قطعی (`-all`) تغییر دهید:
    ```text
    v=spf1 +a +mx +ip4:91.186.193.108 +ip4:91.186.193.4 +ip4:185.173.106.144 +ip4:185.83.208.200 -all
    ```
  * **اقدام ۲ (DMARC):** رکورد TXT در مسیر `_dmarc.zouchan.com` ایجاد کنید:
    ```text
    v=DMARC1; p=reject; sp=reject; rua=mailto:dmarc-reports@zouchan.com; pct=100;
    ```

---

#### ۳. لایه وب‌سرور و سرویس‌ها (LiteSpeed / Ports)

* **مشکل ۱: فعال بودن نمایش لیست فایل‌ها (Directory Listing)**
  * **ریسک:** افشای ساختار دایرکتوری‌ها، کدهای پشتیبان، و فایل‌های حساس.
  * **اقدام:** غیرفعال‌سازی ایندکس خودکار در فایل `.htaccess` یا تنظیمات Virtual Host:
    ```apache
    Options -Indexes
    ```
* **مشکل ۲: هدایت نشدن سراسری ترافیک پورت ۸۰ به ۴۴۳**
  * **ریسک:** پورت ۸۰ به صفحه پیش‌فرض cPanel متصل است و کاربر خودکار به HTTPS امن منتقل نمی‌شود.
  * **اقدام:** اضافه کردن قانون اجباری ریدایرکت ۳۰۱ در بالاترین سطح وب‌سرور:
    ```apache
    RewriteEngine On
    RewriteCond %{HTTPS} off
    RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
    ```
* **مشکل ۳: افشای بنر سرور (LiteSpeed)**
  * **اقدام:** در پنل LiteSpeed WebAdmin مقدار `Show Version in Header` را روی **Off** بگذارید.

---

#### ۴. لایه رمزنگاری TLS و ارتباطات

* **مشکل: خطای Handshake بدون SNI و نبود HSTS**
  * **ریسک:** عدم لود مستقیم گواهی بدون فرستادن هدر Host/SNI؛ آسیب‌پذیری در برابر حملات تنزل پروتکل (SSL Stripping).
  * **اقدام ۱:** تنظیم گواهی پیش‌فرض (Default Fallback Certificate) در VirtualHost پورت ۴۴۳ سرور LiteSpeed.
  * **اقدام ۲:** تزریق هدر اجباری HSTS در پاسخ‌های امن:
    ```apache
    Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
    ```

---

#### ۵. لایه هدرهای امنیتی HTTP

* **مشکل: نبود سیاست محتوا (CSP) و اعمال نامتقارن هدرها**
  * **ریسک:** آسیب‌پذیری در برابر حملات **XSS** و حملات سوءاستفاده از دسترسی‌های مرورگر.
  * **اقدام:** قرار دادن هدرهای یکپارچه در فایل `.htaccess` با دستور `always set` تا روی تمامی مسیرها و پروتکل‌ها فعال باشد:
    ```apache
    <IfModule mod_headers.c>
        # مهار XSS و تزریق اسکریپت
        Header always set Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self'; object-src 'none'; base-uri 'self';"
        
        # پیشگیری از Clickjacking
        Header always set X-Frame-Options "SAMEORIGIN"
        
        # جلوگیری از MIME-Sniffing
        Header always set X-Content-Type-Options "nosniff"
        
        # کنترل دسترسی به منابع سخت‌افزاری کاربر
        Header always set Permissions-Policy "geolocation=(), microphone=(), camera=()"
    </IfModule>
    ```
