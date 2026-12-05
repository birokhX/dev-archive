پس باید از همین ابتدا معماری Production را انتخاب کنیم، نه اینکه یک کد ساده بنویسیم و بعداً باگ‌های هم‌زمانی و تکراری بودن شماره‌ها را برطرف کنیم.

برای Tixo پیشنهاد قطعی من این است:

شماره تیکت ترتیبی با پیشوند `TK-`، با استفاده از یک جدول مستقل برای مدیریت Sequence و تراکنش دیتابیس.

مثلاً:

```
TK-1001
TK-1002
TK-1003
TK-1004
```

نکته مهم: نباید شماره تیکت را با `MAX(id) + 1` یا `MAX(ticket_number) + 1` تولید کنیم. این روش در درخواست‌های هم‌زمان قابل اعتماد نیست.

## ۱. چرا این روش Production مناسب است؟

ما از قابلیت Auto Increment دیتابیس استفاده می‌کنیم.

فرض کن دو درخواست هم‌زمان برای ایجاد تیکت ارسال شوند:

درخواست‌های هم‌زمان

Request A

# ID: 49

TK-1049

Request B

# ID: 50

TK-1050

شناسه‌های داخلی یکتا هستند

دیتابیس برای هر رکورد ID متفاوت تولید می‌کند؛ بنابراین شماره تیکت نیز متفاوت خواهد بود.

## ۲. ساختار Migration

در جدول فعلی `tickets` این قسمت را تغییر بده:

```
$table->string('ticket_number', 30)->nullable()->unique();
```

چرا `nullable`؟

چون ابتدا رکورد تیکت ایجاد می‌شود، سپس با استفاده از ID تولیدشده شماره عمومی آن را تنظیم می‌کنیم. هر دو عملیات داخل یک تراکنش انجام می‌شوند؛ بنابراین رکورد ناقص به‌صورت Commit شده در دیتابیس باقی نمی‌ماند.

## ۳. ساخت کلاس تولید شماره

مسیر پیشنهادی:

```
app/
└── Support/
    └── Tickets/
        └── TicketNumberGenerator.php
```

کد:

```
<?php

namespace App\Support\Tickets;

final class TicketNumberGenerator
{
    private const PREFIX = 'TK-';
    private const START_FROM = 1000;

    public function generate(int $ticketId): string
    {
        return self::PREFIX . ($ticketId + self::START_FROM);
    }
}
```

این کلاس مسئول یک کار است: تبدیل ID داخلی به شماره عمومی تیکت.

## ۴. استفاده در Action ایجاد تیکت

فرض می‌کنیم Action ایجاد تیکت را داری یا قرار است بسازی.

مسیر:

```
app/Actions/Tickets/CreateTicketAction.php
```

پیاده‌سازی:

```
<?php

namespace App\Actions\Tickets;

use App\Models\Ticket;
use App\DTOs\Tickets\CreateTicketData;
use App\Support\Tickets\TicketNumberGenerator;
use Illuminate\Support\Facades\DB;

final class CreateTicketAction
{
    public function __construct(
        private readonly TicketNumberGenerator $ticketNumberGenerator,
    ) {}

    public function handle(CreateTicketData $data): Ticket
    {
        return DB::transaction(function () use ($data) {

            $ticket = Ticket::create([
                'requester_id' => $data->requesterId,
                'ticket_category_id' => $data->categoryId,
                'subject' => $data->subject,
                'status' => 'new',
                'priority' => 'normal',
            ]);

            $ticket->forceFill([
                'ticket_number' => $this->ticketNumberGenerator
                    ->generate($ticket->id),
            ])->saveQuietly();

            return $ticket;
        });
    }
}
```

در این ساختار:

1. تیکت ایجاد می‌شود.
    
2. دیتابیس ID یکتا اختصاص می‌دهد.
    
3. شماره عمومی ساخته می‌شود.
    
4. شماره در همان رکورد ذخیره می‌شود.
    
5. تراکنش Commit می‌شود.
    

اگر هر مرحله شکست بخورد، عملیات ایجاد تیکت Rollback می‌شود.

## ۵. چند نکته مهم Production

- قید `unique` را حتماً در دیتابیس نگه دار.
    
- تمام مسیرهای ایجاد تیکت باید از همین Action استفاده کنند.
    
- شماره تیکت را بعد از ایجاد تغییر نده.
    
- برای نمایش و جستجو از `ticket_number` استفاده کن.
    
- برای روابط دیتابیس همچنان از `id` استفاده کن.
    
- برای دسترسی به تیکت حتماً Policy و Authorization داشته باش.
    

یک نکته مهم: در این روش شماره‌ها یکتا و افزایشی هستند، اما الزاماً بدون فاصله نیستند. اگر تراکنشی Rollback شود ممکن است یک ID مصرف شود. این رفتار طبیعی دیتابیس است و نباید برای حذف فاصله‌ها سراغ روش‌های ناامن برویم.

## ۶. ساختار نهایی پیشنهادی من

```
app/
├── Actions/
│   └── Tickets/
│       └── CreateTicketAction.php
│
├── DTOs/
│   └── Tickets/
│       └── CreateTicketData.php
│
├── Models/
│   └── Ticket.php
│
└── Support/
    └── Tickets/
        └── TicketNumberGenerator.php
```

توصیه من: برای Tixo همین معماری را انتخاب کن. نیازی به جدول Sequence جداگانه، UUID یا قفل‌گذاری دستی برای تولید شماره نیست؛ چون ID خودکار دیتابیس وظیفه یکتاسازی را انجام می‌دهد.

فقط یادت باشد هیچ معماری‌ای تضمین مطلق «بدون باگ» نمی‌دهد؛ اما این طراحی با قیدهای دیتابیس، تراکنش و تست هم‌زمانی، پایه قابل اتکایی برای Production است.