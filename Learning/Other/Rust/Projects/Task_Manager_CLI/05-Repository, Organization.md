حالا ساختار پروژه را یک مرحله حرفه‌ای‌تر می‌کنیم. چون `JsonTaskRepository` را ساخته‌ای، وقت آن است که پیاده‌سازی‌های مختلف Repository را از قرارداد اصلی جدا کنیم.

# **مرحله پنجم: سازمان‌دهی Repositoryها**

## **۱. ساختار جدید**

پیشنهاد می‌کنم از این ساختار استفاده کنیم:

```
src/
├── main.rs
├── lib.rs
├── error.rs
│
└── task/
    ├── mod.rs
    ├── model.rs
    ├── service.rs
    ├── repository.rs
    │
    └── repositories/
        ├── mod.rs
        ├── json.rs
        └── memory.rs
```

مسئولیت فایل‌ها:

|فایل|مسئولیت|
|---|---|
|`repository.rs`|تعریف Trait و قرارداد|
|`repositories/json.rs`|ذخیره‌سازی JSON|
|`repositories/memory.rs`|ذخیره‌سازی در حافظه|
|`repositories/mod.rs`|معرفی پیاده‌سازی‌ها|
|`service.rs`|منطق تجاری|

چرا این ساختار؟

چون ممکن است در آینده Repositoryهای دیگری داشته باشیم:

```
repositories/
├── json.rs
├── memory.rs
├── sqlite.rs
└── postgres.rs
```

دیگر لازم نیست همه پیاده‌سازی‌ها را در یک فایل قرار بدهیم.

## **۲. انتقال فایل‌ها**

این تغییرات را انجام بده:

- `json_repository.rs` را به `repositories/json.rs` منتقل کن.
    
- پیاده‌سازی `InMemoryTaskRepository` را از `repository.rs` به `repositories/memory.rs` منتقل کن.
    
- داخل `repository.rs` فقط Trait و `RepositoryError` را نگه دار.
    

محتوای `repository.rs`:

```rust
use thiserror::Error;

use crate::task::model::Task;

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

pub trait TaskRepository {
    fn insert(&mut self, task: Task) -> Result<(), RepositoryError>;

    fn update(&mut self, task: Task) -> Result<(), RepositoryError>;

    fn find_by_id(&self, id: u64) -> Result<Option<Task>, RepositoryError>;

    fn find_all(&self) -> Result<Vec<Task>, RepositoryError>;

    fn delete(&mut self, id: u64) -> Result<bool, RepositoryError>;
}
```

## **۳. پیاده‌سازی Memory Repository**

فایل `repositories/memory.rs`:

```rust
use std::collections::BTreeMap;

use crate::task::model::Task;
use crate::task::repository::{
    RepositoryError,
    TaskRepository,
};

#[derive(Default)]
pub struct InMemoryTaskRepository {
    tasks: BTreeMap<u64, Task>,
}

impl TaskRepository for InMemoryTaskRepository {
    fn insert(&mut self, task: Task) -> Result<(), RepositoryError> {
        let id = task.id();

        if self.tasks.contains_key(&id) {
            return Err(RepositoryError::AlreadyExists(id));
        }

        self.tasks.insert(id, task);

        Ok(())
    }

    fn update(&mut self, task: Task) -> Result<(), RepositoryError> {
        let id = task.id();

        if !self.tasks.contains_key(&id) {
            return Err(RepositoryError::NotFound(id));
        }

        self.tasks.insert(id, task);

        Ok(())
    }

    fn find_by_id(&self, id: u64) -> Result<Option<Task>, RepositoryError> {
        Ok(self.tasks.get(&id).cloned())
    }

    fn find_all(&self) -> Result<Vec<Task>, RepositoryError> {
        Ok(self.tasks.values().cloned().collect())
    }

    fn delete(&mut self, id: u64) -> Result<bool, RepositoryError> {
        Ok(self.tasks.remove(&id).is_some())
    }
}
```

## **۴. معرفی Repositoryها**

فایل `repositories/mod.rs`:

```rust
pub mod json;
pub mod memory;

pub use json::JsonTaskRepository;
pub use memory::InMemoryTaskRepository;
```

این دو دستور `pub use` باعث می‌شوند بتوانیم به‌جای مسیرهای طولانی از مسیر ساده‌تری استفاده کنیم.

مثلاً:

```
use crate::task::repositories::JsonTaskRepository;
```

## **۵. معرفی ماژول‌ها**

فایل `task/mod.rs`:

```
pub mod model;
pub mod repository;
pub mod repositories;
pub mod service;
```

در فایل `json.rs` فقط مسیر Importها را مطابق ساختار جدید اصلاح کن:

```
use crate::task::model::Task;
use crate::task::repository::{
    RepositoryError,
    TaskRepository,
};
```

بدنه پیاده‌سازی JSON قبلی را تغییر نده.

# **۶. مرحله بعد: Integration Testing**

حالا می‌خواهیم تستی بنویسیم که واقعاً فایل JSON ایجاد کند، اطلاعات ذخیره کند، دوباره بخواند و حذف کند.

این با Unit Test متفاوت است.

- Unit Test: رفتار یک بخش کوچک را بررسی می‌کند.
    
- Integration Test: تعامل چند بخش واقعی برنامه را بررسی می‌کند.
    

ساختار:

```
tests/
└── json_repository.rs
```

فعلاً این تست‌ها را هدف قرار می‌دهیم:

1. ذخیره Task در فایل.
    
2. خواندن Task از فایل.
    
3. جلوگیری از ID تکراری.
    
4. ویرایش Task.
    
5. حذف Task.
    

**تمرین این مرحله**

قبل از نوشتن Integration Test، این سه دستور را اجرا کن:

```
cargo fmt
cargo check
cargo test
```

و مطمئن شو تغییر ساختار باعث خراب شدن Importها نشده است.

## **نقشه ادامه پروژه**

1. در حال انجام
    
    **Integration Testing**
    
    تست واقعی JSON Repository.
    
2. **تکمیل TaskService**
    
    پیاده‌سازی start، complete، search و filter.
    
3. **اعتبارسنجی Serialization**
    
    جلوگیری از ورود داده نامعتبر از JSON به Domain.
    
4. **CLI با Clap**
    
    دستورات واقعی مثل `add`، `list`، `delete` و `complete`.
    
5. **مدیریت خطا و نهایی‌سازی**
    
    تست نهایی و آماده‌سازی نسخه قابل استفاده.
    

**فعلاً ساختار جدید را پیاده کن و خروجی** `cargo test` **را بفرست.** بعد Integration Test را با هم می‌سازیم و مفاهیم مهم مربوط به تست فایل و مدیریت منابع را یاد می‌گیریم.