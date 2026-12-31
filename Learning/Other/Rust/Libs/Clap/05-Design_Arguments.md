حالا می‌خواهیم از مباحث عمومی Clap فاصله بگیریم و روی چیزهایی تمرکز کنیم که واقعاً در **Task Manager** استفاده خواهی کرد.

هدف این مرحله طراحی ورودی‌هایی است که کاربر بتواند با آن‌ها Task بسازد، جست‌وجو کند، فیلتر کند، ویرایش کند و حذف کند.

فعلاً همه‌چیز در `main.rs` باقی می‌ماند.

# **مرحله چهارم: طراحی Argumentهای مناسب Task Manager**

## **۱. طراحی دستور Add**

اول مشخص کنیم کاربر هنگام ساخت Task به چه ورودی‌هایی نیاز دارد:

```bash
task add \
  --title "Learn Rust" \
  --priority high \
  --tags rust,programming \
  --due-date 2027-01-15
```

ورودی‌های ما:

|ورودی|نوع|وضعیت|
|---|---|---|
|title|String|اجباری|
|priority|Enum|اختیاری|
|tags|Vec|اختیاری|
|due-date|String|اختیاری|
|description|Option|اختیاری|

### **پیاده‌سازی**

```rust
use clap::{Parser, Subcommand, ValueEnum};

#[derive(Parser)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Add {
        #[arg(short, long)]
        title: String,

        #[arg(short, long, value_enum, default_value_t = Priority::Medium)]
        priority: Priority,

        #[arg(long, value_delimiter = ',')]
        tags: Vec<String>,

        #[arg(long)]
        description: Option<String>,

        #[arg(long)]
        due_date: Option<String>,
    },
}

#[derive(Debug, Clone, ValueEnum, Default)]
enum Priority {
    Low,
    #[default]
    Medium,
    High,
}

fn main() {
    let cli = Cli::parse();

    match cli.command {
        Commands::Add {
            title,
            priority,
            tags,
            description,
            due_date,
        } => {
            println!("Title: {title}");
            println!("Priority: {priority:?}");
            println!("Tags: {tags:?}");
            println!("Description: {description:?}");
            println!("Due date: {due_date:?}");
        }
    }
}
```

اجرا:

```
cargo run -- add -t "Learn Rust"
```

خروجی:

```
Title: Learn Rust
Priority: Medium
Tags: []
Description: None
Due date: None
```

### **چرا default_value_t بهتر است؟**

اینجا از این استفاده کردیم:

```
default_value_t = Priority::Medium
```

چون مقدار پیش‌فرض ما یک Enum است، نه یک String ساده.

این کار باعث می‌شود نوع داده در زمان کامپایل مشخص باشد و نیازی به تبدیل دستی String به Enum نداشته باشیم.

## **۲. طراحی دستور List و فیلتر کردن**

یکی از قابلیت‌های مهم Task Manager فیلتر کردن تسک‌هاست.

مثلاً:

```bash
task list --status pending
task list --priority high
task list --sort-by created
```

برای این کار بهتر است از Enum استفاده کنیم.

```rust
#[derive(Debug, Clone, ValueEnum)]
enum Status {
    Pending,
    InProgress,
    Completed,
}

#[derive(Debug, Clone, ValueEnum)]
enum SortBy {
    Created,
    Priority,
    DueDate,
}
```

حالا دستور List:

```rust
#[derive(Subcommand)]
enum Commands {
    List {
        #[arg(long, value_enum)]
        status: Option<Status>,

        #[arg(long, value_enum)]
        priority: Option<Priority>,

        #[arg(long, value_enum, default_value_t = SortBy::Created)]
        sort_by: SortBy,
    },
}
```

مثال اجرا:

```
cargo run -- list --status pending --priority high
```

نکته مهم:

`Option<Status>` به این معناست که ممکن است کاربر اصلاً فیلتر وضعیت را مشخص نکند.

اما `SortBy` همیشه مقدار دارد؛ اگر کاربر چیزی مشخص نکند، `Created` انتخاب می‌شود.

## **۳. طراحی Update با Option**

این قسمت بسیار مهم است.

فرض کن کاربر می‌خواهد فقط اولویت یک Task را تغییر دهد:

```
task update 10 --priority high
```

یا فقط عنوان را تغییر دهد:

```
task update 10 --title "Learn Advanced Rust"
```

نمی‌خواهیم کاربر مجبور باشد تمام فیلدها را مجدداً ارسال کند.

پس:

```
Update {
    id: u64,

    #[arg(short, long)]
    title: Option<String>,

    #[arg(short, long, value_enum)]
    priority: Option<Priority>,
}
```

اینجا دو ورودی اختیاری داریم.

مثلاً:

```
cargo run -- update 10 --priority high
```

مقادیر دریافتی:

```
id = 10
title = None
priority = Some(Priority::High)
```

این دقیقاً همان چیزی است که برای عملیات Update نیاز داریم.

**نکته:** اینجا `Option` معنای مهمی دارد: کاربر قصد تغییر کدام فیلد را دارد؟ اینکه هیچ فیلدی ارسال نشود باید در Handler یا Service بررسی شود و به‌عنوان درخواست نامعتبر مدیریت شود.

## **۴. طراحی Delete با تأیید عملیات**

در یک CLI حرفه‌ای، حذف اطلاعات مهم باید قابل کنترل باشد.

مثلاً:

```
task delete 10
```

و برای حذف بدون درخواست تأیید:

```
task delete 10 --force
```

کد:

```
Delete {
    id: u64,

    #[arg(short, long)]
    force: bool,
}
```

چرا `bool`؟

چون `force` یک Flag است و فقط دو حالت دارد:

- ارسال نشده: `false`
    
- ارسال شده: `true`
    

نکته: خود Clap عملیات تأیید یا حذف را انجام نمی‌دهد. فقط مقدار Flag را به برنامه تحویل می‌دهد.

## **۵. طراحی Search**

می‌خواهیم کاربر بتواند بین Taskها جست‌وجو کند:

```
task search "rust"
```

همچنین بتواند جست‌وجو را محدود کند:

```
task search "rust" --status pending
```

کد:

```rust
Search {
    query: String,

    #[arg(long, value_enum)]
    status: Option<Status>,
}
```

`query` یک Positional Argument است؛ یعنی کاربر بدون نوشتن `--query` آن را وارد می‌کند.

این سبک در CLIهای حرفه‌ای بسیار رایج است.

# **۶. یک ساختار کامل برای ورودی Task Manager**

حالا تمام این دستورها را کنار هم قرار بده:

```rust

use clap::{Parser, Subcommand, ValueEnum};

#[derive(Parser)]
#[command(
    name = "task",
    version = "1.0.0",
    about = "Task Manager CLI"
)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Add {
        #[arg(short, long)]
        title: String,

        #[arg(short, long, value_enum, default_value_t = Priority::Medium)]
        priority: Priority,

        #[arg(long, value_delimiter = ',')]
        tags: Vec<String>,

        #[arg(long)]
        description: Option<String>,
    },

    List {
        #[arg(long, value_enum)]
        status: Option<Status>,

        #[arg(long, value_enum)]
        priority: Option<Priority>,
    },

    Show {
        id: u64,
    },

    Update {
        id: u64,

        #[arg(short, long)]
        title: Option<String>,

        #[arg(short, long, value_enum)]
        priority: Option<Priority>,
    },

    Complete {
        id: u64,
    },

    Delete {
        id: u64,

        #[arg(short, long)]
        force: bool,
    },

    Search {
        query: String,
    },
}

#[derive(Debug, Clone, ValueEnum, Default)]
enum Priority {
    Low,
    #[default]
    Medium,
    High,
}

#[derive(Debug, Clone, ValueEnum)]
enum Status {
    Pending,
    InProgress,
    Completed,
}

fn main() {
    let cli = Cli::parse();

    match cli.command {
        Commands::Add { title, priority, tags, description } => {
            println!("Add: {title} {priority:?} {tags:?} {description:?}");
        }

        Commands::List { status, priority } => {
            println!("List: {status:?} {priority:?}");
        }

        Commands::Show { id } => {
            println!("Show: {id}");
        }

        Commands::Update { id, title, priority } => {
            println!("Update: {id} {title:?} {priority:?}");
        }

        Commands::Complete { id } => {
            println!("Complete: {id}");
        }

        Commands::Delete { id, force } => {
            println!("Delete: {id}, force: {force}");
        }

        Commands::Search { query } => {
            println!("Search: {query}");
        }
    }
}
```

این ساختار فعلاً قرارداد ورودی Task Manager است؛ هنوز منطق ذخیره‌سازی و مدیریت Taskها را پیاده نکرده‌ایم.

## **۷. ابزارهایی که برای پروژه واقعاً نیاز داری**

|ابزار Clap|کاربرد در Task Manager|
|---|---|
|`Parser`|ورودی اصلی برنامه|
|`Subcommand`|Add، List، Update و Delete|
|`ValueEnum`|Priority و Status|
|`Option<T>`|ورودی‌های اختیاری|
|`default_value_t`|اولویت پیش‌فرض|
|`value_delimiter`|چند Tag|
|`short` و `long`|میان‌بر و نام کامل ورودی|
|`bool`|Force|
|`value_parser`|محدودیت ورودی|
|`alias`|نام جایگزین دستور|

## **۸. دو مبحث مهم که باید قبل از معماری یاد بگیری**

دو قابلیت دیگر را در ادامه مسیر Clap برای پروژه‌ات ضروری می‌دانم:

1. **ArgGroup:** مثلاً کاربر باید حداقل یکی از `--title` یا `--id` را برای یک جست‌وجوی خاص انتخاب کند.
    
2. **requires و conflicts****_****with:** مثلاً استفاده از یک گزینه به گزینه دیگری وابسته باشد یا دو گزینه هم‌زمان مجاز نباشند.
    

همچنین بعداً `try_parse_from` و تست کردن ورودی‌های CLI را یاد می‌گیریم.

## **تمرین**

قبل از ورود به این موارد، این قابلیت‌ها را به کد اضافه کن:

- دستور `restore` برای بازگرداندن Task حذف‌شده.
    
- دستور `list` قابلیت `--limit` از نوع `Option<u16>` داشته باشد.
    
- دستور `update` قابلیت تغییر `description` را داشته باشد.
    
- دستور `add` قابلیت `--due-date` داشته باشد.
    

**نکته:** تاریخ را فعلاً String بگیر؛ در مرحله اعتبارسنجی سراغ نوع تاریخ و فرمت معتبر آن می‌رویم.

وقتی این بخش را انجام دادی، کدت را بفرست. بعد از آن می‌رویم سراغ `ArgGroup`، `requires` و `conflicts_with` تا قوانین ورودی CLI را حرفه‌ای‌تر کنیم.