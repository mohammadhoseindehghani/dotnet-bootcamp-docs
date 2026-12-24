---
title: جلسهٔ بیست‌ویکم · اتصال C# به SQL Server با ADO.NET و Dapper
---

# جلسهٔ بیست‌ویکم · از نتیجهٔ SQL تا شیء دانشجو

<div class="lesson-intro">تاریخ برگزاری <bdi dir="ltr">1405/10/03</bdi><br>در جلسهٔ قبل فهرست دانشجوها را در SSMS دیدیم. امروز همان درخواست را از برنامهٔ کنسولی می‌فرستیم، هر سطر را به یک Student تبدیل می‌کنیم و یک دانشجوی تازه ثبت می‌کنیم. سپس همین کارها را با Dapper تکرار می‌کنیم.</div>

## ۱. چه کسی جدول را روی صفحه می‌کشد؟

وقتی در SSMS روی Execute می‌زنید، SQL Server دستور را اجرا می‌کند و اطلاعات ستون‌ها و سطرها را برمی‌گرداند. SSMS این نتیجه را در شبکهٔ Results نمایش می‌دهد. اگر نمایش را به Results to Text تغییر دهید، همان داده را به شکل متن می‌بینید.

در برنامهٔ گلستان خودمان تصمیم می‌گیریم با نتیجه چه کنیم. مثلاً فقط نام‌ها را در کنسول چاپ کنیم یا فهرست را به یک فرم بدهیم. هر دو برنامه مشتری موتور پایگاه داده‌اند.

```text
SSMS ────────────────┐
                     ├── SQL Server ── GolestanDB
C# ── SqlClient ─────┘
```

فرض کنید سرور دانشگاه در ساختمان دیگری است. برای ارتباط مستقیم در سطح شبکه باید نشانی و پورت را پیدا کنیم، سوکت باز کنیم، دربارهٔ رمزنگاری و ورود به سرور مذاکره کنیم، متن دستور و پارامترها را طبق پروتکل SQL Server بسته‌بندی کنیم و پاسخ‌های چندبخشی را بخوانیم. حتی باید تشخیص دهیم کدام بایت‌ها نام ستون، عدد، متن فارسی، مقدار غایب یا پیام خطا هستند. سرانجام باید منابع اتصال را آزاد کنیم.

**ADO.NET** مجموعه‌ای از ابزارهای دسترسی به داده در دات‌نت است. برای SQL Server از فراهم‌کنندهٔ Microsoft.Data.SqlClient استفاده می‌کنیم. این کتابخانه جزئیات ارتباط و پروتکل را مدیریت می‌کند و به ما ابزارهایی برای اتصال، ارسال دستور، دریافت نتیجه و کار با تراکنش می‌دهد. هنوز خودمان تعیین می‌کنیم چه SQL بنویسیم، چه زمانی اتصال را باز کنیم و هر سطر را چگونه به شیء تبدیل کنیم. [معرفی SqlClient](https://learn.microsoft.com/en-us/sql/connect/ado-net/introduction-microsoft-data-sqlclient-namespace)

## ۲. برنامه از کجا می‌داند به کجا وصل شود؟

در پوشهٔ پروژهٔ کنسولی که فایل csproj دارد، این دستور را اجرا کنید. NuGet بسته و وابستگی‌هایش را به پروژه اضافه می‌کند.

```bash
dotnet add package Microsoft.Data.SqlClient
```

رشتهٔ اتصال یا **Connection String** تنظیمات مقصد و ورود را در قالب چند جفت نام و مقدار نگه می‌دارد. نمونهٔ کلاس برای محیط تمرینی محلی است.

```csharp
@"Server=.;Database=GolestanDB;Integrated Security=True;TrustServerCertificate=True;"
```

| بخش | معنی |
|---|---|
| Server=. | نمونهٔ پیش‌فرض SQL Server روی همین دستگاه |
| Database=GolestanDB | پایگاه دادهٔ اولیه پس از ورود |
| Integrated Security=True | ورود با هویت ویندوزی فرایند برنامه |
| TrustServerCertificate=True | هنگام ارتباط رمزنگاری‌شده، بررسی اعتبار گواهی سرور را کنار می‌گذارد |

اگر در SSMS به نمونهٔ نام‌دار متصل می‌شوید، مثلاً `localhost\SQLEXPRESS`، همان مقصد را برای برنامه تعیین کنید. علامت `@` قبل از رشته در C# کمک می‌کند بک‌اسلش را همان‌طور بنویسیم. در محیط واقعی از گواهی معتبر و بررسی آن استفاده کنید. حسابی که برنامه را اجرا می‌کند باید اجازهٔ خواندن و درج داشته باشد.

## ۳. مدل گلستان در C#

هر نوع را می‌توانید در فایل جداگانه بگذارید. در این مثال نام و نام خانوادگی اجباری‌اند. مقدار اولیهٔ رشتهٔ خالی برای شروع است و هنگام ثبت باید اعتبار نام را بررسی کنیم.

```csharp
public class Student
{
    public int Id { get; set; }
    public string FirstName { get; set; } = "";
    public string LastName { get; set; } = "";
    public int? Age { get; set; }
    public string? Mobile { get; set; }
    public string? Email { get; set; }
}

public class Course
{
    public int Id { get; set; }
    public string Name { get; set; } = "";
    public int Unit { get; set; }
}

public class Teacher
{
    public int Id { get; set; }
    public string FirstName { get; set; } = "";
    public string LastName { get; set; } = "";
}

public class Class
{
    public int Id { get; set; }
    public int CourseId { get; set; }
    public int TeacherId { get; set; }
    public Course? Course { get; set; }
    public Teacher? Teacher { get; set; }
}

public class StudentClass
{
    public int Id { get; set; }
    public int StudentId { get; set; }
    public int ClassId { get; set; }
    public Student? Student { get; set; }
    public Class? Class { get; set; }
}
```

### چرا هم CourseId داریم و هم Course؟

در `public Course Course { get; set; }` واژهٔ اول نوع و واژهٔ دوم نام property است. مثل `string FirstName`، با این تفاوت که این بار مقدار یک reference به شیء درس است. به این ویژگی **Navigation Property** می‌گوییم. با آن از کلاس به اطلاعات درس می‌رسیم.

```csharp
var cl = new Class { Id = 1, CourseId = 4, TeacherId = 2 };
Console.WriteLine(cl.CourseId);     // 4
Console.WriteLine(cl.Course?.Name); // Empty line

cl.Course = new Course { Id = 4, Name = "Database", Unit = 3 };
Console.WriteLine(cl.Course.Name);  // Database
```

در خط اول فقط شناسه‌ها را داریم. برای دیدن نام درس باید اطلاعات را بخوانیم و شیء را به property بدهیم. همین منطق برای `cl.Teacher?.LastName` برقرار است. در این نسخه علامت سؤال نشان می‌دهد ممکن است شیء مرتبط هنوز بارگذاری نشده باشد. اگر مدل تضمین می‌کند همیشه درس و استاد را همراه کلاس می‌سازیم، می‌توانیم مثل نسخهٔ کلاس از نوع‌های بدون سؤال استفاده کنیم. اگر ستون TeacherId در دیتابیس اختیاری است، آن را هم در C# به `int?` تغییر دهید.

### رابطهٔ چندبه‌چند در حافظه و جدول

در حافظه می‌توانیم در Student یک `List<Class>` و در Class یک `List<Student>` داشته باشیم. برای یک مدل ساده، این دو فهرست برای پیمایش کافی‌اند. در پایگاه داده هر عضویت یک سطر در StudentClasses است. چون در این پروژه از ساختار موجود شروع کردیم، برای آن سطر هم کلاس StudentClass داریم.

مثلاً ثبت‌نام شمارهٔ ۷ دانشجوی ۱ را به کلاس ۲ وصل می‌کند. `StudentId` و `ClassId` شناسه‌اند و `Student` و `Class` راه دسترسی به اشیای بارگذاری‌شده‌اند. اگر بعداً نمره یا تاریخ ثبت‌نام داشته باشیم، جای طبیعی آن همین شیء است. در مدل دو فهرستی باید هنگام تغییر عضویت هر دو طرف را هماهنگ کنیم.

## ۴. پیاده‌سازی AdoRepository

Repository محل انجام عملیات ذخیره و بازیابی است. برنامه با `GetStudents()` فهرست می‌خواهد و با `AddStudent(student)` درخواست ثبت می‌دهد. در نمونهٔ زیر Id را SQL Server با Identity تولید می‌کند. نوع و طول پارامترهای متنی مطابق طرح جلسهٔ نوزدهم است.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using Microsoft.Data.SqlClient;

public class AdoRepository
{
    private readonly string _connectionString =
        @"Server=.;Database=GolestanDB;Integrated Security=True;TrustServerCertificate=True;";

    public List<Student> GetStudents()
    {
        List<Student> students = new List<Student>();

        using (SqlConnection cn = new SqlConnection(_connectionString))
        {
            try
            {
                cn.Open();
                string query = "SELECT * FROM dbo.Students";

                using (SqlCommand cmd = new SqlCommand(query, cn))
                {
                    cmd.CommandType = CommandType.Text;

                    using (SqlDataReader reader = cmd.ExecuteReader())
                    {
                        while (reader.Read())
                        {
                            Student student = new Student()
                            {
                                Id = (int)reader["Id"],
                                FirstName = (string)reader["FirstName"],
                                LastName = (string)reader["LastName"],
                                Age = reader["Age"] == DBNull.Value
                                    ? null : Convert.ToInt32(reader["Age"]),
                                Email = reader["Email"] == DBNull.Value
                                    ? null : (string)reader["Email"],
                                Mobile = reader["Mobile"] == DBNull.Value
                                    ? null : (string)reader["Mobile"]
                            };
                            students.Add(student);
                        }
                    }
                }
                return students;
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
                throw;
            }
        }
    }

    public void AddStudent(Student student)
    {
        using (SqlConnection cn = new SqlConnection(_connectionString))
        {
            try
            {
                cn.Open();
                string query = @"
                    INSERT INTO dbo.Students
                        (FirstName, LastName, Age, Email, Mobile)
                    VALUES
                        (@FirstName, @LastName, @Age, @Email, @Mobile)";

                using (SqlCommand cmd = new SqlCommand(query, cn))
                {
                    cmd.Parameters.Add("@FirstName", SqlDbType.NVarChar, 50)
                        .Value = student.FirstName;
                    cmd.Parameters.Add("@LastName", SqlDbType.NVarChar, 50)
                        .Value = student.LastName;
                    cmd.Parameters.Add("@Age", SqlDbType.Int)
                        .Value = (object?)student.Age ?? DBNull.Value;
                    cmd.Parameters.Add("@Email", SqlDbType.NVarChar, 100)
                        .Value = (object?)student.Email ?? DBNull.Value;
                    cmd.Parameters.Add("@Mobile", SqlDbType.NVarChar, 20)
                        .Value = (object?)student.Mobile ?? DBNull.Value;

                    cmd.ExecuteNonQuery();
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
                throw;
            }
        }
    }
}
```

### از ساخت اتصال تا اولین سطر

۱. `using Microsoft.Data.SqlClient;` نام‌های SqlConnection و SqlCommand و SqlDataReader را در دسترس قرار می‌دهد. System.Data برای CommandType و SqlDbType است. این کاربرد using با بلوک مدیریت منابع فرق دارد.

۲. فیلد `private readonly` داخل Repository در دسترس است و بعد از مقداردهی اولیه یا سازنده نمی‌توانیم دوباره به آن مقدار بدهیم. هر فراخوانی یک اتصال تازه با همین تنظیمات می‌سازد.

۳. `new SqlConnection(...)` شیء اتصال را در حالت بسته می‌سازد. `Open()` اتصال قابل استفاده می‌گیرد و در صورت مشکل در مقصد یا ورود ممکن است خطا بدهد. اتصال را نزدیک زمان اجرا باز می‌کنیم تا مدت کوتاهی در اختیار برنامه بماند.

۴. `new SqlCommand(query, cn)` متن دستور را به اتصال مرتبط می‌کند. `CommandType.Text` یعنی متن SQL داریم و مقدار پیش‌فرض همین است. برای فراخوانی رویهٔ ذخیره‌شده می‌توان نام رویه را با `CommandType.StoredProcedure` به کار برد.

۵. `ExecuteReader()` دستور را اجرا می‌کند و یک خوانندهٔ رو به جلو می‌دهد. خواننده ابتدا قبل از اولین سطر است. هر `Read()` به سطر بعدی می‌رود و اگر سطری موجود باشد true می‌دهد. بعد از آخرین سطر false می‌گیریم.

| لحظه | نتیجهٔ Read | تعداد اشیای فهرست پس از بدنه |
|---|---|---:|
| پیش از حلقه | هنوز فراخوانی نشده | ۰ |
| سطر اول | true | ۱ |
| سطر دوم | true | ۲ |
| پایان | false | ۲ |

اگر جدول خالی باشد اولین Read مقدار false دارد و یک فهرست خالی برمی‌گردد. داخل حلقه برای هر سطر یک Student تازه می‌سازیم. اگر همان شیء را بیرون حلقه بسازیم و مدام تغییر دهیم، فهرست چند بار به همان شیء اشاره می‌کند.

### Mapping و تبدیل نوع

عبارت `reader["Id"]` مقدار ستون Id از سطر جاری را با نوع عمومی object تحویل می‌دهد. چون ستون SQL از نوع int است، با `(int)` مقدار را از object بیرون می‌آوریم. برای نام‌ها از `(string)` استفاده می‌کنیم. اگر ستون در واقع bigint باشد، مقدار از نوع long است و cast مستقیم به int خطا می‌دهد. نوع ستون را با مدل هماهنگ کنید.

برای تمرین، به جای ستاره نام ستون‌ها را صریح بنویسید. این کار مشخص می‌کند برنامه دقیقاً به کدام ستون‌ها وابسته است.

```sql
SELECT Id, FirstName, LastName, Age, Email, Mobile
FROM dbo.Students
ORDER BY Id;
```

در SQL مقدار غایب NULL است. خواننده آن را با `DBNull.Value` نشان می‌دهد. در مدل C# می‌خواهیم همان نبودن مقدار را با null بیان کنیم. شرط سه‌تایی ابتدا غیبت را بررسی می‌کند. فقط اگر مقدار موجود است، شاخهٔ تبدیل اجرا می‌شود.

| مقدار Age در SQL | مقدار خواننده | نتیجه در Student |
|---|---|---|
| ۲۹ | عدد ۲۹ | ۲۹ |
| ۰ | عدد ۰ | ۰ |
| NULL | DBNull.Value | null |

`Convert.ToInt32` تبدیل به عدد صحیح انجام می‌دهد. برای ستون int می‌توانیم از روش نوع‌دار هم استفاده کنیم. شمارهٔ ستون را بهتر است یک بار پیش از حلقه بگیریم.

```csharp
int ageIndex = reader.GetOrdinal("Age");
while (reader.Read())
{
    int? age = reader.IsDBNull(ageIndex) ? null : reader.GetInt32(ageIndex);
    Console.WriteLine(age?.ToString() ?? "Unknown");
}
```

این حلقه جایگزین حلقهٔ قبلی برای تمرین است. `GetString` نیز برای رشته کاربرد دارد. اگر نام ستون اشتباه باشد یا مقدار اجباری واقعاً NULL باشد، باید ساختار یا نگاشت را اصلاح کنیم.

### چرا using و finally؟

خواننده تا پایان خواندن به اتصال نیاز دارد. ابتدا خواننده، سپس دستور و در پایان اتصال آزاد می‌شوند. بلوک‌های تو‌در‌تو این ترتیب را تضمین می‌کنند. حتی وقتی از داخل بلوک return می‌کنیم یا خطا رخ می‌دهد، C# برای منابع ساخته‌شده Dispose را فراخوانی می‌کند.

```csharp
// Equivalent resource-management pattern
var cn = new SqlConnection(connectionString);
try
{
    cn.Open();
    // Execute a command here
}
finally
{
    cn.Dispose();
}
```

این شکل دستی منطق using را نشان می‌دهد. `Close()` و `Dispose()` اتصال را می‌بندند. با فعال بودن Connection Pooling معمولاً اتصال فیزیکی به استخر برمی‌گردد تا درخواست بعدی بتواند از آن استفاده کند. اگر اتصال‌ها را رها کنیم، درخواست‌های بعدی ممکن است برای گرفتن اتصال منتظر بمانند و مهلتشان تمام شود. با using نیازی به یک Close اضافی در finally نداریم.

در نمونهٔ کلاس catch پیام خطا را چاپ می‌کند و `throw;` همان خطا را با مسیر اصلی وقوعش به فراخواننده می‌فرستد. اگر خطای اتصال را با فهرست خالی پنهان کنیم، کاربر تصور می‌کند دانشگاه دانشجو ندارد. در برنامهٔ واقعی بهتر است خطا را در یک نقطه ثبت کنیم و پیام مناسب به کاربر بدهیم. اگر در Repository کاری برای خطا نداریم، می‌توانیم catch را حذف کنیم و بگذاریم خطا به لایهٔ بالاتر برسد. using همچنان منابع را آزاد می‌کند.

### درج دانشجو و پارامترها

در INSERT پنج نام ستون و پنج جای‌نگهدار داریم. هر پارامتر یک نام، نوع و مقدار دارد. مثلاً `@FirstName` با مقدار `student.FirstName` پر می‌شود. ترتیب ستون‌ها و جای‌نگهدارهای VALUES مهم است. پارامترها از طریق نام به دستور وصل می‌شوند.

اگر نام خانوادگی `O'Neil` باشد، کوتیشن داخل نام بخشی از داده می‌ماند. چسباندن ورودی کاربر به متن SQL می‌تواند دستور را خراب کند یا باعث SQL Injection شود. پارامترها متن دستور را از مقادیر جدا می‌کنند.

در کلاس برای Email و Mobile از `SqlDbType.VarChar` استفاده شد. اگر ستون‌های خودتان varchar هستند همان نوع و طول واقعی را به کار ببرید. برای نمونه اگر Mobile از نوع varchar(20) باشد، خط تعریف آن چنین است.

```csharp
cmd.Parameters.Add("@Mobile", SqlDbType.VarChar, 20)
    .Value = (object?)student.Mobile ?? DBNull.Value;
```

در عبارت بالا ابتدا مقدار را به object قابل‌تهی تبدیل می‌کنیم تا دو طرف `??` بتوانند یک نوع مشترک داشته باشند. اگر موبایل موجود باشد همان رشته ارسال می‌شود. اگر null باشد، DBNull.Value به SQL Server می‌گوید NULL ثبت کند. برای Age هم همین مسیر را برعکس خواندن طی می‌کنیم. عدد صفر و رشتهٔ خالی به همان شکل ارسال می‌شوند.

### انتخاب روش اجرای دستور

| نیاز | متد | نتیجه |
|---|---|---|
| خواندن سطرها و ستون‌ها | ExecuteReader | خواننده برای پیمایش |
| دریافت یک مقدار مانند تعداد | ExecuteScalar | اولین ستون اولین سطر |
| درج، تغییر یا حذف | ExecuteNonQuery | تعداد سطرهای تحت تأثیر در عملیات معمول |

برای یک دانشجو با چند ستون هم می‌توان از Reader استفاده کرد. اگر Scalar را روی نتیجهٔ چندستونی اجرا کنید فقط اولین مقدار را می‌گیرید. در نبود سطر، Scalar مقدار null می‌دهد و اگر اولین خانه SQL NULL باشد، DBNull.Value می‌دهد.

```csharp
// Inside AdoRepository
public int CountStudents()
{
    using var cn = new SqlConnection(_connectionString);
    cn.Open();
    using var cmd = new SqlCommand("SELECT COUNT(*) FROM dbo.Students", cn);
    return (int)cmd.ExecuteScalar()!;
}
```

در این کوئری COUNT همیشه یک عدد int برمی‌گرداند، حتی برای جدول خالی. علامت `!` فقط به تحلیل nullable کامپایلر مربوط است. در AddStudent می‌توانیم نتیجهٔ `cmd.ExecuteNonQuery()` را در یک int بگیریم. برای یک درج ساده معمولاً ۱ است. تنظیم NOCOUNT و تریگرها می‌توانند نتیجه را تغییر دهند. این عدد شناسهٔ دانشجو نیست.

اگر شناسهٔ تازه را لازم داریم، در دستور INSERT بعد از فهرست ستون‌ها و قبل از VALUES عبارت `OUTPUT INSERTED.Id` را اضافه می‌کنیم و برای یک سطر از ExecuteScalar استفاده می‌کنیم. سپس می‌توانیم شناسه را روی شیء قرار دهیم.

## ۵. Dapper چه بخشی را ساده می‌کند؟

در ADO.NET حتی برای شش ستون باید تک‌تک مقدارها را بخوانیم و تبدیل کنیم. Dapper یک **Micro ORM** است که متدهای توسعه‌ای روی اتصال‌های پایگاه داده فراهم می‌کند. SqlConnection هم از این متدها استفاده می‌کند. هنوز خودمان SQL و شکل خروجی را تعیین می‌کنیم. [مستندات Dapper](https://github.com/DapperLib/Dapper)

```bash
dotnet add package Dapper
```

```csharp
using System.Collections.Generic;
using System.Linq;
using Dapper;
using Microsoft.Data.SqlClient;

public class DapperRepository
{
    private readonly string _connectionString =
        @"Server=.;Database=GolestanDB;Integrated Security=True;TrustServerCertificate=True;";

    public List<Student> GetStudents()
    {
        using var cn = new SqlConnection(_connectionString);
        var query = "SELECT * FROM dbo.Students";
        var cmd = new CommandDefinition(query);
        var result = cn.Query<Student>(cmd);
        return result.ToList();
    }

    public void AddStudent(Student student)
    {
        using var cn = new SqlConnection(_connectionString);
        string sql = @"
            INSERT INTO dbo.Students
                (FirstName, LastName, Age, Email, Mobile)
            VALUES
                (@FirstName, @LastName, @Age, @Email, @Mobile)";
        var command = new CommandDefinition(sql, student);
        cn.Execute(command);
    }
}
```

### خواندن خط‌به‌خط

۱. `using Dapper;` متدهای توسعه‌ای را در دسترس می‌گذارد. `using var cn` اتصال را تا پایان محدودهٔ متد نگه می‌دارد و سپس Dispose می‌کند.

۲. `CommandDefinition` توضیح دستور را نگه می‌دارد. می‌توانیم متن SQL، پارامترها و تنظیماتی مثل زمان انتظار را به آن بدهیم. ساخت این مقدار هنوز چیزی به سرور نمی‌فرستد.

۳. `cn.Query<Student>(cmd)` دستور را اجرا می‌کند. اگر اتصال بسته باشد Dapper آن را باز می‌کند و پس از مصرف نتیجه می‌بندد. اگر خودمان از قبل باز کرده باشیم، مسئولیت بستن با ماست.

۴. نوع داخل زاویه‌ها مشخص می‌کند هر سطر به چه نوعی تبدیل شود. Dapper نام ستون‌ها را با اعضای مدل تطبیق می‌دهد. Id به Id و FirstName به FirstName می‌رسد. برای مدل تازهٔ ما مقدار غایب Age همان null باقی می‌ماند. اگر ستون را `AS GivenName` بنامیم، FirstName از آن پر نمی‌شود. در این حالت نام مستعار را با مدل هماهنگ کنید.

۵. نتیجهٔ Query از نوع `IEnumerable<Student>` است و به‌طور پیش‌فرض در حافظه خوانده می‌شود. چون قرارداد متد List می‌خواهد، از `ToList()` استفاده می‌کنیم. این تبدیل یک مجموعه را به فهرست تبدیل می‌کند. cast مستقیم به List به نوع واقعی مجموعه وابسته است.

### درج خط‌به‌خط

در `new CommandDefinition(sql, student)` آرگومان دوم منبع پارامترهاست. Dapper از propertyهای دانشجو برای پارامترهای نام‌دار استفاده می‌کند. مثلاً Age به @Age می‌رسد و null به SQL NULL تبدیل می‌شود. چون در دستور @Id نداریم، مقدار Id برای درج استفاده نمی‌شود. `Execute` دستور را اجرا می‌کند و تعداد سطرهای تحت تأثیر را برمی‌گرداند. اینجا متد void است و عدد را کنار می‌گذاریم.

### اجرای هر دو نسخه از Program.cs

```csharp
var repository = new DapperRepository();
// var repository = new AdoRepository();

var student = new Student
{
    FirstName = "Sara",
    LastName = "Moradi",
    Age = null,
    Mobile = "09121234567"
};

repository.AddStudent(student);
foreach (Student item in repository.GetStudents())
{
    Console.WriteLine($"{item.Id} | {item.FirstName} | {item.Age?.ToString() ?? "Unknown"}");
}
```

برای امتحان نسخهٔ دیگر فقط یکی از دو خط ساخت Repository را فعال کنید. هر بار اجرای AddStudent یک سطر تازه می‌سازد. برای مرور فهرست به‌تنهایی خط درج را کنار بگذارید. در خروجی سارا را با شناسهٔ تولیدشده و عبارت Unknown می‌بینید.

## ۶. انتخاب متد Dapper و تمرین مستقل

| متد | صفر سطر | یک سطر | بیش از یک سطر |
|---|---|---|---|
| Query&lt;Student&gt; | مجموعهٔ خالی | یک عضو | همهٔ اعضا |
| QueryFirst&lt;Student&gt; | خطا | همان عضو | اولین عضو |
| QueryFirstOrDefault&lt;Student&gt; | null | همان عضو | اولین عضو |
| QuerySingle&lt;Student&gt; | خطا | همان عضو | خطا |
| QuerySingleOrDefault&lt;Student&gt; | null | همان عضو | خطا |

برای نوع‌های مقداری، OrDefault مقدار پیش‌فرض نوع را برمی‌گرداند. مثلاً برای int مقدار صفر است. وقتی اولین سطر اهمیت دارد، با ORDER BY مشخص کنید اول یعنی چه. برای جست‌وجو با PK انتظار حداکثر یک سطر داریم.

این متدها را داخل DapperRepository اضافه کنید. در نمونهٔ اول یک شیء بی‌نام با property به نام Id می‌سازیم تا @Id مقدار بگیرد.

```csharp
public Student? FindStudent(int id)
{
    using var cn = new SqlConnection(_connectionString);
    return cn.QuerySingleOrDefault<Student>(
        "SELECT * FROM dbo.Students WHERE Id = @Id", new { Id = id });
}

public List<Student> GetByMinimumAge(int age)
{
    using var cn = new SqlConnection(_connectionString);
    return cn.Query<Student>(
        "SELECT * FROM dbo.Students WHERE Age >= @Age ORDER BY Id",
        new { Age = age }).ToList();
}

public int CountStudents()
{
    using var cn = new SqlConnection(_connectionString);
    return cn.ExecuteScalar<int>("SELECT COUNT(*) FROM dbo.Students");
}

public int ChangeEmail(int id, string? email)
{
    using var cn = new SqlConnection(_connectionString);
    return cn.Execute(
        "UPDATE dbo.Students SET Email = @Email WHERE Id = @Id",
        new { Email = email, Id = id });
}
```

در `FindStudent` شناسهٔ ناموجود null می‌دهد. در فیلتر سن، دانشجوی با سن نامعلوم شرط را برآورده نمی‌کند. در شمارش، نوع خروجی را مستقیم با int تعیین می‌کنیم و cast دستی لازم نیست. در تغییر ایمیل، نتیجهٔ صفر معمولاً یعنی شناسه پیدا نشده است. برای درج همراه شناسه می‌توانیم همان INSERT دارای OUTPUT را با `cn.QuerySingle<int>(sql, student)` اجرا کنیم.

## ۷. چرا رابطه‌ها کار را سخت‌تر می‌کنند؟

**ORM** کوتاه‌شدهٔ Object-Relational Mapping است. یعنی تبدیل میان ساختار اشیای برنامه و داده‌های رابطه‌ای. در GetStudents فقط Students را خواندیم. اگر بخواهیم درس‌های دانشجوی ۱ را هم داشته باشیم، باید مسیر ثبت‌نام را طی کنیم.

```sql
SELECT c.Id, c.Name, c.Unit
FROM dbo.StudentClasses AS sc
JOIN dbo.Classes AS cl ON cl.Id = sc.ClassId
JOIN dbo.Courses AS c ON c.Id = cl.CourseId
WHERE sc.StudentId = @StudentId;
```

با Dapper می‌توانیم این متن را در sql بگذاریم و `cn.Query<Course>(sql, new { StudentId = 1 }).ToList()` را اجرا کنیم. در دادهٔ جلسهٔ قبل دانشجوی ۱ سه کلاس دارد و درس DS در دو کلاس ارائه شده است. این گزارش سه سطر می‌دهد. برای فهرست درس‌های یکتا می‌توانیم SELECT DISTINCT بزنیم.

حالا فرض کنید همهٔ دانشجوها را با کلاس‌ها و استادهایشان می‌خواهیم. اگر سه سطر برای یک دانشجو برسد باید یک Student بسازیم و سه کلاس را به فهرستش اضافه کنیم. با ADO.NET می‌توانیم یک Dictionary با کلید StudentId داشته باشیم و هر بار شیء قبلی را پیدا کنیم. در Dapper هم برای ساخت چنین ساختاری باید نگاشت چند شیء و جمع‌کردن سطرهای مرتبط را طراحی کنیم. Query ساده به‌تنهایی فهرست‌های داخلی را پر نمی‌کند.

**EF Core** یک ORM در دات‌نت است که امکاناتی برای نگاشت مدل‌ها، رابطه‌ها و پیگیری تغییرات دارد. در جلسه‌های بعد با آن کار می‌کنیم.

## ۸. مرور T-SQL در AdventureWorks

در پنجرهٔ New Query پایگاه AdventureWorks را انتخاب کنید. سؤال این است که در هر زیرگروه محصول چند محصول داریم و آن زیرگروه به کدام دسته تعلق دارد.

```sql
SELECT
    PC.ProductCategoryID,
    PC.Name,
    PS.ProductSubcategoryID,
    PS.Name,
    COUNT(*)
FROM Production.Product P
JOIN Production.ProductSubcategory PS
    ON P.ProductSubcategoryID = PS.ProductSubcategoryID
JOIN Production.ProductCategory PC
    ON PC.ProductCategoryID = PS.ProductCategoryID
GROUP BY
    PC.ProductCategoryID,
    PC.Name,
    PS.ProductSubcategoryID,
    PS.Name;
```

P هر محصول را به PS یعنی زیرگروه آن و سپس به PC یعنی دستهٔ اصلی وصل می‌کند. هر سطر قبل از گروه‌بندی یک محصول دارای این دو ارتباط است. محصول بدون زیرگروه در JOIN اول کنار می‌رود. چهار ستون گروه‌بندی مشخص می‌کنند هر سطر گزارش به کدام دسته و زیرگروه تعلق دارد. مثلاً اگر سه محصول در یک زیرگروه باشند، نام‌ها و شناسه‌ها یک بار همراه عدد ۳ دیده می‌شوند.

برای خوانایی دو ستون Name را با `AS CategoryName` و `AS SubcategoryName` و شمارش را با `AS ProductCount` نام‌گذاری کنید. اگر فقط تعداد هر دسته را می‌خواهید، دو ستون PS را از SELECT و GROUP BY بردارید. اتصال‌ها برای رسیدن به دسته همچنان لازم‌اند.

## ۹. چرا استاد بدون کلاس یک کلاس شمرده شد؟

به GolestanDB برگردید. در دادهٔ این تمرین سه کلاس به استادهای ۲، ۳ و ۴ اختصاص دارند. استاد ۱ هنوز کلاس ندارد.

```sql
SELECT *
FROM dbo.Teachers t
LEFT JOIN dbo.Classes cl ON cl.TeacherId = t.Id;
```

| t.Id | FirstName | LastName | Mobile | Age | cl.Id | CourseId | TeacherId |
|---:|---|---|---|---:|---|---|---|
| 1 | ali | ahmadi | 68469464 | 21 | NULL | NULL | NULL |
| 2 | ahmad | rezaei | 6846464 | 23 | 1 | 4 | 2 |
| 3 | amir | amiri | 452727272 | 51 | 2 | 1 | 3 |
| 4 | maziyar | zare | 54646435416 | 41 | 3 | 2 | 4 |

دو ستون Id در خروجی ستاره داریم. در جدول بالا برای تشخیص، نام جدول را کنار هرکدام نوشته‌ایم. LEFT JOIN برای علی یک سطر نگه داشته و خانه‌های سمت کلاس را NULL گذاشته است. حالا پیش از اجرا حدس بزنید گروه علی چند سطر دارد.

```sql
SELECT t.Id, t.FirstName, t.LastName, COUNT(*) AS ClassCount
FROM dbo.Teachers t
LEFT JOIN dbo.Classes cl ON cl.TeacherId = t.Id
GROUP BY t.Id, t.FirstName, t.LastName;
```

هر گروه یک سطر دارد. COUNT(*) همهٔ سطرها را می‌شمارد، پس برای علی هم ۱ می‌دهد. برای شمارش کلاس‌ها ستونی را انتخاب می‌کنیم که برای هر کلاس واقعی حتماً مقدار دارد.

```sql
SELECT t.Id, t.FirstName, t.LastName, COUNT(cl.Id) AS ClassCount
FROM dbo.Teachers t
LEFT JOIN dbo.Classes cl ON cl.TeacherId = t.Id
GROUP BY t.Id, t.FirstName, t.LastName;
```

| Id | FirstName | LastName | COUNT(*) | COUNT(cl.Id) |
|---:|---|---|---:|---:|
| 1 | ali | ahmadi | 1 | 0 |
| 2 | ahmad | rezaei | 1 | 1 |
| 3 | amir | amiri | 1 | 1 |
| 4 | maziyar | zare | 1 | 1 |

COUNT(column) فقط خانه‌های دارای مقدار را می‌شمارد. برای علی cl.Id غایب است و شمارش صفر می‌شود. اگر از t.Id استفاده کنیم باز هم ۱ داریم چون شناسهٔ استاد وجود دارد. اگر استاد دو کلاس داشته باشد، هر دو شمارش برای او ۲ می‌شوند. گروه‌بندی با شناسه کمک می‌کند دو استاد هم‌نام با هم ادغام نشوند.

## ۱۰. DISTINCT و شمارش یکتا

در ثبت‌نام‌های جلسهٔ قبل ۱۴ سطر برای ۵ دانشجوی دارای کلاس داشتیم. برای دیدن شناسهٔ هر دانشجو فقط یک بار، DISTINCT را بعد از SELECT می‌گذاریم.

```sql
SELECT DISTINCT StudentId
FROM dbo.StudentClasses
ORDER BY StudentId;
```

نتیجه شناسه‌های ۱ تا ۵ است. اگر ClassId را هم اضافه کنید، یکتایی روی ترکیب دو ستون بررسی می‌شود. چون هر زوج در دادهٔ ما یک بار آمده، دوباره ۱۴ سطر می‌بینید.

```sql
SELECT COUNT(*) AS Registrations,
       COUNT(StudentId) AS KnownStudents,
       COUNT(DISTINCT StudentId) AS UniqueStudents
FROM dbo.StudentClasses;
```

نتیجه به ترتیب ۱۴، ۱۴ و ۵ است. COUNT(DISTINCT ...) مقادیر تکراری و NULL را کنار می‌گذارد. در مقابل، SELECT DISTINCT روی یک ستون nullable می‌تواند یک سطر NULL هم نشان بدهد.

## تمرین‌های جلسه

### ۱. چند دانشجو ایمیل دارند؟

در دادهٔ هفت‌نفرهٔ جلسهٔ قبل فقط دانشجوی ۷ ایمیل NULL داشت. تعداد کل و تعداد ایمیل‌های ثبت‌شده را در یک دستور بگیرید.

??? answer "پاسخ"
    ```sql
    SELECT COUNT(*) AS Total, COUNT(Email) AS WithEmail
    FROM dbo.Students;
    ```

    پیش از افزودن سارا نتیجه ۷ و ۶ است. رشتهٔ خالی هم در COUNT(Email) شمرده می‌شود.

### ۲. دانشجوی بدون کلاس را در برنامه پیدا کنید

متدی بنویسید که فقط دانشجوهای بدون ثبت‌نام را برگرداند. کدام ستون باید NULL باشد؟

??? answer "پاسخ"
    ```csharp
    public List<Student> GetUnregistered()
    {
        using var cn = new SqlConnection(_connectionString);
        const string sql = @"
            SELECT s.*
            FROM dbo.Students s
            LEFT JOIN dbo.StudentClasses sc ON s.Id = sc.StudentId
            WHERE sc.Id IS NULL
            ORDER BY s.Id";
        return cn.Query<Student>(sql).ToList();
    }
    ```

    در نمونهٔ اولیه شناسه‌های ۶ و ۷ دیده می‌شوند. اگر سارا را هم ثبت کرده باشید و هنوز کلاس نداشته باشد، او نیز در نتیجه است.

### ۳. تعداد کلاس‌های یک استاد با Dapper

شناسهٔ استاد را از ورودی متد بگیرید و فقط تعداد کلاس‌هایش را برگردانید.

??? answer "پاسخ"
    ```csharp
    public int CountClasses(int teacherId)
    {
        using var cn = new SqlConnection(_connectionString);
        return cn.ExecuteScalar<int>(
            "SELECT COUNT(*) FROM dbo.Classes WHERE TeacherId = @TeacherId",
            new { TeacherId = teacherId });
    }
    ```

    برای استاد ۱ نتیجه صفر است. اینجا مستقیماً کلاس‌ها را می‌شماریم و سطر اضافی LEFT JOIN نداریم. برای تشخیص استاد ناموجود باید وجود استاد را جداگانه بررسی کنیم.
