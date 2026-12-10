فقط کارهایی که باید مستقیماً **داخل خود cPanel** انجام دهید:

---

### ۱. اصلاح فایل `.htaccess` (مسیر: cPanel > File Manager > `public_html`)

*(ابتدا از فایل `.htaccess` یک کپی/Backup بگیرید، سپس کدهای زیر را به انتهای آن اضافه کنید):*

```apache
# ۱. بستن نمایش لیست فایل‌ها (Directory Listing)
Options -Indexes

# ۲. ریدایرکت اجباری به HTTPS
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

# ۳. هدرهای امنیتی پایه (بدون ریسک برای ظاهر سایت)
<IfModule mod_headers.c>
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set X-Content-Type-Options "nosniff"
    Header always set Permissions-Policy "geolocation=(), microphone=(), camera=()"
</IfModule>
```

> **نکته:** هدرهای `CSP` و `HSTS` را در این مرحله به `.htaccess` اضافه نکنید، چون در صورت وجود اسکریپت خارجی یا مشکل در گواهی SSL، سایت فوراً از دسترس خارج می‌شود.

---

### ۲. تنظیم رکوردهای ایمیل (مسیر: cPanel > Zone Editor)

روی دامنه `zouchan.com` گزینه **Manage** را بزنید:

1. **اصلاح رکورد SPF:**
   * رکورد `TXT` فعلیِ مربوط به `v=spf1` را ویرایش (Edit) کنید و فقط انتهای آن، سیاست را مشخص کنید:
     ```text
     v=spf1 +a +mx +ip4:91.186.193.108 +ip4:91.186.193.4 +ip4:185.173.106.144 +ip4:185.83.208.200 -all
     ```
     *(توجه: نباید دو رکورد SPF هم‌زمان وجود داشته باشد).*

2. **افزودن رکورد DMARC:**
   * گزینه **Add Record** > نوع **TXT** را انتخاب کنید:
     * **Name:** `_dmarc.zouchan.com.`
     * **Record:** 
       ```text
       v=DMARC1; p=none; sp=none; rua=mailto:info@zouchan.com;
       ```
     *(سیاست را فعلاً روی `p=none` بگذارید تا وضعیت ایمیل‌ها پایش شود و ایمیل‌های سالم سازمان مسدود نشوند).*

---

### ۳. اجباری کردن HTTPS در سطح دامنه (مسیر: cPanel > Domains)

* وارد بخش **Domains** شوید.
* روبروی دامنه اصلی، گزینه **Force HTTPS Redirect** را در صورت خاموش بودن، **روشن (On)** کنید.

---
