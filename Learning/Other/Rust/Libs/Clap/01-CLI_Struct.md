برای Task Manager تو، می‌خواهیم `clap` را طوری یاد بگیریم که فقط بتوانی چند دستور ترمینال بنویسی نباشد؛ بلکه معماری یک CLI واقعی را درک کنی.

اول یک اصل مهم:

**Clap مسئول مدیریت ورودی و دستورهای کاربر است، نه اجرای منطق کسب‌وکار (Business Logic).**

یعنی Clap نباید بداند Task چگونه ذخیره می‌شود، چگونه ویرایش می‌شود یا Repository چطور کار می‌کند. فقط باید بفهمد کاربر چه درخواستی دارد.

## **۱. جریان معماری CLI**

ابتدا این جریان را درک کن:

این معماری باعث می‌شود CLI فقط یکی از راه‌های ارتباط کاربر با برنامه باشد.

## **۲. ساختار اولیه پروژه**

فعلاً ساختار را ساده نگه می‌داریم، اما از همان ابتدا مسئولیت فایل‌ها را جدا می‌کنیم.

```
src/
├── main.rs
├── cli/
│   ├── mod.rs
│   └── commands.rs
├── task/
│   ├── mod.rs
│   └── service.rs
├── repository/
│   ├── mod.rs
│   └── json_repository.rs
└── error.rs
```

مسئولیت هر فایل:

|فایل|مسئولیت|
|---|---|
|`main.rs`|نقطه شروع برنامه|
|`cli/mod.rs`|تعریف و اتصال بخش CLI|
|`cli/commands.rs`|تعریف دستورها و ورودی‌ها|
|`task/service.rs`|منطق مدیریت Task|
|`repository/json_repository.rs`|ذخیره‌سازی JSON|
|`error.rs`|مدیریت خطاهای برنامه|

فعلاً نیازی به `handlers.rs` یا چندین لایه اضافی نداریم. وقتی تعداد دستورها زیاد شد، آن‌ها را استخراج می‌کنیم.

## **۳. آشنایی با Clap و Derive API**

Clap دو روش اصلی برای تعریف CLI دارد:

- **Builder API:** تعریف دستورها با متدهایی مثل `Command::new()` و `Arg::new()`.
    
- **Derive API:** تعریف دستورها با Struct، Enum و Attribute.
    

پیشنهاد من برای پروژه تو `Derive API` است؛ چون ساختار تمیزتری دارد و با سیستم Type و Enum در Rust هماهنگ است.

نصب:

```bash
cargo add clap --features derive
```

### **مفهوم اول: Parser**

`Parser` مسئول تبدیل آرگومان‌های ترمینال به ساختارهای Rust است.

مثلاً این دستور:

```bash
task add "Learn Rust"
```

باید به چیزی شبیه این تبدیل شود:

```rust
Commands::Add {
    title: "Learn Rust".to_string()
}
```

یعنی به‌جای اینکه خودت آرگومان‌ها را با `std::env::args()` بررسی کنی، Clap این کار را انجام می‌دهد.

### **مفهوم دوم: Subcommand**

در CLI معمولاً چند دستور داریم:

```bash
task add
task list
task delete
task complete
```

برای تعریف چنین ساختاری از `Subcommand` استفاده می‌کنیم.

### **مفهوم سوم: Args**

هر دستور می‌تواند ورودی‌های خودش را داشته باشد.

مثلاً:

```
task delete 10
```

عدد `10` آرگومان دستور Delete است.

## **۴. پیاده‌سازی ساختار اولیه**

ساختار را کمی تکمیل می‌کنیم:

```
src/
├── main.rs
├── cli/
│   ├── mod.rs
│   ├── commands.rs
│   └── handlers.rs
├── task/
│   ├── mod.rs
│   └── service.rs
├── repository/
│   ├── mod.rs
│   └── json_repository.rs
└── error.rs
```

### **فایل اول:** `src/cli/commands.rs`

این فایل فقط مسئول تعریف قرارداد ورودی CLI است.

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "task")]
#[command(version = "0.1.0")]
#[command(about = "A simple task manager")]
pub struct Cli {
    #[command(subcommand)]
    pub command: Commands,
}

#[derive(Subcommand)]
pub enum Commands {
    Add {
        title: String,
    },

    List,

    Show {
        id: u64,
    },

    Complete {
        id: u64,
    },

    Delete {
        id: u64,
    },
}
```

چند نکته مهم:

**۱. چرا** `struct Cli` **داریم؟**

چون می‌خواهیم تمام ورودی‌های اصلی برنامه در یک ساختار جمع شوند.

**۲. چرا** `enum Commands` **داریم؟**

چون دستورهای برنامه محدود و مشخص هستند. کاربر نمی‌تواند یک دستور ناشناخته را به‌عنوان یکی از حالت‌های معتبر برنامه وارد کند.

**۳. چرا** `#[command(subcommand)]` **داریم؟**

به Clap می‌گوییم فیلد `command` باید یکی از حالت‌های Enum باشد.

**۴. چرا** `title: String` **و** `id: u64` **داریم؟**

چون هر دستور ورودی متفاوتی دارد. Clap بر اساس نوع داده، ورودی را تبدیل و اعتبارسنجی اولیه می‌کند.

### **فایل دوم:** `src/cli/mod.rs`

```
pub mod commands;
pub mod handlers;
```

این فایل ماژول‌های بخش CLI را در دسترس قرار می‌دهد.

### **فایل سوم:** `src/cli/handlers.rs`

```rust
use clap::Parser;

use super::commands::{Cli, Commands};

pub fn run() {
    let cli = Cli::parse();

    match cli.command {
        Commands::Add { title } => {
            println!("Adding task: {title}");
        }

        Commands::List => {
            println!("Listing tasks");
        }

        Commands::Show { id } => {
            println!("Showing task: {id}");
        }

        Commands::Complete { id } => {
            println!("Completing task: {id}");
        }

        Commands::Delete { id } => {
            println!("Deleting task: {id}");
        }
    }
}
```

اینجا اتفاق مهمی می‌افتد:

```
let cli = Cli::parse();
```

Clap ورودی ترمینال را می‌خواند و یک نمونه از `Cli` می‌سازد.

بعد:

```
match cli.command
```

مشخص می‌کند کاربر کدام دستور را انتخاب کرده است.

این همان مرحله Dispatch است؛ یعنی هدایت درخواست به عملیات مناسب.

فعلاً فقط پیام چاپ می‌کنیم. در مرحله بعد هر شاخه را به متد مناسب `TaskService` متصل می‌کنیم.

### **فایل چهارم:** `src/main.rs`

```rust
mod cli;

fn main() {
    cli::handlers::run();
}
```

دقت کن که `main` تقریباً هیچ مسئولیتی ندارد.

این یک تصمیم معماری مهم است: نقطه ورود برنامه باید تا حد امکان ساده باقی بماند.

## **۵. اجرای برنامه و آزمایش**

از ریشه پروژه اجرا کن:

```
cargo run -- add "Learn Rust"
```

خروجی:

```
Adding task: Learn Rust
```

لیست دستورها:

```
cargo run -- --help
```

راهنمای یک دستور خاص:

```
cargo run -- add --help
```

چند آزمایش دیگر:

```
cargo run -- list

cargo run -- show 10

cargo run -- complete 10

cargo run -- delete 10
```

## **۶. جریان واقعی اجرای برنامه**

این مسیر را خوب درک کن:

1. کاربر دستور را وارد می‌کند.
    
2. `Cli::parse()` ورودی را دریافت می‌کند.
    
3. Clap ورودی را به یکی از Variantهای `Commands` تبدیل می‌کند.
    
4. `match` دستور را تشخیص می‌دهد.
    
5. Handler درخواست را به Service منتقل می‌کند.
    
6. Service با Repository ارتباط می‌گیرد.
    

نکته معماری: Handler نباید قوانین کسب‌وکار را پیاده‌سازی کند. فقط باید ورودی CLI را به عملیات Service تبدیل کند.

## **۷. تمرین برای تثبیت یادگیری**

فعلاً سراغ امکانات پیشرفته Clap نرو. ابتدا این سه مفهوم را کاملاً درک کن:

|مفهوم|کاربرد|
|---|---|
|`Parser`|تجزیه ورودی اصلی|
|`Subcommand`|تعریف دستورهای برنامه|
|`Args`|تعریف ورودی‌های هر دستور|

سه تمرین:

1. دستور `Update` را به Enum اضافه کن که `id` و `title` دریافت کند.
    
2. دستور `Add` را طوری تغییر بده که اولویت Task را هم دریافت کند.
    
3. دستور `List` را با یک گزینه اختیاری برای فیلتر وضعیت توسعه بده.
    

برای تمرین دوم می‌توانی بعداً از `ValueEnum` استفاده کنی تا کاربر فقط مقادیر مجاز مثل `low`، `medium` و `high` را وارد کند.

**مسیر یادگیری بعدی ما:**

- `#[arg(short, long)]`
    
- تفاوت Positional Arguments و Named Arguments
    
- `Option<T>` برای ورودی‌های اختیاری
    
- `ValueEnum` برای انتخاب مقادیر محدود
    
- `default_value` برای مقادیر پیش‌فرض
    

فعلاً این ساختار را پیاده‌سازی کن. وقتی تمام شد، کد `commands.rs` را بفرست تا بررسی کنیم و بعد سراغ Argumentها برویم.