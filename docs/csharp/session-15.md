---
title: جلسهٔ پانزدهم · فایل، Serialization و Repository Pattern
---

# جلسهٔ پانزدهم · ذخیره‌سازی در فایل و Repository Pattern

<div class="lesson-intro">تاریخ برگزاری: <bdi dir="ltr">1405/09/12</bdi><br>در این جلسه ابتدا دربارهٔ استفادهٔ درست از AI برای یادگیری صحبت کردیم. سپس ذخیره و خواندن متن با کلاس <code>File</code>، مفهوم Serialization و Deserialization، کتابخانهٔ Newtonsoft.Json، خطای Self-referencing loop و در نهایت Repository Pattern را بررسی کردیم.</div>

تا اینجا پروژهٔ گلستان داده‌ها را داخل حافظه نگه می‌داشت. این روش برای شروع آموزش مناسب است، اما با بسته‌شدن برنامه اطلاعات از بین می‌رود. در این جلسه می‌خواهیم داده را در فایل نگه داریم و هم‌زمان متوجه شویم چرا وابسته‌کردن تمام برنامه به یک روش ذخیره‌سازی، تغییرات آینده را سخت می‌کند.

## ۱. استفادهٔ درست از AI در مسیر یادگیری

در یک دورهٔ آموزشی نمی‌توان تمام جزئیات یک زبان یا فریم‌ورک را در کلاس توضیح داد. AI می‌تواند مانند یک دستیار آموزشی همیشه در دسترس عمل کند:

- یک مفهوم را با زبان ساده‌تر توضیح دهد؛
- مثال دیگری ارائه کند؛
- برای تمرین سؤال تولید کند؛
- کد ما را بررسی کند و دربارهٔ خطا سرنخ بدهد؛
- پاسخ ما را با یک راه‌حل دیگر مقایسه کند.

اما هدف این مرحله **یادگرفتن فکرکردن و کدنویسی** است، نه فقط تحویل‌دادن کدی که اجرا می‌شود.

### یک prompt ضعیف

```text
Write a student management program in C#.
```

احتمالاً AI یک پروژهٔ کامل با موضوعاتی تولید می‌کند که هنوز نخوانده‌ایم. شاید کد کار کند، اما دانشجو نمی‌داند چرا نوشته شده است و نمی‌تواند آن را تغییر دهد.

### یک prompt آموزشی بهتر

```text
I am a beginner learning C#.
I already know classes, inheritance, interfaces, List, and basic methods.
Teach me File.WriteAllText step by step.
Use top-level statements and do not use advanced concepts.
First explain the idea, then show one small example,
and finally give me an exercise without its answer.
```

یک prompt خوب اطلاعات زیر را روشن می‌کند:

1. سطح فعلی من چیست؟
2. چه چیزهایی را قبلاً خوانده‌ام؟
3. دقیقاً چه موضوعی را می‌خواهم یاد بگیرم؟
4. چه چیزهایی فعلاً نباید وارد پاسخ شوند؟
5. پاسخ با چه ساختاری ارائه شود؟

### به‌جای درخواست جواب، فرایند را بخواه

```text
Do not write the final code yet.
Ask me questions that help me solve the problem myself.
If my approach has a problem, give me one hint at a time.
```

این روش باعث می‌شود AI جای فکرکردن ما را نگیرد.

### بعد از دریافت پاسخ چه کنیم؟

برای هر کدی که AI پیشنهاد می‌دهد، باید بتوانیم پاسخ این سؤال‌ها را بدهیم:

- هر خط چه کاری انجام می‌دهد؟
- چرا این روش انتخاب شده است؟
- ورودی و خروجی چیست؟
- اگر یک مقدار تغییر کند چه اتفاقی می‌افتد؟
- چه خطاهایی ممکن است رخ دهد؟
- آیا کد فقط از مطالبی استفاده می‌کند که تا اینجا یاد گرفته‌ایم؟

اگر نمی‌توانیم کد را توضیح دهیم، هنوز آن کد را یاد نگرفته‌ایم؛ حتی اگر بدون خطا اجرا شود.

> از AI برای توضیح، سؤال، تمرین، بازخورد و گرفتن hint استفاده کن. کد نهایی را بدون فهمیدن copy/paste نکن.

همچنین ممکن است پاسخ AI اشتباه، قدیمی یا نامتناسب با پروژه باشد. برای نکته‌ای که با جزوه یا کد کلاس تناقض دارد، از mentor یا مدرس سؤال کنیم.

## ۲. چرا می‌خواهیم داده را در فایل ذخیره کنیم؟

لیست‌های `InMemoryDB` فقط در حافظهٔ برنامه قرار دارند:

```text
اجرای برنامه
    ↓
ساخت Listها در حافظه
    ↓
ثبت دانشجو و کلاس
    ↓
بسته‌شدن برنامه
    ↓
از بین رفتن داده‌های داخل حافظه
```

برای تمرین OOP این رفتار مشکلی نداشت، اما یک سامانهٔ واقعی باید اطلاعات را بعد از بسته‌شدن برنامه نیز نگه دارد. یکی از ساده‌ترین راه‌های ماندگارکردن داده، ذخیره‌کردن آن در فایل است.

```text
حافظه یا Memory       سریع و موقت
فایل یا File          ماندگار روی دیسک
پایگاه داده Database  ماندگار و مناسب نیازهای بزرگ‌تر
```

فعلاً فایل را یاد می‌گیریم؛ هدف این نیست که بگوییم فایل همیشه بهترین محل ذخیره‌سازی است.

## ۳. آشنایی مقدماتی با کلاس `File`

کلاس `File` در namespace به نام `System.IO` قرار دارد و متدهای آماده‌ای برای کارهای سادهٔ فایل ارائه می‌کند.

در بیشتر پروژه‌های جدید، `System.IO` از طریق implicit using در دسترس است. در صورت نیاز می‌توانیم آن را صریح بنویسیم:

```csharp
using System.IO;
```

متدهایی که فعلاً نیاز داریم:

| متد | کاربرد |
| --- | --- |
| `File.WriteAllText` | نوشتن تمام متن در فایل |
| `File.ReadAllText` | خواندن تمام متن فایل |
| `File.Exists` | بررسی وجود فایل |
| `File.AppendAllText` | اضافه‌کردن متن به انتهای فایل |

## ۴. نوشتن متن با `File.WriteAllText`

ساده‌ترین مثال:

```csharp
string path = "message.txt";
string content = "Hello from C#!";

File.WriteAllText(path, content);
```

متد دو ورودی مهم دارد:

1. `path`: فایل در چه مسیری قرار بگیرد؟
2. `content`: چه متنی داخل فایل نوشته شود؟

اگر `message.txt` وجود نداشته باشد، ساخته می‌شود. اگر از قبل وجود داشته باشد، محتوای قبلی آن با متن جدید **جایگزین** می‌شود.

```text
File.WriteAllText(path, content)
                  │       │
                  │       └── متن داخل فایل
                  └────────── مسیر و نام فایل
```

### مسیر نسبی و مسیر کامل

مسیر نسبی:

```csharp
File.WriteAllText("data/student.txt", "Ali");
```

این مسیر نسبت به working directory برنامه محاسبه می‌شود. پوشهٔ `data` باید از قبل وجود داشته باشد، وگرنه عملیات نوشتن خطا می‌دهد.

مسیر کامل در Windows:

```csharp
string path = @"C:\BootcampData\student.txt";
File.WriteAllText(path, "Ali");
```

علامت `@` باعث می‌شود نوشتن backslashهای مسیر ساده‌تر شود. مسیر کامل روی رایانه‌های دیگر ممکن است وجود نداشته باشد؛ بنابراین برای پروژه معمولاً مسیر قابل‌تنظیم یا نسبی مناسب‌تر است.

### جلوگیری از پاک‌شدن متن قبلی

`WriteAllText` محتوا را جایگزین می‌کند. اگر هدف اضافه‌کردن متن به انتهای فایل باشد:

```csharp
File.AppendAllText("log.txt", "Program started\n");
```

در این جلسه تمرکز اصلی روی `WriteAllText` و `ReadAllText` است.

## ۵. خواندن متن با `File.ReadAllText`

```csharp
string path = "message.txt";
string content = File.ReadAllText(path);

Console.WriteLine(content);
```

`ReadAllText` تمام محتوای فایل را به‌شکل یک `string` برمی‌گرداند.

پیش از خواندن می‌توانیم وجود فایل را بررسی کنیم:

```csharp
string path = "message.txt";

if (File.Exists(path))
{
    string content = File.ReadAllText(path);
    Console.WriteLine(content);
}
else
{
    Console.WriteLine("The file does not exist.");
}
```

در جلسهٔ قبل مدیریت خطا را بررسی کردیم. عملیات فایل می‌تواند به دلایلی مثل نبودن فایل، نامعتبر بودن مسیر یا نداشتن دسترسی ناموفق شود و باید برای این حالت‌ها رفتار مناسبی طراحی کنیم.

## ۶. چگونه یک Student را داخل فایل بنویسیم؟

`WriteAllText` متن می‌گیرد، نه یک شیء `Student`:

```csharp
Student student = new Student
{
    Id = 1,
    FirstName = "Sara",
    LastName = "Ahmadi"
};

// File.WriteAllText("student.txt", student); // Compile-time error
```

باید شیء را به یک نمایش متنی تبدیل کنیم.

### راه اول: ساختن متن به‌صورت دستی

```csharp
string content =
    $"{student.Id}-{student.FirstName}-{student.LastName}";

File.WriteAllText("student.txt", content);
```

محتوای فایل:

```text
1-Sara-Ahmadi
```

### راه دوم: بازنویسی `ToString`

```csharp
public class Student
{
    public int Id { get; set; }
    public string FirstName { get; set; } = "";
    public string LastName { get; set; } = "";

    public override string ToString()
    {
        return $"{Id}-{FirstName}-{LastName}";
    }
}
```

حالا می‌توانیم بنویسیم:

```csharp
File.WriteAllText("student.txt", student.ToString());
```

این روش برای فهم ایده مناسب است، اما محدودیت دارد. اگر نام دانشجو خودش شامل `-` باشد، جداکردن داده سخت می‌شود. همچنین با اضافه‌شدن propertyهای جدید باید فرمت و کد خواندن را دستی تغییر دهیم.

## ۷. تبدیل متن فایل به Student

فرض کنیم فایل این متن را دارد:

```text
1-Sara-Ahmadi
```

برای ساخت دوبارهٔ شیء، متن را جدا و تبدیل می‌کنیم:

```csharp
string content = File.ReadAllText("student.txt");
string[] parts = content.Split('-');

Student student = new Student
{
    Id = int.Parse(parts[0]),
    FirstName = parts[1],
    LastName = parts[2]
};
```

این کد چند فرض دارد:

- فایل وجود دارد؛
- دقیقاً سه بخش دارد؛
- بخش اول عدد است؛
- هیچ مقدار مهمی شامل `-` نیست؛
- ترتیب بخش‌ها تغییر نکرده است.

با بزرگ‌ترشدن مدل، مدیریت دستی این فرمت سخت و پرخطا می‌شود.

## ۸. Serialization و Deserialization چیست؟

### Serialization

تبدیل وضعیت یک object به فرمتی قابل ذخیره یا انتقال را **Serialization** می‌گوییم.

```text
Student object
     ↓ Serialize
JSON یا متن قابل ذخیره
     ↓
File
```

### Deserialization

خواندن دادهٔ ذخیره‌شده و ساختن دوبارهٔ object را **Deserialization** می‌گوییم.

```text
File
  ↓
JSON یا متن ذخیره‌شده
  ↓ Deserialize
Student object
```

Serialization فقط تبدیل object به هر `string` دلخواه نیست. هدف این است که ساختار و دادهٔ موردنیاز شیء با یک فرمت مشخص ذخیره شود تا بعداً بتوان آن را با اطمینان بیشتری بازسازی کرد.

یکی از فرمت‌های رایج، JSON است:

```json
{
  "Id": 1,
  "FirstName": "Sara",
  "LastName": "Ahmadi"
}
```

## ۹. NuGet چیست؟

.NET امکانات زیادی دارد، اما لازم نیست تمام کتابخانه‌های جهان داخل خود پروژه قرار داشته باشند. توسعه‌دهندگان packageهایی می‌سازند که می‌توانیم آن‌ها را به پروژه اضافه کنیم.

**NuGet** سامانهٔ مدیریت package در دنیای .NET است. یک package می‌تواند شامل کد آماده و اطلاعات موردنیاز برای استفاده از آن باشد.

```text
پروژهٔ ما
   ↓ درخواست package
NuGet
   ↓ دریافت نسخه و dependencyها
کتابخانه در پروژه قابل استفاده می‌شود
```

Package با namespace یکسان نیست:

- package باید به پروژه نصب شود؛
- `using` فقط استفاده از namespace موجود را در فایل ساده می‌کند.

### نصب Newtonsoft.Json

از خط فرمان داخل پوشهٔ پروژه:

```bash
dotnet add package Newtonsoft.Json
```

یا در Visual Studio می‌توان از بخش Manage NuGet Packages استفاده کرد.

پس از نصب:

```csharp
using Newtonsoft.Json;
```

> قبل از افزودن یک package، نام، منبع، نسخه و نیاز واقعی پروژه را بررسی کن. هر package یک dependency تازه برای پروژه است.

## ۱۰. Serialize کردن با Newtonsoft.Json

```csharp
using Newtonsoft.Json;

Student student = new Student
{
    Id = 1,
    FirstName = "Sara",
    LastName = "Ahmadi"
};

string json = JsonConvert.SerializeObject(student);
File.WriteAllText("student.json", json);
```

در این کد دو مسئولیت جدا داریم:

1. `SerializeObject` شیء را به JSON تبدیل می‌کند؛
2. `WriteAllText` متن JSON را داخل فایل می‌نویسد.

```text
student
   ↓ JsonConvert.SerializeObject
json string
   ↓ File.WriteAllText
student.json
```

## ۱۱. JSON خواناتر با `Formatting.Indented`

حالت عادی ممکن است JSON را در یک خط بنویسد:

```json
{"Id":1,"FirstName":"Sara","LastName":"Ahmadi"}
```

برای خواناترشدن فایل:

```csharp
string json = JsonConvert.SerializeObject(
    student,
    Formatting.Indented);
```

خروجی:

```json
{
  "Id": 1,
  "FirstName": "Sara",
  "LastName": "Ahmadi"
}
```

فاصله‌ها و خط‌های جدید معمولاً معنی داده را تغییر نمی‌دهند؛ فقط مطالعهٔ آن را برای انسان آسان‌تر می‌کنند.

## ۱۲. Deserialize کردن JSON

```csharp
string json = File.ReadAllText("student.json");

Student? student =
    JsonConvert.DeserializeObject<Student>(json);

if (student != null)
{
    Console.WriteLine(student.FirstName);
}
```

نوشتن `<Student>` به کتابخانه می‌گوید JSON باید به چه نوعی تبدیل شود.

`DeserializeObject<Student>` ممکن است `null` برگرداند؛ برای مثال وقتی محتوای JSON برابر `null` باشد. به همین دلیل نتیجه را بررسی کرده‌ایم.

### ذخیرهٔ لیست دانشجوها

```csharp
List<Student> students = new List<Student>
{
    new Student { Id = 1, FirstName = "Sara", LastName = "Ahmadi" },
    new Student { Id = 2, FirstName = "Ali", LastName = "Karimi" }
};

string json = JsonConvert.SerializeObject(
    students,
    Formatting.Indented);

File.WriteAllText("students.json", json);
```

و خواندن آن:

```csharp
string json = File.ReadAllText("students.json");

List<Student>? students =
    JsonConvert.DeserializeObject<List<Student>>(json);

if (students == null)
{
    students = new List<Student>();
}
```

## ۱۳. تنظیمات Json.NET

گاهی overload سادهٔ `SerializeObject` کافی نیست و می‌خواهیم رفتار serializer را تنظیم کنیم:

```csharp
JsonSerializerSettings settings = new JsonSerializerSettings
{
    Formatting = Formatting.Indented
};

string json = JsonConvert.SerializeObject(student, settings);
```

این object تنظیمات را کنار هم نگه می‌دارد. بعداً می‌توانیم همان settings را برای چند عملیات استفاده کنیم.

## ۱۴. خطای Self-referencing loop چرا رخ می‌دهد؟

در پروژهٔ گلستان ارتباط‌ها دوطرفه هستند:

- یک `Student` لیستی از کلاس‌های خود دارد؛
- هر `Class` نیز لیستی از دانشجوهای خود دارد.

```text
Student
  └── Classes[0]
        └── Students[0]
              └── Classes[0]
                    └── Students[0]
                          └── ...
```

فرض کنیم `Sara` در کلاس C# ثبت شده است:

```csharp
student.Classes.Add(csharpClass);
csharpClass.Students.Add(student);
```

serializer برای ساخت JSON از `student` شروع می‌کند:

1. propertyهای دانشجو را می‌خواند؛
2. به `Classes` می‌رسد؛
3. propertyهای کلاس را می‌خواند؛
4. به `Students` می‌رسد؛
5. دوباره به همان دانشجو می‌رسد؛
6. دوباره از دانشجو به همان کلاس می‌رسد.

این یک چرخه در object graph است. Json.NET به‌صورت پیش‌فرض متوجه می‌شود که دوباره به object قبلی رسیده و خطایی با مفهوم Self-referencing loop ایجاد می‌کند.

> مشکل از خراب‌بودن Student یا Class نیست. رابطهٔ دوطرفه در حافظه می‌تواند کاملاً منطقی باشد؛ مشکل این است که نمایش درختی JSON باید بداند با این چرخه چه کند.

## ۱۵. حل ساده با `ReferenceLoopHandling.Ignore`

در تمرین فعلی مدرس از settings استفاده کرد:

```csharp
JsonSerializerSettings settings = new JsonSerializerSettings
{
    Formatting = Formatting.Indented,
    ReferenceLoopHandling = ReferenceLoopHandling.Ignore
};

string json = JsonConvert.SerializeObject(student, settings);
File.WriteAllText("student.json", json);
```

`ReferenceLoopHandling.Ignore` به serializer می‌گوید وقتی در مسیر فعلی دوباره به reference قبلی رسیدی، آن ارتباط تکراری را ادامه نده.

```text
بدون Ignore:
Student → Class → Student → Class → ... → Error

با Ignore:
Student → Class → ارتباط تکراری نادیده گرفته می‌شود
```

این تنظیم جلوی loop را می‌گیرد، اما باید یک نکته را بفهمیم: بخشی از ارتباط تکراری در JSON نوشته نمی‌شود. پس قبل از انتخاب آن باید بدانیم برای بازسازی داده دقیقاً به چه اطلاعاتی نیاز داریم.

### راه دیگر: مشخص‌کردن property غیرضروری با `[JsonIgnore]`

اگر از نظر طراحی می‌دانیم یکی از جهت‌های رابطه نباید در این فایل ذخیره شود:

```csharp
using Newtonsoft.Json;

public class Class
{
    public int Id { get; set; }
    public string Title { get; set; } = "";

    [JsonIgnore]
    public List<Student> Students { get; set; } = new List<Student>();
}
```

این تصمیم صریح‌تر است، اما روی تمام serializationهای آن property اثر می‌گذارد. انتخاب میان attribute و settings به نیاز برنامه بستگی دارد.

Json.NET روش‌های دیگری برای نگهداری referenceها نیز دارد، اما برای این مرحله `Ignore` و دلیل استفاده از آن کافی است.

## ۱۶. آیا با فایل، مشکل ذخیره‌سازی گلستان تمام شد؟

خیر. اگر کدهای پروژه مستقیماً در همه‌جا از `InMemoryDB.Students` استفاده کنند، تغییر به فایل به بخش‌های زیادی سرایت می‌کند:

```csharp
InMemoryDB.Students.Add(student);
```

ممکن است این دسترسی‌ها در ثبت‌نام، ورود، انتخاب کلاس، گزارش‌ها و Serviceهای مختلف تکرار شده باشند. برای مهاجرت به فایل باید تعداد زیادی فایل را تغییر دهیم.

```text
Program ───────────┐
Login Service ─────┤
Student Service ───┼──► InMemoryDB.Students
Class Service ─────┤
Reports ───────────┘
```

این بخش‌ها به جزئیات روش ذخیره‌سازی **وابسته** شده‌اند. هرچه پروژه بزرگ‌تر شود:

- محل‌های تغییر بیشتر می‌شوند؛
- احتمال فراموش‌کردن یک بخش بالا می‌رود؛
- احتمال bug بیشتر می‌شود؛
- آزمایش کد سخت‌تر می‌شود؛
- تغییر بعدی، مثلاً از فایل به SQL Server، دوباره هزینه ایجاد می‌کند.

مشکل اصلی فقط «فایل یا حافظه» نیست؛ مشکل این است که منطق برنامه بیش از حد دربارهٔ جزئیات ذخیره‌سازی می‌داند.

## ۱۷. یادآوری Interface با مثال خرید نان

فرض کنیم شخصی می‌خواهد نان بخرد. برای او مهم است که فروشنده این قرارداد را انجام دهد:

```text
پول را بگیر → نان را تحویل بده
```

ممکن است فروشنده نان را از انبار، قفسه یا تنور بیاورد. خریدار لازم نیست جزئیات داخلی فروشگاه را بداند؛ فقط به انجام قرارداد نیاز دارد.

در برنامه نیز Service ثبت دانشجو باید بگوید:

```text
این Student را ذخیره کن.
```

نباید مجبور باشد بداند:

- داخل یک `List` اضافه می‌شود؛
- به JSON تبدیل می‌شود؛
- در فایل نوشته می‌شود؛
- بعداً با دستور SQL داخل database ذخیره می‌شود.

Interface قرارداد «چه کاری لازم است» را تعریف می‌کند، نه جزئیات «چگونه انجام می‌شود» را.

## ۱۸. Repository چیست؟

Repository بخشی است که دسترسی به داده را پشت یک interface قرار می‌دهد. بقیهٔ برنامه با عملیات موردنیاز کار می‌کنند، نه با جزئیات محل ذخیره‌سازی.

```text
Program / Service
       ↓
IStudentRepository  ← قرارداد
       ↓
یکی از پیاده‌سازی‌ها
       ├── InMemoryStudentRepository
       ├── FileStudentRepository
       └── SqlStudentRepository در آینده
```

Repository Pattern یعنی این مرز را به‌شکل منظم در طراحی برنامه ایجاد کنیم.

## ۱۹. طراحی `IStudentRepository`

ابتدا نیازهای واقعی برنامه را مشخص می‌کنیم:

- افزودن دانشجو؛
- گرفتن دانشجو با شناسه؛
- گرفتن همهٔ دانشجوها.

```csharp
public interface IStudentRepository
{
    void Add(Student student);
    Student? GetById(int id);
    List<Student> GetAll();
}
```

این interface نمی‌گوید داده در کجا یا چگونه ذخیره شود. فقط قابلیت‌های موردنیاز برنامه را تعریف می‌کند.

نام متدها باید مفهوم برنامه را منتقل کند. مثلاً `Add` و `GetById` بهتر از متدی مثل `WriteStudentJsonFile` هستند؛ چون نام دوم interface را به فایل و JSON وابسته می‌کند.

## ۲۰. پیاده‌سازی حافظه‌ای Repository

```csharp
public class InMemoryStudentRepository : IStudentRepository
{
    private readonly List<Student> students = new List<Student>();

    public void Add(Student student)
    {
        students.Add(student);
    }

    public Student? GetById(int id)
    {
        return students.FirstOrDefault(student => student.Id == id);
    }

    public List<Student> GetAll()
    {
        return students;
    }
}
```

این کلاس قرارداد را با `List<Student>` پیاده‌سازی می‌کند. داده‌ها هنوز موقت هستند، اما کد مصرف‌کننده فقط `IStudentRepository` را می‌شناسد.

## ۲۱. پیاده‌سازی فایل برای Repository

نسخهٔ آموزشی زیر هر بار لیست را از JSON می‌خواند و هنگام افزودن دوباره ذخیره می‌کند:

```csharp
using Newtonsoft.Json;

public class FileStudentRepository : IStudentRepository
{
    private readonly string filePath;
    private readonly JsonSerializerSettings settings;

    public FileStudentRepository(string filePath)
    {
        this.filePath = filePath;

        settings = new JsonSerializerSettings
        {
            Formatting = Formatting.Indented,
            ReferenceLoopHandling = ReferenceLoopHandling.Ignore
        };
    }

    public void Add(Student student)
    {
        List<Student> students = LoadStudents();
        students.Add(student);
        SaveStudents(students);
    }

    public Student? GetById(int id)
    {
        List<Student> students = LoadStudents();

        return students.FirstOrDefault(
            student => student.Id == id);
    }

    public List<Student> GetAll()
    {
        return LoadStudents();
    }

    private List<Student> LoadStudents()
    {
        if (!File.Exists(filePath))
        {
            return new List<Student>();
        }

        string json = File.ReadAllText(filePath);

        List<Student>? students =
            JsonConvert.DeserializeObject<List<Student>>(json);

        return students ?? new List<Student>();
    }

    private void SaveStudents(List<Student> students)
    {
        string json =
            JsonConvert.SerializeObject(students, settings);

        File.WriteAllText(filePath, json);
    }
}
```

تقسیم مسئولیت این کلاس:

| بخش | مسئولیت |
| --- | --- |
| `Add` | افزودن دانشجو و درخواست ذخیره |
| `GetById` | پیدا کردن دانشجو |
| `GetAll` | برگرداندن دانشجوها |
| `LoadStudents` | خواندن و Deserialize کردن فایل |
| `SaveStudents` | Serialize کردن و نوشتن فایل |

این نسخه برای آموزش است. در پروژهٔ واقعی باید خطاهای فایل، هم‌زمانی، حجم داده و مسائل دیگر را نیز در نظر گرفت.

## ۲۲. Service دیگر نباید روش ذخیره‌سازی را بداند

```csharp
public class StudentService
{
    private readonly IStudentRepository studentRepository;

    public StudentService(IStudentRepository studentRepository)
    {
        this.studentRepository = studentRepository;
    }

    public void Register(Student student)
    {
        studentRepository.Add(student);
    }

    public Student? FindById(int id)
    {
        return studentRepository.GetById(id);
    }
}
```

`StudentService` به interface وابسته است. هنگام ساخت برنامه تصمیم می‌گیریم کدام implementation استفاده شود.

حالت حافظه‌ای:

```csharp
IStudentRepository repository =
    new InMemoryStudentRepository();

StudentService service = new StudentService(repository);
```

حالت فایل:

```csharp
IStudentRepository repository =
    new FileStudentRepository("students.json");

StudentService service = new StudentService(repository);
```

کد `StudentService` در هر دو حالت یکسان است. فقط objectای که در ابتدای برنامه ساخته و به آن داده می‌شود تغییر می‌کند.

```text
StudentService.Register(student)
              ↓
studentRepository.Add(student)
              ↓
implementation فعلی تصمیم می‌گیرد چگونه ذخیره کند
```

## ۲۳. Repository کلاس‌ها

برای کلاس‌های دانشگاه نیز ابتدا قرارداد موردنیاز را تعریف می‌کنیم:

```csharp
public interface IClassRepository
{
    void Add(Class classItem);
    Class? GetById(int id);
    List<Class> GetAll();
}
```

پیاده‌سازی حافظه‌ای:

```csharp
public class InMemoryClassRepository : IClassRepository
{
    private readonly List<Class> classes = new List<Class>();

    public void Add(Class classItem)
    {
        classes.Add(classItem);
    }

    public Class? GetById(int id)
    {
        return classes.FirstOrDefault(
            classItem => classItem.Id == id);
    }

    public List<Class> GetAll()
    {
        return classes;
    }
}
```

بعداً `FileClassRepository` یا `SqlClassRepository` همان قرارداد را پیاده‌سازی می‌کند.

لازم نیست از روز اول یک interface بسیار بزرگ با تمام عملیات احتمالی بسازیم. قرارداد را از نیازهای فعلی برنامه شروع می‌کنیم و همراه نیاز واقعی توسعه می‌دهیم.

## ۲۴. قبل و بعد از Repository Pattern

### قبل

```csharp
public void Register(Student student)
{
    InMemoryDB.Students.Add(student);
}
```

Service مستقیماً می‌داند داده در `InMemoryDB.Students` قرار می‌گیرد.

### بعد

```csharp
public void Register(Student student)
{
    studentRepository.Add(student);
}
```

Service فقط می‌داند دانشجو باید ذخیره شود. روش ذخیره‌سازی مسئولیت repository است.

| پرسش | بدون Repository | با Repository |
| --- | --- | --- |
| داده کجا ذخیره می‌شود؟ | در بخش‌های مختلف مشخص شده | داخل implementation |
| تغییر حافظه به فایل | تغییر چندین بخش | تعویض implementation |
| تغییر فایل به database | پرهزینه و پراکنده | implementation جدید |
| آزمایش Service | وابسته به محل واقعی داده | repository آزمایشی یا حافظه‌ای |
| مسئولیت کلاس‌ها | مخلوط | روشن‌تر و جداشده |

## ۲۵. مزایای Repository Pattern

### کاهش وابستگی

منطق ثبت‌نام به `File`, JSON یا SQL وابسته نیست؛ به یک قرارداد وابسته است.

### امکان تعویض روش ذخیره‌سازی

می‌توانیم implementation حافظه‌ای را با فایل یا database جایگزین کنیم، بدون اینکه تمام منطق برنامه را بازنویسی کنیم.

### خوانایی بیشتر

متدی مثل `studentRepository.Add(student)` قصد برنامه را واضح‌تر از چند خط خواندن، Serialize کردن و نوشتن فایل نشان می‌دهد.

### مسئولیت مشخص

- Service قوانین و عملیات برنامه را اجرا می‌کند؛
- Repository داده را می‌خواند و ذخیره می‌کند؛
- رابط کاربری ورودی و خروجی را مدیریت می‌کند.

### آزمایش ساده‌تر

برای بررسی `StudentService` می‌توانیم از implementation حافظه‌ای استفاده کنیم و به فایل یا database واقعی نیاز نداشته باشیم.

### کنترل تغییرات

جزئیات `Newtonsoft.Json` و settings داخل repository فایل قرار می‌گیرد. تغییر فرمت ذخیره‌سازی کمتر به بقیهٔ برنامه سرایت می‌کند.

## ۲۶. Repository چه کاری نباید انجام دهد؟

Repository مسئول دسترسی به داده است. بهتر است این کارها در آن قرار نگیرند:

- گرفتن ورودی با `Console.ReadLine`؛
- چاپ منوی کنسول؛
- تصمیم دربارهٔ مجازبودن انتخاب واحد؛
- ساخت پیام رابط کاربری؛
- انجام تمام منطق business برنامه.

مثلاً قانون سقف واحد به Service مربوط است، نه اینکه داخل `FileStudentRepository` پنهان شود.

```text
UI          ورودی و خروجی
Service     قوانین و use caseها
Repository  خواندن و ذخیرهٔ داده
File/DB     فناوری نگهداری داده
```

## ۲۷. اشتباه‌های رایج

### پخش‌کردن `File.WriteAllText` در کل پروژه

اگر هر Service خودش فایل بنویسد، دوباره همان وابستگی و تکرار ایجاد می‌شود. عملیات فایل باید در implementation مربوط به repository متمرکز باشد.

### قراردادن نام فایل در interface

```csharp
// نامناسب برای یک قرارداد مستقل از روش ذخیره‌سازی
void WriteStudentToJsonFile(Student student);
```

بهتر:

```csharp
void Add(Student student);
```

### تصور اینکه interface خودش داده ذخیره می‌کند

Interface فقط قرارداد است. کار واقعی را کلاس‌هایی مثل `InMemoryStudentRepository` و `FileStudentRepository` انجام می‌دهند.

### استفاده از implementation به‌جای interface در Service

```csharp
private FileStudentRepository repository;
```

این Service را دوباره به فایل وابسته می‌کند. بهتر است نوع member برابر `IStudentRepository` باشد.

### فراموش‌کردن احتمال `null`

`GetById` ممکن است دانشجویی پیدا نکند. نوع خروجی `Student?` این احتمال را بیان می‌کند و مصرف‌کننده باید آن را بررسی کند.

### ذخیرهٔ password به‌صورت متن ساده

JSON فقط یک ابزار آموزشی برای این جلسه است. در برنامهٔ واقعی رمز عبور نباید به‌صورت متن ساده در فایل ذخیره شود. مدیریت امن رمز موضوع جداگانه‌ای است.

## ۲۸. مسیر فکری کامل جلسه

```text
داده فقط در حافظه است
        ↓
بعد از بستن برنامه از بین می‌رود
        ↓
آن را در فایل می‌نویسیم
        ↓
object باید به متن تبدیل شود
        ↓
تبدیل دستی سخت و شکننده است
        ↓
از JSON serialization استفاده می‌کنیم
        ↓
رابطهٔ دوطرفه loop ایجاد می‌کند
        ↓
serializer را آگاهانه تنظیم می‌کنیم
        ↓
می‌بینیم کل برنامه به InMemory وابسته است
        ↓
قرارداد Repository تعریف می‌کنیم
        ↓
حافظه، فایل و database پیاده‌سازی‌های قابل تعویض می‌شوند
```

## ۲۹. پرسش‌های مرور جلسه

1. AI در یادگیری چه کمکی می‌کند و چه زمانی مانع یادگیری می‌شود؟
2. یک prompt آموزشی خوب چه اطلاعاتی دارد؟
3. تفاوت `WriteAllText` و `AppendAllText` چیست؟
4. مسیر نسبی نسبت به چه چیزی محاسبه می‌شود؟
5. چرا نمی‌توان object دانشجو را مستقیم به `WriteAllText` داد؟
6. Serialization و Deserialization چه تفاوتی دارند؟
7. NuGet چیست و چه تفاوتی با `using` دارد؟
8. `Formatting.Indented` چه چیزی را تغییر می‌دهد؟
9. Self-referencing loop در مدل گلستان چرا ایجاد می‌شود؟
10. `ReferenceLoopHandling.Ignore` چه کاری انجام می‌دهد؟
11. چرا وابستگی مستقیم تمام Serviceها به `InMemoryDB` مشکل‌ساز است؟
12. `IStudentRepository` چه چیزی را مشخص می‌کند و چه چیزی را مشخص نمی‌کند؟
13. چرا `StudentService` باید interface را دریافت کند؟
14. برای رفتن از فایل به SQL Server کدام بخش باید تغییر کند؟
15. تفاوت مسئولیت Service و Repository چیست؟

## ۳۰. تمرین‌ها

### تمرین ۱: نوشتن و خواندن متن

نام و نام خانوادگی را از کاربر بگیر، آن را در `profile.txt` ذخیره کن و سپس فایل را بخوان و چاپ کن. بررسی کن اجرای دوبارهٔ برنامه با `WriteAllText` چه اثری دارد.

### تمرین ۲: ذخیرهٔ دستی Student

یک Student با `Id`, `FirstName`, `LastName` و `Mobile` بساز. با یک separator مناسب آن را به متن تبدیل و در فایل ذخیره کن. سپس آن را با `Split` بازسازی کن و محدودیت‌های این روش را بنویس.

### تمرین ۳: JSON دانشجو

همان Student را با Newtonsoft.Json و `Formatting.Indented` ذخیره کن. فایل JSON را باز کن و propertyها را با object اصلی مقایسه کن.

### تمرین ۴: لیست دانشجوها

سه Student را در `List<Student>` قرار بده، لیست را Serialize و در `students.json` ذخیره کن. سپس فایل را Deserialize کن و نام همهٔ دانشجوها را چاپ کن.

### تمرین ۵: بررسی Self-referencing loop

یک Student و یک Class بساز. کلاس را به لیست دانشجو و دانشجو را به لیست کلاس اضافه کن. ابتدا بدون settings عملیات Serialize را بررسی کن، سپس `ReferenceLoopHandling.Ignore` را اضافه کن و JSON خروجی را مقایسه کن.

### تمرین ۶: قرارداد دانشجو

`IStudentRepository` را با عملیات `Add`, `GetById` و `GetAll` تعریف و `InMemoryStudentRepository` را پیاده‌سازی کن.

### تمرین ۷: Repository فایل

`FileStudentRepository` را بساز. اگر فایل وجود نداشت، یک لیست خالی برگردان. با افزودن هر دانشجو، لیست جدید را به‌شکل JSON خوانا ذخیره کن.

### تمرین ۸: تعویض implementation

یک `StudentService` بنویس که فقط `IStudentRepository` را بشناسد. یک بار آن را با repository حافظه‌ای و بار دیگر با repository فایل اجرا کن. مشخص کن کدام خطوط برنامه تغییر کردند و کدام خطوط ثابت ماندند.

### تمرین ۹: Repository کلاس

`IClassRepository` و `InMemoryClassRepository` را با عملیات افزودن، گرفتن با شناسه و گرفتن همهٔ کلاس‌ها پیاده‌سازی کن.

### تمرین ۱۰: تحلیل مسئولیت

برای هر کار مشخص کن به UI، Service یا Repository مربوط است و دلیل بنویس:

- دریافت شناسه از کاربر؛
- بررسی سقف واحد؛
- پیدا کردن Student با شناسه؛
- Serialize کردن لیست در implementation فایل؛
- نمایش پیام موفقیت؛
- بررسی ظرفیت کلاس؛
- خواندن JSON از دیسک.

## جمع‌بندی

کلاس `File` به ما اجازه می‌دهد متن را در فایل بنویسیم و دوباره بخوانیم. برای ذخیرهٔ object باید آن را Serialize کنیم و برای بازسازی object از Deserialization استفاده کنیم. Newtonsoft.Json این تبدیل را ساده می‌کند و settingsهایی مانند `Formatting.Indented` و `ReferenceLoopHandling.Ignore` رفتار خروجی و برخورد با رابطه‌های چرخه‌ای را کنترل می‌کنند.

اما درس مهم‌تر این جلسه فقط JSON نیست. اگر تمام برنامه مستقیماً به `InMemoryDB`, فایل یا هر فناوری دیگری وابسته شود، تغییر روش ذخیره‌سازی سخت و پرخطر خواهد بود. Repository Pattern با یک interface میان منطق برنامه و جزئیات ذخیره‌سازی مرز ایجاد می‌کند. Service فقط قرارداد را می‌شناسد و implementation تصمیم می‌گیرد داده در حافظه، فایل یا database نگهداری شود.

هدف این طراحی حذف تمام تغییرات آینده نیست؛ هدف این است که تغییر در یک بخش، کمترین اثر غیرضروری را روی بخش‌های دیگر داشته باشد.

## پیش‌نیازها و ادامهٔ مسیر

- [جلسهٔ یازدهم: Interface و List](session-11.md)
- [جلسهٔ دوازدهم: تحلیل پروژهٔ گلستان](session-12.md)
- [جلسهٔ سیزدهم: Service، `throw` و تبدیل نوع‌ها](session-13.md)
- [جلسهٔ چهاردهم: مدیریت خطا و Exception Handling](session-14.md)

