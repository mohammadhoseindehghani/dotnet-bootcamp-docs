---
title: جلسهٔ بیست‌ودوم · آشنایی با EF Core
---

# جلسهٔ بیست‌ودوم · از شیء دانشجو تا جدول‌های SQL Server

<div class="lesson-intro">تاریخ برگزاری <bdi dir="ltr">1405/11/08</bdi><br>یک دانشجو با دو آدرس می‌سازیم، آن را ذخیره می‌کنیم و از یک برنامهٔ تازه دوباره می‌خوانیم. بعد کلاس، استاد و درس را به مدل اضافه می‌کنیم تا ببینیم EF Core چطور رابطه‌ها را تشخیص می‌دهد.</div>

## ۱. از ADO.NET و Dapper به EF Core

جلسهٔ قبل با ADO.NET اتصال را باز کردیم، SQL نوشتیم و از هر سطر خواننده یک شیء ساختیم. با Dapper، یک Micro ORM، هنوز SQL را خودمان نوشتیم و نگاشت سطرها را به کتابخانه سپردیم. **ORM** مخفف Object-Relational Mapping است، یعنی نگاشت میان اشیای برنامه و داده‌های رابطه‌ای. Entity Framework Core یا EF Core یک ORM برای دات‌نت است که می‌تواند پرس‌وجوهای LINQ را به SQL ترجمه کند، تغییرات اشیا را دنبال کند و با Migration ساختار پایگاه داده را بسازد یا تغییر دهد.

![ارتباط کلاس C# با جدول SQL Server از طریق EF Core](../assets/images/session-22/bridge.png)

در تصویر، شیء دانشجو در سمت چپ یک ویژگی به نام `FullName` دارد. در سمت راست همان مقدار در ستون جدول دیده می‌شود. در تمرین ما نام و نام خانوادگی دو ویژگی جدا هستند. EF Core در میانهٔ این مسیر از مدل ما برای تبدیل داده‌ها در هر دو جهت استفاده می‌کند.

## ۲. دو موجودیت برای شروع

یک پروژهٔ کنسولی با نام `EFCore` در Visual Studio بسازید. مثال‌ها از C# 12 یا جدیدتر و تنظیمات معمول پروژهٔ کنسولی استفاده می‌کنند. در پوشهٔ Entities دو فایل با نام‌های Student.cs و Address.cs بسازید. اگر هر دو کلاس را در یک فایل می‌گذارید، namespace را یک بار در ابتدای فایل بنویسید.

```csharp
namespace EFCore.Entities;

public class Student
{
    public int Id { get; set; }
    public string FirstName { get; set; } = "";
    public string LastName { get; set; } = "";
    public int? Age { get; set; }
    public string? Mobile { get; set; }
    public string? Email { get; set; }

    public List<Address> Addresses { get; set; } = [];
}

public class Address
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public string Location { get; set; } = "";
    public string? PhoneNO { get; set; }
    public string? PostalCode { get; set; }
}
```

هر شیء Student نمایندهٔ یک دانشجوست. `Addresses` یک **Navigation Property** است. از طریق آن به اشیای مرتبط می‌رسیم. علامت `[]` یک فهرست خالی می‌سازد تا بتوانیم همان ابتدا به آن آدرس اضافه کنیم. کد پستی و تلفن رشته‌اند تا صفر ابتدای آن‌ها حفظ شود. علامت سؤال یعنی مقدار می‌تواند غایب باشد.

## ۳. نصب بسته‌ها و ساخت AppDbContext

از منوی **Tools → NuGet Package Manager → Package Manager Console** کنسول را باز کنید. پروژهٔ EFCore را در Default project و به‌عنوان Startup Project انتخاب کنید. برای یک نمونهٔ مشخص با پروژهٔ .NET 10، هر سه بسته را با نسخهٔ یکسان نصب کنید. برای نسخهٔ دیگر دات‌نت، نسخهٔ سازگار EF Core را انتخاب کنید.

```powershell
Install-Package Microsoft.EntityFrameworkCore.SqlServer -Version 10.0.14
Install-Package Microsoft.EntityFrameworkCore.Design -Version 10.0.14
Install-Package Microsoft.EntityFrameworkCore.Tools -Version 10.0.14
```

بستهٔ اول ارتباط با SQL Server و تولید SQL مناسب آن را فراهم می‌کند. Design برای کار ابزارها با مدل پروژه در زمان توسعه است. Tools دستورهای Migration را در کنسول Visual Studio در دسترس می‌گذارد. [راهنمای کنسول مایکروسافت](https://learn.microsoft.com/en-us/ef/core/cli/powershell)

در ریشهٔ پروژه فایل AppDbContext.cs را بسازید.

```csharp
using EFCore.Entities;
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    public DbSet<Student> Students { get; set; } = null!;
    public DbSet<Address> Addresses { get; set; } = null!;

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlServer(
            @"Server=(localdb)\mssqllocaldb;Database=Test;ConnectRetryCount=0");
    }
}
```

- **DbContext** نقطهٔ ورود به مدل و پایگاه داده برای یک کار مشخص است. با ارث‌بری، متدهایی مثل `SaveChanges()` را در اختیار داریم. AppDbContext یک نام رایج است و می‌توانیم نام دیگری انتخاب کنیم.
- **OnConfiguring** را با override بازنویسی کردیم تا EF Core بداند از کدام فراهم‌کننده و رشتهٔ اتصال استفاده کند. این مثال به LocalDB ویندوز نیاز دارد. نام پایگاه تمرینی Test است. اگر این نام را قبلاً استفاده کرده‌اید، نام تازه‌ای انتخاب کنید.
- **DbSet** نقطهٔ شروع خواندن و ثبت یک نوع موجودیت است. در این مدل `Students` به جدول Students مربوط می‌شود. نام جمع برای مجموعه‌ها رایج است. EF Core این propertyها را هنگام ساخت context مقداردهی می‌کند و `null!` هشدار اولیهٔ کامپایلر را برطرف می‌کند.

برای شروع، context را شبیه نمای برنامه از یک پایگاه داده و DbSet را شبیه دسترسی به یک جدول در نظر بگیرید. اگر گلستان و حسابداری دو پایگاه جدا باشند، برای هر مقصد یک نمونهٔ context با تنظیمات مناسب می‌سازیم. اگر مدل‌ها متفاوت باشند، دو کلاس جدا مانند GolestanContext و AccountingContext انتخاب خوبی هستند.

## ۴. اولین Migration و ساخت جدول‌ها

در Package Manager Console این دو دستور را به ترتیب اجرا کنید.

```powershell
Add-Migration Init
Update-Database
```

دستور اول از روی مدل، فایل تغییرات اولیه را در پوشهٔ Migrations می‌سازد. دستور دوم تغییرات اجرا‌نشده را روی مقصد رشتهٔ اتصال اعمال می‌کند و در صورت نیاز پایگاه داده را می‌سازد. در SSMS به `(localdb)\mssqllocaldb` وصل شوید، Databases را Refresh کنید و در Test بخش Tables را باز کنید.

| جدول | آنچه در طراحی می‌بینیم |
|---|---|
| Students | کلید اصلی Id با Identity، نام، نام خانوادگی، سن، موبایل و ایمیل |
| Addresses | کلید اصلی Id با Identity، مشخصات آدرس و کلید خارجی StudentId |

**StudentId از کجا آمد؟** فقط در Student یک فهرست آدرس داریم. EF Core از همین فهرست رابطهٔ یک‌به‌چند را تشخیص می‌دهد. هر آدرس به حداکثر یک دانشجو وصل می‌شود. برای نگهداری این ارتباط، EF Core در مدل خود یک ویژگی پنهان یا Shadow Property به نام StudentId می‌سازد و آن را به ستون کلید خارجی نگاشت می‌کند. در این مدل رابطه اختیاری است و ستون می‌تواند NULL باشد. [قواعد تشخیص رابطه](https://learn.microsoft.com/en-us/ef/core/modeling/relationships/conventions)

## ۵. ثبت یک دانشجو و دو آدرس

کد زیر را در Program.cs بگذارید و یک بار اجرا کنید. هر اجرای دوباره یک دانشجوی تازه ثبت می‌کند.

```csharp
using EFCore.Entities;

using var _context = new AppDbContext();

Student st = new Student()
{
    FirstName = "rasool",
    LastName = "yekta",
    Age = 41,
    Email = "rasool.yekta@gmail.com",
    Mobile = "09121234567",
    Addresses = new List<Address>()
    {
        new Address()
        {
            Name = "Home",
            Location = "Tehran, Velenjak",
            PhoneNO = "02122121314",
            PostalCode = "1234567890"
        },
        new Address()
        {
            Name = "Work",
            Location = "Tehran, Vanak",
            PhoneNO = "02122121315",
            PostalCode = "1234567891"
        }
    }
};

_context.Students.Add(st);
_context.SaveChanges();

Console.WriteLine(st.Id);
```

در هر کار یک context می‌سازیم و با `using var` در پایان محدوده آن را آزاد می‌کنیم. `Add(st)` دانشجو و دو آدرس تازهٔ متصل به او را برای درج علامت می‌زند. با `SaveChanges()` دستورهای درج اجرا می‌شوند. EF Core شناسهٔ تولیدشدهٔ دانشجو را دریافت می‌کند، آن را در `st.Id` قرار می‌دهد و برای ارتباط هر دو آدرس به کار می‌برد.

اگر شناسهٔ دانشجو ۱ باشد، نتیجه در جدول Addresses به این شکل است.

| Name | Location | StudentId |
|---|---|---:|
| Home | Tehran, Velenjak | 1 |
| Work | Tehran, Vanak | 1 |

## ۶. خواندن دانشجوها و مقایسه با ADO.NET

برای آزمایش خواندن، Program.cs را با این کد جایگزین کنید. اجرای تازه کمک می‌کند فقط داده‌هایی را ببینیم که همین پرس‌وجو بارگذاری می‌کند.

```csharp
using var _context = new AppDbContext();

var students = _context.Students.ToList();

foreach (var student in students)
{
    Console.WriteLine($"{student.Id} - {student.FirstName} {student.LastName}");
    Console.WriteLine(student.Addresses.Count);
}
```

در پایگاه تازه، خروجی نمونه `1 - rasool yekta` و سپس `0` است. چرا با وجود دو آدرس عدد صفر دیدیم؟ در این تنظیمات، پرس‌وجو فقط دانشجوها را می‌خواند و فهرست آدرس‌ها با همان مقدار اولیهٔ خالی باقی می‌ماند. اگر همان context قبلی را نگه می‌داشتیم، اشیای ثبت‌شدهٔ قبلی می‌توانستند در آن فهرست حاضر باشند.

برای مقایسه، این نسخهٔ جلسهٔ قبل همان شش ستون دانشجو را از گلستان می‌خواند. برای مقایسه روی یک پایگاه، رشتهٔ اتصال را به Test تغییر دهید. نمونه از بستهٔ Microsoft.Data.SqlClient جلسهٔ قبل استفاده می‌کند.

```csharp
using EFCore.Entities;
using Microsoft.Data.SqlClient;
using System.Data;

public class AdoRepository
{
    public List<Student> GetStudents()
    {
        string connectionString =
            @"Server=.;Database=GolestanDB;Integrated Security=True;TrustServerCertificate=True;";
        SqlConnection cn = new SqlConnection(connectionString);

        try
        {
            cn.Open();
            using SqlCommand command = cn.CreateCommand();
            command.CommandType = CommandType.Text;
            command.CommandText = "SELECT * FROM dbo.Students";

            using var reader = command.ExecuteReader();
            List<Student> students = new List<Student>();

            while (reader.Read())
            {
                Student st = new Student()
                {
                    Id = (int)reader["Id"],
                    FirstName = (string)reader["FirstName"],
                    LastName = (string)reader["LastName"],
                    Age = reader["Age"] == DBNull.Value
                        ? null : (int)reader["Age"],
                    Email = reader["Email"] == DBNull.Value
                        ? null : (string)reader["Email"],
                    Mobile = reader["Mobile"] == DBNull.Value
                        ? null : (string)reader["Mobile"]
                };

                students.Add(st);
            }

            return students;
        }
        finally
        {
            cn.Dispose();
        }
    }
}
```

در این نسخه خودمان ستون‌ها را می‌خوانیم و NULL را تبدیل می‌کنیم. خواننده و دستور با using آزاد می‌شوند و Dispose اتصال در finally آن را می‌بندد. در EF Core همین کارها پشت `ToList()` انجام می‌شوند. برای خواندن آدرس‌ها در ADO.NET باید مثلاً با LEFT JOIN سطرها را بگیریم، دانشجوی تکراری را تشخیص دهیم و هر آدرس را به فهرست دانشجوی درست اضافه کنیم.

### Include و فیلتر با LINQ

ابتدای Program.cs عبارت `using Microsoft.EntityFrameworkCore;` را اضافه کنید. در همان برنامهٔ خواندن، خط تعریف students را با این قطعه جایگزین کنید.

```csharp
var students = _context.Students
    .Include(p => p.Addresses)
    .ToList();
```

حالا همان حلقه برای رسول عدد ۲ چاپ می‌کند. `Include` می‌گوید آدرس‌ها را همراه دانشجو بارگذاری کن. برای دیدن جزئیات، داخل حلقهٔ بیرونی این حلقه را اضافه کنید.

```csharp
foreach (var address in student.Addresses)
{
    Console.WriteLine($"{address.Name} - {address.Location}");
}
```

اگر فقط دانشجوی شمارهٔ ۱ را می‌خواهیم، شرط را پیش از اجرای پرس‌وجو اضافه می‌کنیم.

```csharp
var students = _context.Students
    .Include(p => p.Addresses)
    .Where(p => p.Id == 1)
    .ToList();
```

`Where` دانشجوها را فیلتر می‌کند و Include آدرس‌های همان دانشجوها را می‌آورد. هنوز خروجی یک فهرست است. اگر شناسه پیدا نشود، فهرست خالی است. در این مثال EF Core شرط را به SQL ترجمه می‌کند. وقتی ابتدا ToList بزنیم و بعد Where بنویسیم، فیلتر روی فهرست داخل حافظه اجرا می‌شود.

### تغییر نام و ذخیرهٔ آن

با همان using و context، بخش خواندن را با این کد جایگزین کنید.

```csharp
var student = _context.Students
    .Include(p => p.Addresses)
    .Where(p => p.Id == 1)
    .Single();

student.FirstName = "alireza";
_context.SaveChanges();
```

`Single()` انتظار دقیقاً یک سطر دانشجو دارد. اگر شناسهٔ شما متفاوت است، مقدار چاپ‌شده هنگام ثبت را جایگزین کنید. در نبود دانشجو Single خطا می‌دهد. برای جست‌وجوی اختیاری، `SingleOrDefault()` و بررسی null مناسب است.

context به‌صورت پیش‌فرض دانشجوی خوانده‌شده را دنبال می‌کند. تغییر نام ابتدا در حافظه رخ می‌دهد. هنگام SaveChanges، EF Core تغییر را تشخیص می‌دهد و UPDATE می‌فرستد. برای تغییر نام به تنهایی می‌توانید Include را حذف کنید. برنامهٔ خواندن را دوباره اجرا کنید تا نام جدید را ببینید.

## ۷. SQL پشت صحنه را ببینیم

در OnConfiguring بعد از فراخوانی UseSqlServer این خط را اضافه کنید.

```csharp
optionsBuilder.LogTo(Console.WriteLine);
```

حالا برنامهٔ خواندن را اجرا کنید. در میان پیام‌ها دنبال `Executed DbCommand` و متن SELECT بگردید. با تغییر شرط Where دوباره اجرا کنید و بخش WHERE را پیدا کنید. اگر فقط پیام‌های دستورهای پایگاه داده را می‌خواهید، خط بالا را با این خط جایگزین کنید.

```csharp
optionsBuilder.LogTo(Console.WriteLine, new[] { DbLoggerCategory.Database.Command.Name });
```

مسیر این مثال را از بالا به پایین بخوانید.

```text
LINQ: Students.Where(p => p.Id == 1)
        ↓ ToList() / Single()
EF Core + SQL Server provider
        ↓ SQL command
ADO.NET / Microsoft.Data.SqlClient
        ↓
SQL Server → rows → EF Core → Student objects
```

بسیاری از عملگرهای آشنای LINQ مثل Where و OrderBy در این مسیر قابل ترجمه‌اند. اگر یک متد دلخواه C# را در شرط بگذاریم، ممکن است ترجمه ممکن نباشد. برای شروع از مقایسه‌های ساده استفاده کنید و SQL را در کنسول ببینید.

## ۸. گسترش مدل با کلاس، استاد و درس

![نگاشت بین جدول‌های داده و کلاس‌های مدل](../assets/images/session-22/mapping.png)

در تصویر، برای نمایش اطلاعات یک کارمند ممکن است به داده‌های Employee، Devices و Phone نیاز داشته باشیم. در پایین تصویر هم یک جدول Department می‌تواند اطلاعات چند نوع بخش را نگه دارد. در مثال خودمان، وقتی یک دانشجو را با کلاس‌هایش می‌خوانیم، داده‌ها از چند جدول می‌آیند و در برنامه به شکل اشیای مرتبط در دسترس قرار می‌گیرند.

در کلاس Student کنار Addresses این ویژگی را اضافه کنید.

```csharp
public List<Class> Classes { get; set; } = [];
```

سه کلاس زیر را در همان namespace موجودیت‌ها تعریف کنید.

```csharp
namespace EFCore.Entities;

public class Class
{
    public int Id { get; set; }
    public Course Course { get; set; } = null!;
    public Teacher Teacher { get; set; } = null!;
    public int Capacity { get; set; }

    public List<Student> Students { get; set; } = [];
}

public class Teacher
{
    public int Id { get; set; }
    public string FirstName { get; set; } = "";
    public string LastName { get; set; } = "";
    public string? Mobile { get; set; }

    public List<Class> Classes { get; set; } = [];
}

public class Course
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public int Unit { get; set; }

    public List<Class> Classes { get; set; } = [];
}
```

در این مدل برای هر کلاس یک استاد و یک درس لازم است. هر استاد و هر درس می‌تواند چند کلاس داشته باشد. هنگام ساخت کلاس باید هر دو شیء را تعیین کنیم. علامت `!` شیء نمی‌سازد. هنگام خواندن هم برای دسترسی به این دو ویژگی باید آن‌ها را بارگذاری کنیم.

در AppDbContext کنار دو DbSet قبلی این سه خط را اضافه کنید.

```csharp
public DbSet<Teacher> Teachers { get; set; } = null!;
public DbSet<Class> Classes { get; set; } = null!;
public DbSet<Course> Courses { get; set; } = null!;
```

### تغییر ساختار پایگاه موجود

```powershell
Add-Migration AddTeacherClassCourse
Update-Database
```

EF Core مدل جدید را با تصویر ذخیره‌شدهٔ مدل قبلی یا Model Snapshot مقایسه می‌کند. فایل Migration تازه را پیش از اجرای دستور دوم باز کنید. در این مثال دنبال ایجاد جدول‌های جدید و کلیدهای خارجی بگردید.

| بخش | کار آن |
|---|---|
| Up | تغییرات رو به جلو، مثل ساخت جدول Classes و رابطه‌های آن |
| Down | دستورهای برگشت از همین تغییر، مثل حذف جدول‌های تازه |
| __EFMigrationsHistory | جدول ثبت Migrationهای اعمال‌شده در پایگاه داده |

در اجرای معمول Update-Database، تغییرات باقی‌مانده از طریق Up اعمال می‌شوند. اگر به نسخه‌ای قدیمی‌تر برگردیم، Down اجرا می‌شود. حذف جدول می‌تواند داده‌های آن را هم حذف کند. برای دیدن تاریخچه در SSMS این دستور را روی Test اجرا کنید.

```sql
SELECT MigrationId FROM dbo.__EFMigrationsHistory ORDER BY MigrationId;
```

دو نام Init و AddTeacherClassCourse را با پیشوند زمانی می‌بینید. دانشجوی قبلی همچنان در Students است.

### جدول واسط را کجا پیدا کنیم؟

Student فهرستی از Class دارد و Class هم فهرستی از Student. EF Core از این دو طرف رابطهٔ چندبه‌چند را تشخیص می‌دهد. در Migration دنبال یک جدول واسط با دو کلید خارجی بگردید. در این مدل معمولاً نام آن `ClassStudent` و ستون‌هایش `ClassesId` و `StudentsId` است. ترکیب این دو ستون کلید اصلی است. نام دقیق را از فایل تولیدشده بخوانید.

```text
Students (1) ─── (N) ClassStudent (N) ─── (1) Classes
                                             ├── TeacherId → Teachers
                                             └── CourseId  → Courses
```

در جلسهٔ قبل برای جدول موجود StudentClasses یک کلاس مستقل داشتیم. اینجا EF Core عضویت را از روی دو فهرست مدیریت می‌کند. اگر ثبت‌نام خودش نمره یا تاریخ داشته باشد، تعریف یک موجودیت مستقل برای آن مفید است.

## ۹. Include و ThenInclude در چند سطح

برای آزمایش، یک بار این برنامه را اجرا کنید. شناسه را با شناسهٔ دانشجوی خودتان تنظیم کنید.

```csharp
using EFCore.Entities;
using Microsoft.EntityFrameworkCore;

using var _context = new AppDbContext();
var student = _context.Students.Include(p => p.Classes).Single(p => p.Id == 1);

student.Classes.Add(new Class
{
    Capacity = 20,
    Course = new Course { Name = "Database", Unit = 3 },
    Teacher = new Teacher { FirstName = "Ali", LastName = "Ahmadi" }
});

_context.SaveChanges();
```

با این کار یک درس، استاد و کلاس جدید و یک سطر عضویت ثبت می‌شود. حالا با یک context تازه، دو مسیر مستقیم از دانشجو را بخوانید.

```csharp
using Microsoft.EntityFrameworkCore;

using var _context = new AppDbContext();

var students = _context.Students
    .Include(p => p.Classes)
    .Include(p => p.Addresses)
    .ToList();
```

از خود Student هم به Classes و هم به Addresses دسترسی داریم. برای دیدن استاد و درس باید از هر کلاس یک قدم جلوتر برویم. تعریف students را با نسخهٔ زیر جایگزین کنید.

```csharp
var students = _context.Students
    .Include(p => p.Classes)
        .ThenInclude(p => p.Teacher)
    .Include(p => p.Classes)
        .ThenInclude(p => p.Course)
    .Include(p => p.Addresses)
    .ToList();

foreach (var student in students)
{
    Console.WriteLine($"{student.FirstName}: {student.Addresses.Count} addresses");
    foreach (var cl in student.Classes)
    {
        Console.WriteLine($"{cl.Course.Name} - {cl.Teacher.LastName}");
    }
}
```

```text
Student
├── Addresses
└── Classes
    ├── Teacher
    └── Course
```

در Include پارامتر p یک دانشجوست. در ThenInclude بعد از Classes، پارامتر p یک کلاس است. برای رسیدن به Course دوباره از دانشجو و مسیر Classes شروع می‌کنیم، چون Teacher و Course دو شاخهٔ مستقل‌اند. تکرار مسیر در کد به معنی دو بار ثبت‌نام نیست. [بارگذاری داده‌های مرتبط](https://learn.microsoft.com/en-us/ef/core/querying/related-data/eager)

اگر مراحل را به ترتیب انجام داده باشید، خروجی نمونه چنین است.

```text
alireza: 2 addresses
Database - Ahmadi
```

دانشجوی بدون کلاس هم در فهرست می‌آید و حلقهٔ داخلی برای او صفر بار اجرا می‌شود.

## ۱۰. Convention over Configuration

**Convention** یعنی قاعده‌ای که EF Core از پیش می‌شناسد. **Configuration** یعنی تنظیم صریح انتخاب ما. در کلاس دیدیم چند قرارداد ساده بخش بزرگی از کارهای روزمره را پوشش می‌دهند. هرجا نیاز پروژه فرق کند، می‌توانیم تنظیم مشخصی بدهیم.

| مثال | انتخاب پیش‌فرض در این مدل |
|---|---|
| Id یا StudentId در موجودیت Student | کلید اصلی |
| کلید اصلی عددی ساده از نوع int | تولید مقدار هنگام درج، معمولاً Identity در SQL Server |
| فهرست Addresses در Student | رابطهٔ یک‌به‌چند و کلید خارجی پنهان StudentId |
| ویژگی Teacher در Class | کلید خارجی TeacherId |
| DbSet با نام Students | نام جدول Students |
| رشتهٔ معمولی بدون محدودیت طول | معمولاً nvarchar(max) در SQL Server |

برای کلید خارجی پنهان، نام ویژگی ارتباطی مثل Teacher و نام کلید اصلی مثل Id کنار هم قرار می‌گیرند. در مثال آدرس، چون ویژگی برگشتی نداریم، نام نوع اصلی Student مبناست. PostalCode یک رشتهٔ عادی است و از نام آن قرارداد کلید اصلی به دست نمی‌آید.

### آزمایش یک قرارداد با Test

این کلاس را در Entities اضافه کنید.

```csharp
namespace EFCore.Entities;

public class Test
{
    public int SerialNO { get; set; }
    public string Name { get; set; } = "";
    public int Count { get; set; }
}
```

در context این ویژگی را اضافه کنید.

```csharp
public DbSet<Test> Tests { get; set; } = null!;
```

اکنون `Add-Migration AddTest` را امتحان کنید. در پیام خطا این بخش را می‌بینید.

```text
The entity type 'Test' requires a primary key to be defined.
```

EF Core برای Test دنبال Id یا TestId می‌گردد. SerialNO با این قرارداد سازگار نیست. اگر شمارهٔ سریال هویت هر سطر است، آن را صریحاً مشخص کنید.

### سه Attribute برای تنظیم مدل

Attribute توضیحی است که داخل کروشه بالای کلاس یا ویژگی می‌گذاریم تا ابزارهایی مثل EF Core آن را بخوانند. تعریف قبلی Test را با این نسخه جایگزین کنید.

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace EFCore.Entities;

[Table(name: "order")]
public class Test
{
    [Key]
    public int SerialNO { get; set; }

    [MaxLength(50)]
    public string Name { get; set; } = "";

    public int Count { get; set; }
}
```

- `[Key]` مشخص می‌کند SerialNO کلید اصلی است.
- `[MaxLength(50)]` در این نمونه ستون Name را به nvarchar(50) نگاشت می‌کند. برای پیام مناسب به کاربر، طول ورودی را در برنامه هم بررسی کنید.
- `[Table(name: "order")]` نام جدول را به order تغییر می‌دهد. چون ORDER در SQL واژهٔ ویژه است، در SSMS نام را داخل کروشه بنویسید.

```powershell
Add-Migration AddTest
Update-Database
```

در فایل Migration نام جدول، کلید و طول ستون را بررسی کنید. سپس در SSMS دستور `SELECT * FROM dbo.[order];` را اجرا کنید. جدول تازه هنوز خالی است.

!!! tip "تمرین کوتاه"
    بدون تغییر مدل، فقط دانشجوهای ۳۰ ساله و بالاتر را همراه آدرس‌ها بگیرید. پیش از اجرا حدس بزنید شرط سن در کدام بخش SQL دیده می‌شود.

??? answer "پاسخ"
    ```csharp
    var adults = _context.Students
        .Where(s => s.Age >= 30)
        .Include(s => s.Addresses)
        .ToList();
    ```

    در لاگ دنبال WHERE بگردید. دانشجوی دارای سن NULL از این شرط عبور نمی‌کند. اگر آدرس‌ها را لازم ندارید، Include را بردارید و تفاوت SQL را ببینید.
