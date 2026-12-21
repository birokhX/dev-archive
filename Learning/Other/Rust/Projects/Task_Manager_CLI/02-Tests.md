پاسخ‌هایت درست هستند. مخصوصاً سؤال اول را درست درک کردی: تفاوت `&self` و `&mut self` به نوع دسترسی موردنیاز ما برمی‌گردد.

دو نکته را دقیق‌تر کنیم:

- سؤال ۲: خروجی `&str` فقط برای خواندن نیست؛ مزیت مهمش این است که بدون انتقال مالکیت و بدون تخصیص حافظه جدید، به داده موجود دسترسی می‌دهیم.
    
- سؤال ۳: موضوع صرفاً امنیت نیست. استفاده از `String` برای وضعیت باعث می‌شود مقادیر نامعتبر وارد مدل شوند و خطاهای زمان اجرا افزایش پیدا کنند. `Enum` این محدودیت را در سطح نوع داده اعمال می‌کند.
    

حالا می‌رویم سراغ مرحله دوم.

# **مرحله دوم: تست مدل و توسعه رفتارهای Task**

قبل از Repository و Service باید مطمئن شویم مدل ما درست کار می‌کند.

در این مرحله:

1. تست واحد (Unit Test) می‌نویسیم.
    
2. رفتار تغییر وضعیت Task را پیاده‌سازی می‌کنیم.
    
3. از `assert_eq!` و `matches!` استفاده می‌کنیم.
    
4. مفهوم `#[cfg(test)]` را یاد می‌گیریم.
    
5. اعتبارسنجی را از تکرار خارج می‌کنیم.
    

## **۱. اصلاح model.rs**

ابتدا یک مشکل کوچک معماری را برطرف می‌کنیم.

در کد قبلی اعتبارسنجی عنوان را هم در `new` و هم در `rename` تکرار کردیم.

بهتر است یک تابع خصوصی برای اعتبارسنجی داشته باشیم.

فایل `src/task/model.rs` را به این شکل تغییر بده:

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

#[derive(Debug, Clone, Serialize, Deserialize, PartialEq, Eq)]
pub struct Task {
    id: u64,
    title: String,
    description: Option<String>,
    status: TaskStatus,
}

// Private validation function
fn validate_title(title: &str) -> Result<(), TaskError> {
    let title = title.trim();

    if title.is_empty() {
        return Err(TaskError::EmptyTitle);
    }

    if title.chars().count() > 100 {
        return Err(TaskError::TitleTooLong);
    }

    Ok(())
}

impl Task {
    pub fn new(
        id: u64,
        title: String,
        description: Option<String>,
    ) -> Result<Self, TaskError> {
        validate_title(&title)?;

        Ok(Self {
            id,
            title: title.trim().to_owned(),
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
        validate_title(&title)?;

        self.title = title.trim().to_owned();

        Ok(())
    }

    pub fn update_description(&mut self, description: Option<String>) {
        self.description = description;
    }

    pub fn start(&mut self) -> Result<(), TaskError> {
        if self.status != TaskStatus::Pending {
            return Err(TaskError::InvalidStatusTransition);
        }

        self.status = TaskStatus::InProgress;

        Ok(())
    }

    pub fn complete(&mut self) -> Result<(), TaskError> {
        if self.status == TaskStatus::Completed {
            return Err(TaskError::InvalidStatusTransition);
        }

        self.status = TaskStatus::Completed;

        Ok(())
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    fn create_task() -> Task {
        Task::new(
            1,
            "Learn Rust".to_string(),
            Some("Practice ownership".to_string()),
        )
        .unwrap()
    }

    #[test]
    fn creates_task_successfully() {
        let task = create_task();

        assert_eq!(task.id(), 1);
        assert_eq!(task.title(), "Learn Rust");
        assert_eq!(task.status(), &TaskStatus::Pending);
    }

    #[test]
    fn rejects_empty_title() {
        let result = Task::new(1, "   ".to_string(), None);

        assert_eq!(result, Err(TaskError::EmptyTitle));
    }

    #[test]
    fn renames_task_successfully() {
        let mut task = create_task();

        task.rename("Build Project".to_string()).unwrap();

        assert_eq!(task.title(), "Build Project");
    }

    #[test]
    fn starts_pending_task() {
        let mut task = create_task();

        task.start().unwrap();

        assert_eq!(task.status(), &TaskStatus::InProgress);
    }

    #[test]
    fn completes_task() {
        let mut task = create_task();

        task.complete().unwrap();

        assert_eq!(task.status(), &TaskStatus::Completed);
    }

    #[test]
    fn cannot_start_completed_task() {
        let mut task = create_task();

        task.complete().unwrap();

        let result = task.start();

        assert_eq!(result, Err(TaskError::InvalidStatusTransition));
    }

    #[test]
    fn serializes_task_to_json() {
        let task = create_task();

        let json = serde_json::to_string(&task).unwrap();

        assert!(json.contains("Learn Rust"));
        assert!(json.contains("pending"));
    }
}
```

## **۲. اصلاح error.rs**

چون دو متد جدید داریم که ممکن است انتقال وضعیت نامعتبر باشد، یک خطای جدید اضافه می‌کنیم.

```rust

use thiserror::Error;

#[derive(Debug, Error, PartialEq, Eq)]
pub enum TaskError {
    #[error("Task title cannot be empty")]
    EmptyTitle,

    #[error("Task title cannot exceed 100 characters")]
    TitleTooLong,

    #[error("Invalid task status transition")]
    InvalidStatusTransition,
}
```

## **۳. درک مفاهیم جدید**

**الف)** `?` **چیست؟**

در این قسمت:

```rust
validate_title(&title)?;
```

اگر نتیجه `Ok(())` باشد، اجرای تابع ادامه پیدا می‌کند.

اگر `Err` باشد، خطا بلافاصله از تابع فعلی بازگردانده می‌شود.

این یعنی دیگر لازم نیست بنویسیم:

```rust
match validate_title(&title) {
    Ok(()) => {}
    Err(error) => return Err(error),
}
```

**ب)** `#[cfg(test)]` **چیست؟**

```rust
#[cfg(test)]
mod tests {
    // tests
}
```

یعنی این ماژول فقط هنگام اجرای تست‌ها کامپایل می‌شود.

کد تست وارد Build معمولی برنامه نمی‌شود.

**ج) چرا** `super::*`**؟**

```rust
use super::*;
```

ما داخل ماژول `tests` هستیم و `super` به ماژول والد یعنی `model` اشاره می‌کند.

با این دستور می‌توانیم به Structها، Enumها و توابع والد دسترسی داشته باشیم.

**د) چرا** `assert_eq!`**؟**

```rust
assert_eq!(task.status(), &TaskStatus::Pending);
```

دو مقدار را مقایسه می‌کند. اگر برابر نباشند، تست شکست می‌خورد.

برای همین به `PartialEq` نیاز داریم.

## **۴. اجرای تست‌ها**

از ریشه پروژه اجرا کن:

```bash
cargo test
```

برای بررسی ساختار و فرمت کد:

```bash
cargo fmt
cargo check
```

انتظار داریم ۷ تست موفق داشته باشیم.

یک نکته حرفه‌ای: استفاده از `unwrap()` در تست‌ها قابل قبول است، چون اگر چیزی غیرمنتظره اتفاق بیفتد، تست باید متوقف شود. اما در منطق اصلی برنامه باید مدیریت خطای اصولی داشته باشیم.

## **۵. مرحله بعد: Repository و Service**

بعد از موفقیت تست‌ها، سراغ مهم‌ترین بخش معماری می‌رویم:

**مرحله سوم: طراحی لایه‌های داده و منطق تجاری**

```
task/
├── model.rs
├── repository.rs
└── service.rs
```

- `model.rs`: اطلاعات و رفتارهای Task
    
- `repository.rs`: قرارداد ذخیره و بازیابی اطلاعات
    
- `service.rs`: اجرای عملیات تجاری روی Task
    

در این مرحله یاد می‌گیری:

- Trait و پیاده‌سازی آن با `impl`
    
- Generics و Associated Types در صورت نیاز
    
- تفاوت `&self` و `&mut self` در Trait
    
- جداسازی Business Logic از Data Access
    
- Dependency Injection در Rust
    

**فعلاً خروجی** `cargo test` **را بفرست.** بعد Repository را طوری طراحی می‌کنیم که بتوانیم بدون تغییر Service، سیستم ذخیره‌سازی JSON را در آینده با SQLite جایگزین کنیم.