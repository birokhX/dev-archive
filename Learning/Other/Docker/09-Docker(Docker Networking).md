هر سه پاسخ درست هستند. اما پاسخ سوم نیاز به دقت بیشتری دارد: مسئله فقط احتمال افشای اطلاعات نیست؛ ما می‌خواهیم سطح دسترسی شبکه را محدود کنیم.

در معماری Production، اگر Laravel و MySQL روی یک شبکه داخلی Docker هستند، انتشار پورت MySQL روی Host معمولاً غیرضروری است. هر سرویس باید فقط به اندازه نیازش در معرض دسترسی باشد. این اصل را **Least Privilege** می‌نامند.

حالا وارد یکی از مهم‌ترین بخش‌های Docker می‌شویم؛ اگر Networking را درست نفهمی، در Compose و معماری چندسرویسی دائماً با خطاهای اتصال مواجه می‌شوی.

# **درس: Docker Networking**

## **۱. چرا Docker به Network نیاز دارد؟**

فرض کن پروژه Laravel ما چهار Container دارد:

- Nginx
    
- PHP-FPM
    
- MySQL
    
- Redis
    

این Containerها مستقل از یکدیگر اجرا می‌شوند. پس باید راهی برای ارتباط شبکه‌ای آن‌ها وجود داشته باشد.

مثلاً:

```
Browser
   |
   v
Nginx
   |
   v
PHP-FPM
   |
   +------> MySQL
   |
   +------> Redis
```

Docker Networking مسئول ایجاد این ارتباط‌ها، مدیریت آدرس‌دهی و جداسازی شبکه‌ای Containerها است.

## **۲. Network Namespace چیست؟**

در لینوکس، Namespace یکی از قابلیت‌های Kernel برای جداسازی منابع است.

Docker از Network Namespace استفاده می‌کند تا هر Container محیط شبکه مستقل خودش را داشته باشد.

هر Network Namespace می‌تواند موارد زیر را داشته باشد:

![[Screenshot From 2026-12-13 08-05-44.png]]

نکته: هر Container شبکه مستقل دارد، اما این به معنی قطع بودن ارتباط آن‌ها نیست. Docker می‌تواند آن‌ها را به یک Network مشترک متصل کند.

## **۳. انواع Network در Docker**

Docker چند Driver برای شبکه دارد. فعلاً سه مورد برای ما مهم هستند:

|Driver|کاربرد|
|---|---|
|`bridge`|ارتباط Containerها در یک شبکه روی یک Host|
|`host`|استفاده Container از Network Namespace میزبان|
|`none`|اجرای Container بدون شبکه معمولی|

### **A. Bridge Network**

این مهم‌ترین Network برای پروژه Laravel ماست.

وقتی Docker را روی Linux نصب می‌کنی، معمولاً یک Bridge پیش‌فرض به نام `bridge` ایجاد می‌شود.

برای مشاهده:

```
docker network ls
```

خروجی تقریباً به این شکل است:

```
NETWORK ID     NAME      DRIVER
xxxxxxxx       bridge    bridge
xxxxxxxx       host      host
xxxxxxxx       none      null
```

Bridge را می‌توان مثل یک سوئیچ مجازی در نظر گرفت که Containerها را به هم متصل می‌کند.

[2.5.3 虚拟网桥设备 Linux Bridge | 深入架构原理与实践](https://images.openai.com/static-rsc-4/doiAavLMFg8PJAbKmqS9fuTR0pMnoAzOLTX8gRJYHU__zVTPOu85RS7rYGe6ho7CiRKOFC4nYDUOCuN5O-ToLFQbNvIbYaIYEhU7MwRrhJwA7kU4l68NHzOrrXCAX8vXIcW09xTEjJZo9FR4TJ1avGSOQofWTO-3y8YTBreDMjM?purpose=inline)

[thebyte.com.cn](https://www.thebyte.com.cn/content/chapter1/bridge.html?utm_source=chatgpt.com)

در Linux، ساختار ارتباط تقریباً به این شکل است:

1. هر Container یک Network Interface مجازی دارد.
    
2. Docker با استفاده از یک جفت Virtual Ethernet Interface یا `veth pair` آن را به شبکه میزبان متصل می‌کند.
    
3. یک سمت این اتصال داخل Network Namespace کانتینر قرار می‌گیرد.
    
4. سمت دیگر به Bridge متصل می‌شود.
    
5. Bridge ترافیک را بین Containerهای متصل به خودش منتقل می‌کند.
    

در شبکه پیش‌فرض معمولاً Bridge میزبان `docker0` است.

برای بررسی:

```
ip addr show docker0
```

و:

```
ip route
```

نکته: `docker0` مربوط به Bridge پیش‌فرض است. وقتی شبکه Bridge اختصاصی بسازی، ممکن است Bridge جداگانه‌ای با نامی مانند `br-...` ایجاد شود.

### **B. تفاوت Default Bridge و User-defined Bridge**

اینجا یک تفاوت بسیار مهم وجود دارد.

Docker به‌صورت پیش‌فرض شبکه‌ای به نام `bridge` دارد. اما برای پروژه‌های واقعی بهتر است Network اختصاصی بسازی.

مثلاً:

```
docker network create financial-network
```

حالا دو Container ایجاد می‌کنیم:

```
docker run -d \
  --name app \
  --network financial-network \
  nginx:stable
```

```
docker run -d \
  --name database \
  --network financial-network \
  mysql:8.0
```

برای بررسی:

```
docker network inspect financial-network
```

در خروجی می‌توانی Containerهای متصل، IP آن‌ها و تنظیمات شبکه را ببینی.

**چرا User-defined Bridge بهتر است؟**

مهم‌ترین دلیل: DNS داخلی.

در User-defined Bridge، Docker به‌صورت خودکار برای Containerها DNS Resolution فراهم می‌کند.

یعنی Containerها می‌توانند با نام یکدیگر ارتباط برقرار کنند.

برای مثال:

```
app → database:3306
```

نیازی نیست IP دیتابیس را دستی پیدا کنی.

اما در Default Bridge، این قابلیت DNS مبتنی بر نام Container به‌صورت پیش‌فرض وجود ندارد و معمولاً به روش‌های دیگری نیاز داری.

این تفاوت در معماری Laravel بسیار مهم است.

## **۴. DNS داخلی Docker چگونه کار می‌کند؟**

فرض کن در Compose این سرویس‌ها را تعریف کرده‌ای:

```
services:
  app:
    image: nginx:stable

  mysql:
    image: mysql:8.0

  redis:
    image: redis:alpine
```

اگر این سرویس‌ها در یک Network مشترک باشند، می‌توانند با نام سرویس یکدیگر را پیدا کنند.

مثلاً از داخل PHP:

```
DB_HOST=mysql
DB_PORT=3306

REDIS_HOST=redis
REDIS_PORT=6379
```

و در تنظیمات Nginx:

```
fastcgi_pass app:9000;
```

البته این مثال فرض می‌کند سرویس `app` واقعاً PHP-FPM را روی پورت 9000 اجرا می‌کند.

### **یک اشتباه رایج**

بسیاری از افراد داخل Container لاراول می‌نویسند:

```
DB_HOST=127.0.0.1
```

اما دیتابیس در Container دیگری قرار دارد.

این اشتباه است.

چرا؟

چون `127.0.0.1` همیشه به خود محیط شبکه‌ای اشاره می‌کند که درخواست از آن ارسال شده است.

بنابراین:

**داخل PHP Container**

`127.0.0.1`

خود PHP Container

`mysql:3306`

MySQL Container از طریق DNS داخلی

پس در پروژه Docker شده Laravel:

```
DB_HOST=mysql
```

نه:

```
DB_HOST=localhost
```

## **۵. Host Network**

در حالت Host، Container از Network Namespace میزبان استفاده می‌کند.

مثلاً:

```
docker run -d \
  --network host \
  nginx:stable
```

در این حالت Nginx مستقیماً از Network میزبان استفاده می‌کند.

یعنی اگر Nginx روی پورت 80 گوش بدهد، روی همان پورت Host قرار می‌گیرد.

دیگر نیازی به این مدل Port Mapping نیست:

```
-p 8080:80
```

چون Container عملاً Network جداگانه‌ای ندارد.

**معایب و محدودیت‌ها:**

- جداسازی شبکه‌ای کمتری داری.
    
- احتمال تداخل پورت با برنامه‌های میزبان وجود دارد.
    
- مدیریت چند سرویس روی پورت‌های مشابه دشوارتر می‌شود.
    

برای پروژه Laravel فعلی ما، Bridge انتخاب مناسب‌تری است.

## **۶. None Network**

در این حالت Container به شبکه‌های معمول Docker متصل نیست.

```
docker run -d \
  --name isolated-container \
  --network none \
  alpine:3.20 \
  sleep infinity
```

بررسی:

```
docker exec isolated-container ip addr
```

معمولاً فقط Loopback Interface یعنی `lo` را مشاهده می‌کنی.

این حالت برای پردازش‌هایی که نباید ارتباط شبکه‌ای داشته باشند، کاربرد دارد.

## **۷. ارتباط بین Containerها در عمل**

حالا می‌خواهیم یک آزمایش واقعی انجام بدهیم.

هدف:

- ساخت یک Network اختصاصی
    
- ساخت دو Container
    
- برقراری ارتباط با نام Container
    
- مشاهده تفاوت IP و DNS
    

### **مرحله اول: ساخت Network**

```
docker network create learning-network
```

### **مرحله دوم: اجرای Container اول**

```
docker run -d \
  --name web \
  --network learning-network \
  nginx:stable
```

### **مرحله سوم: اجرای Container دوم**

```
docker run -d \
  --name client \
  --network learning-network \
  alpine:3.20 \
  sleep infinity
```

### **مرحله چهارم: نصب ابزار تست**

```
docker exec client apk add --no-cache curl
```

### **مرحله پنجم: تست ارتباط**

```
docker exec client curl http://web
```

باید HTML صفحه پیش‌فرض Nginx را ببینی.

چه اتفاقی افتاد؟

1. Container به نام `client` درخواست HTTP ارسال کرد.
    
2. Docker نام `web` را از طریق DNS داخلی به IP آن تبدیل کرد.
    
3. درخواست به پورت 80 کانتینر `web` رسید.
    
4. Nginx پاسخ HTTP را برگرداند.
    

بدون انتشار هیچ پورتی روی Host!

این نکته مهم است: ارتباط داخلی Containerها به `-p` نیاز ندارد.

### **مرحله ششم: مشاهده DNS**

```
docker exec client cat /etc/resolv.conf
```

در شبکه‌های User-defined Bridge معمولاً DNS داخلی Docker با آدرس زیر قابل مشاهده است:

```
nameserver 127.0.0.11
```

این DNS درخواست‌های نام‌گذاری سرویس‌ها را مدیریت می‌کند.

### **مرحله هفتم: پاک‌سازی**

```
docker rm -f web client

docker network rm learning-network
```

## **۸. Subnet و Gateway چیست؟**

برای طراحی شبکه‌های Docker باید این دو مفهوم را هم بشناسی.

**Subnet:** محدوده‌ای از IP Addressها که یک شبکه در اختیار دارد.

مثلاً:

```
172.25.0.0/16
```

**Gateway:** آدرسی که برای دسترسی به شبکه‌های دیگر از آن استفاده می‌شود.

در یک شبکه Bridge، معمولاً Bridge میزبان نقش Gateway را برای Containerها دارد.

می‌توانی هنگام ساخت Network، محدوده را مشخص کنی:

```
docker network create \
  --driver bridge \
  --subnet 172.25.0.0/16 \
  financial-network
```

سپس:

```
docker network inspect financial-network
```

نکته حرفه‌ای: برای محیط‌های واقعی، Subnetهای Docker را طوری انتخاب کن که با شبکه‌های VPN، شبکه شرکت یا شبکه‌های موجود روی Host تداخل نداشته باشند.

# **۹. معماری شبکه پیشنهادی برای Laravel**

حالا که مفاهیم را شناختی، ببینیم در پروژه واقعی چه طراحی‌ای منطقی است.

## **Financial Management**

**Host Network**

Browser → localhost:8080

**Nginx**

Port 8080:80

frontend-network

**Application Network**

**PHP-FPM**

9000

**Queue Worker**

Laravel CLI

**MySQL**

3306

**Redis**

6379

نمای ساده معماری است؛ در طراحی نهایی می‌توان شبکه‌های جداگانه برای لایه ورودی و داده ایجاد کرد.

در معماری حرفه‌ای‌تر می‌توانیم دو Network داشته باشیم:

- `frontend`: ارتباط Nginx با PHP-FPM
    
- `backend`: ارتباط PHP-FPM و Worker با MySQL و Redis
    

در این طراحی، Nginx به دیتابیس دسترسی ندارد و MySQL نیز از شبکه ورودی وب جداست.

این جداسازی باعث کاهش سطح دسترسی غیرضروری می‌شود.

## **۱۰. جمع‌بندی مفاهیم این درس**

|مفهوم|کاربرد|
|---|---|
|Network Namespace|جداسازی محیط شبکه Container|
|Bridge|اتصال چند Container در یک شبکه|
|veth pair|اتصال شبکه Container به Bridge|
|User-defined Bridge|شبکه اختصاصی با DNS داخلی|
|DNS `127.0.0.11`|شناسایی سرویس‌ها با نام|
|Host Network|استفاده از شبکه میزبان|
|None Network|حذف اتصال شبکه معمول|
|Subnet|محدوده IP شبکه|
|Gateway|مسیر خروج از شبکه|

## **تمرین ارزیابی**

این سه سؤال را جواب بده؛ کوتاه اما دقیق:

1. چرا در Laravel وقتی MySQL در Container جداگانه است، `DB_HOST=127.0.0.1` اشتباه است؟
    
2. تفاوت اصلی Default Bridge با User-defined Bridge چیست؟
    
3. اگر Nginx و PHP-FPM روی یک Network باشند، آیا برای ارتباط Nginx با PHP-FPM نیاز به `ports` داریم؟ چرا؟
    

بعد از این درس، وارد **Docker Volumes و Bind Mounts** می‌شویم؛ جایی که یاد می‌گیری اطلاعات دیتابیس و فایل‌های پروژه چطور خارج از چرخه عمر Container نگهداری می‌شوند.