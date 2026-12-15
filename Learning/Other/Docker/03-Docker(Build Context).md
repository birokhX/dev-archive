پاسخ‌هایت درست هستند. هر چهار مورد را به‌خوبی متوجه شده‌ای. فقط سؤال دوم را کمی دقیق‌تر کنیم:

**اگر Dockerfile را تغییر بدهی، Containerهای قبلی خودکار تغییر نمی‌کنند.**

چرا؟ چون Container قبلی از Image ساخته‌شده در زمان خودش استفاده می‌کند. تغییر فایل Dockerfile فقط دستورالعمل ساخت نسخه جدید Image را تغییر می‌دهد. باید مجدداً Build کنی و Container جدید ایجاد کنی تا تغییرات اعمال شوند.

یک نکته درباره پاسخ چهارم: MySQL از Registry دریافت می‌شود، اما این به معنی اختصاصی بودن Registry نیست؛ می‌توانی Image اختصاصی MySQL هم بسازی.

حالا می‌رویم سراغ یکی از مهم‌ترین مفاهیم Dockerfile.

# **درس بعدی: Build Context در Docker**

Phase 3 — Dockerfile

این مفهوم را خوب یاد بگیری؛ چون یکی از دلایل خطاهای رایج در Dockerfile و همچنین Buildهای کند و غیرضروری است.

## **۱. Build Context چیست؟**

به زبان ساده، Build Context مجموعه فایل‌ها و پوشه‌هایی است که هنگام ساخت Image در اختیار Docker قرار می‌گیرند.

فرض کن ساختار پروژه Laravel تو این است:

```
Financial-Management/
│
├── app/
├── bootstrap/
├── config/
├── database/
├── public/
├── resources/
├── routes/
├── storage/
│
├── docker/
│   └── php/
│       └── Dockerfile
│
├── composer.json
├── composer.lock
└── artisan
```

حالا دستور زیر را اجرا می‌کنی:

```
docker build -t financial-app .
```

نقطه `.` یعنی پوشه فعلی را به‌عنوان Build Context انتخاب کن.

در نتیجه Docker فایل‌های داخل پوشه `Financial-Management` را برای فرایند Build در دسترس قرار می‌دهد.

![[Screenshot From 2026-12-12 22-13-12.png]]
تمام این مسیرها در محدوده Build Context قرار دارند، مگر اینکه با .dockerignore مستثنا شوند.

## **۲. چرا Build Context اهمیت دارد؟**

سه دلیل اصلی:

**۱. دسترسی به فایل‌ها**

Docker فقط می‌تواند فایل‌هایی را که در Build Context قرار دارند، در دستوراتی مثل `COPY` و `ADD` استفاده کند.

مثلاً:

```
COPY composer.json composer.lock ./
```

این دستور فایل‌های Composer را از Build Context به Image منتقل می‌کند.

**۲. سرعت Build**

اگر تمام پروژه شامل فایل‌های غیرضروری باشد، Docker باید اطلاعات بیشتری را برای Build پردازش کند.

**۳. امنیت**

نباید فایل‌هایی مانند `.env`، کلیدهای خصوصی و اطلاعات حساس وارد Build Context و در نهایت Image شوند.

## **۳. فایل .dockerignore چیست؟**

این فایل مشخص می‌کند چه فایل‌هایی از Build Context حذف شوند.

در ریشه پروژه Laravel یک فایل با نام زیر می‌سازیم:

```
.dockerignore
```

محتوای پیشنهادی:

```
.git
.github

.env
.env.*
!.env.example

vendor/
node_modules/

storage/logs/*
storage/framework/cache/*
storage/framework/sessions/*
storage/framework/views/*

.idea/
.vscode/

.DS_Store
```

چند نکته مهم:

- `.env`: اطلاعات حساس را از Context خارج می‌کند.
    
- `vendor/`: وابستگی‌های نصب‌شده محلی را حذف می‌کند.
    
- `node_modules/`: وابستگی‌های Node را حذف می‌کند.
    
- `.git/`: اطلاعات Git را از Context خارج می‌کند.
    

این استثنا:

```
!.env.example
```

یعنی فایل `.env.example` را حتی با وجود الگوی قبلی دوباره مجاز کن.

نکته امنیتی: `.dockerignore` به‌تنهایی تضمین نمی‌کند که اطلاعات حساس وارد Image نشوند. باید مراقب `COPY`، Build Arguments و Build Secrets هم باشی.

## **۴. تفاوت Build Context و Dockerfile Location**

این دو را اشتباه نگیر.

فرض کن دستور زیر را اجرا کنی:

```
docker build -f docker/php/Dockerfile -t financial-app .
```

اجزای دستور:

|بخش|کاربرد|
|---|---|
|`docker build`|ساخت Image|
|`-f`|تعیین مسیر Dockerfile|
|`docker/php/Dockerfile`|محل Dockerfile|
|`-t`|تعیین نام و Tag Image|
|`financial-app`|نام Image|
|`.`|Build Context|

**نکته کلیدی:** محل Dockerfile لزوماً محل Build Context نیست.

حتی اگر Dockerfile داخل `docker/php` باشد، می‌توانی کل پروژه را Build Context قرار بدهی.

## **۵. تمرین عملی روی پروژه خودت**

به مسیر پروژه برو:

```
cd ~/Desktop/Laravel-Projects/Financial-Management
```

سپس اجرا کن:

```
pwd
```

برای بررسی ساختار:

```
ls -la
```

حالا یک Build آزمایشی انجام بده:

```
docker build -f docker/php/Dockerfile -t financial-app .
```

اگر هنوز Dockerfile را نساخته‌ای، فعلاً این دستور را اجرا نکن؛ صرفاً ساختار و مسیرها را بررسی کن.

## **۶. نکته حرفه‌ای**

در پروژه‌های Laravel معمولاً این الگو مناسب است:

```
Project Root = Build Context
Dockerfile = docker/php/Dockerfile
.dockerignore = Project Root/.dockerignore
```

به این ترتیب Dockerfile به فایل‌های اصلی پروژه مانند `composer.json` و `artisan` دسترسی دارد، بدون اینکه مجبور باشی Dockerfile را در ریشه پروژه قرار بدهی.

**تمرین ارزیابی:**

فرض کن Dockerfile در مسیر `docker/php/Dockerfile` قرار دارد و Build Context را `docker/php` انتخاب کرده‌ای.

آیا دستور زیر می‌تواند فایل `composer.json` واقع در ریشه پروژه را کپی کند؟

```
COPY composer.json ./
```

دلیل پاسخ را توضیح بده.

این نکته را درست درک کنی، یکی از مهم‌ترین مشکلات طراحی Dockerfile را حل کرده‌ای.

پاسخ:
خیر. Build Context باید در ریشه پروژه باشد که به تمام فایل ها دسترسی داشته باشد.