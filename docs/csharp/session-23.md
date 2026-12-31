---
title: جلسهٔ بیست‌وسوم · فیلتر و صفحه‌بندی در EF Core
---

# جلسهٔ بیست‌وسوم · جست‌وجوی دانشجوها با EF Core

<div class="lesson-intro">تاریخ برگزاری <bdi dir="ltr">1405/10/10</bdi><br>فرض کنید صفحهٔ جست‌وجوی گلستان فقط نام و سن ده دانشجو را نشان می‌دهد. چطور کاری کنیم SQL Server همین ده نفر و همین دو ستون را به برنامه بفرستد؟</div>

## ۱. از کد C# تا SQL Server

ORM مخفف Object-Relational Mapping است. نگاشت یعنی مشخص کنیم هر شیء، ویژگی و رابطه در برنامه با کدام داده در پایگاه ارتباط دارد. سه راهی که تا امروز دیدیم را با درخواست «دانشجویان بالای ۲۳ سال» مقایسه کنیم.

| ابزار | چه کسی SQL را می‌نویسد؟ | چه کسی از سطرها شیء می‌سازد؟ |
|---|---|---|
| ADO.NET | برنامه‌نویس | برنامه‌نویس با SqlDataReader |
| Dapper | معمولاً برنامه‌نویس | Dapper با تطبیق نام ستون و ویژگی |
| EF Core | فراهم‌کننده از روی LINQ قابل ترجمه | EF Core با استفاده از مدل |

در Dapper برای تغییر نام دانشجو معمولاً خودمان UPDATE می‌نویسیم. EF Core می‌تواند شیء خوانده‌شده را دنبال کند، تغییر نام را تشخیص دهد و هنگام SaveChanges دستور UPDATE بسازد. مدیریت رابطه‌ها، بارگذاری داده‌های مرتبط و Migration هم از امکانات EF Core هستند.

در پروژهٔ ما EF Core مستقیماً از فراهم‌کنندهٔ SQL Server استفاده می‌کند. Dapper در این مسیر نقشی ندارد.

```text
C# / LINQ → EF Core → SQL Server provider
                     → ADO.NET (Microsoft.Data.SqlClient) → SQL Server
SQL Server → rows → EF Core → C# objects
```

## ۲. ابزارهای پروژه و DbSet

| بستهٔ NuGet | کاربرد |
|---|---|
| Microsoft.EntityFrameworkCore.SqlServer | ترجمه و اجرای دستورها برای SQL Server |
| Microsoft.EntityFrameworkCore.Design | خدمات زمان طراحی برای خواندن مدل و تولید Migration |
| Microsoft.EntityFrameworkCore.Tools | دستورهای Package Manager Console مانند Add-Migration |

در AppDbContext جلسهٔ قبل این بخش را داشتیم.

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

OnConfiguring متدی از DbContext است که بازنویسی کردیم تا فراهم‌کننده و رشتهٔ اتصال را مشخص کنیم. در پروژهٔ قبلی سایر DbSetها را هم نگه دارید.

وقتی می‌نویسیم `_context.Students` به یک DbSet از نوع Student دسترسی داریم. در این مدل نقطهٔ شروع کار با جدول Students است. هنوز فهرست دانشجوها در RAM نیست. می‌توانیم روی همین مجموعه شرط بسازیم یا با Add یک دانشجو را برای ثبت علامت بزنیم. برای ثبت، SaveChanges لازم است. برای خواندن، مثلاً ToList یا Count را اجرا می‌کنیم.

## ۳. Data Annotations و تنظیم مدل

فرض کنید نام دانشجو حداکثر ۵۰ کاراکتر است. EF Core از کجا باید این قانون را بداند؟ با Attribute داخل کروشه، اطلاعاتی دربارهٔ کلاس یا ویژگی آن به مدل می‌دهیم. این اطلاعات را Data Annotations می‌نامیم. نمونهٔ زیر را به‌عنوان جایگزین Student در یک پروژهٔ تمرینی بخوانید.

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace EFCore.Entities;

[Table("Students")]
public class Student
{
    [Key]
    public int Id { get; set; }

    [Required, MaxLength(50)]
    public string FirstName { get; set; } = "";

    [Column("LastName"), StringLength(60, MinimumLength = 2)]
    public string LastName { get; set; } = "";

    [Range(1, 120)]
    public int? Age { get; set; }

    [MaxLength(20)]
    public string? Mobile { get; set; }

    [EmailAddress, MaxLength(100)]
    public string? Email { get; set; }

    [NotMapped]
    public string FullName => FirstName + " " + LastName;

    public List<Address> Addresses { get; set; } = [];
    public List<Class> Classes { get; set; } = [];
}
```

| ویژگی | اثر در مثال |
|---|---|
| Table و Column | نام جدول و ستون را تعیین می‌کنند. مثلاً Column("Family") نام ستون نام خانوادگی را عوض می‌کند. |
| Key | کلید اصلی را مشخص می‌کند. برای Id قرارداد پیش‌فرض همین کار را می‌کند. |
| Required | ستون را اجباری می‌کند. در اعتبارسنجی برنامه برای رشتهٔ خالی هم خطا می‌دهد. |
| MaxLength و StringLength | سقف طول را تعیین می‌کنند. در SQL Server نام به nvarchar(50) نگاشت می‌شود. |
| NotMapped | FullName از دو مقدار دیگر محاسبه می‌شود و ستون جدا ندارد. |
| Range و EmailAddress | برای بررسی ورودی در برنامه کاربرد دارند. |

دو کاربرد را جدا بررسی کنید. برای تغییر ساختار جدول، مانند محدود کردن طول نام، Migration بسازید و پس از بررسی آن Update-Database بزنید. برای بررسی ورودی، در برنامهٔ کنسولی خودتان اعتبارسنجی را اجرا کنید. SaveChanges به‌طور خودکار Range، حداقل طول یا قالب ایمیل را بررسی نمی‌کند. ستون NOT NULL هم می‌تواند رشتهٔ خالی داشته باشد. [تنظیم ویژگی‌ها در EF Core](https://learn.microsoft.com/en-us/ef/core/modeling/entity-properties)

```csharp
using System.ComponentModel.DataAnnotations;
using EFCore.Entities;

var student = new Student { FirstName = "Sara", LastName = "A", Age = 150 };
var errors = new List<ValidationResult>();
bool valid = Validator.TryValidateObject(
    student, new ValidationContext(student), errors, validateAllProperties: true);

foreach (var error in errors)
    Console.WriteLine(error.ErrorMessage);
```

اینجا valid برابر false است. نام خانوادگی کوتاه و سن خارج از محدوده است. اگر سن را null بگذارید، Range اجازه می‌دهد چون سن اختیاری است. برای اجباری کردن آن Required را هم اضافه کنید.

برای رابطه‌ها می‌توانیم در Address یک شناسهٔ صریح داشته باشیم. این دو عضو را داخل Address قرار دهید.

```csharp
public int? StudentId { get; set; }

[System.ComponentModel.DataAnnotations.Schema.ForeignKey(nameof(StudentId))]
public Student? Student { get; set; }
```

ForeignKey مشخص می‌کند کدام ویژگی شناسهٔ دانشجو را نگه می‌دارد. این نام‌ها با قرارداد EF Core هم سازگارند. اگر شناسه را OwnerId بنامید، با تغییر nameof به OwnerId ارتباط را صریح می‌کنید.

## ۴. انتخاب سطر و ستون پیش از انتقال داده

هر رفت‌وبرگشت به سرور زمان دارد. سرور باید درخواست را اجرا کند، داده از شبکه عبور کند و برنامه نتیجه را در حافظه بسازد. حتی با استفادهٔ مجدد از اتصال‌ها، انتقال و ساخت اشیا هزینه دارد.

```csharp
using Microsoft.EntityFrameworkCore;
using var _context = new AppDbContext();

var all = _context.Students.ToList();
var selected = all.Where(p => p.Age > 23)
    .Select(p => new { Age = p.Age, Fname = p.FirstName })
    .ToList();
```

اولین ToList همهٔ دانشجوها را می‌خواند. اگر ۱۰۰ هزار نفر داشته باشیم و فقط ۲۰ نفر شرط را داشته باشند، باز هم ۱۰۰ هزار شیء ساخته‌ایم. نام خانوادگی، ایمیل و موبایل هم منتقل شده‌اند. شرط بعدی را C# روی فهرست اجرا می‌کند.

```csharp
var students = _context.Students
    .Where(p => p.Age > 23)
    .Select(p => new { Age = p.Age, Fname = p.FirstName })
    .ToList();

foreach (var item in students)
    Console.WriteLine($"{item.Fname} - {item.Age}");
```

در این نسخه Where سطرها را محدود می‌کند و Select شکل خروجی را تعیین می‌کند. SQL تقریبی چنین است.

```sql
SELECT [s].[Age], [s].[FirstName] AS [Fname]
FROM [Students] AS [s]
WHERE [s].[Age] > 23;
```

### عبارت new { ... } چه می‌سازد؟

برای هر دانشجو یک شیء از **نوع بی‌نام** یا Anonymous Type می‌سازیم. کامپایلر نوع را از روی ویژگی‌ها تعیین می‌کند. فرض کنید p دانشجویی با نام Mina و سن ۳۲ است.

| عبارت | نام در خروجی | نوع | مقدار |
|---|---|---|---|
| Age = p.Age | Age | int? | 32 |
| Fname = p.FirstName | Fname | string | Mina |

سمت چپ نام ویژگی تازه و سمت راست مقدار آن است. می‌توانیم Age را کوتاه‌تر بنویسیم و نام اصلی را حفظ کنیم.

```csharp
var cards = _context.Students
    .Select(p => new { p.Id, p.Age, Fname = p.FirstName })
    .ToList();
```

این انتخاب ستون‌ها را Projection می‌گوییم. نتیجه فهرستی از اشیای کوچک با ویژگی‌های فقط‌خواندنی است. `cards[0].Email` خطای کامپایل دارد چون Email را انتخاب نکردیم. برای گزارشی که از متد برمی‌گردد، یک نوع نام‌دار مثل StudentSummary بسازید. [پرس‌وجوی بهینه](https://learn.microsoft.com/en-us/ef/core/performance/efficient-querying)

### مقایسه در SSMS با Client Statistics

۱. در SSMS به همان سرور و پایگاه Test وصل شوید. در New Query از منوی Query گزینهٔ Include Client Statistics را فعال کنید یا Shift+Alt+S بزنید.

۲. هر دستور را جدا انتخاب و با F5 اجرا کنید. ابتدا `SELECT * FROM dbo.Students;` و سپس SQL بخش قبل را اجرا کنید.

۳. در زبانهٔ Client Statistics ستون‌های هر اجرا را مقایسه کنید. Bytes received from server حجم دریافتی، Server roundtrips تعداد رفت‌وبرگشت‌ها و Total execution time زمان اجرای مشاهده‌شده از سمت مشتری را نشان می‌دهد. دو دستور ممکن است هر دو یک رفت‌وبرگشت داشته باشند ولی حجمشان متفاوت باشد.

۴. برای جدا کردن اثر انتخاب ستون‌ها، هر دو دستور را با شرط یکسان اجرا کنید. برای جدا کردن اثر فیلتر، ستون‌ها را ثابت بگذارید. چند بار آزمایش کنید. این اعداد مربوط به SSMS هستند و هزینهٔ ساخت اشیای C# را اندازه نمی‌گیرند. [منوی Query در SSMS](https://learn.microsoft.com/en-us/sql/ssms/menus/query-menu)

## ۵. فیلترهای اختیاری و IQueryable

کاربر می‌تواند هر کدام از پنج ورودی را خالی بگذارد. در این تمرین null یعنی «این شرط را اعمال نکن». اگر ایمیل را وارد نکرده، دانشجوی دارای ایمیل هم باید امکان حضور در نتیجه را داشته باشد.

```csharp
int? ageBiggerThan = 22;
int? ageLowerThan = 25;
string? FirstNameContain = "a";
string? LastNameContain = null;
string? EmailContain = null;

var query = _context.Students.AsQueryable();

if (ageBiggerThan is not null)
    query = query.Where(p => p.Age >= ageBiggerThan);

if (ageLowerThan is not null)
    query = query.Where(p => p.Age <= ageLowerThan);

if (!string.IsNullOrWhiteSpace(FirstNameContain))
    query = query.Where(p => p.FirstName.Contains(FirstNameContain));

if (!string.IsNullOrWhiteSpace(LastNameContain))
    query = query.Where(p => p.LastName.Contains(LastNameContain));

if (!string.IsNullOrWhiteSpace(EmailContain))
    query = query.Where(p => p.Email != null && p.Email.Contains(EmailContain));

Console.WriteLine(query.ToQueryString());
var students = query.ToList();
```

این قطعه را بعد از ساخت context در Program.cs اجرا کنید. برای ورودی فارسی مقدار FirstNameContain را به «د» تغییر دهید. Contains دنبال بخشی از متن می‌گردد. حساسیت به بزرگی حروف به تنظیمات مقایسهٔ SQL Server وابسته است.

اگر هر پنج شرط را همیشه بنویسیم، مقایسهٔ سن با حد غایب نتیجهٔ دلخواه نمی‌دهد. `Contains(null)` هم جست‌وجوی ستون‌های NULL نیست و در اجرای C# خطا می‌دهد. برای یافتن دانشجوی بدون ایمیل باید صریحاً `p.Email == null` بنویسیم. در نمونه، رشتهٔ خالی و فاصله هم به معنی نبودن فیلتر هستند.

پنج ورودی اختیاری ۳۲ ترکیب دارند. با پنج if مستقل همه را پوشش می‌دهیم. هر Where یک پرس‌وجوی تازه بر پایهٔ قبلی می‌سازد، پس نتیجه را دوباره به query نسبت می‌دهیم. اگر از else if استفاده کنیم فقط اولین شرط برقرار اعمال می‌شود.

| مرحله | وضعیت درخواست |
|---|---|
| AsQueryable | شروع از همهٔ دانشجوها |
| دو شرط سن | سن از ۲۲ تا ۲۵ شامل هر دو مرز |
| شرط نام | علاوه بر سن، نام شامل a باشد |
| دو ورودی غایب | شرط دیگری اضافه نمی‌شود |
| ToQueryString | نمایش SQL برای بررسی، بدون خواندن سطرها |
| ToList | اجرای درخواست و ساخت فهرست |

برای مثال، Sara با سن ۲۲ و ایمیل null پذیرفته می‌شود. Mina با سن ۲۶ حذف می‌شود. اگر همهٔ ورودی‌ها خالی باشند، هیچ شرطی نداریم و بهتر است پیش از ToList صفحه‌بندی کنیم.

### IQueryable و IEnumerable چه فرقی دارند؟

`IEnumerable<Student>` یعنی می‌توانیم دانشجوها را با foreach پیمایش کنیم. `IQueryable<Student>` همین قابلیت را دارد و علاوه بر آن، ساختار پرس‌وجو و فراهم‌کنندهٔ اجرای آن را نگه می‌دارد. EF Core از این ساختار برای ترجمهٔ شرط‌ها به SQL استفاده می‌کند.

```csharp
IQueryable<Student> remote = _context.Students;
var filtered = remote.Where(s => s.Age > 23);

IEnumerable<Student> sequence = _context.Students.AsEnumerable();
var localFilter = sequence.Where(s => s.Age > 23);
```

در مثال اول Where به درخواست EF Core اضافه می‌شود. در مثال دوم Where از LINQ به اشیا استفاده می‌کند و هنگام پیمایش در برنامه اجرا می‌شود. AsEnumerable به‌تنهایی داده را نمی‌خواند. IEnumerable می‌تواند یک فهرست آماده یا یک دنبالهٔ با اجرای تأخیری باشد. برای این مثال `using EFCore.Entities;` را هم اضافه کنید.

**اجرای تأخیری** یعنی تا وقتی نتیجه را نخواسته‌ایم، فقط دستور را می‌سازیم. ToList، Count، First و پیمایش با foreach می‌توانند اجرای کوئری را شروع کنند. دو بار ToList روی همان query معمولاً دو درخواست می‌فرستد. دو بار پیمایش فهرست حاصل، همان دادهٔ حافظه را می‌خواند. AsQueryable روی یک List داده را به سرور برنمی‌گرداند.

## ۶. صفحه‌بندی در T-SQL

فرض کنید ۴۳ دانشجو داریم. برای نمایش هر صفحه ابتدا ترتیب را مشخص می‌کنیم. Id یکتاست، بنابراین جای هر سطر در ترتیب مشخص است.

```sql
SELECT TOP (10) Id, FirstName, LastName
FROM dbo.Students
ORDER BY Id;
```

TOP ده سطر اول را می‌دهد. برای صفحهٔ بعد از OFFSET و FETCH استفاده می‌کنیم.

```sql
SELECT Id, FirstName, LastName
FROM dbo.Students
ORDER BY Id
OFFSET 10 ROWS FETCH NEXT 10 ROWS ONLY;
```

OFFSET تعداد سطرهایی است که رد می‌کنیم. FETCH حداکثر تعداد سطرهای بعدی است. شمارهٔ صفحه از ۱ شروع می‌شود، پس تعداد سطرهای قبلی برابر `(pageNumber - 1) * pageSize` است.

| صفحه | رد کردن | جایگاه سطرها |
|---:|---:|---|
| ۱ | ۰ | ۱ تا ۱۰ |
| ۲ | ۱۰ | ۱۱ تا ۲۰ |
| ۳ | ۲۰ | ۲۱ تا ۳۰ |
| ۴ | ۳۰ | ۳۱ تا ۴۰ |
| ۵ | ۴۰ | ۴۱ تا ۴۳ |

رد کردن ۲۰ سطر صفحهٔ سوم را می‌دهد. جایگاه سطر با مقدار Id فرق دارد. اگر شناسهٔ ۲ حذف شده باشد، همچنان ده سطر اول موجود را رد می‌کنیم.

## ۷. صفحه‌بندی با EF Core

```csharp
var first = _context.Students.OrderBy(s => s.Id).Take(10).ToList();
var second = _context.Students.OrderBy(s => s.Id).Skip(10).Take(10).ToList();
```

Take معمولاً به TOP و ترکیب Skip و Take به OFFSET و FETCH ترجمه می‌شود. بدون OrderBy ترتیب قابل اتکا نداریم. برای مرتب‌سازی بر اساس نام، از `OrderBy(s => s.FirstName).ThenBy(s => s.Id)` استفاده کنید تا نام‌های یکسان هم ترتیب مشخصی داشته باشند.

### متد GetAll در Repository

```csharp
using EFCore.Entities;
using Microsoft.EntityFrameworkCore;

public class StudentRepository
{
    public List<Student> GetAll(int pageNumber, int pageSize)
    {
        if (pageNumber < 1)
            throw new ArgumentOutOfRangeException(nameof(pageNumber));
        if (pageSize < 1 || pageSize > 100)
            throw new ArgumentOutOfRangeException(nameof(pageSize));

        int skip = checked((pageNumber - 1) * pageSize);
        using var context = new AppDbContext();
        return context.Students
            .AsNoTracking()
            .OrderBy(s => s.Id)
            .Skip(skip)
            .Take(pageSize)
            .ToList();
    }
}
```

در این تمرین سقف صفحه را ۱۰۰ گذاشتیم. checked جلوی سرریز محاسبهٔ تعداد سطرها را می‌گیرد. AsNoTracking برای گزارش فقط‌خواندنی است و هزینهٔ دنبال کردن تغییرات را کم می‌کند. اگر صفحه از آخر گذشته باشد، فهرست خالی می‌گیریم.

```csharp
var repository = new StudentRepository();
var page = repository.GetAll(pageNumber: 4, pageSize: 10);
foreach (var student in page)
    Console.WriteLine(student.FirstName);
```

برای جست‌وجوی صفحه‌بندی‌شده، در بخش ۵ آخرین ToList را با این قطعه جایگزین کنید. ابتدا شرط‌ها اعمال می‌شوند، سپس از میان نتیجهٔ فیلترشده صفحه را برمی‌داریم.

```csharp
var students = query.OrderBy(s => s.Id)
    .Skip(10).Take(10)
    .Select(s => new { s.Age, Fname = s.FirstName })
    .ToList();
```

اگر تعداد کل نتایج لازم است، قبل از Skip از `query.Count()` استفاده کنید. این یک درخواست جداست. برای صفحه‌های بسیار دور، رد کردن تعداد زیادی سطر هزینه دارد. تغییر داده میان دو درخواست هم می‌تواند جای سطرها را عوض کند. [صفحه‌بندی در EF Core](https://learn.microsoft.com/en-us/ef/core/querying/pagination)

??? answer "تمرین با پاسخ · صفحهٔ چهارم با ۵ نفر در هر صفحه"
    فقط دانشجوهای دارای ایمیل را بر اساس نام خانوادگی مرتب کنید. سه صفحهٔ قبلی هر کدام ۵ نفر دارند، پس ۱۵ نفر را رد می‌کنیم.

    ```csharp
    var result = _context.Students
        .Where(s => s.Email != null)
        .OrderBy(s => s.LastName).ThenBy(s => s.Id)
        .Skip(15).Take(5)
        .Select(s => new { s.LastName, s.Email })
        .ToList();
    ```
