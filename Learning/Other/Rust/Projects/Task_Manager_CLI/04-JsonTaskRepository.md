# **مرحله چهارم: پیاده‌سازی JsonTaskRepository**

این مرحله یکی از مهم‌ترین قسمت‌های پروژه است؛ چون قرار است یاد بگیری چطور یک لایه ذخیره‌سازی واقعی طراحی کنی، بدون اینکه منطق تجاری برنامه به فایل JSON وابسته شود.

هدف معماری:

```
             TaskService
                  |
                  | TaskRepository (Trait)
                  |
          JsonTaskRepository
                  |
                  |
             tasks.json
```

یعنی Service فقط قرارداد Repository را می‌شناسد، نه JSON و نه سیستم فایل را.

یک تصمیم مهم: در این مرحله از `std::fs` و `serde_json` استفاده می‌کنیم؛ بدون کتابخانه اضافی برای ذخیره‌سازی.

## **۱. مسئولیت JsonTaskRepository**

این Repository باید پنج عملیات را پشتیبانی کند:

|متد|مسئولیت|
|---|---|
|`insert`|اضافه کردن Task جدید|
|`update`|ویرایش Task موجود|
|`find_by_id`|پیدا کردن Task|
|`find_all`|دریافت تمام Taskها|
|`delete`|حذف Task|

برای نسخه اول، اطلاعات را در یک فایل JSON نگه می‌داریم.

ساختار فایل:

```text
data/
└── tasks.json
```

نمونه اطلاعات:

```json
[
  {
    "id": 1,
    "title": "Learn Rust",
    "description": "Learn ownership",
    "status": "pending"
  }
]
```

## **۲. طراحی خطاهای Storage**

قبل از Repository باید خطاهای ذخیره‌سازی را مشخص کنیم.

فایل `src/task/repository.rs` را باز کن.

ابتدا خطاها را به این شکل اصلاح کن:

```rust

use thiserror::Error;

#[derive(Debug, Error)]
pub enum RepositoryError {
    #[error("Task with ID {0} already exists")]
    AlreadyExists(u64),

    #[error("Task with ID {0} was not found")]
    NotFound(u64),

    #[error("Storage error: {0}")]
    Storage(#[from] std::io::Error),

    #[error("JSON serialization error: {0}")]
    Serialization(#[from] serde_json::Error),
}
```

چرا دو خطای جدا داریم؟

- `std::io::Error`: خطاهای فایل و سیستم‌عامل؛ مثل نداشتن دسترسی یا خرابی عملیات خواندن.
    
- `serde_json::Error`: خطاهای تبدیل JSON؛ مثلاً JSON خراب یا ناسازگار با مدل.
    

با `#[from]`، کتابخانه `thiserror` امکان تبدیل خودکار این خطاها به `RepositoryError` را فراهم می‌کند.

مثلاً:

```rust
let content = std::fs::read_to_string(path)?;
```

اگر عملیات فایل شکست بخورد، خطای IO به `RepositoryError::Storage` تبدیل می‌شود.

همچنین:

```rust
let tasks: Vec<Task> = serde_json::from_str(&content)?;
```

خطای JSON به `RepositoryError::Serialization` تبدیل می‌شود.

این دقیقاً کاربرد `?` و `From` در طراحی لایه‌های خطاست.

## **۳. پیاده‌سازی JsonTaskRepository**

یک فایل جدید بساز:

```dir
src/task/json_repository.rs
```

چرا فایل جدا؟

چون `repository.rs` قرارداد و پیاده‌سازی InMemory را نگه می‌دارد، اما `json_repository.rs` مسئول جزئیات ذخیره‌سازی JSON است.

کد زیر را داخل آن قرار بده:

```rust

use std::fs;
use std::path::{Path, PathBuf};

use crate::task::model::Task;
use crate::task::repository::{
    RepositoryError,
    TaskRepository,
};

pub struct JsonTaskRepository {
    path: PathBuf,
}

impl JsonTaskRepository {
    pub fn new(path: impl Into<PathBuf>) -> Self {
        Self {
            path: path.into(),
        }
    }

    // Read all tasks from JSON file
    fn read_tasks(&self) -> Result<Vec<Task>, RepositoryError> {
        if !self.path.exists() {
            return Ok(Vec::new());
        }

        let content = fs::read_to_string(&self.path)?;

        if content.trim().is_empty() {
            return Ok(Vec::new());
        }

        let tasks = serde_json::from_str(&content)?;

        Ok(tasks)
    }

    // Write all tasks to JSON file
    fn write_tasks(&self, tasks: &[Task]) -> Result<(), RepositoryError> {
        if let Some(parent) = self.path.parent() {
            if !parent.as_os_str().is_empty() {
                fs::create_dir_all(parent)?;
            }
        }

        let content = serde_json::to_string_pretty(tasks)?;

        let temp_path = self.path.with_extension("tmp");

        fs::write(&temp_path, content)?;

        fs::rename(&temp_path, &self.path)?;

        Ok(())
    }
}

impl TaskRepository for JsonTaskRepository {
    fn insert(&mut self, task: Task) -> Result<(), RepositoryError> {
        let mut tasks = self.read_tasks()?;

        let id = task.id();

        if tasks.iter().any(|existing| existing.id() == id) {
            return Err(RepositoryError::AlreadyExists(id));
        }

        tasks.push(task);

        self.write_tasks(&tasks)?;

        Ok(())
    }

    fn update(&mut self, task: Task) -> Result<(), RepositoryError> {
        let mut tasks = self.read_tasks()?;

        let id = task.id();

        let existing = tasks
            .iter_mut()
            .find(|existing| existing.id() == id)
            .ok_or(RepositoryError::NotFound(id))?;

        *existing = task;

        self.write_tasks(&tasks)?;

        Ok(())
    }

    fn find_by_id(
        &self,
        id: u64,
    ) -> Result<Option<Task>, RepositoryError> {
        let tasks = self.read_tasks()?;

        Ok(tasks.into_iter().find(|task| task.id() == id))
    }

    fn find_all(&self) -> Result<Vec<Task>, RepositoryError> {
        self.read_tasks()
    }

    fn delete(&mut self, id: u64) -> Result<bool, RepositoryError> {
        let mut tasks = self.read_tasks()?;

        let original_len = tasks.len();

        tasks.retain(|task| task.id() != id);

        if tasks.len() == original_len {
            return Ok(false);
        }

        self.write_tasks(&tasks)?;

        Ok(true)
    }
}
```

## **۴. درک عمیق کد**

این قسمت را صرفاً کپی نکن. اینجا چند مفهوم مهم Rust و طراحی سیستم را داریم.

### **الف) چرا از PathBuf استفاده کردیم؟**

```rust
pub struct JsonTaskRepository {
    path: PathBuf,
}
```

`PathBuf` مالک مسیر فایل است.

تفاوت مهم:

|نوع|کاربرد|
|---|---|
|`Path`|نمایش مسیر به شکل Borrowed|
|`PathBuf`|نگهداری مسیر به شکل Owned|

مثلاً:

```rust
let path = PathBuf::from("data/tasks.json");
```

چرا `String` استفاده نکردیم؟

چون مسیر فایل صرفاً یک رشته معمولی نیست. Rust برای کار با مسیرها API اختصاصی دارد که تفاوت سیستم‌عامل‌ها را مدیریت می‌کند.

### **ب) چرا از** `impl Into<PathBuf>` **استفاده کردیم؟**

```rust
pub fn new(path: impl Into<PathBuf>) -> Self
```

این یعنی سازنده می‌تواند ورودی‌های مختلفی بگیرد که قابلیت تبدیل به `PathBuf` داشته باشند.

مثلاً:

```rust
JsonTaskRepository::new("data/tasks.json");
```

یا:

```rust
JsonTaskRepository::new(PathBuf::from("data/tasks.json"));
```

در هر دو حالت، داخل Struct یک `PathBuf` ذخیره می‌شود.

این یک نمونه از Generic و Trait Bound است.

### **ج) چرا read_tasks یک تابع خصوصی است؟**

```rust
fn read_tasks(&self) -> Result<Vec<Task>, RepositoryError>
```

این تابع مسئول خواندن فایل و تبدیل JSON به مجموعه‌ای از Taskهاست.

نکته مهم: این تابع بخشی از قرارداد `TaskRepository` نیست.

Service نیازی ندارد بداند اطلاعات چگونه خوانده می‌شوند. این جزئیات باید داخل Repository باقی بمانند.

### **د) چرا از** `Vec<Task>` **استفاده کردیم؟**

```rust
let tasks: Vec<Task> = serde_json::from_str(&content)?;
```

چون فایل JSON ما یک آرایه از وظایف است.

بنابراین ساختار داده‌ای که Deserialize می‌کنیم باید با ساختار JSON مطابقت داشته باشد.

### **هـ) چرا از** `iter_mut()` **استفاده کردیم؟**

```rust
let existing = tasks
    .iter_mut()
    .find(|existing| existing.id() == id)
    .ok_or(RepositoryError::NotFound(id))?;
```

اینجا می‌خواهیم یک Task را پیدا کنیم و بعد تغییرش بدهیم.

- `iter()` به عناصر Reference اشتراکی می‌دهد.
    
- `iter_mut()` به عناصر Reference انحصاری می‌دهد.
    
- `find()` اولین عنصر مطابق شرط را پیدا می‌کند.
    

بعد:

```
*existing = task;
```

با Dereference، مقدار Task موجود را با Task جدید جایگزین می‌کنیم.

این قسمت یکی از کاربردهای مهم Borrowing در Rust است.

### **و) چرا از** `retain()` **استفاده کردیم؟**

```
tasks.retain(|task| task.id() != id);
```

این متد تمام عناصری را نگه می‌دارد که شرط آن `true` باشد.

یعنی Task موردنظر حذف می‌شود و بقیه باقی می‌مانند.

### **ز) چرا ابتدا فایل موقت می‌سازیم؟**

```
fs::write(&temp_path, content)?;
fs::rename(&temp_path, &self.path)?;
```

فرض کن مستقیماً فایل اصلی را باز کنیم و وسط نوشتن برنامه متوقف شود.

ممکن است فایل اصلی ناقص باقی بماند.

در این روش ابتدا اطلاعات در فایل موقت نوشته می‌شوند و سپس جایگزین فایل اصلی می‌شوند.

این روش در سیستم فایل‌های معمول Linux، برای جلوگیری از مشاهده فایل نیمه‌نوشته‌شده مفید است؛ البته برای تضمین دوام اطلاعات در برابر قطع برق، به همگام‌سازی دقیق‌تر فایل و پوشه هم نیاز داریم.

**محدودیت فعلی:** این پیاده‌سازی برای برنامه CLI تک‌پردازه مناسب است؛ در برابر نوشتن هم‌زمان چند Repository روی یک فایل، قفل‌گذاری ندارد. همچنین فایل موقت ثابت است و برای اجرای هم‌زمان باید نام موقت یکتا و مدیریت تراکنش مناسب‌تری داشته باشیم.

## **۵. معرفی ماژول جدید**

در `src/task.rs`:

```rust
pub mod model;
pub mod repository;
pub mod service;
pub mod json_repository;
```

حالا می‌توانی از Repository جدید استفاده کنی:

```rust
use crate::task::json_repository::JsonTaskRepository;
use crate::task::service::TaskService;

let repository = JsonTaskRepository::new("data/tasks.json");

let mut service = TaskService::new(repository);
```

نکته مهم: اینجا هیچ تغییری در `TaskService` ندادیم. این همان مزیت اصلی طراحی مبتنی بر Trait است.

## **۶. آزمایش ذخیره‌سازی**

فعلاً در `main.rs` این کد را قرار بده تا رفتار ذخیره‌سازی را ببینیم:

```rust

use task_manager::task::json_repository::JsonTaskRepository;
use task_manager::task::service::TaskService;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let repository = JsonTaskRepository::new("data/tasks.json");

    let mut service = TaskService::new(repository);

    service.create(
        1,
        "Learn Rust".to_string(),
        Some("Understand repository pattern".to_string()),
    )?;

    let tasks = service.list()?;

    for task in tasks {
        println!(
            "ID: {}, Title: {}",
            task.id(),
            task.title()
        );
    }

    Ok(())
}
```

به‌جای `task_manager` نامی را قرار بده که در بخش `[package]` فایل `Cargo.toml` داری.

اجرا:

```
cargo run
```

باید فایل زیر ایجاد شود:

```
data/
└── tasks.json
```

دوباره اجرا کنی، با خطای Duplicate ID مواجه می‌شوی. این رفتار عمدی است.

برای مشاهده تست‌ها:

```
cargo test
```

## **۷. سه نکته معماری که باید بدانی**

قبل از ادامه، سه محدودیت فعلی طراحی را بشناس:

1. **هر عملیات کل فایل را می‌خواند.** برای پروژه کوچک مناسب است؛ برای داده‌های بزرگ SQLite یا PostgreSQL انتخاب بهتری است.
    
2. **Deserialize اعتبارسنجی Task را دور می‌زند.** چون `serde` مستقیماً فیلدهای Struct را مقداردهی می‌کند. در مرحله بعد باید این invariant را با طراحی DTO و تبدیل اعتبارسنجی‌شده حفظ کنیم.
    
3. **نوشتن هم‌زمان مدیریت نشده است.** برای چند پردازه یا چند درخواست هم‌زمان به قفل‌گذاری و طراحی مقاوم‌تر نیاز داریم.
    

این‌ها باگ‌های پنهانی هستند که در پروژه‌های واقعی اهمیت پیدا می‌کنند.

## **۸. مرحله بعدی**

بعد از اینکه ذخیره‌سازی را اجرا کردی، می‌رویم سراغ:

- تکمیل عملیات `start` و `complete` در Service
    
- تست یکپارچگی JSON Repository
    
- مدیریت خطاهای فایل و JSON
    
- جلوگیری از ورود داده نامعتبر به Domain
    
- سپس اتصال CLI با `clap`
    

**فعلاً** `cargo run` **و** `cargo test` **را اجرا کن و نتیجه را بفرست.**

اگر بخواهی، می‌توانیم آموزش مفاهیم Ownership و معماری را در یک گفت‌وگوی صوتی جدید هم انجام دهیم؛ دکمه زیر یک گفت‌وگوی جدید در تب تازه باز می‌کند و این مکالمه را ادامه نمی‌دهد.