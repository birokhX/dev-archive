درست است. پاسخ کاملاً صحیح است.

دلیل فنی: دستور `COPY` فقط به فایل‌های داخل Build Context دسترسی دارد؛ حتی اگر مسیر نسبی به فایل موردنظر خارج از آن اشاره کند، Docker اجازه دسترسی نمی‌دهد.

# **درس بعدی: Docker Image Layers و Build Cache**

Phase 3 — Dockerfile

این دو مفهوم از مهم‌ترین مباحث Docker هستند. اگر درست درکشان کنی، می‌توانی Imageهای سبک‌تر و Buildهای سریع‌تری بسازی.

## **۱. Image Layer چیست؟**

هر Image از مجموعه‌ای از لایه‌ها (Layers) تشکیل شده است.

هر Layer نتیجه تغییراتی است که در جریان ساخت Image ایجاد می‌شوند.

مثلاً:

```
FROM php:8.4-fpm

RUN apt-get update

RUN apt-get install -y git unzip

WORKDIR /var/www/html

COPY . .

RUN docker-php-ext-install pdo_mysql
```

نمای ساده لایه‌ها:

## **ساختار مفهومی Image**

![[Screenshot From 2026-12-13 00-13-56.png]]

نکته تخصصی: دستوراتی مثل `RUN` و `COPY` معمولاً Layer جدید ایجاد می‌کنند. اما دستوراتی مانند `WORKDIR` مستقیماً Layer ذخیره‌سازی جدید ایجاد نمی‌کنند؛ در Build متادیتای Image را تغییر می‌دهند.

## **۲. چرا Layerها مهم هستند؟**

فرض کن Image پروژه Laravel تو ۸۰۰ مگابایت حجم دارد.

اگر هر بار که یک خط کد PHP را تغییر می‌دهی مجبور باشی تمام مراحل نصب PHP و Composer را دوباره اجرا کنی، زمان Build بسیار زیاد می‌شود.

Docker برای حل این مشکل از Build Cache استفاده می‌کند.

## **۳. Build Cache چیست؟**

Docker نتایج مراحل قبلی Build را ذخیره می‌کند تا در Buildهای بعدی، در صورت معتبر بودن Cache، همان نتایج را مجدداً استفاده کند.

مثلاً:

```
FROM php:8.4-fpm

RUN apt-get update && apt-get install -y git unzip

COPY composer.json composer.lock ./

RUN composer install --no-interaction

COPY . .
```

فرض کن فقط یک فایل در `app/Services` را تغییر بدهی.

چه اتفاقی می‌افتد؟

- Image پایه تغییر نکرده است.
    
- نصب Git و Unzip تغییر نکرده است.
    
- فایل‌های Composer تغییر نکرده‌اند.
    
- بنابراین مراحل قبلی می‌توانند از Cache استفاده کنند.
    
- اما مرحله `COPY . .` باید مجدداً اجرا شود.
    

این یعنی Docker مجبور نیست تمام مراحل را از ابتدا اجرا کند.

## **۴. یک اشتباه رایج در Dockerfile**

این ساختار را ببین:

```
COPY . .

RUN composer install
```

در این حالت با تغییر هر فایل پروژه، دستور `composer install` ممکن است دوباره اجرا شود.

روش بهتر:

```
COPY composer.json composer.lock ./

RUN composer install

COPY . .
```

چرا؟

چون وابستگی‌های Composer معمولاً فقط با تغییر `composer.json` یا `composer.lock` تغییر می‌کنند، نه با تغییر هر فایل PHP.

Best Practice

ابتدا فایل‌های وابستگی را کپی کن، سپس وابستگی‌ها را نصب کن و در نهایت سورس پروژه را وارد Image کن.

البته این مثال یک الگوی اولیه است؛ در پروژه واقعی باید نحوه مدیریت `vendor`، اسکریپت‌های Composer و Autoload را هم در نظر بگیریم.

## **۵. تفاوت Layer و Container Writable Layer**

یک نکته بسیار مهم:

Image Layerها تغییرناپذیر هستند.

وقتی Container ایجاد می‌کنی، Docker یک Writable Layer روی Image قرار می‌دهد.

```
Container
│
├── Writable Layer
│
├── Image Layer 3
├── Image Layer 2
└── Image Layer 1
```

اگر داخل Container فایلی ایجاد یا تغییر بدهی، معمولاً تغییر در Writable Layer ثبت می‌شود، نه در Image اصلی.

به همین دلیل حذف Container باعث از بین رفتن تغییرات ذخیره‌شده فقط در Writable Layer می‌شود.

این موضوع را در درس Filesystem عمیق‌تر بررسی خواهیم کرد.

## **۶. تمرین عملی**

یک Dockerfile آزمایشی در مسیر پروژه بساز:

```
FROM alpine:3.20

RUN echo "Installing dependencies"

RUN echo "Preparing application"

COPY test.txt /app/test.txt
```

یک فایل `test.txt` هم در ریشه پروژه ایجاد کن.

سپس Build کن:

```
docker build -t layer-test .
```

دوباره بدون تغییر هیچ فایلی اجرا کن:

```
docker build -t layer-test .
```

این بار باید ببینی Docker بعضی مراحل را با پیام `CACHED` رد می‌کند.

حالا محتوای `test.txt` را تغییر بده و مجدداً Build کن.

بررسی کن کدام مراحل Cache خود را از دست می‌دهند.

برای پاک‌سازی:

```
docker image rm layer-test
```

## **۷. ارزیابی**

فقط به این سؤال پاسخ بده:

فرض کن در Dockerfile این ترتیب را داریم:

```
COPY . .

RUN composer install
```

اگر فقط یک فایل Blade را تغییر بدهی، چرا ممکن است Composer دوباره اجرا شود؟

و چرا جابه‌جایی ترتیب دستورات می‌تواند زمان Build پروژه Laravel را به‌شدت کاهش دهد؟

بعد از پاسخ، وارد مفهوم مهم بعدی یعنی `Multi-stage Build` می‌شویم.

**پاسخ:‌**
چون Image لایه بندی هست و اگر لایه بالا تغییر کنه لایه های بعدی هم همه اجرا میشوند.