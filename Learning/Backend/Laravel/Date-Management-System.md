
هدف این است که در تمام بخش‌های پروژه، هر جا با تاریخ سروکار داریم، بتوانیم به‌صورت یکپارچه تاریخ را تبدیل، نمایش، پردازش و اعتبارسنجی کنیم.

مثلاً خروجی‌های مختلفی از یک تاریخ داشته باشیم:

نمونه خروجی‌های سیستم تاریخ

- تاریخ عددی `۱۴۰۵/۰۹/۱۶`
- تاریخ با ماه نوشتاری `۱۶ آذر ۱۴۰۵`
- ماه و سال` آذر ۱۴۰۵`
- تاریخ کوتاه `۱۴۰۵/۰۹/۱۶`
- تاریخ میلادی  `2026-12-07`
- تاریخ و ساعت `۱۶ آذر ۱۴۰۵، ساعت ۱۴:۳۰`

یک نکته معماری بسیار مهم:

تاریخ در دیتابیس میلادی ذخیره می‌شود، اما در رابط کاربری می‌تواند شمسی نمایش داده شود.

یعنی قرار نیست تمام دیتابیس را شمسی کنیم. این تصمیم باعث می‌شود مرتب‌سازی، فیلتر کردن، مقایسه تاریخ‌ها، ارتباط با APIها و پردازش‌های Laravel استاندارد باقی بمانند.

## ۱. انتخاب ابزار و تکنولوژی

برای Laravel 13 پیشنهاد من استفاده از کتابخانه زیر است:
`Morilog Jalali`

این کتابخانه قابلیت‌های زیر را دارد:

- تبدیل شمسی به میلادی و برعکس
    
- کار با تاریخ و ساعت
    
- فرمت‌بندی تاریخ
    
- محاسبه اختلاف تاریخ‌ها
    
- تشخیص سال کبیسه
    
- کار با Carbon
    
- پشتیبانی از تاریخ‌های شمسی و عملیات مربوط به آن‌ها

نسخه 3.5.0 آن منتشر شده و با Carbon 3 سازگار است.

نصب:
```bash
composer require morilog/jalali
```

اما یک تصمیم مهم معماری داریم:

ما مستقیماً در تمام پروژه از کلاس `Jalalian` استفاده نمی‌کنیم. یک لایه اختصاصی روی آن می‌سازیم تا اگر روزی کتابخانه را تغییر دادیم، مجبور نباشیم کل پروژه را تغییر دهیم.

## ۲. معماری سیستم تاریخ

ساختاری که پیشنهاد می‌کنم:

```Plain text
app/
├── Support/
│   └── Date/
│       ├── PersianDate.php
│       ├── DateFormatter.php
│       ├── DateParser.php
│       └── DateNormalizer.php
│
├── Enums/
│   └── DateFormat.php
│
└── ...
```

وظیفه هر کلاس:

|کلاس|مسئولیت|
|---|---|
|`PersianDate`|نقطه ورود اصلی سیستم تاریخ|
|`DateFormatter`|نمایش تاریخ در فرمت‌های مختلف|
|`DateParser`|تبدیل ورودی متنی به تاریخ معتبر|
|`DateNormalizer`|یکسان‌سازی اعداد و جداکننده‌ها|
|`DateFormat`|تعریف فرمت‌های استاندارد|
مثلاً در آینده بتوانیم بنویسیم:

```php
PersianDate::format($date, 'full');
PersianDate::format($date, 'month_year');
PersianDate::format($date, 'numeric');
```

یا:

```php
PersianDate::toGregorian('1405/09/16');
PersianDate::toJalali('2026-12-07');
```

این‌ها API پیشنهادی سیستم خودمان هستند، نه توابع آماده کتابخانه.
## ۳. قابلیت‌هایی که در نهایت پیاده‌سازی می‌کنیم

| قابلیت           | مثال                |
| ---------------- | ------------------- |
| تاریخ کامل       | ۱۶ آذر ۱۴۰۵         |
| تاریخ عددی       | ۱۴۰۵/۰۹/۱۶          |
| ماه و سال        | آذر ۱۴۰۵            |
| سال              | ۱۴۰۵                |
| ماه              | آذر                 |
| تاریخ و ساعت     | ۱۶ آذر ۱۴۰۵ - ۱۴:۳۰ |
| تاریخ نسبی       | ۲ ساعت پیش          |
| تبدیل به میلادی  | 2026-12-07          |
| تبدیل به شمسی    | ۱۴۰۵/۰۹/۱۶          |
| دریافت شروع ماه  | اولین روز ماه شمسی  |
| دریافت پایان ماه | آخرین روز ماه شمسی  |

همچنین ورودی‌های مختلف را پشتیبانی می‌کنیم:
```Plain text
1405/05/05
1405-05-05
1405-5-5
۱۴۰۵/۰۵/۰۵
2026-07-27
آذر 1405
آذرماه 1405
```
البته ورودی‌هایی مانند `آذر 1405` تاریخ کامل نیستند؛ باید به‌عنوان ماه و سال پردازش شوند، نه اینکه به‌اشتباه یک روز فرضی برایشان در نظر بگیریم.
## ۴. مراحل پیاده‌سازی

می‌خواهم این سیستم را مرحله‌ای بسازیم تا دلیل وجود هر کلاس و متد را یاد بگیری.

1. مرحله اول: نصب کتابخانه و شناخت اصول تاریخ
    
    - نصب Morilog
        
    - شناخت Carbon و Jalalian
        
    - شناخت تفاوت تاریخ ذخیره‌شده و تاریخ نمایشی
        
    - آزمایش تبدیل دوطرفه
        
    
2. مرحله دوم: ساخت DateNormalizer
    
    - تبدیل اعداد فارسی و عربی به انگلیسی
        
    - یکسان‌سازی `/` و `-`
        
    - پاک‌سازی ورودی
        
    - جلوگیری از ورودی‌های نامعتبر
        
    
3. مرحله سوم: ساخت DateParser
    
    - تشخیص فرمت ورودی
        
    - پردازش تاریخ عددی
        
    - پردازش ماه و سال نوشتاری
        
    - تبدیل ورودی به یک ساختار استاندارد
        
    
4. مرحله چهارم: ساخت DateFormatter
    
    - فرمت‌های مختلف نمایشی
        
    - نام ماه‌ها
        
    - نام روزهای هفته
        
    - تاریخ نسبی و تاریخ همراه ساعت
        
    
5. مرحله پنجم: ساخت PersianDate
    
    - ایجاد API یکپارچه
        
    - تبدیل شمسی و میلادی
        
    - اتصال Parser و Formatter
        
    - مدیریت ورودی‌های null و نامعتبر
        
    
6. مرحله ششم: اتصال به Laravel و Tixo
    
    - استفاده در Blade
        
    - استفاده در Livewire
        
    - نمایش تاریخ در Resourceهای API
        
    - اعتبارسنجی تاریخ شمسی
        
    - تست واحد و بررسی موارد مرزی

### یک نکته مهم درباره معماری تاریخ

سه مفهوم را از همین ابتدا از هم جدا کن:

1. Storage: تاریخ چگونه در دیتابیس ذخیره می‌شود؟
    
2. Conversion: تاریخ چگونه از شمسی به میلادی تبدیل می‌شود؟
    
3. Presentation: تاریخ چگونه به کاربر نمایش داده می‌شود؟
    

برای مثال:

```Plain text
Database:
2026-12-07 14:30:00

Conversion:
1405-09-16 14:30:00

Presentation:
۱۶ آذر ۱۴۰۵، ساعت ۱۴:۳۰
```

در مورد زمان نیز باید منطقه زمانی را مشخص کنیم. برای زمان‌های واقعی رویدادها، ذخیره‌سازی UTC و تبدیل به منطقه زمانی موردنظر هنگام نمایش، انتخاب مناسبی است. تاریخ‌های بدون ساعت نیز باید جداگانه مدیریت شوند.

`DateFormatter.php`
```php
<?php

  

declare(strict_types=1);

namespace App\Support\Date;

use App\Enums\DateFormat;
use Carbon\CarbonImmutable;
use DateTimeInterface;
use InvalidArgumentException;
use Morilog\Jalali\Jalalian;

final class DateFormatter

{
    public function __construct(private readonly DateParser $parser = new DateParser()) {}

    public function format(
        string|DateTimeInterface $date,
        DateFormat|string $format = DateFormat::FULL,
        bool $persianDigits = true,
        ?string $timezone = null
    ): string {
        $format = $format instanceof DateFormat ? $format : DateFormat::tryFrom($format);

        if (! $format) {
            throw new InvalidArgumentException('Unknown date format.');
        }

        $carbon = $this->parser->parse($date, $timezone);
        $jalali = Jalalian::fromDateTime($carbon);
        $pattern = match ($format) {
            DateFormat::FULL => '%d %B %Y',
            DateFormat::NUMERIC, DateFormat::SHORT => '%Y/%m/%d',
            DateFormat::MONTH_YEAR => '%B %Y',
            DateFormat::YEAR => '%Y',
            DateFormat::MONTH => '%B',
            DateFormat::DATETIME => '%d %B %Y، ساعت %H:%M',
        };

        $result = $jalali->format($pattern);

        return $persianDigits ? DateNormalizer::digitsToPersian($result) : $result;
    }
}
```

`DateNormalizer.php`
```php
<?php

declare(strict_types=1);

namespace App\Support\Date;

use InvalidArgumentException;

final class DateNormalizer
{
    private const DIGITS = [
        '۰' => '0', '۱' => '1', '۲' => '2', '۳' => '3', '۴' => '4',
        '۵' => '5', '۶' => '6', '۷' => '7', '۸' => '8', '۹' => '9',
        '٠' => '0', '١' => '1', '٢' => '2', '٣' => '3', '٤' => '4',
        '٥' => '5', '٦' => '6', '٧' => '7', '٨' => '8', '٩' => '9',
    ];
  
    public static function digitsToEnglish(string $value): string
    {
        return strtr($value, self::DIGITS);
    }

    public static function digitsToPersian(string $value): string
    {
        return strtr($value, [
            '0' => '۰', '1' => '۱', '2' => '۲', '3' => '۳', '4' => '۴',
            '5' => '۵', '6' => '۶', '7' => '۷', '8' => '۸', '9' => '۹',
        ]);
    }

    public static function normalize(string $value): string
    {
        $value = trim(self::digitsToEnglish($value));
        $value = str_replace(["\u{200C}", "\u{200E}", "\u{200F}", '٫'], ['', '', '', '.'], $value);
        $value = preg_replace('/[\x{066B}\x{066C}]/u', '', $value) ?? $value;
        $value = preg_replace('/\s+/u', ' ', $value) ?? $value;
        $value = str_replace(['.', '\\'], ['/', '/'], $value);
        $value = preg_replace('/\s*[-\/]\s*/u', '/', $value) ?? $value;

        if ($value === '') {
            throw new InvalidArgumentException('Date value cannot be empty.');
        }

        return $value;
    }

    public static function normalizeMonthName(string $month): string
    {
        $month = trim($month);
        $month = str_replace(['‌', ' '], '', $month);
        $month = preg_replace('/ماه$/u', '', $month) ?? $month;

        $aliases = [
            'فروردین' => 'فروردین', 'اردیبهشت' => 'اردیبهشت', 'خرداد' => 'خرداد',
            'تیر' => 'تیر', 'مرداد' => 'مرداد', 'شهریور' => 'شهریور',
            'مهر' => 'مهر', 'آبان' => 'آبان', 'ابان' => 'آبان',
            'آذر' => 'آذر', 'اذر' => 'آذر', 'دی' => 'دی',
            'بهمن' => 'بهمن', 'اسفند' => 'اسفند',
        ];

        if (! isset($aliases[$month])) {
            throw new InvalidArgumentException("Unknown Persian month: {$month}");
        }

        return $aliases[$month];
    }

    public static function monthNumber(string $month): int
    {
        $months = [
            'فروردین' => 1, 'اردیبهشت' => 2, 'خرداد' => 3, 'تیر' => 4,
            'مرداد' => 5, 'شهریور' => 6, 'مهر' => 7, 'آبان' => 8,
            'آذر' => 9, 'دی' => 10, 'بهمن' => 11, 'اسفند' => 12,
        ];

        return $months[self::normalizeMonthName($month)];
    }
}
```

`DateParser.php`
```php
<?php

declare(strict_types=1);

namespace App\Support\Date;

use Carbon\CarbonImmutable;
use DateTimeInterface;
use InvalidArgumentException;
use Morilog\Jalali\Jalalian;
use Throwable;

final class DateParser
{
    public function parse(string|DateTimeInterface $value, ?string $timezone = null): CarbonImmutable
    {
        if ($value instanceof DateTimeInterface) {
            return CarbonImmutable::instance($value)->setTimezone($timezone ?? config('app.timezone', 'UTC'));
        }

        $normalized = DateNormalizer::normalize($value);
        $timezone ??= config('app.timezone', 'UTC');
  
        // ISO Gregorian date: YYYY-MM-DD (or YYYY/MM/DD).
        if (preg_match('/^(\d{4})\/(\d{1,2})\/(\d{1,2})$/', $normalized, $m)) {
            $year = (int) $m[1];

            if ($year >= 1600) {
                return $this->gregorian($year, (int) $m[2], (int) $m[3], $timezone);
            }

            if ($year >= 1200 && $year <= 1599) {
                return $this->jalali((int) $m[1], (int) $m[2], (int) $m[3], $timezone);
            }
        }

        // Gregorian ISO datetime.
        if (preg_match('/^(\d{4})-(\d{2})-(\d{2})(?:[ T](\d{2}):(\d{2})(?::(\d{2}))?)?$/', trim($value), $m)) {
            return $this->gregorian(
                (int) $m[1], (int) $m[2], (int) $m[3], $timezone,
                (int) ($m[4] ?? 0), (int) ($m[5] ?? 0), (int) ($m[6] ?? 0)
            );
        }
  
        // Persian month name + year, with an optional day.
        if (preg_match('/^(.+?)\s+(\d{4})(?:\s+(\d{1,2}))?$/u', $normalized, $m)) {
            $month = DateNormalizer::monthNumber($m[1]);
            $day = isset($m[3]) ? (int) $m[3] : 1;
  
            return $this->jalali((int) $m[2], $month, $day, $timezone);
        }
        throw new InvalidArgumentException("Unsupported date format: {$value}");
    }

    public function parseMonthYear(string $value, ?string $timezone = null): CarbonImmutable
    {
        $normalized = DateNormalizer::normalize($value);

        if (! preg_match('/^(.+?)\s+(\d{4})$/u', $normalized, $m)) {
            throw new InvalidArgumentException('Month-year must look like «آذر ۱۴۰۵».');
        }
        return $this->jalali(
            (int) $m[2],
            DateNormalizer::monthNumber($m[1]),
            1,
            $timezone ?? config('app.timezone', 'UTC')
        );
    }

    private function jalali(int $year, int $month, int $day, string $timezone): CarbonImmutable
    {
        try {
            $jalalian = Jalalian::fromFormat('Y/m/d', sprintf('%04d/%02d/%02d', $year, $month, $day));
            return CarbonImmutable::instance($jalalian->toCarbon())->setTimezone($timezone);
        } catch (Throwable $e) {
            throw new InvalidArgumentException('Invalid Jalali date.', previous: $e);
        }
    }

    private function gregorian(
        int $year, int $month, int $day, string $timezone,
        int $hour = 0, int $minute = 0, int $second = 0
    ): CarbonImmutable {
        if (! checkdate($month, $day, $year) || $hour > 23 || $minute > 59 || $second > 59) {
            throw new InvalidArgumentException('Invalid Gregorian date or time.');
        }

        return CarbonImmutable::create($year, $month, $day, $hour, $minute, $second, $timezone);
    }
}
```

`PersianDate.php`
```php
<?php

  

declare(strict_types=1);

  

namespace App\Support\Date;

use App\Enums\DateFormat;
use Carbon\CarbonImmutable;
use DateTimeInterface;
use InvalidArgumentException;
use Morilog\Jalali\Jalalian;

final class PersianDate
{
    private static function parser(): DateParser
    {
        return new DateParser();
    }

    private static function formatter(): DateFormatter
    {
        return new DateFormatter(self::parser());
    }

    public static function parse(string|DateTimeInterface $value, ?string $timezone = null): CarbonImmutable
    {
        return self::parser()->parse($value, $timezone);
    }

    public static function toGregorian(string|DateTimeInterface $value, ?string $timezone = null): CarbonImmutable
    {
        return self::parse($value, $timezone);
    }

    public static function toJalali(string|DateTimeInterface $value, ?string $timezone = null): Jalalian
    {
        return Jalalian::fromCarbon(self::parse($value, $timezone));
    }

    public static function format(
        string|DateTimeInterface $value,
        DateFormat|string $format = DateFormat::FULL,
        bool $persianDigits = true,
        ?string $timezone = null
    ): string {
        return self::formatter()->format($value, $format, $persianDigits, $timezone);
    }

    public static function parseMonthYear(string $value, ?string $timezone = null): CarbonImmutable
    {
        return self::parser()->parseMonthYear($value, $timezone);
    }
  
    public static function isValid(string $value, ?string $timezone = null): bool
    {
        try {
            self::parse($value, $timezone);
            return true;
        } catch (InvalidArgumentException) {
            return false;
        }
    }

    public static function now(?string $timezone = null): CarbonImmutable
    {
        return CarbonImmutable::now($timezone ?? config('app.timezone', 'UTC'));
    }

    public static function startOfJalaliMonth(string|DateTimeInterface $value): CarbonImmutable
    {
        $jalali = self::toJalali($value);
        return CarbonImmutable::instance($jalali->getFirstDayOfMonth()->toCarbon());
    }
  
    public static function endOfJalaliMonth(string|DateTimeInterface $value): CarbonImmutable
    {
        $jalali = self::toJalali($value);
        return CarbonImmutable::instance($jalali->getEndDayOfMonth()->toCarbon());
    }
}
```


مدل و استفاده 
```php
protected function createdAtJalaliDate(): Attribute
{
    return Attribute::make(
        get: fn () => $this->created_at
            ? PersianDate::format($this->created_at, 'numeric')
            : null,
    );
}

protected function createdAtJalaliMonthYear(): Attribute
{
    return Attribute::make(
        get: fn () => $this->created_at
            ? PersianDate::format($this->created_at, 'month_year')
            : null,
    );
}

protected function createdAtJalaliDatetime(): Attribute
{
    return Attribute::make(
        get: fn () => $this->created_at
            ? PersianDate::format($this->created_at, 'datetime')
            : null,
    );
}

protected function createdAtJalali(): Attribute
{
    return Attribute::make(
        get: fn () => $this->created_at
            ? PersianDate::format($this->created_at, 'full')
            : null,
    );
}```
