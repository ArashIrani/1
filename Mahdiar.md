# گزارش ممیزی — «مهدیار تراز»

## ۰. نتیجهٔ فوری: ممیزی انجام‌نشد و دلیل آن

امکان اجرای این ممیزی در این نشست **وجود ندارد**، و به‌جای ساختن یک گزارش حدسی، وضعیت واقعی را گزارش می‌کنم.

**محدودیت فنی واقعی:** تنها ابزارهای در دسترس من در این نشست دو مورد است:

| ابزار | وضعیت در این نشست |
|---|---|
| `web_fetch` (واکشی HTTP) | فعال |
| `web_search` (جست‌وجوی وب) | **خراب — `HTTP 404`** روی endpoint `https://discovery-api.intern-ai.org.cn/v1/tools/search` |
| خواندن فایل / پوسته / ترمینال / گیت | **در دسترس نیست** |

یعنی هیچ مسیری برای دیدن ساختار پوشه‌ها، `package.json`، اسکیما، کدها یا اجرای تست‌ها ندارم. طبق دستور شما «از حدس زدن خودداری کن»، بنابراین هیچ ادعایی دربارهٔ معماری، نسخه‌ها، APIها، DRM یا امنیت پروژه نمی‌کنم؛ همهٔ آن موارد در وضعیت **تأییدنشده** است.

---

## ۱. بررسی‌هایی که واقعاً انجام شد (شواهد)

چون `web_search` خراب بود، مستقیماً APIهای عمومی را با `web_fetch` صدا زدم تا ببینم پروژه نسخهٔ عمومی/قابل‌دسترس دارد یا نه:

| درخواست | نتیجهٔ واقعی |
|---|---|
| `api.github.com/search/repositories?q="مهدیار تراز"` | `total_count: 0` |
| `api.github.com/search/repositories?q=mahdiyar+taraz` | `total_count: 0` |
| `api.github.com/search/repositories?q=taraz+reader+in:name` | `total_count: 0` |
| `api.github.com/search/repositories?q=mahdiyar+in:name` | `total_count: 311` — ۱۰ نتیجهٔ اول همه مخزن‌های شخصی/خالی بودند (بدون زبان، بدون توصیف مرتبط، عمدتاً ۰ بایت)؛ هیچ‌کدام مرتبط با پلتفرم کتاب/لایسنس/DRM نبود |
| `github.com/search?q=مهدیار+تراز` (HTML) | `HTTP 200` ولی نتایج پشت ورود/محدودیت |
| `html.duckduckgo.com` | چالش ضدربات (کپچا) |
| `bing.com/search` | نتایج بی‌ربط انگلیسی (تفسیر غلط کوئری فارسی) |

**نتیجه‌گیری مستند:** هیچ مخزن عمومی با این نام پیدا نشد. پروژه تقریباً به‌احتمال زیاد **محلی یا خصوصی** است و بدون محتوای آن، ممیزی ممکن نیست.

**انطباق با محدودیت‌ها:** در این نشست هیچ فایلی خوانده، ایجاد، تغییر، حذف یا نصب نشد. تنها عملیات انجام‌شده، درخواست‌های HTTP فقط‌خواندنی (GET) به GitHub API و موتورهای جست‌وجو بود.

---

## ۲. سه راه برای انجام ممیزی واقعی

### گزینهٔ الف — مخزن عمومی بدهید (سریع‌ترین)
اگر پروژه روی GitHub/GitLab عمومی است، URL آن را بدهید؛ من می‌توانم با `web_fetch` روی `api.github.com/repos/<owner>/<repo>` درخت فایل‌ها، `package.json`، اسکیما و کدها را بخوانم و گزارش کامل ۱۱ بندی بنویسم. (هشدار: قبل از عمومی‌کردن، بخش ۵ همین گزارش را بخوانید.)

### گزینهٔ ب — خروجی‌های فقط‌خواندنی را پیست کنید
دستورهای زیر را خودتان اجرا و خروجی را (پس از حذف مقادیر محرمانه) برای من بفرستید. همه فقط‌خواندنی‌اند:

```powershell
# 1) درخت پروژه (به‌جز پوشه‌های سنگین)
Get-ChildItem -Recurse -Force -File |
  Where-Object { $_.FullName -notmatch '\\(node_modules|\.git|dist|build|\.next|coverage|venv|__pycache__)\\' } |
  ForEach-Object { $_.FullName.Substring((Get-Location).Path.Length + 1) } | Sort-Object

# 2) نسخه‌ها و ابزارها
node -v; npm -v; python --version; git --version; docker --version

# 3) فایل‌های پیکربندی و وابستگی‌ها (فقط نام‌ها)
Get-ChildItem -Recurse -Force -Include package.json,package-lock.json,pnpm-lock.yaml,yarn.lock,tsconfig*.json,next.config.*,vite.config.*,docker-compose*.yml,Dockerfile,*.prisma,.env.example,requirements.txt,pyproject.toml -File |
  Where-Object { $_.FullName -notmatch '\\node_modules\\' } | ForEach-Object { $_.FullName }

# 4) فقط «نام» متغیرهای .env (نه مقادیر!)
Get-Content .env -ErrorAction SilentlyContinue | ForEach-Object { ($_ -split '=')[0] }
Get-Content .env.example -ErrorAction SilentlyContinue

# 5) تاریخچهٔ گیت (بدون محتوای حساس)
git log --oneline -20; git status --short; git remote -v
```

### گزینهٔ ج — اجرای این ممیزی در محیطی که دسترسی شل دارد
این تسک را در یک نشست/ایجنت با ابزار پوسته (workspace/CLI) اجرا کنید. پرامپت شما درست است و همان‌جا قابل انجام است.

---

## ۳. آنچه برای هر بند گزارش لازم است (نقشهٔ شواهد)

این جدول را وقتی به محتوا دسترسی پیدا کردیم پر می‌کنیم — الان همه‌اش **تأییدنشده** است:

| بند درخواست شما | فایل/شاهد لازم |
|---|---|
| ۱. ساختار پروژه | خروجی درخت + `ls -la`؛ وجود `apps/`, `packages/` (monorepo؟) |
| ۲. تکنولوژی و نسخه‌ها | `package.json`, lockfileها، `.nvmrc`, `go.mod`/`requirements.txt`, `Dockerfile` |
| ۳. وضعیت Backend/Frontend/DB | `src/` یا `apps/api`, `apps/web`, `prisma/schema.prisma`, `migrations/`, `docker-compose.yml` |
| ۴. APIها و مسیرها | فایل‌های router/controller، `openapi.yaml`/Swagger، قراردادهای tRPC، `route.ts`ها |
| ۵. کاربران/احراز هویت/نقش‌ها | مدل‌های User/Role/Permission در اسکیما، middleware/auth، تنظیمات JWT/Session/OAuth |
| ۶. سفارش/پرداخت/زرین‌پال/لایسنس | `Order`, `Payment`, `License` در اسکیما؛ سرویس payment gateway؛ امضای لایسنس (کلید عمومی/خصوصی)؛ callback و verify |
| ۷. Reader/DRM/دستگاه/آفلاین | کد خواننده (وب/دسکتاپ/موبایل)، ماژول‌های device-binding، رمزنگاری فایل کتاب، لایهٔ offline/sync |
| ۸. وابستگی‌ها و پیکربندی | lockfile، `tsconfig`, `.eslintrc`, CI workflows، `docker-compose`, `.env.example` |
| ۹. تست‌ها | فهرست `*.test.ts`/`*.spec.ts`، `jest.config`, `vitest.config`, `playwright.config`, خروجی `vitest run --reporter=...` |
| ۱۰. امنیت و نقص‌ها | middlewareها، کنترل دسترسی مسیرها، اعتبارسنجی ورودی، rate limit، CORS، هدرها، مدیریت خطا |
| ۱۱. فایل‌های حساس | `.env*`, `*.pem`, `*.key`, `*.p12`, keystore، `serviceAccount*.json`، backup/dump، `.git/config` |

**برای بررسی عمیق‌تر، این فایل‌ها بیشترین ارزش را دارند:**
`package.json` (ریشه و همهٔ workspaceها) • `prisma/schema.prisma` (یا معادل SQL/Mongoose) • `docker-compose.yml` • `.env.example` • `next.config.*` / `vite.config.*` • فایل‌های router و auth middleware • سرویس زرین‌پال (request/verify/callback) • ماژول صدور لایسنس • ماژول reader و DRM • `playwright/vitest/jest` config • `.github/workflows/*` • `README.md` و هر `docs/`.

---

## ۴. فایل‌های حساس — قبل از اشتراک‌گذاری هر محتوایی

این‌ها را **نه** در گزارش و نه در چت/PR عمومی قرار ندهید:

- `.env`, `.env.local`, `.env.production` و هر فایل env واقعی (فقط **نام کلیدها** را به اشتراک بگذارید، نه مقدار)
- کلیدهای امضای لایسنس: `*.pem`, `*.key`, `*.p12`, `*.jks`, Android `keystore`, Apple cert/profile
- `serviceAccount*.json`, `credentials.json`, `.aws/credentials`, `gcs-key.json`
- `ZARINPAL_MERCHANT_ID` و `ZARINPAL_*_KEY` (نیمه‌محرمانه — افشای merchant ID و callback URL ریسک دارد)
- `JWT_SECRET`, `SESSION_SECRET`, `ENCRYPTION_KEY`, کلیدهای DRM، کلیدهای امضای توکن دستگاه
- رشتهٔ اتصال دیتابیس با رمز (`DATABASE_URL`), `REDIS_URL`
- کلیدهای OTP/SMS، ایمیل (SMTP)، درگاه پیامک
- `.git/config` اگر remote آن `user:token@...` دارد + تاریخچهٔ گیت که ممکن است سکرت کامیت‌شده داشته باشد (`git log -p` را بدون بررسی ندهید)
- دیتابیس dump، backup، `*.sqlite`, `*.db`، فایل خروجی CSV کاربران، لاگ‌های حاوی PII/توکن
- کوکی/سشن/توکن واقعی کاربران و هر داده شخصی

قبل از پیست‌کردن خروجی‌ها: مقادیر را با `***` جایگزین کنید و فقط **کلید** و **طول** مقدار را نگه دارید.

---

## ۵. وضعیت نهایی همهٔ بندهای درخواستی

هیچ‌کدام از بندهای ۱ تا ۱۱ قابل ارزیابی نبود. وضعیت صریح:

| بند | وضعیت |
|---|---|
| ۱. ساختار پروژه | تأییدنشده (بدون دسترسی) |
| ۲. تکنولوژی/نسخه‌ها | تأییدنشده |
| ۳. Backend/Frontend/DB | تأییدنشده |
| ۴. APIها | تأییدنشده |
| ۵. کاربران/احراز هویت/نقش‌ها | تأییدنشده |
| ۶. سفارش/پرداخت/زرین‌پال/لایسنس | تأییدنشده |
| ۷. Reader/DRM/دستگاه/Offline | تأییدنشده |
| ۸. وابستگی‌ها/پیکربندی | تأییدنشده |
| ۹. تست‌ها | تأییدنشده |
| ۱۰. امنیت/نقص‌ها | تأییدنشده |
| ۱۱. فایل‌های حساس | فهرست عمومی بالا ارائه شد؛ نمونه‌های واقعی پروژه تأییدنشده |

**مورد تأییدشدهٔ این نشست (تنها واقعیت):** پروژه با نام «مهدیار تراز» در GitHub عمومی نیست (۳ جست‌وجوی API با نتیجهٔ ۰) و ابزار جست‌وجوی وب در این نشست خطای ۴۰۴ می‌دهد.

---

اگر یکی از سه گزینهٔ بخش ۲ را فراهم کنید (لینک مخزن عمومی، یا خروجی درخت + `package.json` + اسکیما + `.env.example` با مقادیر حذف‌شده)، همان لحظه گزارش کامل ۱۱ بندی با ارجاع دقیق به مسیر فایل‌ها و تفکیک «موجود / ناقص / غایب / تأییدنشده» را ارائه می‌کنم. تا آن زمان، هر ادعایی دربارهٔ معماری یا امنیت این پروژه حدس خواهد بود و آن را نمی‌نویسم.