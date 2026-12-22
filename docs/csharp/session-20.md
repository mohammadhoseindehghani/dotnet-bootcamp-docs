---
title: جلسهٔ بیستم · SQL Server، Query، Join و Group By
---

# جلسهٔ بیستم · کوئری‌نویسی در SQL Server

<div class="lesson-intro">تاریخ برگزاری: <bdi dir="ltr">1405/10/01</bdi><br>در ادامهٔ طراحی پایگاه دادهٔ گلستان، این بار با انتخاب Data Type، تعریف محدودیت‌ها، درج داده، خواندن و فیلترکردن سطرها، ترکیب جدول‌ها و تهیهٔ گزارش‌های گروهی آشنا می‌شویم.</div>

## ۱. Data Type در SQL Server

در C# برای تعریف یک متغیر نوع آن را مشخص می‌کردیم. در SQL Server نیز هر ستون دارای یک Data Type است. این انتخاب تعیین می‌کند چه داده‌ای قابل ذخیره است، چه محدوده‌ای دارد و چه عملیات‌هایی روی آن معنا دارد.

| نوع | کاربرد | مثال |
|---|---|---|
| `int` | عدد صحیح ۳۲ بیتی | شناسه، سن، تعداد واحد |
| `bigint` | عدد صحیح با محدودهٔ بزرگ‌تر | شناسهٔ مجموعهٔ بسیار بزرگ |
| `smallint` / `tinyint` | عدد صحیح کوچک‌تر | مقدارهای محدود، تعداد کم |
| `decimal(p,s)` | عدد اعشاری دقیق | قیمت، نمره |
| `float` | عدد تقریبی ممیز شناور | محاسبات علمی و اندازه‌گیری |
| `bit` | مقدار منطقی ۰ یا ۱ | فعال بودن حساب |
| `char(n)` | متن با طول ثابت | کد ثابت مانند IR |
| `varchar(n)` | متن با طول متغیر | کد و متن متناسب با encoding ستون |
| `nvarchar(n)` | متن Unicode با طول متغیر | نام فارسی و انگلیسی |
| `date` | فقط تاریخ | تاریخ تولد |
| `time` | فقط زمان | ساعت شروع کلاس |
| `datetime` | تاریخ و ساعت، نوع قدیمی | سازگاری با سیستم‌های قبلی |
| `datetime2` | تاریخ و ساعت با دقت و دامنهٔ بیشتر | زمان ایجاد رکورد |
| `datetimeoffset` | تاریخ و ساعت به همراه اختلاف از UTC | زمان ثبت رویداد بین چند منطقه |
| `uniqueidentifier` | شناسهٔ GUID | شناسهٔ یکتا در بعضی سیستم‌ها |
| `varbinary` | دادهٔ باینری | محتوای فایل در صورت نیاز |

### تفاوت char، varchar و nvarchar

فرض کنید قرار است نام درس، کد کشور و شماره موبایل را ذخیره کنیم.

| ستون | نوع پیشنهادی | دلیل |
|---|---|---|
| CountryCode | `char(2)` | طول کد همیشه دو کاراکتر است |
| ExternalCode | `varchar(30)` | طول کد متغیر است |
| FirstName | `nvarchar(50)` | ممکن است فارسی باشد |
| Mobile | `varchar(20)` | صفر اول و علامت + باید حفظ شوند |

`char` برای طول ثابت است و مقادیر کوتاه‌تر را با فاصله تکمیل می‌کند. `varchar` با طول متغیر ذخیره می‌شود. `nvarchar` برای متن Unicode مناسب است. در SQL Server، varchar با collation دارای UTF-8 نیز می‌تواند Unicode نگه دارد؛ برای شروع از nvarchar برای نام فارسی استفاده می‌کنیم. n در varchar بر حسب بایت و در nvarchar بر حسب واحدهای ذخیره‌سازی UTF-16 است، بنابراین همیشه معادل دقیق تعداد کاراکترهای قابل مشاهده نیست.

```sql
SELECT N'پایگاه داده' AS CourseName;
```

پیشوند N روی literal رشته‌ای به SQL Server می‌گوید آن را Unicode در نظر بگیرد. برای متن فارسی هنگام INSERT یا مقایسه نیز از همین شکل استفاده کنید.

### decimal یا float؟

در `decimal(10,2)` عدد ۱۰ تعداد کل رقم‌ها (Precision) و عدد ۲ تعداد رقم‌های بعد از ممیز (Scale) است. یعنی حداکثر هشت رقم قبل از ممیز داریم.

```sql
DECLARE @Price decimal(10,2) = 125000.75;
DECLARE @Measurement float = 12.3456789;
SELECT @Price AS Price, @Measurement AS Measurement;
```

برای مبلغ و نمرهٔ دقیق معمولاً decimal را انتخاب می‌کنیم؛ float برای مقادیر تقریبی است و ممکن است نتیجهٔ بعضی محاسبات دقیقاً مانند عدد ده‌دهی مورد انتظار نباشد. نوع bit نیز ۰ یا ۱ و در صورت nullable بودن NULL می‌پذیرد.

### تفاوت datetime، datetime2 و datetimeoffset

| نوع | نمونه | ویژگی |
|---|---|---|
| datetime | 2026-12-22 09:30:00.000 | قدیمی، دقت حدود ۳٫۳۳ میلی‌ثانیه |
| datetime2(7) | 2026-12-22 09:30:00.1234567 | دقت تا ۱۰۰ نانوثانیه، دامنهٔ تاریخ ۱ تا ۹۹۹۹ میلادی |
| datetimeoffset(7) | 2026-12-22 09:30:00.1234567 +03:30 | همراه با offset از UTC |

برای زمان ثبت رکورد جدید معمولاً datetime2 مناسب است. اگر offset اهمیت دارد، datetimeoffset را بررسی کنید. offset به‌تنهایی نام منطقهٔ زمانی یا قوانین تغییر ساعت آن را مشخص نمی‌کند. برای تاریخ تولد فقط date کافی است.

## ۲. Id، Primary Key و Identity

نام ستون Id هیچ محدودیتی ایجاد نمی‌کند. اگر ستونی با نام Id و نوع int بسازیم، تا زمانی که محدودیت مناسب نداریم می‌توانیم مقادیر تکراری درج کنیم و در صورت Allow Nulls حتی NULL هم ذخیره کنیم.

PK دو قانون دارد: مقدار باید یکتا و non-null باشد. Identity قابلیت جداگانه‌ای برای تولید خودکار مقدار است.

در SSMS:

1. در Object Explorer جدول را راست‌کلیک کنید و Design را انتخاب کنید.
2. سطر Id را راست‌کلیک کنید و Set Primary Key را بزنید. علامت کلید کنار ستون ظاهر می‌شود.
3. Id را انتخاب کنید و در پایین Table Designer قسمت Column Properties را باز کنید.
4. Identity Specification را باز کنید و (Is Identity) را Yes بگذارید.
5. Identity Seed و Identity Increment را تنظیم کنید و جدول را ذخیره کنید.

| تنظیم | مثال | معنی |
|---|---|---|
| Identity Seed | 1 | مقدار شروع |
| Identity Increment | 1 | مقدار افزایش |
| Seed = 100 و Increment = 5 | 100, 105, 110 | نمونهٔ مقدارهای تولیدشده |

```sql
CREATE TABLE dbo.ExampleStudents
(
    Id int IDENTITY(1,1) PRIMARY KEY,
    FirstName nvarchar(50) NOT NULL
);
```

در این مثال Id را هنگام INSERT نمی‌فرستیم. SQL Server آن را تولید می‌کند. Identity به‌تنهایی یکتایی را تضمین نمی‌کند و ممکن است به علت حذف، تراکنش ناموفق یا سایر رفتارهای موتور میان شناسه‌ها فاصله بیفتد. از Id برای شناسایی استفاده کنید. تعداد سطرها را با COUNT به دست آورید.

## ۳. INSERT و ارتباط واقعی Foreign Key

ساختار گلستان همان پنج جدول جلسهٔ قبل است. در Classes ستون‌های Id، CourseId و TeacherId داریم. برای درج کلاس، ابتدا باید درس و استاد موجود باشند.

```sql
INSERT INTO dbo.Classes (CourseId, TeacherId)
VALUES (4, 2);
```

اگر Id از نوع Identity باشد، موتور مقدار آن را می‌سازد. اگر Identity نداشته باشیم باید Id معتبر را نیز مشخص کنیم. فهرست ستون‌ها به ما می‌گوید هر مقدار به کدام ستون تعلق دارد و ترتیب VALUES باید دقیقاً با آن منطبق باشد.

```sql
INSERT INTO dbo.Classes (CourseId, TeacherId)
VALUES (1, 3), (2, 4);
```

این دستور دو کلاس ایجاد می‌کند. اگر ستون اجباری دیگری وجود داشته باشد باید مقدارش را تأمین کنیم، مگر اینکه مقدار پیش‌فرض داشته باشد. ستون nullable می‌تواند NULL بپذیرد.

### چرا ممکن است TeacherId نامعتبر ثبت شود؟

```sql
INSERT INTO dbo.Classes (CourseId, TeacherId)
VALUES (4, 999);
```

اگر فقط نوع TeacherId را int تعیین کرده باشیم، SQL Server از نام ستون متوجه رابطه نمی‌شود. پس ممکن است شناسهٔ ۹۹۹ را بپذیرد حتی اگر چنین استادی نداریم. برای جلوگیری، باید Foreign Key Constraint تعریف کنیم.

در SSMS جدول Classes را در Design باز کنید، در فضای Designer راست‌کلیک کنید و Relationships را انتخاب کنید. Add را بزنید. در Tables And Columns Specification با دکمهٔ سه‌نقطه، Teachers.Id را به عنوان سمت Primary Key و Classes.TeacherId را به عنوان سمت Foreign Key مشخص کنید. تأیید و ذخیره کنید. برای Courses و همین‌طور StudentClasses نیز مسیر مشابهی داریم.

```sql
ALTER TABLE dbo.Classes
ADD CONSTRAINT FK_Classes_Teachers
FOREIGN KEY (TeacherId) REFERENCES dbo.Teachers(Id);
```

حالا INSERT با TeacherId برابر ۹۹۹ رد می‌شود، مگر اینکه چنین شناسه‌ای واقعاً وجود داشته باشد. اگر قبلاً اطلاعات نامعتبر داریم باید قبل از ایجاد constraint آنها را اصلاح کنیم. اگر TeacherId nullable باشد، NULL همچنان مجاز است و می‌تواند نشان‌دهندهٔ کلاس بدون استاد باشد.

## ۴. SQL و T-SQL

SQL مخفف Structured Query Language است، زبان ارتباط با پایگاه دادهٔ رابطه‌ای. در گفتار روزمره به خانوادهٔ relational databaseها گاهی SQL databases و به مدل‌های غیررابطه‌ای NoSQL گفته می‌شود. SQL Server محصول پایگاه دادهٔ رابطه‌ای مایکروسافت است و T-SQL یا Transact-SQL dialect آن برای ارسال دستورها به موتور SQL Server است.

در SSMS ابتدا پایگاه دادهٔ Golestan را انتخاب و New Query را باز کنید. دستور را بنویسید و با Execute یا F5 اجرا کنید. نتیجه در بخش Results و پیام اجرا در Messages دیده می‌شود. `dbo` نام schema پیش‌فرض رایج است؛ `dbo.Students` یعنی جدول Students در schema به نام dbo.

## ۵. SELECT و WHERE

```sql
SELECT * FROM dbo.Students;
SELECT Id, FirstName, LastName FROM dbo.Students;
```

در اولی تمام ستون‌ها را می‌گیریم و در دومی فقط ستون‌های مورد نیاز. SELECT دادهٔ اصلی را تغییر نمی‌دهد و نتیجهٔ موقت query را برمی‌گرداند.

`WHERE` برای انتخاب سطرها با شرط است. مثل فیلتر جلسهٔ LINQ، هر سطر بررسی می‌شود و فقط نتیجهٔ شرط درست وارد خروجی می‌شود.

```sql
SELECT Id, FirstName, Age
FROM dbo.Students
WHERE Age >= 30;
```

| شرط | معنی |
|---|---|
| `Age = 32` | برابر |
| `Age <> 32` | نابرابر |
| `Age > 20` | بزرگ‌تر |
| `Age <= 30` | کوچک‌تر یا برابر |
| `Age BETWEEN 20 AND 30` | بازه شامل دو مرز |
| `Id IN (1, 3, 5)` | یکی از مقدارهای مشخص |
| `Email IS NULL` | ایمیل موجود نیست |
| `Mobile IS NOT NULL` | مقدار موبایل موجود است |

```sql
SELECT * FROM dbo.Students
WHERE Age >= 30 AND Age <= 40;

SELECT * FROM dbo.Students
WHERE (FirstName = N'reza' OR FirstName = N'mina')
  AND Age >= 20;
```

AND یعنی تمام شرط‌ها و OR یعنی حداقل یکی. پرانتز ترتیب منطقی را مشخص می‌کند. در SQL برای برابری از یک = استفاده می‌کنیم. برای NULL از IS NULL استفاده کنید. مقایسه با `= NULL` نتیجهٔ مورد انتظار را نمی‌دهد چون NULL مقدار شناخته‌شده‌ای نیست.

## ۶. LIKE؛ جست‌وجوی متن با الگو

LIKE برای یافتن متن‌هایی است که با یک الگوی مشخص مطابقت دارند. علامت % صفر یا چند کاراکتر و _ دقیقاً یک کاراکتر را نمایندگی می‌کند.

| الگو | معنی | مثال مطابق |
|---|---|---|
| `N're%'` | شروع با re | reza |
| `N'%i'` | پایان با i | amiri |
| `N'%mor%'` | شامل mor | moradi |
| `N'r_za'` | یک کاراکتر بین r و za | reza |
| `N'[rm]%'` | شروع با r یا m | reza، mina |
| `N'[a-d]%'` | شروع با یکی از حروف بازه | davood |
| `N'[^rm]%'` | شروع با حرفی غیر از r و m | sina |

```sql
SELECT * FROM dbo.Students WHERE FirstName LIKE N're%';
SELECT * FROM dbo.Students WHERE LastName LIKE N'%i';
SELECT * FROM dbo.Students WHERE Email LIKE N'%@gmail.com';
SELECT * FROM dbo.Students WHERE FirstName NOT LIKE N'test%';
```

برای جست‌وجوی خود علامت % می‌توان از `LIKE N'%[%]%'` استفاده کرد. این نحو bracket مخصوص T-SQL است. حساسیت به کوچک و بزرگ بودن حروف و رفتار بازه‌ها به Collation بستگی دارد. LIKE با NULL تطبیق پیدا نمی‌کند. برای متن دقیقاً برابر از = استفاده کنید.

## ۷. ORDER BY

خروجی بدون ORDER BY ترتیب تضمین‌شده ندارد.

```sql
SELECT Id, FirstName, Age FROM dbo.Students
ORDER BY Age ASC;

SELECT Id, FirstName, Age FROM dbo.Students
ORDER BY Age DESC, Id ASC;
```

ASC صعودی و DESC نزولی است. پیش‌فرض ASC است. در مثال دوم ابتدا سن از بزرگ به کوچک مرتب می‌شود و اگر سن چند نفر یکسان باشد، Id ترتیب آنها را تعیین می‌کند. بنابراین ORDER BY s.Id در مثال‌های بعد فقط ترتیب گروه دانشجوها را تضمین می‌کند؛ ترتیب کلاس‌های یک دانشجو ممکن است متفاوت باشد.

## ۸. Aggregate Functions

تابع تجمیعی چند سطر را می‌گیرد و یک نتیجهٔ خلاصه تولید می‌کند.

| تابع | کار |
|---|---|
| `COUNT(*)` | تعداد تمام سطرها |
| `COUNT(Age)` | تعداد سطرهایی که Age آنها NULL نیست |
| `SUM(Unit)` | جمع مقادیر |
| `AVG(Age)` | میانگین مقادیر |
| `MIN(Age)` | کوچک‌ترین مقدار |
| `MAX(Age)` | بزرگ‌ترین مقدار |

```sql
SELECT COUNT(*) AS StudentCount,
       MIN(Age) AS MinAge,
       MAX(Age) AS MaxAge,
       AVG(CAST(Age AS decimal(10,2))) AS AverageAge
FROM dbo.Students;

SELECT SUM(Unit) AS TotalUnits FROM dbo.Courses;
```

اگر سن‌ها ۲۱، ۲۵ و ۳۲ باشد تعداد ۳، کمینه ۲۱، بیشینه ۳۲ و میانگین ۲۶ است. AVG روی int در SQL Server نوع خروجی int دارد. CAST برای حفظ بخش اعشاری مفید است. SUM، AVG، MIN، MAX و COUNT(column) مقادیر NULL را نادیده می‌گیرند. COUNT(*) همهٔ سطرها را می‌شمارد. برای مجموعهٔ خالی، COUNT صفر و بقیهٔ این توابع معمولاً NULL برمی‌گردانند.

## ۹. JOIN؛ چگونه از ID به اطلاعات واقعی برسیم؟

در Classes نام درس یا استاد را تکرار نکرده‌ایم. مثلاً ClassId 1 دارای CourseId 4 و TeacherId 2 است. برای نمایش اطلاعات، باید سطر متناظر در Courses و Teachers را پیدا کنیم.

```sql
SELECT *
FROM dbo.Classes
JOIN dbo.Courses ON dbo.Classes.CourseId = dbo.Courses.Id
JOIN dbo.Teachers ON dbo.Classes.TeacherId = dbo.Teachers.Id;
```

FROM نقطهٔ شروع است. هر JOIN جدول دیگری به نتیجه می‌افزاید. ON شرط ارتباط را می‌گوید، معمولاً مقایسهٔ FK با PK. در این مثال برای هر کلاس، درس متناظر و سپس استاد متناظر پیدا می‌شود و ستون‌هایشان در یک سطر کنار هم قرار می‌گیرند.

```sql
SELECT dbo.Classes.Id,
       dbo.Courses.Name,
       dbo.Teachers.FirstName,
       dbo.Teachers.LastName
FROM dbo.Classes
JOIN dbo.Courses ON dbo.Classes.CourseId = dbo.Courses.Id
JOIN dbo.Teachers ON dbo.Classes.TeacherId = dbo.Teachers.Id;
```

SELECT مشخص می‌کند در نتیجه کدام ستون‌ها باقی بمانند. جدول‌های اصلی تغییر نمی‌کنند.

### Alias یا نام مستعار

```sql
SELECT CL.Id AS ClassId,
       C.Name AS CourseName,
       T.FirstName AS TeacherFirstName,
       T.LastName AS TeacherLastName
FROM dbo.Classes AS CL
JOIN dbo.Courses AS C ON CL.CourseId = C.Id
JOIN dbo.Teachers AS T ON CL.TeacherId = T.Id;
```

Alias جدول مثل CL به جای dbo.Classes استفاده می‌شود و فقط در همین query اعتبار دارد. Alias ستون با AS سرستون خروجی را خواناتر می‌کند.

| ClassId | CourseName | TeacherFirstName | TeacherLastName |
|---:|---|---|---|
| 1 | پایگاه داده | ahmad | rezaei |
| 2 | DS | amir | amiri |
| 3 | OS | maziyar | zare |
| 4 | DS | ahmad | rezaei |

## ۱۰. گزارش ثبت‌نام دانشجوها مرحله به مرحله

در داده‌های کلاس، هفت دانشجو داریم. StudentClasses چهارده رابطهٔ ثبت‌نام دارد. دو دانشجوی ۶ و ۷ هنوز ثبت‌نام نکرده‌اند.

```text
Students.Id
    ↓ = StudentClasses.StudentId
StudentClasses.ClassId
    ↓ = Classes.Id
Classes.CourseId  → Courses.Id
Classes.TeacherId → Teachers.Id
```

### مرحلهٔ اول: Students و StudentClasses

```sql
SELECT *
FROM dbo.Students AS s
JOIN dbo.StudentClasses AS sc ON s.Id = sc.StudentId
ORDER BY s.Id;
```

این خروجی ۹ ستون و ۱۴ سطر دارد: شش ستون Students (Id, FirstName, LastName, Age, Mobile, Email) و سه ستون StudentClasses (Id, StudentId, ClassId). برای جمع‌وجور شدن، در جدول زیر فقط ستون‌های مرتبط با مسیر ارتباط را از خروجی کلاس نشان می‌دهیم.

| s.Id | StudentName | sc.Id | StudentId | ClassId |
|---:|---|---:|---:|---:|
| 1 | reza yekta | 7 | 1 | 2 |
| 1 | reza yekta | 12 | 1 | 3 |
| 1 | reza yekta | 13 | 1 | 4 |
| 2 | shayan moradi | 14 | 2 | 4 |
| 2 | shayan moradi | 11 | 2 | 3 |
| 2 | shayan moradi | 8 | 2 | 2 |
| 2 | shayan moradi | 2 | 2 | 1 |
| 3 | mina mohammadi | 4 | 3 | 1 |
| 3 | mina mohammadi | 9 | 3 | 3 |
| 3 | mina mohammadi | 6 | 3 | 2 |
| 3 | mina mohammadi | 15 | 3 | 4 |
| 4 | reza asadi | 10 | 4 | 3 |
| 4 | reza asadi | 5 | 4 | 2 |
| 5 | davood ebrahimi | 3 | 5 | 1 |

چرا reza yekta سه بار آمده؟ چون با سه سطر StudentClasses مطابقت دارد. هر سطر خروجی نشان‌دهندهٔ یک ثبت‌نام است. این تکرار در خروجی گزارش طبیعی است و با تکرار ذخیره‌شدهٔ جلسهٔ قبل فرق دارد. دانشجوهای ۶ و ۷ هیچ سطر متناظری ندارند و JOIN فعلی آنها را وارد نتیجه نمی‌کند.

### مرحلهٔ دوم: افزودن اطلاعات کلاس

```sql
SELECT *
FROM dbo.Students AS s
JOIN dbo.StudentClasses AS sc ON s.Id = sc.StudentId
JOIN dbo.Classes AS cl ON sc.ClassId = cl.Id
ORDER BY s.Id;
```

خروجی قبلی را می‌توان از نظر ذهنی یک جدول موقت دید که حالا با Classes مرتبط می‌شود. سه ستون جدید Id، CourseId و TeacherId اضافه می‌شوند. در این داده‌ها همهٔ ClassIdها معتبرند، پس تعداد سطرها ۱۴ باقی می‌ماند و تعداد ستون‌ها ۱۲ می‌شود.

| sc.ClassId | cl.Id | cl.CourseId | cl.TeacherId |
|---:|---:|---:|---:|
| 2 | 2 | 1 | 3 |
| 3 | 3 | 2 | 4 |
| 4 | 4 | 1 | 2 |
| 1 | 1 | 4 | 2 |

این چهار نمونهٔ mapping برای تمام سطرهای مرحلهٔ قبل تکرار می‌شوند. هنوز نام درس نداریم.

برای اینکه دقیقاً ببینید چگونه تعداد سطرها ثابت مانده و اطلاعات تکمیل شده‌اند، نتیجهٔ دو مرحلهٔ دوم و سوم را کنار هم مرور کنید. ستون‌های هویتی و اطلاعات درس در این جدول آمده‌اند و مشخصات دانشجو مانند Mobile و Email همان مقادیر مرحلهٔ اول هستند.

| s.Id | sc.Id | ClassId | CourseId | TeacherId | c.Name | c.Unit |
|---:|---:|---:|---:|---:|---|---:|
| 1 | 7 | 2 | 1 | 3 | DS | 3 |
| 1 | 12 | 3 | 2 | 4 | OS | 3 |
| 1 | 13 | 4 | 1 | 2 | DS | 3 |
| 2 | 14 | 4 | 1 | 2 | DS | 3 |
| 2 | 11 | 3 | 2 | 4 | OS | 3 |
| 2 | 8 | 2 | 1 | 3 | DS | 3 |
| 2 | 2 | 1 | 4 | 2 | پایگاه داده | 3 |
| 3 | 4 | 1 | 4 | 2 | پایگاه داده | 3 |
| 3 | 9 | 3 | 2 | 4 | OS | 3 |
| 3 | 6 | 2 | 1 | 3 | DS | 3 |
| 3 | 15 | 4 | 1 | 2 | DS | 3 |
| 4 | 10 | 3 | 2 | 4 | OS | 3 |
| 4 | 5 | 2 | 1 | 3 | DS | 3 |
| 5 | 3 | 1 | 4 | 2 | پایگاه داده | 3 |

برای نمونه سطر sc.Id = 7 را دنبال کنید. StudentId برابر ۱ و ClassId برابر ۲ است. کلاس ۲ دارای CourseId برابر ۱ و TeacherId برابر ۳ است. در مرحلهٔ سوم CourseId 1 به درس DS سه‌واحدی تبدیل می‌شود.

### مرحلهٔ سوم: افزودن Courses

```sql
SELECT *
FROM dbo.Students AS s
JOIN dbo.StudentClasses AS sc ON s.Id = sc.StudentId
JOIN dbo.Classes AS cl ON sc.ClassId = cl.Id
JOIN dbo.Courses AS c ON cl.CourseId = c.Id
ORDER BY s.Id;
```

اکنون ۱۵ ستون داریم، با سه ستون Id، Name و Unit از Courses. در دادهٔ کلاس CourseId 1 معادل DS، CourseId 2 معادل OS و CourseId 4 معادل پایگاه داده است و هر سه درس ۳ واحد دارند. هر ۱۴ رابطه حالا نام درس دارد.

### مرحلهٔ چهارم: افزودن Teachers و انتخاب ستون‌ها

```sql
SELECT *
FROM dbo.Students AS s
JOIN dbo.StudentClasses AS sc ON s.Id = sc.StudentId
JOIN dbo.Classes AS cl ON sc.ClassId = cl.Id
JOIN dbo.Courses AS c ON cl.CourseId = c.Id
JOIN dbo.Teachers AS t ON cl.TeacherId = t.Id
ORDER BY s.Id;
```

با افزودن Teachers نام و مشخصات استاد را نیز داریم. برای گزارش خوانا می‌توان فقط ستون‌های مفید را انتخاب کرد:

```sql
SELECT s.Id, s.FirstName, s.LastName, c.Name,
       t.FirstName, t.LastName
FROM dbo.Students AS s
JOIN dbo.StudentClasses AS sc ON s.Id = sc.StudentId
JOIN dbo.Classes AS cl ON sc.ClassId = cl.Id
JOIN dbo.Courses AS c ON cl.CourseId = c.Id
JOIN dbo.Teachers AS t ON cl.TeacherId = t.Id
ORDER BY s.Id;
```

دو ستون FirstName و دو ستون LastName در عنوان نتیجه داریم. برای رفع ابهام:

```sql
SELECT s.Id AS StudentId,
       s.FirstName AS StudentFirstName,
       s.LastName AS StudentLastName,
       c.Name AS CourseName,
       t.FirstName AS TeacherFirstName,
       t.LastName AS TeacherLastName
FROM dbo.Students AS s
JOIN dbo.StudentClasses AS sc ON s.Id = sc.StudentId
JOIN dbo.Classes AS cl ON sc.ClassId = cl.Id
JOIN dbo.Courses AS c ON cl.CourseId = c.Id
JOIN dbo.Teachers AS t ON cl.TeacherId = t.Id
ORDER BY s.Id;
```

می‌توانیم نام و نام خانوادگی را با + و یک فاصله ترکیب کنیم:

```sql
SELECT s.Id,
       s.FirstName + ' ' + s.LastName AS StudentName,
       c.Name AS CourseName,
       t.FirstName + ' ' + t.LastName AS TeacherName
FROM dbo.Students AS s
JOIN dbo.StudentClasses AS sc ON s.Id = sc.StudentId
JOIN dbo.Classes AS cl ON sc.ClassId = cl.Id
JOIN dbo.Courses AS c ON cl.CourseId = c.Id
JOIN dbo.Teachers AS t ON cl.TeacherId = t.Id
ORDER BY s.Id;
```

| Id | StudentName | CourseName | TeacherName |
|---:|---|---|---|
| 1 | reza yekta | DS | amir amiri |
| 1 | reza yekta | OS | maziyar zare |
| 1 | reza yekta | DS | ahmad rezaei |
| 2 | shayan moradi | DS | ahmad rezaei |
| 2 | shayan moradi | OS | maziyar zare |
| 2 | shayan moradi | DS | amir amiri |
| 2 | shayan moradi | پایگاه داده | ahmad rezaei |
| 3 | mina mohammadi | پایگاه داده | ahmad rezaei |
| 3 | mina mohammadi | OS | maziyar zare |
| 3 | mina mohammadi | DS | amir amiri |
| 3 | mina mohammadi | DS | ahmad rezaei |
| 4 | reza asadi | OS | maziyar zare |
| 4 | reza asadi | DS | amir amiri |
| 5 | davood ebrahimi | پایگاه داده | ahmad rezaei |

۱۴ سطر. دقت کنید DS برای یک دانشجو می‌تواند با دو کلاس و دو استاد متفاوت دیده شود. در SQL Server اگر یکی از اجزای رشته در عملگر + برابر NULL باشد، نتیجه NULL می‌شود؛ این رفتار در مثال LEFT JOIN بعدی نیز دیده می‌شود.

## ۱۱. انواع JOIN

JOINهای قبلی در واقع INNER JOIN بودند. تفاوت انواع JOIN در رفتار با سطرهایی است که مطابقی در طرف مقابل ندارند.

| نوع | سطرهای دارای تطبیق | بدون تطبیق در چپ | بدون تطبیق در راست |
|---|---|---|---|
| INNER JOIN | ✓ | — | — |
| LEFT JOIN | ✓ | ✓ | — |
| RIGHT JOIN | ✓ | — | ✓ |
| FULL OUTER JOIN | ✓ | ✓ | ✓ |

### INNER JOIN

اگر شرط ON برقرار باشد ترکیب دو سطر تولید می‌شود. اگر یک سطر دارای چند تطبیق باشد، چند سطر در نتیجه داریم. اگر تطبیقی نباشد آن سطر در نتیجهٔ INNER JOIN نمی‌آید. JOIN و INNER JOIN معادل‌اند.

### LEFT JOIN

حالا سؤال تغییر می‌کند. می‌خواهیم همهٔ دانشجوها را ببینیم، حتی دانشجو بدون کلاس.

```sql
SELECT *
FROM dbo.Students AS s
LEFT JOIN dbo.StudentClasses AS sc ON s.Id = sc.StudentId
ORDER BY s.Id;
```

۱۴ سطر قبلی باقی می‌مانند و این دو سطر اضافه می‌شوند:

| s.Id | FirstName | LastName | Age | sc.Id | sc.StudentId | sc.ClassId |
|---:|---|---|---:|---|---|---|
| 6 | sina | torkaman | 32 | NULL | NULL | NULL |
| 7 | test | test | 29 | NULL | NULL | NULL |

از ۷ دانشجو، ۵ نفر حداقل یک کلاس دارند، مجموع تطبیق‌هایشان ۱۴ است و برای دو نفر بدون کلاس یک سطر با ستون‌های سمت راست NULL می‌گیریم. تعداد نتیجه ۱۶ سطر است. در LEFT JOIN تمام سطرهای ورودی سمت چپ حفظ می‌شوند، البته شرط‌های بعدی WHERE یا JOINهای بعدی می‌توانند آنها را فیلتر کنند.

```sql
SELECT s.Id,
       s.FirstName + ' ' + s.LastName AS StudentName,
       c.Name AS CourseName,
       t.FirstName + ' ' + t.LastName AS TeacherName
FROM dbo.Students AS s
LEFT JOIN dbo.StudentClasses AS sc ON s.Id = sc.StudentId
LEFT JOIN dbo.Classes AS cl ON sc.ClassId = cl.Id
LEFT JOIN dbo.Courses AS c ON cl.CourseId = c.Id
LEFT JOIN dbo.Teachers AS t ON cl.TeacherId = t.Id
ORDER BY s.Id;
```

خروجی همان ۱۴ سطر گزارش قبلی به همراه دو سطر زیر است:

| Id | StudentName | CourseName | TeacherName |
|---:|---|---|---|
| 6 | sina torkaman | NULL | NULL |
| 7 | test test | NULL | NULL |

همهٔ مراحل لازم را LEFT JOIN کردیم. اگر پس از اولین LEFT JOIN از INNER JOIN به Classes استفاده کنیم، دانشجوی بدون ثبت‌نام دوباره حذف می‌شود، چون ClassId او NULL است. برای پیدا کردن فقط دانشجوهای بدون کلاس:

```sql
SELECT s.Id, s.FirstName, s.LastName
FROM dbo.Students AS s
LEFT JOIN dbo.StudentClasses AS sc ON s.Id = sc.StudentId
WHERE sc.StudentId IS NULL;
```

نتیجه دانشجوهای ۶ و ۷ است. در اینجا NULL به معنی نبودن تطبیق است.

!!! tip "تفاوت شرط ON و WHERE در LEFT JOIN"
    اگر بخواهیم همهٔ دانشجوها را همراه ثبت‌نام احتمالی آنها در کلاس ۲ ببینیم، شرط کلاس را به ON اضافه می‌کنیم:

    ```sql
    SELECT s.Id, sc.ClassId
    FROM dbo.Students AS s
    LEFT JOIN dbo.StudentClasses AS sc
        ON s.Id = sc.StudentId AND sc.ClassId = 2;
    ```

    در این نتیجه همهٔ دانشجوها باقی می‌مانند، حتی کسانی که در کلاس ۲ نیستند. اگر همین شرط را به `WHERE sc.ClassId = 2` منتقل کنیم، فقط اعضای کلاس ۲ می‌مانند، چون سطر دارای NULL شرط WHERE را برآورده نمی‌کند.

### RIGHT JOIN

```sql
SELECT *
FROM dbo.StudentClasses AS sc
RIGHT JOIN dbo.Students AS s ON s.Id = sc.StudentId;
```

این بار Students سمت راست JOIN است. همهٔ دانشجوها حفظ می‌شوند و ۱۶ سطر داریم. ترتیب ستون‌ها این بار ابتدا Id، StudentId و ClassId از StudentClasses و سپس ستون‌های Students است. برای دو دانشجوی بدون کلاس سه ستون اول NULL می‌شوند.

| sc.Id | StudentId | ClassId | s.Id | FirstName | LastName |
|---:|---:|---:|---:|---|---|
| 7 | 1 | 2 | 1 | reza | yekta |
| 12 | 1 | 3 | 1 | reza | yekta |
| … | … | … | … | … | … |
| NULL | NULL | NULL | 6 | sina | torkaman |
| NULL | NULL | NULL | 7 | test | test |

با جابه‌جایی دو جدول می‌توان RIGHT JOIN را به LEFT JOIN معادل تبدیل کرد. در عمل اغلب LEFT JOIN خواناتر است چون جدول اصلی را ابتدا در FROM می‌آوریم. هر دو ابزار معتبرند و انتخاب به گزارش بستگی دارد.

### FULL OUTER JOIN

فرض کنید در مرحلهٔ دیگری از تمرین، کلاس چهارم هنوز استاد ندارد و استاد ۱ هیچ کلاس ندارد. می‌خواهیم هم همهٔ کلاس‌ها و هم همهٔ استادها را ببینیم.

```sql
SELECT *
FROM dbo.Classes AS cl
FULL OUTER JOIN dbo.Teachers AS t ON cl.TeacherId = t.Id;
```

| cl.Id | CourseId | TeacherId | t.Id | FirstName | LastName |
|---:|---:|---:|---:|---|---|
| 1 | 4 | 2 | 2 | ahmad | rezaei |
| 2 | 1 | 3 | 3 | amir | amiri |
| 3 | 2 | 4 | 4 | maziyar | zare |
| 4 | 1 | NULL | NULL | NULL | NULL |
| NULL | NULL | NULL | 1 | ali | ahmadi |

پنج سطر تولید شد. سه ارتباط واقعی داریم، یک کلاس بدون استاد و یک استاد بدون کلاس. FULL JOIN و FULL OUTER JOIN معادل‌اند. در این نمونه TeacherId کلاس ۴ با مرحلهٔ قبلی متفاوت است، چون دادهٔ کلاس در ادامهٔ تمرین تغییر کرده است. نتیجهٔ کوئری همیشه به دادهٔ فعلی وابسته است.

## ۱۲. GROUP BY؛ از جزئیات به گزارش خلاصه

پرسش جدید این است که هر کلاس چند دانشجو دارد. StudentClasses هر ثبت‌نام را جداگانه نگه می‌دارد. اول باید بپرسیم هر سطر خروجی گزارش قرار است نمایندهٔ چه چیزی باشد؟ پاسخ: یک کلاس.

```text
ClassId 1: [2, 3, 5]       → 3
ClassId 2: [1, 2, 3, 4]    → 4
ClassId 3: [1, 2, 3, 4]    → 4
ClassId 4: [1, 2, 3]       → 3
```

```sql
SELECT ClassId, COUNT(*)
FROM dbo.StudentClasses
GROUP BY ClassId;
```

| ClassId | (No column name) |
|---:|---:|
| 1 | 3 |
| 2 | 4 |
| 3 | 4 |
| 4 | 3 |

چهارده سطر ورودی به چهار گروه تبدیل شده است. GROUP BY ClassId یعنی سطرهای دارای ClassId برابر را در یک گروه قرار بده. COUNT(*) برای هر گروه مستقل اجرا می‌شود.

### چرا نمی‌توان هر ستونی را در SELECT آورد؟

```sql
-- Invalid query
SELECT ClassId, StudentId, COUNT(*)
FROM dbo.StudentClasses
GROUP BY ClassId;
```

برای کلاس ۱ سه StudentId مختلف داریم. سطر خروجی فقط یک کلاس است. SQL Server نمی‌داند از بین ۲، ۳ و ۵ کدام StudentId باید نمایش داده شود. پس این query خطا دارد. ستون ClassId در تمام اعضای گروه یکسان است و SELECT آن معنی دارد. COUNT نیز چند مقدار را به یک نتیجه تبدیل می‌کند.

قاعدهٔ این سطح: در SELECT از ستون‌های GROUP BY، توابع تجمیعی یا عبارت‌های مجاز ساخته‌شده از آنها استفاده کنید. هر ستون غیرتجمیعی که قرار است مستقیماً نمایش داده شود باید در GROUP BY قرار بگیرد.

### افزودن JOIN و MIN

```sql
SELECT sc.ClassId, COUNT(*) AS CountOfStudent
FROM dbo.StudentClasses AS sc
LEFT JOIN dbo.Students AS s ON sc.StudentId = s.Id
GROUP BY sc.ClassId;
```

نتیجه همان تعداد ۳، ۴، ۴ و ۳ است. این JOIN به ما امکان می‌دهد مشخصات دانشجو مانند Age را نیز در محاسبه استفاده کنیم.

```sql
SELECT sc.ClassId,
       COUNT(*) AS CountOfStudent,
       MIN(s.Age) AS MinAge
FROM dbo.StudentClasses AS sc
LEFT JOIN dbo.Students AS s ON sc.StudentId = s.Id
GROUP BY sc.ClassId;
```

| ClassId | CountOfStudent | MinAge |
|---:|---:|---:|
| 1 | 3 | 25 |
| 2 | 4 | 21 |
| 3 | 4 | 21 |
| 4 | 3 | 28 |

برای کلاس ۱ سن‌های ۲۸، ۳۲، ۲۵ داریم و MIN برابر ۲۵ است. می‌توان MAX و AVG را نیز به SELECT اضافه کرد. COUNT(*) اینجا تعداد سطرهای ثبت‌نام را می‌شمارد. اگر یک دانشجو بتواند تکراری در کلاس ثبت شود، شمارش سطر با شمارش افراد یکتا فرق می‌کند. برای جلوگیری از این وضعیت باید روی زوج StudentId و ClassId محدودیت یکتایی داشته باشیم.

### کلاس بدون دانشجو را نیز گزارش کنیم

```sql
SELECT cl.Id AS ClassId, COUNT(sc.StudentId) AS StudentCount
FROM dbo.Classes AS cl
LEFT JOIN dbo.StudentClasses AS sc ON cl.Id = sc.ClassId
GROUP BY cl.Id;
```

از Classes شروع کردیم تا کلاس خالی نیز باقی بماند. COUNT(sc.StudentId) برای کلاس خالی صفر می‌دهد. اگر COUNT(*) استفاده کنیم سطر ایجادشده توسط LEFT JOIN را نیز می‌شمارد و برای کلاس خالی نتیجهٔ اشتباه ۱ می‌شود.

### GROUP BY روی چند ستون

```sql
SELECT sc.ClassId, s.Age, COUNT(*) AS StudentCount
FROM dbo.StudentClasses AS sc
LEFT JOIN dbo.Students AS s ON sc.StudentId = s.Id
GROUP BY sc.ClassId, s.Age
ORDER BY sc.ClassId, s.Age;
```

این بار هر گروه یعنی یک ترکیب مشخص از ClassId و Age. مثلاً دانشجوهای ۲۰ سالهٔ کلاس ۱ با دانشجوهای ۲۰ سالهٔ کلاس ۲ دو گروه جدا هستند. در مرحله‌ای از تمرین سن‌ها تغییر کردند و گزارش زیر به دست آمد:

| ClassId | Age | StudentCount |
|---:|---:|---:|
| 1 | 19 | 1 |
| 1 | 20 | 2 |
| 2 | 19 | 1 |
| 2 | 20 | 3 |
| 3 | 19 | 1 |
| 3 | 20 | 3 |
| 4 | 20 | 3 |

۷ گروه داریم. کلاس ۱ شامل یک دانشجوی ۱۹ ساله و دو دانشجوی ۲۰ ساله است. جمع تعدادها ۱۴ باقی می‌ماند. این خروجی مربوط به دادهٔ سنی متفاوت از مثال MIN است؛ اگر query را روی سن‌های قبلی اجرا کنید گروه‌ها متفاوت خواهند بود.

## ۱۳. HAVING و تفاوت آن با WHERE

می‌خواهیم فقط کلاس‌هایی را ببینیم که حداقل چهار دانشجو دارند. قبل از گروه‌بندی نمی‌دانیم تعداد اعضای هر کلاس چند است. پس ابتدا GROUP BY و COUNT را انجام می‌دهیم و سپس با HAVING گروه‌ها را فیلتر می‌کنیم.

```sql
SELECT ClassId, COUNT(*) AS StudentCount
FROM dbo.StudentClasses
GROUP BY ClassId
HAVING COUNT(*) >= 4
ORDER BY ClassId;
```

| ClassId | StudentCount |
|---:|---:|
| 2 | 4 |
| 3 | 4 |

| ابزار | چه چیزی فیلتر می‌شود؟ | مثال |
|---|---|---|
| WHERE | سطرهای ورودی قبل از گروه‌بندی | Age >= 25 |
| HAVING | گروه‌های ساخته‌شده بعد از گروه‌بندی | COUNT(*) >= 4 |

می‌توان هر دو را در یک query داشت:

```sql
SELECT sc.ClassId, COUNT(*) AS StudentCount
FROM dbo.StudentClasses AS sc
JOIN dbo.Students AS s ON sc.StudentId = s.Id
WHERE s.Age >= 25
GROUP BY sc.ClassId
HAVING COUNT(*) >= 3
ORDER BY sc.ClassId;
```

اول فقط ثبت‌نام افراد حداقل ۲۵ ساله باقی می‌مانند. سپس برای هر کلاس تعداد همان افراد محاسبه می‌شود. در پایان کلاس‌هایی با حداقل سه نفر از این افراد نمایش داده می‌شوند.

```text
FROM / JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
```

این ترتیب منطقی پردازش است. به همین دلیل نمی‌توان از COUNT(*) در WHERE استفاده کرد و معمولاً Alias تعریف‌شده در SELECT را هم مستقیماً در HAVING نمی‌نویسیم. در ORDER BY می‌توان از Alias خروجی استفاده کرد.

## ۱۴. AdventureWorks؛ پایگاه دادهٔ تمرینی مایکروسافت

AdventureWorks یک دیتابیس نمونهٔ کسب‌وکار فرضی است که جدول‌های واقعی‌تری برای افراد، محصولات، فروش، کارمندان و موارد دیگر دارد. با آن می‌توانید JOIN، WHERE، GROUP BY و HAVING را روی تعداد سطر بیشتر تمرین کنید.

### دانلود نسخهٔ مناسب

برای SQL Server 2022 نسخهٔ کامل OLTP با نام AdventureWorks2022.bak را از صفحهٔ رسمی دانلود کنید. نسخهٔ LT مجموعهٔ محدودتری دارد و DW برای انبار داده طراحی شده است. شماره نسخهٔ SQL Server Engine را مبنا قرار دهید. SSMS یک برنامهٔ جداگانه با نسخهٔ مستقل است. می‌توانید نسخهٔ Engine را با `SELECT @@VERSION;` بررسی کنید.

- [راهنمای رسمی دانلود و Restore AdventureWorks](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver17&tabs=ssms)
- [دانلود مستقیم AdventureWorks2022.bak از مخزن رسمی Microsoft](https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2022.bak)

### Restore در SSMS متصل به SQL Server 2022

1. فایل .bak را دانلود کنید. این فایل backup است و مانند فایل SQL با New Query باز نمی‌شود.
2. فایل را به پوشه‌ای روی دستگاهی که SQL Server Engine در آن اجرا می‌شود منتقل کنید که حساب سرویس SQL Server اجازهٔ خواندن داشته باشد. نمونهٔ مسیر برای نصب پیش‌فرض SQL Server 2022، `C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup` است. در Named Instance مسیر متفاوت است.
3. SSMS را باز کنید و با Database Engine به instance موردنظر متصل شوید.
4. در Object Explorer روی Databases راست‌کلیک کنید و Restore Database را انتخاب کنید.
5. در قسمت Source گزینهٔ Device را انتخاب کنید و دکمهٔ ... کنار آن را بزنید.
6. در پنجرهٔ Select backup devices نوع File را انتخاب کرده و Add را بزنید. فایل AdventureWorks2022.bak را انتخاب کنید. OK بزنید تا به پنجرهٔ Restore برگردید.
7. در Destination نام AdventureWorks2022 را بررسی کنید. اگر از قبل دیتابیسی با این نام دارید، برای تمرین نام جدید انتخاب کنید.
8. در بخش Files مسیر Restore As را برای فایل داده .mdf و فایل log .ldf بررسی کنید. در صورت نیاز مسیرهای مجاز instance یا Relocate all files to folder را انتخاب کنید.
9. مطمئن شوید backup درست انتخاب شده و روی OK کلیک کنید. منتظر پیام موفقیت بمانید.
10. روی Databases راست‌کلیک و Refresh کنید. AdventureWorks2022 را باز کنید و Tables را ببینید.

اگر فایل در انتخاب‌گر دیده نمی‌شود بررسی کنید روی دستگاه سرور قرار گرفته و سرویس SQL Server اجازهٔ خواندن دارد. اگر خطای نسخه دریافت کردید، backup سازگار با نسخهٔ Engine را دانلود کنید. backup ساخته‌شده روی موتور جدیدتر معمولاً روی نسخهٔ قدیمی‌تر قابل Restore نیست.

### بررسی نصب

```sql
USE AdventureWorks2022;
SELECT TOP (10) * FROM Person.Person;
```

اگر نام دیگری انتخاب کردید، در USE همان نام را قرار دهید. باید سطرهای جدول Person.Person نمایش داده شوند.

### تمرین GROUP BY با AdventureWorks

```sql
SELECT PersonType, EmailPromotion, COUNT(*) AS PersonCount
FROM Person.Person
GROUP BY PersonType, EmailPromotion
ORDER BY PersonType, EmailPromotion;
```

| PersonType | EmailPromotion | PersonCount |
|---|---:|---:|
| EM | 0 | 153 |
| EM | 1 | 55 |
| EM | 2 | 65 |
| GC | 0 | 161 |
| GC | 1 | 79 |
| GC | 2 | 49 |
| IN | 0 | 10331 |
| IN | 1 | 4667 |
| IN | 2 | 3486 |
| SC | 0 | 416 |
| SC | 1 | 192 |
| SC | 2 | 145 |
| SP | 0 | 9 |
| SP | 1 | 6 |
| SP | 2 | 2 |
| VC | 0 | 88 |
| VC | 1 | 45 |
| VC | 2 | 23 |

۱۸ گروه در خروجی کلاس. PersonType دستهٔ فرد و EmailPromotion وضعیت ترجیح دریافت پیام تبلیغاتی است. هر سطر تعداد افراد با یک ترکیب مشخص را نشان می‌دهد. مثلاً ۱۵۳ نفر با PersonType برابر EM و EmailPromotion برابر ۰ داریم. نتایج ممکن است در نسخه یا دادهٔ تغییرکرده متفاوت باشد.

```sql
SELECT PersonType, EmailPromotion, COUNT(*) AS PersonCount
FROM Person.Person
GROUP BY PersonType, EmailPromotion
HAVING COUNT(*) >= 100
ORDER BY PersonType, EmailPromotion;
```

در این نسخه از گزارش، فقط گروه‌های دارای حداقل ۱۰۰ عضو نمایش داده می‌شوند.

## ۱۵. تمرین‌های عملی

### تمرین ۱: فیلتر دانشجو

نام و سن دانشجوهایی که نامشان با re شروع می‌شود و سنشان بیشتر از ۲۰ است را به ترتیب سن نزولی نمایش دهید.

??? answer "پاسخ"
    ```sql
    SELECT FirstName, Age
    FROM dbo.Students
    WHERE FirstName LIKE N're%' AND Age > 20
    ORDER BY Age DESC;
    ```

### تمرین ۲: گزارش همهٔ کلاس‌ها

شناسهٔ کلاس و نام استاد را نمایش دهید. اگر استاد مشخص نیست کلاس نیز باید در خروجی باشد.

??? answer "پاسخ"
    ```sql
    SELECT cl.Id AS ClassId,
           t.FirstName + ' ' + t.LastName AS TeacherName
    FROM dbo.Classes AS cl
    LEFT JOIN dbo.Teachers AS t ON cl.TeacherId = t.Id;
    ```

### تمرین ۳: تعداد کلاس‌های هر دانشجو

تمام دانشجوها حتی کسانی که کلاس ندارند را همراه تعداد ثبت‌نام‌هایشان نمایش دهید.

??? answer "پاسخ"
    ```sql
    SELECT s.Id, s.FirstName, COUNT(sc.ClassId) AS ClassCount
    FROM dbo.Students AS s
    LEFT JOIN dbo.StudentClasses AS sc ON s.Id = sc.StudentId
    GROUP BY s.Id, s.FirstName;
    ```

### تمرین ۴: AdventureWorks

تعداد افراد هر PersonType را پیدا کنید. سپس فقط دسته‌هایی که بیش از ۵۰۰ نفر دارند را نمایش دهید.

??? answer "پاسخ"
    ```sql
    SELECT PersonType, COUNT(*) AS PersonCount
    FROM Person.Person
    GROUP BY PersonType
    HAVING COUNT(*) > 500
    ORDER BY PersonCount DESC;
    ```

## جمع‌بندی

- Data Type و constraintها شکل و اعتبار داده را تعیین می‌کنند.
- PK هویت یکتای سطر است، Identity مقدار تولید می‌کند و FK وجود رابطهٔ معتبر را کنترل می‌کند.
- SELECT ستون‌ها را انتخاب می‌کند، WHERE سطرها را فیلتر می‌کند و ORDER BY ترتیب خروجی را تعیین می‌کند.
- JOIN مسیر ارتباط جدول‌ها را دنبال می‌کند. تعداد سطرهای نتیجه به تعداد تطبیق‌ها بستگی دارد.
- GROUP BY سطح گزارش را تعیین می‌کند و Aggregate Function هر گروه را خلاصه می‌کند.
- HAVING گروه‌های خلاصه‌شده را فیلتر می‌کند.

قبل از نوشتن هر query ابتدا مشخص کنید چه سطرهایی می‌خواهید، چه جدول‌هایی اطلاعات را دارند، هر سطر نتیجه چه مفهومی دارد و آیا افراد بدون تطبیق نیز باید دیده شوند.
