# **مرحله سوم: Arguments پیشرفته در Clap**

در این مرحله یاد می‌گیری چطور ورودی‌های CLI را دقیق کنترل کنی؛ از ورودی اختیاری و چندمقداری گرفته تا انتخاب محدود، مقدار پیش‌فرض و اعتبارسنجی.

تمام مثال‌ها همچنان داخل `main.rs` هستند.

## **۱. ورودی اختیاری با Option**

فرض کن دستور ساخت Task این است:

```bash
task add "Learn Rust"
```

می‌خواهیم کاربر بتواند اولویت را هم مشخص کند، اما اجباری نباشد.

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    title: String,

    #[arg(long)]
    priority: Option<String>,
}

fn main() {
    let cli = Cli::parse();

    println!("Title: {}", cli.title);

    match cli.priority {
        Some(priority) => println!("Priority: {priority}"),
        None => println!("Priority not specified"),
    }
}
```

اجرا:

```
cargo run -- "Learn Rust"
cargo run -- "Learn Rust" --priority high
```

**درک مهم:**

`Option<T>` یعنی ممکن است مقدار داشته باشیم یا نداشته باشیم.

- `Some(value)` یعنی مقدار ارسال شده است.
    
- `None` یعنی مقدار ارسال نشده است.
    

نکته: `Option<T>` به‌تنهایی به معنی اختیاری بودن تمام شکل‌های ورودی نیست؛ در این مثال چون یک Option نام‌دار داریم، Clap نبود آن را می‌پذیرد.

## **۲. مقدار پیش‌فرض با default_value**

گاهی نمی‌خواهیم مقدار `None` داشته باشیم. می‌خواهیم اگر کاربر چیزی ارسال نکرد، مقدار مشخصی استفاده شود.

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    #[arg(long, default_value = "medium")]
    priority: String,
}

fn main() {
    let cli = Cli::parse();

    println!("Priority: {}", cli.priority);
}
```

اجرا:

```
cargo run
```

خروجی:

```
Priority: medium
```

اگر کاربر مقدار بدهد:

```
cargo run -- --priority high
```

خروجی:

```
Priority: high
```

تفاوت این دو را حفظ کن:

|Option|default_value|
|---|---|
|نبود مقدار به شکل None|نبود مقدار با جایگزین پیش‌فرض|
|مناسب داده واقعاً اختیاری|مناسب داده دارای مقدار پیش‌فرض|

## **۳. ورودی Boolean**

یکی از کاربردی‌ترین قابلیت‌های CLI، Flag است.

مثلاً:

```bash
task add "Learn Rust" --force
```

این دستور یک حالت روشن یا خاموش دارد.

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    title: String,

    #[arg(long)]
    force: bool,
}

fn main() {
    let cli = Cli::parse();

    println!("Title: {}", cli.title);
    println!("Force: {}", cli.force);
}
```

اجرا:

```
cargo run -- "Learn Rust"
```

خروجی:

```
Force: false
```

با Flag:

```
cargo run -- "Learn Rust" --force
```

خروجی:

```
Force: true
```

**نکته:** Boolean به شکل Flag طراحی شده است؛ یعنی معمولاً لازم نیست کاربر `true` یا `false` وارد کند.

اگر بخواهی گزینه‌ای داشته باشی که بتواند هم فعال و هم غیرفعال شود، می‌توانی از `ArgAction::Set` استفاده کنی:

```rust
use clap::{ArgAction, Parser};

#[derive(Parser)]
struct Cli {
    #[arg(long, action = ArgAction::Set)]
    enabled: bool,
}
```

حالا:

```
cargo run -- --enabled true
cargo run -- --enabled false
```

## **۴. دریافت چند مقدار با Vec**

فرض کن کاربر می‌خواهد چند Task را به‌صورت هم‌زمان ایجاد کند.

```bash
task add Rust Docker Laravel
```

برای این کار از `Vec<T>` استفاده می‌کنیم.

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    #[arg(required = true, num_args = 1..)]
    tasks: Vec<String>,
}

fn main() {
    let cli = Cli::parse();

    for task in cli.tasks {
        println!("Task: {task}");
    }
}
```

اجرا:

```
cargo run -- Rust Docker Laravel
```

خروجی:

```
Task: Rust
Task: Docker
Task: Laravel
```

اینجا دو مفهوم مهم داریم:

- `Vec<String>`: ذخیره چند مقدار.
    
- `num_args = 1..`: حداقل یک مقدار و امکان دریافت تعداد بیشتر.
    

اگر بخواهی حداکثر سه مقدار بگیری:

```rust
#[arg(num_args = 1..=3)]
tasks: Vec<String>,
```

## **۵. دریافت چند مقدار با value_delimiter**

گاهی کاربر ترجیح می‌دهد چند مقدار را با کاما ارسال کند:

```
task add --tags rust,docker,laravel
```

کد:

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    #[arg(long, value_delimiter = ',')]
    tags: Vec<String>,
}

fn main() {
    let cli = Cli::parse();

    println!("{:?}", cli.tags);
}
```

خروجی:

```
["rust", "docker", "laravel"]
```

تفاوت:

- `num_args`: تعداد Argumentهایی که Clap می‌پذیرد.
    
- `value_delimiter`: یک مقدار ورودی را بر اساس جداکننده به چند مقدار تبدیل می‌کند.
    

## **۶. محدود کردن مقادیر با ValueEnum**

این قسمت برای Task Manager بسیار مهم است.

فرض کن اولویت Task فقط می‌تواند یکی از این سه مقدار باشد:

- low
    
- medium
    
- high
    

اگر از `String` استفاده کنی، کاربر می‌تواند مقدار نامعتبری مثل `super-high` وارد کند.

راه بهتر: `ValueEnum`.

```rust
use clap::{Parser, ValueEnum};

#[derive(Parser)]
struct Cli {
    #[arg(long, value_enum)]
    priority: Priority,
}

#[derive(Debug, Clone, ValueEnum)]
enum Priority {
    Low,
    Medium,
    High,
}

fn main() {
    let cli = Cli::parse();

    println!("{:?}", cli.priority);
}
```

اجرا:

```
cargo run -- --priority high
```

خروجی:

```
High
```

اگر مقدار نامعتبر وارد کنی:

```
cargo run -- --priority urgent
```

Clap خطا می‌دهد و مقادیر معتبر را معرفی می‌کند.

نکته معماری

وقتی مقادیر ورودی محدود و مشخص هستند، از Enum استفاده کن، نه String.

چون Enum امکان ورود مقادیر خارج از مجموعه تعریف‌شده را از همان ابتدا حذف می‌کند.

## **۷. نام نمایشی ورودی با value_name**

این Attribute روی Help تأثیر می‌گذارد.

```
#[arg(long, value_name = "TASK_TITLE")]
title: String,
```

حالا Help چیزی شبیه این نشان می‌دهد:

```
--title <TASK_TITLE>
```

این موضوع برای خوانایی CLI حرفه‌ای اهمیت دارد.

## **۸. اعتبارسنجی ورودی با value_parser**

Clap فقط مسئول دریافت داده نیست؛ می‌تواند ورودی را قبل از رسیدن به منطق برنامه اعتبارسنجی کند.

مثلاً می‌خواهیم سن فقط بین ۱۸ تا ۱۰۰ باشد.

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    #[arg(long, value_parser = clap::value_parser!(u8).range(18..=100))]
    age: u8,
}

fn main() {
    let cli = Cli::parse();

    println!("Age: {}", cli.age);
}
```

اجرا:

```
cargo run -- --age 25
```

اما:

```
cargo run -- --age 15
```

خطا می‌گیری.

چرا؟

چون Clap قبل از تحویل داده به برنامه، محدودیت تعریف‌شده را بررسی می‌کند.

# **۹. جمع‌بندی ابزارهای این مرحله**

|ابزار|کاربرد|
|---|---|
|`Option<T>`|ورودی اختیاری|
|`default_value`|مقدار پیش‌فرض|
|`bool`|Flag|
|`Vec<T>`|چند مقدار|
|`num_args`|کنترل تعداد مقادیر|
|`value_delimiter`|جدا کردن مقادیر|
|`ValueEnum`|محدود کردن انتخاب‌ها|
|`value_name`|نام نمایشی ورودی|
|`value_parser`|اعتبارسنجی و تبدیل ورودی|
|`ArgAction::Set`|دریافت مقدار صریح برای Flag|

# **۱۰. پروژه عملی: Task CLI**

حالا می‌خواهیم آموخته‌ها را در یک پروژه کوچک ترکیب کنیم.

**مشخصات پروژه**

نام: `task-cli`

هدف: دریافت اطلاعات Task از ترمینال.

ورودی‌های موردنیاز:

- `title`: اجباری و String
    
- `priority`: از نوع ValueEnum
    
- `tags`: چند مقدار با Vec
    
- `description`: اختیاری
    
- `completed`: از نوع bool
    
- `estimate`: مقدار عددی اختیاری

نمونه اجرای مورد انتظار:

```
cargo run -- \
  --title "Learn Clap" \
  --priority high \
  --tags rust,cli,learning \
  --description "Learn advanced arguments" \
  --completed \
  --estimate 120
```

فعلاً فقط ورودی‌ها را دریافت کن و چاپ کن. هنوز نیازی به ذخیره‌سازی نداریم.

## **تمرین مفهومی**

قبل از کدنویسی، به این سه سؤال جواب بده:

**1****.** **برای دریافت چند مقدار با یک ورودی نام‌دار مانند --tags rust,docker چه ترکیبی مناسب است؟**

String + default_value
Vec<String> + value_delimiter
Option<bool>

**2****.** **چه زمانی ValueEnum بهتر از String است؟**

وقتی مقدارهای مجاز محدود و مشخص هستند
وقتی هر متنی مجاز است
وقتی مقدار ورودی اختیاری است

**3****.** **تفاوت num_args = 1.. و value_delimiter چیست؟**

هر دو دقیقاً یک کار می‌کنند
اولی تعداد آرگومان‌ها را کنترل می‌کند، دومی مقدار را بر اساس جداکننده تقسیم می‌کند
اولی فقط برای bool است

**مرحله بعدی:** ابزارهای کنترل رفتار Argumentها: `required`، `conflicts_with`، `requires`، `exclusive`، `group`، `ArgGroup` و `ArgAction`. این‌ها کمک می‌کنند CLI تو فقط ورودی نگیرد، بلکه قوانین استفاده از دستورها را هم به‌درستی enforce کند.