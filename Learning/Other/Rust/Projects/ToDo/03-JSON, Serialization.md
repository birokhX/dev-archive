کدت درست است و مهم‌تر اینکه چند مفهوم را به‌درستی ترکیب کرده‌ای. از `Result`، `?`، `Path`، ساخت پوشه، `OpenOptions` و خواندن فایل استفاده کرده‌ای.

چند نکته فنی:

1. `Path::new` فقط یک مسیر می‌سازد؛ فایل یا پوشه‌ای ایجاد نمی‌کند.
    
2. `path.parent()` مسیر پوشه والد را می‌دهد.
    
3. `create_dir_all` پوشه‌های موردنیاز را ایجاد می‌کند؛ اگر از قبل وجود داشته باشند مشکلی ندارد.
    
4. `append(true)` باعث می‌شود اجرای مجدد برنامه متن قبلی را حذف نکند.
    
5. `write_all` و `writeln!` هر دو روی فایل می‌نویسند؛ دومی در انتهای متن خط جدید اضافه می‌کند.
    
6. `read_to_string` فایل را دوباره از ابتدا می‌خواند.
    

یک نکته ظریف: اگر تابع را چند بار اجرا کنی، اطلاعات تکراری به فایل اضافه می‌شوند. این رفتار با توجه به استفاده از Append طبیعی است.

برای کامل‌تر شدن کد، Importها باید شامل این موارد باشند:

```rust
use std::{
    fs::{self, OpenOptions},
    io::Write,
    path::Path,
};
```

یک نکته حرفه‌ای دیگر: اگر فایل را برای نوشتن باز کنی و بعد با یک عملیات مستقل بخوانی، مثل کاری که انجام داده‌ای، مشکلی وجود ندارد. اما اگر بخواهی با همان `File` هم بخوانی و هم بنویسی، باید تنظیمات `read(true)` و مدیریت موقعیت Cursor را هم در نظر بگیری.

حالا برویم سراغ بخش اصلی ذخیره‌سازی پروژه.

# **مرحله ششم: JSON و Serialization در Rust**

## **۱. JSON دقیقاً چیست؟**

JSON مخفف JavaScript Object Notation است.

یک قالب استاندارد برای نمایش و انتقال داده‌هاست.

مثلاً اطلاعات یک Task:

```json
{
  "id": 1,
  "title": "Learn Rust",
  "completed": false
}
```

JSON زبان برنامه‌نویسی نیست؛ یک Data Format است.

یعنی زبان‌های مختلف مثل Rust، PHP، JavaScript، Python و Go می‌توانند اطلاعات را با این قالب مبادله کنند.

این موضوع در توسعه Backend بسیار مهم است؛ چون APIها معمولاً اطلاعات را به‌صورت JSON دریافت و ارسال می‌کنند.

## **۲. ساختار JSON را بشناس**

JSON شش نوع داده اصلی دارد:

|نوع|مثال|معادل تقریبی در Rust|
|---|---|---|
|String|`"Rust"`|`String`|
|Number|`25`|`i32`, `u32`, `f64`|
|Boolean|`true`|`bool`|
|Array|`[1, 2, 3]`|`Vec<T>`|
|Object|`{"id": 1}`|معمولاً `struct`|
|Null|`null`|معمولاً `Option::None`|

دو ساختار اصلی JSON را دقیق‌تر بشناس:

**Object:**

```json
{
    "id": 1,
    "title": "Learn Rust",
    "completed": false
}
```

Object مجموعه‌ای از جفت‌های کلید و مقدار است.

**Array:**

```json
[
    {
        "id": 1,
        "title": "Learn Rust"
    },
    {
        "id": 2,
        "title": "Learn Docker"
    }
]
```

Array مجموعه‌ای از مقادیر است.

در پروژه ما یک Array از Objectها داریم؛ یعنی هر Task یک Object است و تمام Taskها داخل یک Array قرار می‌گیرند.

معادل آن در Rust:

```rust
Vec<Task>
```

این ارتباط را به خاطر بسپار:

![[03-JSON, Serialization_01.png]]
## **۳. Crate چیست؟**

قبل از کار با JSON باید مفهوم Crate را بفهمی.

در Rust به واحدهای کامپایل و توزیع کد، Crate می‌گویند.

به زبان ساده، Crate می‌تواند یک کتابخانه یا یک برنامه اجرایی Rust باشد.

مثلاً:

- `serde`: کتابخانه‌ای برای تبدیل و پردازش داده‌ها.
    
- `serde_json`: کتابخانه‌ای برای کار با JSON.
    
- `tokio`: کتابخانه‌ای برای برنامه‌نویسی Async.
    
- `axum`: فریم‌ورک ساخت Web API.
    

تفاوت مهم:

- `std`: کتابخانه استاندارد Rust است.
    
- `serde`: یک کتابخانه خارجی است.
    
- `serde_json`: یک کتابخانه خارجی دیگر است که از Serde استفاده می‌کند.
    

### **Cargo چه نقشی دارد؟**

Cargo ابزار مدیریت پروژه و وابستگی‌های Rust است.

وقتی یک کتابخانه خارجی نیاز داری، باید آن را به Dependencies پروژه اضافه کنی.

مثلاً:

```bash
cargo add serde --features derive
cargo add serde_json
```

این دو دستور چه می‌کنند؟

**دستور اول:**

```bash
cargo add serde --features derive
```

کتابخانه Serde را اضافه می‌کند و Feature به نام `derive` را فعال می‌کند.

**دستور دوم:**

```bash
cargo add serde_json
```

کتابخانه مخصوص JSON را اضافه می‌کند.

بعد از اجرا، فایل `Cargo.toml` چیزی شبیه این خواهد داشت:

```toml
[dependencies]
serde = { version = "...", features = ["derive"] }
serde_json = "..."
```

نسخه‌های دقیق را Cargo انتخاب می‌کند؛ نیازی نیست دستی نسخه‌ای را حدس بزنی.

دو فایل مهم:

- `Cargo.toml`: مشخصات پروژه و وابستگی‌ها.
    
- `Cargo.lock`: نسخه دقیق وابستگی‌های حل‌شده برای تکرارپذیری Build.
    

نکته: وقتی پروژه را روی سیستم دیگری اجرا کنی، Cargo با استفاده از این فایل‌ها وابستگی‌ها را مدیریت می‌کند.

# **۴. Serde چیست؟**

[GitHub - ImplFerris/LearnRust: Rust Learning Resources](https://images.openai.com/static-rsc-4/AAQezU6cmPhXdEmGz8FMX_mwXERCgDpOUm14t7wmIlEJXa2zTLmISZMQ9hLrS8fYxDHct6Kqq8O0sRZTB8kgDENuypnVugSpGglePSvyxip7v0OlFz0j5BW9oV7rWhonKqkPqbyF9KLqUIYk7Bl9qdJRCWt54bTM9hpzgghVz3Q?purpose=inline)

**Serde**

Serialization and Deserialization Framework

یکی از مهم‌ترین کتابخانه‌های اکوسیستم Rust برای تبدیل داده‌ها.

فرض کن این Struct را داریم:

```rust
struct Task {
    id: u32,
    title: String,
    completed: bool,
}
```

می‌خواهیم آن را به JSON تبدیل کنیم.

بدون یک کتابخانه مناسب باید خودمان:

- فیلدها را استخراج کنیم.
    
- Stringها را مدیریت کنیم.
    
- علامت‌های نقل‌قول را درست قرار دهیم.
    
- Boolean و Number را به قالب JSON تبدیل کنیم.
    
- کاراکترهای خاص را Escape کنیم.
    

این کار هم زمان‌بر است و هم احتمال خطا دارد.

Serde این مسئولیت را مدیریت می‌کند.

دو مفهوم اصلی:

**Serialization**

تبدیل داده Rust به یک قالب قابل انتقال یا ذخیره‌سازی.

```
Rust Struct → JSON
```

**Deserialization**

تبدیل JSON به ساختار داده Rust.

```
JSON → Rust Struct
```

این دو جهت را باید کاملاً از هم تشخیص بدهی.

# **۵. اولین Serialization واقعی**

ابتدا مدل Task را به این شکل تعریف کن:

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
struct Task {
    id: u32,
    title: String,
    completed: bool,
}
```

حالا سه بخش مهم داریم.

**بخش اول:**

```rust
use serde::{Deserialize, Serialize};
```

دو Trait را وارد کرده‌ایم.

**بخش دوم:**

```rust
#[derive(Serialize, Deserialize, Debug)]
```

این Attribute به کامپایلر می‌گوید پیاده‌سازی Traitهای موردنیاز را برای این Struct تولید کند.

- `Serialize`: امکان تبدیل Task به داده قابل سریال‌سازی.
    
- `Deserialize`: امکان ساخت Task از داده سریال‌شده.
    
- `Debug`: امکان نمایش اطلاعات با `{:?}`.
    

یک نکته بسیار مهم: `Serialize` و `Deserialize` خودشان Struct نیستند؛ Trait هستند.

**بخش سوم:**

```rust
struct Task {
    id: u32,
    title: String,
    completed: bool,
}
```

این همان مدل داده‌ای ماست.

حالا کد کامل:

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
struct Task {
    id: u32,
    title: String,
    completed: bool,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let task = Task {
        id: 1,
        title: String::from("Learn Rust"),
        completed: false,
    };

    let json = serde_json::to_string(&task)?;

    println!("{}", json);

    Ok(())
}
```

خروجی:

```json
{"id":1,"title":"Learn Rust","completed":false}
```

حالا مهم‌ترین خط:

```rust
let json = serde_json::to_string(&task)?;
```

این تابع Struct را به JSON تبدیل می‌کند.

نوع خروجی:

```rust
Result<String, serde_json::Error>
```

چرا `Result`؟

چون تبدیل داده هم ممکن است با خطا مواجه شود.

مثلاً ممکن است یک نوع داده قابلیت Serialize شدن را نداشته باشد.

### **چرا Box در Result استفاده کردیم؟**

```rust
Result<(), Box<dyn std::error::Error>>
```

تا الان خروجی توابع ما معمولاً این بود:

```rust
Result<(), std::io::Error>
```

اما حالا دو نوع خطا داریم:

- `std::io::Error`
    
- `serde_json::Error`
    

با `Box<dyn std::error::Error>` می‌توانیم خطاهای مختلفی را از یک تابع برگردانیم.

فعلاً همین درک کافی است؛ بعداً در مبحث Trait Objects و Dynamic Dispatch عمیق‌تر بررسی‌اش می‌کنیم.

# **۶. Serialization برای چند Task**

در پروژه ما فقط یک Task نداریم؛ یک `Vec<Task>` داریم.

پس باید بتوانیم کل Vector را تبدیل کنیم.

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
struct Task {
    id: u32,
    title: String,
    completed: bool,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let tasks = vec![
        Task {
            id: 1,
            title: String::from("Learn Rust"),
            completed: false,
        },
        Task {
            id: 2,
            title: String::from("Learn Laravel"),
            completed: true,
        },
    ];

    let json = serde_json::to_string_pretty(&tasks)?;

    println!("{}", json);

    Ok(())
}
```

خروجی:

```rust
[
  {
    "id": 1,
    "title": "Learn Rust",
    "completed": false
  },
  {
    "id": 2,
    "title": "Learn Laravel",
    "completed": true
  }
]
```

### **تفاوت to_string و to_string_pretty**

|تابع|خروجی|
|---|---|
|`to_string`|JSON فشرده و تک‌خطی|
|`to_string_pretty`|JSON خوانا و چندخطی|

هر دو داده JSON معتبر تولید می‌کنند.

برای ذخیره اطلاعات در فایل، معمولاً `to_string_pretty` خواناتر است؛ البته از نظر عملکرد و حجم، خروجی فشرده می‌تواند مناسب‌تر باشد.

# **۷. Deserialization؛ برگرداندن JSON به Rust**

حالا مسیر معکوس را انجام بدهیم.

فرض کن این JSON را داریم:

```rust
let json = r#"
{
    "id": 1,
    "title": "Learn Rust",
    "completed": false
}
"#;
```

شاید درباره `r#` سؤال داشته باشی.

این یک Raw String Literal است.

یعنی Rust کاراکترهای داخل رشته را بدون تفسیر Escapeهای معمولی دریافت می‌کند.

مثلاً در String معمولی:

```rust
let text = "{\"id\":1}";
```

باید علامت‌های `"` را با `\` فرار بدهیم.

اما در Raw String:

```rust
let text = r#"{"id":1}"#;
```

دیگر نیازی به این کار نیست.

حالا تبدیل JSON به Struct:

```rust
let task: Task = serde_json::from_str(json)?;
```

تابع `from_str` رشته JSON را دریافت می‌کند و تلاش می‌کند یک `Task` از آن بسازد.

نوع خروجی:

```rust
Result<T, serde_json::Error>
```

در مثال ما `T` برابر `Task` است.

یعنی:

```rust
Result<Task, serde_json::Error>
```

کد کامل:

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug)]
struct Task {
    id: u32,
    title: String,
    completed: bool,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let json = r#"
    {
        "id": 1,
        "title": "Learn Rust",
        "completed": false
    }
    "#;

    let task: Task = serde_json::from_str(json)?;

    println!("{:#?}", task);

    Ok(())
}
```

خروجی:

```rust
Task {
    id: 1,
    title: "Learn Rust",
    completed: false,
}
```

نکته مهم:

`{:#?}` فقط برای نمایش Debug با قالب‌بندی خواناتر است. ارتباطی با JSON ندارد.

## **۸. تبدیل JSON Array به Vec**

حالا مهم‌ترین حالت برای پروژه ما:

```rust
let json = r#"
[
    {
        "id": 1,
        "title": "Learn Rust",
        "completed": false
    },
    {
        "id": 2,
        "title": "Learn Docker",
        "completed": true
    }
]
"#;

let tasks: Vec<Task> = serde_json::from_str(json)?;
```

چرا `Vec<Task>`؟

چون JSON ما یک Array است و هر عضو آن باید به یک Task تبدیل شود.

به این شکل:

```
JSON Array
    |
    v
Vec<Task>
    |
    +---- Task 1
    |
    +---- Task 2
```

اگر JSON یک Object باشد ولی ما `Vec<Task>` بخواهیم، Deserialization با خطا مواجه می‌شود؛ چون ساختار JSON با نوع مورد انتظار ما مطابقت ندارد.

این نکته در توسعه API بسیار مهم است: داده ورودی باید با Schema مورد انتظار سازگار باشد.

# **۹. حالا Enum را هم وارد JSON کنیم**

یادت هست برای وضعیت Task یک Enum ساخته بودیم؟

```rust
enum TaskStatus {
    Pending,
    InProgress,
    Completed,
    Cancelled,
}
```

برای اینکه Serde بتواند آن را تبدیل کند، باید Traitهای موردنیاز را اضافه کنیم:

```rust
#[derive(Serialize, Deserialize, Debug)]
enum TaskStatus {
    Pending,
    InProgress,
    Completed,
    Cancelled,
}
```

اما یک نکته جالب وجود دارد.

به‌صورت پیش‌فرض Serde نام Variantها را در JSON حفظ می‌کند.

مثلاً:

```rust
let status = TaskStatus::InProgress;

let json = serde_json::to_string(&status)?;
```

خروجی:

```rust
"InProgress"
```

اگر بخواهیم نام‌ها به شکل استاندارد snake_case ذخیره شوند:

```rust
#[derive(Serialize, Deserialize, Debug)]
#[serde(rename_all = "snake_case")]
enum TaskStatus {
    Pending,
    InProgress,
    Completed,
    Cancelled,
}
```

خروجی:

```rust
"in_progress"
```

این Attribute برای تغییر نام‌گذاری تمام Variantهاست.

حالا مدل نهایی:

```rust
#[derive(Serialize, Deserialize, Debug)]
struct Task {
    id: u32,
    title: String,
    status: TaskStatus,
}
```

JSON:

```json
{
    "id": 1,
    "title": "Learn Rust",
    "status": "pending"
}
```

به این ترتیب وضعیت Task را هم می‌توانیم ذخیره و بازیابی کنیم.

# **۱۰. اتصال JSON به فایل؛ بخش اصلی پروژه**

تا اینجا دو عملیات جدا یاد گرفتیم:

1. خواندن و نوشتن فایل با `std::fs`.
    
2. تبدیل Struct به JSON و برعکس با `serde_json`.
    

حالا این دو را ترکیب می‌کنیم.

معماری عملیات ذخیره‌سازی:

![[03-JSON, Serialization_02.png]]
## **۱۱. ساخت دو تابع اصلی Storage**

فعلاً بدون پیچیده کردن معماری، دو تابع می‌نویسیم:

- `save_tasks`: ذخیره لیست Taskها.
    
- `load_tasks`: خواندن لیست Taskها.
    

کد:

```rust
use serde::{Deserialize, Serialize};
use std::fs;

#[derive(Serialize, Deserialize, Debug)]
struct Task {
    id: u32,
    title: String,
    completed: bool,
}

fn save_tasks(
    tasks: &[Task],
) -> Result<(), Box<dyn std::error::Error>> {

    let json = serde_json::to_string_pretty(tasks)?;

    fs::write("data/tasks.json", json)?;

    Ok(())
}

fn load_tasks() -> Result<Vec<Task>, Box<dyn std::error::Error>> {

    let content = fs::read_to_string("data/tasks.json")?;

    let tasks: Vec<Task> = serde_json::from_str(&content)?;

    Ok(tasks)
}

fn main() -> Result<(), Box<dyn std::error::Error>> {

    let tasks = vec![
        Task {
            id: 1,
            title: String::from("Learn Rust"),
            completed: false,
        },
        Task {
            id: 2,
            title: String::from("Learn Docker"),
            completed: true,
        },
    ];

    save_tasks(&tasks)?;

    let loaded_tasks = load_tasks()?;

    println!("{:#?}", loaded_tasks);

    Ok(())
}
```

### **اینجا چند نکته مهم داریم:**

**چرا save****_****tasks ورودی** `&[Task]` **دارد؟**

```
tasks: &[Task]
```

چون تابع فقط به اطلاعات Taskها نیاز دارد و قرار نیست مالکیت آن‌ها را بگیرد یا Vector را تغییر دهد.

**چرا load****_****tasks خروجی** `Vec<Task>` **دارد؟**

چون تابع باید یک مجموعه Task جدید بسازد و مالکیت آن را به فراخواننده تحویل دهد.

**چرا ابتدا JSON را می‌سازیم و سپس در فایل می‌نویسیم؟**

چون `serde_json` تبدیل داده را انجام می‌دهد و `fs` مسئول ذخیره کردن خروجی روی دیسک است. این جداسازی مسئولیت‌ها طراحی تمیزتری ایجاد می‌کند.

# **۱۲. سه مشکل مهم که باید حل کنیم**

کد بالا کار می‌کند، اما هنوز برای یک برنامه واقعی کامل نیست.

### **مشکل اول: پوشه data وجود ندارد**

`fs::write` فایل را ایجاد می‌کند، ولی پوشه والد را ایجاد نمی‌کند.

پس قبل از ذخیره:

```rust
fs::create_dir_all("data")?;
```

این دستور اگر پوشه وجود نداشته باشد آن را می‌سازد.

### **مشکل دوم: اولین اجرای برنامه**

فرض کن هنوز `tasks.json` ایجاد نشده است.

تابع ما:

```rust
let content = fs::read_to_string("data/tasks.json")?;
```

با خطای `NotFound` مواجه می‌شود.

اما رفتار مورد انتظار ما چیست؟

اگر فایل هنوز وجود ندارد، باید یک لیست خالی برگردانیم:

```rust
fn load_tasks() -> Result<Vec<Task>, Box<dyn std::error::Error>> {
    let content = match fs::read_to_string("data/tasks.json") {
        Ok(content) => content,

        Err(error) if error.kind() == std::io::ErrorKind::NotFound => {
            return Ok(Vec::new());
        }

        Err(error) => return Err(error.into()),
    };

    let tasks = serde_json::from_str(&content)?;

    Ok(tasks)
}
```

اینجا یک مفهوم مهم داریم:

```
error.kind()
```

نوع خطا را بررسی می‌کند.

ما فقط خطای نبودن فایل را به لیست خالی تبدیل می‌کنیم؛ اما خطاهای دیگر را پنهان نمی‌کنیم.

### **مشکل سوم: فایل JSON خراب است**

فرض کن فایل ما به این شکل درآمده:

```
{
    "id": 1,
    "title":
}
```

این JSON معتبر نیست.

در نتیجه:

```rust
serde_json::from_str(&content)?
```

با `serde_json::Error` مواجه می‌شود.

نباید در این شرایط به‌صورت خودکار یک لیست خالی برگردانیم و اطلاعات قبلی را نادیده بگیریم.

چرا؟

چون ممکن است کاربر اطلاعات مهمی داشته باشد و ما نباید با یک خطای Parse، اطلاعاتش را عملاً پنهان کنیم یا با ذخیره مجدد یک لیست خالی روی آن بنویسیم.

# **۱۳. تمرین اصلی تو**

حالا نوبت خودت است. نمی‌خواهم فقط کد بالا را کپی کنی.

یک برنامه کوچک بساز که این شرایط را داشته باشد:

**چک‌لیست مرحله JSON**

پیشرفت تمرین

**0** **از** **10**

اضافه کردن Serde و Serde JSON به Cargo.toml

تعریف Task با Serialize و Deserialize

تعریف TaskStatus به‌صورت Enum

تبدیل یک Task به JSON

تبدیل JSON به Task

تبدیل Vec<Task> به JSON Array

ساخت تابع save_tasks

ساخت تابع load_tasks

مدیریت نبودن فایل با ErrorKind::NotFound

مدیریت خطای JSON نامعتبر

**محدودیت‌های تمرین:**

- فعلاً همه چیز داخل `main.rs` باشد.
    
- از `unwrap()` استفاده نکن.
    
- برای خطاها از `Result` استفاده کن.
    
- اطلاعات باید واقعاً داخل فایل JSON ذخیره شوند.
    
- بعد از اجرای مجدد برنامه، اطلاعات قبلی باید قابل بازیابی باشند.
    

## **چهار سؤال برای سنجش درک**

1. تفاوت `Serialize` و `Deserialize` چیست؟
    
2. چرا برای ذخیره چند Task از `Vec<Task>` استفاده می‌کنیم و نه یک `Task`؟
    
3. چرا `fs::write` به‌تنهایی نمی‌تواند یک Struct را ذخیره کند؟
    
4. اگر فایل JSON وجود داشته باشد ولی محتوای آن خراب باشد، چرا نباید آن را به‌صورت خودکار با یک لیست خالی جایگزین کنیم؟
    

## **بعد از این مرحله چه یاد می‌گیریم؟**

مرحله بعدی دیگر صرفاً کار با JSON نیست؛ وارد طراحی برنامه می‌شویم:

- جداسازی `models`، `services` و `storage`.
    
- مفهوم Module و `mod`.
    
- تفاوت `pub` و خصوصی بودن اعضا.
    
- `use` و مدیریت مسیرهای ماژول.
    
- جداسازی منطق برنامه از ورودی و خروجی ترمینال.
    
- طراحی یک ساختار قابل توسعه.
    

**هدف نهایی:** وقتی Todo CLI تمام شد، باید بتوانی یک برنامه Rust چندماژولی بسازی که داده‌هایش را ذخیره کند، خطاهایش را مدیریت کند و مسئولیت‌های مختلفش از هم جدا باشند. این پایه خوبی برای ورود به پروژه‌های جدی‌تر Rust و بعداً Backend است.