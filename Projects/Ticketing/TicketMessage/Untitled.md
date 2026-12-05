برای Tixo، جدول `ticket_messages` باید طوری طراحی شود که هم پیام مشتری، هم پاسخ پشتیبان، هم پاسخ مدیر و هم یادداشت داخلی را پوشش دهد.

با توجه به اینکه سه جدول حساب مستقل داری (`users`، `admins` و `support_agents`)، مهم‌ترین تصمیم در این جدول، طراحی نویسنده پیام یا Message Author است.

پیشنهاد من این است که از رابطه Polymorphic استفاده کنی.

# ۱. فیلدهای پیشنهادی TicketMessage

|فیلد|نوع|کاربرد|
|---|---|---|
|`id`|bigint|شناسه پیام|
|`ticket_id`|foreignId|تیکت مربوطه|
|`author_type`|string|نوع نویسنده|
|`author_id`|unsignedBigInteger|شناسه نویسنده|
|`body`|text|محتوای پیام|
|`visibility`|string|عمومی یا داخلی|
|`created_at`|timestamp|زمان ارسال|
|`updated_at`|timestamp|زمان ویرایش|

به نظرم برای نسخه اول همین فیلدها کافی هستند.

اما هرکدام دلیل مشخصی دارند.

## ۲. بررسی فیلدهای مهم

### ticket_id

```php
$table->foreignId('ticket_id')
    ->constrained('tickets')
    ->cascadeOnDelete();
```

هر پیام متعلق به یک تیکت است.

رابطه:

```
Ticket
  ├── Message 1
  ├── Message 2
  ├── Message 3
  └── Message 4
```

اگر سیاست سیستم نگهداری دائمی تاریخچه باشد، حذف فیزیکی تیکت را هم باید محدود کنی؛ بنابراین `cascadeOnDelete` را فقط زمانی انتخاب کن که حذف فیزیکی تیکت واقعاً مجاز باشد. برای Tixo من `restrictOnDelete` را ترجیح می‌دهم.

### author_type و author_id

این دو فیلد مهم‌ترین قسمت طراحی هستند.

فرض کن سه نفر پیام ارسال می‌کنند:

```
Customer:
author_type = user
author_id   = 12

Support Agent:
author_type = support_agent
author_id   = 4

Admin:
author_type = admin
author_id   = 1
```

چون سه جدول حساب جدا داری، نمی‌توانی یک Foreign Key معمولی به هر سه جدول داشته باشی.

با Polymorphic این مشکل حل می‌شود.

### body

```
$table->text('body');
```

متن پیام در این فیلد ذخیره می‌شود.

برای پیام اولیه تیکت نیز همین فیلد استفاده می‌شود؛ یعنی توضیحات اولیه مشتری اولین پیام تیکت خواهد بود.

### visibility

دو حالت اصلی داریم:

- `public`: پیام برای مشتری و کارکنان مجاز قابل مشاهده است.
    
- `internal`: فقط کارکنان مجاز پشتیبانی و مدیر می‌توانند مشاهده کنند.
    

مثلاً:

پیام مشتری

Public

من نمی‌توانم وارد حساب کاربری خودم شوم.

یادداشت پشتیبان

Internal

احتمالاً مشکل از تنظیمات احراز هویت است. ابتدا لاگ‌ها بررسی شود.

توجه کن `internal` نوع نویسنده نیست؛ نوع دسترسی به پیام است. این دو مفهوم را از هم جدا نگه دار.

# ۳. Migration پیشنهادی من

برای پروژه تو این ساختار را پیشنهاد می‌کنم:

```php

<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('ticket_messages', function (Blueprint $table) {
            $table->id();

            // Ticket Relation
            $table->foreignId('ticket_id')
                ->constrained('tickets')
                ->restrictOnDelete();

            // Message Author (Polymorphic)
            $table->morphs('author');

            // Message Content
            $table->text('body');

            // Message Visibility
            $table->string('visibility', 20)->default('public');

            $table->timestamps();

            // Indexes
            $table->index(['ticket_id', 'created_at']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('ticket_messages');
    }
};
```

چند نکته درباره این Migration:

- `morphs('author')` خودش Index مربوط به `author_type` و `author_id` را ایجاد می‌کند.
    
- `restrictOnDelete` مانع حذف تیکتی می‌شود که پیام دارد.
    
- `body` در نسخه اول اجباری است؛ اگر بعداً پیام صرفاً شامل فایل پیوست هم مجاز باشد، می‌توانی آن را nullable کنی.
    
- Index ترکیبی `ticket_id` و `created_at` برای دریافت پیام‌های یک تیکت به ترتیب زمانی مفید است.
    

# ۴. ساخت Model

`TicketMessage.php`

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class TicketMessage extends Model
{
    protected $fillable = [
        'ticket_id',
        'body',
        'visibility',
    ];

    public function ticket(): BelongsTo
    {
        return $this->belongsTo(Ticket::class);
    }

    public function author(): MorphTo
    {
        return $this->morphTo();
    }
}
```

در مدل‌های `User`، `Admin` و `SupportAgent`:

```php
public function ticketMessages(): MorphMany
{
    return $this->morphMany(TicketMessage::class, 'author');
}
```

فراموش نکن `MorphMany` را Import کنی.

همچنین پیشنهاد می‌کنم در `AppServiceProvider` از Morph Map استفاده کنی:

```php
use Illuminate\Database\Eloquent\Relations\Relation;

Relation::enforceMorphMap([
    'user' => User::class,
    'admin' => Admin::class,
    'support_agent' => SupportAgent::class,
]);
```

با این کار به‌جای ذخیره نام کامل کلاس PHP در دیتابیس، مقادیر کوتاه و ثابت ذخیره می‌شوند.

# ۵. چه فیلدهایی را فعلاً اضافه نکنیم؟

|فیلد|چرا فعلاً نیاز نداریم؟|
|---|---|
|`is_read`|خوانده‌شدن پیام برای هر گیرنده ممکن است متفاوت باشد؛ باید طراحی جداگانه داشته باشد.|
|`edited_at`|ویرایش پیام را فعلاً در MVP پیاده‌سازی نمی‌کنیم.|
|`deleted_at`|پیام‌ها باید سابقه پایدار داشته باشند.|
|`reply_to_id`|پاسخ زنجیره‌ای به پیام‌ها فعلاً نیاز اصلی نیست.|
|`sender_role`|نقش نویسنده از `author_type` مشخص می‌شود.|

اگر بعداً قابلیت Read Receipt اضافه کردی، بهتر است جدول مستقلی مثل `ticket_message_reads` طراحی کنی.

# ۶. یک نکته امنیتی بسیار مهم

در سیستم تو `visibility = internal` فقط یک مقدار دیتابیس نیست؛ یک مرز امنیتی است.

مثلاً در صفحه مشتری نباید صرفاً تمام پیام‌های تیکت را دریافت کنی:

```
$ticket->messages;
```

بلکه باید پیام‌های عمومی را فیلتر کنی:

```
$ticket->messages()
    ->where('visibility', 'public')
    ->with('author')
    ->oldest()
    ->get();
```

حتی Queryهای جزئیات تیکت، API، اعلان‌ها و فایل‌های پیوست هم باید این محدودیت را رعایت کنند.

## تصمیم نهایی من

برای نسخه اول Tixo همین ۷ فیلد کافی هستند:

- `id`
    
- `ticket_id`
    
- `author_type`
    
- `author_id`
    
- `body`
    
- `visibility`
    
- `created_at`
    
- `updated_at`
    

(در واقع ۸ ستون با احتساب دو Timestamp.)

قدم بعدی منطقی: پیاده‌سازی `TicketAttachment` است تا بتوانیم چند فایل را به هر پیام متصل کنیم؛ بدون اینکه ساختار پیام‌ها پیچیده شود.

بله، برای `visibility` بهتر است یک PHP Backed Enum مستقل تعریف کنی؛ دقیقاً مثل `TicketStatus` و `TicketPriority`.

چون `visibility` منطق دامنه‌ای مستقلی دارد و ممکن است در بخش‌های مختلف پروژه (Action، Policy، Query و Livewire) استفاده شود.

### ۱. ساخت Enum

مسیر پیشنهادی:

`app/Enums/Tickets/TicketMessageVisibility.php`

```php
<?php

namespace App\Enums\Tickets;

enum TicketMessageVisibility: string
{
    case PUBLIC = 'public';
    case INTERNAL = 'internal';
}
```

### ۲. استفاده در Migration

```php
$table->string('visibility', 20)
    ->default('public');
```

پیشنهادم این است که از `string` در دیتابیس استفاده کنی و محدودیت مقادیر را در سطح برنامه با Enum مدیریت کنی.

### ۳. تعریف Cast در مدل

```php
use App\Enums\Tickets\TicketMessageVisibility;

protected function casts(): array
{
    return [
        'visibility' => TicketMessageVisibility::class,
    ];
}
```

حالا می‌توانی به شکل زیر استفاده کنی:

```php
$message->visibility = TicketMessageVisibility::PUBLIC;

if ($message->visibility === TicketMessageVisibility::INTERNAL) {
    // ...
}
```

یک نکته امنیتی مهم در Tixo: مقدار `visibility` نباید از ورودی آزاد کاربر تعیین شود. برای پیام مشتری، همیشه `PUBLIC` را در سمت سرور تنظیم کن. فقط ادمین یا پشتیبان مجاز باید بتواند پیام `INTERNAL` ثبت کند؛ آن هم با بررسی مجوز از طریق Policy.

این تفکیک جلوی یکی از خطرناک‌ترین باگ‌های سیستم تیکتینگ را می‌گیرد: نمایش یادداشت داخلی پشتیبان به مشتری.