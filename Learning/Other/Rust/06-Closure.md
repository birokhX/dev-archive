# **آموزش Closure در Rust از پایه تا استفاده در Task Manager**

مبحث **Closure** یکی از مفاهیم مهم Rust است. اگر آن را درست درک کنی، در پروژه‌های بزرگ با Iteratorها، مدیریت داده‌ها، Callbackها، پردازش مجموعه‌ها و حتی طراحی APIهای حرفه‌ای راحت‌تر کار می‌کنی.

هدف ما صرفاً حفظ کردن سینتکس نیست؛ می‌خواهیم بفهمیم Closure در Rust چگونه کار می‌کند و چرا به آن نیاز داریم.

مسیر آموزش:

1. مفهوم Closure و تفاوت آن با Function
    
2. ساختار و سینتکس Closure
    
3. Capture کردن متغیرهای محیط بیرون
    
4. سه Trait مهم: `Fn`، `FnMut` و `FnOnce`
    
5. مفهوم `move`
    
6. استفاده از Closure در Iterator
    
7. پیاده‌سازی چند تمرین و پروژه کوچک
    
8. استفاده واقعی در Task Manager
    

## **۱. Closure چیست؟**

Closure در واقع تابعی است که می‌تواند متغیرهای محیط اطراف خودش را نیز دریافت و استفاده کند.

ابتدا یک تابع معمولی ببین:

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn main() {
    let result = add(10, 20);

    println!("{result}");
}
```

حالا همان کار را با Closure انجام بده:

```rust
fn main() {
    let add = |a: i32, b: i32| -> i32 {
        a + b
    };

    let result = add(10, 20);

    println!("{result}");
}
```

این قسمت یک Closure است:

```rust
|a: i32, b: i32| -> i32 {
    a + b
}
```

اجزای آن:

| بخش      | کاربرد       |     |                     |     |
| -------- | ------------ | --- | ------------------- | --- |
| `        |              | `   | مشخص کردن پارامترها |     |
| `a: i32` | پارامتر اول  |     |                     |     |
| `b: i32` | پارامتر دوم  |     |                     |     |
| `-> i32` | نوع خروجی    |     |                     |     |
| `{}`     | بدنه Closure |     |                     |     |

یک نکته مهم: در Closure معمولاً نیازی نیست نوع پارامترها و خروجی را مشخص کنی؛ کامپایلر می‌تواند آن‌ها را استنباط کند.

مثلاً:

```rust
fn main() {
    let add = |a, b| a + b;

    println!("{}", add(10, 20));
}
```

**تفاوت مهم Function و Closure:**

Function برای دسترسی به اطلاعات بیرون باید آن‌ها را به‌عنوان آرگومان دریافت کند؛ اما Closure می‌تواند متغیرهای محیط خودش را مستقیماً Capture کند.

## **۲. اولین ویژگی مهم: Capture**

این مهم‌ترین بخش ابتدایی Closure است.

فرض کن در برنامه Task Manager یک عنوان داریم:

```rust
fn main() {
    let title = String::from("Learn Rust");

    let print_title = || {
        println!("{title}");
    };

    print_title();
}
```

سؤال: چرا Closure بدون اینکه `title` را به‌عنوان پارامتر دریافت کند، می‌تواند به آن دسترسی داشته باشد؟

چون Closure متغیر محیط بیرونی را Capture کرده است.

یعنی Closure متوجه شده که برای اجرای بدنه خودش به `title` نیاز دارد.

**تصویر ذهنی Capture**

**Environment**

title = "Learn Rust"

Capture

**Closure**

|| println!("")

به title دسترسی دارد

Closure بسته به نحوه استفاده از متغیرهای بیرونی، می‌تواند آن‌ها را به شکل‌های مختلف Capture کند:

### **حالت اول: Borrow به‌صورت Immutable**

```rust
fn main() {
    let title = String::from("Learn Rust");

    let print_title = || {
        println!("{title}");
    };

    print_title();
    print_title();

    println!("{title}");
}
```

اینجا Closure فقط مقدار را می‌خواند.

در نتیجه نیازی نیست مالکیت `title` را بگیرد؛ از Reference غیرقابل‌تغییر استفاده می‌کند.

### **حالت دوم: Borrow به‌صورت Mutable**

```rust
fn main() {
    let mut counter = 0;

    let mut increment = || {
        counter += 1;
    };

    increment();
    increment();

    println!("{counter}");
}
```

اینجا Closure مقدار `counter` را تغییر می‌دهد.

بنابراین:

- متغیر بیرونی باید `mut` باشد.
    
- خود Closure هم باید `mut` باشد.
    

چرا Closure باید `mut` باشد؟ چون Closure برای تغییر محیط Capture شده، به‌صورت mutable فراخوانی می‌شود.

### **حالت سوم: گرفتن Ownership**

```rust
fn main() {
    let title = String::from("Learn Rust");

    let print_title = move || {
        println!("{title}");
    };

    print_title();

    // println!("{title}"); // خطای Ownership
}
```

اینجا از `move` استفاده کردیم.

یعنی Closure مالکیت `title` را دریافت می‌کند.

این موضوع در کار با Threadها، Callbackها و مدیریت داده‌ها اهمیت زیادی دارد.

نکته: `move` الزاماً به این معنی نیست که Closure از نوع `FnOnce` است؛ نوع Trait به نحوه استفاده از متغیرهای Capture شده بستگی دارد.

## **۳. سه مفهوم حیاتی: Fn، FnMut و FnOnce**

این قسمت را باید کاملاً درک کنی؛ چون در پروژه‌های واقعی مرتب با آن‌ها مواجه می‌شوی.

Rust برای Closureها سه Trait اصلی دارد:

Fn

**خواندن اطلاعات**

Closure می‌تواند متغیرها را بدون تغییر بخواند و چندین بار اجرا شود.

```rust
let name = String::from("Rust");

let print = || println!("{name}");

print();
print();
```

FnMut

**تغییر اطلاعات**

Closure می‌تواند محیط Capture شده را تغییر دهد.

```rust
let mut count = 0;

let mut increment = || {
    count += 1;
};

increment();
increment();
```

FnOnce

**مصرف اطلاعات**

Closure می‌تواند مالکیت یک مقدار را مصرف کند؛ ممکن است فقط یک بار قابل اجرا باشد.

```rust
let name = String::from("Rust");

let consume = || {
    drop(name);
};

consume();
// consume(); // قابل اجرا نیست
```

برای درک بهتر، این جدول را به خاطر بسپار:

|Trait|رفتار|اجرا|
|---|---|---|
|`Fn`|خواندن|چند بار|
|`FnMut`|تغییر|چند بار|
|`FnOnce`|مصرف مالکیت|حداقل یک بار|

یک رابطه مهم نیز وجود دارد:

```
Fn ⊂ FnMut ⊂ FnOnce
```

یعنی Closureای که `Fn` را پیاده‌سازی می‌کند، می‌تواند در جایگاهی که `FnMut` یا `FnOnce` لازم است نیز استفاده شود.

اما برعکس آن همیشه امکان‌پذیر نیست.

## **۴. Closure در Functionهای دیگر**

اینجا وارد بخشی می‌شویم که در پروژه‌های بزرگ واقعاً کاربرد دارد.

فرض کن می‌خواهی یک تابع بسازی که یک عملیات را از بیرون دریافت کند و اجرا کند.

در Function معمولی چنین قابلیتی را با دریافت Function Pointer یا Generic می‌توان پیاده‌سازی کرد؛ با Closure هم می‌توانیم رفتار دلخواه را به تابع تزریق کنیم.

مثال:

```rust
fn execute<F>(operation: F)
where
    F: Fn(),
{
    operation();
}

fn main() {
    execute(|| {
        println!("Task executed!");
    });
}
```

بیاییم این قسمت را باز کنیم:

```rust
fn execute<F>(operation: F)
```

یعنی تابع `execute` یک پارامتر Generic به نام `F` دریافت می‌کند.

```rust
where
    F: Fn(),
```

یعنی نوع `F` باید Trait مربوط به Closureهای `Fn` را پیاده‌سازی کند.

در نهایت:

```rust
operation();
```

Closure دریافتی را اجرا می‌کنیم.

این الگو در Rust بسیار مهم است؛ چون به تو اجازه می‌دهد رفتار یک تابع را از بیرون تعیین کنی.

### **مثال کاربردی در Task Manager**

فرض کن می‌خواهی تابعی داشته باشی که وضعیت یک Task را بررسی کند:

```rust
struct Task {
    id: u32,
    title: String,
    completed: bool,
}

fn process_task<F>(task: &Task, condition: F)
where
    F: Fn(&Task) -> bool,
{
    if condition(task) {
        println!("Task is valid");
    }
}

fn main() {
    let task = Task {
        id: 1,
        title: String::from("Learn Rust"),
        completed: false,
    };

    process_task(&task, |task| {
        !task.completed
    });
}
```

اینجا اتفاق مهمی افتاده است:

تابع `process_task` نمی‌داند دقیقاً چه شرطی قرار است بررسی شود.

ما شرط را از بیرون به آن تزریق کرده‌ایم.

فردا می‌توانیم شرط دیگری ارسال کنیم:

```rust
process_task(&task, |task| {
    task.title.len() > 5
});
```

بدون اینکه تابع `process_task` را تغییر دهیم.

این همان انعطاف‌پذیری‌ای است که در طراحی APIهای حرفه‌ای به آن نیاز داری.

## **۵. Closure در Iteratorها**

اگر بخواهم یکی از مهم‌ترین کاربردهای Closure در Rust را معرفی کنم، قطعاً Iterator است.

فرض کن یک لیست از Taskها داریم:

```rust
let tasks = vec![
    String::from("Learn Rust"),
    String::from("Learn Laravel"),
    String::from("Learn Docker"),
];
```

می‌خواهیم فقط Taskهایی را انتخاب کنیم که عنوانشان شامل Rust است.

```rust
let filtered: Vec<String> = tasks
    .into_iter()
    .filter(|task| task.contains("Rust"))
    .collect();
```

اینجا سه مفهوم وجود دارد:

|متد|کاربرد|
|---|---|
|`into_iter()`|ایجاد Iterator با انتقال مالکیت عناصر|
|`filter()`|انتخاب عناصر بر اساس شرط|
|`collect()`|تبدیل Iterator به Collection|

این قسمت:

```rust
.filter(|task| task.contains("Rust"))
```

Closure است.

`filter` برای هر عنصر Closure را اجرا می‌کند و اگر خروجی `true` باشد، آن عنصر را نگه می‌دارد.

چند متد دیگر که باید یاد بگیری:

```rust
// تبدیل عناصر
.map(|task| task.title)

// فیلتر کردن
.filter(|task| task.completed)

// بررسی وجود حداقل یک عنصر
.any(|task| task.completed)

// بررسی تمام عناصر
.all(|task| task.completed)

// مرتب‌سازی
.sort_by_key(|task| task.title.clone())
```

نکته: `map` مقدار جدید تولید می‌کند، `filter` عنصر اصلی را نگه می‌دارد یا حذف می‌کند. همچنین `filter` معمولاً Predicate را با Reference به عنصر دریافت می‌کند.

## **۶. چند پروژه کوچک برای تسلط بر Closure**

پیشنهاد من این است که فعلاً وارد موضوعات پیچیده نشویم. این چهار تمرین را به ترتیب انجام بده.

**پروژه اول: Calculator**

مقدماتی

یک Calculator بساز که عملیات را با Closure دریافت کند.

```rust
fn calculate<F>(a: i32, b: i32, operation: F) -> i32
where
    F: Fn(i32, i32) -> i32,
{
    operation(a, b)
}

fn main() {
    let result = calculate(10, 5, |a, b| a + b);

    println!("{result}");
}
```

تمرین:

- جمع
    
- تفریق
    
- ضرب
    
- تقسیم
    
    **پروژه دوم: Counter**
    
    مقدماتی
    
    یک Counter بساز که با Closure مقدار داخلی را تغییر دهد.
    

```rust
fn main() {
    let mut count = 0;

    let mut increment = || {
        count += 1;
    };

    increment();
    increment();
    increment();

    println!("{count}");
}
```

تمرین: یک Closure دیگر برای کاهش مقدار بساز.

**پروژه سوم: Task Filter**

متوسط

یک لیست از Taskها بساز و با Closure موارد زیر را فیلتر کن:

- Taskهای تکمیل‌شده
    
- Taskهای تکمیل‌نشده
    
- Taskهایی که عنوانشان شامل کلمه Rust است
    
- Taskهایی که ID آن‌ها بیشتر از 5 است
    

**پروژه چهارم: Task Processor**

متوسط

تابعی بساز که یک Task و یک Closure دریافت کند و عملیات موردنظر را روی آن اجرا کند.

مثلاً:

```rust
update_task(&mut task, |task| {
    task.completed = true;
});
```

این پروژه برای درک Generic، `FnMut` و طراحی API بسیار مفید است.

## **۷. ارتباط مستقیم Closure با معماری Task Manager**

در پروژه فعلی‌ات که Repositoryهای `InMemoryTaskRepository` و `JsonTaskRepository` را داری، چند کاربرد واقعی وجود دارد:

| محل استفاده | کاربرد Closure         |
| ----------- | ---------------------- |
| Repository  | فیلتر کردن Taskها      |
| Service     | اجرای عملیات روی Task  |
| Iterator    | تبدیل و پردازش داده‌ها |
| Sorting     | مرتب‌سازی بر اساس فیلد |
| Callback    | تزریق رفتار به متدها   |

برای مثال، می‌توانیم در آینده چنین APIای داشته باشیم:

```rust
pub fn update<F>(&mut self, id: u32, operation: F)
where
    F: FnOnce(&mut Task),
{
    // پیدا کردن Task

    // اجرای operation روی Task
}
```

و نحوه استفاده:

```rust
repository.update(1, |task| {
    task.completed = true;
});
```

اینجا `FnOnce` انتخاب مناسبی است، چون عملیات Update ممکن است فقط یک بار برای Task اجرا شود.

این الگو باعث می‌شود Repository مسئول پیدا کردن و مدیریت Task باشد و نحوه تغییر Task را مصرف‌کننده تعیین کند.

البته در نسخه نهایی باید مدیریت خطا و بازگرداندن `Result` را هم اضافه کنیم.

## **۸. تمرین ارزیابی درک تو**

قبل از اینکه وارد مباحث پیشرفته‌تر شویم، این سه سؤال را جواب بده. هدفم این است که بفهمم Closure را واقعاً درک کرده‌ای یا فقط سینتکس آن را یاد گرفته‌ای.

**آزمون Closure**

0 از ۳ پاسخ

**سؤال** **1****:** **چرا در این کد Closure به mut نیاز دارد؟**

let mut count = 0;  
let mut increment = || count += 1;

چون Closure متغیر بیرونی را تغییر می‌دهد
چون تمام Closureها باید mut باشند
چون count از نوع i32 است

**سؤال** **2****:** **کدام Trait برای Closureای مناسب است که فقط اطلاعات را بخواند؟**

let name = String::from("Rust");  
let print = || println!("{name}");

FnMut
Fn
FnOnce

**سؤال** **3****:** **وظیفه filter در این کد چیست؟**

.filter(|task| task.completed)

تغییر وضعیت Task
حذف تمام Taskها
نگه داشتن Taskهایی که completed آن‌ها true است
بررسی پاسخ‌ها

**ترتیب پیشنهادی من:** ابتدا این مفاهیم را مسلط شو، سپس می‌رویم سراغ Lifetime در Closureها، Trait Boundهای پیشرفته، `move` در Thread و در نهایت پیاده‌سازی یک API تمیز برای Repository پروژه Task Manager.

یک نکته را فراموش نکن: هدف تو این نیست که فقط بتوانی Closure بنویسی؛ باید بتوانی تشخیص بدهی چه زمانی `Fn`، چه زمانی `FnMut` و چه زمانی `FnOnce` انتخاب درستی است.

اگر ترجیح می‌دهی این مباحث را به‌صورت گفت‌وگوی صوتی و همراه با مثال کدنویسی تمرین کنی، دکمه زیر یک گفت‌وگوی صوتی جدید در تب جداگانه باز می‌کند.