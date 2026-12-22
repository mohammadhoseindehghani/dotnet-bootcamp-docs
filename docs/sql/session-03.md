---
title: جلسهٔ سوم · ساخت پایگاه داده، انواع داده و اولین کوئری‌ها
---

# جلسهٔ سوم · ساخت پایگاه داده، انواع داده و اولین کوئری‌ها

<div class="lesson-intro">در این جلسه از شناخت نظری و نصب SQL Server به ساخت اولین Database و Table می‌رسیم. انواع داده و دلیل انتخاب آن‌ها، تغییر ساختار جدول، NULL، IDENTITY، Schema، دستورهای SELECT، FROM، WHERE و ORDER BY و ابزارهای مشاهدهٔ وضعیت موتور را به‌صورت عملی و با مثال‌های متعدد بررسی می‌کنیم.</div>

پیش‌نیاز این جلسه [مبانی طراحی رابطه‌ای](session-01.md) و [نصب و معماری داخلی SQL Server](session-02.md) است. مثال‌ها در SQL Server 2022 طراحی شده‌اند؛ تفاوت‌های مهم نسخه‌های دیگر را نیز خواهیم دید.

## ۱. مسیر یادگیری امروز

```text
CREATE DATABASE --> Files / Filegroups / Compatibility
       ↓
CREATE TABLE --> Data types / NULL / Constraints
       ↓
INSERT / ALTER TABLE / IDENTITY
       ↓
TrainingSalesDb --> FROM / Schema / SELECT
       ↓
WHERE --> Operators / LIKE / Logical conditions
       ↓
ORDER BY --> predictable result order
       ↓
System procedures / catalog views / DMV / DBCC
```

تا پایان جلسه قادر خواهی بود یک محیط پایگاه داده را از ابتدا بسازی، معادل مناسب نوع‌های دادهٔ C# را در SQL Server انتخاب کنی، داده را با ساختار صحیح وارد کنی و از یک جدول واقعی گزارش دلخواه خود را استخراج کنی.

## ۲. ساخت اولین پایگاه داده در SSMS

در SSMS به Database Engine آزمایشی خود متصل شو. در Object Explorer روی Databases راست‌کلیک و New Database را انتخاب کن. نام `PracticeSession03` را وارد کن. این نام در تمام مثال‌های ساخت جدول و تغییر ساختار جلسه استفاده می‌شود.

پنجرهٔ New Database معمولاً چند بخش اصلی دارد.

### General / Database Files

| ویژگی | مفهوم | نمونه |
|---|---|---|
| Database name | نام منطقی دیتابیس در Instance | PracticeSession03 |
| Owner | Login مالک دیتابیس | حساب مدیریتی تعیین‌شده |
| Logical Name | نام فایل از دید موتور SQL Server | PracticeSession03 |
| File Type | نوع فایل، Data یا Log | ROWS / LOG |
| Filegroup | گروه منطقی فایل داده | PRIMARY |
| Initial Size | فضای تخصیص اولیه | 16 MB |
| Autogrowth | مقدار افزایش خودکار هنگام نیاز | 64 MB |
| Maxsize | بیشترین اندازهٔ مجاز فایل با توجه به نوع و محدودیت دیسک | 512 MB |
| Path / File Name | محل و نام فایل فیزیکی | مسیر پیش‌فرض Instance |

نام Database و Logical Name و File Name سه مفهوم مستقل‌اند. برای مثال دیتابیس `StoreDb` ممکن است فایل منطقی `StoreData` داشته باشد و مسیر فیزیکی آن `D:\SQLData\StoreMain.mdf` باشد. `DBCC SHRINKFILE` و `ALTER DATABASE ... MODIFY FILE` با نام منطقی فایل کار می‌کنند. تغییر نام Database به خودی خود نام فایل فیزیکی را تغییر نمی‌دهد.

### Options

در Options مواردی مانند Collation، Recovery Model، Compatibility Level، Auto Close، Auto Shrink و Auto Update Statistics دیده می‌شوند. Collation قواعد مقایسه و مرتب‌سازی متن را تعیین می‌کند. Recovery Model بر رفتار Log و روش بازیابی اثر دارد. Auto Shrink معمولاً برای بار عادی غیرفعال است چون چرخهٔ کوچک شدن و رشد مجدد فایل هزینه‌های اضافی ایجاد می‌کند.

### Filegroups

در این بخش می‌توان گروه فایل جدید تعریف کرد. PRIMARY گروه اصلی داده است و فایل اصلی دیتابیس در آن قرار دارد. Log عضو هیچ Filegroupی نیست. برای مثال می‌توان یک Filegroup بنام `ArchiveFG` برای دادهٔ آرشیوی در نظر گرفت و بعد فایل داده به آن اضافه کرد. تعریف Filegroup خالی به معنی آماده بودن فضای نگهداری Table نیست؛ باید فایل مناسب در آن قرار گیرد.

با دکمهٔ Script در بالای بسیاری از پنجره‌های SSMS می‌توان پیش از اجرای عملیات، دستور T-SQL متناظر را در New Query Window مشاهده کرد. این روش برای یادگیری دستورات تولیدی ابزار گرافیکی بسیار مفید است. روی OK کلیک کن یا نسخهٔ اسکریپتی زیر را اجرا کن، یکی از این دو روش کافی است.

```sql
USE master;
GO
CREATE DATABASE PracticeSession03;
GO
USE PracticeSession03;
GO
SELECT DB_NAME() AS CurrentDatabase;
```

CREATE DATABASE خودش Data File و Log File را با مسیرهای پیش‌فرض Instance و تنظیمات مرتبط می‌سازد. اگر همین نام از قبل وجود داشته باشد، موتور خطا می‌دهد. برای اجرای ادامهٔ مثال‌ها می‌توانی از دیتابیس آزمایشی موجود استفاده کنی و ساخت دوباره را اجرا نکنی. بعد از ساخت، در Object Explorer روی Databases گزینهٔ Refresh را بزن.

## ۳. اسکریپت ساخت Database و مدیریت تکرار اجرا

### USE و GO

`USE master` زمینهٔ دیتابیس جاری همین Session را تغییر می‌دهد. `GO` جداکنندهٔ Batch در SSMS و sqlcmd است، نه یک دستور داخلی T-SQL. برای CREATE DATABASE معمولاً آن را در Batch مستقل قرار می‌دهیم. اگر CREATE DATABASE را از برنامهٔ C# با SqlCommand اجرا کنیم، متن دستورها را در فراخوانی‌های مناسب جدا می‌کنیم؛ فرستادن GO به موتور خطای Syntax ایجاد می‌کند.

### بررسی وجود یک Database

```sql
SELECT DB_ID(N'PracticeSession03') AS DatabaseId;
```

اگر دیتابیس موجود باشد و Metadata آن قابل مشاهده باشد شناسهٔ عددی آن برمی‌گردد؛ در صورت عدم وجود یا نبود قابلیت مشاهدهٔ مربوط ممکن است NULL دریافت کنیم. این موضوع در اسکریپت‌های قابل تکرار مهم است.

برای حذف عمدی یک دیتابیس تمرینی که دیگر نیاز نداریم، نسخه‌های قدیمی‌تر از SQL Server 2016 از الگوی زیر استفاده می‌کنند.

```sql
USE master;
GO
IF DB_ID(N'DisposablePractice03') IS NOT NULL
BEGIN
    DROP DATABASE DisposablePractice03;
END;
GO
```

از نسخهٔ 2016 به بعد دستور کوتاه‌تر وجود دارد.

```sql
DROP DATABASE IF EXISTS DisposablePractice03;
```

`IF EXISTS` (در این الگو Drop If Exists یا DIE) فقط خطای نبود شیء را در شرایط معمول مدیریت می‌کند. اگر Database موجود باشد، DROP داده و ساختار آن را حذف می‌کند. خطاهای مربوط به اتصال فعال، مجوز یا وضعیت دیتابیس همچنان ممکن‌اند. مثال‌های حذف را صرفاً روی دیتابیس موقتی که برای همین تمرین ساخته‌ای اجرا کن.

برای ساخت بدون حذف اطلاعات قبلی می‌توان نوشت:

```sql
USE master;
GO
IF DB_ID(N'PracticeSession03') IS NULL
    EXEC(N'CREATE DATABASE PracticeSession03;');
GO
```

در این نمونه CREATE DATABASE در Batch دینامیک خودش اجرا می‌شود و دیتابیس موجود را تغییر نمی‌دهد. اگر دیتابیس از قبل وجود دارد، قبل از اجرای دستورات بعدی مطمئن شو متعلق به همین تمرین است. اگر چند Session هم‌زمان در حال ساخت یک نام باشند، امکان Race Condition وجود دارد؛ تمرین حاضر برای اجرای تک‌کاربره در محیط توسعه است.

### SINGLE_USER و MULTI_USER

اگر کاربر یا برنامه هنوز به دیتابیس آزمایشی متصل باشد، حذف یا بعضی تغییرات ساختاری ممکن است با پیام database is currently in use مواجه شود. ابتدا اتصال‌های آزمایشی مربوط را پایان بده. الگوی مدیریتی زیر تنها برای شرایطی است که عمداً می‌خواهیم دسترسی انحصاری بگیریم.

```sql
-- Only for an isolated disposable database, when it exists:
-- USE master;
-- ALTER DATABASE DisposablePractice03 SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
-- ALTER DATABASE DisposablePractice03 SET MULTI_USER;
```

SINGLE_USER تعداد اتصال‌های کاربر را محدود می‌کند و ROLLBACK IMMEDIATE تراکنش‌های باز اتصال‌های دیگر را به عقب برمی‌گرداند. ممکن است قبل از ورود ما یک ابزار پس‌زمینه همان تک‌اتصال را بگیرد؛ بنابراین حتی این دستور نیز جایگزین هماهنگی مدیریتی نیست. اگر دیتابیس حذف نشده باید وضعیت دسترسی آن را طبق نیاز به MULTI_USER بازگردانیم.

---

## ۴. فایل‌های Database و Filegroup با مثال عملی

مطابق جلسهٔ دوم، Data File شامل صفحات داده، ایندکس و Metadata و Transaction Log شامل اطلاعات تغییر لازم برای تراکنش و بازیابی است.

| نوع | پسوند رایج | حداقل تعداد |
|---|---|---:|
| Primary Data File | .mdf | 1 |
| Secondary Data File | .ndf | 0 |
| Transaction Log File | .ldf | 1 |

حداکثر عمومی مجموع فایل‌های یک Database معمولی در SQL Server برابر 32767 است؛ این عدد برای هر نوع فایل جداگانه اضافه نمی‌شود. Data File اصلی دقیقاً یکی است، Secondary اختیاری و Log می‌تواند بیش از یکی باشد. حداکثر اندازهٔ عمومی فایل دادهٔ معمولی 16 TB و Log برابر 2 TB است؛ محدودیت Edition و Storage ممکن است کمتر باشد. [محدودیت‌های ظرفیت SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/maximum-capacity-specifications-for-sql-server)

### مشاهدهٔ فایل‌ها

```sql
USE PracticeSession03;
GO
SELECT * FROM sys.sysfiles;
GO
EXEC sys.sp_helpfile;
GO
SELECT name AS LogicalName, type_desc, physical_name,
       size * 8.0 / 1024 AS SizeMiB,
       max_size, growth, is_percent_growth
FROM sys.database_files;
```

sys.sysfiles نمای سازگاری قدیمی است. sp_helpfile رویهٔ سیستمی اطلاعات نام منطقی، FileId، مسیر، Filegroup، اندازه، حداکثر رشد و کاربرد فایل را نمایش می‌دهد. sys.database_files Catalog View امروزی مناسب برای ساخت گزارش قابل ترکیب است. `size` مقدار تخصیص یافته بر حسب واحد Page 8 KiB، `max_size` محدودیت بر حسب Page (با مقادیر خاصی مانند -1 برای رشد تا محدودیت نوع فایل/فضا) و `growth` مقدار رشد برحسب Page یا درصد با توجه به `is_percent_growth` است.

### CREATE DATABASE با چند فایل

این سناریو جدا از PracticeSession03 است. مسیر مثال فرضی است؛ پوشهٔ `C:\SQLLab` باید روی **کامپیوتر میزبان سرویس SQL Server** وجود داشته باشد و حساب سرویس مجوز ایجاد فایل در آن داشته باشد. اگر SQL Server روی سرور راه دور اجرا می‌شود، ساخت پوشه روی لپ‌تاپ Client به موتور کمکی نمی‌کند. قبل از اجرای مثال می‌توانی مسیرهای پیش‌فرض Instance را ببینی.

```sql
SELECT SERVERPROPERTY('InstanceDefaultDataPath') AS DefaultDataPath,
       SERVERPROPERTY('InstanceDefaultLogPath') AS DefaultLogPath;
```

```sql
USE master;
GO
CREATE DATABASE MultiFilePractice03
ON PRIMARY
(
    NAME = N'LabData1',
    FILENAME = N'C:\SQLLab\LabData1.mdf',
    SIZE = 16MB, MAXSIZE = 100MB, FILEGROWTH = 20MB
),
(
    NAME = N'LabData2',
    FILENAME = N'C:\SQLLab\LabData2.ndf',
    SIZE = 15MB, MAXSIZE = 100MB, FILEGROWTH = 20%
),
(
    NAME = N'LabData3',
    FILENAME = N'C:\SQLLab\LabData3.ndf',
    SIZE = 16MB, MAXSIZE = UNLIMITED, FILEGROWTH = 20MB
)
LOG ON
(
    NAME = N'LabLog1',
    FILENAME = N'C:\SQLLab\LabLog1.ldf',
    SIZE = 100MB, MAXSIZE = 100MB, FILEGROWTH = 20MB
),
(
    NAME = N'LabLog2',
    FILENAME = N'C:\SQLLab\LabLog2.ldf',
    SIZE = 50MB, MAXSIZE = 100MB, FILEGROWTH = 20MB
);
GO
```

SIZE اولیهٔ فایل اصلی نباید از اندازهٔ لازم model کوچک‌تر باشد؛ اگر model روی سیستم تو بزرگ‌تر تنظیم شده است مقدار مناسب را وارد کن. در دستور اصلی بدون پسوند اندازه، واحد پیش‌فرض MB است؛ در نگارش مثال واحد را صریح نوشته‌ایم.

| فایل | اندازه اولیه | سقف | رشد | توضیح |
|---|---:|---|---|---|
| LabData1 | 16 MB | 100 MB | 20 MB | رشد ثابت |
| LabData2 | 15 MB | 100 MB | 20% | ابتدا حدود 3 MB و با اندازهٔ جدید تغییر می‌کند |
| LabData3 | 16 MB | UNLIMITED | 20 MB | تا محدودیت فایل، Edition و دیسک |
| LabLog1 | 100 MB | 100 MB | 20 MB | همین حالا به سقف رسیده، امکان رشد اضافی ندارد |
| LabLog2 | 50 MB | 100 MB | 20 MB | دو رشد معمول 20 MB و رسیدن به حد نهایی طبق رفتار موتور |

این مثال برای مشاهدهٔ تنظیمات مختلف است. داشتن چند فایل Log معمولاً باعث افزایش سرعت Log نمی‌شود، زیرا Transaction Log به صورت منطقی ترتیبی استفاده می‌شود. در طراحی رایج یک فایل Log با ظرفیت کافی مناسب است و چند Log ممکن است برای مدیریت فضا در شرایط خاص مطرح شود. در Filegroup دارای چند Data File، موتور معمولاً تخصیص را متناسب با فضای آزاد فایل‌ها (Proportional Fill) انجام می‌دهد؛ تعداد فایل همراه با اندازه، Storage و بار کاری مهم است. [CREATE DATABASE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-sql-server-transact-sql)

### افزودن فایل بعد از ساخت

```sql
ALTER DATABASE MultiFilePractice03
ADD FILE
(
    NAME = N'LabData4',
    FILENAME = N'C:\SQLLab\LabData4.ndf',
    SIZE = 16MB, MAXSIZE = 200MB, FILEGROWTH = 20MB
) TO FILEGROUP [PRIMARY];
GO
ALTER DATABASE MultiFilePractice03
ADD LOG FILE
(
    NAME = N'LabLog3',
    FILENAME = N'C:\SQLLab\LabLog3.ldf',
    SIZE = 2MB, MAXSIZE = 30MB, FILEGROWTH = 15MB
);
GO
```

Data File جدید به PRIMARY تعلق دارد و Filegroup برای LOG FILE تعیین نمی‌شود. پسوند `.ndf` برای Secondary قرارداد رایج است؛ نوع واقعی فایل را تعریف موتور مشخص می‌کند. فایل‌های اضافه‌شده را با USE MultiFilePractice03 و sp_helpfile مشاهده کن.

### Filegroup مستقل

```sql
ALTER DATABASE MultiFilePractice03 ADD FILEGROUP ArchiveFG;
GO
ALTER DATABASE MultiFilePractice03
ADD FILE
(
    NAME = N'LabArchive',
    FILENAME = N'C:\SQLLab\LabArchive.ndf',
    SIZE = 32MB, FILEGROWTH = 64MB
) TO FILEGROUP ArchiveFG;
GO
USE MultiFilePractice03;
GO
CREATE TABLE dbo.ArchivedOrders
(
    OrderId int NOT NULL,
    ArchiveDate date NOT NULL
) ON ArchiveFG;
GO
```

ساخت Table روی Filegroup معنای قرارگیری ساختارهای مربوط به Storage در آن گروه را دارد. برای مثال، آرشیو جداگانه ممکن است در برنامهٔ پشتیبان‌گیری و مدیریت Storage کاربرد داشته باشد. حذف مستقیم فایل‌های MDF/NDF/LDF از File Explorer در زمان فعالیت SQL Server روش مدیریت فایل نیست؛ عملیات استاندارد SQL Server و بررسی وابستگی‌ها لازم است. [مدیریت فایل‌ها و Filegroupها](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-file-and-filegroup-options)

## ۵. Compatibility Level

Compatibility Level تنظیم سطح Database است که بر سازگاری برخی ویژگی‌های T-SQL، رفتار Cardinality Estimator و Query Optimizer اثر می‌گذارد. برای مثال ممکن است موتور SQL Server 2022 باشد ولی Database به دلیل انتقال از نسخهٔ قدیمی روی سطح 130 باقی مانده باشد. این دو عدد مستقل‌اند.

| نسل SQL Server | نسخه موتور | Compatibility پیش‌فرض نسل | سطح‌های پشتیبانی‌شده در آن نسل |
|---|---:|---:|---|
| 2000 | 8 | 80 | 80 |
| 2005 | 9 | 90 | 90, 80 |
| 2008 / R2 | 10 / 10.5 | 100 | 100, 90, 80 |
| 2012 | 11 | 110 | 110, 100, 90 |
| 2014 | 12 | 120 | 120, 110, 100 |
| 2016 | 13 | 130 | 130, 120, 110, 100 |
| 2017 | 14 | 140 | 140, 130, 120, 110, 100 |
| 2019 | 15 | 150 | 150, 140, 130, 120, 110, 100 |
| 2022 | 16 | 160 | 160, 150, 140, 130, 120, 110, 100 |
| 2025 | 17 | 170 | 170, 160, 150, 140, 130, 120, 110, 100 |

```sql
SELECT SERVERPROPERTY('ProductVersion') AS EngineVersion;
SELECT name, compatibility_level FROM sys.databases;
```

در SSMS از Properties دیتابیس > Options نیز می‌توان مقدار را دید. روی SQL Server 2022 و جدیدتر اگر بخواهیم سطح دیتابیس آزمایشی را صریحاً 160 کنیم:

```sql
ALTER DATABASE PracticeSession03 SET COMPATIBILITY_LEVEL = 160;
```

روی موتور SQL Server 2019، سطح 160 قابل انتخاب نیست و سطح 150 متناسب با نسل است. تغییر Level می‌تواند برخی برنامه‌های اجرا را نامعتبر کرده و موجب Compilation جدید و تغییر Performance شود. Level پایین‌تر شبیه‌سازی کامل یک موتور قدیمی نیست و تغییر آن به نسخهٔ فایل‌ها امکان Restore روی موتور قدیمی‌تر نمی‌دهد. بعضی قابلیت‌ها به نسخهٔ Engine و بعضی به سطح سازگاری وابسته‌اند. [Compatibility Level](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level)

---

## ۶. ساخت اولین TABLE در SSMS

بعد از انتخاب PracticeSession03، روی Tables راست‌کلیک و New > Table را انتخاب کن. Table Designer سه ناحیهٔ اصلی دارد.

- **تعریف ستون‌ها** در بخش بالای Designer: Column Name، Data Type، Allow Nulls.
- **Column Properties** در بخش پایین: طول، Precision، Scale، Default Value، Identity Specification، Collation و Computed Column Specification در صورت کاربرد.
- **Table Properties** در پنجرهٔ Properties (معمولاً F4): Schema، نام جدول، گزینه‌های عمومی ذخیره‌سازی و سایر مشخصات.

برای شروع دو ستون Code و Family را با نوع int و nvarchar(100) تعریف کن؛ Code را NOT NULL و Family را nullable انتخاب کن. جدول را با نام `UserTable` و Schema پیش‌فرض dbo ذخیره کن. در T-SQL همان ساختار چنین است.

```sql
USE PracticeSession03;
GO
CREATE TABLE dbo.UserTable
(
    Code int NOT NULL,
    Family nvarchar(100) NULL
);
GO
```

جدول تازه می‌تواند بدون رکورد باشد. SQL Server یک ساختار معتبر با نام مشخص و نوع ستون‌ها ایجاد می‌کند؛ NOT NULL در Code به تنهایی یکتایی را تضمین نمی‌کند. اگر Code از نظر کسب‌وکار شناسهٔ هر کاربر است، قید PRIMARY KEY یا UNIQUE مناسب را اضافه خواهیم کرد.

### شکل عمومی CREATE TABLE

```sql
CREATE TABLE dbo.Students
(
    StudentId int NOT NULL,
    StudentNo varchar(12) NOT NULL,
    FullName nvarchar(100) NOT NULL,
    BirthDate date NULL,
    Grade decimal(4,2) NULL,
    IsActive bit NOT NULL DEFAULT (1),
    CONSTRAINT PK_Students PRIMARY KEY (StudentId),
    CONSTRAINT UQ_Students_StudentNo UNIQUE (StudentNo),
    CONSTRAINT CK_Students_Grade CHECK (Grade BETWEEN 0 AND 20)
) ON [PRIMARY];
```

قبل از بسته شدن پرانتز تعریف ستون‌ها و Constraintهای سطح جدول با ویرگول از هم جدا می‌شوند. ON [PRIMARY] محل Filegroup مناسب برای این جدول را مشخص می‌کند. برخی ویژگی‌های CREATE TABLE از طریق WITH و گزینه‌های مرتبط Table یا Index تعریف می‌شوند؛ ترتیب و ترکیب دقیق این گزینه‌ها وابسته به نوع ساختار است.

### دیدن مشخصات جدول

```sql
EXEC sys.sp_help N'dbo.UserTable';
GO
SELECT TABLE_SCHEMA, TABLE_NAME, COLUMN_NAME, DATA_TYPE,
       CHARACTER_MAXIMUM_LENGTH, NUMERIC_PRECISION, NUMERIC_SCALE, IS_NULLABLE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = 'dbo' AND TABLE_NAME = 'UserTable'
ORDER BY ORDINAL_POSITION;
GO
```

sp_help چند Result Set از اطلاعات شیء شامل ستون‌ها، نوع داده، ایندکس و Constraints در صورت وجود می‌دهد. INFORMATION_SCHEMA.COLUMNS یک نمای استاندارد برای بخشی از Metadata است؛ برای جزئیات اختصاصی SQL Server مانند Identity می‌توان از sys.columns و sys.identity_columns نیز استفاده کرد. مشخص کردن Schema از اشتباه بین دو جدول هم‌نام جلوگیری می‌کند.

---

## ۷. Data Type چیست و چرا انتخاب آن مهم است؟

در C# متغیر int، decimal و string معنا، بازه و عملیات متفاوت دارند. در SQL Server هر ستون، پارامتر، متغیر یا Expression نیز نوع دارد. نوع داده تعیین می‌کند چه مقدارهایی قابل نگهداری هستند، موتور چگونه آن‌ها را ذخیره و مقایسه کند و چه نوع محاسباتی ممکن است انجام شود.

فرض کن کدپستی `00123` را با int ذخیره کنیم؛ عدد 123 باقی می‌ماند و صفر اولیه از دست می‌رود. اگر مبلغ فاکتور را float تعریف کنیم، نمایش تقریبی ممیز شناور می‌تواند بر محاسبات دقیق مالی اثر بگذارد. اگر تاریخ را رشته‌ای آزاد ذخیره کنیم، مقایسه و اعتبارسنجی تاریخی دشوار می‌شود. انتخاب نوع داده بخشی از تعریف دامنه و قواعد کسب‌وکار است.

### Bit و Byte

هر bit یک رقم دودویی 0 یا 1 است. هشت bit یک Byte را تشکیل می‌دهند. برای هشت بیت بدون علامت، ترکیب `11111111` برابر `2^7 + ... + 2^0 = 255` است. در مجموع 256 حالت از 0 تا 255 داریم. عدد `tinyint` در SQL Server همین دامنه را دارد.

| واحد | اندازه |
|---|---|
| 1 Byte | 8 bit |
| 1 KiB | 1024 Byte |
| 1 MiB | 1024 KiB |
| 1 GiB | 1024 MiB |
| 1 Data Page | 8 KiB یا 8192 Byte |
| 1 Extent | 8 Page یا 65536 Byte |

به عنوان تخمین ساده، اگر یک میلیون سطر یک ستون bigint داشته باشد، فضای خام آن ستون 8,000,000 Byte است و همین تعداد int برابر 4,000,000 Byte. تفاوت حدود 3.8 MiB است، پیش از سربار رکورد، صفحات، ایندکس‌ها و فشرده‌سازی. در جداول دارای صدها میلیون سطر این تصمیم اهمیت بیشتری پیدا می‌کند. البته کوچک‌ترین نوع باید ظرفیت رشد معتبر را نیز داشته باشد؛ Overflow در آینده می‌تواند مهاجرت پرهزینه‌ای ایجاد کند.

### خانواده‌های مهم Data Type

| گروه | مثال |
|---|---|
| Exact Numeric | bit، tinyint، smallint، int، bigint، decimal، numeric، money |
| Approximate Numeric | real، float |
| Character | char، varchar، nchar، nvarchar |
| Date and Time | date، time، datetime، datetime2، smalldatetime، datetimeoffset |
| Binary | binary، varbinary |
| Other | uniqueidentifier، xml، sql_variant، rowversion، spatial، hierarchyid |

در ادامه هر خانواده را با مثال واقعی مرور می‌کنیم. انواع `text`، `ntext` و `image` قدیمی و deprecated هستند؛ برای طراحی جدید از varchar(max)، nvarchar(max) و varbinary(max) استفاده می‌کنیم.

## ۸. انواع عددی دقیق (Exact Numeric)

عدد دقیق در محدوده و Scale قابل نمایش خود به صورت دقیق ذخیره می‌شود. این به معنی عدم گرد شدن هنگام تبدیل به Scale کوچک‌تر یا عدم Overflow نیست. نوع عددی باید ظرفیت مقادیر معتبر را داشته باشد.

| نوع | فضای خام | محدوده یا کاربرد |
|---|---:|---|
| bit | معمولاً تا 8 ستون bit در 1 Byte بسته‌بندی می‌شوند | 0، 1 و NULL در ستون nullable |
| tinyint | 1 Byte | 0 تا 255 |
| smallint | 2 Byte | -32768 تا 32767 |
| int | 4 Byte | -2147483648 تا 2147483647 |
| bigint | 8 Byte | -9223372036854775808 تا 9223372036854775807 |
| decimal(p,s) / numeric(p,s) | 5 تا 17 Byte | حداکثر 38 رقم Precision با Scale مشخص |
| smallmoney | 4 Byte | -214748.3648 تا 214748.3647، چهار رقم اعشار |
| money | 8 Byte | -922337203685477.5808 تا 922337203685477.5807، چهار رقم اعشار |

در bit، هر مقدار غیرصفر که به bit تبدیل شود 1 خواهد شد؛ مثلاً CAST(2 AS bit) برابر 1 است. اگر ورودی باید مشخصاً فقط 0 و 1 باشد، قبل از تبدیل یا در سطح طراحی ورودی آن را کنترل می‌کنیم. bit nullable می‌تواند حالت Unknown نیز داشته باشد.

### انتخاب عدد صحیح

- تعداد طبقات یک ساختمان ممکن است tinyint باشد اگر بازهٔ 0..255 معتبر است؛ برای طبقات زیرزمین به نوع علامت‌دار نیاز داریم.
- تعداد واحدهای درسی smallint یا tinyint همراه با CHECK مناسب است.
- شناسهٔ اغلب موجودیت‌های کوچک تا متوسط int رایج است.
- تعداد رخدادهای عظیم، شناسهٔ جدول Event بسیار بزرگ یا شمارندهٔ دارای رشد فوق‌العاده می‌تواند bigint باشد.

```sql
SELECT CAST(255 AS tinyint) AS MaxTinyint,
       CAST(-32768 AS smallint) AS MinSmallint,
       CAST(1 AS bit) AS IsActive;
-- Intentional overflow: run separately
-- SELECT CAST(256 AS tinyint);
```

اگر مقدار 256 را در tinyint وارد کنیم، تبدیل خطای Arithmetic overflow می‌دهد. باید نوع مناسب یا قاعدهٔ ورودی مشخص کنیم. تبدیل به int بعد از تقسیم یا ضرب نیز ممکن است دیر باشد؛ اگر محاسبه با Operandهای int سرریز شود، قبل از انجام آن باید حداقل یک Operand را به bigint یا decimal مناسب تبدیل کنیم.

### Precision و Scale در decimal/numeric

`decimal(p,s)` تعداد کل ارقام قابل ذخیره را با p و تعداد ارقام سمت راست ممیز را با s مشخص می‌کند. `numeric` در SQL Server مترادف decimal است. شرط `0 <= s <= p <= 38` برقرار است و p-s تعداد رقم‌های بخش صحیح است.

| نوع | بیشینهٔ مثبت | نمونه |
|---|---|---|
| decimal(5,2) | 999.99 | 123.45 |
| decimal(4,2) | 99.99 | 20.00 |
| decimal(10,0) | 9999999999 | 1234567890 |
| decimal(18,2) | 9999999999999999.99 | 1250000.50 |
| decimal(4,3) | 9.999 | 0.125 (تخفیف کسری) |

| Precision | فضای ذخیره‌سازی خام |
|---|---:|
| 1 تا 9 | 5 Byte |
| 10 تا 19 | 9 Byte |
| 20 تا 28 | 13 Byte |
| 29 تا 38 | 17 Byte |

```sql
SELECT CAST(123.456 AS decimal(5,2)) AS RoundedValue;
-- Expected: 123.46
-- SELECT CAST(1234.56 AS decimal(5,2)); -- overflow
```

Decimal(5,2) سه رقم صحیح دارد. 1234.56 در آن جا نمی‌شود. 123.456 به Scale=2 گرد می‌شود. قوانین Precision و Scale نتیجه در جمع، ضرب و تقسیم پیچیده‌ترند؛ برای نمونه ضرب دو decimal با precisionهای p1,p2 در حالت نظری p1+p2+1 و scale=s1+s2 دارد که در نهایت محدودیت 38 و قواعد کاهش Scale اعمال می‌شود. برای گزارش مالی نوع خروجی و شیوهٔ گرد کردن را متناسب با قرارداد کسب‌وکار تعیین کن.

### money و decimal در محاسبات مالی

money چهار رقم اعشار ثابت دارد. در طراحی جدید، decimal با Precision و Scale متناسب کنترل دقیق بیشتری بر بازه و محاسبات مالی به ما می‌دهد. مثلاً `decimal(18,2)` برای مبلغ فرضی با دو رقم اعشار و `decimal(9,6)` برای نرخ. انتخاب مقیاس مناسب به ارز و دقت قیمت یا نرخ نیاز دارد. مبلغ نهایی را در مرحلهٔ مشخص‌شده توسط قواعد مالی گرد می‌کنیم.

### تقسیم صحیح

```sql
SELECT 5 / 2 AS IntegerDivision,
       5.0 / 2 AS DecimalDivision,
       5 % 2 AS Remainder;
```

خروجی به ترتیب 2، مقدار اعشاری 2.5 و 1 است. وقتی هر دو Operand نوع صحیح دارند، بخش کسری نتیجه حذف می‌شود. برای درصد پیشرفت، `Completed * 100.0 / Total` رفتار اعشاری دارد. اگر Total صفر باشد خطا می‌دهد؛ `NULLIF(Total, 0)` در مخرج می‌تواند صفر را به NULL تبدیل کند، با تفسیر مناسب نبود نتیجه.

## ۹. انواع عددی تقریبی (Approximate Numeric)

برخی مقادیر حقیقی در نمایش دودویی دقیق قابل بیان نیستند. float و real با نمایش ممیز شناور دودویی ظرفیت نمایش بازهٔ بسیار بزرگ یا بسیار کوچک دارند و دقت محدودی نگه می‌دارند.

| نوع | فضای خام | دقت تقریبی |
|---|---:|---|
| real / float(24) | 4 Byte | حدود 7 رقم معنادار |
| float(n) با n از 1 تا 24 | 4 Byte | حدود 7 رقم |
| float(n) با n از 25 تا 53 | 8 Byte | حدود 15 رقم |

n در float تعداد بیت‌های Precision معنادار است و تعداد رقم‌های اعشار نیست. float بدون n در SQL Server معادل float(53) است. برای داده‌های سنسور، مدل آماری یا اندازه‌گیری علمی که تقریب پذیرفته است ممکن است مفید باشد.

```sql
DECLARE @x float = 0.1, @y float = 0.2, @z float = 0.3;
SELECT @x + @y AS FloatSum,
       CASE WHEN @x + @y = @z THEN 'Equal' ELSE 'Different' END AS FloatCheck,
       CAST(0.1 AS decimal(5,2)) + CAST(0.2 AS decimal(5,2)) AS DecimalSum;
```

نمایش Grid ممکن است 0.3 را برای FloatSum چاپ کند حتی اگر مقدار داخلی با @z به اندازه‌ای کوچک تفاوت داشته باشد. برای تأیید الگوریتم‌های علمی از مقایسه بر اساس تلورانس مناسب مسئله استفاده می‌کنیم؛ برای مبلغ فاکتور معمولاً decimal انتخاب مناسب‌تری است. برای نمونه اگر صدها محاسبهٔ تخفیف به مقدار نهایی مالی منتهی شود، گرد کردن کنترل‌شده و نوع دقیق اهمیت جدی دارد.

## ۱۰. نوع‌های کاراکتری، طول رشته و Unicode

### CHAR و VARCHAR

CHAR(n) نوع طول ثابت و VARCHAR(n) نوع طول متغیر است. n تعداد بایت مجاز در char/varchar است، نه لزوماً تعداد نویسه. در Collation تک‌بایتی برای متن ASCII هر حرف یک بایت دارد.

```sql
DECLARE @fixed char(15) = 'ABCDE';
DECLARE @variable varchar(15) = 'ABCDE';
SELECT @fixed AS FixedValue, LEN(@fixed) AS FixedLen,
       DATALENGTH(@fixed) AS FixedBytes,
       @variable AS VariableValue, LEN(@variable) AS VariableLen,
       DATALENGTH(@variable) AS VariableBytes;
```

| متغیر | LEN | DATALENGTH |
|---|---:|---:|
| char(15) | 5 | 15 |
| varchar(15) | 5 | 5 |

CHAR با فاصلهٔ انتهایی تا طول ثابت پر می‌شود. LEN فاصله‌های انتهایی را در طول معمول محاسبه نمی‌کند، ولی DATALENGTH تعداد بایت واقعی مقدار را گزارش می‌دهد. VARCHAR طول متغیر دارد و برای فضای واقعی رکورد سربار مدیریت فیلدهای متغیر نیز وجود دارد؛ جدول بالا فقط بایت مقدار را گزارش می‌کند. فشرده‌سازی فیزیکی داده ممکن است تفاوت‌های بیشتری ایجاد کند.

CHAR برای کد دارای طول ثابت مثل کشور `IR` در قالب دوحرفی مناسب است. VARCHAR برای کدهای با طول متفاوت ASCII مثل `INV-000123` مناسب است. PhoneNumber حتی اگر فقط رقم باشد، به علت صفر ابتدایی و علائم احتمالی با نوع متنی مدل بهتری دارد.

### Unicode و NVARCHAR

Unicode روشی برای تعریف مجموعهٔ گستردهٔ نویسه‌ها از زبان‌های مختلف است. در SQL Server نوع‌های nchar/nvarchar از نمایش Unicode استفاده می‌کنند؛ در Collationهای دارای Supplementary Character Support از UTF-16 استفاده می‌شود. n تعداد جفت‌بایت است و نویسه‌های معمول فارسی و انگلیسی غالباً دو بایت می‌گیرند، اما بعضی نویسه‌ها مانند Emoji می‌توانند دو Code Unit یعنی چهار بایت داشته باشند. NVARCHAR(10) به طور معمول تا 10 Code Unit می‌پذیرد.

```sql
SELECT N'سلام' AS PersianText,
       LEN(N'سلام') AS CharacterLength,
       DATALENGTH(N'سلام') AS ByteLength;
```

برای چهار حرف فارسی بدون نویسهٔ ترکیبی دیگر، LEN برابر 4 و DATALENGTH برابر 8 است. حرف پیشوند N قبل از تک‌نقل‌قول، literal را Unicode می‌کند. اگر بدون N بنویسیم، مقدار ابتدایی ممکن است هنگام تفسیر طبق Code Page یا Collation پیش‌فرض قابلیت نمایش همهٔ نویسه‌ها را نداشته باشد و قبل از رسیدن به nvarchar از بین برود.

از SQL Server 2019، Collationهای UTF-8 امکان ذخیرهٔ Unicode با char/varchar را نیز فراهم می‌کنند. در UTF-8 تعداد بایت به نویسه وابسته است (۱ تا ۴ بایت)، بنابراین برای VARCHAR(10) نمی‌توان همیشه ده حرف فارسی فرض کرد. در Collationهای سنتی هم ممکن است Code Page مشخصی بخشی از فارسی را پشتیبانی کند؛ برای آموزش و سازگاری گستردهٔ متن فارسی، nvarchar با literal N انتخاب روشنی است.

| نوع | n و محدوده | رفتار |
|---|---|---|
| char(n) | 1..8000 بایت | طول ثابت |
| varchar(n) | 1..8000 بایت | طول متغیر |
| varchar(max) | حداکثر حدود 2 GB بایت | متن بلند |
| nchar(n) | 1..4000 جفت‌بایت | طول ثابت Unicode |
| nvarchar(n) | 1..4000 جفت‌بایت | طول متغیر Unicode |
| nvarchar(max) | حداکثر حدود 2 GB بایت | متن بلند Unicode |
| text / ntext | نوع‌های قدیمی متن بلند | deprecated |

### طول کافی و جلوگیری از از دست رفتن داده

```sql
DECLARE @short nvarchar(5) = N'محمدرضا';
SELECT @short AS AssignedValue;
```

در انتساب متغیر ممکن است متن تا طول تعریف‌شده کوتاه شود. هنگام INSERT یا UPDATE ستون جدول، تجاوز از طول ستون با تنظیمات معمول خطای String or binary data would be truncated تولید می‌کند. این تفاوت دلیل اهمیت آزمون نوع عملیات است. استفادهٔ خودکار از nvarchar(max) برای تمام ستون‌ها نیز باعث بی‌توجهی به دامنه، محدودیت‌های ایندکس و هزینهٔ حافظه می‌شود. برای مثال نام کامل ممکن است nvarchar(150)، توضیحات بلند nvarchar(max) و کد کشور char(2) باشد.

در مثال ویرایش نام‌خانوادگی، نگهداری `N'حسین زاده گان'` در nvarchar(10) کافی نیست؛ فاصله‌ها نیز Code Unit محسوب می‌شوند. برای نام ایرانی nvarchar(100) یا مقدار متناسب با نیاز بهتر است. هنگام طراحی، نیم‌فاصله، فاصله، کلمات چندبخشی و متن‌های بین‌المللی را در نظر بگیر.

## ۱۱. نوع‌های تاریخ و زمان (Date and Time)

SQL Server تاریخ و زمان را بر اساس انواع داخلی نگه می‌دارد. انتخاب مناسب هم معنای اطلاعات را دقیق می‌کند و هم مقایسه و محاسبات تاریخ را امکان‌پذیر می‌سازد.

| نوع | بازه | دقت | اندازهٔ خام |
|---|---|---|---|
| date | 0001-01-01 تا 9999-12-31 | یک روز | 3 Byte |
| time(p) | 00:00:00 تا 23:59:59.9999999 | حداکثر 100ns | 3 تا 5 Byte |
| smalldatetime | 1900-01-01 تا 2079-06-06 | دقیقه | 4 Byte |
| datetime | 1753-01-01 تا 9999-12-31 | افزونه‌های حدود 3.33ms | 8 Byte |
| datetime2(p) | 0001-01-01 تا 9999-12-31 | حداکثر 100ns | 6 تا 8 Byte |
| datetimeoffset(p) | 0001-01-01 تا 9999-12-31 با Offset | حداکثر 100ns | 8 تا 10 Byte |

p در time، datetime2 و datetimeoffset تعداد رقم‌های جزء کسری ثانیه از 0 تا 7 است. در صورت عدم ذکر، مقدار پیش‌فرض معمولاً 7 است. datetime قدیمی، ثانیه‌های اعشاری را به الگوی زمان‌های قابل نمایش مانند .000، .003، .007 ثانیه گرد می‌کند. smalldatetime ثانیه را به دقیقهٔ مناسب گرد می‌کند.

### مثال تبدیل

```sql
SELECT CAST('20261222' AS date) AS BirthDay,
       CAST('14:30:45.1234567' AS time(3)) AS StartTime,
       CAST('2026-12-22T14:30:45.1234567' AS datetime2(7)) AS EventTime,
       CAST('2026-12-22T14:30:45+03:30' AS datetimeoffset(0)) AS EventWithOffset;
```

قالب تاریخ بدون جداکننده `yyyyMMdd` برای literalهای تاریخ در SQL Server متداول و قابل پیش‌بینی است. برای تاریخ به همراه زمان، ISO 8601 با T مناسب است. تاریخ مبهم مانند `'03/04/2026'` بسته به LANGUAGE یا DATEFORMAT ممکن است متفاوت تفسیر شود. در برنامهٔ C# بهتر است تاریخ را با پارامتر دارای نوع مناسب ارسال کنیم.

### انتخاب نوع بر اساس مسئله

- تاریخ تولد فرد: date کافی است؛ ساعت تولد اگر نیاز پروژه نباشد ذخیره نمی‌شود.
- ساعت شروع کلاس: time، در صورت جدا بودن تاریخ کلاس.
- زمان ثبت سفارش: datetime2 با دقت مناسب، اغلب بر مبنای UTC.
- رویداد با Offset ورودی: datetimeoffset برای حفظ خود Offset مفید است. Offset با نام منطقهٔ زمانی و قواعد تاریخچهٔ تغییر ساعت یکسان نیست.
- دادهٔ قدیمی: datetime ممکن است به دلیل سازگاری در جدول‌های موجود استفاده شده باشد؛ در دیتابیس نمونهٔ این جلسه OrderDate از datetime استفاده می‌کند.

```sql
SELECT GETDATE() AS ServerLocalDateTime,
       SYSDATETIME() AS ServerLocalDateTime2,
       SYSUTCDATETIME() AS UtcDateTime2,
       SYSDATETIMEOFFSET() AS LocalWithOffset;
```

نوع date در SQL Server تاریخ میلادی داخلی را نشان می‌دهد. اگر نمایش شمسی در برنامه نیاز است، می‌توانیم تبدیل و نمایش را در لایهٔ مناسب انجام دهیم و تاریخ واقعی را با نوع زمانی قابل محاسبه نگه داریم. ذخیرهٔ متن `1405/10/01` به عنوان جایگزین تاریخ اصلی می‌تواند برای مرتب‌سازی، محاسبه و مقایسهٔ زمانی مشکل ایجاد کند. اگر دادهٔ تقویم قراردادی مستقل نیاز است، آن را با معنای مشخص مدل می‌کنیم.

## ۱۲. سایر نوع‌ها و معادل‌های مفهومی در C#

| SQL Server | ارتباط معمول در .NET | کاربرد |
|---|---|---|
| bit | bool | وضعیت منطقی |
| tinyint | byte | عدد 0 تا 255 |
| smallint | short | عدد صحیح کوچک |
| int | int | عدد صحیح 32 بیتی |
| bigint | long | عدد صحیح 64 بیتی |
| decimal(p,s) / numeric | decimal | مبلغ و مقادیر دقیق، با توجه به ظرفیت متفاوت .NET decimal و SQL decimal(38,s) |
| real / float(24) | float | عدد تقریبی تک‌دقت |
| float(53) | double | عدد تقریبی دو‌دقت |
| char/varchar/nchar/nvarchar | string | متن |
| date | DateOnly یا DateTime با توجه به Provider | تاریخ |
| time | TimeOnly یا TimeSpan با توجه به Provider | زمان روز |
| datetime2 | DateTime | تاریخ و زمان |
| datetimeoffset | DateTimeOffset | زمان همراه Offset |
| uniqueidentifier | Guid | شناسهٔ 16 بایتی یکتا در طراحی مناسب |
| varbinary | byte[] | دادهٔ باینری |
| rowversion | byte[] | نشانهٔ نسخهٔ سطر برای سناریوهایی مثل optimistic concurrency |

rowversion یک مقدار باینری هشت‌بایتی خودکار است که تغییر سطر را در دامنهٔ Database منعکس می‌کند. timestamp نام قدیمی مشابه rowversion در SQL Server است و معنای تاریخ واقعی ندارد. uniqueidentifier را می‌توان با NEWID ایجاد کرد؛ کلید و یکتایی باید با قید نیز تضمین شود. xml، sql_variant و spatial هر کدام کاربرد و محدودیت خاص دارند.

برای شناخت نوع واقعی یک Expression می‌توان از `SQL_VARIANT_PROPERTY` در حالات پشتیبانی‌شده استفاده کرد.

```sql
SELECT SQL_VARIANT_PROPERTY(CAST(123.45 AS decimal(8,2)), 'BaseType') AS BaseType,
       SQL_VARIANT_PROPERTY(CAST(123.45 AS decimal(8,2)), 'Precision') AS PrecisionValue,
       SQL_VARIANT_PROPERTY(CAST(123.45 AS decimal(8,2)), 'Scale') AS ScaleValue;
```

نتیجه نشان می‌دهد نوع decimal، Precision=8 و Scale=2 است. این ابزار همراه DATALENGTH به ما کمک می‌کند برای Expressionهای ساده رفتار نوع را بسنجیم. [مرجع Data Types](https://learn.microsoft.com/en-us/sql/t-sql/data-types/data-types-transact-sql)

---

## ۱۳. INSERT و قواعد NULL / NOT NULL

پس از ساخته شدن UserTable، می‌توانیم چند رکورد اضافه کنیم.

```sql
USE PracticeSession03;
GO
INSERT INTO dbo.UserTable (Code, Family)
VALUES (1, N'طاهری'), (2, N'احمدی');
GO
SELECT Code, Family FROM dbo.UserTable ORDER BY Code;
```

فهرست ستون‌ها به ترتیبی که مقدارها در VALUES قرار گرفته‌اند مشخص می‌شود. در این مثال دو سطر درج می‌شوند. اگر ترتیب ستون‌ها در INSERT متفاوت باشد، باید ترتیب مقادیر نیز به همان صورت تغییر کند. برای نمونه `INSERT ... (Family, Code) VALUES (N'کریمی', 3)` درست است. ذکر فهرست ستون‌ها خوانایی و پایداری اسکریپت هنگام تغییر ساختار را افزایش می‌دهد.

### NULL چیست؟

NULL نشانهٔ فقدان یا نامعلوم بودن مقدار است. در جدول دانشجو، Grade=NULL می‌تواند به معنی ثبت‌نشدن نمره باشد. Grade=0 نمرهٔ واقعی است. در رشته، NULL با `N''` (رشتهٔ خالی) متفاوت است. در C# مفاهیم Nullable Type و nullable reference شبیه بخشی از این تفاوت‌اند؛ در SQL باید قواعد سه‌ارزشی مقایسه را نیز در نظر بگیریم.

```sql
CREATE TABLE dbo.RequiredUsers03
(
    Code int NOT NULL,
    Family nvarchar(100) NULL
);
INSERT INTO dbo.RequiredUsers03 (Code, Family)
VALUES (1, N'عباسی'), (2, N'حسینی'), (3, NULL);
```

رکورد سوم مجاز است چون Family nullable است. دستورهای زیر را به صورت جداگانه برای مشاهدهٔ خطا بررسی کن.

```sql
-- Invalid: a required column is omitted and has no default
-- INSERT INTO dbo.RequiredUsers03 (Family) VALUES (N'رضایی');
-- Invalid: mismatched column and value counts
-- INSERT INTO dbo.RequiredUsers03 (Family) VALUES (NULL, N'رضایی');
-- Invalid: NULL in the required Code column
-- INSERT INTO dbo.RequiredUsers03 (Code, Family) VALUES (NULL, N'رضایی');
```

خطای اول به NOT NULL بودن Code مربوط است. خطای دوم پیش از بررسی دامنه رخ می‌دهد چون تعداد ستون‌ها و مقدارها برابر نیست. خطای سوم مقدار NULL را برای ستون الزامی ارسال کرده است.

### مقدار پیش‌فرض DEFAULT

```sql
CREATE TABLE dbo.Tasks03
(
    TaskId int NOT NULL PRIMARY KEY,
    Title nvarchar(100) NOT NULL,
    IsDone bit NOT NULL DEFAULT (0),
    CompletedAt datetime2(0) NULL
);
INSERT INTO dbo.Tasks03 (TaskId, Title) VALUES (1, N'تمرین SQL');
INSERT INTO dbo.Tasks03 (TaskId, Title, IsDone)
VALUES (2, N'مرور جزوه', DEFAULT);
```

IsDone برای هر دو سطر صفر می‌شود. DEFAULT با حذف ستون از فهرست INSERT یا استفاده از DEFAULT اعمال می‌شود. ارسال صریح NULL برای ستون NOT NULL خطا می‌دهد. CompletedAt برای کار تکمیل‌نشده NULL است.

```sql
SELECT * FROM dbo.RequiredUsers03 WHERE Family IS NULL;
SELECT * FROM dbo.RequiredUsers03 WHERE Family IS NOT NULL;
```

عبارت Family = NULL در تنظیمات استاندارد SQL نتیجهٔ UNKNOWN می‌دهد. WHERE تنها سطرهایی را عبور می‌دهد که شرط TRUE است. برای یافتن مقدار فاقد اطلاعات از IS NULL استفاده می‌کنیم. این رفتار در شرط‌های NOT IN، NOT LIKE و OR نیز مهم خواهد بود.

## ۱۴. ALTER TABLE، تغییر ساختار جدول موجود

در طول عمر سیستم نیازهای نرم‌افزار تغییر می‌کند. ALTER TABLE برای افزودن ستون، تغییر نوع یا nullability، افزودن و حذف Constraints و سایر تغییرات ساختاری به کار می‌رود. این عملیات می‌تواند بسته به نوع تغییر، اندازهٔ داده، ایندکس و وابستگی‌ها به قفل Schema Modification، بازنویسی داده و زمان نیاز داشته باشد.

### تغییر VARCHAR به NVARCHAR

```sql
CREATE TABLE dbo.UsersLegacy03 (Family varchar(10) NULL);
INSERT INTO dbo.UsersLegacy03 (Family)
VALUES (N'عباسی'), (N'حسینی'), (N'رضایی');
SELECT Family, DATALENGTH(Family) AS StoredBytes FROM dbo.UsersLegacy03;
```

رفتار خروجی فارسی به Collation و Code Page ستون وابسته است. اگر برخی نویسه‌های فارسی در Code Page قابل نمایش نباشند، ممکن است به علامت سؤال یا نویسهٔ جایگزین تبدیل شوند. حتی با N در literal، در زمان تبدیل به varchar ستون محدودیت نوع مقصد وجود دارد. اگر از UTF-8 Collation استفاده شود، Unicode قابل ذخیره است ولی محدودیت n برحسب بایت مهم است. بنابراین بسته به Collation ممکن است حتی درج به دلیل طول بایت خطا بدهد؛ کافی است برای مشاهدهٔ تغییر ساختار از متن کوتاه‌تر یا ستون بزرگ‌تر استفاده کنیم.

```sql
ALTER TABLE dbo.UsersLegacy03 ALTER COLUMN Family nvarchar(10) NULL;
SELECT Family, DATALENGTH(Family) AS StoredBytes FROM dbo.UsersLegacy03;
```

تغییر نوع به nvarchar از این لحظه ظرفیت Unicode مناسب‌تر را فراهم می‌کند، ولی اگر نویسه‌ها در گذشته هنگام تبدیل از بین رفته باشند اصل آن‌ها به صورت خودکار بازیابی نمی‌شود. برای دادهٔ سه‌سطری تمرینی می‌توانیم داده را از منبع معتبر دوباره وارد کنیم.

```sql
-- Clears only the small demo table created above.
DELETE FROM dbo.UsersLegacy03;
INSERT INTO dbo.UsersLegacy03 (Family)
VALUES (N'عباسی'), (N'حسینی'), (N'رضایی');
ALTER TABLE dbo.UsersLegacy03 ADD City nvarchar(30) NULL;
INSERT INTO dbo.UsersLegacy03 (Family, City)
VALUES (N'عباسی', N'تهران'), (N'حسینی', N'مشهد'), (N'رضایی', N'شیراز');
SELECT Family, City FROM dbo.UsersLegacy03;
```

سطرهای قبلی در City مقدار NULL دارند، چون ستون جدید nullable است. سه سطر جدید نام و شهر دارند. حذف بدون WHERE تمام رکوردهای جدول هدف را حذف می‌کند. در سیستم واقعی به جای پاک‌کردن کورکورانه، باید منبع صحیح داده و سیاست اصلاح مشخص شود.

```sql
ALTER TABLE dbo.UsersLegacy03 ALTER COLUMN Family nvarchar(100) NULL;
INSERT INTO dbo.UsersLegacy03 (Family) VALUES (N'حسین زاده گان');
```

اگر nvarchar(10) باقی می‌ماند، طول نام از ظرفیت ستون بیشتر بود. همیشه پیش از کوچک کردن طول یا تبدیل نوع، وضعیت داده، مقدارهای نامعتبر و وابستگی Index/FK/Check را بررسی کن. TRY_CONVERT(int, TextColumn) می‌تواند سطرهایی را که تبدیل‌شان امکان‌پذیر نیست مشخص کند.

### تبدیل ستون nullable به NOT NULL

فرض کن اکنون برای تمام کاربران شهر اجباری است. ستون City دارای NULL است و نمی‌توان بدون تعیین تکلیف داده‌های موجود آن را NOT NULL کرد. ابتدا موارد بدون شهر را پیدا می‌کنیم.

```sql
SELECT Family FROM dbo.UsersLegacy03 WHERE City IS NULL;
```

در سناریوی تمرین فرض می‌کنیم منبع معتبر، شهر همهٔ این رکوردهای فاقد شهر را تهران مشخص کرده است. در سیستم واقعی باید مقدار درست هر رکورد تعیین شود.

```sql
UPDATE dbo.UsersLegacy03 SET City = N'تهران' WHERE City IS NULL;
ALTER TABLE dbo.UsersLegacy03 ALTER COLUMN City nvarchar(30) NOT NULL;
```

اگر همچنان NULL باقی مانده باشد، ALTER ناموفق خواهد بود. برای جدول دارای داده، افزودن مستقیم ستون NOT NULL بدون مقدار پیش‌فرض یا مسیر پرکردن داده اغلب ممکن نیست. یک راه ساده اضافه کردن ستون با DEFAULT معتبر است.

```sql
ALTER TABLE dbo.UsersLegacy03
ADD IsActive bit NOT NULL CONSTRAINT DF_UsersLegacy03_IsActive DEFAULT (1);
```

سطرهای موجود نیز مقدار منطقی 1 دریافت می‌کنند. اگر از نظر کسب‌وکار فعال بودن قبلی نامعلوم است، تعیین پیش‌فرض 1 ممکن است اشتباه باشد؛ در آن حالت ابتدا nullable، سپس Backfill معتبر و در پایان NOT NULL را در نظر می‌گیریم.

### افزودن و حذف ستون و Constraint

```sql
ALTER TABLE dbo.UsersLegacy03 ADD Country nvarchar(50) NULL;
GO
ALTER TABLE dbo.UsersLegacy03 DROP COLUMN Country;
GO
```

DROP COLUMN مقدارهای آن ستون را حذف می‌کند و اگر وابستگی وجود داشته باشد موتور اجازه نمی‌دهد تا ابتدا وابستگی رفع شود. برای حذف DEFAULT وابسته به ستون، باید نام Constraint را مشخص کنیم. با نام‌گذاری صریح مانند DF_UsersLegacy03_IsActive مدیریت بعدی آسان‌تر است.

UserTable ابتدا Code را فقط NOT NULL تعریف کرده بود. اگر هر Code باید یکتا باشد، قبل از افزودن PK بررسی می‌کنیم:

```sql
SELECT Code, COUNT(*) AS Occurrences
FROM dbo.UserTable GROUP BY Code HAVING COUNT(*) > 1;

ALTER TABLE dbo.UserTable
ADD CONSTRAINT PK_UserTable PRIMARY KEY (Code);
```

اگر نتیجهٔ کوئری نخست خالی است، روی دادهٔ فعلی کد تکراری وجود ندارد. در صورت تکراری بودن داده، افزودن قید خطا می‌دهد و باید دادهٔ ناسازگار با بررسی معنا اصلاح شود.

## ۱۵. IDENTITY Property، تولید خودکار شناسه

IDENTITY یک ویژگی ستون عددی است که SQL Server هنگام Insert مقدار آن را بر اساس Seed و Increment تولید می‌کند. در بسیاری از جدول‌های رابطه‌ای برای ساخت شناسهٔ مصنوعی (Surrogate Key) استفاده می‌شود.

```sql
CREATE TABLE dbo.IdentityUsers03
(
    Id int IDENTITY(1,1) NOT NULL,
    Family nvarchar(50) NOT NULL,
    CONSTRAINT PK_IdentityUsers03 PRIMARY KEY (Id)
);
INSERT INTO dbo.IdentityUsers03 (Family)
VALUES (N'عباسی'), (N'حسینی'), (N'رضایی');
SELECT Id, Family FROM dbo.IdentityUsers03 ORDER BY Id;
```

اگر جدول تازه ایجاد شده باشد، سه شناسهٔ معمول 1، 2، 3 خواهند بود.

| Id | Family |
|---:|---|
| 1 | عباسی |
| 2 | حسینی |
| 3 | رضایی |

Seed عدد آغاز و Increment گام تغییر است. برای `IDENTITY(100,5)` توالی اولیه 100، 105، 110 خواهد بود. Increment می‌تواند منفی نیز باشد، با توجه به دامنهٔ نوع و نیاز طراحی. هر جدول حداکثر یک ستون IDENTITY دارد. Identity ذاتاً شمارهٔ تولیدشده است و به تنهایی قید یکتایی نیست؛ PK یا UNIQUE را برای تضمین یکتایی تعریف کردیم.

```sql
ALTER TABLE dbo.IdentityUsers03
ADD Country nvarchar(50) NULL, City nvarchar(50) NULL;
GO
SELECT Id, Family, Country, City FROM dbo.IdentityUsers03 ORDER BY Id;
```

Country و City برای داده‌های قبلی NULL هستند و IDENTITY تغییری نمی‌کند.

### فاصله بین شناسه‌ها

اگر رکورد Id=2 حذف شود و رکورد جدید درج شود، موتور معمولاً شناسهٔ بعدی (مثلاً 4) را تولید می‌کند. Rollback یک INSERT، شکست درج پس از تخصیص Identity یا Restart با Identity Cache نیز می‌تواند Gap ایجاد کند. IDENTITY برای شمارهٔ بدون فاصلهٔ فاکتور یا نشان‌دادن تعداد رکوردها تضمین ندارد. برای ترتیب خروجی به ORDER BY نیاز داریم و برای شمارهٔ مالی قانونی باید فرایند شماره‌گذاری مخصوص با قواعد ثبت و ابطال طراحی شود.

### خواندن مقدار تولیدشده

```sql
INSERT INTO dbo.IdentityUsers03 (Family)
OUTPUT inserted.Id, inserted.Family
VALUES (N'کریمی');
```

OUTPUT شناسهٔ همان سطر درج‌شده را برمی‌گرداند. برای درج چند سطر نیز می‌تواند چند نتیجه بدهد. SCOPE_IDENTITY() آخرین Identity تولیدشده در Session و Scope جاری را برمی‌گرداند. @@IDENTITY آخرین Identity Session در Scopeهای مختلف از جمله بعضی Triggerها را می‌بیند و IDENT_CURRENT مقید به Session جاری نیست. برای برنامه‌هایی که باید Id سفارش ایجادشده را دریافت کنند، OUTPUT یا در حالت درج تک‌سطر SCOPE_IDENTITY در همان Scope مناسب است. `SELECT MAX(Id)` از جدول در محیط هم‌زمان نمی‌تواند تضمین کند رکورد متعلق به درخواست همین کاربر است.

### درج Identity صریح در مهاجرت داده

دیتابیس نمونهٔ فروش در اسکریپت اولیه شناسه‌های تاریخی سفارش‌ها و مشتریان را با دستور زیر حفظ می‌کند.

```sql
SET IDENTITY_INSERT dbo.IdentityUsers03 ON;
INSERT INTO dbo.IdentityUsers03 (Id, Family)
VALUES (100, N'کاربر آزمایشی');
SET IDENTITY_INSERT dbo.IdentityUsers03 OFF;
```

این گزینه به Session اجازه می‌دهد مقدار Identity را برای جدول مشخص به صورت صریح وارد کند؛ فقط یک جدول در هر Session می‌تواند هم‌زمان IDENTITY_INSERT ON داشته باشد. اگر مقدار دستی از Identity جاری بیشتر باشد، مقدار مبنا به آن به‌روزرسانی می‌شود و درج‌های بعدی طبق قواعد موتور از آن ادامه می‌یابند. Constraintهای PK و FK همچنان اعمال می‌شوند. در اسکریپت کامل داده، ON و OFF برای هر جدول رعایت شده‌اند.

DELETE رکورد را حذف می‌کند و شمارندهٔ Identity معمولاً به Seed بازنمی‌گردد. TRUNCATE TABLE تمام داده را با سازوکار مدیریت تخصیص حذف و شمارنده را به Seed بازمی‌گرداند (با رعایت محدودیت‌هایی مانند FK و امکان Rollback در تراکنش). DBCC CHECKIDENT ابزار بررسی و Reseed است و در جدول دارای داده می‌تواند باعث تولید مقادیر تکراری یا خطا شود. نمونهٔ مشاهدهٔ مقدار Identity:

```sql
DBCC CHECKIDENT ('dbo.IdentityUsers03', NORESEED);
```

اگر نوع int به انتهای دامنه برسد، افزایش بعدی Overflow می‌دهد. برای جدول بسیار پرتراکنش با شناسهٔ رشدکننده باید اندازهٔ کافی مانند bigint را پیش‌بینی کرد. [مرجع IDENTITY در CREATE TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql-identity-property)

---

## ۱۶. آماده کردن دیتابیس واقعی برای تمرین کوئری‌ها

از اینجا به بعد با **TrainingSalesDb** کار می‌کنیم. این دیتابیس نمونهٔ کامل داده‌های فروش، کارمندان، مشتریان، کالاها و سفارش‌هاست.

[دانلود اسکریپت کامل ساخت TrainingSalesDb.sql](../assets/downloads/sql/TrainingSalesDb.sql)

فایل یک بار برای ایجاد Database و وارد کردن داده‌ها اجرا می‌شود. هر سه نسخهٔ 2014، 2016 و 2019 اسکریپت دادهٔ اولیه، ساختار و رکوردهای یکسانی داشتند؛ نسخهٔ آموزشی یکپارچه از مسیر فایل پیش‌فرض Instance و تنظیمات پیش‌فرض Engine استفاده می‌کند و تنظیمات قدیمی غیرضروری را وارد نمی‌کند. این فایل برای SQL Server 2014 و جدیدتر با موتور و ابزار سازگار در نظر گرفته شده است؛ مثال‌های دارای DROP IF EXISTS و بعضی امکانات جدید نیازمند نسخهٔ 2016 به بعد هستند.

### روش اجرا در SSMS

1. فایل SQL بالا را دانلود و با File > Open > File در SSMS باز کن یا فایل را در محیط Query Editor بکش و رها کن.
2. اتصال Query Window را به Instance آزمایشی محلی کنترل کن.
3. از منوی Query > SQLCMD Mode را فعال کن. در ابتدای فایل، `:ON ERROR EXIT` وجود دارد که در این حالت باعث توقف ادامهٔ اجرای فایل هنگام خطای گزارش‌شده می‌شود.
4. F5 یا Execute را برای اجرای تمام فایل بزن و تا پایان عملیات منتظر بمان.
5. در Messages نتیجه را بررسی و در Object Explorer روی Databases گزینهٔ Refresh را انتخاب کن.
6. در پایان اسکریپت، نتیجهٔ فهرست جدول‌ها، Schema و RowCount نمایش داده می‌شود. اگر Database از قبل وجود داشته باشد، فایل با خطای مشخص متوقف می‌شود تا دادهٔ موجود حذف نشود.

روش جایگزین با sqlcmd در خط فرمان (نام سرور را مطابق Instance خود تغییر بده):

```powershell
sqlcmd -S localhost -E -b -i "TrainingSalesDb.sql"
```

فایل به مسیر از پیش تعیین‌شدهٔ درایو D یا E وابسته نیست. موتور فایل‌های Data و Log را در مسیرهای پیش‌فرض Instance می‌سازد. اگر مسیر خاص لازم است، در دستور CREATE DATABASE ابتدای فایل باید هر دو مسیر Data و Log را متناسب با میزبان و مجوز سرویس تعریف کنی. فایل ایجاد دیتابیس را در یک محیط تمرینی خالی اجرا کن. اگر هنگام وارد کردن داده خطا رخ دهد، تراکنش درج/تعریف اشیا برای سازگاری و توقف اجرا استفاده می‌شود؛ Database تازه ایجادشده ممکن است باقی بماند و قبل از تکرار باید وضعیت آن بررسی شود.

### ساختار داده‌ها

| جدول | Grain یا معنی هر سطر | تعداد رکورد اولیه |
|---|---|---:|
| dbo.Customers | یک مشتری | 91 |
| dbo.Employees | یک کارمند | 9 |
| dbo.Orders | یک سفارش | 830 |
| dbo.OrderDetails | یک قلم/کالا در یک سفارش | 2155 |
| dbo.Products | یک کالا | 77 |
| dbo.Suppliers | یک تأمین‌کننده | 29 |
| dbo.Digit | یک رقم | 10 |
| dbo.Digits | یک عدد کمکی برای تمرین | 500 |
| HR.Employees | نسخهٔ ساختاریافتهٔ کارمندان | 9 |
| Production.Products | نسخهٔ ساختاریافتهٔ کالاها | 77 |
| Production.Suppliers | نسخهٔ ساختاریافتهٔ تأمین‌کنندگان | 29 |
| Sales.Customers | مشتریان در Schema فروش | 91 |
| Sales.Orders | سفارش‌ها در Schema فروش | 830 |
| Sales.OrderDetails | اقلام سفارش در Schema فروش | 2155 |

در دیتابیس 14 جدول و 6892 دستور درج سطر وجود دارد. اشیای dbo برای تمرین‌های ساده و اشیای HR، Production و Sales برای تمرین‌های Schema، Constraint و Index در دسترس‌اند. جدول‌های مشابه دادهٔ مستقل دارند و تغییر در dbo.Orders به طور خودکار Sales.Orders را تغییر نمی‌دهد. Schema Stats و Type جدولی `dbo.Std_LessonsType` نیز برای تمرین‌های بعدی حفظ شده‌اند. User آزمایشی TrainingReader بدون Login با Default Schema برابر Sales در اسکریپت وجود دارد؛ این User یک حساب ورود عمومی نیست.

```sql
USE TrainingSalesDb;
GO
SELECT DB_NAME() AS CurrentDatabase;
SELECT COUNT(*) AS OrdersCount FROM dbo.Orders;
SELECT COUNT(*) AS OrderDetailsCount FROM dbo.OrderDetails;
SELECT COUNT(*) AS CustomersCount FROM dbo.Customers;
```

خروجی‌های مورد انتظار 830، 2155 و 91 است. اگر هنوز SQL Server را نصب نکرده‌ای، برای فهم مثال‌ها می‌توانی از جدول نمونهٔ کوچک در صفحات بعد استفاده کنی و بعداً دادهٔ کامل را راه‌اندازی کنی.

| ستون Orders | نوع در دادهٔ نمونه | معنی |
|---|---|---|
| OrderID | int، IDENTITY | شناسهٔ سفارش |
| CustomerID | int NULL | شناسهٔ مشتری (ممکن است نامعلوم باشد) |
| EmployeeID | int NOT NULL | کارمند ثبت‌کننده |
| OrderDate | datetime | تاریخ و زمان سفارش |
| ShipperID | int | شناسهٔ ارسال‌کننده |
| Freight | money | مبلغ مربوط به حمل |

OrderDetails شامل OrderID، ProductID، UnitPrice، Qty و Discount است. Discount از نوع numeric(4,3) و بر مبنای کسر نرخ مانند 0.1 برای 10% نگه داشته شده است. Employees نیز شامل FirstName، LastName، City، Region، State، Birthdate، Hiredate و سایر مشخصات است.

---

## ۱۷. دستور SELECT و FROM، اولین پرس‌وجو واقعی

SQL بیشتر اعلانی است؛ تعیین می‌کنیم چه خروجی می‌خواهیم. مطابق جلسهٔ دوم، SQL Server از ساختار منطقی Query و برنامهٔ فیزیکی اجرا برای به دست آوردن Result Set استفاده می‌کند.

```sql
USE TrainingSalesDb;
GO
SELECT OrderID, CustomerID, EmployeeID, OrderDate
FROM dbo.Orders;
```

FROM منبع سطرها را مشخص می‌کند و SELECT ستون‌های هر سطر را انتخاب می‌کند. اگر جدول 830 سطر داشته باشد و WHERE وجود نداشته باشد، برای هر سطر جدول یک سطر در نتیجه داریم. OrderID و CustomerID تنها بخشی از اطلاعات انتخاب‌شده هستند؛ همهٔ داده‌های جدول همچنان در جای خود موجودند.

شکل کلی کوئری SELECT، با بندهای اختیاری، می‌تواند چنین باشد.

```text
SELECT select_list [INTO new_table]
[FROM table_source]
[WHERE search_condition]
[GROUP BY group_by_expression]
[HAVING search_condition]
[ORDER BY order_expression [ASC | DESC]]
```

ترتیب نوشتن بندها با ترتیب منطقی پردازش (FROM، WHERE، GROUP BY، HAVING، SELECT، ORDER BY و جزئیات جلسهٔ دوم) تفاوت دارد. SELECT INTO نتیجه را در جدول تازه‌ای می‌سازد؛ در تمرین‌های انتخاب معمولی آن را نمی‌نویسیم. GROUP BY و HAVING برای گزارش‌های تجمیعی در جلسات مربوط عمیق‌تر بررسی خواهند شد.

### Alias یا نام مستعار منبع

```sql
SELECT o.OrderID, o.CustomerID
FROM dbo.Orders AS o;
```

`o` نام مستعار جدول در این Query است و فقط در همین Scope معنا دارد. وقتی Alias تعریف می‌کنیم، معمولاً باید ستون‌های مربوط را با Alias نام‌گذاری کنیم، مثلاً `o.OrderID`. در JOINها Alias باعث کاهش ابهام و تکرار نام جدول می‌شود. نام مستعار جدول، نام دائمی Table در Database را تغییر نمی‌دهد.

### نام‌های دارای فاصله و Delimited Identifier

SQL Server برای نام‌هایی که فاصله یا نویسه‌های خاص دارند از براکت استفاده می‌کند.

```sql
CREATE TABLE dbo.[Order Details Demo03] (Id int NOT NULL);
INSERT INTO dbo.[Order Details Demo03] (Id) VALUES (1);
SELECT Id FROM dbo.[Order Details Demo03];
```

اگر براکت را حذف کنیم، Parser چند Token مستقل می‌بیند. برای نام‌های رزروشده نیز Delimiter لازم می‌شود، اما انتخاب نام‌های واضح بدون فاصله مانند OrderDetails راحت‌تر است. در برخی تنظیم‌ها کوتیشن دوتایی نیز برای Identifier کار می‌کند و به QUOTED_IDENTIFIER وابسته است. `'...'` برای literal متنی است. `[Order Details]` در اسکریپت آموزشی اولیه فقط نمایانگر مثال نام دارای فاصله بود؛ ما برای عدم تداخل با نام‌های واقعی، Demo03 را استفاده می‌کنیم.

```sql
IF OBJECT_ID(N'dbo.[Order Details Demo03]', N'U') IS NOT NULL
    DROP TABLE dbo.[Order Details Demo03];
```

`OBJECT_ID` شناسهٔ Metadata شیء را برمی‌گرداند و نوع U بیانگر User Table است. معادل از سال 2016 به بعد `DROP TABLE IF EXISTS dbo.[Order Details Demo03];` است. این کار نمونهٔ ساخته‌شده را حذف می‌کند.

## ۱۸. Schema و فضای نام منطقی

Schema ظرف منطقی اشیا در یک Database است؛ برای مثال `Sales.Orders` و `dbo.Orders` دو نام شیء متفاوت هستند. Schema می‌تواند به مدیریت نام‌ها، مجوز گروهی و تفکیک حوزه‌های کاربردی کمک کند.

```text
Instance
   └── TrainingSalesDb
       ├── dbo.Orders
       ├── dbo.Employees
       ├── Sales.Orders
       ├── HR.Employees
       └── Production.Products
```

نام‌های یک‌بخشی `Orders`، دوبخشی `dbo.Orders`، سه‌بخشی `TrainingSalesDb.dbo.Orders` و در سناریوهای پشتیبانی‌شده چهاربخشی `LinkedServer.Database.Schema.Object` وجود دارند. شناسایی نام یک‌بخشی وابسته به Schema پیش‌فرض User و قواعد Name Resolution است. موتور معمولاً ابتدا Default Schema و سپس dbo را برای بسیاری از اشیای کاربری بررسی می‌کند. Schema کاربر را باید از DB User و Login نیز متمایز کرد.

```sql
SELECT SCHEMA_NAME() AS DefaultSchema;
SELECT schema_id, name, principal_id FROM sys.schemas ORDER BY name;
```

SCHEMA_NAME بدون آرگومان Schema پیش‌فرض زمینهٔ User را نشان می‌دهد. sys.schemas تمام Schemaهای قابل مشاهده و Principal مالک را برمی‌گرداند. `dbo` نام Schema متداول برای اشیای عمومی است.

### ایجاد دو جدول هم‌نام با Schema متفاوت

در TrainingSalesDb اجرا کن.

```sql
CREATE SCHEMA Demo03 AUTHORIZATION dbo;
GO
CREATE TABLE Demo03.Tbl1 (Id int NOT NULL);
GO
CREATE TABLE dbo.Tbl1 (Id int NOT NULL);
GO
INSERT INTO Demo03.Tbl1 (Id) VALUES (1),(2),(3),(4),(5);
INSERT INTO dbo.Tbl1 (Id) VALUES (100),(200),(300),(400),(500);
SELECT Id FROM Demo03.Tbl1 ORDER BY Id;
SELECT Id FROM dbo.Tbl1 ORDER BY Id;
```

هر دو Table نام Tbl1 دارند، اما هویت مستقل دارند. اگر فقط `SELECT * FROM Tbl1` بنویسیم، در context کاربر با Default Schema برابر dbo، جدول dbo.Tbl1 پیدا می‌شود. اگر تنها Demo03.Tbl1 وجود داشته باشد و Schema پیش‌فرض Demo03 نباشد، نام یک‌بخشی می‌تواند خطای Invalid object name بدهد.

```sql
SELECT TABLE_SCHEMA, TABLE_NAME, TABLE_TYPE
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_NAME = N'Tbl1';
```

دو سطر متفاوت Schema را مشاهده می‌کنیم. اگر بخواهیم Schema پیش‌فرض User تمرینی را مشاهده کنیم، می‌توانیم از `sys.database_principals` و ستون default_schema_name استفاده کنیم. `CREATE SCHEMA` معمولاً در Batch جدا اجرا می‌شود و AUTHORIZATION مالک را مشخص می‌کند.

پس از اتمام کار روی همان دو جدول آزمایشی، حذف صریح هر دو و سپس Schema خالی به این شکل است.

```sql
DROP TABLE IF EXISTS Demo03.Tbl1, dbo.Tbl1;
GO
DROP SCHEMA IF EXISTS Demo03;
GO
```

DROP SCHEMA در صورت وجود اشیای وابسته رد می‌شود. اگر جدول هم‌نام دیگری قبلاً در محیط ایجاد کرده‌ای، ابتدا مطمئن شو این دستور فقط اشیای Demo مورد نظر همین تمرین را هدف می‌گیرد. Filegroup و Schema نیز دو مفهوم مستقل‌اند؛ Schema سازمان‌دهی منطقی نام‌ها و Filegroup محل تخصیص ساختار ذخیره را مدیریت می‌کند.

## ۱۹. WHERE، فیلتر کردن سطرها

WHERE سطرهای دارای شرط TRUE را عبور می‌دهد. اگر شرط FALSE یا UNKNOWN باشد سطر در خروجی نمی‌آید. برای مشتری 71 از دیتابیس واقعی، چنین Query می‌نویسیم.

```sql
SELECT OrderID, CustomerID
FROM dbo.Orders
WHERE CustomerID = 71;
```

این دستور فقط سفارش‌های دارای CustomerID مساوی 71 را نشان می‌دهد. اگر CustomerID در یک سطر NULL باشد، مقایسه آن با 71 نتیجهٔ UNKNOWN دارد و سطر حذف می‌شود.

### عملگرهای مقایسه‌ای

| عملگر | معنی | مثال |
|---|---|---|
| = | مساوی | CustomerID = 71 |
| <> یا != | نامساوی | EmployeeID <> 3 |
| > | بزرگ‌تر | Freight > 100 |
| < | کوچک‌تر | Freight < 50 |
| >= | بزرگ‌تر یا مساوی | OrderDate >= '20160430' |
| <= | کوچک‌تر یا مساوی | Qty <= 5 |
| !> و !< | به ترتیب بزرگ‌تر نبودن و کوچک‌تر نبودن | ترجیح خوانایی <= و >= |

```sql
SELECT OrderID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE OrderDate >= '20160430';
```

تاریخ شامل خود 30 آوریل 2016 و تمام زمان‌های پس از آن است. به دلیل نوع datetime، برای گزارش همان یک روز بهتر است حد بالا را به صورت انحصاری استفاده کنیم.

```sql
SELECT OrderID, OrderDate FROM dbo.Orders
WHERE OrderDate >= '20160430' AND OrderDate < '20160501';
```

این بازه شامل تمام ساعت‌های روز 30 آوریل است. `OrderDate = '20160430'` فقط زمان دقیق نیمه‌شب را پیدا می‌کند. در شرط تاریخ استفاده از بازهٔ نیمه‌باز برای ستون دارای زمان دقیق‌تر است و معمولاً امکان استفادهٔ مناسب‌تر از Index روی OrderDate را نسبت به اعمال CAST بر تمام سطرها فراهم می‌کند.

### IN و NOT IN

```sql
SELECT OrderID, OrderDate FROM dbo.Orders
WHERE OrderID IN (10248, 10253, 10320);

SELECT OrderID, OrderDate FROM dbo.Orders
WHERE OrderID NOT IN (10248, 10253, 10320);
```

IN یعنی یکی از اعضای مجموعهٔ مشخص. برای فهرست ثابت غیر NULL معادل زنجیرهٔ OR روی مساوی است. NOT IN در فهرست بدون NULL و ستون غیر NULL سفارش‌های دارای شناسهٔ متفاوت از هر سه گزینه را برمی‌گرداند. OrderID در این مدل NOT NULL است.

نکتهٔ مهم، وجود NULL در فهرست است.

```sql
SELECT v.Id FROM (VALUES (1), (2), (3), (NULL)) AS v(Id)
WHERE v.Id IN (1, 2);

SELECT v.Id FROM (VALUES (1), (2), (3), (NULL)) AS v(Id)
WHERE v.Id NOT IN (1, 2, NULL);
```

کوئری اول 1 و 2, و کوئری دوم هیچ سطری ندارد. برای مقدار 3 نتیجهٔ دو مقایسه با 1 و 2 FALSE و مقایسه با NULL برابر UNKNOWN است. IN نتیجهٔ UNKNOWN و NOT آن نیز UNKNOWN می‌شود. در Subqueryهای عمیق‌تر، برای حذف تطبیق‌ها اغلب از NOT EXISTS با بررسی مشخص معنا استفاده می‌شود. اگر ستون nullable است، به صراحت دربارهٔ حفظ یا حذف NULL تصمیم بگیر.

### BETWEEN و NOT BETWEEN

```sql
SELECT OrderID, EmployeeID FROM dbo.Orders
WHERE EmployeeID BETWEEN 3 AND 7;

SELECT OrderID, EmployeeID FROM dbo.Orders
WHERE EmployeeID IN (3,4,5,6,7);
```

BETWEEN هر دو مرز را شامل می‌شود و معادل `EmployeeID >= 3 AND EmployeeID <= 7` است. این دو Query برای ستون عدد صحیح EmployeeID در این بازه معادل‌اند. برای مقدار اعشاری، مثلاً 3.5 در بازهٔ BETWEEN هست ولی در فهرست IN بالا نیست. `BETWEEN 7 AND 3` جای دو مرز را خودکار عوض نمی‌کند.

برای تاریخ‌هایی که ساعت دارند `BETWEEN '20160401' AND '20160430'` از ابتدای ماه تا نیمه‌شب روز 30 را پوشش می‌دهد. برای شامل شدن کل روز پایانی از بازهٔ نیمه‌باز `>= '20160401' AND < '20160501'` استفاده کن.

## ۲۰. LIKE و جست‌وجوی الگو در متن

LIKE مقایسهٔ سادهٔ الگوهای متنی است. Wildcardهای مفیدی برای جست‌وجوی متن دارد. نتیجه به Collation و نوع داده نیز وابسته است. برای مثال بزرگی/کوچکی حروف انگلیسی، Accent و ترتیب بازه‌ها طبق Collation تعیین می‌شود.

| Wildcard | معنی | نمونه |
|---|---|---|
| % | صفر تا چند نویسه | N'ت%' شروع با ت |
| _ | دقیقاً یک نویسه | N'س__' سه نویسه با س |
| [abc] | یک نویسه از مجموعه | N'[ابت]%' شروع با یکی از ا، ب یا ت |
| [a-f] | یک نویسه در بازه طبق Collation | '[A-F]%' |
| [^abc] | یک نویسه خارج از مجموعه | N'[^ت]%' اولین نویسه غیر از ت |

در دیتابیس واقعی می‌توان پرسید چه کارمندانی نام‌خانوادگی با ت شروع دارند.

```sql
SELECT FirstName, LastName FROM dbo.Employees
WHERE LastName LIKE N'ت%';

SELECT FirstName, LastName FROM dbo.Employees
WHERE LastName LIKE N'[^ت]%';

SELECT FirstName, LastName FROM dbo.Employees
WHERE LastName NOT LIKE N'ت%';
```

دو Query آخر در داده‌هایی که نام‌خانوادگی غیرخالی و غیر NULL باشد غالباً مجموعهٔ یکسانی تولید می‌کنند. تفاوت مهم این است که `[^ت]` نیاز به یک نویسهٔ اول دارد؛ رشتهٔ خالی ممکن است شرط NOT LIKE را برآورده کند ولی برای `[ ^...]` نویسه‌ای وجود ندارد. اگر LastName مقدار NULL داشته باشد، NOT LIKE نیز آن را به طور خودکار برنمی‌گرداند.

```sql
SELECT FirstName, LastName FROM dbo.Employees
WHERE LastName LIKE N'%ی';

SELECT FirstName, LastName FROM dbo.Employees
WHERE LastName LIKE N'[ا-پ]%';

SELECT FirstName, LastName FROM dbo.Employees
WHERE FirstName LIKE N'س__';
```

کوئری اول به حرف ی ختم می‌شود. کوئری دوم از بازهٔ Collation وابسته استفاده می‌کند؛ نتیجه لزوماً طبق تصور ترتیب الفبایی همهٔ محیط‌ها یکسان نیست. اگر دقیقاً چند حرف مشخص می‌خواهیم از مجموعهٔ صریح مانند `[ابپ]` استفاده کنیم. کوئری سوم نام با سه نویسه و شروع س را پیدا می‌کند؛ سارا چهار حرف است و قبول نمی‌شود، اما سحر سه حرف است و قبول می‌شود. Unicode Supplementary، ترکیب نویسه‌ها و مقایسهٔ فاصله‌های انتهایی ممکن است نیازمند ملاحظات بیشتری باشند؛ برای این مثال‌ها از نام‌های ساده استفاده می‌کنیم.

```sql
SELECT v.Name
FROM (VALUES (N'سحر'), (N'سارا'), (N'سینا'), (N'سام'), (N'علی')) AS v(Name)
WHERE v.Name LIKE N'س__';
```

در دادهٔ بالا سحر و سام سه حرفی‌اند. اگر الگو `N'س%'` باشد تمام نام‌هایی که با س شروع شده‌اند پیدا می‌شوند. اگر الگو `N'%ا%'` باشد همهٔ نام‌هایی که حداقل یک ا در هر جای نام دارند پیدا می‌شوند.

### جست‌وجوی خود % و _

فرض کن کد کالا دارای `_` یا `%` واقعی است، مثل `A_100` یا `Sale%`. می‌توان با براکت یا ESCAPE آن را literal کرد.

```sql
SELECT v.Code FROM (VALUES ('A_100'), ('AB100'), ('A%100')) AS v(Code)
WHERE v.Code LIKE 'A[_]%';

SELECT v.Code FROM (VALUES ('A_100'), ('AB100'), ('A%100')) AS v(Code)
WHERE v.Code LIKE 'A!%%' ESCAPE '!';
```

اولی A_100 و دومی A%100 را پیدا می‌کند. `!` در ESCAPE اعلام می‌کند نویسهٔ بعد از خود را literal در نظر بگیر. استفاده از الگوی `%text%` در ابتدا و انتهای رشته، جست‌وجوی معمول Index Seek روی ابتدای ستون را دشوار می‌کند. لازم است کارایی و نیاز واقعی را بسنجیم؛ جست‌وجوی پیشرفتهٔ محتوای طولانی می‌تواند به Full-Text Search مناسب وابسته باشد.

## ۲۱. عملگرهای منطقی AND، OR و NOT

AND برای برقرار بودن هر دو شرط، OR برای برقرار بودن حداقل یک شرط و NOT برای معکوس کردن وضعیت منطقی است. SQL سه حالت TRUE، FALSE و UNKNOWN را دارد. NOT UNKNOWN نیز UNKNOWN است.

| A | B | A AND B | A OR B |
|---|---|---|---|
| TRUE | TRUE | TRUE | TRUE |
| TRUE | FALSE | FALSE | TRUE |
| FALSE | FALSE | FALSE | FALSE |
| TRUE | UNKNOWN | UNKNOWN | TRUE |
| FALSE | UNKNOWN | FALSE | UNKNOWN |
| UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN |

WHERE فقط TRUE را قبول می‌کند. فرض کن سفارش‌های پس از یک تاریخ را می‌خواهیم که توسط کارمندان 1، 2 یا 3 ثبت شده‌اند.

```sql
SELECT OrderID, EmployeeID, OrderDate FROM dbo.Orders
WHERE OrderDate >= '20160430' AND EmployeeID IN (1,2,3);

SELECT OrderID, EmployeeID, OrderDate FROM dbo.Orders
WHERE OrderDate >= '20160430' OR EmployeeID IN (1,2,3);
```

در نسخهٔ OR هر سفارش جدید حتی اگر کارمند دیگری آن را ثبت کرده باشد می‌تواند وارد خروجی شود؛ همچنین سفارش قدیمی کارمند 1، 2 یا 3 نیز برگردانده می‌شود. OR معمولاً مجموعهٔ گسترده‌تری نسبت به AND ایجاد می‌کند. اگر شرط CustomerId=71 نیز لازم باشد باید صریحاً آن را در عبارت منطقی با پرانتز مناسب قرار دهیم.

### ALL، SOME، ANY و EXISTS در سطح آشنایی

این عملگرها به مقایسه یا بررسی مجموعهٔ نتایج یک Subquery مربوط‌اند. `> ALL (...)` یعنی بزرگ‌تر از تمام مقدارهای حاصل؛ `> ANY (...)` یا SOME یعنی بزرگ‌تر از دست‌کم یکی از مقدارها؛ `EXISTS (...)` بررسی می‌کند آیا Subquery حداقل یک سطر دارد. در مواجهه با نتیجهٔ خالی و NULL باید قواعد دقیق آن‌ها را در نظر گرفت.

```sql
SELECT CASE WHEN 10 > ALL (SELECT v.N FROM (VALUES (3),(5),(7)) AS v(N))
            THEN N'بزرگ‌تر از همه' ELSE N'شرط برقرار نیست' END AS Result;

SELECT CASE WHEN EXISTS (SELECT 1 FROM dbo.Orders WHERE CustomerID = 71)
            THEN N'سفارش دارد' ELSE N'سفارش ندارد' END AS Result;
```

کاربرد کامل Subqueryها در جلسات بعدی توضیح داده خواهد شد.

## ۲۲. عملگرهای حسابی و محاسبات مالی

| عملگر | معنی | نمونه |
|---|---|---|
| + | جمع عددی یا در شرایط رشته‌ای اتصال | 10 + 3 = 13 |
| - | تفریق یا علامت منفی | 10 - 3 = 7 |
| * | ضرب | 10 * 3 = 30 |
| / | تقسیم | 10 / 3 = 3 برای int |
| % | باقیماندهٔ تقسیم | 10 % 3 = 1 |

در dbo.OrderDetails محاسبهٔ قیمت کل بعد از تخفیف به شکل زیر است.

```sql
SELECT OrderID, ProductID, Qty, UnitPrice, Discount,
       Qty * UnitPrice AS GrossAmount,
       Qty * UnitPrice * Discount AS DiscountAmount,
       Qty * UnitPrice * (1 - Discount) AS NetAmount
FROM dbo.OrderDetails;
```

اگر Qty=3، UnitPrice=200 و Discount=0.10 باشد، مبلغ اولیه 600، مقدار تخفیف 60 و مبلغ نهایی 540 است. چون Discount کسر نرخ محسوب می‌شود، فرمول `(1 - Discount)` درست است. در دادهٔ کسب‌وکاری که DiscountPct=10 به معنی ده درصد است، باید آن را به کسر نرخ تبدیل کنیم، مثلاً `1 - DiscountPct / 100.0`. برای تعیین Precision مبلغ نهایی می‌توان CAST مناسب را در خروجی قرار داد؛ گردکردن در سطح قلم یا کل فاکتور باید طبق قاعدهٔ تجاری مشخص شود.

اگر مقدار یکی از Operandها NULL باشد، نتیجهٔ معمول محاسبه NULL می‌شود. در مثال دادهٔ فروش Discount NOT NULL است. در سیستم دیگری که تخفیف نامعلوم باشد، جایگزینی خودکار با صفر فقط وقتی درست است که قواعد کسب‌وکار NULL را معادل بدون تخفیف تعریف کنند.

## ۲۳. اولویت عملگرها و نقش پرانتز

| اولویت (از بالاتر به پایین‌تر) | عملگر |
|---:|---|
| 1 | ~ (Bitwise NOT) |
| 2 | *، /، % |
| 3 | +، -، جمع/اتصال و عملگرهای بیتی &، ^، \| |
| 4 | =، >، <، >=، <=، <>، !=، !>، !< |
| 5 | NOT |
| 6 | AND |
| 7 | ALL، ANY، BETWEEN، IN، LIKE، OR، SOME |
| 8 | = در عمل تخصیص مقدار |

پرانتز را برای تعیین گروه‌بندی صریح و افزایش خوانایی استفاده می‌کنیم. به عنوان نمونه:

```sql
SELECT 10 + 2 * 3 AS FirstValue, (10 + 2) * 3 AS SecondValue;
```

نتیجه 16 و 36 است. ضرب قبل از جمع انجام می‌شود مگر پرانتز گروه‌بندی متفاوتی تعیین کند. اولویت بیانگر معنای عبارت است و تضمینی برای ترتیب فیزیکی Evaluating همهٔ Predicateها در Plan نیست؛ به رفتار Short-circuit شبیه C# برای جلوگیری از خطای تقسیم بر صفر یا تبدیل نامعتبر تکیه نکنیم، مثلاً از `NULLIF` یا `TRY_CONVERT` مناسب استفاده کنیم.

### سناریوی دو گروه مشتری و کارمند

در دادهٔ واقعی می‌خواهیم سفارش مشتری 1 فقط توسط کارمندان فرد 1، 3 و 5 و سفارش مشتری 85 فقط توسط کارمندان زوج 2، 4 و 6 نمایش داده شود.

```sql
SELECT OrderID, CustomerID, EmployeeID, OrderDate FROM dbo.Orders
WHERE CustomerID = 1 AND EmployeeID IN (1,3,5)
   OR CustomerID = 85 AND EmployeeID IN (2,4,6);
```

از آنجا که AND اولویت بالاتر از OR دارد، معادل نگارش صریح زیر است.

```sql
SELECT OrderID, CustomerID, EmployeeID, OrderDate FROM dbo.Orders
WHERE (CustomerID = 1 AND EmployeeID IN (1,3,5))
   OR (CustomerID = 85 AND EmployeeID IN (2,4,6));
```

اما این دستور متفاوت است.

```sql
SELECT OrderID, CustomerID, EmployeeID, OrderDate FROM dbo.Orders
WHERE CustomerID IN (1,85)
  AND EmployeeID IN (1,2,3,4,5,6);
```

چرا؟ چون ارتباط اختصاصی هر مشتری با گروه کارمندان از بین رفته است. جدول زیر تفاوت را روی دادهٔ فرضی نشان می‌دهد.

| CustomerID | EmployeeID | شرط اول | شرط سوم |
|---:|---:|---|---|
| 1 | 1 | قبول | قبول |
| 1 | 2 | رد | قبول |
| 85 | 2 | قبول | قبول |
| 85 | 3 | رد | قبول |
| 99 | 2 | رد | رد |

بهترین تمرین برای شرط پیچیده، پیش از نوشتن SQL، ساخت چند مثال مرزی و جدول حقیقت کوچک است.

---

## ۲۴. SELECT، Expression و Alias خروجی

SELECT می‌تواند بدون FROM نیز Expressionهای مستقل را محاسبه کند. SQL Server در مثال زیر یک سطر از مقادیر ثابت برمی‌گرداند.

```sql
SELECT N'علی' AS StudentName;
SELECT 1 AS NumberValue, 5*4 AS ProductValue,
       'Test' AS ExampleText, N'علی' AS PersianName;
```

### انتخاب همهٔ ستون‌ها در برابر ستون‌های مورد نیاز

```sql
SELECT * FROM dbo.Orders;

SELECT OrderID, CustomerID, EmployeeID, OrderDate, ShipperID, Freight
FROM dbo.Orders;

SELECT OrderID, OrderDate FROM dbo.Orders;
```

ستاره برای اکتشاف سریع جدول سودمند است. در گزارش و کد برنامه، انتخاب صریح ستون‌ها قرارداد خروجی را مشخص می‌کند و از دریافت دادهٔ اضافی یا تغییر ناخواستهٔ خروجی پس از افزودن ستون جلوگیری می‌کند. بسته به ساختار Index، انتخاب ستون‌های کم‌تر ممکن است امکان استفاده از مسیر دسترسی پوشاننده مناسب‌تری ایجاد کند. در SSMS می‌توان پوشهٔ Columns یک Table را به Query Editor Drag & Drop کرد تا فهرست ستون‌های موجود درج شود.

### سه روش تعریف Column Alias

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear FROM dbo.Orders;
SELECT EmployeeID, OrderYear = YEAR(OrderDate) FROM dbo.Orders;
SELECT EmployeeID, YEAR(OrderDate) OrderYear FROM dbo.Orders;
```

هر سه در T-SQL خروجی معادل دارند. YEAR بخش سال تاریخ را به عدد استخراج می‌کند. استفادهٔ صریح از AS خوانایی را افزایش می‌دهد و از ابهام در متن جلوگیری می‌کند. Alias فقط نام ستون Result Set را تعیین می‌کند و ستون اصلی جدول را Rename نمی‌کند.

### خطای ظریف جا افتادن ویرگول

```sql
SELECT OrderID OrderDate FROM dbo.Orders;
```

این دستور از نظر Syntax معتبر است و موتور به جای دو ستون، OrderID را با Alias برابر OrderDate برمی‌گرداند. معادل `SELECT OrderID AS OrderDate` است. اگر واقعاً دو ستون را می‌خواهیم:

```sql
SELECT OrderID, OrderDate FROM dbo.Orders;
```

این نمونه به خصوص در گزارش‌هایی با ده‌ها ستون اهمیت دارد. با نام مستعار صریح AS و استفادهٔ مرتب از ویرگول می‌توان چنین خطایی را زودتر تشخیص داد. اگر نام خروجی فارسی یا دارای فاصله باشد می‌توان از براکت استفاده کرد، مثلاً `SELECT OrderID AS [شناسه سفارش]`.

### DISTINCT و انتخاب منحصربه‌فرد

```sql
SELECT DISTINCT City FROM dbo.Customers ORDER BY City;
```

اگر چند مشتری از تهران باشند، در خروجی DISTINCT روی City یک بار تهران دیده می‌شود. DISTINCT روی کل ترکیب ستون‌های SELECT اعمال می‌شود؛ `SELECT DISTINCT City, CustomerID` به ازای شناسه‌های متفاوت می‌تواند همچنان چند سطر تهران داشته باشد. اگر Join نامناسب باعث تکرار ناخواستهٔ گزارش شود، ابتدا باید Grain و ارتباط را بررسی کنیم و سپس دربارهٔ DISTINCT تصمیم بگیریم.

## ۲۵. ORDER BY، مرتب‌سازی نتیجهٔ کوئری

جدول رابطه‌ای ترتیب ذاتی نتیجه را تضمین نمی‌کند. حتی اگر مقادیر از طریق یک Clustered Index یا اجرای قبلی ظاهراً مرتب دیده شوند، برنامهٔ اجرا ممکن است در اجرای دیگر متفاوت باشد. برای تضمین ترتیب خروجی SELECT، ORDER BY را تعریف می‌کنیم.

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71;
```

دستور بالا ترتیب مشخصی درخواست نکرده است. افزودن ORDER BY:

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY EmployeeID ASC;
```

ASC پیش‌فرض ترتیب صعودی و DESC نزولی است. برای SQL Server در ترتیب صعودی، NULL معمولاً کمترین مقدار محسوب می‌شود و قبل از مقادیر غیر NULL می‌آید. در نزولی، NULL در انتها قرار می‌گیرد. برای جایگاه خاص NULL می‌توان Expression مرتب‌سازی مانند `CASE WHEN Region IS NULL THEN 1 ELSE 0 END` استفاده کرد.

### مرتب‌سازی با Alias

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY OrderYear DESC;
```

ORDER BY در مدل منطقی پس از SELECT است، بنابراین نام OrderYear در آن قابل دسترسی است. اگر چند سفارش در یک سال وجود داشته باشند، ترتیب داخلی همان سال تعیین نشده مگر معیار دیگری اضافه شود.

```sql
SELECT OrderID, EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY OrderYear DESC, EmployeeID ASC, OrderID ASC;
```

ابتدا سال نزولی، در سال‌های مساوی کارمند صعودی و در موارد مساوی شناسهٔ سفارش صعودی خواهد بود. در دادهٔ نمونه OrderID یکتا است و معیار تکمیلی ترتیب قابل پیش‌بینی می‌دهد.

### چند ستون در ORDER BY

```sql
SELECT EmployeeID, Region, City FROM dbo.Employees
ORDER BY Region ASC, City ASC;
```

مثلاً ابتدا کارکنان Region بر اساس Collation گروه مرتب می‌شوند و برای Region یکسان ترتیب City اعمال می‌گردد. به خاطر داشته باش `ORDER BY Region, City DESC` فقط City را نزولی می‌کند و Region همچنان ASC است.

### Ordinal position و مشکل تغییر SELECT

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY 2, 1;
```

عدد 2 به ستون دوم SELECT و عدد 1 به ستون اول اشاره می‌کند. اگر بعدها ستون تازه‌ای را در ابتدای SELECT اضافه کنیم، مفهوم مرتب‌سازی تغییر می‌کند. نگارش صریح `ORDER BY OrderYear, EmployeeID` برای نگهداری و بازبینی بهتر است.

### مرتب‌سازی بر اساس ستونی که در SELECT نیست

```sql
SELECT EmployeeID, FirstName, LastName, State
FROM dbo.Employees
ORDER BY City, EmployeeID;
```

SQL Server در SELECT معمولی اجازه می‌دهد بر اساس ستون منبع که در خروجی انتخاب نشده مرتب کنیم. اما با DISTINCT، ORDER BY باید محدودیت‌های مربوط به ستون‌های انتخاب‌شده را رعایت کند، زیرا یک سطر خروجی DISTINCT ممکن است چند مقدار متفاوت برای ستون حذف‌شده داشته باشد. در Set Operationها نیز قواعد نام و ترتیب خروجی متفاوت است.

| OrderId | EmployeeID | OrderYear |
|---:|---:|---:|
| 12 | 2 | 2024 |
| 10 | 1 | 2025 |
| 11 | 2 | 2025 |
| 13 | 2 | 2025 |

با `ORDER BY OrderYear DESC, EmployeeID ASC, OrderId ASC` خروجی OrderIdهای 10، 11، 13 و 12 خواهد بود. اگر فقط OrderYear را مشخص کنیم، ترتیب میان 10،11،13 ثابت تضمین نمی‌شود.

## ۲۶. System Stored Procedure، System View، DMV و DMF

در SQL Server دادهٔ کسب‌وکار تنها اطلاعات موجود نیست؛ موتور Metadata و اطلاعات وضعیت اجرا را نیز ارائه می‌کند. اشیای سیستمی برای مشاهده و مدیریت این اطلاعات طراحی شده‌اند.

| نوع | نمونه | هدف |
|---|---|---|
| System Stored Procedure | sys.sp_help، sys.sp_who، sys.sp_helpfile | اجرای عملیات یا گزارش اطلاعات مدیریتی |
| Catalog View | sys.tables، sys.schemas، sys.databases، sys.database_files | خواندن اطلاعات ساختار و Metadata |
| DMV (Dynamic Management View) | sys.dm_exec_requests | خواندن وضعیت یا آمار پویا دربارهٔ عملکرد موتور |
| DMF (Dynamic Management Function) | sys.dm_exec_sql_text | تابع جدولی یا Scalar مدیریتی که ورودی می‌پذیرد |
| DBCC | CHECKDB، CHECKIDENT، SHRINKFILE | دستورهای بررسی و مدیریت Database |

### sp_who و sp_who2

```sql
EXEC sys.sp_who;
GO
EXEC sp_who2;
GO
```

sp_who اطلاعاتی از Sessionها و فرایندها ارائه می‌کند. `sp_who2` رویهٔ قدیمی رایج برای دیدن اطلاعات بیشتری مانند CPUTime، DiskIO و وضعیت Block شدن است، اما API مستند و پایدار برای برنامه‌های جدید محسوب نمی‌شود. بسته به سطح مجوز، دامنهٔ سطرهای دیده‌شده محدود است. شناسهٔ SPID همان شناسهٔ Session است. ستون BlkBy در صورت وجود می‌تواند به Session عامل Block اشاره کند. وضعیت Sleeping معمولاً یعنی اتصال بیکار است، نه الزاماً قطع شده یا خطادار.

### مشاهدهٔ فایل‌های دیتابیس جاری

```sql
USE TrainingSalesDb;
GO
SELECT * FROM sys.database_files;
```

این Catalog View قبلاً در بخش ساخت دیتابیس بررسی شد. تغییر Current Database نتیجهٔ آن را نیز تغییر می‌دهد.

### sys.dm_exec_requests

```sql
SELECT session_id, request_id, status, command, database_id,
       cpu_time, total_elapsed_time, logical_reads,
       wait_type, blocking_session_id
FROM sys.dm_exec_requests;
```

DMV اطلاعات Requestهای فعال را گزارش می‌دهد. Session ممکن است Sleeping باشد و Request فعال نداشته باشد. cpu_time و total_elapsed_time برای مشاهدهٔ زمان و logical_reads برای خواندن صفحات مفیدند. wait_type وضعیت انتظار فعلی را در صورت وجود نشان می‌دهد. blocking_session_id در شرایط عادی شناسهٔ Session مسدودکننده یا مقادیر خاص مربوط به حالت‌های موتور است. دیدن یک Block کوتاه در سامانهٔ تراکنشی می‌تواند طبیعی باشد؛ تکرار و مدت انتظار، طراحی تراکنش و اثر واقعی را باید بررسی کرد.

### گرفتن متن SQL هر Request با DMF و CROSS APPLY

```sql
SELECT r.session_id, r.status, r.command,
       DB_NAME(r.database_id) AS DatabaseName,
       r.cpu_time, r.total_elapsed_time,
       txt.text AS BatchText
FROM sys.dm_exec_requests AS r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) AS txt;
```

`r.sql_handle` شناسهٔ متن Batch مربوط به Request است. sys.dm_exec_sql_text آن را به عنوان ورودی می‌گیرد و اطلاعات متن را به صورت جدولی برمی‌گرداند. CROSS APPLY برای هر سطر ورودی تابع مرتبط را فراخوانی منطقی می‌کند. اگر تابع برای سطری نتیجه نداشته باشد، CROSS APPLY آن سطر را کنار می‌گذارد؛ OUTER APPLY می‌تواند سطر بیرونی را همراه با NULLهای خروجی حفظ کند. متن ممکن است کل Batch باشد و statement_start_offset و statement_end_offset محدودهٔ دستور موجود را مشخص می‌کنند. متن کوئری و بعضی پارامترها اطلاعات حساس سامانه‌اند و مشاهدهٔ آن‌ها باید مطابق مجوز باشد.

در SQL Server 2022 به بعد مشاهدهٔ گستردهٔ Requestها و متن اجرایی به مجوز VIEW SERVER PERFORMANCE STATE وابسته است؛ در نسخه‌های قدیمی‌تر معمولاً VIEW SERVER STATE لازم است. کاربر محدود ممکن است فقط اطلاعات Session خودش یا دامنهٔ مجاز را ببیند. [sys.dm_exec_requests](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-exec-requests-transact-sql)

## ۲۷. DBCC CHECKDB و SHRINKFILE

DBCC مخفف Database Console Commands است. دسته‌های مختلف این دستورها برای عملیات بررسی جامعیت و نگهداری موتور استفاده می‌شوند.

### CHECKDB

```sql
DBCC CHECKDB (N'PracticeSession03') WITH NO_INFOMSGS;
```

CHECKDB جامعیت منطقی و فیزیکی بسیاری از ساختارهای دیتابیس را بررسی می‌کند و می‌تواند خطاهای مرتبط با صفحات، تخصیص، اشیا و کاتالوگ را گزارش کند. این دستور روی دیتابیس بزرگ می‌تواند CPU، I/O و tempdb نیاز داشته باشد. NO_INFOMSGS پیام‌های اطلاعاتی را کم می‌کند تا خطاهای مهم واضح‌تر باشند. اجرای موفق بدون خطا در همان لحظه شواهد سلامت ساختار است و جایگزین پشتیبان معتبر و بازیابی آزمایش‌شده نیست. در صورت گزارش خرابی، ابتدا علت، Backup و روش Restore مناسب را بررسی می‌کنیم؛ گزینه‌های Repair دارای پیامدهای مهم و گاهی از دست رفتن داده هستند.

### SHRINKFILE

فایل‌های Data و Log هنگام رشد فضای بیشتری دریافت می‌کنند. حذف سطرها ممکن است فضای داخلی را آزاد کند ولی اندازهٔ فایل روی دیسک ثابت بماند. DBCC SHRINKFILE تلاش می‌کند فایل مشخصی را تا اندازهٔ هدف بر حسب MB کوچک کند، در صورتی که وضعیت فضای داخلی و نوع فایل اجازه دهد.

```sql
USE PracticeSession03;
GO
SELECT name AS LogicalFileName, type_desc,
       size * 8.0 / 1024 AS CurrentSizeMiB
FROM sys.database_files;
GO
```

فرض کن یک Data File آزمایشی با نام منطقی PracticeSession03، بعد از رشد بزرگ‌تر شده و فضای استفاده‌نشده کافی دارد. نمونهٔ دستور مدیریتی:

```sql
-- Example only: use a verified logical file name and suitable target.
-- DBCC SHRINKFILE (N'PracticeSession03', 1024);
```

نام فایل منطقی را از خروجی sys.database_files بردار. مقدار 1024 یعنی اندازهٔ هدف 1024 MB، نه مقدار 1024 صفحه یا میزان فضای حذف‌شده. اگر فایل از قبل کوچک‌تر است، دستور به جهت بزرگ کردن فایل عمل نمی‌کند. رسیدن دقیق به اندازهٔ هدف تضمین نشده است، چون بخش‌های استفاده‌شده، تخصیص‌های پایدار و محدودیت‌های Log اثر دارند. برای Log، وضعیت VLFها، تراکنش‌های فعال، مدل Recovery و پشتیبان Log بر امکان آزاد شدن انتهای فایل تاثیر دارند. در Data File، جابه‌جایی Pageها می‌تواند Fragmentation ایجاد کند. در محیط عملیاتی Shrink مکرر جزء نگهداری عادی توصیه‌شده نیست. [DBCC SHRINKFILE](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-shrinkfile-transact-sql)

---

## ۲۸. تمرین‌های عملی و پاسخ‌های تشریحی

### تمرین ۱. ساخت Database

برای سامانهٔ مدرسه یک Database در مسیر پیش‌فرض Instance می‌خواهیم. ساده‌ترین راه چیست؟ چگونه وجودش را بررسی کنیم؟

```sql
CREATE DATABASE SchoolLab03;
GO
SELECT DB_ID(N'SchoolLab03') AS DatabaseId;
```

موتور فایل داده و Log را با تنظیمات و مسیرهای پیش‌فرض ایجاد می‌کند. اگر Database موجود است همان نمونهٔ آزمایشی را استفاده کن. نام ناموجود معمولاً DB_ID برابر NULL دارد. SQL Server برای ایجاد Database به مجوز لازم نیاز دارد.

### تمرین ۲. اختلاف Level و نسخه

Engine 2019 و Compatibility Level=130 داریم. آیا می‌توان 160 تنظیم کرد؟

**پاسخ:** 2019 تا سطح 150 را پشتیبانی می‌کند. 130 رفتار سازگاری سطح 2016 در حوزه‌های مربوط را حفظ می‌کند. برای 160 باید موتور پشتیبانی‌کننده مانند 2022 یا جدیدتر نصب باشد و اثر تغییر Level بررسی شود.

### تمرین ۳. انتخاب Data Type

برای کدپستی دارای صفر ابتدایی، نمره از 0 تا 20 با دو اعشار، تعداد سفارش با ظرفیت بالاتر از 2 میلیارد، تاریخ تولد و نام فارسی نوع تعیین کن.

**پاسخ:** کدپستی رشتهٔ مناسب قالب، Grade از نوع decimal(4,2) با CHECK، شمارنده bigint، BirthDate از نوع date و FullName از نوع nvarchar با طول کافی. Numeric بودن ظاهری کدپستی به معنای نیاز به محاسبات عددی نیست.

### تمرین ۴. Precision

آیا `decimal(6,2)` مقدار 12345.67 را می‌پذیرد؟

**پاسخ:** خیر. p-s چهار رقم صحیح است و بیشینه 9999.99 است؛ برای 12345.67 دست‌کم decimal(7,2) لازم است.

### تمرین ۵. CHAR و VARCHAR

برای `char(10)` و `varchar(10)` با مقدار ASCII `ABC`، LEN و DATALENGTH چیست؟

**پاسخ:** LEN هر دو 3 است. DATALENGTH در CHAR برابر 10 و در VARCHAR برابر 3 است. سربار کامل فیلد در Record علاوه بر این مقدار است.

### تمرین ۶. فارسی خراب شده

نام فارسی در varchar به علامت سؤال تبدیل شده است. ALTER به nvarchar کافی است؟

**پاسخ:** تبدیل نوع از این به بعد ذخیرهٔ مناسب‌تری می‌دهد ولی اطلاعات اصلی از دست‌رفته را بازیابی نمی‌کند. باید منبع اصلی نام را دریافت و مقدار درست را پس از تغییر نوع و با literal یا پارامتر Unicode وارد کنیم.

### تمرین ۷. ساخت جدول و Identity

برای کتابخانه یک جدول کتاب با Id خودکار، عنوان الزامی، قیمت غیرمنفی و تاریخ انتشار اختیاری طراحی کن.

```sql
CREATE TABLE dbo.Books03
(
    BookId int IDENTITY(1,1) NOT NULL PRIMARY KEY,
    Title nvarchar(200) NOT NULL,
    Price decimal(18,2) NOT NULL CHECK (Price >= 0),
    PublishedOn date NULL
);
INSERT INTO dbo.Books03 (Title, Price, PublishedOn)
OUTPUT inserted.BookId
VALUES (N'مبانی پایگاه داده', 150000, NULL);
```

Primary Key یکتایی و Identity تولید شناسه را بر عهده دارد. Price هم NOT NULL و هم CHECK دارد تا NULL یا منفی نباشد.

### تمرین ۸. افزودن ستون اجباری

جدول کتاب‌ها دارای داده است و اکنون CategoryId الزامی شده است. مسیر صحیح چیست؟

**پاسخ:** ابتدا CategoryId را nullable اضافه می‌کنیم، مقدار معتبر برای هر کتاب را از دادهٔ واقعی تعیین می‌کنیم، موارد NULL را می‌سنجیم و پس از اصلاح، ستون را NOT NULL و در صورت وجود جدول Categories، FK مناسب تعیین می‌کنیم. افزودن DEFAULT تنها در صورت داشتن مقدار پیش‌فرض معتبر از نظر معنا مناسب است.

### تمرین ۹. شکاف Identity

اگر ردیفی با ID=3 حذف شده باشد، آیا INSERT بعدی باید 3 تولید کند؟

**پاسخ:** خیر، شمارنده Identity معمولاً ادامه پیدا می‌کند. Rollback و دیگر شرایط نیز می‌توانند Gap ایجاد کنند؛ ID نشانهٔ تعداد رکوردها نیست.

### تمرین ۱۰. سفارش‌های سه مشتری

سفارش‌های مشتریان 1، 71 و 85 را از dbo.Orders نمایش بده.

```sql
SELECT OrderID, CustomerID, OrderDate FROM dbo.Orders
WHERE CustomerID IN (1, 71, 85)
ORDER BY CustomerID, OrderID;
```

IN شرط انتخاب و ORDER BY ترتیب خروجی را تعیین می‌کند.

### تمرین ۱۱. سفارش‌های یک ماه

تمام سفارش‌های ماه آوریل 2016 را بدون از دست دادن زمان‌های روز آخر بخوان.

```sql
SELECT OrderID, OrderDate FROM dbo.Orders
WHERE OrderDate >= '20160401' AND OrderDate < '20160501'
ORDER BY OrderDate, OrderID;
```

بازه نیمه‌باز پایان ماه را کامل پوشش می‌دهد. این الگو در datetime2 با دقت بالاتر نیز مناسب است.

### تمرین ۱۲. فیلتر نام‌ها

نام‌های دارای حداقل یک حرف ی و نام‌خانوادگی آغازشده با ت و پایان‌یافته با ی را پیدا کن.

```sql
SELECT FirstName, LastName FROM dbo.Employees
WHERE FirstName LIKE N'%ی%' AND LastName LIKE N'ت%ی';
```

% وسط الگو هر تعداد نویسه شامل صفر را قبول می‌کند. در دادهٔ واقعی ممکن است نتیجه خالی باشد اگر نامی مطابق هر دو شرط وجود نداشته باشد.

### تمرین ۱۳. منطق AND و OR

سفارش مشتری 1 یا سفارش مشتری 85 فقط زمانی که مبلغ حمل از 100 بالاتر است، نمایش داده شود. تعبیر این نیاز باید دقیق باشد: اگر شرط مبلغ برای هر دو مشتری است، چنین می‌نویسیم.

```sql
SELECT OrderID, CustomerID, Freight FROM dbo.Orders
WHERE CustomerID IN (1,85) AND Freight > 100;
```

اگر مبلغ فقط برای مشتری 85 شرط باشد، به صورت `WHERE CustomerID = 1 OR (CustomerID = 85 AND Freight > 100)` خواهد بود. تفاوت را با چند رکورد فرضی بررسی کن.

### تمرین ۱۴. محاسبهٔ مبلغ نهایی و تخفیف

اگر Qty=8، UnitPrice=50 و Discount=.25 باشد، مبلغ‌ها چیست؟

**پاسخ:** Gross=400، DiscountAmount=100 و Net=300 است. اگر نرخ به صورت 25 ذخیره شده بود، باید تقسیم بر 100 انجام می‌شد.

### تمرین ۱۵. Alias و خطای ویرگول

`SELECT OrderID OrderDate FROM dbo.Orders;` چند ستون دارد؟

**پاسخ:** یک ستون با مقدار OrderID و نام نمایشی OrderDate. برای دو ستون باید ویرگول قرار گیرد.

### تمرین ۱۶. مرتب‌سازی چندسطحی

سفارش‌های مشتری 71 را از جدیدترین تاریخ به قدیمی‌ترین مرتب کن و برای تاریخ برابر، شناسهٔ سفارش بزرگ‌تر ابتدا باشد.

```sql
SELECT OrderID, OrderDate, CustomerID FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY OrderDate DESC, OrderID DESC;
```

### تمرین ۱۷. Schema مستقل

دو Table با نام Products در Schema dbo و Production داریم. اگر `SELECT * FROM Products` بنویسیم کدام انتخاب می‌شود؟

**پاسخ:** به Default Schema User و قواعد Name Resolution بستگی دارد. برای نتیجهٔ روشن، نام دوبخشی `dbo.Products` یا `Production.Products` را بنویس.

### تمرین ۱۸. DMV و Session

چگونه می‌توان دستورهای در حال اجرا را دید؟

**پاسخ:** sys.dm_exec_requests وضعیت Requestها را نشان می‌دهد. با CROSS APPLY روی sys.dm_exec_sql_text(sql_handle) می‌توان متن Batch را نیز در صورت مجوز لازم دریافت کرد. sp_who برای مشاهدهٔ سطح دیگری از Sessionها مفید است.

### تمرین ۱۹. تشخیص سوءبرداشت از SHRINKFILE

یک Database دادهٔ فراوان حذف کرده ولی فایل آن هنوز 5GB است. آیا باید در هر شب آن را Shrink کنیم؟

**پاسخ:** فضای آزاد داخلی برای رشد بعدی قابل استفاده است. Shrink مکرر و رشد مجدد می‌تواند هزینهٔ نگهداری و I/O را افزایش دهد. باید مصرف واقعی فضا، رشد آینده و علت نیاز به بازگرداندن فضای دیسک را بررسی کرد.

## ۲۹. چک‌لیست پایانی

- می‌توانم Database را از طریق SSMS یا T-SQL ایجاد و فایل‌ها و Filegroupهای آن را مشاهده کنم.
- تفاوت Initial Size، Maxsize، Autogrowth، Logical Name و Physical Path را می‌دانم.
- Compatibility Level را از نسخهٔ موتور تشخیص می‌دهم.
- برای عدد، متن فارسی، تاریخ، مبلغ و شناسه نوع صحیح انتخاب می‌کنم و تفاوت LEN و DATALENGTH را می‌فهمم.
- می‌توانم CREATE TABLE، INSERT، ALTER TABLE و NOT NULL را با مثال اجرا کنم.
- می‌دانم IDENTITY چگونه مقدار تولید می‌کند و چرا برای تضمین یکتایی به قید نیاز داریم.
- دیتابیس TrainingSalesDb را آماده می‌کنم و جدول‌های آن را می‌شناسم.
- از FROM، SELECT، WHERE، LIKE، IN، BETWEEN، عملگرهای حسابی و منطقی و ORDER BY استفاده می‌کنم.
- می‌توانم Alias و Schema را در Query تشخیص دهم و ترتیب نتیجه را مشخص کنم.
- تفاوت System Procedure، Catalog View، DMV، DMF و DBCC را در سطح مقدماتی درک می‌کنم.

## منابع رسمی برای مطالعهٔ تکمیلی

- [CREATE DATABASE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-sql-server-transact-sql)
- [Compatibility Level](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level)
- [Data Types](https://learn.microsoft.com/en-us/sql/t-sql/data-types/data-types-transact-sql)
- [Precision, Scale and Length](https://learn.microsoft.com/en-us/sql/t-sql/data-types/precision-scale-and-length-transact-sql)
- [CREATE TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql)
- [ALTER TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql)
- [T-SQL SELECT](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql)
- [LIKE](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/like-transact-sql)
- [Operator Precedence](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/operator-precedence-transact-sql)
- [DBCC CHECKDB](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkdb-transact-sql)
