دقیقاً درست است. چون هر Stage فایل‌سیستم مستقل خودش را دارد و فقط چیزهایی که با `COPY --from` منتقل می‌کنی وارد Stage بعدی می‌شوند.

حالا یک مفهوم مهم دیگر را یاد بگیریم که مستقیماً در ساخت Image لاراول کاربرد دارد.

# **درس بعدی: Docker Build Arguments و Environment Variables**

این دو مفهوم در Dockerfile شبیه به هم به نظر می‌رسند، اما کاربرد متفاوتی دارند.

## **۱. تفاوت ARG و ENV**

### **ARG — Build-time Variable**

متغیری است که هنگام ساخت Image استفاده می‌شود.

مثلاً می‌خواهیم نسخه PHP را هنگام Build تعیین کنیم:

```d
ARG PHP_VERSION=8.3

FROM php:${PHP_VERSION}-fpm
```

ساخت Image:

```d
docker build \
  --build-arg PHP_VERSION=8.4 \
  -t financial-app .
```

در این مثال، مقدار `PHP_VERSION` هنگام Build برابر 8.4 می‌شود.

### **ENV — Runtime Environment Variable**

متغیری است که در محیط اجرای Container هم در دسترس خواهد بود.

```d
ENV APP_ENV=production
ENV APP_DEBUG=false
```

این متغیرها داخل Container قابل دسترسی هستند:

```bash
docker run --rm financial-app printenv APP_ENV
```

خروجی:

```
production
```

## **۲. مقایسه تخصصی**

|ویژگی|ARG|ENV|
|---|---|---|
|زمان استفاده|Build|Build و Runtime|
|مقدار پیش‌فرض|دارد|دارد|
|قابل تغییر هنگام Build|بله|با Build و تغییرات دیگر|
|در Container نهایی|لزوماً خیر|بله|
|مناسب رمز عبور|خیر|خیر|

نکته امنیتی: هیچ‌وقت رمز عبور، API Key یا اطلاعات حساس را با `ARG` یا `ENV` داخل Image قرار نده. این مقادیر ممکن است از طریق متادیتا یا تنظیمات Image قابل کشف باشند. برای اطلاعات حساس Build از BuildKit Secrets و برای زمان اجرا از Secret Management مناسب استفاده کن.

## **۳. کاربرد در پروژه Laravel**

فرض کن می‌خواهیم نسخه PHP را بدون تغییر Dockerfile عوض کنیم:

```d
ARG PHP_VERSION=8.3

FROM php:${PHP_VERSION}-fpm

ENV APP_ENV=production

WORKDIR /var/www/html
```

این ساختار دو هدف دارد:

- `ARG PHP_VERSION`: انتخاب نسخه PHP در زمان Build.
    
- `ENV APP_ENV`: تعیین محیط پیش‌فرض اجرای برنامه.
    

البته تنظیمات واقعی Laravel مثل `APP_KEY`، `DB_PASSWORD` و سایر اطلاعات محیطی باید از تنظیمات Runtime و فایل Environment تأمین شوند، نه اینکه داخل Image ثابت شوند.

## **تمرین کوتاه**

فرض کن در Dockerfile داریم:

```d
ARG NODE_VERSION=20
ENV APP_ENV=production
```

و Image را با این دستور می‌سازیم:

```bash
docker build --build-arg NODE_VERSION=22 -t test-app .
```

**دو سؤال:**

1. مقدار `NODE_VERSION` در زمان Build چقدر است؟
2. آیا `APP_ENV` داخل Container قابل دسترسی است؟

بعد از پاسخ، می‌ریم سراغ مفهوم مهم بعدی: `CMD` و `ENTRYPOINT`؛ یعنی اینکه Docker دقیقاً چطور برنامه اصلی Container رو اجرا می‌کنه.