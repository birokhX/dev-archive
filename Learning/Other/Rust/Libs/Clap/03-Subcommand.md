بریم سراغ یکی از مهم‌ترین بخش‌های Clap: **Subcommand و طراحی چنددستوری (Multi-command CLI)**.

تا اینجا یاد گرفتی چطور ورودی دریافت کنی. حالا می‌خواهیم برنامه‌ای بسازیم که چندین دستور داشته باشد؛ دقیقاً مثل Git، Docker و Cargo.

# **مرحله دوم: Subcommand و ساختار دستورات**

## **۱. چرا به Subcommand نیاز داریم؟**

فرض کن Task Manager ما این دستورات را دارد:

```
task add "Learn Rust"
task list
task delete 10
task complete 10
```

در واقع `task` یک برنامه است و هرکدام از موارد زیر یک عملیات مستقل هستند:

- `add`
    
- `list`
    
- `delete`
    
- `complete`
    

اگر بخواهیم همه ورودی‌ها را در یک Struct تعریف کنیم، مدیریت آن‌ها دشوار می‌شود.

اینجاست که `Subcommand` وارد می‌شود.

## **۲. اولین Subcommand**

تمام کد را داخل `main.rs` بنویس:

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "task")]
#[command(about = "Task Manager CLI")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Add,
    List,
    Delete,
}

fn main() {
    let cli = Cli::parse();

    match cli.command {
        Commands::Add => {
            println!("Adding task");
        }

        Commands::List => {
            println!("Listing tasks");
        }

        Commands::Delete => {
            println!("Deleting task");
        }
    }
}
```

اجرا:

```
cargo run -- add
cargo run -- list
cargo run -- delete
```

### **درک ساختار**

سه قسمت مهم داریم:

**۱. Parser**

```rust
#[derive(Parser)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}
```

این Struct ورودی اصلی برنامه را تعریف می‌کند.

**۲. Subcommand**

```rust
#[derive(Subcommand)]
enum Commands {
    Add,
    List,
    Delete,
}
```

هر Variant یک دستور معتبر برنامه است.

**۳. Dispatch**

```rust
match cli.command
```

اینجا تشخیص می‌دهیم کدام دستور انتخاب شده است.

نکته: `Subcommand` خودش یک Trait است که Clap برای Enum پیاده‌سازی می‌کند.

## **۳. اضافه کردن Argument به Subcommand**

حالا می‌خواهیم کاربر بتواند عنوان Task را هنگام ساخت آن ارسال کند.

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "task")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Add {
        title: String,
    },

    List,

    Delete {
        id: u64,
    },
}

fn main() {
    let cli = Cli::parse();

    match cli.command {
        Commands::Add { title } => {
            println!("New task: {title}");
        }

        Commands::List => {
            println!("Listing tasks");
        }

        Commands::Delete { id } => {
            println!("Deleting task: {id}");
        }
    }
}
```

حالا:

```
cargo run -- add "Learn Rust"
```

یا:

```
cargo run -- delete 10
```

دقت کن که `title` و `id` هرکدام متعلق به دستور خودشان هستند.

این یکی از مهم‌ترین ویژگی‌های طراحی CLI است: هر دستور ورودی‌های مستقل خودش را دارد.

## **۴. تفاوت Argument و Option**

این دو مفهوم را با هم اشتباه نگیر.

### **Argument موقعیتی**

```rust
Add {
    title: String,
}
```

اجرا:

```rust
task add "Learn Rust"
```

کاربر باید مقدار را در جایگاه مشخص وارد کند.

### **Option نام‌دار**

```rust
Add {
    #[arg(short, long)]
    title: String,
}
```

اجرا:

```bash
task add --title "Learn Rust"
```

یا:

```bash
task add -t "Learn Rust"
```

پس هر دو می‌توانند مقدار دریافت کنند، اما شیوه ورود اطلاعات متفاوت است.

# **۵. Attributeهای مهم Subcommand**

حالا سراغ Attributeهایی برویم که در CLIهای حرفه‌ای زیاد استفاده می‌شوند.

|Attribute|کاربرد|
|---|---|
|`#[command(subcommand)]`|معرفی فیلد Subcommand در Parser|
|`#[command(name = "...")]`|تعیین نام دستور|
|`#[command(about = "...")]`|توضیح دستور|
|`#[command(alias = "...")]`|تعریف نام جایگزین|
|`#[command(visible_alias = "...")]`|نام جایگزین قابل مشاهده در Help|
|`#[command(flatten)]`|ترکیب ورودی‌های یک Struct دیگر|
|`#[command(subcommand_required = true)]`|اجباری کردن انتخاب دستور|

یک مثال:

```rust
#[derive(Subcommand)]
enum Commands {
    #[command(about = "Create a new task", alias = "new")]
    Add {
        title: String,
    },

    #[command(about = "Display all tasks")]
    List,
}
```

حالا کاربر می‌تواند هر دو را اجرا کند:

```
task add "Learn Rust"
task new "Learn Rust"
```

اما `new` در Help نمایش داده نمی‌شود؛ چون `alias` مخفی است.

اگر بخواهی جایگزین در Help نمایش داده شود:

```
#[command(visible_alias = "new")]
```

# **۶. مفهوم Nested Subcommands**

این بخش برای CLIهای بزرگ بسیار کاربردی است.

مثلاً Docker:

```bash
docker container list
docker container stop 10
docker image list
docker image remove nginx
```

اینجا Subcommand داخل Subcommand داریم.

در Clap به این ساختار Nested Subcommands می‌گوییم.

مثال:

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Task {
        #[command(subcommand)]
        action: TaskCommands,
    },

    User {
        #[command(subcommand)]
        action: UserCommands,
    },
}

#[derive(Subcommand)]
enum TaskCommands {
    Add {
        title: String,
    },

    List,

    Delete {
        id: u64,
    },
}

#[derive(Subcommand)]
enum UserCommands {
    Create {
        name: String,
    },

    Delete {
        id: u64,
    },
}

fn main() {
    let cli = Cli::parse();

    match cli.command {
        Commands::Task { action } => {
            match action {
                TaskCommands::Add { title } => {
                    println!("Adding task: {title}");
                }

                TaskCommands::List => {
                    println!("Listing tasks");
                }

                TaskCommands::Delete { id } => {
                    println!("Deleting task: {id}");
                }
            }
        }

        Commands::User { action } => {
            match action {
                UserCommands::Create { name } => {
                    println!("Creating user: {name}");
                }

                UserCommands::Delete { id } => {
                    println!("Deleting user: {id}");
                }
            }
        }
    }
}
```

اجرا:

```
cargo run -- task add "Learn Rust"

cargo run -- task list

cargo run -- user create Ali

cargo run -- user delete 10
```

نکته مهم: Nested Subcommand زمانی ارزشمند است که برنامه چند حوزه عملیاتی مستقل داشته باشد. برای یک CLI کوچک، بی‌دلیل عمق دستورات را زیاد نکن.

# **۷. تفاوت Parser، Subcommand و Args**

این سه مفهوم باید کاملاً برایت روشن باشند:

|ابزار|وظیفه|
|---|---|
|`Parser`|دریافت و تجزیه ورودی اصلی|
|`Subcommand`|تعریف عملیات مختلف|
|`Args`|تعریف ورودی‌های هر عملیات|

مثلاً در:

```
task add --title "Learn Rust"
```

- `task` توسط Parser مدیریت می‌شود.
    
- `add` یک Subcommand است.
    
- `--title` یک Option است.
    
- `"Learn Rust"` مقدار Option است.
    

# **۸. پروژه عملی: File Manager CLI**

حالا یک پروژه کوچک‌تر از Task Manager می‌سازیم تا Subcommandها را بهتر درک کنی.

هدف: یک CLI برای مدیریت فایل‌ها.

دستورهای مورد نیاز:

```
filex create report.txt

filex delete report.txt

filex rename old.txt new.txt

filex list
```

ساختار اولیه:

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(
    name = "filex",
    version = "1.0.0",
    about = "File Manager CLI"
)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Create {
        filename: String,
    },

    Delete {
        filename: String,
    },

    Rename {
        old_name: String,
        new_name: String,
    },

    List,
}

fn main() {
    let cli = Cli::parse();

    match cli.command {
        Commands::Create { filename } => {
            println!("Create: {filename}");
        }

        Commands::Delete { filename } => {
            println!("Delete: {filename}");
        }

        Commands::Rename {
            old_name,
            new_name,
        } => {
            println!("Rename: {old_name} -> {new_name}");
        }

        Commands::List => {
            println!("List files");
        }
    }
}
```

فعلاً قرار نیست واقعاً فایل بسازی یا حذف کنی. هدف یادگیری ساختار ورودی CLI است.

# **۹. تمرین تو**

سه قابلیت به همین پروژه اضافه کن:

1. دستور `copy` که دو ورودی `source` و `destination` بگیرد.
    
2. برای `create` یک Option به نام `--force` با نوع `bool` اضافه کن.
    
3. برای دستور `list` یک Alias به نام `ls` تعریف کن.
    

نمونه خروجی مورد انتظار:

```
filex copy a.txt b.txt

filex create report.txt --force

filex ls
```

## **چک درک مفاهیم**

**آزمون مرحله دوم**

**1****.** **برای تعریف چند دستور مستقل از چه ابزاری استفاده می‌کنیم؟**

Parser
Subcommand
default_value

**2****.** **برای ساخت Nested Subcommand چه کاری لازم است؟**

تعریف یک Enum داخل Enum دیگر
استفاده از String به‌جای Enum
استفاده از default_value

**3****.** **تفاوت alias و visible_alias چیست؟**

هیچ تفاوتی ندارند
alias در Help مخفی است، visible_alias نمایش داده می‌شود
alias فقط برای عدد است

**مرحله بعدی:** Arguments پیشرفته؛ شامل `Option`، `Vec`، `bool`، `short`، `long`، `num_args`، `value_delimiter` و `ValueEnum`. این بخش جایی است که کنترل دقیق ورودی‌های CLI را یاد می‌گیری.