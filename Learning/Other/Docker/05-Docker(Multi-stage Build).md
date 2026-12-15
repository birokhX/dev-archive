پاسخت از نظر کلی درسته؛ فقط یک نکته مهم رو دقیق‌تر کنیم:

وقتی `COPY . .` اجرا می‌شه، Docker محتوای فایل‌های Build Context رو بررسی می‌کنه. با تغییر حتی یک فایل Blade، خروجی این دستور تغییر می‌کنه؛ بنابراین Cache این لایه معتبر نیست و دستورات بعد از آن، از جمله `RUN composer install`، دوباره اجرا می‌شن.

**اصل مهم:** ترتیب دستورات در Dockerfile مستقیماً روی سرعت Build تأثیر می‌ذاره.

# **درس بعدی: Multi-stage Build**

یکی از مهم‌ترین قابلیت‌های Docker برای ساخت Imageهای حرفه‌ای و Production-ready.

## **۱. مشکل اصلی چیست؟**

فرض کن می‌خوایم برای پروژه Laravel یک PHP Image بسازیم.

برای آماده‌سازی پروژه ممکنه به این ابزارها نیاز داشته باشیم:

- Composer برای نصب وابستگی‌های PHP
    
- GCC و ابزارهای کامپایل برای ساخت Extensionها
    
- ابزارهای سیستمی مثل `git` و `unzip`
    
- PHP-FPM برای اجرای برنامه

اما سؤال مهم:

آیا واقعاً تمام این ابزارها باید داخل Image نهایی Production باقی بمونن؟

**خیر.**

مثلاً Composer برای نصب پکیج‌ها استفاده می‌شه؛ ولی سرور Production معمولاً فقط به فایل‌های نهایی پروژه و وابستگی‌های نصب‌شده نیاز داره.

وجود ابزارهای اضافی باعث می‌شه:

- حجم Image بیشتر بشه.
    
- سطح حمله امنیتی افزایش پیدا کنه.
    
- نگهداری Image دشوارتر بشه.

## **۲. Multi-stage Build چیست؟**

یعنی در یک Dockerfile چند مرحله (Stage) تعریف کنیم و خروجی یک مرحله رو به مرحله بعد انتقال بدیم.

![[Dockerizing a C++ Application (with Multi-Stage Builds) _ by aishwary kantode _ Mar, 2026 _ Medium.jpg]]


**مثلاً:**
![[Screenshot From 2026-12-13 03-21-35.png]]
## **۳. اولین مثال عملی**

این Dockerfile دو Stage دارد:

```d
# Stage 1
FROM alpine:3.20 AS builder

WORKDIR /app

RUN echo "Building application..." > build.txt


# Stage 2
FROM alpine:3.20 AS production

WORKDIR /app

COPY --from=builder /app/build.txt .

CMD ["cat", "build.txt"]
```

حالا خط‌به‌خط:

**۱. تعریف Stage اول**

```d
FROM alpine:3.20 AS builder
```

یک Stage با نام `builder` ایجاد می‌کنیم.

**۲. آماده‌سازی محیط**

```d
WORKDIR /app
RUN echo "Building application..." > build.txt
```

فایل `build.txt` داخل فایل‌سیستم همین Stage ساخته می‌شه.

**۳. تعریف Stage دوم**

```d
FROM alpine:3.20 AS production
```

اینجا یک محیط جدید و مستقل ایجاد می‌شه. فایل‌های Stage قبلی به‌صورت خودکار وارد این محیط نمی‌شن.

**۴. انتقال خروجی**

```d
COPY --from=builder /app/build.txt .
```

این خط فایل ساخته‌شده در Stage اول رو به Stage دوم منتقل می‌کنه.

نکته کلیدی: `--from=builder` یعنی فایل رو از Stage با نام `builder` بردار، نه از سیستم‌عامل میزبان.

## **۴. اجرای آزمایش**

در یک پوشه آزمایشی، فایلی به نام `Dockerfile` بساز و کد بالا رو داخلش قرار بده.

سپس:

```bash
docker build -t multi-stage-test .
```

اجرا:

```bash
docker run --rm multi-stage-test
```

خروجی:

```text
Building application...
```

برای بررسی Image:

```bash
docker image ls multi-stage-test
```

## **۵. یک نکته حرفه‌ای**

در Dockerfile می‌تونی چندین Stage داشته باشی:

```d
FROM ... AS dependencies
FROM ... AS builder
FROM ... AS production
```

حتی می‌تونی مستقیماً یک Stage خاص رو Build کنی:

```bash
docker build --target builder -t my-builder .
```

این قابلیت در پروژه‌های بزرگ برای تفکیک محیط توسعه، تست و Production کاربرد زیادی داره.

## **سؤال ارزیابی**

فرض کن Composer و تمام ابزارهای Build رو در Stage اول نصب کردی و فقط پوشه `vendor` رو به Stage نهایی منتقل کردی.

**آیا Composer در Image نهایی وجود خواهد داشت؟ چرا؟**

فعلاً همین مفهوم رو کامل درک کن؛ بعد از پاسخت می‌ریم سراغ کاربرد Multi-stage در Dockerfile واقعی Laravel.
 **پاسخ:**
 اگر تنها vendor، را بخواهیم انتقال بدیم composer انتقال نمی یابد