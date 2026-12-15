هر دو پاسخ درست هستند. `NODE_VERSION` هنگام Build برابر 22 می‌شود و `APP_ENV` در Container قابل دسترسی است.

# **درس بعدی: CMD و ENTRYPOINT در Dockerfile**

این دو دستور مشخص می‌کنند وقتی یک Container اجرا می‌شود، چه برنامه‌ای داخل آن اجرا شود.

برای درک درست این دو، اول باید یک مفهوم را بشناسی:

**Container برای اجرای یک Process ساخته می‌شود.**

مثلاً:

- Container مربوط به PHP-FPM، پردازش PHP-FPM را اجرا می‌کند.
    
- Container مربوط به MySQL، پردازش MySQL Server را اجرا می‌کند.
    
- Container مربوط به Redis، پردازش Redis Server را اجرا می‌کند.
    

Docker معمولاً با متوقف‌شدن Process اصلی Container، آن را متوقف‌شده در نظر می‌گیرد.

## **۱. دستور CMD**

`CMD` دستور پیش‌فرضی است که هنگام اجرای Container استفاده می‌شود.

مثال:

```d
FROM alpine:3.20

CMD ["echo", "Hello Docker"]
```

ساخت Image:

```bash
docker build -t cmd-test .
```

اجرای Container:

```bash
docker run --rm cmd-test
```

خروجی:

```bash
Hello Docker
```

حالا فرض کن دستور دیگری به `docker run` بدهیم:

```bash
docker run --rm cmd-test echo "Hello Laravel"
```

خروجی:

```bash
Hello Laravel
```

چرا؟

چون دستوری که بعد از نام Image قرار می‌دهیم، دستور پیش‌فرض `CMD` را جایگزین می‌کند.

پس `CMD` یک Default Command است، نه یک دستور اجباری.

## **۲. دستور ENTRYPOINT**

`ENTRYPOINT` برنامه اصلی Container را مشخص می‌کند.

مثال:

```d
FROM alpine:3.20

ENTRYPOINT ["echo"]
```

ساخت و اجرا:

```bash
docker build -t entrypoint-test .

docker run --rm entrypoint-test "Hello Docker"
```

خروجی:

```
Hello Docker
```

اینجا `"Hello Docker"` به‌عنوان آرگومان به `echo` داده می‌شود.

یعنی Docker عملاً این دستور را اجرا می‌کند:

```d
echo "Hello Docker"
```

تفاوت مهم: آرگومان‌هایی که بعد از نام Image می‌دهیم، در حالت عادی `ENTRYPOINT` را جایگزین نمی‌کنند؛ به آن اضافه می‌شوند.

## **۳. ترکیب CMD و ENTRYPOINT**

این بخش مهم‌ترین قسمت درس است.

```d
FROM alpine:3.20

ENTRYPOINT ["echo"]

CMD ["Hello Docker"]
```

اگر اجرا کنیم:

```
docker run --rm entrypoint-test
```

خروجی:

```
Hello Docker
```

اما اگر اجرا کنیم:

```
docker run --rm entrypoint-test "Hello Laravel"
```

خروجی:

```
Hello Laravel
```

چرا؟

چون:

- `ENTRYPOINT` برنامه اصلی را تعیین می‌کند.
    
- `CMD` آرگومان پیش‌فرض آن برنامه را تعیین می‌کند.
    
- آرگومان‌های `docker run` می‌توانند مقدار پیش‌فرض `CMD` را جایگزین کنند.
    

**مدل ذهنی ترکیب این دو**

`ENTRYPOINT ["echo"]`

`CMD ["Hello Docker"]`

**دستور نهایی**  
`echo Hello Docker`

## **۴. تفاوت مهم: Exec Form و Shell Form**

احتمالاً متوجه شدی که دستورات را به شکل آرایه می‌نویسیم:

```
CMD ["php-fpm"]
```

به این می‌گویند Exec Form.

اما شکل دیگری هم وجود دارد:

```
CMD php-fpm
```

به این می‌گویند Shell Form.

تفاوت اصلی:

- Exec Form برنامه را مستقیماً اجرا می‌کند.
    
- Shell Form معمولاً از طریق Shell اجرا می‌شود؛ مثلاً `/bin/sh -c`.
    

در پروژه‌های واقعی، مخصوصاً برای PHP-FPM، Nginx و Queue Worker، معمولاً Exec Form انتخاب بهتری است؛ چون مدیریت Signalها و خاموش‌شدن صحیح Process اهمیت دارد.

مثلاً:

```
CMD ["php-fpm"]
```

این روش کمک می‌کند Process اصلی به‌درستی Signalهای Docker مثل `SIGTERM` را دریافت کند.

## **۵. کاربرد واقعی در Laravel**

فرض کن می‌خواهیم یک Container برای Queue Worker بسازیم.

می‌توانیم در Dockerfile بنویسیم:

```
CMD ["php", "artisan", "queue:work"]
```

حالا در Compose می‌توانیم همین Image را برای اجرای Worker استفاده کنیم.

حتی می‌توانیم دستور پیش‌فرض را تغییر دهیم:

```d
services:
  queue:
    build:
      context: .
      dockerfile: docker/php/Dockerfile
    command: ["php", "artisan", "queue:work"]
```

این یعنی یک Image مشترک PHP داریم، اما می‌توانیم Processهای متفاوتی با آن اجرا کنیم.

مثلاً:

|سرویس|Process|
|---|---|
|app|PHP-FPM|
|queue|`php artisan queue:work`|
|scheduler|`php artisan schedule:work`|

این یکی از دلایل مهم جداسازی سرویس‌ها در معماری Docker است.

## **تمرین ارزیابی**

فرض کن Dockerfile زیر را داریم:

```d
FROM alpine:3.20

ENTRYPOINT ["echo"]

CMD ["Hello Docker"]
```

اگر دستور زیر را اجرا کنیم:

```bash
docker run --rm test-app Laravel
```

**خروجی دقیق چیست و چرا؟**

بعد از پاسخت سراغ مفهوم بعدی یعنی `EXPOSE` و تفاوت آن با Port Mapping می‌رویم.