# **مرحله سوم: طراحی Repository و Service**

حالا وارد بخش مهم‌تری از معماری Rust می‌شویم: جداسازی منطق تجاری از نحوه ذخیره‌سازی اطلاعات.

می‌خواهیم به این نقطه برسیم:

- `TaskService` نداند اطلاعات در JSON ذخیره می‌شوند یا SQLite.
    
- Repository مسئول دسترسی به اطلاعات باشد.
    
- Service مسئول اجرای قوانین و عملیات تجاری باشد.
    
- بتوانیم برای تست، به‌جای دیتابیس واقعی از حافظه استفاده کنیم.
    

این طراحی بر پایه **Trait، Generics و Dependency Injection** است.

## **۱. ساختار فایل‌ها**

ساختار ما را به این شکل گسترش بده:

```
src/
├── main.rs
├── lib.rs
├── error.rs
│
├── task.rs
└── task/
    ├── model.rs
    ├── repository.rs
    └── service.rs
```

مسئولیت‌ها:

|فایل|مسئولیت|
|---|---|
|`model.rs`|مدل و قوانین Task|
|`repository.rs`|قرارداد دسترسی به داده|
|`service.rs`|منطق تجاری|

## **۲. طراحی Repository با Trait**

فایل `src/task/repository.rs`:

```rust

use crate::task::model::Task;

pub trait TaskRepository {
    fn save(&mut self, task: Task) -> Result<(), String>;

    fn find_by_id(&self, id: u64) -> Result<Option<Task>, String>;

    fn find_all(&self) -> Result<Vec<Task>, String>;

    fn delete(&mut self, id: u64) -> Result<bool, String>;
}
```

### **چرا Trait؟**

در Rust، `Trait` راهی برای تعریف رفتار مشترک است.

اینجا می‌گوییم هر نوعی که بخواهد `TaskRepository` باشد، باید این چهار متد را پیاده‌سازی کند.

مثلاً در آینده می‌توانیم داشته باشیم:

```rust
JsonTaskRepository
SqliteTaskRepository
InMemoryTaskRepository
```

هر سه قرارداد یکسانی دارند؛ اما روش ذخیره‌سازی آن‌ها متفاوت است.

نکته: فعلاً برای ساده ماندن مرحله از `String` برای خطا استفاده کردیم. در مرحله مدیریت خطا آن را با خطاهای اختصاصی جایگزین خواهیم کرد.

## **۳. طراحی Service**

فایل `src/task/service.rs`:

```rust

use crate::error::TaskError;
use crate::task::model::Task;
use crate::task::repository::TaskRepository;

pub struct TaskService<R> {
    repository: R,
}

impl<R: TaskRepository> TaskService<R> {
    pub fn new(repository: R) -> Self {
        Self { repository }
    }

    pub fn create(
        &mut self,
        id: u64,
        title: String,
        description: Option<String>,
    ) -> Result<(), CreateTaskError> {
        let task = Task::new(id, title, description)?;

        self.repository
            .save(task)
            .map_err(CreateTaskError::Repository)?;

        Ok(())
    }

    pub fn get(&self, id: u64) -> Result<Option<Task>, String> {
        self.repository.find_by_id(id)
    }

    pub fn list(&self) -> Result<Vec<Task>, String> {
        self.repository.find_all()
    }

    pub fn delete(&mut self, id: u64) -> Result<bool, String> {
        self.repository.delete(id)
    }
}

#[derive(Debug, thiserror::Error)]
pub enum CreateTaskError {
    #[error(transparent)]
    Validation(#[from] TaskError),

    #[error("Repository error: {0}")]
    Repository(String),
}
```

### **۴. اینجا چه اتفاقی افتاده؟**

به این قسمت توجه کن:

```rust
pub struct TaskService<R> {
    repository: R,
}
```

اینجا از Generics استفاده کردیم.

`R` یک نوع مشخص نیست؛ نوع آن هنگام ساخت `TaskService` تعیین می‌شود.

مثلاً:

```rust
TaskService<JsonTaskRepository>
```

یا:

```rust
TaskService<InMemoryTaskRepository>
```

این قسمت:

```rust
impl<R: TaskRepository> TaskService<R>
```

به Rust می‌گوید فقط نوع‌هایی می‌توانند Repository این Service باشند که Trait موردنظر را پیاده‌سازی کرده باشند.

این همان **Static Dispatch** است.

یعنی کامپایلر نوع واقعی Repository را می‌داند و می‌تواند فراخوانی متدها را در زمان کامپایل مشخص کند.

مزیتش چیست؟

- بدون نیاز به `dyn` و Dynamic Dispatch
    
- امکان بهینه‌سازی بهتر توسط کامپایلر
    
- بررسی قراردادها در زمان کامپایل
    

نکته: این روش تنها انتخاب ممکن نیست؛ در پروژه‌های دیگر می‌توان از `Box<dyn TaskRepository>` هم استفاده کرد، اما فعلاً Generics انتخاب مناسبی است.

## **۵. اصلاح قرارداد Repository**

یک نکته مهم در طراحی قبلی وجود دارد: متد `save` می‌تواند اطلاعات قبلی را بدون اطلاع ما بازنویسی کند.

برای یک سیستم مدیریت وظایف بهتر است عملیات ایجاد و ویرایش از هم جدا باشند.

پس قرارداد را کمی دقیق‌تر می‌کنیم.

فایل `src/task/repository.rs`:

```rust

use std::collections::BTreeMap;

use thiserror::Error;

use crate::task::model::Task;

#[derive(Debug, Error, PartialEq, Eq)]
pub enum RepositoryError {
    #[error("Task with ID {0} already exists")]
    AlreadyExists(u64),

    #[error("Task with ID {0} was not found")]
    NotFound(u64),

    #[error("Repository operation failed: {0}")]
    OperationFailed(String),
}

pub trait TaskRepository {
    fn insert(&mut self, task: Task) -> Result<(), RepositoryError>;

    fn update(&mut self, task: Task) -> Result<(), RepositoryError>;

    fn find_by_id(&self, id: u64) -> Result<Option<Task>, RepositoryError>;

    fn find_all(&self) -> Result<Vec<Task>, RepositoryError>;

    fn delete(&mut self, id: u64) -> Result<bool, RepositoryError>;
}

// In-memory implementation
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

### **چرا BTreeMap؟**

اینجا به‌جای `Vec` از `BTreeMap` استفاده کردیم.

ساختار داخلی آن به شکل کلید و مقدار است:

```
BTreeMap<u64, Task>

1 => Task
2 => Task
3 => Task
```

مزیت‌ها:

- جستجو بر اساس ID با پیچیدگی \(O(\log n)\).
    
- جلوگیری از وجود کلید تکراری.
    
- مرتب بودن کلیدها هنگام پیمایش.
    

البته `HashMap` برای جستجوی متوسط سریع‌تر با پیچیدگی \(O(1)\) مناسب است؛ انتخاب `BTreeMap` اینجا بیشتر به‌خاطر مرتب بودن خروجی و سادگی رفتار است.

**نکته Ownership:** چرا `find_by_id` از `.cloned()` استفاده می‌کند؟

چون Repository مالک اطلاعات است. اگر مستقیماً Reference برگردانیم، محدودیت‌های Borrowing هنگام تغییر یا حذف اطلاعات ایجاد می‌شود. فعلاً با Clone یک نسخه مستقل از Task برمی‌گردانیم. بعداً درباره طراحی‌های بدون Clone هم صحبت می‌کنیم.

## **۶. اصلاح Service**

حالا Service را به قرارداد جدید متصل می‌کنیم.

فایل `src/task/service.rs`:

```rust

use thiserror::Error;

use crate::error::TaskError;
use crate::task::model::Task;
use crate::task::repository::{
    RepositoryError,
    TaskRepository,
};

#[derive(Debug, Error)]
pub enum TaskServiceError {
    #[error(transparent)]
    Validation(#[from] TaskError),

    #[error(transparent)]
    Repository(#[from] RepositoryError),
}

pub struct TaskService<R> {
    repository: R,
}

impl<R: TaskRepository> TaskService<R> {
    pub fn new(repository: R) -> Self {
        Self { repository }
    }

    pub fn create(
        &mut self,
        id: u64,
        title: String,
        description: Option<String>,
    ) -> Result<(), TaskServiceError> {
        let task = Task::new(id, title, description)?;

        self.repository.insert(task)?;

        Ok(())
    }

    pub fn get(
        &self,
        id: u64,
    ) -> Result<Option<Task>, TaskServiceError> {
        Ok(self.repository.find_by_id(id)?)
    }

    pub fn list(&self) -> Result<Vec<Task>, TaskServiceError> {
        Ok(self.repository.find_all()?)
    }

    pub fn delete(
        &mut self,
        id: u64,
    ) -> Result<bool, TaskServiceError> {
        Ok(self.repository.delete(id)?)
    }

    pub fn update_title(
        &mut self,
        id: u64,
        title: String,
    ) -> Result<(), TaskServiceError> {
        let mut task = self.repository
            .find_by_id(id)?
            .ok_or(RepositoryError::NotFound(id))?;

        task.rename(title)?;

        self.repository.update(task)?;

        Ok(())
    }
}
```

### **جریان اجرای update_title**

این قسمت را خوب درک کن:

```rust
let mut task = self.repository
    .find_by_id(id)?
    .ok_or(RepositoryError::NotFound(id))?;
```

جریان اتفاقات:

**Repository**

جستجوی Task با ID

**Option

**Some(Task)**

ادامه عملیات

**None**

NotFound

**task.rename(title)**

اعتبارسنجی و تغییر عنوان

**repository.update(task)**

ذخیره تغییرات

اینجا `?` دو بار استفاده شده است:

- اولین `?` خطای Repository را منتقل می‌کند.
    
- دومین `?` نتیجه `Result` را بررسی می‌کند که از `ok_or` ساخته شده است.
    

## **۷. معرفی ماژول‌ها**

فایل `src/task.rs` را اصلاح کن:

```rust
pub mod model;
pub mod repository;
pub mod service;
```

فایل `src/lib.rs`:

```rust
pub mod error;
pub mod task;
```

حالا مسیر دسترسی به بخش‌های مختلف مشخص است:

```rust
use crate::task::model::Task;
use crate::task::repository::TaskRepository;
use crate::task::service::TaskService;
```

## **۸. تست Service**

حالا باید مطمئن شویم لایه Service مستقل از جزئیات ذخیره‌سازی درست کار می‌کند.

در انتهای `service.rs` اضافه کن:

```rust

#[cfg(test)]
mod tests {
    use super::*;
    use crate::task::repository::InMemoryTaskRepository;

    fn create_service() -> TaskService<InMemoryTaskRepository> {
        TaskService::new(InMemoryTaskRepository::default())
    }

    #[test]
    fn creates_and_retrieves_task() {
        let mut service = create_service();

        service.create(
            1,
            "Learn Rust".to_string(),
            None,
        ).unwrap();

        let task = service.get(1).unwrap().unwrap();

        assert_eq!(task.title(), "Learn Rust");
    }

    #[test]
    fn rejects_duplicate_task_id() {
        let mut service = create_service();

        service.create(1, "Task One".to_string(), None).unwrap();

        let result = service.create(1, "Task Two".to_string(), None);

        assert!(matches!(
            result,
            Err(TaskServiceError::Repository(
                RepositoryError::AlreadyExists(1)
            ))
        ));
    }

    #[test]
    fn updates_task_title() {
        let mut service = create_service();

        service.create(1, "Old Title".to_string(), None).unwrap();

        service.update_title(1, "New Title".to_string()).unwrap();

        let task = service.get(1).unwrap().unwrap();

        assert_eq!(task.title(), "New Title");
    }

    #[test]
    fn deletes_task() {
        let mut service = create_service();

        service.create(1, "Delete Me".to_string(), None).unwrap();

        let deleted = service.delete(1).unwrap();

        assert!(deleted);
        assert!(service.get(1).unwrap().is_none());
    }

    #[test]
    fn returns_error_when_updating_missing_task() {
        let mut service = create_service();

        let result = service.update_title(99, "New Title".to_string());

        assert!(matches!(
            result,
            Err(TaskServiceError::Repository(
                RepositoryError::NotFound(99)
            ))
        ));
    }
}
```

## **۹. اجرای پروژه**

```
cargo fmt
cargo check
cargo test
```

انتظار داریم تست‌های قبلی و پنج تست جدید Service همگی موفق شوند.

## **۱۰. تمرین درک معماری**

قبل از اینکه سراغ JSON برویم، این چهار سؤال را جواب بده:

1. چرا در `TaskService<R>` از Generic استفاده کردیم؟ چرا Repository را مستقیماً داخل Service ننوشتیم؟
    
2. تفاوت `impl<R: TaskRepository>` با `impl TaskService<InMemoryTaskRepository>` چیست؟
    
3. چرا `find_by_id` از `&self` استفاده می‌کند ولی `insert` از `&mut self`؟
    
4. در این کد:
    

```
let task = self.repository
    .find_by_id(id)?
    .ok_or(RepositoryError::NotFound(id))?;
```

چرا ابتدا `Option` را به `Result` تبدیل می‌کنیم؟ آیا `Option` خودش نمی‌تواند خطا را مدیریت کند؟

**مرحله بعدی:** پیاده‌سازی `JsonTaskRepository` با `serde_json`، مدیریت فایل، خواندن و نوشتن امن اطلاعات و اتصال آن به همین Service، بدون تغییر منطق تجاری.

هدف این است که دقیقاً درک کنی چطور یک Trait باعث می‌شود بتوانیم پیاده‌سازی ذخیره‌سازی را عوض کنیم، بدون اینکه Service را بازنویسی کنیم.