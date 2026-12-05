برای پروژه Tixo، پیشنهاد می‌کنم سیستم تیکت را از ابتدا به چشم یک سیستم مدیریت چرخه عمر درخواست پشتیبانی (Ticket Lifecycle Management) طراحی کنی، نه صرفاً چند جدول برای ثبت اطلاعات و پیام‌ها.

نکته مهم این است که تیکت فقط یک رکورد در جدول `tickets` نیست. تیکت یک موجودیت اصلی است که در طول عمرش اتفاقات مختلفی برای آن می‌افتد:

- مشتری آن را ایجاد می‌کند.
    
- سیستم آن را وارد صف پشتیبانی می‌کند.
    
- مدیر یا پشتیبان مسئول آن را مشخص می‌کند.
    
- مشتری و پشتیبان با هم گفتگو می‌کنند.
    
- وضعیت و اولویت آن تغییر می‌کند.
    
- ممکن است به پشتیبان دیگری ارجاع داده شود.
    
- در نهایت حل و بسته می‌شود.
    

من ساختار را بر اساس نیازمندی‌های HelpDesk که فرستادی و معماری فعلی Tixo توضیح می‌دهم.

helpdesk-project-brief(5).md

# ۱. ابتدا ارتباط جدول‌ها را درک کن

پیشنهاد من برای نسخه اول این ساختار است:

users

مشتری ثبت‌کننده تیکت

tickets

موجودیت اصلی سیستم

عنوان، شماره، مالک، دسته‌بندی، وضعیت، اولویت، پشتیبان مسئول

ticket_messages

پیام‌ها و یادداشت‌های داخلی

ticket_attachments

فایل‌های پیوست پیام

ticket_events

تاریخچه تغییرات تیکت

ticket_assignments

تاریخچه تخصیص پشتیبان

ticket_categories

دسته‌بندی تیکت‌ها

این نمودار مفهومی است؛ مثلاً `ticket_events` و `ticket_assignments` دو مسئولیت متفاوت دارند و نباید آن‌ها را با هم اشتباه بگیری.

# ۲. نقش هر جدول چیست؟

## جدول tickets

مهم‌ترین جدول سیستم است.

هر تیکت یک رکورد در این جدول دارد و اطلاعات کلی درخواست در آن ذخیره می‌شود.

|ستون|کاربرد|
|---|---|
|id|شناسه داخلی|
|ticket_number|شماره قابل نمایش تیکت|
|requester_id|شناسه مشتری|
|assigned_agent_id|پشتیبان مسئول|
|category_id|دسته‌بندی|
|subject|عنوان تیکت|
|status|وضعیت فعلی|
|priority|اولویت فعلی|
|solved_at|زمان حل‌شدن|
|closed_at|زمان بسته‌شدن|
|created_at|زمان ثبت|

مثلاً:

```
Ticket #TK-10025

Requester: User #12
Assigned Agent: Support #4
Category: Technical
Subject: مشکل ورود به حساب
Status: new
Priority: normal
```

چرا پیام‌ها را داخل این جدول ذخیره نمی‌کنیم؟

چون یک تیکت می‌تواند صدها پیام داشته باشد. اطلاعات اصلی تیکت باید مستقل از تعداد پیام‌های آن باشد.

## جدول ticket_messages

این جدول مسئول نگهداری مکالمات داخل تیکت است.

هر پیام متعلق به یک تیکت است.

|ستون|کاربرد|
|---|---|
|id|شناسه پیام|
|ticket_id|تیکت مربوطه|
|author_id|نویسنده|
|body|متن پیام|
|visibility|عمومی یا داخلی|
|created_at|زمان ارسال|

مثلاً:

TK-10025

مکالمه

مشتری · 10:20

سلام، نمی‌توانم وارد حساب کاربری خودم شوم.

پشتیبان · 10:35

لطفاً تصویر خطایی که مشاهده می‌کنید را ارسال کنید.

یادداشت داخلی · فقط کارکنان

احتمالاً مشکل از تنظیمات احراز هویت است.

نکته معماری: برای پروژه تو که جدول‌های `admins`، `support_agents` و `users` جدا هستند، یک `author_id` به‌تنهایی کافی نیست؛ چون مشخص نمی‌کند نویسنده از کدام جدول آمده است.

دو راه داری:

1. استفاده از `author_type` و `author_id` با رابطه Polymorphic.
    
2. استفاده از سه ستون nullable مانند `user_id`، `admin_id` و `support_agent_id` با محدودیت اینکه دقیقاً یکی مقدار داشته باشد.
    

برای Tixo، من فعلاً روش اول را پیشنهاد می‌کنم:

```php
public function author(): MorphTo
{
    return $this->morphTo();
}
```

در نتیجه پیام می‌تواند توسط مشتری، مدیر یا پشتیبان ارسال شده باشد.

## جدول ticket_attachments

فایل‌ها را مستقیماً داخل جدول پیام قرار نده.

رابطه درست:

```
ticket
  └── ticket_messages
        └── ticket_attachments
```

هر پیام می‌تواند چند فایل داشته باشد.

فیلدهای مهم:

- `ticket_message_id`
    
- `storage_disk`
    
- `storage_path`
    
- `original_name`
    
- `mime_type`
    
- `size`
    

فایل‌ها را روی دیسک Private ذخیره کن، نه Public.

## جدول ticket_events

این جدول با پیام‌ها فرق دارد.

فرض کن پشتیبان وضعیت تیکت را تغییر می‌دهد:

```
new → open
open → pending
pending → open
open → solved
```

این تغییرات باید قابل ردیابی باشند.

مثلاً:

|event_type|old_values|new_values|
|---|---|---|
|ticket_created|null|`{"status":"new"}`|
|status_changed|`{"status":"new"}`|`{"status":"open"}`|
|priority_changed|`{"priority":"normal"}`|`{"priority":"high"}`|
|agent_assigned|null|`{"agent_id":4}`|

فیلدهای پیشنهادی:

```
id
ticket_id
actor_type
actor_id
event_type
old_values
new_values
created_at
```

`actor_type` و `actor_id` مشخص می‌کنند چه کسی این تغییر را انجام داده است.

تفاوت مهم:

- `ticket_messages`: محتوای گفتگو.
    
- `ticket_events`: اتفاقات و تغییرات سیستمی.
    

این دو را یکی نکن؛ چون بعداً برای گزارش‌گیری، بررسی عملکرد پشتیبان و عیب‌یابی به تاریخچه رویدادها نیاز داری.

## جدول ticket_assignments

این جدول برای تاریخچه تخصیص پشتیبان است.

فرض کن تیکت ابتدا به علی تخصیص داده می‌شود و بعد به رضا منتقل می‌شود.

اگر فقط `assigned_agent_id` در جدول `tickets` داشته باشی، وقتی مقدارش تغییر کند دیگر نمی‌دانی قبلاً چه کسی مسئول بوده است.

ساختار پیشنهادی:

|ستون|کاربرد|
|---|---|
|id|شناسه|
|ticket_id|تیکت|
|support_agent_id|پشتیبان تخصیص‌یافته|
|assigned_by_type|نوع تخصیص‌دهنده|
|assigned_by_id|شناسه تخصیص‌دهنده|
|assigned_at|زمان تخصیص|
|ended_at|زمان پایان مسئولیت|

در جدول `tickets` همچنان `assigned_agent_id` را نگه می‌داری تا بتوانی سریع تیکت‌های هر پشتیبان را دریافت کنی.

در واقع:

- `tickets.assigned_agent_id`: مسئول فعلی.
    
- `ticket_assignments`: تاریخچه مسئولان قبلی و فعلی.
    

# ۳. حالا مهم‌ترین قسمت: وقتی مشتری تیکت ثبت می‌کند چه اتفاقی می‌افتد؟

بیاییم یک سناریوی واقعی را از ابتدا تا انتها بررسی کنیم.

فرض کن مشتری وارد پنل Tixo شده و می‌خواهد مشکل ورود به حسابش را گزارش کند.

## چرخه ثبت تیکت توسط مشتری

1. ورود به صفحه ثبت تیکت
    
    مشتری وارد مسیر `/tickets/create` می‌شود.
    

    
2. پر کردن فرم
    
    - عنوان تیکت
        
    - دسته‌بندی
        
    - توضیحات مشکل
        
    - اولویت پیشنهادی
        
    - فایل‌های پیوست (اختیاری)
        
    
3. اعتبارسنجی اطلاعات
    
    Form Object اطلاعات را اعتبارسنجی می‌کند.
    
    مثلاً دسته‌بندی باید فعال باشد و فایل‌ها باید محدودیت حجم و نوع را رعایت کنند.
    
4. اجرای CreateTicketAction
    
    اطلاعات معتبر به Action و DTO منتقل می‌شوند.
    
5. ایجاد اطلاعات در دیتابیس
    
    در یک Transaction:
    
    - ایجاد رکورد `tickets`
        
    - ایجاد اولین پیام در `ticket_messages`
        
    - ثبت پیوست‌ها
        
    - ثبت رویداد `ticket_created`
        
    
6. ثبت اعلان
    
    رویداد ایجاد تیکت ثبت شده و اعلان مناسب برای کارکنان پشتیبانی در صف قرار می‌گیرد.
    
7. انتقال به صفحه جزئیات
    
    مشتری به صفحه تیکت هدایت می‌شود و شماره تیکت و پیام اولیه را مشاهده می‌کند.
    

## یک نکته بسیار مهم درباره توضیحات اولیه

وقتی مشتری تیکت ایجاد می‌کند، توضیحات مشکل را کجا ذخیره کنیم؟

دو طراحی ممکن است:

روش اول: ذخیره توضیحات در جدول tickets

```
tickets
  subject
  description
```

روش دوم: ذخیره توضیحات به عنوان اولین پیام

```
tickets
  subject

ticket_messages
  body
  visibility
```

من روش دوم را برای Tixo پیشنهاد می‌کنم.

چرا؟

چون وقتی مشتری بعداً پیام دیگری می‌فرستد، لازم نیست سیستم دو محل متفاوت برای نگهداری محتوای گفتگو داشته باشد.

در نتیجه:

- `subject` در جدول `tickets` باقی می‌ماند.
    
- توضیحات اولیه تبدیل به اولین رکورد `ticket_messages` می‌شود.
    
- تمام پیام‌های بعدی هم در همان جدول قرار می‌گیرند.
    

این یعنی کل گفتگو یک ساختار یکپارچه دارد.

## ۴. داخل CreateTicketAction دقیقاً چه اتفاقی می‌افتد؟

با معماری Action + DTO که در پروژه‌ات دنبال می‌کنی، جریان می‌تواند این‌طور باشد:

```
CreateTicket Component
        │
        ▼
TicketForm
        │
        ▼
TicketData
        │
        ▼
CreateTicketAction
        │
        ├── Create Ticket
        │
        ├── Create Initial Message
        │
        ├── Store Attachments
        │
        ├── Record Ticket Event
        │
        └── Dispatch Notification
        │
        ▼
Return Ticket
```

ساختار پوشه‌ای پیشنهادی:

```
app/
├── Actions/
│   └── Tickets/
│       ├── CreateTicketAction.php
│       ├── SendTicketMessageAction.php
│       ├── AssignTicketAction.php
│       └── ChangeTicketStatusAction.php
│
├── DTOs/
│   └── Tickets/
│       ├── CreateTicketData.php
│       ├── SendTicketMessageData.php
│       └── AssignTicketData.php
│
├── Models/
│   ├── Ticket.php
│   ├── TicketMessage.php
│   ├── TicketAttachment.php
│   ├── TicketEvent.php
│   └── TicketAssignment.php
│
├── Policies/
│   └── TicketPolicy.php
│
└── Enums/
    └── Tickets/
        ├── TicketStatus.php
        ├── TicketPriority.php
        ├── TicketMessageVisibility.php
        └── TicketEventType.php
```

در این معماری، Livewire مسئول مدیریت درخواست رابط کاربری است؛ Action مسئول اجرای عملیات کسب‌وکار و DTO مسئول انتقال داده معتبر بین لایه‌هاست.

# ۵. بعد از ثبت تیکت چه اتفاقی می‌افتد؟

اینجا چرخه کاری سیستم شروع می‌شود.

## چرخه عمر تیکت

NEW

مشتری تیکت را ثبت کرده است

OPEN

پشتیبان رسیدگی به تیکت را شروع کرده است

PENDING

منتظر پاسخ مشتری

ON HOLD

منتظر عامل بیرونی

SOLVED

راه‌حل ارائه شده است

CLOSED

پرونده نهایی شده است

انتقال وضعیت‌ها باید طبق قواعد مجاز انجام شود؛ این نمودار یک مسیر کلی است، نه تمام انتقال‌های مجاز.

برای مثال:

1. مشتری تیکت را ثبت می‌کند و وضعیت `new` می‌شود.

2. تیکت در صف پشتیبانی قرار می‌گیرد.

3. مدیر یا پشتیبان مجاز آن را به یک پشتیبان تخصیص می‌دهد.

4. پشتیبان رسیدگی را شروع می‌کند و وضعیت `open` می‌شود.

5. پشتیبان از مشتری اطلاعات بیشتری می‌خواهد و وضعیت `pending` می‌شود.

6. مشتری پاسخ می‌دهد و تیکت دوباره `open` می‌شود.

7. پشتیبان مشکل را حل می‌کند و وضعیت `solved` می‌شود.

8. مشتری حل مشکل را تأیید می‌کند یا مهلت بازگشایی تمام می‌شود و تیکت `closed` می‌شود.

این جریان با نیازمندی‌های سند پروژه مطابقت دارد.

helpdesk-project-brief(5).md

# ۶. وقتی مشتری پیام جدید ارسال می‌کند چه اتفاقی می‌افتد؟

این عملیات باید Action جداگانه داشته باشد:

`SendTicketMessageAction`

جریان:

```
Customer
   │
   ▼
Ticket Details Component
   │
   ▼
Validate Message
   │
   ▼
TicketPolicy
   │
   ▼
SendTicketMessageAction
   │
   ├── Create TicketMessage
   ├── Store Attachments
   ├── Update Ticket Status (if required)
   ├── Create TicketEvent (if required)
   └── Dispatch Notification
```

نکته مهم: مشتری نباید بتواند با ارسال درخواست، وضعیت دلخواهی برای تیکت تعیین کند.

مثلاً اگر وضعیت تیکت `pending` است و مشتری پاسخ می‌دهد، سیستم می‌تواند طبق قواعد خودش وضعیت را به `open` تغییر دهد.

اما مشتری نباید بتواند بفرستد:

```
[
    'status' => 'closed',
]
```

و سیستم بدون بررسی آن را قبول کند.

# ۷. Policyها کجا وارد کار می‌شوند؟

این بخش برای معماری Tixo بسیار مهم است.

چون سه نوع حساب مستقل داری:

- `users`
    
- `admins`
    
- `support_agents`
    

نباید صرفاً به احراز هویت اکتفا کنی.

|عملیات|مشتری|پشتیبان|مدیر|
|---|---|---|---|
|ایجاد تیکت|بله|خیر|طبق نیاز|
|مشاهده تیکت خود|بله|-|بله|
|مشاهده تیکت دیگران|خیر|طبق دسترسی|بله|
|ارسال پیام عمومی|بله|بله|طبق نیاز|
|یادداشت داخلی|خیر|بله|بله|
|تغییر مسئول|خیر|طبق مجوز|بله|
|تغییر وضعیت|محدود|بله|بله|

برای نمونه، در `TicketPolicy` عملیات‌های زیر را در نظر بگیر:

```php
view(User|SupportAgent|Admin $actor, Ticket $ticket)

create(User $actor)

reply(User|SupportAgent|Admin $actor, Ticket $ticket)

addInternalNote(SupportAgent|Admin $actor, Ticket $ticket)

assign(SupportAgent|Admin $actor, Ticket $ticket)

changeStatus(SupportAgent|Admin $actor, Ticket $ticket)
```

این‌ها امضای مفهومی هستند؛ در PHP واقعی باید با مدل‌های پروژه و روش ثبت Policy هماهنگ شوند.

به‌خصوص در `view`، مشتری باید مالک تیکت باشد و پشتیبان باید مطابق سیاست دسترسی پروژه مجاز باشد.

# ۸. ترتیب پیاده‌سازی پیشنهادی من

پیشنهاد می‌کنم فعلاً سراغ Reverb، چت بلادرنگ، SLA و سیستم‌های پیچیده اعلان نروی.

این ترتیب را اجرا کن:

## نقشه پیاده‌سازی سیستم تیکت

پیشرفت پیاده‌سازی

0 از 9

1. طراحی و ساخت Migrationهای اصلی

tickets، ticket_messages، ticket_attachments و ticket_categories

2. ساخت Modelها و Relationships

تعریف روابط یک‌به‌چند، Polymorphic و ارتباطات اصلی

3. ساخت Enumها و Policy

وضعیت، اولویت، نوع پیام و دسترسی‌ها

4. ساخت فرم ثبت تیکت مشتری

TicketForm و اعتبارسنجی ورودی‌ها

5. پیاده‌سازی CreateTicketAction

ایجاد تیکت، پیام اولیه و تاریخچه در Transaction

6. ساخت صفحه فهرست تیکت‌های مشتری

فیلتر، جستجو، وضعیت و صفحه‌بندی

7. ساخت صفحه جزئیات و گفتگو

نمایش پیام‌ها و ارسال پیام جدید

8. پنل مدیریت و پشتیبانی

تخصیص، تغییر وضعیت، یادداشت داخلی و تاریخچه

9. اعلان‌ها و تست‌ها

تست دسترسی، فایل، پیام و تغییر وضعیت

# ۹. چند تصمیم معماری که قبل از کدنویسی باید مشخص کنیم

چهار نکته را جدی بگیر:

1. نویسنده پیام: چون سه جدول حساب جدا داری، برای `author` باید طراحی مشخص داشته باشی. Polymorphic با `morphTo()` گزینه مناسبی است، ولی باید `Relation::enforceMorphMap()` را برای جلوگیری از ذخیره نام کلاس‌ها و همچنین اعتبارسنجی نویسنده در سرور در نظر بگیری. این رابطه به‌تنهایی Foreign Key دیتابیسی ایجاد نمی‌کند.

2. تراکنش: ایجاد تیکت، پیام اولیه و رویداد باید اتمیک باشد. یعنی اگر یکی شکست خورد، رکوردهای دیتابیس ناقص باقی نمانند. ذخیره فایل روی دیسک هم باید با مدیریت خطا و پاک‌سازی فایل‌های ذخیره‌شده در صورت شکست هماهنگ شود.

3. اعلان: اعلان را بعد از Commit موفق Transaction ارسال کن (`afterCommit`) تا کاربر برای تیکتی که واقعاً ذخیره نشده اعلان دریافت نکند.

4. تاریخچه: پیام‌ها و رویدادها را در جریان عادی حذف فیزیکی نکن. اطلاعات تاریخی برای پشتیبانی و حسابرسی اهمیت زیادی دارند.

## پیشنهاد برای شروع عملی

من ترجیح می‌دهم ابتدا فقط بخش ثبت تیکت مشتری را کامل کنیم؛ چون اگر این قسمت درست طراحی شود، بخش پشتیبان و مدیر روی همان زیرساخت ساخته می‌شوند.

اولین قدم ما طراحی Migrationهای این چهار جدول است:

- `tickets`
    
- `ticket_messages`
    
- `ticket_attachments`
    
- `ticket_events`
    

یک سؤال مهم قبل از نهایی‌کردن طراحی دیتابیس:

می‌خواهی از همان لحظه ثبت تیکت، سیستم به‌صورت خودکار یک پشتیبان مسئول تعیین کند یا تیکت ابتدا بدون پشتیبان در صف عمومی قرار بگیرد تا مدیر یا پشتیبان آن را تحویل بگیرد؟

پیشنهاد من برای نسخه اول Tixo، حالت دوم است؛ یعنی تیکت با `assigned_agent_id = null` ساخته شود و بعداً تخصیص پیدا کند.
```php
<?php  
  
use Illuminate\Database\Migrations\Migration;  
use Illuminate\Database\Schema\Blueprint;  
use Illuminate\Support\Facades\Schema;  
  
return new class extends Migration  
{  
/**  
* Run the migrations.  
*/  
public function up(): void  
{  
Schema::create('tickets', function (Blueprint $table) {  
$table->id();  
$table->char('ticket_number', 20)->unique();  
$table->foreignId('requester_id')->constrained('users')->restrictOnDelete();  
$table->foreignId('assigned_agent_id')->nullable()->constrained('support_agents')->nullOnDelete();  
$table->foreignId('ticket_category_id')->constrained('ticket_categories')->restrictOnDelete();  
$table->string('subject', 100);  
$table->enum('status', ['new', 'open', 'pending', 'on_hold', 'solved', 'closed'])->default('new');  
$table->enum('priority', ['normal', 'middle', 'high'])->default('normal');  
$table->timestamp('solved_at')->nullable();  
$table->timestamp('closed_at')->nullable();  
$table->timestamps();  
  
$table->index(['status', 'priority']);  
$table->index(['assigned_agent_id', 'status']);  
});  
} 
/**  
* Reverse the migrations.  
*/  
public function down(): void  
{  
Schema::dropIfExists('tickets');  
}  
};```
```

الان این ساختار رو در نظر بگیر و یه نظر بده که ساختار بهینه باید چگونه باشد


ساختاری که نوشتی از نظر طراحی اولیه خوب است و مهم‌تر اینکه روابط اصلی را درست تشخیص داده‌ای. اما اگر بخواهم آن را برای یک سیستم پشتیبانی حرفه‌ای و قابل توسعه مثل Tixo بررسی کنم، چند تغییر مهم پیشنهاد می‌دهم.

من ساختار را از سه جهت بررسی می‌کنم:

1. طراحی دیتابیس و نوع ستون‌ها
    
2. روابط و رفتار حذف اطلاعات
    
3. عملکرد Queryها و Indexها
    

## ۱. بررسی ساختار فعلی

|ستون|نظر من|پیشنهاد|
|---|---|---|
|`id`|درست|بدون تغییر|
|`ticket_number`|قابل بهبود|`string` به‌جای `char`|
|`requester_id`|درست|حفظ شود|
|`assigned_agent_id`|درست|حفظ شود|
|`ticket_category_id`|درست|حفظ شود|
|`subject`|درست|حفظ شود|
|`status`|درست|مدیریت با PHP Enum|
|`priority`|نیازمند اصلاح|`middle` به `medium` تغییر کند|
|`solved_at`|درست|حفظ شود|
|`closed_at`|درست|حفظ شود|
|`timestamps`|درست|حفظ شود|

حالا موارد مهم را بررسی کنیم.

## ۲. ticket_number؛ چرا char انتخاب خوبی نیست؟

نوشته‌ای:

```php
$table->char('ticket_number', 20)->unique();
```

پیشنهاد من:

```
$table->string('ticket_number', 30)->unique();
```

تفاوت:

- `char`: طول ثابت دارد.
    
- `string`: طول متغیر دارد.
    

شماره تیکت ممکن است در آینده شکل‌های مختلفی داشته باشد:

```
TK-10025
TK-2026-000125
TIXO-2026-00000125
```

بنابراین `string` انتخاب انعطاف‌پذیرتری است.

نکته مهم‌تر: شماره تیکت را با `count() + 1` تولید نکن. در درخواست‌های هم‌زمان ممکن است شماره تکراری تولید شود. تولید شماره باید با مکانیزم امن و اتمیک انجام شود؛ مثلاً Sequence مستقل یا شناسه یکتای تولیدشده و برخورداری از Unique Constraint در دیتابیس.

## ۳. requester_id و assigned_agent_id

این دو ستون را درست طراحی کرده‌ای.

```php
$table->foreignId('requester_id')
    ->constrained('users')
    ->restrictOnDelete();

$table->foreignId('assigned_agent_id')
    ->nullable()
    ->constrained('support_agents')
    ->nullOnDelete();
```

اما باید تفاوت رفتار حذف آن‌ها را درک کنی.

requester_id

چرا `restrictOnDelete` مناسب است؟

چون نمی‌خواهیم با حذف یک مشتری، اطلاعات تاریخی تیکت‌های او از بین برود یا ارتباط آن‌ها خراب شود.

assigned_agent_id

چرا `nullOnDelete` انتخاب شده؟

چون اگر پشتیبان به‌صورت فیزیکی حذف شود، تیکت می‌تواند بدون مسئول باقی بماند.

اما در Tixo یک نکته وجود دارد: تو برای پشتیبانان `SoftDeletes` و غیرفعال‌سازی حساب را در نظر گرفته‌ای.

در نتیجه، پیشنهاد من این است که حساب پشتیبان را در حالت عادی حذف فیزیکی نکنی. غیرفعال‌سازی یا Soft Delete کافی است و سابقه مسئولیت او باید حفظ شود.

اگر حذف فیزیکی واقعاً اتفاق افتاد، `nullOnDelete` قابل قبول است؛ البته به شرطی که تاریخچه تخصیص را در جدول مستقلی نگهداری کنی.

## ۴. status و priority؛ پیشنهاد استفاده از PHP Enum

در حال حاضر:

```
$table->enum('status', [
    'new',
    'open',
    'pending',
    'on_hold',
    'solved',
    'closed',
])->default('new');
```

از نظر فنی این کار صحیح است؛ اما من برای معماری Laravel تو ترجیح می‌دهم نوع ستون را `string` تعریف کنی و مقادیر مجاز را در PHP Enum مدیریت کنی.

مثلاً:

```
$table->string('status', 20)->default('new');

$table->string('priority', 20)->default('normal');
```

و ساختار:

```
app/
└── Enums/
    └── Tickets/
        ├── TicketStatus.php
        └── TicketPriority.php
```

`TicketStatus.php`:

```php
enum TicketStatus: string
{
    case NEW = 'new';
    case OPEN = 'open';
    case PENDING = 'pending';
    case ON_HOLD = 'on_hold';
    case SOLVED = 'solved';
    case CLOSED = 'closed';
}
```

`TicketPriority.php`:

```php
enum TicketPriority: string
{
    case NORMAL = 'normal';
    case MEDIUM = 'medium';
    case HIGH = 'high';
}
```

در مدل:

```php
protected function casts(): array
{
    return [
        'status' => TicketStatus::class,
        'priority' => TicketPriority::class,
        'solved_at' => 'datetime',
        'closed_at' => 'datetime',
    ];
}
```

چرا این روش را پیشنهاد می‌کنم؟

- مدیریت وضعیت‌ها در یک محل متمرکز انجام می‌شود.
    
- می‌توانی متدهایی مثل `label()` و `color()` برای نمایش وضعیت داشته باشی.
    
- تست‌کردن منطق تغییر وضعیت راحت‌تر می‌شود.
    
- تغییرات آینده به Migration وابستگی کمتری دارند.
    

یک نکته: استفاده از `string` به‌تنهایی جلوی ورود مقادیر نامعتبر به دیتابیس را نمی‌گیرد. اعتبارسنجی باید در لایه برنامه انجام شود و در صورت نیاز می‌توانی از Check Constraint دیتابیس هم استفاده کنی.

## ۵. Indexها؛ این قسمت را جدی بگیر

در حال حاضر داری:

```php
$table->index(['status', 'priority']);

$table->index(['assigned_agent_id', 'status']);
```

این‌ها اشتباه نیستند، اما باید بر اساس Queryهای واقعی طراحی شوند.

فرض کن در Tixo سه صفحه داریم:

صفحه تیکت‌های مشتری

```sql
SELECT *
FROM tickets
WHERE requester_id = 12
ORDER BY created_at DESC;
```

برای این صفحه:

```php
$table->index(['requester_id', 'created_at']);
```

صفحه تیکت‌های پشتیبان

```sql
SELECT *
FROM tickets
WHERE assigned_agent_id = 4
AND status = 'open'
ORDER BY created_at DESC;
```

برای این صفحه:

```php
$table->index([
    'assigned_agent_id',
    'status',
    'created_at',
]);
```

صفحه صف تیکت‌های جدید

```sql
SELECT *
FROM tickets
WHERE status = 'new'
ORDER BY created_at DESC;
```

برای این صفحه:

```php
$table->index(['status', 'created_at']);
```

پس پیشنهاد من این است که Indexها را بر اساس سه نیاز اصلی سیستم طراحی کنی.

یک نکته تخصصی: ترتیب ستون‌ها در Composite Index اهمیت دارد. ایندکس `(assigned_agent_id, status, created_at)` لزوماً جایگزین ایندکس `(status, created_at)` نیست؛ چون ترتیب ستون‌ها در انتخاب Query توسط MySQL اهمیت دارد.

همچنین Foreign Keyها در MySQL معمولاً به Index نیاز دارند و اگر Index مناسبی وجود نداشته باشد، InnoDB آن را ایجاد می‌کند. بنابراین نباید بی‌دلیل Index تکراری بسازی.

## ۶. آیا به ستون last_message_at نیاز داریم؟

این یکی را می‌خواهم دقیق‌تر توضیح بدهم.

فرض کن مشتری یک تیکت ثبت کرده و بعد از دو روز پشتیبان به آن پاسخ داده است.

تو در پنل مدیریت می‌خواهی تیکت‌ها را بر اساس آخرین فعالیت مرتب کنی.

اگر بخواهی آخرین پیام هر تیکت را از جدول `ticket_messages` استخراج کنی، با افزایش تعداد تیکت‌ها و پیام‌ها Query پیچیده‌تر می‌شود.

پیشنهاد من اضافه‌کردن این ستون است:

```
$table->timestamp('last_message_at')->nullable();
```

هر بار پیام جدیدی ثبت می‌شود، این مقدار به‌روزرسانی می‌شود.

مثلاً:

```
Ticket #1001
created_at:       2026-11-01 10:00
last_message_at:  2026-11-08 14:30
```

در نتیجه می‌توانی:

```
Ticket::query()
    ->orderByDesc('last_message_at')
    ->paginate(20);
```

البته این ستون داده تکراری (Denormalized Data) محسوب می‌شود و باید فقط از مسیر مرکزی ثبت پیام به‌روزرسانی شود.

برای پروژه تو ارزشمند است، اما می‌توانی اضافه‌کردنش را به زمانی موکول کنی که Queryهای واقعی صفحه فهرست مشخص شده‌اند.

# ۷. ساختار Migration پیشنهادی من برای Tixo

با درنظرگرفتن نیازهای فعلی پروژه، من نسخه زیر را برای شروع انتخاب می‌کنم:

```php

<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('tickets', function (Blueprint $table) {
            $table->id();

            // Ticket Identification
            $table->string('ticket_number', 30)->unique();

            // Relations
            $table->foreignId('requester_id')
                ->constrained('users')
                ->restrictOnDelete();

            $table->foreignId('assigned_agent_id')
                ->nullable()
                ->constrained('support_agents')
                ->nullOnDelete();

            $table->foreignId('ticket_category_id')
                ->constrained('ticket_categories')
                ->restrictOnDelete();

            // Ticket Information
            $table->string('subject', 100);

            // Ticket State
            $table->string('status', 20)->default('new');
            $table->string('priority', 20)->default('normal');

            // Activity
            $table->timestamp('last_message_at')->nullable();

            // Lifecycle Timestamps
            $table->timestamp('solved_at')->nullable();
            $table->timestamp('closed_at')->nullable();

            $table->timestamps();

            // Indexes
            $table->index(['requester_id', 'created_at']);

            $table->index([
                'assigned_agent_id',
                'status',
                'created_at',
            ]);

            $table->index(['status', 'created_at']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('tickets');
    }
};
```

# ۸. چند تصمیم که فعلاً نباید فراموش کنی

|موضوع|تصمیم پیشنهادی|
|---|---|
|حذف مشتری|جلوگیری از حذف فیزیکی در صورت وجود تیکت|
|حذف پشتیبان|غیرفعال‌سازی یا Soft Delete|
|حذف دسته‌بندی|جلوگیری از حذف دسته‌بندی استفاده‌شده|
|وضعیت تیکت|PHP Enum|
|اولویت|PHP Enum|
|شماره تیکت|تولید یکتا و امن|
|توضیحات اولیه|اولین رکورد `ticket_messages`|
|فایل‌ها|ذخیره خصوصی|
|تاریخچه|`ticket_events`|
|تخصیص پشتیبان|`ticket_assignments`|

یک نکته دیگر: اگر می‌خواهی اولویت پیشنهادی مشتری را هم حفظ کنی، در آینده می‌توانی `requested_priority` را جدا از `priority` داشته باشی. اولی پیشنهاد مشتری است و دومی اولویت نهایی تعیین‌شده توسط سیستم یا پشتیبان.

## ۹. جمع‌بندی معماری

من اگر جای تو بودم، فعلاً جدول `tickets` را با همین ساختار پیشنهادی نهایی می‌کردم و سراغ اضافه‌کردن ستون‌های بیشتر نمی‌رفتم.

یک اشتباه رایج در طراحی دیتابیس این است که قبل از پیاده‌سازی، تمام قابلیت‌های احتمالی آینده را به جدول اضافه کنیم.

هدف ما این نیست که جدول بزرگی داشته باشیم؛ هدف این است که هر جدول مسئولیت مشخصی داشته باشد و روابط آن‌ها درست طراحی شده باشد.

قدم بعدی منطقی: طراحی Migration جدول `ticket_messages` است؛ چون در آن باید یک تصمیم مهم بگیریم: چگونه نویسنده پیام را بین `users`، `admins` و `support_agents` تشخیص دهیم، بدون اینکه ساختار دیتابیس به‌هم‌ریخته شود.