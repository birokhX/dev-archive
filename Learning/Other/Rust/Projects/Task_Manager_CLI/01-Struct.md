بیا پروژه taskmanager رو انجام بدیم اما اینبار از ماژول ها به روش استاندارد جدید rust استفاده کن و بهینه باشه همه چی برو سراغ پروژه قبل از انجام هر عملی ابتدا لیست کن میخوام این مفاهیم رو پیاده کنیم با این ویژگی ها برو جلو

پروژه را از ابتدا با رویکرد **Rust Idiomatic، معماری ماژولار استاندارد و اصول طراحی نرم‌افزار** می‌سازیم؛ نه اینکه صرفاً چند فایل ایجاد کنیم و کدها را بین آن‌ها تقسیم کنیم.

هدف این است که در پایان بتوانی یک پروژه Rust واقعی را توسعه بدهی، ساختارش را بفهمی و بدون وابستگی به آموزش، خودت قابلیت جدید به آن اضافه کنی.

فعلاً هیچ کدی نمی‌نویسیم. ابتدا نقشه پروژه را مشخص می‌کنیم.

# **۱. مشخصات پروژه Task Manager**

![TaskShell | Open-Launch](https://images.openai.com/static-rsc-4/9-VO8wUA-WXHNsjhUycXJXnghq7yZpOvPkOfYfNwb1OZWyTmFazKa3e44OCOXc1e5PKv2Tdy0C0Ehr5NKr5yrDQe-nhivpHuOjwu0XHPIWospbtFpgHrqxAseepTzQx4IZ91EDKoGSr5ykwlnLYqs65Rt9_znkojVcS6CJdIcH0?purpose=inline)

**Task Manager CLI**

Rust CLI Application

نسخه اول: مدیریت وظایف با ذخیره‌سازی دائمی JSON

قابلیت‌هایی که پیشنهاد می‌کنم پیاده‌سازی کنیم:

|قابلیت|توضیحات|
|---|---|
|Create Task|ایجاد وظیفه|
|Update Task|ویرایش وظیفه|
|Delete Task|حذف وظیفه|
|List Tasks|نمایش تمام وظایف|
|Complete Task|تکمیل وظیفه|
|Search Tasks|جستجوی وظایف|
|Filter Tasks|فیلتر بر اساس وضعیت|
|Persistent Storage|ذخیره اطلاعات در JSON|
|Input Validation|اعتبارسنجی ورودی|
|Error Handling|مدیریت اصولی خطاها|

# **۲. مفاهیم Rust که پیاده‌سازی می‌کنیم**

این بخش برای من مهم‌تر از خود برنامه است؛ چون قرار است با ساخت این پروژه Rust را عمیق یاد بگیری.

|مرحله|مفهوم|کاربرد در پروژه|
|---|---|---|
|۱|Modules|تقسیم‌بندی استاندارد کد|
|۲|Visibility|`pub` و سطح دسترسی|
|۳|Struct|مدل Task|
|۴|Enum|وضعیت وظایف|
|۵|Ownership|مالکیت داده‌ها|
|۶|Borrowing|کار با Reference|
|۷|Lifetimes|مدیریت طول عمر Referenceها در صورت نیاز|
|۸|Pattern Matching|مدیریت وضعیت‌ها و خطاها|
|۹|Result و Option|مدیریت خطا و مقادیر احتمالی|
|۱۰|Traits|تعریف رفتارهای مشترک|
|۱۱|Generics|طراحی کد قابل استفاده مجدد|
|۱۲|Iterators|پردازش مجموعه وظایف|
|۱۳|Error Handling|طراحی خطاهای اختصاصی|
|۱۴|Collections|کار با Vec و HashMap|
|۱۵|Serialization|تبدیل داده به JSON|
|۱۶|Testing|تست واحد و یکپارچگی|

# **۳. معماری و ساختار پوشه‌ها**

ساختار پیشنهادی من:

`task-manager/ │ ├── Cargo.toml │ ├── src/ │ ├── main.rs │ ├── lib.rs │ │ │ ├── cli.rs │ ├── error.rs │ │ │ ├── task.rs │ ├── task/ │ │ ├── model.rs │ │ ├── service.rs │ │ └── repository.rs │ │ │ └── storage.rs │ └── json.rs │ ├── tests/ │ └── task_integration.rs │ └── data/ └── tasks.json`

این ساختار را هنگام پیاده‌سازی دقیق‌تر می‌کنیم؛ برای مثال، در مورد اینکه چه چیزی باید Module باشد و چه چیزی Submodule، تصمیم می‌گیریم.

**نکته معماری:** قرار نیست برای هر تابع یک فایل بسازیم. هر ماژول باید مسئولیت مشخصی داشته باشد.

# **۴. مسئولیت هر بخش**

|فایل|مسئولیت|
|---|---|
|`main.rs`|نقطه ورود برنامه|
|`lib.rs`|معرفی ماژول‌های کتابخانه|
|`cli.rs`|دریافت و پردازش دستورات کاربر|
|`error.rs`|تعریف خطاهای اختصاصی|
|`task.rs`|ماژول اصلی وظایف|
|`model.rs`|تعریف Struct و Enum|
|`service.rs`|منطق تجاری برنامه|
|`repository.rs`|قرارداد دسترسی به داده‌ها|
|`storage.rs`|مدیریت ذخیره‌سازی|
|`json.rs`|پیاده‌سازی ذخیره‌سازی JSON|

# **۵. وابستگی‌های پروژه**

برای جلوگیری از وابستگی‌های غیرضروری، فعلاً این کتابخانه‌ها کافی هستند:

|Crate|کاربرد|
|---|---|
|`serde`|Serialization و Deserialization|
|`serde_json`|ذخیره‌سازی JSON|
|`thiserror`|تعریف خطاهای اختصاصی|
|`clap`|ساخت CLI استاندارد|

# **۶. ترتیب اجرای پروژه**

1. **ساخت پروژه و شناخت Module System**
    
    Cargo، ساختار `src`، تفاوت `main.rs` و `lib.rs`، ماژول و Submodule.
    
2. **طراحی Domain**
    
    ساخت Task، وضعیت‌ها، مالکیت و قواعد داده‌ها.
    
3. **پیاده‌سازی Repository**
    
    تعریف قرارداد دسترسی به داده‌ها و جداسازی منطق ذخیره‌سازی.
    
4. **پیاده‌سازی Storage**
    
    ذخیره و بازیابی اطلاعات JSON.
    
5. **پیاده‌سازی Service**
    
    ساخت، ویرایش، حذف، تکمیل و جستجوی وظایف.
    
6. **پیاده‌سازی CLI**
    
    اتصال دستورات کاربر به Service.
    
7. **مدیریت خطا و تست**
    
    تست واحد، Integration Test و بررسی شرایط خطا.
    

# **۷. روش آموزش و اجرای پروژه**

در طول پروژه این قوانین را رعایت می‌کنیم:

1. ابتدا ساختار و دلیل انتخاب معماری را توضیح می‌دهم.
    
2. سپس فقط همان مرحله را پیاده‌سازی می‌کنیم.
    
3. کدها را خط‌به‌خط بررسی می‌کنیم، خصوصاً Ownership و Borrowing.
    
4. تا زمانی که مرحله را درک نکرده‌ایم سراغ مرحله بعد نمی‌رویم.
    
5. از الگوهای منسوخ یا طراحی غیرضروری استفاده نمی‌کنیم.
    
6. کد نهایی باید قابل توسعه و قابل تست باشد.
    

**یک نکته مهم:** معماری حرفه‌ای به معنی پیچیده کردن پروژه نیست. هدف ما کمترین پیچیدگی همراه با بیشترین تفکیک مسئولیت است.

## **قبل از شروع**

یک نکته را مشخص کنیم: فهرست ویژگی‌هایی که گفتی در پیام فعلی همراه درخواست نیامده است. فهرست بالا پیشنهاد من برای نسخه اول است.

**آیا با محدوده پروژه موافقی؟**

بله، همین ویژگی‌ها را پیاده‌سازی کنیم.

خیر، می‌خواهم امکانات بیشتری اضافه کنم.

فهرست ویژگی‌های خودم را دارم.

هدف نهایی این نیست که فقط یک Task Manager داشته باشی؛ هدف این است که بتوانی بعداً همین اصول را در پروژه‌های بزرگ‌تر Rust و در مسیر Laravel + Rust استفاده کنی.

فایل هارو ساختم و ساختار رو درست کردم الان و اینهارو نصب کردم serde, serde_json, thiserror, clap خب چه کاری انجام بدیم؟ بریم پیاده سازی

بریم پیاده‌سازی. اولین مرحله ما **طراحی هسته دامنه (Domain Model)** است.

قبل از اینکه سراغ CLI، ذخیره‌سازی JSON یا دستورات CRUD برویم، باید مدل `Task` را اصولی طراحی کنیم؛ چون تمام بخش‌های دیگر پروژه به آن وابسته خواهند بود.

در این مرحله سه موضوع را یاد می‌گیریم:

1. طراحی `Struct` و `Enum`.
    
2. مدیریت وضعیت وظایف با `Enum`.
    
3. استفاده صحیح از Ownership و Encapsulation در Rust.
    

## **مرحله اول: طراحی مدل Task**

ابتدا مسئولیت فایل‌ها را مشخص کنیم:

```
src/ 
├── lib.rs
├── main.rs 
│ 
└── task/ 
	├── mod.rs
	└── model.rs
```
اگر قبلاً `task.rs` ساخته‌ای، از همان به‌عنوان ریشه ماژول استفاده کن؛ لازم نیست هم‌زمان `task.rs` و `task/mod.rs` داشته باشی.

برای ساختار ماژولار مدرن، اینجا از `task/mod.rs` استفاده می‌کنیم.

### **۱. فایل** `src/lib.rs`

این فایل ریشه کتابخانه پروژه است و ماژول‌های اصلی را در اختیار سایر بخش‌ها قرار می‌دهد.

```
pub mod error;
pub mod task;
```

### **۲. فایل** `src/task.rs`

چون در ساختار قبلی `task.rs` و پوشه `task/` را داریم، این دو با هم کاملاً معتبر هستند.

```
pub mod model;
```

این خط به Rust می‌گوید ماژول `model` داخل ماژول `task` قرار دارد.

### **۳. فایل** `src/error.rs`

ابتدا خطاهای مربوط به دامنه وظایف را تعریف می‌کنیم:

```rust
use thiserror::Error;

#[derive(Debug, Error)]
pub enum TaskError {
    #[error("Task title cannot be empty")]
    EmptyTitle,

    #[error("Task title cannot exceed 100 characters")]
    TitleTooLong,
}
```

چرا `Enum`؟

چون خطاهای مختلف را به شکل یک نوع مشخص و قابل تشخیص تعریف می‌کنیم. بعداً می‌توانیم هر خطا را جداگانه مدیریت کنیم.

### **۴. فایل** `src/task/model.rs`

این مهم‌ترین فایل مرحله فعلی است.

```rust

use serde::{Deserialize, Serialize};

use crate::error::TaskError;

#[derive(Debug, Clone, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum TaskStatus {
    Pending,
    InProgress,
    Completed,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Task {
    id: u64,
    title: String,
    description: Option<String>,
    status: TaskStatus,
}

impl Task {
    pub fn new(
        id: u64,
        title: String,
        description: Option<String>,
    ) -> Result<Self, TaskError> {
        let title = title.trim().to_string();

        if title.is_empty() {
            return Err(TaskError::EmptyTitle);
        }

        if title.chars().count() > 100 {
            return Err(TaskError::TitleTooLong);
        }

        Ok(Self {
            id,
            title,
            description,
            status: TaskStatus::Pending,
        })
    }

    pub fn id(&self) -> u64 {
        self.id
    }

    pub fn title(&self) -> &str {
        &self.title
    }

    pub fn description(&self) -> Option<&str> {
        self.description.as_deref()
    }

    pub fn status(&self) -> &TaskStatus {
        &self.status
    }

    pub fn rename(&mut self, title: String) -> Result<(), TaskError> {
        let title = title.trim().to_string();

        if title.is_empty() {
            return Err(TaskError::EmptyTitle);
        }

        if title.chars().count() > 100 {
            return Err(TaskError::TitleTooLong);
        }

        self.title = title;

        Ok(())
    }

    pub fn update_description(&mut self, description: Option<String>) {
        self.description = description;
    }

    pub fn complete(&mut self) {
        self.status = TaskStatus::Completed;
    }
}
```

## **۵. درک تصمیمات معماری**

چند نکته مهم در این کد وجود دارد که باید واقعاً متوجه آن‌ها شوی.

**الف) چرا فیلدهای Struct خصوصی هستند؟**

```rust
pub struct Task {
    id: u64,
    title: String,
}
```

نمی‌خواهیم هر قسمت برنامه بتواند بدون محدودیت اطلاعات وظیفه را تغییر دهد.

مثلاً این کار مجاز نیست:

```rust
task.title = String::new();
```

به‌جای آن باید از `rename()` استفاده کنیم تا اعتبارسنجی همیشه اجرا شود.

**ب) چرا از** `&self` **استفاده کردیم؟**

```rust
pub fn title(&self) -> &str {
    &self.title
}
```

ما فقط می‌خواهیم عنوان را بخوانیم؛ پس نیازی نیست مالکیت `String` را منتقل کنیم یا آن را Clone کنیم.

- `&self`: دسترسی اشتراکی و فقط خواندن.
    
- `&mut self`: دسترسی انحصاری برای تغییر.
    
- `String`: مالک داده متنی.
    

**ج) چرا** `Option<String>`**؟**

ممکن است وظیفه توضیح نداشته باشد.

بنابراین به‌جای ذخیره رشته خالی، می‌توانیم نبود مقدار را با `None` مشخص کنیم.

**د) چرا** `Result<Self, TaskError>`**؟**

ساخت Task ممکن است موفق یا ناموفق باشد.

```rust
Ok(task)
```

یا:

```rust
Err(TaskError::EmptyTitle)
```

این روش باعث می‌شود هیچ Task نامعتبری از مسیر سازنده ایجاد نشود.

**هـ) چرا وضعیت Enum است؟**

به‌جای اینکه وضعیت را با String ذخیره کنیم و هر کسی بتواند مقادیری مثل `"done"` یا `"finished"` وارد کند، فقط سه حالت معتبر داریم.

همچنین Serde با `rename_all` وضعیت‌ها را به شکل `pending`، `in_progress` و `completed` در JSON ذخیره می‌کند.

## **۶. بررسی کامپایل پروژه**

حالا از ریشه پروژه اجرا کن:

```
cargo check
```

اگر همه‌چیز درست باشد، باید بدون خطا کامپایل شود.

ساختار فعلی ما باید این‌طور باشد:

```
src/
├── main.rs
├── lib.rs
├── error.rs
├── task.rs
└── task/
    └── model.rs
```

نکته معماری مهم

یک نکته را برای مراحل بعدی نگه می‌داریم: `Deserialize` به‌صورت پیش‌فرض می‌تواند فیلدهای خصوصی را مستقیماً مقداردهی کند و اعتبارسنجی `Task::new()` را دور بزند. هنگام پیاده‌سازی JSON باید این مسئله را حل کنیم تا داده نامعتبر وارد Domain نشود.

## **۷. تمرین قبل از مرحله بعد**

نمی‌خواهم فقط کدها را کپی کنی. این سه سؤال را جواب بده:

1. چرا در متد `rename` از `&mut self` استفاده کردیم، اما در متد `title` از `&self`؟
    
2. در این کد چه اتفاقی می‌افتد؟
    

```rust
pub fn title(&self) -> &str {
    &self.title
}
```

چرا خروجی `&str` است و نه `String`؟

3. اگر به‌جای `TaskStatus` از `String` استفاده می‌کردیم، چه مشکلاتی در طراحی ایجاد می‌شد؟

**فعلاً سراغ Service و Repository نمی‌رویم.** ابتدا `cargo check` را اجرا کن و این سه سؤال را پاسخ بده. بعد می‌رویم سراغ پیاده‌سازی تست‌های مدل و عمیق‌تر کردن Ownership و Borrowing.