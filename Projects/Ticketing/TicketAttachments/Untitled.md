برای Tixo پیشنهاد می‌کنم جدول `ticket_attachments` را به پیام تیکت متصل کنی، نه مستقیماً به تیکت.

یعنی هر فایل متعلق به یک پیام است و چون پیام اولیه تیکت هم در `ticket_messages` ذخیره می‌شود، فایل‌های زمان ایجاد تیکت نیز از همین ساختار استفاده می‌کنند.

## ۱. ساختار جدول ticket_attachments

فیلدهای پیشنهادی:

|فیلد|نوع|کاربرد|
|---|---|---|
|`id`|bigIncrements|شناسه|
|`ticket_message_id`|foreignId|پیام مرتبط|
|`disk`|string(50)|دیسک ذخیره‌سازی|
|`path`|string|مسیر فایل در Storage|
|`original_name`|string|نام اصلی فایل|
|`mime_type`|string(150)|نوع MIME|
|`size`|unsignedBigInteger|حجم فایل بر حسب بایت|
|`created_at`|timestamp|زمان آپلود|
|`updated_at`|timestamp|زمان بروزرسانی|

نکته: فیلد `visibility` لازم نیست؛ چون فایل باید از قانون دسترسی پیام خودش پیروی کند. اگر پیام `internal` باشد، فایل آن هم فقط برای افراد مجاز قابل مشاهده است.

## ۲. Migration

```
php artisan make:migration create_ticket_attachments_table
```

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('ticket_attachments', function (Blueprint $table) {
            $table->id();

            $table->foreignId('ticket_message_id')
                ->constrained('ticket_messages')
                ->restrictOnDelete();

            $table->string('disk', 50)->default('private');
            $table->string('path');
            $table->string('original_name');
            $table->string('mime_type', 150);
            $table->unsignedBigInteger('size');

            $table->timestamps();

            $table->index(['ticket_message_id', 'created_at']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('ticket_attachments');
    }
};
```

استفاده از `restrictOnDelete` کمک می‌کند پیام دارای فایل به‌صورت تصادفی حذف نشود. برای حذف فایل باید ابتدا عملیات حذف فیزیکی فایل و رکورد آن را به‌شکل کنترل‌شده مدیریت کنی.

## ۳. مدل TicketAttachment

```
php artisan make:model TicketAttachment
```

`app/Models/TicketAttachment.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class TicketAttachment extends Model
{
    protected $fillable = [
        'ticket_message_id',
        'disk',
        'path',
        'original_name',
        'mime_type',
        'size',
    ];

    protected function casts(): array
    {
        return [
            'size' => 'integer',
        ];
    }

    public function message(): BelongsTo
    {
        return $this->belongsTo(TicketMessage::class, 'ticket_message_id');
    }
}
```

## ۴. رابطه در مدل TicketMessage

در مدل `TicketMessage` این رابطه را اضافه کن:

```php
use Illuminate\Database\Eloquent\Relations\HasMany;

public function attachments(): HasMany
{
    return $this->hasMany(TicketAttachment::class);
}
```

حالا می‌توانی فایل‌های یک پیام را دریافت کنی:

```php
$message->attachments;
```

یا همراه پیام‌ها:

```php
$ticket->messages()
    ->with('attachments')
    ->oldest()
    ->get();
```

## ۵. نکات مهم امنیتی و معماری

برای سیستم تیکتینگ، این موارد را از ابتدا رعایت کن:

1. Private Storage: فایل‌ها را در دیسک خصوصی ذخیره کن؛ از `public` و لینک مستقیم عمومی استفاده نکن.
    
2. نام فایل: فایل را با نام تصادفی یا UUID ذخیره کن؛ `original_name` فقط برای نمایش به کاربر است.
    
3. اعتبارسنجی: حجم، MIME Type و پسوند فایل را در سمت سرور اعتبارسنجی کن. به پسوند ارسالی کاربر اعتماد نکن.
    
4. دسترسی: قبل از دانلود فایل، مجوز مشاهده تیکت و پیام را با Policy بررسی کن.
    
5. حذف فایل: حذف رکورد دیتابیس به‌تنهایی فایل فیزیکی را حذف نمی‌کند؛ این دو عملیات باید در یک جریان کنترل‌شده مدیریت شوند.
    

ساختار ارتباطی نهایی

Ticket

TicketMessage

TicketAttachment

هر پیام می‌تواند چند فایل داشته باشد.

پیشنهاد معماری: فعلاً فیلد `ticket_id` را در جدول `ticket_attachments` تکرار نکن؛ از طریق رابطه `message.ticket` به تیکت می‌رسی. این کار از ناسازگاری بین تیکت و پیام جلوگیری می‌کند.

مرحله بعدی منطقی، طراحی `TicketEvent` است تا تغییر وضعیت، تخصیص پشتیبان و سایر اتفاقات تیکت را به‌صورت تاریخچه ثبت کنیم.