برای اینکه پایه‌ها را واقعاً یاد بگیری، این مسیر را دنبال می‌کنیم:

1. **Struct، Enum و Pattern Matching** — مدل‌سازی داده و منطق برنامه
    
2. **Option و Result** — مدیریت مقدارهای ناموجود و خطاها
    
3. **Ownership، Borrowing و References** — مهم‌ترین بخش Rust
    
4. **Modules، Crates و Visibility** — ساختاردهی پروژه
    
5. **Traits و Generics** — نوشتن کد قابل استفاده مجدد
    
6. **Error Handling و Testing** — اصول ضروری کدنویسی حرفه‌ای
    

در این درس سراغ مرحله اول می‌رویم و آن را با یک مثال پیوسته از سیستم مدیریت کاربران یاد می‌گیریم. مباحثی مثل Ownership را هم فعلاً فقط در حد نیاز معرفی می‌کنم؛ آموزش عمیق آن‌ها درس جداگانه دارد.

# **درس سوم Rust: Struct، Enum و Pattern Matching**

این سه مفهوم جزو مهم‌ترین ابزارهای مدل‌سازی در Rust هستند. در پروژه‌های Backend دائماً با آن‌ها سروکار داری؛ مثلاً وقتی می‌خواهی User، Ticket، Role، Status یا پاسخ یک API را مدل کنی.

## **۱. Struct چیست و چرا به آن نیاز داریم؟**

تا اینجا برای نگهداری داده‌ها از متغیرها و Collectionها استفاده کردی:

```rust
let user_id = 1001;
let user_name = String::from("Sara");
let user_email = String::from("sara@example.com");
let is_active = true;
```

مشکل این روش چیست؟

این داده‌ها همگی متعلق به یک کاربر هستند، اما هیچ ارتباط ساختاری بین آن‌ها وجود ندارد. وقتی تعداد کاربران و ویژگی‌هایشان زیاد شود، مدیریت آن‌ها دشوار می‌شود.

در PHP احتمالاً چنین چیزی می‌نوشتی:

```php
$user = [
    'id' => 1001,
    'name' => 'Sara',
    'email' => 'sara@example.com',
    'is_active' => true,
];
```

در Rust برای چنین کاری از `struct` استفاده می‌کنیم.

### **تعریف Struct**

```rust
struct User {
    id: u64,
    name: String,
    email: String,
    is_active: bool,
}
```

اینجا یک نوع داده جدید به نام `User` تعریف کرده‌ایم.

نکات مهم:

- `struct` برای تعریف یک ساختار داده استفاده می‌شود.
    
- هر ویژگی داخل Struct را Field می‌نامیم.
    
- هر Field باید نوع داده مشخصی داشته باشد.
    
- نام Struct با PascalCase نوشته می‌شود.
    
- نام Fieldها با snake_case نوشته می‌شود.
    

حالا می‌توانیم از آن نمونه بسازیم:

```rust
fn main() {
    let user = User {
        id: 1001,
        name: String::from("Sara"),
        email: String::from("sara@example.com"),
        is_active: true,
    };

    println!("User ID: {}", user.id);
    println!("Name: {}", user.name);
    println!("Email: {}", user.email);
}
```

برای دسترسی به فیلدها از `.` استفاده می‌کنیم:

```rust
user.id
user.name
user.email
```

این ساختار از نظر کاربرد به یک Object در PHP شباهت دارد، اما Struct در Rust یک نوع داده مشخص و ایستا است و سیستم نوع‌دهی Rust آن را کنترل می‌کند.

### **تغییر دادن فیلدهای Struct**

در Rust متغیرها به‌صورت پیش‌فرض immutable هستند.

بنابراین این کد خطا می‌دهد:

```rust
let user = User {
    id: 1001,
    name: String::from("Sara"),
    email: String::from("sara@example.com"),
    is_active: true,
};

// خطا
user.is_active = false;
```

باید متغیر را mutable تعریف کنی:

```rust
let mut user = User {
    id: 1001,
    name: String::from("Sara"),
    email: String::from("sara@example.com"),
    is_active: true,
};

user.is_active = false;
```

نکته مهم: با `mut` کردن متغیر، امکان تغییر فیلدهای آن را فراهم می‌کنی. این کار به معنی mutable بودن خود Struct در تمام نقاط برنامه نیست.

## **۲. متدها و impl در Rust**

تا اینجا Struct فقط داده نگهداری می‌کرد. اما معمولاً می‌خواهیم رفتارهای مرتبط با همان داده را هم تعریف کنیم.

مثلاً یک کاربر باید بتواند:

- فعال شود.
    
- غیرفعال شود.
    
- وضعیت خودش را گزارش کند.
    
- مشخص کند آیا اجازه ورود به پنل مدیریت دارد یا نه.
    

در Rust برای تعریف متدها و توابع مرتبط با یک نوع داده از `impl` استفاده می‌کنیم.

```rust
struct User {
    id: u64,
    name: String,
    email: String,
    is_active: bool,
}

impl User {
    fn activate(&mut self) {
        self.is_active = true;
    }

    fn deactivate(&mut self) {
        self.is_active = false;
    }

    fn is_active(&self) -> bool {
        self.is_active
    }
}
```

حالا می‌توانیم از این متدها استفاده کنیم:

```rust
fn main() {
    let mut user = User {
        id: 1001,
        name: String::from("Sara"),
        email: String::from("sara@example.com"),
        is_active: false,
    };

    user.activate();

    println!("{}", user.is_active());

    user.deactivate();

    println!("{}", user.is_active());
}
```

### **تفاوت self، &self و &mut self**

این بخش را جدی بگیر؛ در آینده وقتی Ownership و Borrowing را یاد بگیری، اهمیتش را بهتر درک می‌کنی.

|شکل|مفهوم|
|---|---|
|`self`|متد مالکیت خود Struct را دریافت می‌کند.|
|`&self`|متد فقط به‌صورت غیرقابل‌تغییر به Struct دسترسی دارد.|
|`&mut self`|متد اجازه تغییر Struct را دارد.|

فعلاً این سه قانون را به خاطر بسپار:

**برای خواندن اطلاعات از** `&self` **استفاده کن.**

```rust
fn get_email(&self) -> &str {
    &self.email
}
```

**برای تغییر اطلاعات از** `&mut self` **استفاده کن.**

```rust
fn activate(&mut self) {
    self.is_active = true;
}
```

**از** `self` **زمانی استفاده کن که قرار است خود مقدار را دریافت کنی؛ جزئیات آن را در درس Ownership بررسی می‌کنیم.**

### **Self چیست؟**

به این کد توجه کن:

```rust
impl User {
    fn new(
        id: u64,
        name: String,
        email: String,
    ) -> Self {
        Self {
            id,
            name,
            email,
            is_active: false,
        }
    }
}
```

`Self` به نوعی اشاره می‌کند که این `impl` برای آن نوشته شده است؛ در اینجا یعنی `User`.

تابع `new` یک تابع مرتبط با User است، اما متد معمولی نیست؛ چون پارامتر `self` ندارد.

به آن Associated Function می‌گوییم.

استفاده:

```rust
let user = User::new(
    1001,
    String::from("Sara"),
    String::from("sara@example.com"),
);
```

در Rust تعریف تابع `new` اجباری نیست، اما یک قرارداد بسیار رایج برای ساختن نمونه‌های Struct است.

## **۳. Enum چیست؟**

حالا فرض کن می‌خواهیم وضعیت یک کاربر را نگهداری کنیم.

وضعیت کاربر می‌تواند یکی از این موارد باشد:

- Active
    
- Pending
    
- Suspended
    

می‌توانیم از String استفاده کنیم:

```rust
let status = String::from("active");
```

اما این روش مشکل دارد.

مثلاً برنامه‌نویس ممکن است اشتباهاً بنویسد:

```rust
let status = String::from("actve");
```

کامپایلر متوجه این اشتباه معنایی نمی‌شود؛ چون از نظر نوع داده، یک String معتبر است.

در Rust برای تعریف مجموعه‌ای محدود از حالت‌های ممکن از `enum` استفاده می‌کنیم.

```rust
enum UserStatus {
    Active,
    Pending,
    Suspended,
}
```

حالا وضعیت کاربر باید یکی از این سه حالت باشد:

```rust
let status = UserStatus::Active;
```

استفاده از Enum باعث می‌شود نتوانی هر رشته دلخواهی را به‌عنوان وضعیت معتبر وارد کنی.

### **استفاده Enum در Struct**

```rust
#[derive(Debug)]
enum UserStatus {
    Active,
    Pending,
    Suspended,
}

struct User {
    id: u64,
    name: String,
    status: UserStatus,
}
```

ساخت کاربر:

```rust
let user = User {
    id: 1001,
    name: String::from("Sara"),
    status: UserStatus::Active,
};
```

دقت کن:

```rust
status: UserStatus::Active
```

نه:

```rust
status: "active"
```

این تفاوت از نظر طراحی Backend بسیار مهم است. به‌جای تکیه بر رشته‌های پراکنده و مستعد اشتباه، وضعیت‌ها را با یک نوع داده مشخص تعریف می‌کنی.

### **Enum می‌تواند داده هم نگهداری کند**

این یکی از قابلیت‌های مهم Rust است.

```rust
enum UserStatus {
    Active,

    Pending,

    Suspended {
        reason: String,
    },
}
```

حالا حالت Suspended می‌تواند علاوه بر مشخص کردن وضعیت، دلیل تعلیق را هم نگهداری کند:

```rust
let status = UserStatus::Suspended {
    reason: String::from("Violation of terms"),
};
```

این ویژگی برای طراحی مدل‌های واقعی بسیار کاربردی است.

مثلاً می‌توانی وضعیت یک پرداخت را چنین طراحی کنی:

```rust
enum PaymentStatus {
    Pending,
    Successful {
        transaction_id: String,
    },
    Failed {
        reason: String,
    },
}
```

هر حالت فقط اطلاعات مرتبط با خودش را نگهداری می‌کند.

## **۴. Pattern Matching و دستور match**

حالا که Enum را یاد گرفتی، باید بتوانی حالت‌های مختلف آن را بررسی کنی.

برای این کار از `match` استفاده می‌کنیم.

```rust
enum UserStatus {
    Active,
    Pending,
    Suspended,
}

fn main() {
    let status = UserStatus::Active;

    match status {
        UserStatus::Active => {
            println!("User is active");
        }

        UserStatus::Pending => {
            println!("User is waiting for approval");
        }

        UserStatus::Suspended => {
            println!("User is suspended");
        }
    }
}
```

به این کار Pattern Matching می‌گوییم.

### **یک ویژگی مهم match**

کامپایلر Rust بررسی می‌کند که تمام حالت‌های ممکن پوشش داده شده باشند.

مثلاً اگر فقط دو حالت را بررسی کنی:

```rust
match status {
    UserStatus::Active => println!("Active"),
    UserStatus::Pending => println!("Pending"),
}
```

کامپایلر خطا می‌دهد؛ چون حالت `Suspended` را فراموش کرده‌ای.

این ویژگی در پروژه‌های بزرگ بسیار ارزشمند است. فرض کن بعداً یک وضعیت جدید به سیستم اضافه شود؛ کامپایلر نقاطی را که باید اصلاح شوند به تو نشان می‌دهد.

### **استفاده از** `_`

گاهی لازم نیست تمام حالت‌ها را جداگانه بررسی کنی:

```rust
match status {
    UserStatus::Active => println!("Active"),

    _ => println!("Not active"),
}
```

علامت `_` یعنی تمام حالت‌هایی که در شاخه‌های قبلی پوشش داده نشده‌اند.

اما یک توصیه معماری:

برای منطق‌های مهم و حساس مثل پرداخت، دسترسی‌ها، مجوزها و گردش وضعیت تیکت، بهتر است تا جای ممکن حالت‌ها را صریح بررسی کنی. استفاده بی‌رویه از `_` ممکن است باعث شود اضافه شدن یک حالت جدید را متوجه نشوی.

### **match یک Expression است**

یعنی می‌تواند خروجی تولید کند:

```rust
let access_level = match status {
    UserStatus::Active => 1,
    UserStatus::Pending => 0,
    UserStatus::Suspended => -1,
};

println!("Access level: {}", access_level);
```

در این مثال خروجی تمام شاخه‌ها از نوع `i32` است.

این نکته را به خاطر بسپار: در Rust بسیاری از ساختارهایی که در زبان‌های دیگر صرفاً دستور هستند، می‌توانند مقدار تولید کنند.

## **۵. استفاده از Enumهایی که داده دارند**

حالا مثال قبلی را کمی واقعی‌تر کنیم:

```rust
#[derive(Debug, PartialEq, Eq)]
enum UserStatus {
    Active,

    Pending,

    Suspended {
        reason: String,
    },
}
```

برای بررسی این وضعیت‌ها:

```rust
fn print_status(status: &UserStatus) {
    match status {
        UserStatus::Active => {
            println!("User is active");
        }

        UserStatus::Pending => {
            println!("User is pending");
        }

        UserStatus::Suspended { reason } => {
            println!("Suspended because: {}", reason);
        }
    }
}
```

اینجا دو نکته جدید داریم:

**اول:**

```rust
status: &UserStatus
```

به تابع یک Reference داده‌ایم تا بتواند وضعیت را بخواند، بدون اینکه مالکیت آن را دریافت کند. مفهوم Ownership را در درس بعدی عمیقاً بررسی می‌کنیم.

**دوم:**

```rust
UserStatus::Suspended { reason }
```

این الگو مقدار `reason` را از داخل Variant استخراج می‌کند.

به این کار Destructuring می‌گوییم.

همچنین `reason` اینجا یک Reference به String داخل وضعیت است، نه یک String جدید.

## **۶. تفاوت match و if let**

گاهی فقط یک حالت برایمان اهمیت دارد.

مثلاً فقط می‌خواهیم بفهمیم کاربر Suspended است یا نه.

در چنین موقعیتی `if let` گزینه مناسبی است:

```rust
let status = UserStatus::Suspended {
    reason: String::from("Security violation"),
};

if let UserStatus::Suspended { reason } = &status {
    println!("Reason: {}", reason);
}
```

تفاوت کاربردی:

- `match`: زمانی که لازم داری حالت‌های مختلف را بررسی کنی.
    
- `if let`: زمانی که فقط یک الگوی مشخص برایت مهم است.
    

مثلاً در Backend ممکن است فقط بخواهی بررسی کنی آیا یک پاسخ از نوع خاصی است یا نه.

## **۷. Attribute و derive چیست؟**

در مثال‌ها چند بار این عبارت را دیدی:

```
#[derive(Debug, PartialEq, Eq)]
```

این یک Attribute است که به کامپایلر اطلاعاتی درباره نوع داده می‌دهد.

برای مثال:

```rust
#[derive(Debug)]
struct User {
    id: u64,
    name: String,
}
```

حالا می‌توانی بنویسی:

```rust
println!("{:?}", user);
```

بدون `Debug`، نمایش این Struct با فرمت `{:?}` امکان‌پذیر نیست.

مهم‌ترین مواردی که فعلاً باید بشناسی:

|Trait|کاربرد|
|---|---|
|`Debug`|نمایش مقدار برای Debugging|
|`Clone`|ساخت یک کپی با فراخوانی صریح|
|`Copy`|کپی ضمنی برای انواع مناسب|
|`PartialEq`|امکان مقایسه با `==` و `!=`|
|`Eq`|برابری کامل؛ در کنار PartialEq برای انواع مناسب|

نکته مهم: هر نوع داده‌ای را نباید بی‌دلیل `Clone` یا `Copy` کنی.

مثلاً Enum ساده زیر:

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
enum UserRole {
    Admin,
    SupportAgent,
    Customer,
}
```

می‌تواند `Copy` داشته باشد؛ چون فقط چند Variant بدون داده غیرقابل‌کپی دارد.

اما Struct حاوی `String` را نمی‌توان به همین سادگی `Copy` کرد. دلیل دقیقش به Ownership و نحوه مدیریت حافظه در Rust مربوط است.

# **۸. حالا همه مفاهیم را در یک مثال Backend ببین**

هدف: طراحی بخش کوچکی از سیستم مدیریت کاربران.

فایل src/main.rs

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
enum UserRole {
    Admin,
    SupportAgent,
    Customer,
}

#[derive(Debug, PartialEq, Eq)]
enum UserStatus {
    Active,
    Pending,
    Suspended {
        reason: String,
    },
}

#[derive(Debug)]
struct User {
    id: u64,
    name: String,
    email: String,
    role: UserRole,
    status: UserStatus,
}

impl User {
    fn new(
        id: u64,
        name: String,
        email: String,
        role: UserRole,
    ) -> Self {
        Self {
            id,
            name,
            email,
            role,
            status: UserStatus::Pending,
        }
    }

    fn activate(&mut self) {
        self.status = UserStatus::Active;
    }

    fn suspend(&mut self, reason: String) {
        self.status = UserStatus::Suspended {
            reason,
        };
    }

    fn is_active(&self) -> bool {
        match &self.status {
            UserStatus::Active => true,
            _ => false,
        }
    }

    fn can_manage_users(&self) -> bool {
        self.is_active() && self.role == UserRole::Admin
    }

    fn status_label(&self) -> &'static str {
        match &self.status {
            UserStatus::Active => "فعال",
            UserStatus::Pending => "در انتظار تأیید",
            UserStatus::Suspended { .. } => "تعلیق شده",
        }
    }

    fn print_status_details(&self) {
        match &self.status {
            UserStatus::Active => {
                println!("کاربر فعال است");
            }

            UserStatus::Pending => {
                println!("کاربر هنوز تأیید نشده است");
            }

            UserStatus::Suspended { reason } => {
                println!("دلیل تعلیق: {}", reason);
            }
        }
    }
}

fn main() {
    let mut user = User::new(
        1001,
        String::from("Sara"),
        String::from("sara@example.com"),
        UserRole::Admin,
    );

    println!("Status: {}", user.status_label());

    user.activate();

    println!("Active: {}", user.is_active());

    println!(
        "Can manage users: {}",
        user.can_manage_users()
    );

    user.suspend(String::from("Security violation"));

    println!("Status: {}", user.status_label());

    user.print_status_details();

    println!("{:#?}", user);
}
```

### **این کد چه چیزهایی را به هم متصل کرد؟**

**Struct — مدل اصلی داده**

`User` تمام اطلاعات مرتبط با یک کاربر را نگهداری می‌کند.

**Enum — تعریف حالت‌های معتبر**

`UserRole` نقش کاربر و `UserStatus` وضعیت او را مشخص می‌کنند.

**impl — تعریف رفتار**

فعال‌سازی، تعلیق و بررسی دسترسی داخل `impl User` قرار گرفته‌اند.

**match — تصمیم‌گیری بر اساس وضعیت**

برنامه برای هر وضعیت رفتار مشخصی دارد.

این مدل هنوز یک سیستم احراز هویت یا Authorization واقعی نیست؛ اما پایه‌ای مناسب برای مدل‌سازی دامنه یک Backend است.

# **۹. نکات مهمی که در همین مرحله باید بشناسی**

این موارد را لازم نیست همین امروز عمیق یاد بگیری، اما باید بدانی وجود دارند:

|مبحث|اهمیت|زمان یادگیری|
|---|---|---|
|Tuple Struct|متوسط|همین مراحل ابتدایی|
|Unit Struct|کم|فعلاً فقط آشنایی|
|Struct Destructuring|مهم|بعد از Ownership|
|Struct Update Syntax|متوسط|بعد از Ownership|
|Match Guards|متوسط|بعد از تسلط به match|
|`if let` و `let...else`|مهم|همین مراحل ابتدایی|
|`Option<T>`|بسیار مهم|درس بعدی|
|`Result<T, E>`|بسیار مهم|درس بعدی|
|Slices مثل `&[T]`|بسیار مهم|همراه Ownership|
|Visibility و `pub`|مهم|هنگام Modules|

عبارت‌های مناسب برای جست‌وجو در مستندات یا منابع آموزشی:

- `Rust tuple structs and unit structs`
    
- `Rust match guards`
    
- `Rust let else`
    
- `Rust destructuring structs and enums`
    

فعلاً وارد Lifetimes، Smart Pointers، Async و Macros پیشرفته نشو. این مباحث برای مراحل بعد هستند.

# **۱۰. تمرین عملی — User Management Core**

حالا نوبت توست. قرار نیست فقط کد بالا را کپی کنی؛ باید یک نسخه مستقل از آن بسازی.

**هدف: طراحی هسته مدیریت کاربران یک سیستم Backend.**

### **مشخصات پروژه**

**۱. Enum نقش کاربران**

سه نقش تعریف کن:

```rust
Admin
SupportAgent
Customer
```

**۲. Enum وضعیت کاربران**

چهار وضعیت تعریف کن:

```rust
Active
Pending
Suspended { reason: String }
Banned { reason: String }
```

**۳. Struct کاربر**

فیلدهای زیر را داشته باشد:

```rust
id: u64
name: String
email: String
role: UserRole
status: UserStatus
```

**۴. متدهای موردنیاز**

در `impl User` این متدها را پیاده‌سازی کن:

|متد|وظیفه|
|---|---|
|`new()`|ساخت کاربر با وضعیت اولیه Pending|
|`activate()`|فعال کردن کاربر|
|`suspend(reason)`|تعلیق کاربر با دلیل|
|`ban(reason)`|مسدود کردن کاربر با دلیل|
|`is_active()`|بررسی فعال بودن کاربر|
|`can_manage_users()`|فقط Admin فعال اجازه مدیریت کاربران داشته باشد|
|`status_label()`|برگرداندن عنوان فارسی وضعیت|

**۵. بخش اجرای برنامه**

در `main`:

1. یک Admin ایجاد کن.
    
2. یک SupportAgent ایجاد کن.
    
3. یک Customer ایجاد کن.
    
4. Admin را فعال کن و دسترسی مدیریتی‌اش را بررسی کن.
    
5. SupportAgent را تعلیق کن و دلیل تعلیق را نمایش بده.
    
6. Customer را مسدود کن و وضعیتش را نمایش بده.
    

### **قوانین تمرین**

- برای وضعیت و نقش از Enum استفاده کن، نه String.
    
- منطق مربوط به User را داخل `impl User` قرار بده.
    
- برای بررسی حالت‌ها از `match` استفاده کن.
    
- برای خواندن از `&self` و برای تغییر از `&mut self` استفاده کن.
    
- از `clone()` بی‌دلیل استفاده نکن.
    
- کد باید بدون Warning و Error کامپایل شود.
    

بعد از پیاده‌سازی اجرا کن:

```bash
cargo check
cargo run
```

و کد کامل `main.rs` را بفرست تا از نظر طراحی، صحت منطق، استفاده از Enum، متدها و نکات Ownership بررسی‌اش کنیم.

## **نقشه باقی‌مانده مباحث پایه Rust**

برای اینکه بدانی چه چیزهایی هنوز مانده و چه زمانی واقعاً می‌توانیم بگوییم مبانی Rust را یاد گرفته‌ای، این ترتیب را حفظ می‌کنیم:

1. **Struct، Enum و Pattern Matching**
    
    درس فعلی
    
    مدل‌سازی داده و منطق برنامه.
    
2. **Option و Result**
    
    مدیریت نبودن مقدار، خطاها و خروجی توابع.
    
3. **Ownership و Borrowing**
    
    مالکیت حافظه، انتقال مقدار، Reference و Mutable Reference.
    
    بسیار حیاتی
    
4. **String، Slice و Lifetime**
    
    درک دقیق رشته‌ها، ارجاع‌ها و طول عمر داده‌ها.
    
5. **Collections و Iterator پیشرفته**
    
    `Vec`، `HashMap`، `HashSet`، Iterator، Closure و روش‌های پردازش داده.
    
6. **Modules، Crates و Packages**
    
    ساختار پروژه، `mod`، `pub`، `use` و مدیریت وابستگی‌ها با Cargo.
    
7. **Traits و Generics**
    
    انتزاع، قابلیت استفاده مجدد و طراحی APIهای قابل توسعه.
    
8. **Error Handling و Testing**
    
    مدیریت خطای حرفه‌ای، تست واحد و تست یکپارچه.
    

**یک نکته مهم:** در Rust صرفاً بلد بودن Syntax کافی نیست. ممکن است کسی Struct و Enum را خوب بنویسد، اما هنوز متوجه نشود چرا یک مقدار Move شده، چرا Borrow Checker خطا داده یا چرا یک Reference معتبر نیست. تا زمانی که Ownership و Borrowing را درست یاد نگرفته باشی، نمی‌توانیم بگوییم پایه Rust را کامل بلدی.

تمرین User Management را انجام بده؛ بعد سراغ `Option<T>` و `Result<T, E>` می‌رویم تا قبل از ورود به سخت‌ترین بخش Rust، مدل‌سازی داده و منطق برنامه را محکم کرده باشی.