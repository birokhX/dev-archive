عالی. خبر خوب این است که **لپ‌تاپ ASUS Vivobook X1502ZA تو مستقیماً از محدودیت شارژ باتری در سطح کرنل لینوکس پشتیبانی می‌کند.**

حتی بهتر از آن، نیازی به نصب MyASUS یا ابزار جانبی نداریم.

این خروجی مهم‌ترین مدرک است:

```bash
/sys/class/power_supply/BAT0/charge_control_end_threshold
100
```

یعنی سیستم‌عامل می‌تواند سقف شارژ باتری را کنترل کند و در حال حاضر این سقف روی ۱۰۰٪ است.

## **مرحله اول: تنظیم محدودیت روی ۸۰٪**

این دستور را اجرا کن:

```bash
echo 80 | sudo tee /sys/class/power_supply/BAT0/charge_control_end_threshold
```

حالا مقدار را بررسی کن:

```bash
cat /sys/class/power_supply/BAT0/charge_control_end_threshold
```

باید خروجی زیر را ببینی:

```bash
80
```

## **مرحله دوم: دائمی‌کردن تنظیمات**

این تنظیم فعلاً موقتی است و ممکن است بعد از Restart به ۱۰۰٪ برگردد.

بعد از اینکه مرحله اول موفق شد، آن را با یک سرویس Systemd دائمی می‌کنیم تا در هر بار روشن‌شدن Ubuntu محدودیت ۸۰٪ اعمال شود.

**توصیه من:** برای استفاده روزمره و اتصال طولانی به برق، ۸۰٪ انتخاب مناسبی است. اگر قرار است بیرون بروی و به شارژر دسترسی نداری، موقتاً آن را روی ۱۰۰٪ بگذار.

فعلاً دستور مرحله اول را اجرا کن و خروجی را بفرست تا سراغ دائمی‌سازی برویم.


محدودیت شارژ لپ‌تاپت با موفقیت روی ۸۰٪ تنظیم شد.

یعنی حالا کنترلر باتری سقف شارژ را ۸۰٪ در نظر می‌گیرد و وقتی باتری به این حد برسد، شارژ را متوقف می‌کند.

حالا باید این تنظیم را دائمی کنیم تا بعد از خاموش و روشن کردن لپ‌تاپ هم باقی بماند.

## **مرحله دوم: ساخت سرویس Systemd**

این دستور را اجرا کن:

```bash
sudo nano /etc/systemd/system/battery-charge-limit.service
```

محتوای زیر را داخل فایل قرار بده:

```text
[Unit]
Description=ASUS Battery Charge Limit
After=systemd-udev-settle.service

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'echo 80 > /sys/class/power_supply/BAT0/charge_control_end_threshold'
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

ذخیره کن و خارج شو (`Ctrl + O`، سپس `Enter` و `Ctrl + X`).

حالا سرویس را فعال کن:

```bash
sudo systemctl daemon-reload

sudo systemctl enable --now battery-charge-limit.service
```

### **مرحله سوم: آزمایش**

وضعیت سرویس:

```bash
systemctl status battery-charge-limit.service
```

مقدار محدودیت:

```bash
cat /sys/class/power_supply/BAT0/charge_control_end_threshold
```

باید `80` باشد.

**آزمایش نهایی:** لپ‌تاپ را Restart کن و دوباره دستور آخر را اجرا کن. اگر خروجی ۸۰ بود، تنظیمات دائمی شده‌اند.

از این به بعد می‌توانی بدون نگرانی از شارژ دائمی ۱۰۰٪، لپ‌تاپ را هنگام کار به برق متصل نگه داری. البته کنترل دما همچنان اهمیت دارد.