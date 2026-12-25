# cPanel Hosting Infrastructure Memory — arashirani.ir

> Paste this block into Gemini Saved Info or ChatGPT Custom Instructions so any AI assistant immediately knows the exact capabilities, limits, and constraints of this cPanel hosting environment.

## 1. Environment Snapshot
- **Domain:** `arashirani.ir`
- **Hosting Provider:** unspecified
- **Plan / Service:** unspecified
- **Audited By:** یاسر شافعی زاده
- **Audit Timestamp (UTC):** 2026-12-24T14:05:53Z
- **Completion:** 41/42 (98%)
- **Readiness Status:** `ready_with_warnings` (Critical: 0, Warnings: 12)

## 2. Critical Constraints & Deployment Warnings
- **[WARNING] q02 (LiteSpeed / Cache):** پاسخ ناقص در Q02 — مقدار دقیق یا یادداشت فنی (detail) این شاخص خالی است
- **[WARNING] q05 (NPROC / EP):** پاسخ ناقص در Q05 — مقدار دقیق یا یادداشت فنی (detail) این شاخص خالی است
- **[WARNING] q06 (I/O / IOPS):** پاسخ ناقص در Q06 — مقدار دقیق یا یادداشت فنی (detail) این شاخص خالی است
- **[WARNING] q13 (Python App):** پاسخ ناقص در Q13 — مقدار زیرمجموعهٔ «محیط مجازی و pip» وارد نشده است؛ مقدار دقیق یا یادداشت فنی (detail) این شاخص خالی است
- **[WARNING] q19 (OpenSSL / Sodium):** پاسخ ناقص در Q19 — مقدار دقیق یا یادداشت فنی (detail) این شاخص خالی است
- **[WARNING] q20 (GD / Imagick / PDF):** پاسخ ناقص در Q20 — مقدار زیرمجموعهٔ «افزونه تصویر GD» وارد نشده است؛ مقدار زیرمجموعهٔ «افزونه Imagick» وارد نشده است؛ مقدار دقیق یا یادداشت فنی (detail) این شاخص خالی است
- **[WARNING] q22 (CLI Tools):** پاسخ ناقص در Q22 — مقدار زیرمجموعهٔ «کنترل نسخه Git» وارد نشده است؛ مقدار زیرمجموعهٔ «مدیر بسته Composer» وارد نشده است؛ مقدار زیرمجموعهٔ «ابزارهای Node CLI» وارد نشده است؛ مقدار زیرمجموعهٔ «ابزارهای دانلود و آرشیو» وارد نشده است؛ مقدار دقیق یا یادداشت فنی (detail) این شاخص خالی است
- **[WARNING] q29 (Redis / Memcached):** پاسخ ناقص در Q29 — مقدار زیرمجموعهٔ «کش Redis» وارد نشده است؛ مقدار زیرمجموعهٔ «کش Memcached» وارد نشده است؛ مقدار دقیق یا یادداشت فنی (detail) این شاخص خالی است
- **[WARNING] q30 (WebSocket / SSE):** نیاز به تنظیم تایم‌اوت وب‌سوکت — حتماً بازه قطع ارتباط (Idle Timeout) را برای اتصال‌های طولانی استریم بررسی و تنظیم کنید.
- **[WARNING] q35 (Disk / Inodes):** پاسخ ناقص در Q35 — مقدار زیرمجموعهٔ «فضای دیسک» وارد نشده است؛ مقدار دقیق یا یادداشت فنی (detail) این شاخص خالی است
- **[WARNING] q38 (AutoSSL / Certs):** پاسخ ناقص در Q38 — مقدار زیرمجموعهٔ «گواهی خودکار» وارد نشده است؛ مقدار زیرمجموعهٔ «گواهی دلخواه» وارد نشده است؛ مقدار دقیق یا یادداشت فنی (detail) این شاخص خالی است
- **[WARNING] q40 (SMTP / Mail):** پاسخ ناقص در Q40 — مقدار زیرمجموعهٔ «تابع mail() در PHP» وارد نشده است؛ مقدار دقیق یا یادداشت فنی (detail) این شاخص خالی است

## 3. Verified Technical Specifications & Sub-Items Checklist

### Step 1: هسته سرور و منابع (LVE)
- **q01 [`OS / WebServer`]:** CloudLinux
- **q02 [`LiteSpeed / Cache`]:** LiteSpeed Enterprise + LSCache
  - *[SubItem] وب‌سرور اصلی:* `` (Value: 6.3.8)
- **q03 [`CPU Speed`]:** ۱۰۰٪ (۱ هسته)
- **q04 [`PMEM / RAM`]:** pending
  - *[SubItem] رم فیزیکی:* `۲GB`
  - *[SubItem] رم مجازی:* `۴GB+`
  - *[SubItem] رفتار هنگام پر شدن رم:* `خطای 503/508`
- **q05 [`NPROC / EP`]:** EP ۳۰+ / NPROC ۱۰۰+
  - *[SubItem] ورودی همزمان:* `۳۰+` (Value: 200)
  - *[SubItem] پردازش همزمان:* `۱۰۰+` (Value: 220)
- **q06 [`I/O / IOPS`]:** NVMe ۵۰+ MB/s
  - *[SubItem] سرعت دیسک:* `۵۰+ MB/s` (Value: 50)
  - *[SubItem] عملیات دیسک در ثانیه:* `۴۰۹۶+` (Value: 4099)
- **q07 [`Execution Time`]:** ۳۰۰ ثانیه یا بیشتر
- **q08 [`Resource Usage`]:** فعال است
- **q09 [`AUP / Fair Use`]:** مجاز برای پردازش وب/API

### Step 2: محیط Node.js و Python
- **q10 [`Node.js / NVM`]:** فعال است (LTS 20/22)
- **q11 [`Passenger / Auto-Restart`]:** فعال است (Auto-Restart)
- **q12 [`Domain / Reverse Proxy`]:** اتوماتیک با Passenger
- **q13 [`Python App`]:** فعال است (3.10 - 3.12)
  - *[SubItem] نسخه‌های Python:* `فعال (3.10+)` (Value: 3.12)
  - *[SubItem] محیط مجازی و pip:* `فعال`
- **q14 [`Background Worker`]:** مجاز است (پایدار)
- **q15 [`Env Variables`]:** فعال است (UI و .env)

### Step 3: زبان PHP و رمزنگاری
- **q16 [`PHP Selector`]:** فعال است (PHP 8.1 - 8.4)
- **q17 [`PHP INI Limits`]:** باز است (memory >= 512M)
- **q18 [`PHP Extensions`]:** از PHP Selector قابل تیک است
- **q19 [`OpenSSL / Sodium`]:** فقط OpenSSL فعال است
  - *[SubItem] کتابخانه OpenSSL:* `فعال` (Value: 3.5.10)
- **q20 [`GD / Imagick / PDF`]:** GD و Imagick فعال است
  - *[SubItem] افزونه تصویر GD:* `فعال`
  - *[SubItem] افزونه Imagick:* `فعال`
  - *[SubItem] ابزارهای تولید PDF:* `نصب است`

### Step 4: دسترسی SSH و Cron
- **q21 [`SSH / Terminal`]:** فعال است (Jailed SSH)
- **q22 [`CLI Tools`]:** همه ابزارهای اصلی نصب است
  - *[SubItem] کنترل نسخه Git:* `فعال`
  - *[SubItem] مدیر بسته Composer:* `فعال`
  - *[SubItem] ابزارهای Node CLI:* `همه فعال`
  - *[SubItem] ابزارهای دانلود و آرشیو:* `فعال`
- **q23 [`Build in SSH`]:** منابع کافی دارد (موفق)
- **q24 [`Cron Job`]:** فعال (هر ۱ دقیقه)

### Step 5: دیتابیس و کش
- **q25 [`MySQL / MariaDB`]:** MariaDB 10.6 / 10.11+
- **q26 [`PostgreSQL`]:** فعال است (در cPanel)
- **q27 [`DB Quotas / Conn`]:** اتصال ۳۰+ / دیتابیس نامحدود
- **q28 [`Remote DB`]:** فعال است (با ثبت IP)
- **q29 [`Redis / Memcached`]:** Redis فعال (سوکت اختصاصی)
  - *[SubItem] کش Redis:* `فعال`
  - *[SubItem] کش Memcached:* `با تیکت`

### Step 6: شبکه، API و فایروال
- **q30 [`WebSocket / SSE`]:** با محدودیت تایم‌اوت
  - *[SubItem] اتصال دوطرفه:* `با محدودیت`
  - *[SubItem] استریم رویداد:* `با محدودیت`
- **q31 [`Outbound HTTPS`]:** کاملاً باز است
- **q32 [`Firewall / Rate Limit`]:** بدون محدودیت خاص
- **q33 [`ModSecurity`]:** قابل مدیریت در cPanel
- **q34 [`Cloudflare / IP`]:** کاملاً سازگار (mod_remoteip)

### Step 7: فضا، ایمیل و امنیت SSL
- **q35 [`Disk / Inodes`]:** Inode ۲۵۰ هزار+ / نامحدود
  - *[SubItem] فضای دیسک:* `NVMe کافی`
  - *[SubItem] سقف فایل‌ها و پوشه‌ها:* `۲۵۰ هزار+`
- **q36 [`Outside public_html`]:** بله، کاملاً مجاز است
- **q37 [`File R/W Limits`]:** بدون محدودیت (مجاز)
- **q38 [`AutoSSL / Certs`]:** AutoSSL + گواهی دلخواه فعال
  - *[SubItem] گواهی خودکار:* `فعال`
  - *[SubItem] گواهی دلخواه:* `فعال`
- **q39 [`Security Headers`]:** کاملاً مجاز در .htaccess
- **q40 [`SMTP / Mail`]:** SMTP فعال (۱۰۰+ در ساعت)
  - *[SubItem] ارسال SMTP و سقف ساعتی:* `محدود` (Value: 100)
  - *[SubItem] تابع mail() در PHP:* `فعال`
- **q41 [`Backup / Restore`]:** روزانه (JetBackup با ریستور کامل)
- **q42 [`Instant Upgrade`]:** بله، آنی و بدون تغییر IP

---
_Generated automatically by ArashIrani.ir cPanel Infrastructure Audit Portal._