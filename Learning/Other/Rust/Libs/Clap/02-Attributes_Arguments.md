درست است. فعلاً تمام تمرکزمان روی خود کتابخانه `clap` است. نه معماری چندلایه، نه Service، نه Repository و نه پوشه‌بندی.

می‌خواهیم ابتدا ابزارهای Clap را بشناسی، بفهمی هرکدام چه مشکلی را حل می‌کنند و بتوانی با آن‌ها CLI حرفه‌ای بسازی. تمام مثال‌های اولیه را داخل `main.rs` می‌نویسیم.

# **نقشه یادگیری Clap در Rust**

مسیر را به ۶ مرحله تقسیم می‌کنیم:

1. **مرحله ۱: مبانی CLI و Clap**
    
    `Parser`، `Subcommand`، `Args`، `parse()` و ساختار اولیه دستورات.
    
    شروع از اینجا
2. **مرحله ۲: Arguments و Attributes**
    
    `short`، `long`، `default_value`، `required`، `value_name`، `help` و انواع ورودی.
    
3. **مرحله ۳: انواع داده و اعتبارسنجی**
    
    `Option`، `bool`، `Vec`، `ValueEnum`، محدودیت مقادیر و اعتبارسنجی ورودی.
    
4. **مرحله ۴: ابزارهای حرفه‌ای Clap**
    
    Nested Subcommands، گروه‌بندی Argumentها، Conflict، Requires، Flatten و Global Arguments.
    
5. **مرحله ۵: مدیریت خروجی و خطا**
    
    `try_parse()`، `try_parse_from()`، مدیریت خطا، Exit Code و تست CLI.
    
6. **مرحله ۶: پروژه‌های عملی**
    
    ساخت چند CLI واقعی و در نهایت Task Manager حرفه‌ای.
    

# **مرحله اول: درک مبانی Clap**

## **۱. اصلاً CLI چگونه کار می‌کند؟**

CLI مخفف Command Line Interface است.

فرض کن برنامه‌ای به نام `task` داری و کاربر این دستور را وارد می‌کند:

```
task add "Learn Rust"
```

این دستور از چند قسمت تشکیل شده:

|قسمت|مفهوم|
|---|---|
|`task`|نام برنامه|
|`add`|دستور یا Subcommand|
|`"Learn Rust"`|آرگومان یا Argument|

کار Clap این است که این ورودی‌ها را دریافت کند، ساختارشان را تشخیص دهد و به داده‌های قابل استفاده در Rust تبدیل کند.

بدون Clap باید خودت با `std::env::args()` ورودی‌ها را بخوانی و بررسی کنی.

اما Clap این کار را با ابزارهای مشخص انجام می‌دهد.

## **۲. نصب Clap**

در پروژه Rust خودت:

```
cargo add clap --features derive
```

چرا `derive`؟

چون می‌خواهیم با Attributeها و Struct و Enum دستورهای CLI بسازیم.

Clap دو API اصلی دارد:

- `Derive API`: تعریف CLI با Struct و Enum و Attribute.
    
- `Builder API`: تعریف CLI با متدهایی مانند `Command::new()` و `Arg::new()`.
    

فعلاً فقط Derive API را یاد می‌گیریم.

## **۳. اولین ابزار: Parser**

اولین مفهوم مهم Clap، `Parser` است.

یک مثال ساده:

فایل `main.rs`:

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    name: String,
}

fn main() {
    let cli = Cli::parse();

    println!("Hello {}", cli.name);
}
```

اجرا:

```
cargo run -- Ali
```

خروجی:

```
Hello Ali
```

حالا ببین چه اتفاقی افتاد.

### **درک کد**

**قسمت اول:**

```rust
use clap::Parser;
```

Trait مربوط به Parser را وارد کردیم.

**قسمت دوم:**

```rust
#[derive(Parser)]
```

به Rust می‌گوییم برای این Struct پیاده‌سازی Parser را از Clap تولید کند.

در نتیجه متدهایی مثل `parse()` در اختیارمان قرار می‌گیرند.

**قسمت سوم:**

```rust
struct Cli {
    name: String,
}
```

این Struct قرارداد ورودی برنامه ماست.

یعنی Clap می‌داند باید یک مقدار String برای فیلد `name` دریافت کند.

**قسمت چهارم:**

```rust
let cli = Cli::parse();
```

اینجا Clap آرگومان‌های ورودی را می‌خواند و یک نمونه از `Cli` می‌سازد.

نکته مهم: `parse()` در صورت نامعتبر بودن ورودی، پیام خطا و راهنمای استفاده را نمایش می‌دهد و اجرای برنامه را متوقف می‌کند.

## **۴. Attribute چیست؟**

یکی از مهم‌ترین بخش‌های Clap، Attributeها هستند.

Attributeها تنظیماتی هستند که رفتار Parser و فیلدهای ورودی را مشخص می‌کنند.

مثلاً:

```rust
#[derive(Parser)]
#[command(name = "myapp")]
struct Cli {
    #[arg(short)]
    name: String,
}
```

اینجا دو Attribute متفاوت داریم:

|Attribute|کاربرد|
|---|---|
|`#[command(...)]`|تنظیمات مربوط به خود برنامه یا دستور|
|`#[arg(...)]`|تنظیمات مربوط به یک Argument|

این تفاوت را از همین ابتدا خوب یاد بگیر.

### **Attributeهای مهم Command**

|Attribute|کاربرد|
|---|---|
|`name`|نام CLI|
|`version`|نسخه برنامه|
|`about`|توضیح کوتاه برنامه|
|`long_about`|توضیح کامل‌تر|
|`author`|نویسنده|
|`subcommand_required`|اجباری کردن انتخاب Subcommand|
|`arg_required_else_help`|نمایش Help در صورت نبود آرگومان|

مثال:

```rust
use clap::Parser;

#[derive(Parser)]
#[command(
    name = "task",
    version = "1.0.0",
    about = "Task management CLI",
    author = "Rust Developer"
)]
struct Cli {
    name: String,
}

fn main() {
    let cli = Cli::parse();

    println!("Task: {}", cli.name);
}
```

حالا:

```
cargo run -- --help
```

Clap خودش راهنمای برنامه را تولید می‌کند.

## **۵. Attributeهای مهم Arg**

این Attributeها برای تعریف ورودی‌ها هستند:

|Attribute|کاربرد|مثال|
|---|---|---|
|`short`|ورودی کوتاه|`-n`|
|`long`|ورودی بلند|`--name`|
|`help`|توضیح ورودی|متن راهنما|
|`value_name`|نام نمایشی مقدار|`NAME`|
|`default_value`|مقدار پیش‌فرض|`"guest"`|
|`required`|اجباری بودن|`true`|
|`hide`|مخفی کردن از Help|`true`|
|`multiple`|دریافت چند مقدار|در نسخه‌های جدید از نوع داده و تنظیمات مربوطه استفاده می‌کنیم|

حالا چند مورد را عملی کنیم.

## **۶. تفاوت Positional و Named Arguments**

این مفهوم برای ساخت CLI حرفه‌ای بسیار مهم است.

### **Positional Argument**

ورودی‌ای که جایگاه آن مشخص می‌کند متعلق به کدام فیلد است.

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    name: String,
}

fn main() {
    let cli = Cli::parse();

    println!("{}", cli.name);
}
```

اجرا:

```
cargo run -- Ali
```

اینجا `Ali` بدون هیچ علامتی به فیلد `name` اختصاص پیدا می‌کند.

### **Named Argument**

ورودی‌ای که با نام مشخص می‌شود.

```rust
use clap::Parser;

#[derive(Parser)]
struct Cli {
    #[arg(short, long)]
    name: String,
}

fn main() {
    let cli = Cli::parse();

    println!("{}", cli.name);
}
```

اجرا:

```
cargo run -- --name Ali
```

یا:

```
cargo run -- -n Ali
```

چرا این اتفاق افتاد؟

- `short` نام کوتاه `-n` را ایجاد می‌کند.
    
- `long` نام بلند `--name` را ایجاد می‌کند.
    

اگر این دو را ننویسی، فیلد به‌صورت Positional تعریف می‌شود.

## **۷. اولین پروژه کوچک: User CLI**

حالا می‌خواهیم چند مفهوم را کنار هم قرار دهیم.

هدف این است که کاربر بتواند مشخصات یک کاربر را به برنامه بدهد.

کد کامل را فعلاً در `main.rs` بنویس:

```rust
use clap::Parser;

#[derive(Parser)]
#[command(
    name = "user-cli",
    version = "1.0.0",
    about = "User management CLI"
)]
struct Cli {
    #[arg(short, long, help = "User name")]
    name: String,

    #[arg(short, long, help = "User age")]
    age: u8,

    #[arg(short, long, default_value = "guest")]
    role: String,
}

fn main() {
    let cli = Cli::parse();

    println!("Name: {}", cli.name);
    println!("Age: {}", cli.age);
    println!("Role: {}", cli.role);
}
```

اجرا:

```
cargo run -- --name Ali --age 25
```

خروجی:

```
Name: Ali
Age: 25
Role: guest
```

و اگر نقش را مشخص کنی:

```
cargo run -- --name Ali --age 25 --role admin
```

خروجی:

```
Name: Ali
Age: 25
Role: admin
```

اینجا سه مفهوم را به‌صورت عملی استفاده کردیم:

1. Named Arguments
    
2. Type Parsing
    
3. Default Value
    

Clap خودش String و عدد را به نوع مناسب تبدیل می‌کند. مثلاً اگر برای `age` مقدار غیرعددی وارد کنی، خطای ورودی دریافت می‌کنی.

# **۸. تمرین تو**

قبل از رفتن به Subcommandها، باید همین مبانی را تثبیت کنی.

یک برنامه CLI برای مدیریت اطلاعات کتاب بساز.

شرایط:

- نام کتاب اجباری باشد.
    
- نام نویسنده اجباری باشد.
    
- سال انتشار با `u16` دریافت شود.
    
- دسته‌بندی مقدار پیش‌فرض `general` داشته باشد.
    
- برای ورودی‌ها از `short` و `long` استفاده کن.
    
- برای برنامه `name`، `version` و `about` تعریف کن.
    

نمونه اجرای مورد انتظار:

```
cargo run -- \
    --title "The Rust Book" \
    --author "Steve Klabnik" \
    --year 2025
```

## **قبل از ادامه، این سه سؤال را جواب بده:**

**آزمون مبانی Clap**

0 از ۳

**1****.** **وظیفه اصلی #[derive(Parser)] چیست؟**

ساخت خودکار پیاده‌سازی Parser برای Struct
ذخیره اطلاعات در فایل
اجرای دستورات CLI

**2****.** **تفاوت short و long چیست؟**

هیچ تفاوتی ندارند
short برای -n و long برای --name است
short برای عدد و long برای String است

**3****.** **اگر یک فیلد String بدون #[arg(short, long)] تعریف شود چه اتفاقی می‌افتد؟**

به‌صورت Positional Argument دریافت می‌شود
به‌صورت اختیاری دریافت می‌شود
Clap آن را نادیده می‌گیرد

شروع مجدد آزمون

**مرحله بعدی ما:** Subcommand و تفاوت `Parser`، `Subcommand` و `Args`؛ با ساخت یک CLI واقعی شبیه Git که دستورهای `init`، `add`، `remove` و `list` دارد.

فعلاً پوشه‌بندی ایجاد نکن. تا وقتی ابزارهای Clap را نشناخته‌ایم، تمام تمرین‌ها در `main.rs` باقی می‌مانند.