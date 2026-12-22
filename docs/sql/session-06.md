---
title: جلسهٔ ششم · ORDER BY، صفحه‌بندی، NULL و منطق سه‌ارزشی
---

# جلسهٔ ششم · مرتب‌سازی، صفحه‌بندی و مدیریت NULL در SQL Server

<div class="lesson-intro">در جلسهٔ ششم یاد می‌گیریم چگونه ترتیب نتیجهٔ یک کوئری را دقیق و قابل پیش‌بینی تعیین کنیم، با OFFSET و FETCH داده‌ها را صفحه‌بندی کنیم، مفهوم NULL و منطق سه‌ارزشی SQL را به‌درستی بفهمیم و مقدارهای ناموجود را با ISNULL بر اساس نیاز کسب‌وکار مدیریت کنیم.</div>

در [جلسهٔ چهارم](session-04.md) با TOP و یکتایی نتیجه و در [جلسهٔ پنجم](session-05.md) با WHERE، منطق Predicate و محاسبات آشنا شدیم. امروز همین مفاهیم را عمیق‌تر بررسی می‌کنیم. نکته‌های این درس در نوشتن API، گزارش فروش، سیستم مالی و هر پروژه‌ای که فهرست بلند یا اطلاعات ناقص دارد، ضروری‌اند.

## ۱. آماده‌سازی محیط تمرین

[دانلود دیتابیس آموزشی TrainingSalesDb.sql](../assets/downloads/sql/TrainingSalesDb.sql)

فایل بالا همان دیتابیس مشترک دوره است. اگر آن را قبلاً نصب کرده‌ای، از همان نمونه استفاده کن و اسکریپت ساخت دوباره را اجرا نکن. اگر هنوز ایجاد نشده، مانند جلسهٔ سوم فایل را در SSMS باز کن، SQLCMD Mode را فعال و در Instance آزمایشی اجرا کن.

```sql
USE TrainingSalesDb;
GO
SELECT DB_NAME() AS CurrentDatabase;
SELECT COUNT(*) AS OrdersCount FROM dbo.Orders;
SELECT COUNT(*) AS CustomersCount FROM dbo.Customers;
SELECT COUNT(*) AS EmployeesCount FROM dbo.Employees;
```

| جدول | تعداد سطر در دادهٔ اولیه | کاربرد در این جلسه |
|---|---:|---|
| dbo.Orders | 830 | مرتب‌سازی بر اساس تاریخ، کارمند و صفحه‌بندی |
| dbo.Customers | 91 | بررسی Region، City، State و NULL |
| dbo.Employees | 9 | مرتب‌سازی چندستونی و مقادیر نامعلوم |

عددهای خروجی واقعی در جزوه با رکوردهای فایل آموزشی تطبیق داده شده‌اند. اگر داده‌ها را پس از نصب تغییر داده باشی، تعداد و ترتیب نتیجه می‌تواند تغییر کند. برخی مثال‌ها از VALUES یا جدول موقت استفاده می‌کنند تا برای دیدن حالت خاص، نیازی به تغییر جدول اصلی فروشگاه نداشته باشیم.

### نقشهٔ راه

```text
ORDER BY: define result order
        ↓
Deterministic ordering: deal with ties
        ↓
OFFSET / FETCH: skip and take
        ↓
Pagination: page number, size, consistency, performance
        ↓
NULL: absence of a known value
        ↓
3VL: TRUE / FALSE / UNKNOWN
        ↓
WHERE and CHECK behave differently
        ↓
IS NULL / IS NOT NULL / ISNULL
        ↓
Business rules for missing data
```

---

## ۲. ORDER BY چیست؟

در یک پایگاه دادهٔ رابطه‌ای، سطرهای یک Table دارای ترتیب منطقی ذاتی نیستند. ممکن است خروجی SELECT در یک اجرا شبیه ترتیب درج یا ترتیب کلید اصلی دیده شود، اما SQL Server بدون ORDER BY تعهدی دربارهٔ ترتیب آن نمی‌دهد. تغییر Execution Plan، Index، حجم داده یا اجرای موازی می‌تواند باعث شود همان مجموعهٔ سطرها با ترتیب دیگری برگردد.

تصور کن در برنامهٔ کتابخانه فهرست کتاب‌ها را نشان می‌دهی. اگر قرار است ارزان‌ترین کتاب‌ها ابتدا ظاهر شوند، باید قیمت را در ORDER BY تعیین کنی. اگر درخواست جدیدترین امانت‌هاست، تاریخ امانت معیار مرتب‌سازی است. مرتب بودن Storage یا Clustered Index به تنهایی قرارداد نمایش خروجی را تعیین نمی‌کند.

```sql
SELECT OrderID, OrderDate
FROM dbo.Orders;
```

این Query تمام سفارش‌های موجود را انتخاب می‌کند، اما دربارهٔ ترتیب هیچ درخواستی ندارد. برای نمایش به ترتیب تاریخ صعودی:

```sql
SELECT OrderID, OrderDate
FROM dbo.Orders
ORDER BY OrderDate ASC;
```

برای نمایش به ترتیب نزولی:

```sql
SELECT OrderID, OrderDate
FROM dbo.Orders
ORDER BY OrderDate DESC;
```

| Keyword | معنا | مثال زمانی | مثال عددی |
|---|---|---|---|
| ASC | Ascending، صعودی | قدیمی به جدید | کوچک به بزرگ |
| DESC | Descending، نزولی | جدید به قدیم | بزرگ به کوچک |

ASC پیش‌فرض است. یعنی `ORDER BY OrderDate` و `ORDER BY OrderDate ASC` از نظر معنی ترتیب معادل‌اند. ORDER BY خروجی کوئری را مرتب می‌کند و ترتیب درج فیزیکی یا مقدار خود ستون را تغییر نمی‌دهد.

### ترتیب منطقی در SELECT

```text
FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> TOP/OFFSET-FETCH
```

در صورت وجود JOIN، مراحل مربوط به ON و JOIN قبل از WHERE نیز اعمال می‌شوند. این ترتیب، مدل منطقی فهم کوئری است. در Execution Plan، موتور می‌تواند روش دیگری برای انجام عملیات انتخاب کند، مثلاً به جای Sort جدا از Index مرتب استفاده کند. در نتیجه باید هم معنی منطقی ORDER BY و هم انتخاب فیزیکی موتور را از هم تشخیص دهیم.

---

## ۳. مرتب‌سازی روی ستون واقعی؛ مثال اول اسکریپت ORDER BY

می‌خواهیم سفارش‌های مشتری با شناسهٔ 71 را همراه شناسهٔ کارمند و سال سفارش مشاهده کنیم.

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71;
```

در فایل دادهٔ اولیه، مشتری 71 دارای 31 سفارش است. SELECT دو ستون را نشان می‌دهد، WHERE مشتری را انتخاب می‌کند و YEAR بخش سال تاریخ را محاسبه می‌کند. در این Query هنوز ترتیب نمایش تعریف نشده است.

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY EmployeeID DESC;
```

اکنون EmployeeID از بزرگ به کوچک نمایش داده می‌شود. داده‌های این مشتری شامل 9 شناسهٔ متفاوت است. فراوانی سفارش‌ها مطابق دادهٔ نمونه به شکل زیر است.

| EmployeeID | تعداد سفارش‌های مشتری 71 |
|---:|---:|
| 9 | 1 |
| 8 | 4 |
| 7 | 3 |
| 6 | 4 |
| 5 | 3 |
| 4 | 4 |
| 3 | 2 |
| 2 | 4 |
| 1 | 6 |

در Query بالا 31 سطر داریم، زیرا هنوز DISTINCT یا GROUP BY استفاده نکرده‌ایم. جدول فراوانی فقط برای درک الگوی مرتب‌سازی نمایش داده شده است. اگر به جای DESC از ASC استفاده کنیم گروه‌های دارای شناسهٔ کوچک‌تر در ابتدای خروجی می‌آیند.

### تساوی مقدار مرتب‌سازی (Tie)

فرض کن برای یک کارمند چند سفارش داشته باشیم. ORDER BY EmployeeID تعیین می‌کند سطرهای کارمند 8 نسبت به کارمند 9 کجا قرار بگیرند. اما ترتیب داخلی سفارش‌های کارمند 8 را تعیین نمی‌کند؛ همهٔ آن سطرها از نظر تنها معیار EmployeeID مساوی‌اند. برای تعیین ترتیب داخلی باید ستون دوم و در صورت نیاز ستون سوم را اضافه کنیم.

```sql
SELECT OrderID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY EmployeeID DESC, OrderDate ASC, OrderID ASC;
```

مقایسه ابتدا بر اساس EmployeeID نزولی است. اگر مقادیر مساوی باشند OrderDate صعودی بررسی می‌شود و اگر تاریخ نیز مساوی باشد OrderID صعودی ترتیب نهایی را مشخص می‌کند. اگر ترکیب معیارها برای همهٔ سطرها یکتا باشد و داده تغییر نکند، ترتیب نتیجه قطعی و قابل تکرار است. در نسخهٔ dbo.Orders دادهٔ اولیه OrderID یکتا است؛ در یک سیستم واقعی این یکتایی باید با PK یا UNIQUE تضمین شود.

---

## ۴. ORDER BY با Expression و نام مستعار (Alias)

در SQL Server لازم نیست معیار مرتب‌سازی همیشه یک ستون اصلی باشد. می‌توان یک تابع Scalar، عبارت حسابی یا نام خروجی آن را استفاده کرد. در اسکریپت نخست دو مثال معادل برای سال سفارش مشتری 71 آمده‌اند.

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY OrderYear DESC;

SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY YEAR(OrderDate) DESC;
```

هر دو نتیجه را از سال جدید به سال قدیمی مرتب می‌کنند. اولی از Alias و دومی از Expression استفاده کرده است. ORDER BY در مدل منطقی پس از SELECT قرار دارد، بنابراین Alias در آن قابل استفاده است. ولی `WHERE OrderYear = 2016` در همین Scope با فرض نبود ستون اصلی OrderYear معتبر نیست؛ WHERE از نظر Binding پیش از SELECT قرار دارد.

در دادهٔ اولیه مشتری 71 تعداد سفارش‌های سال 2016 برابر 11، سال 2015 برابر 17 و سال 2014 برابر 3 است. ترتیب سال‌ها نزولی است، اما ترتیب شناسهٔ کارمند درون هر سال در دو Query فوق مشخص نشده است.

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear, OrderID
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY OrderYear DESC, EmployeeID ASC, OrderID ASC;
```

اکنون سه معیار برای ترتیب معرفی کرده‌ایم. اگر هدف واقعی جدیدترین سفارش باشد، مرتب کردن بر اساس YEAR فقط سال را در نظر می‌گیرد و ممکن است دو تاریخ متفاوت در یک سال برابر باشند. در آن صورت `ORDER BY OrderDate DESC, OrderID DESC` مناسب‌تر است زیرا تاریخ کامل را لحاظ می‌کند.

### مرتب‌سازی با عبارت محاسباتی

در گزارش اقلام فروش می‌توان مبلغ نهایی بعد از تخفیف را به عنوان معیار مرتب‌سازی تعیین کرد.

```sql
SELECT OrderID, ProductID, Qty, UnitPrice, Discount,
       Qty * UnitPrice * (1 - Discount) AS NetAmount
FROM dbo.OrderDetails
ORDER BY NetAmount DESC, OrderID ASC, ProductID ASC;
```

ستون NetAmount در جدول اصلی به عنوان مقدار جداگانه ذخیره نشده است؛ نتیجهٔ محاسبه در SELECT است. مرتب‌سازی بر اساس NetAmount باعث می‌شود اقلام گران‌تر از نظر مبلغ نهایی ابتدا دیده شوند. به خاطر کلیدهای تکمیلی OrderID و ProductID در دادهٔ نمونه، خروجی اقلام هم‌قیمت نیز ترتیب مشخص دارد.

---

## ۵. مرتب‌سازی چندستونی؛ Region و City در جدول Employees

در بسیاری از گزارش‌ها یک معیار کافی نیست. مثلاً می‌خواهیم کارمندان بر اساس منطقه و سپس شهر مرتب شوند.

```sql
SELECT EmployeeID, Region, City
FROM dbo.Employees
ORDER BY Region, City;
```

در این شکل هر دو معیار ASC هستند. موتور ابتدا Region را مقایسه می‌کند و فقط زمانی که دو Region برابر باشند، City تعیین‌کنندهٔ ترتیب است. در SQL Server NULL هنگام مرتب‌سازی صعودی پایین‌ترین مقدار در نظر گرفته می‌شود، پس در این مثال کارمندان فاقد Region قبل از دیگر گروه‌ها قرار می‌گیرند. ترتیب نام‌های متنی به Collation وابسته است.

| EmployeeID | Region | City |
|---:|---|---|
| 1 | مرکز | تهران |
| 2 | مرکز | تهران |
| 3 | مرکز | تهران |
| 4 | حومه | پردیس |
| 5 | NULL | کرج |
| 6 | NULL | کرج |
| 7 | NULL | کرج |
| 8 | مرکز | کرج |
| 9 | NULL | شهریار |

این جدول دادهٔ اولیهٔ 9 کارمند را به ترتیب شناسه نشان می‌دهد تا بتوانی قبل از اجرای ORDER BY گروه‌ها را تشخیص دهی. برای یافتن ترتیب دقیق متنی نام‌ها باید Collation جاری را در نظر گرفت. کارمندان 5، 6 و 7 روی Region و City برابرند؛ بدون معیار سوم ترتیب داخلی آن‌ها تضمین ندارد.

```sql
SELECT EmployeeID, Region, City
FROM dbo.Employees
ORDER BY Region ASC, City DESC, EmployeeID ASC;
```

عبارت `DESC` فقط بعد از City قرار دارد و تنها همان ستون را نزولی می‌کند. Region همچنان صعودی و EmployeeID نیز صعودی است. نوشتن ASC صریح در گزارش‌های چندستونی به خوانایی کمک می‌کند.

### مثال فرضی چندستونی با مقدار عددی

| OrderID | Year | Amount |
|---:|---:|---:|
| 10 | 2025 | 100 |
| 11 | 2024 | 500 |
| 12 | 2025 | 200 |
| 13 | 2025 | 200 |

با `ORDER BY Year DESC, Amount DESC, OrderID ASC` ترتیب ID برابر 12، 13، 10، 11 خواهد بود. ابتدا تمام سفارش‌های 2025 قبل از 2024 هستند؛ در سال 2025 مبلغ بیشتر اول می‌آید و در دو مبلغ برابر، شناسهٔ کوچک‌تر اول است. این الگویی شبیه مرتب‌سازی Lexicographic است. معیار دوم یک Sort مستقل کل خروجی انجام نمی‌دهد، بلکه تساوی معیار قبلی را حل می‌کند.

---

## ۶. مرتب‌سازی با شمارهٔ ستون (Ordinal Position)

SQL Server اجازه می‌دهد در ORDER BY به جای نام ستون، شمارهٔ موقعیت ستون در SELECT list را استفاده کنیم.

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY 2, 1;
```

در این Query شمارهٔ 1 برابر EmployeeID و شمارهٔ 2 برابر OrderYear است. بنابراین معادل آن چنین خواهد بود.

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY OrderYear ASC, EmployeeID ASC;
```

اگر بعدها یک ستون جدید به ابتدای SELECT اضافه شود، معنی شماره‌ها عوض می‌شود.

```sql
SELECT OrderID, EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY 2, 1;
```

اکنون شمارهٔ 2 به EmployeeID و شمارهٔ 1 به OrderID اشاره می‌کند و سال اصلاً معیار اصلی نیست. برای Query قابل نگهداری استفاده از نام دقیق ستون یا Alias ترجیح دارد.

### مثال خطای Ordinal خارج از محدوده

```sql
-- Intentional SQL Server error:
-- SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
-- FROM dbo.Orders WHERE CustomerID = 71
-- ORDER BY 3;
```

موقعیت 3 برای SELECT دارای دو ستون وجود ندارد؛ موتور با پیام مربوط به ORDER BY position out of range آن را رد می‌کند. تعداد ستون‌های جدول منبع در این مورد اهمیتی ندارد. Ordinal به موقعیت ستون‌های **خروجی SELECT** اشاره می‌کند.

## ۷. مرتب‌سازی با ستونی که در خروجی نمایش داده نشده

در SELECT معمولی می‌توان از ستون منبع در ORDER BY استفاده کرد، حتی اگر در SELECT list وجود نداشته باشد.

```sql
SELECT EmployeeID, FirstName, LastName, State
FROM dbo.Employees
ORDER BY City;
```

City نمایش داده نمی‌شود ولی برای تعیین ترتیب از سطرهای منبع خوانده می‌شود. اگر City برابر باشد، ترتیب داخلی مشخص نیست. برای نتیجهٔ قطعی در دادهٔ نمونه:

```sql
SELECT EmployeeID, FirstName, LastName, State
FROM dbo.Employees
ORDER BY City, EmployeeID;
```

این قابلیت وقتی مفید است که مثلاً گزارش فقط نام و استان فرد را می‌خواهد، ولی کاربر درخواست ترتیب شهر و شمارهٔ کارمند دارد. خروجی می‌تواند بر اساس معیار غیرنمایشی مرتب شود.

### محدودیت DISTINCT

در SELECT DISTINCT اگر یک State به چند EmployeeID متفاوت مربوط باشد، مرتب‌سازی بر اساس EmployeeID حذف‌شده از خروجی مبهم است. به همین علت در SQL Server موارد زیر خطا دارند.

```sql
-- Intentionally invalid:
-- SELECT DISTINCT State FROM dbo.Employees ORDER BY EmployeeID;
```

راه حل به تعریف خروجی وابسته است. اگر فقط استان‌ها به ترتیب نام لازم است:

```sql
SELECT DISTINCT State FROM dbo.Employees ORDER BY State;
```

اگر ترتیب بر اساس کمترین شناسهٔ کارمند هر استان خواسته شده، باید معیار گروه را با MIN تعریف کنیم. این نکته در جلسهٔ چهارم به تفصیل پوشش داده شده بود و در اینجا برای اتصال به ORDER BY مرور شد.

### ترتیب در View، CTE و Derived Table

اگر Query داخلی دارای TOP و ORDER BY باشد، ORDER BY داخلی معمولاً تعیین می‌کند کدام سطرها برای TOP انتخاب شوند. برای تضمین ترتیب نمایش نتیجهٔ نهایی باید ORDER BY بیرونی را نیز داشته باشیم. در View و CTE و Derived Table، ORDER BY معمولاً فقط در صورتی مجاز است که همراه TOP، OFFSET/FETCH یا ساختارهای مجاز خاص استفاده شود. ساخت View با TOP (100) PERCENT و ORDER BY قرارداد ترتیب خروجی دائمی ایجاد نمی‌کند.

---

## ۸. کارایی ORDER BY و نقش Index و Sort

مرتب‌سازی روی تعداد زیاد سطر ممکن است CPU و حافظه مصرف کند. اگر داده از Indexی به ترتیب لازم تحویل شود، موتور ممکن است به Sort جدا نیاز نداشته باشد. مثلاً Index دارای کلیدهای (OrderDate, OrderID) مناسب می‌تواند در شرایط کارایی و جهت خواندن سازگار، مرتب‌سازی تاریخ و ID را فراهم کند.

در دیتابیس نمونه، `Sales.Orders` دارای ایندکس‌هایی در ساختار آموزشی است. برای دیدن اطلاعات آن‌ها می‌توان Query زیر را اجرا کرد.

```sql
SELECT i.name, i.type_desc, c.name AS ColumnName,
       ic.key_ordinal, ic.is_descending_key, ic.is_included_column
FROM sys.indexes AS i
JOIN sys.index_columns AS ic
  ON i.object_id = ic.object_id AND i.index_id = ic.index_id
JOIN sys.columns AS c
  ON ic.object_id = c.object_id AND ic.column_id = c.column_id
WHERE i.object_id = OBJECT_ID(N'Sales.Orders')
ORDER BY i.name, ic.key_ordinal, ic.index_column_id;
```

ممکن است Index تاریخ به مرتب‌سازی `ORDER BY OrderDate` کمک کند، اما وجود ستون OrderID در همان ترتیب یا جهت ترکیبی نیاز به بررسی Plan دارد. یک Index مرتب لزوماً برای هر ORDER BY ترکیبی پوشاننده نیست. Index می‌تواند از جهت برعکس خوانده شود و در برخی ترکیب‌های Asc/Desc، Index یا Sort متفاوت لازم باشد.

با Ctrl+M در SSMS گزینهٔ Include Actual Execution Plan را فعال کن. سپس این دو Query را اجرا کن.

```sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT OrderID, OrderDate FROM Sales.Orders
ORDER BY OrderDate;

SELECT OrderID, OrderDate FROM Sales.Orders
ORDER BY YEAR(OrderDate), OrderID;

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

به Sort، Scan یا Seek و خاصیت Ordered ورودی‌های Plan توجه کن. تابع YEAR(OrderDate) می‌تواند به Sort دیگری نیاز داشته باشد، چون ترتیب فیزیکی تاریخ دقیق لزوماً برای ترتیب `(Year, OrderID)` کافی نیست. یک Sort ممکن است برای حجم دادهٔ زیاد به حافظهٔ Grant شده نیاز داشته باشد و اگر ناکافی باشد دادهٔ میانی به tempdb سرریز (Spill) کند. در دادهٔ کوچک تفاوت عملکرد ممکن است محسوس نباشد. برای هر Query، اطلاعات Plan را در محیط خود ثبت کن.

مرتب‌سازی هزینه دارد، اما وقتی قرارداد خروجی ترتیب مشخص می‌خواهد، ORDER BY را حذف نمی‌کنیم؛ در این صورت باید انتخاب منبع، اندازهٔ خروجی و طراحی Index را متناسب با بار کاری بررسی کنیم.

---

## ۹. OFFSET و FETCH چیستند؟

در بسیاری از سیستم‌ها، نتیجهٔ Query می‌تواند هزاران یا میلیون‌ها سطر داشته باشد. نمایش همهٔ آن‌ها در یک صفحهٔ وب یا برنامهٔ موبایل معمولاً لازم نیست. Pagination یا صفحه‌بندی یعنی نمایش بخشی از یک فهرست مرتب‌شده در هر درخواست.

TOP در [جلسهٔ چهارم](session-04.md) برای انتخاب تعداد یا درصدی از ابتدای نتیجهٔ مرتب‌شده معرفی شد. اگر بخواهیم از بین 830 سفارش، سطرهای 11 تا 15 را بخوانیم، باید علاوه بر «تعداد»، موقعیت شروع را مشخص کنیم. SQL Server از نسخهٔ 2012 به بعد OFFSET و FETCH را در بند ORDER BY در اختیار ما قرار می‌دهد.

- OFFSET یعنی از چند سطر ابتدای نتیجهٔ مرتب‌شده عبور کنیم.
- FETCH یعنی چند سطر بعد از موقعیت OFFSET را برگردانیم.

```text
ORDER BY sort_expression [ASC | DESC]
OFFSET offset_row_count ROWS
[FETCH NEXT | FIRST fetch_row_count ROWS ONLY]
```

کلمات ROW و ROWS در Syntax معادل‌اند. FIRST و NEXT نیز در FETCH رفتار مشابهی دارند. مقدار OFFSET باید عدد صحیح یا Expression معتبر غیرمنفی و مقدار FETCH باید عدد صحیح مثبت باشد. FETCH نیازمند OFFSET است، ولی OFFSET به تنهایی مجاز است. هر دو در SQL Server نیازمند ORDER BY هستند؛ چون بدون ترتیب مشخص، «از سطر چندم» برای کاربرد صفحه‌بندی معنای پایدار ندارد. [مرجع ORDER BY و OFFSET/FETCH](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-order-by-clause-transact-sql)

### مدل ذهنی از شکل خروجی

فرض کن بعد از فیلتر و مرتب‌سازی، فهرست 20 آیتم با ترتیب 1 تا 20 داریم. `OFFSET 5 ROWS FETCH NEXT 10 ROWS ONLY` به صورت زیر عمل می‌کند.

```text
Position:  1   2   3   4   5 | 6  7  8  9 10 11 12 13 14 15 | 16 17 18 19 20
Action:       Skip first 5   |        Fetch next 10          |       Ignore
```

بنابراین آیتم‌های 6 تا 15، در مجموع 10 سطر برمی‌گردند. OFFSET صفر از اولین سطر شروع می‌کند. این موقعیت به سطر **پس از WHERE و ORDER BY** اشاره دارد، نه به OrderID یا شمارهٔ فیزیکی رکورد در Database.

### آزمایش با 20 عدد مستقل از Database

```sql
SELECT v.ID
FROM
(
    VALUES (1),(2),(3),(4),(5),(6),(7),(8),(9),(10),
           (11),(12),(13),(14),(15),(16),(17),(18),(19),(20)
) AS v(ID)
ORDER BY v.ID
OFFSET 5 ROWS FETCH NEXT 10 ROWS ONLY;
```

خروجی عددهای 6، 7، 8، 9، 10، 11، 12، 13، 14 و 15 خواهد بود. اگر ترتیب را DESC کنیم، پنج عدد بزرگ‌تر 20 تا 16 ابتدا کنار گذاشته می‌شوند و نتیجهٔ 15 تا 6 خواهد شد. پس تغییر مرتب‌سازی هم محتوا و هم موقعیت نتیجهٔ صفحات را تغییر می‌دهد.

---

## ۱۰. مقایسهٔ TOP و OFFSET/FETCH روی سفارش‌های واقعی

اولین مثال اسکریپت دوم دریافت ده سفارش جدید است.

```sql
SELECT TOP (10) OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders
ORDER BY OrderDate DESC;
```

معادل این هدف با OFFSET/FETCH:

```sql
SELECT OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders
ORDER BY OrderDate DESC
OFFSET 0 ROWS FETCH NEXT 10 ROWS ONLY;
```

هر دو Query حداکثر ده سفارش را از ابتدای نتیجهٔ تاریخ نزولی انتخاب می‌کنند. با توجه به وجود تاریخ‌های برابر در دادهٔ واقعی، عضویت سفارش‌های مرز دهم ممکن است در دو اجرای جداگانه بدون معیار تکمیلی متفاوت باشد. برای مقایسهٔ قطعی، ترتیب را بر اساس OrderDate و OrderID تعریف می‌کنیم.

```sql
SELECT TOP (10) OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders
ORDER BY OrderDate DESC, OrderID DESC;

SELECT OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders
ORDER BY OrderDate DESC, OrderID DESC
OFFSET 0 ROWS FETCH NEXT 10 ROWS ONLY;
```

در فایل دادهٔ اولیه، این دو Query نتیجهٔ مرتب زیر را دارند.

| موقعیت | OrderID | OrderDate | CustomerID | EmployeeID |
|---:|---:|---|---:|---:|
| 1 | 11077 | 2016-05-06 | 65 | 1 |
| 2 | 11076 | 2016-05-06 | 9 | 4 |
| 3 | 11075 | 2016-05-06 | 68 | 8 |
| 4 | 11074 | 2016-05-06 | 73 | 7 |
| 5 | 11073 | 2016-05-05 | 58 | 2 |
| 6 | 11072 | 2016-05-05 | 20 | 4 |
| 7 | 11071 | 2016-05-05 | 46 | 1 |
| 8 | 11070 | 2016-05-05 | 44 | 2 |
| 9 | 11069 | 2016-05-04 | 80 | 1 |
| 10 | 11068 | 2016-05-04 | 62 | 8 |

مقایسه با دادهٔ جلسهٔ چهارم نشان می‌دهد چهار سفارش در آخرین تاریخ و چهار سفارش در تاریخ قبلی داریم. بنابراین معیار OrderID برای انتخاب انتهای صفحه اهمیت دارد.

### دریافت سفارش‌های یازدهم تا پانزدهم

اگر دستور زیر را اجرا کنیم:

```sql
SELECT TOP (5) OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders
ORDER BY OrderDate DESC, OrderID DESC;
```

پنج سفارش اول یعنی موقعیت‌های 1 تا 5 را می‌گیریم. برای دریافت پنج سفارش پس از ده سفارش اول از OFFSET استفاده می‌کنیم.

```sql
SELECT OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders
ORDER BY OrderDate DESC, OrderID DESC
OFFSET 10 ROWS FETCH NEXT 5 ROWS ONLY;
```

| موقعیت واقعی | OrderID | OrderDate | CustomerID | EmployeeID |
|---:|---:|---|---:|---:|
| 11 | 11067 | 2016-05-04 | 17 | 1 |
| 12 | 11066 | 2016-05-01 | 89 | 7 |
| 13 | 11065 | 2016-05-01 | 46 | 8 |
| 14 | 11064 | 2016-05-01 | 71 | 1 |
| 15 | 11063 | 2016-04-30 | 37 | 3 |

ابتدا ده سطر عبور داده شده و سپس پنج سطر بعدی انتخاب می‌شود. اگر به اشتباه OFFSET 11 بنویسیم، از موقعیت 12 شروع خواهد شد. مفهوم Offset همیشه تعداد سطرهایی است که باید کنار گذاشته شوند.

## ۱۱. حالت‌های مجاز و نامجاز OFFSET/FETCH

### OFFSET بدون FETCH

```sql
SELECT OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders
ORDER BY OrderDate DESC, OrderID DESC
OFFSET 10 ROWS;
```

این Query تمام سفارش‌ها بعد از ده سفارش اول را نمایش می‌دهد. در جدول 830 سطری، 820 سطر باقی می‌ماند. بنابراین FETCH اختیاری است. این فرم برای کنار گذاشتن چند سطر اولیه کاربرد دارد، هرچند در APIهای صفحه‌بندی معمولاً سقف خروجی FETCH هم لازم است.

### FETCH بدون OFFSET

```sql
-- Intentional syntax error:
-- SELECT OrderID, OrderDate
-- FROM dbo.Orders
-- ORDER BY OrderDate DESC, OrderID DESC
-- FETCH NEXT 5 ROWS ONLY;
```

در SQL Server نمی‌توان FETCH مستقل از OFFSET نوشت. اگر از اولین سطر شروع کنیم، OFFSET 0 را ذکر می‌کنیم.

```sql
SELECT OrderID, OrderDate FROM dbo.Orders
ORDER BY OrderDate DESC, OrderID DESC
OFFSET 0 ROWS FETCH FIRST 5 ROWS ONLY;
```

### محدودیت‌ها و حالت‌های مرزی

| حالت | اعتبار / رفتار |
|---|---|
| OFFSET 0 ROWS FETCH NEXT 5 ROWS ONLY | معتبر؛ اولین 5 سطر |
| OFFSET 10 ROWS بدون FETCH | معتبر؛ همهٔ سطرها بعد از 10 سطر ابتدا |
| OFFSET 830 ROWS روی 830 سفارش | خروجی خالی |
| OFFSET 1000 ROWS | خروجی خالی |
| OFFSET منفی | نامعتبر و موجب خطا |
| FETCH NEXT 0 ROWS ONLY | نامعتبر؛ FETCH باید حداقل 1 باشد |
| FETCH بدون OFFSET | خطای Syntax |
| OFFSET بدون ORDER BY | خطای Syntax در SQL Server |
| PERCENT یا WITH TIES در OFFSET/FETCH | پشتیبانی نمی‌شود |
| TOP و OFFSET در همان Query scope | ترکیب نامعتبر |

بر خلاف TOP WITH TIES، OFFSET/FETCH تعداد درخواستی را بیش از سقف FETCH به دلیل ارزش مساوی معیار ترتیب گسترش نمی‌دهد. مثلاً اگر روز آخر تعداد زیادی سفارش داشته باشد، FETCH 5 ممکن است خود آن گروه را از وسط تقسیم کند. اگر نیاز کسب‌وکار «همهٔ سفارش‌های روز مرزی» است، راه حل مبتنی بر Ties یا انتخاب کلیدهای گروه مناسب‌تر است. TOP PERCENT نیز نسبت به درصد سطرها تعیین می‌شود؛ در OFFSET/FETCH معمولاً تعداد صریح سطرها را مشخص می‌کنیم.

در Queryهای دارای UNION، INTERSECT یا EXCEPT، مرتب‌سازی و صفحه‌بندی معمولاً برای Query نهایی تعریف می‌شود. می‌توان هر Query block مستقل را به شکل Derived Table مشخص کرد، ولی باید دقیقاً بدانیم در کدام سطح فیلتر، مرتب‌سازی و محدودیت سطر معنا دارد.

---

## ۱۲. Pagination در پروژه‌های واقعی و API

در صفحهٔ فهرست سفارش‌های یک فروشگاه، Client ممکن است PageNumber و PageSize را ارسال کند. فرض کن هر صفحه 10 سطر دارد و شماره‌گذاری صفحه از 1 شروع می‌شود. فرمول Offset چنین است.

```text
Offset = (PageNumber - 1) * PageSize
```

| PageNumber | PageSize | Offset | موقعیت سطرها |
|---:|---:|---:|---|
| 1 | 10 | 0 | 1 تا 10 |
| 2 | 10 | 10 | 11 تا 20 |
| 3 | 10 | 20 | 21 تا 30 |
| 83 | 10 | 820 | 821 تا 830 |
| 84 | 10 | 830 | خالی، در دادهٔ ثابت اولیه |

در نمونهٔ قبلی که پنج سطر پس از ده سطر اول گرفتیم، Offset برابر 10 و Fetch برابر 5 بود. این مورد با صفحهٔ دوم دارای اندازهٔ 10 فرق دارد؛ انتخاب موقعیت و اندازه باید با نیاز Interface هماهنگ باشد.

### استفاده از متغیر و محاسبهٔ Offset

```sql
DECLARE @PageNumber int = 2;
DECLARE @PageSize int = 10;

IF @PageNumber < 1 OR @PageSize < 1 OR @PageSize > 100
    THROW 50000, 'Invalid paging parameters.', 1;

DECLARE @Offset bigint = (CONVERT(bigint, @PageNumber) - 1) * @PageSize;

SELECT OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders
ORDER BY OrderDate DESC, OrderID DESC
OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY;
```

در این سناریو 100 یک سقف فرضی برنامه است؛ اندازهٔ مجاز را با نیاز UI، ظرفیت سیستم و قرارداد API تعیین می‌کنیم. تبدیل قبل از ضرب، خطر سرریز int برای Offsetهای بزرگ را کاهش می‌دهد. اگر ورودی PageNumber یا PageSize nullable باشد، باید NULL را نیز در اعتبارسنجی رد کنیم؛ این متغیرهای نمونه مقدار اولیهٔ مشخص دارند و در ادامه می‌توان شرط `IS NULL` را نیز اضافه کرد.

### صفحه‌بندی دادهٔ فیلترشده

مثلاً مشتری 71 فقط سفارش‌های خودش را می‌خواهد.

```sql
DECLARE @CustomerID int = 71;
DECLARE @PageNumber int = 2;
DECLARE @PageSize int = 10;
DECLARE @Offset bigint = (CONVERT(bigint, @PageNumber) - 1) * @PageSize;

SELECT OrderID, OrderDate, EmployeeID, Freight
FROM dbo.Orders
WHERE CustomerID = @CustomerID
ORDER BY OrderDate DESC, OrderID DESC
OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY;
```

در منطقی‌ترین شکل، WHERE از 830 سفارش فقط 31 سفارش مشتری را باقی می‌گذارد، ORDER BY ترتیب همین مجموعه را تعیین می‌کند و OFFSET/FETCH روی آن اعمال می‌شود. صفحهٔ دوم حداکثر ده سفارش مشتری 71 را دارد. صفحهٔ چهارم با اندازهٔ 10 تنها یک سفارش باقی می‌ماند.

### نمایش تعداد کل صفحات

UI ممکن است بخواهد نشان دهد «صفحه 2 از 4». ابتدا تعداد سطرهای واجد شرایط را حساب می‌کنیم. شرط Count باید با شرط Query صفحه‌بندی هماهنگ باشد.

```sql
DECLARE @CustomerID int = 71;
DECLARE @PageSize int = 10;
DECLARE @TotalCount bigint;

SELECT @TotalCount = COUNT_BIG(*)
FROM dbo.Orders
WHERE CustomerID = @CustomerID;

SELECT @TotalCount AS TotalCount,
       (@TotalCount / @PageSize) +
       CASE WHEN @TotalCount % @PageSize = 0 THEN 0 ELSE 1 END AS TotalPages;
```

نتیجهٔ اولیه TotalCount=31 و TotalPages=4 است. فرمول بالا تقسیم صحیح به همراه باقی‌مانده را استفاده می‌کند و در حالت تعداد صفر، اگر اندازهٔ صفحه مثبت باشد صفر صفحه تولید می‌کند. COUNT(*) برای اندازه‌های معمول int و COUNT_BIG(*) برای شمارش بزرگ bigint برمی‌گرداند. در یک API می‌توان تعداد کل و سطرهای همان صفحه را به صورت دو Result Set، دو Query یا با روش مناسب دیگر بازگرداند. اگر داده بین شمارش و Query صفحه تغییر کند، عدد Count و محتوا ممکن است دقیقاً از یک Snapshot نباشند؛ انتخاب روش به نیاز سازگاری بستگی دارد.

### ارتباط با EF Core

مثال مفهومی در C# برای Backend. فرض می‌کنیم مدل Order، DbContext و DTO از قبل تعریف شده‌اند و customerId و pageNumber و pageSize اعتبارسنجی شده‌اند.

```csharp
var query = db.Orders
    .Where(o => o.CustomerId == customerId);

var page = await query
    .OrderByDescending(o => o.OrderDate)
    .ThenByDescending(o => o.OrderId)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .Select(o => new OrderSummaryDto(o.OrderId, o.OrderDate, o.Freight))
    .ToListAsync();
```

EF Core با Provider SQL Server معمولاً Skip/Take قابل ترجمه را به OFFSET/FETCH یا SQL مناسب دیگری تبدیل می‌کند. باید ورودی‌ها را محدود و از Overflow محاسبهٔ int در Skip جلوگیری کنیم. بهتر است SQL تولیدشده را بررسی کنیم تا بدانیم فیلتر، مرتب‌سازی و صفحه‌بندی واقعاً در Database اجرا می‌شوند. اگر پیش از Skip و Take، همهٔ Entityها را به List تبدیل کنیم، صفحه‌بندی در حافظهٔ برنامه رخ می‌دهد و ممکن است تمام داده‌های لازم و غیرلازم از شبکه منتقل شده باشد.

---

## ۱۳. ترتیب قطعی و تغییر داده هنگام صفحه‌بندی

فرض کن 5 سفارش در یک روز و 5 سفارش دیگر در روز قبل داریم و اندازهٔ صفحه 3 است. اگر فقط به صورت `ORDER BY OrderDate DESC` مرتب کنیم، ممکن است در یک اجرا ترتیب شناسه‌های یک تاریخ 1، 2، 3، 4، 5 و در اجرای دیگر 3، 4، 5، 1، 2 باشد. در درخواست صفحهٔ اول و دوم، برخی سطرها ممکن است تکرار یا جا بیفتند. معیار یکتای تکمیلی مانند OrderID این مشکل تساوی را رفع می‌کند.

```sql
ORDER BY OrderDate DESC, OrderID DESC
```

این قطعه برای استفاده در SELECT کامل است. ترکیب OrderDate و OrderID، با فرض یکتایی OrderID، همهٔ سطرها را به طور قطعی مرتب می‌کند. اما مسئلهٔ دیگری هم وجود دارد: اگر داده در فاصلهٔ دو درخواست تغییر کند، موقعیت Offset عوض خواهد شد.

### مثال واقعی تغییر میان صفحات

اندازهٔ صفحه 3 و فهرست اولیه به ترتیب نزولی شناسه:

```text
Before change:  [106, 105, 104, 103, 102, 101]
Page 1:         [106, 105, 104]
```

اکنون یک سفارش جدید با Id=107 وارد می‌شود.

```text
After change:   [107, 106, 105, 104, 103, 102, 101]
Page 2 OFFSET 3:               [104, 103, 102]
```

104 هم در صفحهٔ اول و هم دوم دیده می‌شود. اگر قبل از درخواست دوم یکی از سطرهای قبلی حذف شود، برعکس ممکن است سفارش 103 از دست برود. این مشکل حتی با ORDER BY یکتا هم ممکن است، زیرا داده تغییر کرده و هر Query درخواست مستقلی بوده است.

برای گزارش‌های ثابت، می‌توان از یک Snapshot ثابت از داده، یک تراکنش مناسب دارای سطح Isolation سازگار با نیاز، یا دادهٔ دارای مرز زمانی تعریف‌شده استفاده کرد. در API بین چند کلیک کاربر، نگه داشتن تراکنش طولانی معمولاً هزینه و پیچیدگی هم‌زمانی ایجاد می‌کند. انتخاب راهکار به معنی سازگاری مورد نیاز و رفتار سیستم وابسته است. [توصیه‌های پایداری صفحه‌بندی در مستندات SQL Server](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-order-by-clause-transact-sql#use-offset-and-fetch-to-limit-the-rows-returned)

### Keyset Pagination، آشنایی تکمیلی

در فهرست‌های بسیار بزرگ، برای حرکت «بعدی» می‌توان به جای شمارهٔ موقعیت، آخرین کلید صفحه را به عنوان مرز درخواست بعدی استفاده کرد. در ترتیب `OrderDate DESC, OrderID DESC` پس از دریافت صفحهٔ اول، تاریخ و شناسهٔ آخرین سطر را نگه می‌داریم.

فرض کن صفحهٔ اول با اندازهٔ 10 روی دادهٔ اولیه در 11068، تاریخ 2016-05-04 پایان یافته است. صفحهٔ بعد فقط سفارش‌هایی را می‌خواهد که قبل از این مرز در ترتیب نزولی قرار نگرفته‌اند، یعنی تاریخ قدیمی‌تر، یا همان تاریخ با ID کوچک‌تر:

```sql
DECLARE @LastDate datetime = '20160504';
DECLARE @LastOrderId int = 11068;
DECLARE @PageSize int = 5;

SELECT TOP (@PageSize) OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders
WHERE OrderDate < @LastDate
   OR (OrderDate = @LastDate AND OrderID < @LastOrderId)
ORDER BY OrderDate DESC, OrderID DESC;
```

در دادهٔ اولیه، همان پنج سفارش 11067، 11066، 11065، 11064 و 11063 را به دست می‌آوریم. اگر تاریخ مرز واقعی دارای ساعت است، باید تمام مقدار دقیق تاریخ و زمان را از آخرین سطر حفظ کرد. این روش هنگام ورود سفارش جدید بالاتر از مرز، معمولاً تکرار ناشی از جابه‌جایی Offset را کاهش می‌دهد. اگر خود سطرها با به‌روزرسانی معیار ترتیب از مرز عبور کنند یا حذف شوند، همچنان می‌تواند بر نتیجه اثر بگذارد و جایگزین Snapshot کامل ثابت نیست.

Keyset برای حرکت مرحله‌ای و فهرست اسکرول مناسب است، ولی پرش مستقیم به صفحهٔ 100 بدون دانستن مرز آن به سادگی OFFSET نیست. انتخاب روش باید بر اساس UI، الگوی تغییر داده و بار کاری انجام شود.

### کارایی OFFSET بزرگ

اگر جدول میلیون‌ها سفارش داشته باشد و درخواست `OFFSET 1000000 ROWS FETCH NEXT 10 ROWS ONLY` بدهیم، موتور ممکن است لازم باشد تعداد زیادی سطر قبلی را پردازش کند تا به موقعیت مورد نظر برسد. وجود Index مناسب مرتب‌سازی می‌تواند Sort را کم یا حذف کند ولی الزاماً هزینهٔ پیمایش مقدار Offset را صفر نمی‌کند. در صفحه‌بندی متوالی عمیق، Keyset می‌تواند با قابلیت Seek در Index مناسب کاراتر باشد.

### مقایسهٔ روش‌ها

| ویژگی | TOP | OFFSET/FETCH | Keyset |
|---|---|---|---|
| دریافت اولین N سطر | مناسب | با OFFSET 0 | مناسب |
| پرش به شمارهٔ صفحه | به‌تنهایی ندارد | مستقیم با Offset | نیازمند کلید مرز یا روش تکمیلی |
| WITH TIES | دارد | ندارد | وابسته به Query و قرارداد |
| درصد تعداد سطرها | TOP PERCENT | ندارد | معمولاً ندارد |
| پیمایش عمیق | برای ابتدا مناسب | ممکن است هزینهٔ Skip بالا باشد | با Index مناسب و کلید پایدار مفید است |
| ثبات میان درخواست‌ها | نیازمند معیار ترتیب و دادهٔ سازگار | نیازمند ترتیب یکتا و سازگاری داده | تغییرهای بالاتر از مرز کمتر موجب جابه‌جایی صفحه می‌شوند |

---

## ۱۴. NULL چیست و چه تفاوتی با صفر یا رشتهٔ خالی دارد؟

NULL در SQL بیانگر نبود مقدار معلوم در یک ویژگی است. دلیل نبود مقدار می‌تواند متفاوت باشد؛ هنوز ثبت نشده، نامشخص است، برای آن موجودیت کاربرد ندارد یا به هر علت موجود نیست. SQL Server معمولاً دلیل نبود مقدار را به تنهایی ذخیره نمی‌کند. اگر دلیل از نظر کسب‌وکار مهم است، باید ویژگی یا وضعیت دیگری در مدل تعریف شود.

| داده | معنی احتمالی در نمونهٔ دانشگاه |
|---|---|
| Grade = 0 | نمرهٔ واقعی صفر |
| Grade = 20 | نمرهٔ کامل |
| Grade = NULL | نمره هنوز ثبت نشده یا نامعلوم است |

در سیستم حقوق و دستمزد، Bonus=0 می‌تواند «پاداش تعیین شده ولی صفر است» و Bonus=NULL می‌تواند «پاداش هنوز تعیین نشده» باشد. اگر این دو را بی‌دلیل یکسان کنیم، گزارش ممکن است افراد فاقد اطلاعات را به عنوان افراد بدون پاداش قطعی معرفی کند.

در رشته نیز NULL با `N''` (رشتهٔ خالی)، `N' '` (یک فاصله) و `N'NULL'` (متن چهار حرفی) فرق دارد.

```sql
SELECT v.ID, v.Value,
       LEN(v.Value) AS TextLength,
       DATALENGTH(v.Value) AS ByteLength,
       CASE WHEN v.Value IS NULL THEN 1 ELSE 0 END AS IsNullValue
FROM
(
    VALUES (1, CAST(NULL AS nvarchar(20))),
           (2, N''), (3, N' '), (4, N'NULL')
) AS v(ID, Value);
```

| ID | Value | LEN | DATALENGTH | IsNullValue |
|---:|---|---:|---:|---:|
| 1 | NULL | NULL | NULL | 1 |
| 2 | رشتهٔ خالی | 0 | 0 | 0 |
| 3 | یک فاصله | 0 | 2 | 0 |
| 4 | متن NULL | 4 | 8 | 0 |

LEN فاصله‌های انتهایی را در طول محاسبه نمی‌کند، ولی DATALENGTH اندازهٔ بایت مقدار را نشان می‌دهد. در مثال بالا رشته نوع Unicode دارد. این تفاوت‌ها در جست‌وجو و اعتبارسنجی فرم‌های ASP.NET Core به خصوص هنگام فیلد اختیاری یا ورودی خالی اهمیت دارند.

### NULL و نوع داده

```sql
DECLARE @UnknownAge int;
SELECT @UnknownAge AS Value;
```

متغیر DECLARE شده بدون مقدار اولیه NULL دارد. NULL خود یک نوع مستقل قابل تعریف برای ستون نیست. ستون `Age int NULL` می‌تواند مقدار صحیح یا marker مربوط به NULL را نگه دارد. در SQL Server مقایسه NULL با NULL معنای برابری مقدار عددی صفر را ندارد. نوع Data Type، Nullability و Constraintهای دیگر کنار هم دامنهٔ معتبر را تعیین می‌کنند.

### کاربرد مثبت NULL در طراحی

NULL برای ستون اختیاری می‌تواند ابهام ناشی از مقدار ساختگی را کاهش دهد. اگر تاریخ تحویل سفارش هنوز معلوم نیست، `DeliveredAt NULL` بیانگر عدم ثبت تحویل است. تاریخ مصنوعی `19000101` در مدل بدون تعریف صریح می‌تواند گزارش زمانی را خراب کند. در سامانهٔ نوبت‌دهی، وضعیت تاریخ لغو اختیاری می‌تواند NULL باشد و وضعیت Cancelled را ستون جداگانه یا قاعدهٔ مناسب تعیین کند.

در مقابل، ستون‌های Identity، مبلغ الزامی، تاریخ ثبت و شناسهٔ وابستگی اجباری باید طبق نیاز NOT NULL باشند. تمام ستون‌ها را فقط برای راحتی INSERT nullable نکنیم؛ مدل داده باید معنای واقعی ورود اطلاعات را نشان دهد.

---

## ۱۵. منطق دوارزشی و سه‌ارزشی (2VL و 3VL)

در منطق کلاسیک یا Two-Valued Logic، هر گزاره TRUE یا FALSE است. مثال در C#، `5 > 3` نتیجه true و `5 < 3` نتیجه false دارد. اما وقتی پایگاه داده مقدار نامشخص دارد، نتیجهٔ برخی مقایسه‌ها نیز نامشخص است. SQL برای این حالت مقدار منطقی سوم UNKNOWN را در نظر می‌گیرد.

فرض کن برای یک دانشجو سن ثبت نشده است. گزارهٔ «سن دانشجو بیشتر از 20 است» را نمی‌توان با اطلاعات موجود درست یا غلط دانست. شاید سن 19 یا 24 باشد. هر دو احتمال وجود دارند. نتیجه از دید SQL UNKNOWN است.

| Expression | نتیجهٔ منطقی در SQL Server مدرن |
|---|---|
| 5 > 1 | TRUE |
| 5 = 1 | FALSE |
| NULL = 1 | UNKNOWN |
| NULL <> 1 | UNKNOWN |
| NULL > 1 | UNKNOWN |
| NULL = NULL | UNKNOWN |
| NULL <> NULL | UNKNOWN |
| NULL IS NULL | TRUE |
| NULL IS NOT NULL | FALSE |

NULL یک نشانگر داده و UNKNOWN نتیجهٔ منطقی ارزیابی گزاره است. در یک Expression عددی یا متنی، نتیجهٔ NULL ممکن است به عنوان مقدار در ستون خروجی دیده شود؛ در Predicate، وضعیت منطقی مربوط می‌تواند UNKNOWN باشد. T-SQL معمولاً اجازه نمی‌دهد `SELECT NULL = 1` را به‌عنوان ستون Boolean معمولی مانند بعضی زبان‌ها بنویسیم. برای مشاهدهٔ وضعیت دقیق Predicate از CASE استفاده می‌کنیم.

```sql
SELECT CASE
           WHEN NULL = 1 THEN 'TRUE'
           WHEN NOT (NULL = 1) THEN 'FALSE'
           ELSE 'UNKNOWN'
       END AS ComparisonResult;
```

WHEN فقط در صورت TRUE بودن وارد شاخهٔ مربوط می‌شود. در این مورد شرط نخست UNKNOWN است و شرط دوم چون NOT UNKNOWN نیز UNKNOWN است، هیچ‌کدام انتخاب نمی‌شوند و ELSE برابر UNKNOWN نمایش داده می‌شود.

### مقایسهٔ دو مقدار نامعلوم

فرض کن دو مشتری داریم که Region هیچ‌کدام در سیستم ثبت نشده است. از این اطلاعات نمی‌توان نتیجه گرفت هر دو در یک منطقه هستند یا دو منطقهٔ متفاوت. `NULL = NULL` در SQL بنابراین UNKNOWN است. اگر سؤال این باشد که «آیا هر دو ویژگی ثبت نشده‌اند؟»، باید از IS NULL برای هر ستون استفاده کنیم. اگر بخواهیم دو مقدار با رفتار Null-safe تطبیق داده شوند، در بخش‌های بعدی `IS NOT DISTINCT FROM` و روش سازگار نسخه‌های قدیمی را می‌بینیم.

### ANSI_NULLS و نسخه‌های SQL Server

در سیستم‌های قدیمی گزینهٔ SET ANSI_NULLS OFF می‌توانست رفتار مقایسهٔ = و <> با NULL را تغییر دهد. از SQL Server 2017 به بعد ANSI_NULLS همیشه ON است و OFF یک گزینهٔ منسوخ محسوب می‌شود. در تمام مثال‌های این درس، رفتار استاندارد ANSI_NULLS ON را فرض می‌کنیم. برای بررسی مقدار NULL از IS NULL و IS NOT NULL استفاده می‌کنیم تا رفتار به این تنظیم قدیمی وابسته نباشد. [مرجع SET ANSI_NULLS](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-ansi-nulls-transact-sql)

---

## ۱۶. جدول حقیقت کامل AND، OR و NOT در 3VL

در جدول‌های زیر T به معنی TRUE، F به معنی FALSE و U به معنی UNKNOWN است. ایدهٔ اصلی این است که اگر A یا B حتی با اطلاعات ناقص برای تعیین نتیجه کافی باشد، می‌توانیم TRUE یا FALSE قطعی به دست آوریم.

### جدول AND

| A AND B | B=T | B=F | B=U |
|---|---|---|---|
| A=T | T | F | U |
| A=F | F | F | F |
| A=U | U | F | U |

برای AND باید هر دو شرط TRUE باشند. اگر یکی FALSE باشد، نتیجهٔ کل FALSE است حتی اگر دیگری نامعلوم باشد. وقتی A=TRUE و B=UNKNOWN است، نمی‌توان تصمیم قطعی گرفت، پس نتیجه UNKNOWN است.

### جدول OR

| A OR B | B=T | B=F | B=U |
|---|---|---|---|
| A=T | T | T | T |
| A=F | T | F | U |
| A=U | T | U | U |

در OR وجود یک TRUE کافی است. اگر یکی TRUE باشد، نتیجهٔ کل TRUE است حتی اگر شرط دیگر نامعلوم باشد. اگر یکی FALSE و دیگری UNKNOWN باشد، نتیجه UNKNOWN می‌ماند.

### جدول NOT

| A | NOT A |
|---|---|
| T | F |
| F | T |
| U | U |

NOT، UNKNOWN را به TRUE یا FALSE تبدیل نمی‌کند. این قاعده دلیل اصلی رفتار نامنتظرهٔ Queryهای دارای `NOT (Column = NULL)` یا `NOT IN` با اعضای NULL است.

### مثال مرحله‌ای

فرض کن در سامانهٔ آموزشی دانشجو باید نمرهٔ حداقل 12 و وضعیت فعال داشته باشد.

| StudentId | Grade | IsActive | Grade >= 12 | IsActive = 1 | AND |
|---:|---:|---:|---|---|---|
| 1 | 18 | 1 | T | T | T |
| 2 | 8 | 1 | F | T | F |
| 3 | NULL | 1 | U | T | U |
| 4 | NULL | 0 | U | F | F |
| 5 | 15 | NULL | T | U | U |
| 6 | 5 | NULL | F | U | F |

در صورت فیلتر `WHERE Grade >= 12 AND IsActive = 1` تنها دانشجوی اول عبور می‌کند. دانشجوی چهارم به طور قطعی غیرفعال است، بنابراین با وجود نمرهٔ نامعلوم وضعیت AND برابر FALSE است.

```sql
SELECT v.StudentId, v.Grade, v.IsActive,
       CASE WHEN v.Grade >= 12 AND v.IsActive = 1 THEN 'TRUE'
            WHEN NOT (v.Grade >= 12 AND v.IsActive = 1) THEN 'FALSE'
            ELSE 'UNKNOWN' END AS PredicateResult
FROM (VALUES (1,18,1),(2,8,1),(3,NULL,1),
             (4,NULL,0),(5,15,NULL),(6,5,NULL))
     AS v(StudentId, Grade, IsActive);
```

این Query همهٔ سطرها را نشان می‌دهد و وضعیت منطقی هر سطر را محاسبه می‌کند. برای مشاهدهٔ فیلترینگ واقعی می‌توان CASE را حذف و شرط را در WHERE قرار داد. برای OR نیز همین رویکرد مفید است.

### منطق سه‌ارزشی و قوانین جبری

قواعد De Morgan در منطق سه‌ارزشی استاندارد SQL همچنان برقرارند. یعنی `NOT (A AND B)` و `NOT A OR NOT B` جدول حقیقت یکسان دارند. اما قاعدهٔ «A یا نقیض A همیشه TRUE است» برای A=UNKNOWN برقرار نیست؛ `UNKNOWN OR UNKNOWN` همچنان UNKNOWN است. به همین ترتیب A AND NOT A برای A=UNKNOWN، UNKNOWN می‌شود و لزوماً FALSE نیست. این نکته در قیود و فیلترها باید جدی گرفته شود.

---

## ۱۷. رفتار WHERE در دادهٔ واقعی Customers؛ اسکریپت سوم جلسه

دیتابیس آموزش دارای 91 مشتری است. ستون Region از نوع nvarchar(15) NULL می‌تواند منطقهٔ جغرافیایی (مانند شمال، مرکز یا جنوب) داشته باشد یا منطقه هنوز مشخص نشده باشد.

### شمارش وضعیت Region پیش از نوشتن فیلتر

```sql
SELECT Region, COUNT(*) AS CustomerCount
FROM dbo.Customers
GROUP BY Region
ORDER BY CustomerCount DESC;
```

| Region | تعداد مشتری در دادهٔ آغازین |
|---|---:|
| NULL | 59 |
| مرکز | 16 |
| غرب | 8 |
| شمال | 7 |
| جنوب | 1 |
| مجموع | 91 |

این شمارش از گروه‌بندی رکوردهای دادهٔ اصلی به دست می‌آید. دادهٔ مشتری 67 در شهر بوشهر دارای Region=جنوب است. Region با State و City فرق دارد؛ ممکن است State نام استان و City نام شهر داشته باشد ولی Region نامعلوم باشد. برای مثال مشتری 29 در بیرجند، استان خراسان جنوبی دارد ولی Region او NULL است. بنابراین نباید صرفاً از وجود کلمهٔ «جنوب» در State نتیجه بگیریم که Region او مقدار جنوب دارد؛ معیار گزارش باید مشخص باشد.

### فیلتر ۱: منطقهٔ جنوب

```sql
SELECT CustomerID, State, Region, City
FROM dbo.Customers
WHERE Region = N'جنوب';
```

این Query فقط یک سطر برمی‌گرداند: CustomerID=67، State=بوشهر، Region=جنوب و City=بوشهر. 31 مشتری با Region معلوم دیگر FALSE و 59 مشتری با Region=NULL نتیجهٔ UNKNOWN دارند و وارد خروجی نمی‌شوند.

### فیلتر ۲: منطقه‌ای به جز جنوب

```sql
SELECT CustomerID, State, Region, City
FROM dbo.Customers
WHERE Region <> N'جنوب';
```

در نگاه اول ممکن است فکر کنیم نتیجه 91 - 1 = 90 خواهد شد. اما WHERE نتیجهٔ UNKNOWN را نیز حذف می‌کند. از 32 مشتری دارای Region معلوم، 31 مشتری دارای منطقه غیر از جنوب هستند. تعداد 59 مشتری بدون منطقهٔ مشخص پذیرفته نمی‌شوند. بنابراین خروجی واقعی در دادهٔ اصلی **31 سطر** است.

| دسته | تعداد | Region = N'جنوب' | Region <> N'جنوب' |
|---|---:|---|---|
| جنوب | 1 | TRUE | FALSE |
| سایر مناطق معلوم | 31 | FALSE | TRUE |
| Region نامعلوم | 59 | UNKNOWN | UNKNOWN |

این تفاوت به معنی خطا در SQL Server یا گم شدن داده نیست. نتیجه از قواعد منطقی SQL می‌آید. معنای نیازمندی می‌تواند یکی از این دو حالت باشد: «مشتریانی که می‌دانیم در منطقهٔ معلومِ غیرجنوب هستند» یا «همهٔ مشتریان به جز آنان که صریحاً منطقهٔ جنوب دارند». Query اول نامساوی برای خواستهٔ اول مناسب است و برای خواستهٔ دوم باید NULL را نیز لحاظ کنیم.

### فیلتر ۳: مقایسهٔ نامعتبر از نظر معنایی با = NULL

```sql
SELECT CustomerID, State, Region, City
FROM dbo.Customers
WHERE Region = NULL;
```

این Query از نظر Syntax پذیرفتنی است ولی با ANSI_NULLS ON هیچ سطری برنمی‌گرداند. حتی برای مشتریان Region=NULL، گزارهٔ NULL = NULL نتیجه UNKNOWN دارد. عبارت NOT نیز آن را درست نمی‌کند.

```sql
SELECT CustomerID, State, Region, City
FROM dbo.Customers
WHERE NOT (Region = NULL);
```

در اسکریپت اولیه پرانتز دور خود Region آمده بود؛ برای بیان دقیق مفهوم، در نسخهٔ آموزشی کل گزارهٔ `Region = NULL` را داخل پرانتز نوشته‌ایم. نتیجهٔ مقایسه برای تمام سطرها UNKNOWN و NOT UNKNOWN نیز UNKNOWN است. خروجی صفر سطر خواهد بود.

### فیلتر ۴: IS NULL و IS NOT NULL

اگر واقعاً قصد داریم وجود یا فقدان مقدار را بررسی کنیم:

```sql
SELECT CustomerID, State, Region, City
FROM dbo.Customers
WHERE Region IS NULL;

SELECT CustomerID, State, Region, City
FROM dbo.Customers
WHERE Region IS NOT NULL;
```

Query اول 59 و Query دوم 32 سطر می‌دهد. IS NULL یک Predicate برای بررسی marker مربوط به مقدار ناموجود است و بر خلاف مقایسهٔ = NULL فقط TRUE یا FALSE تولید می‌کند. جمع تعداد دو مجموعه برابر کل 91 سطر است.

### فیلتر ۵: غیر جنوب شامل موارد نامعلوم

```sql
SELECT CustomerID, State, Region, City
FROM dbo.Customers
WHERE Region <> N'جنوب'
   OR Region IS NULL;
```

در این حالت همهٔ 31 مشتری منطقه معلوم غیرجنوب و 59 مشتری نامعلوم پذیرفته می‌شوند؛ مجموع 90 سطر. تنها مشتری Region=جنوب یعنی 67 رد می‌شود. در سطر دارای NULL، بخش اول UNKNOWN و بخش دوم TRUE است؛ طبق جدول OR، نتیجه نهایی TRUE خواهد بود.

| شرط | تعداد نتیجه روی دادهٔ اولیه |
|---|---:|
| Region = N'جنوب' | 1 |
| Region <> N'جنوب' | 31 |
| Region = NULL | 0 |
| NOT (Region = NULL) | 0 |
| Region IS NULL | 59 |
| Region IS NOT NULL | 32 |
| Region <> N'جنوب' OR Region IS NULL | 90 |

### مثال NOT IN و دادهٔ نامعلوم

اگر بنویسیم:

```sql
SELECT CustomerID, Region FROM dbo.Customers
WHERE Region NOT IN (N'جنوب', NULL);
```

هیچ مشتری‌ای برنمی‌گردد. مشتری دارای جنوب FALSE در NOT IN می‌گیرد. Regionهای دیگر در مقایسه با NULL نمی‌توانند عدم عضویت قطعی را تأیید کنند. Region=NULL نیز UNKNOWN است. برای رد کردن مناطق مشخص و حفظ موارد نامعلوم، فهرست بدون NULL و شرط IS NULL را جدا بنویس. در Subqueryها نیز NOT EXISTS می‌تواند برای نفی وجود تطبیق با تعریف صحیح Predicate مناسب باشد.

---

## ۱۸. NULL و مرتب‌سازی (بخش پیوند ORDER BY با 3VL)

مقایسهٔ `NULL > 1` UNKNOWN می‌شود ولی ORDER BY برای تشکیل ترتیب خروجی باید موقعیت مشخصی برای NULLها داشته باشد. SQL Server NULL را در مرتب‌سازی پایین‌ترین مقدار در نظر می‌گیرد. بنابراین در ASC ابتدا NULL و در DESC انتها NULL قرار می‌گیرد.

```sql
SELECT EmployeeID, Region, City FROM dbo.Employees
ORDER BY Region ASC, EmployeeID ASC;

SELECT EmployeeID, Region, City FROM dbo.Employees
ORDER BY Region DESC, EmployeeID ASC;
```

در نسخهٔ ASC چهار کارمند دارای Region=NULL یعنی 5، 6، 7 و 9 ابتدا خواهند بود. در نسخهٔ DESC این گروه در انتها قرار می‌گیرد. سایر Regionها با Collation مرتب می‌شوند. در هر دو حالت معیار EmployeeID ترتیب داخلی سطرهای هم‌Region را تعیین می‌کند.

### اگر می‌خواهیم NULLها همیشه آخر باشند

SQL Server در T-SQL معمول گزینهٔ صریح `NULLS LAST` مشابه بعضی موتورهای دیگر ندارد. می‌توان با CASE اولویت ایجاد کرد.

```sql
SELECT EmployeeID, Region, City
FROM dbo.Employees
ORDER BY CASE WHEN Region IS NULL THEN 1 ELSE 0 END ASC,
         Region ASC,
         EmployeeID ASC;
```

CASE برای منطقه معلوم عدد 0 و برای NULL عدد 1 می‌دهد. ابتدا تمام مقادیر معلوم مرتب می‌شوند و بعد گروه NULLها می‌آید. معیار دوم Region را مطابق Collation مرتب می‌کند و معیار سوم تساوی را حل می‌کند. اگر می‌خواهیم مرتب‌سازی تاریخ تحویل صعودی باشد ولی سفارش‌های بدون تاریخ تحویل آخر دیده شوند نیز همین تکنیک مفید است.

روش دیگر استفاده از ISNULL با مقدار جایگزین برای Sort است، ولی باید مراقب بود مقدار جایگزین با دادهٔ معتبر برخورد یا دامنهٔ نوع را تغییر ندهد. CASE صریح مشخص می‌کند چرا گروه NULL جدا قرار گرفته است. برای Query بزرگ، Expression در ORDER BY ممکن است نیازمند Sort باشد؛ در طراحی فیزیکی بر اساس بار کار تصمیم می‌گیریم.

### DISTINCT، GROUP BY و NULL

با وجود اینکه `NULL = NULL` در مقایسهٔ عادی UNKNOWN است، در DISTINCT و GROUP BY مقادیر NULL معمولاً در یک گروه قرار می‌گیرند. در مثال Region جدول Customers، نتیجهٔ `SELECT DISTINCT Region FROM dbo.Customers` شامل 5 مقدار متمایز است، یکی از آن‌ها NULL است. COUNT(DISTINCT Region) مقادیر غیر NULL را می‌شمارد و در دادهٔ اولیه 4 نتیجه دارد.

```sql
SELECT COUNT(*) AS TotalCustomers,
       COUNT(Region) AS KnownRegions,
       COUNT(DISTINCT Region) AS DistinctKnownRegions
FROM dbo.Customers;
```

| TotalCustomers | KnownRegions | DistinctKnownRegions |
|---:|---:|---:|
| 91 | 32 | 4 |

COUNT(*) تعداد سطرها را می‌شمارد حتی اگر بعضی ستون‌ها NULL باشند؛ COUNT(Region) فقط سطرهای دارای مقدار Region غیر NULL را می‌شمارد. این تفاوت در گزارش کیفیت داده بسیار مهم است.

---

## ۱۹. رفتار CHECK Constraint در برابر 3VL

در Query WHERE تنها TRUE عبور می‌کند. در CHECK Constraint، موتور از درج یا تغییر سطری که شرطش FALSE باشد جلوگیری می‌کند. نتیجهٔ TRUE و در شرایط معمول UNKNOWN می‌تواند توسط CHECK پذیرفته شود. برای اجباری کردن یک ستون، NOT NULL نیز باید تعریف شود. این رفتار در صفحهٔ 11 درس اهمیت ویژه دارد.

### آزمایش Score با مقدار nullable

اسکریپت سوم جلسه یک جدول با Score و Check Positive دارد. ما نمونهٔ مشابهی را با جدول موقت آزمایشی می‌سازیم تا دیتابیس فروش تغییر نکند.

```sql
DROP TABLE IF EXISTS #ChkConstraint06;
GO
CREATE TABLE #ChkConstraint06
(
    ID int IDENTITY(1,1) NOT NULL PRIMARY KEY,
    Family nvarchar(100) NULL,
    Score int NULL CHECK (Score >= 0)
);
GO
INSERT INTO #ChkConstraint06 (Family, Score) VALUES (N'سعیدی', 100);
INSERT INTO #ChkConstraint06 (Family) VALUES (N'پرتوی');
GO
-- Intentional constraint error, execute separately:
-- INSERT INTO #ChkConstraint06 (Family, Score) VALUES (N'احمدی', -10);
GO
SELECT ID, Family, Score FROM #ChkConstraint06 ORDER BY ID;
```

| ورود | نتیجهٔ Score >= 0 | رفتار CHECK |
|---|---|---|
| Score=100 | TRUE | قبول |
| Score=NULL | UNKNOWN | قبول چون Score اجازهٔ NULL دارد |
| Score=-10 | FALSE | رد |

جدول دو رکورد اول را نگه می‌دارد. درج سوم اگر جدا اجرا شود خطای CHECK Constraint می‌دهد و رکورد منفی وارد جدول نمی‌شود. ممکن است Identity در درج ناموفق تخصیص داده شده و در درج بعدی شکاف ایجاد شود؛ در جلسهٔ سوم رفتار تولید شناسه را بررسی کردیم.

حال همین شرط را به WHERE می‌بریم.

```sql
SELECT ID, Family, Score
FROM #ChkConstraint06
WHERE Score >= 0
ORDER BY ID;
```

فقط رکورد سعیدی با Score=100 برمی‌گردد. رکورد پرتوی در جدول معتبر و موجود است ولی به دلیل UNKNOWN بودن گزاره در WHERE نمایش داده نمی‌شود. CHECK و WHERE روی UNKNOWN به دو شیوهٔ متفاوت تصمیم می‌گیرند و این تفاوت در طراحی باید روشن باشد.

### الزام کامل دامنه

اگر نیاز واقعی دانشگاه این است که هر نمرهٔ نهایی الزامی و بین 0 تا 20 باشد، ساختار زیر مناسب است.

```sql
CREATE TABLE #FinalScore06
(
    StudentID int NOT NULL PRIMARY KEY,
    Grade decimal(4,2) NOT NULL CHECK (Grade BETWEEN 0 AND 20)
);

INSERT INTO #FinalScore06 (StudentID, Grade) VALUES (1, 18.5);
-- Rejected: NULL is not allowed.
-- INSERT INTO #FinalScore06 VALUES (2, NULL);
-- Rejected: 25 is outside the defined interval.
-- INSERT INTO #FinalScore06 VALUES (3, 25);
```

`CHECK (Grade BETWEEN 0 AND 20)` دامنهٔ مقدارهای معلوم را کنترل و NOT NULL الزام وجود مقدار را تضمین می‌کند. اگر نمره تا پایان ترم اختیاری است، می‌توان Grade را nullable تعریف کرد و CHECK همان بازه را برای مقادیر معلوم نگه داشت. انتخاب nullability به چرخهٔ حیات داده بستگی دارد.

### CHECK بین چند ستون و UNKNOWN

فرض کن برای محصول تخفیف Price و DiscountAmount داریم. قاعدهٔ `CHECK (DiscountAmount <= Price)` اگر یکی از این مقادیر NULL باشد ممکن است UNKNOWN بدهد و رکورد پذیرفته شود. اگر هر دو اجباری هستند، NOT NULL برای هر دو تعریف می‌شود. اگر DiscountAmount NULL به معنی «هنوز تعیین نشده» باشد، شاید پذیرش UNKNOWN در مرحلهٔ اولیه درست باشد. قیود را مطابق وضعیت معتبر محصول و قواعد کسب‌وکار تعریف می‌کنیم، نه صرفاً الگویی از روی نام ستون. [رفتار CHECK و NULL در مستندات Microsoft](https://learn.microsoft.com/en-us/sql/relational-databases/tables/unique-constraints-and-check-constraints)

```sql
DROP TABLE #ChkConstraint06;
DROP TABLE #FinalScore06;
```

---

## ۲۰. ISNULL Function، جایگزینی مقدار ناموجود هنگام اجرای Query

ISNULL در SQL Server یک تابع Scalar است که دو ورودی می‌گیرد. اگر ورودی اول NULL باشد، مقدار جایگزین را برمی‌گرداند؛ در غیر این صورت خود مقدار اول را برمی‌گرداند.

```text
ISNULL(check_expression, replacement_value)
```

این تابع در SELECT، WHERE، ORDER BY و محاسبات قابل استفاده است. باید توجه کنیم `IS NULL` یک Predicate برای آزمون نبود مقدار است و `ISNULL` یک Function برای ساخت مقدار خروجی. از نظر Syntax و معنی دو ابزار متفاوت‌اند.

### نمونهٔ متغیر از اسکریپت 3VL

```sql
DECLARE @str1 varchar(100) = NULL;
SELECT ISNULL(@str1, 'AAAAAAAAAAA') AS Result;
GO

DECLARE @str1 varchar(100) = 'Training';
SELECT ISNULL(@str1, 'AAAAAAAAAAA') AS Result;
```

خروجی Batch اول `AAAAAAAAAAA` و Batch دوم `Training` خواهد بود. طول متغیر 100 بایت ظرفیت لازم را برای هر دو مقدار دارد. ISNULL مقدار ورودی و ستون حقیقی Database را تغییر نمی‌دهد؛ فقط نتیجهٔ Expression را برمی‌گرداند. بعد از اولین SELECT اگر `SELECT @str1` را در همان Batch اجرا کنیم، متغیر هنوز NULL است، مگر اینکه نتیجه را مجدداً با SET یا SELECT assignment در آن قرار داده باشیم.

### استفاده در SELECT برای نمایش اطلاعات

```sql
SELECT CustomerID, City,
       Region AS OriginalRegion,
       ISNULL(Region, N'نامشخص') AS DisplayRegion
FROM dbo.Customers
ORDER BY CustomerID;
```

59 مشتری دارای مقدار NULL در Region، در DisplayRegion متن «نامشخص» دریافت می‌کنند. ستون OriginalRegion آن‌ها همچنان NULL است. چون Region nvarchar(15) است، متن جایگزین در این ظرفیت قرار می‌گیرد. کاربر UI به جای سلول فاقد مقدار یک Label واضح مشاهده می‌کند. به طور مشابه می‌توان تاریخ تحویل نامعلوم را در لایهٔ نمایش با قالب مناسب نشان داد، ولی نوع تاریخ را نباید با یک رشتهٔ ناسازگار به‌وسیلهٔ ISNULL جایگزین کرد.

### تفاوت NULL و رشتهٔ خالی

```sql
SELECT v.ID, v.Region,
       ISNULL(v.Region, N'نامشخص') AS DisplayRegion
FROM (VALUES (1, CAST(NULL AS nvarchar(20))), (2, N''), (3, N'غرب')) AS v(ID, Region);
```

سطر 1 به «نامشخص»، سطر 2 به همان رشتهٔ خالی و سطر 3 به «غرب» تبدیل می‌شود. ISNULL تنها marker مربوط به NULL را بررسی می‌کند. اگر قاعدهٔ برنامه رشتهٔ خالی را نیز به عنوان اطلاعات ثبت‌نشده تعریف کند، باید آن قاعده را جدا بیان کنیم.

```sql
SELECT ISNULL(NULLIF(N'', N''), N'نامشخص') AS EmptyTreatedAsMissing;
```

NULLIF وقتی دو Expression برابرند NULL برمی‌گرداند؛ در غیر این صورت مقدار اول را حفظ می‌کند. در مثال بالا رشتهٔ خالی ابتدا به NULL تبدیل شده و پس از آن ISNULL مقدار نمایشی تولید می‌کند. از NULLIF و Trim برای تبدیل ورودی خام فقط زمانی استفاده می‌کنیم که رشتهٔ خالی یا فاصله واقعاً معادل مقدار ناموجود تعریف شده باشد.

---

## ۲۱. ISNULL در WHERE و تغییر معنی شرط، روی دادهٔ واقعی

در اسکریپت سوم بعد از مشاهدهٔ رفتار NULL، دو مثال مهم با ISNULL برای Region آمده‌اند.

### مثال اول: جایگزینی NULL با رشتهٔ خالی قبل از مقایسه

```sql
SELECT CustomerID, State, Region, City
FROM dbo.Customers
WHERE ISNULL(Region, N'') <> N'جنوب';
```

در این Query اگر Region=NULL باشد، تابع مقدار رشتهٔ خالی را برمی‌گرداند. رشتهٔ خالی با جنوب متفاوت است، پس شرط TRUE می‌شود و آن مشتری نیز وارد نتیجه خواهد شد. برای Region=جنوب، خود مقدار جنوب باقی می‌ماند و مقایسهٔ نامساوی FALSE می‌شود. 31 مشتری منطقه معلوم غیرجنوب و 59 مشتری فاقد منطقه در مجموع 90 سطر نتیجه دارند.

در این داده و برای مقایسهٔ مورد بحث، نتیجه با شکل زیر معادل است.

```sql
SELECT CustomerID, State, Region, City
FROM dbo.Customers
WHERE Region <> N'جنوب'
   OR Region IS NULL;
```

فرم دوم معنی Predicate را مستقیم‌تر بیان می‌کند. وقتی تابع ISNULL روی ستون Index شده در شرط WHERE اعمال می‌شود، موتور ممکن است نتواند از مسیر جست‌وجوی مستقیم همان کلید استفاده کند، مگر بازنویسی مناسب یا Indexed Computed Column وجود داشته باشد. فرم OR می‌تواند در بعضی شرایط فرصت بهتری برای دسترسی به مقادیر از Index فراهم کند؛ انتخاب واقعی Plan به حجم داده، آمار و Index وابسته است.

### مثال دوم: جایگزینی NULL با خود جنوب قبل از مقایسه

```sql
SELECT CustomerID, State, Region, City
FROM dbo.Customers
WHERE ISNULL(Region, N'جنوب') = N'جنوب';
```

این Query از نظر ظاهری تلاش می‌کند منطقهٔ جنوب را پیدا کند، اما در واقع تمام Regionهای نامعلوم را نیز موقتاً جنوب فرض می‌کند. یک مشتری واقعی جنوب و 59 مشتری بدون منطقه پذیرفته می‌شوند؛ خروجی 60 سطر است. مقدار Region در SELECT همچنان NULL نشان داده می‌شود، چون تابع فقط در Predicate استفاده شده است.

| Region واقعی | ISNULL(Region,N'') <> N'جنوب' | ISNULL(Region,N'جنوب') = N'جنوب' |
|---|---|---|
| جنوب | FALSE | TRUE |
| غرب، شمال، مرکز | TRUE | FALSE |
| NULL | TRUE | TRUE |

Query دوم تنها هنگامی پاسخ درست است که نیاز کسب‌وکار «مشتری منطقهٔ جنوب یا مشتری فاقد منطقه» باشد. اگر فقط مشتریان واقعاً جنوب را می‌خواهیم باید `WHERE Region = N'جنوب'` بنویسیم. برای گزارهٔ «جنوب یا نامعلوم» می‌توان شکل زیر را بدون تابع نیز بیان کرد.

```sql
SELECT CustomerID, State, Region, City
FROM dbo.Customers
WHERE Region = N'جنوب' OR Region IS NULL;
```

در هر دو مثال تغییری در خود Customers ایجاد نمی‌شود. استفاده از تابع در SELECT یا WHERE به معنای پاک‌سازی دائمی اطلاعات نامعلوم نیست. اصلاح دائمی داده با UPDATE فقط وقتی انجام می‌شود که مقدار صحیح مشخص و قاعدهٔ مهاجرت داده تأیید شده باشد.

---

## ۲۲. نوع خروجی ISNULL و خطاهای تبدیل داده

تابع ISNULL معمولاً نوع دادهٔ ورودی اول را در نتیجه حفظ می‌کند. مقدار Replacement باید به نوع ورودی اول قابل تبدیل باشد. اگر ورودی اول یک literal NULL بدون نوع صریح باشد، نوع ورودی جایگزین می‌تواند نوع نتیجه را تعیین کند. این ویژگی در طول رشته یا دقت عددی به ویژه مهم است.

### کوتاه شدن رشته (Truncation)

```sql
DECLARE @ShortText varchar(3) = NULL;
SELECT ISNULL(@ShortText, 'Unknown') AS TruncatedFallback;
SELECT ISNULL(CAST(@ShortText AS varchar(30)), 'Unknown') AS FullFallback;
```

خروجی اول `Unk` و دومی `Unknown` است. علت، حفظ نوع varchar(3) ورودی اول و تبدیل مقدار جایگزین به همان نوع است. در حالت دوم ظرفیت را قبل از ISNULL به 30 افزایش دادیم. در نام‌های فارسی نیز باید نوع Unicode و طول کافی را رعایت کنیم.

```sql
DECLARE @City nvarchar(4) = NULL;
SELECT ISNULL(@City, N'نامشخص') AS ShortFallback,
       ISNULL(CAST(@City AS nvarchar(30)), N'نامشخص') AS FullFallback;
```

خروجی ShortFallback می‌تواند تنها چهار Code Unit اول متن باشد؛ در FullFallback ظرفیت کافی محیا است. نام مستعار ستونی مانند `DisplayCity` به خودی خود طول و نوع Expression را تغییر نمی‌دهد. نوع NULLهای ورودی و مقدار جایگزین را هم‌زمان بررسی کن.

### نمونهٔ عددی و تبدیل نامعتبر

```sql
DECLARE @Score int = NULL;
SELECT ISNULL(@Score, 0) AS ScoreValue;
-- Invalid if executed: result type is int.
-- SELECT ISNULL(@Score, N'نامشخص');
```

نمونهٔ دوم به دلیل تبدیل متن غیرعددی به int می‌تواند خطا دهد. اگر هدف گزارش انسانی نمایش کلمهٔ «نامشخص» است، ابتدا مقدار عددی را برای نمایش به رشتهٔ Unicode تبدیل می‌کنیم.

```sql
DECLARE @Score int = NULL;
SELECT ISNULL(CONVERT(nvarchar(30), @Score), N'نامشخص') AS ScoreText;
```

اکنون خروجی نوع nvarchar دارد. این Column برای نمایش است؛ برای محاسبات عددی بهتر است مقدار عددی اولیه نیز با نوع مناسب نگه داشته شود.

### مثال‌های literal NULL و دقت اعشاری

```sql
SELECT ISNULL(NULL, N'نامشخص') AS LiteralFallback;
SELECT ISNULL(CAST(NULL AS decimal(8,2)), 12.345) AS RoundedFallback;
```

دومی نوع decimal(8,2) ورودی اول را حفظ و 12.345 را به دقت دو رقم اعشار تبدیل می‌کند؛ نتیجه معمولاً 12.35 است. اگر مقدار خارج از دامنهٔ decimal باشد، Overflow ممکن است رخ دهد. نوع Data Type و Precision را در دنیای مالی مستقیم بررسی کن. [مرجع ISNULL](https://learn.microsoft.com/en-us/sql/t-sql/functions/isnull-transact-sql)

### مقایسهٔ ISNULL، COALESCE، NULLIF و CASE

اگر بخواهیم از اولین مقدار معلوم بین چند ویژگی استفاده کنیم:

```sql
SELECT COALESCE(NULL, NULL, N'نامشخص') AS FirstKnownValue;
SELECT ISNULL(NULLIF(N'', N''), N'نامشخص') AS MissingText;
```

COALESCE از چند Expression اولین مقدار غیر NULL را برمی‌گرداند. ISNULL تنها دو آرگومان دارد. COALESCE طبق قواعد CASE نوع دارای اولویت بالاتر را تعیین می‌کند و ممکن است به دلیل بازنویسی CASE برخی Expressionها را بیش از یک بار ارزیابی کند. ISNULL و COALESCE همچنین در Metadata nullability اختلاف‌هایی دارند که برای Computed Column و Key Constraint مهم است.

| موضوع | ISNULL | COALESCE |
|---|---|---|
| تعداد آرگومان | دقیقاً دو | چند مقدار |
| نتیجه | اول اگر معلوم؛ در غیر این صورت دوم | نخستین مقدار معلوم |
| نوع خروجی | معمولاً نوع ورودی اول | قواعد Type Precedence مربوط به Expressionها |
| استاندارد | تابع اختصاصی رایج SQL Server | Expression استاندارد SQL |
| نکته | امکان کوتاه شدن Replacement به طول اول | امکان تبدیل به نوع با اولویت بالاتر و خطای تبدیل |

```sql
SELECT ISNULL(CAST(NULL AS varchar(3)), 'Unknown') AS A,
       COALESCE(CAST(NULL AS varchar(3)), 'Unknown') AS B;
```

در این نمونه A برابر Unk و B برابر Unknown است؛ چون برای هر دو Expression از varchar استفاده شده ولی COALESCE نوع و طول مناسب نتیجه را طبق قواعد CASE تعیین می‌کند. برای حالت‌های پیچیدهٔ چند نوع داده، CAST صریح به نوع مورد نیاز روش روشن‌تری است. [COALESCE در T-SQL](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/coalesce-transact-sql)

CASE امکان تعیین چند حالت معنایی را نیز فراهم می‌کند.

```sql
SELECT CustomerID,
       CASE WHEN Region IS NULL THEN N'منطقه ثبت نشده'
            WHEN Region = N'جنوب' THEN N'منطقه جنوب'
            ELSE N'سایر مناطق' END AS RegionStatus
FROM dbo.Customers;
```

در این نمونه، مقدار ناموجود با جنوب یا سایر مناطق یکی فرض نمی‌شود و هر کدام Label مشخص دارند.

---

## ۲۳. NULL در محاسبات حقوق و پاداش؛ اسکریپت AggFunc

در بسیاری از محاسبات scalar، اگر یکی از عملوندها NULL باشد، نتیجه NULL خواهد بود. برای درک مسئله، جدول فرضی حقوق کارمندان را همانند اسکریپت آموزشی با چهار سطر ایجاد می‌کنیم. نسخهٔ موقت نمونه را انتخاب کرده‌ایم تا نیاز به حذف جدول‌های واقعی یا تغییر دادهٔ فروش نباشد.

```sql
DROP TABLE IF EXISTS #AggFunc06;
GO
CREATE TABLE #AggFunc06
(
    ID int IDENTITY(1,1) NOT NULL PRIMARY KEY,
    EmpName nvarchar(100) NULL,
    Salary int NULL,
    Bonus int NULL
);
GO
INSERT INTO #AggFunc06 (EmpName, Salary, Bonus)
VALUES (N'A', 100, 60),
       (N'B', 90, 80),
       (N'C', 100, NULL),
       (N'D', 250, NULL);
SELECT * FROM #AggFunc06 ORDER BY ID;
```

| EmpName | Salary | Bonus |
|---|---:|---:|
| A | 100 | 60 |
| B | 90 | 80 |
| C | 100 | NULL |
| D | 250 | NULL |

می‌خواهیم کارمندانی را بیابیم که مجموع حقوق و پاداش بالای 150 دارند. اول باید معنی پاداش NULL مشخص باشد؛ آیا هنوز محاسبه نشده یا به معنی نداشتن پاداش است؟ این دو مسئله متفاوت‌اند.

### حالت اول: محاسبه بدون فرض جایگزین

```sql
SELECT ID, EmpName, Salary, Bonus,
       Salary + Bonus AS TotalPay
FROM #AggFunc06;
```

| کارمند | Salary + Bonus | TotalPay > 150 |
|---|---:|---|
| A | 160 | TRUE |
| B | 170 | TRUE |
| C | NULL | UNKNOWN |
| D | NULL | UNKNOWN |

```sql
SELECT * FROM #AggFunc06
WHERE Salary + Bonus > 150;
```

فقط A و B پیدا می‌شوند. حتی D که Salary=250 دارد، چون Bonus=NULL و مجموع آن UNKNOWN است، از WHERE عبور نمی‌کند. این نتیجه برای گزارشی که فقط مجموع کاملاً ثبت‌شدهٔ حقوق و پاداش را می‌خواهد مناسب است.

### حالت دوم: فرض NULL به معنی پاداش صفر

فرض می‌کنیم قانون سیستم می‌گوید پاداش ثبت‌نشده در این گزارش صفر در نظر گرفته شود.

```sql
SELECT ID, EmpName, Salary, Bonus,
       Salary + ISNULL(Bonus, 0) AS TotalPay
FROM #AggFunc06
WHERE Salary + ISNULL(Bonus, 0) > 150;
```

| کارمند | پاداش محاسباتی | مجموع حقوق | نتیجه |
|---|---:|---:|---|
| A | 60 | 160 | قبول |
| B | 80 | 170 | قبول |
| C | 0 | 100 | رد |
| D | 0 | 250 | قبول |

اکنون A، B و D در نتیجه هستند. اگر Salary نیز NULL باشد، هنوز جمع نتیجه NULL خواهد شد؛ در این Query تنها Bonus را مدیریت کرده‌ایم. نباید هر دو ستون را به صورت خودکار صفر کنیم مگر اینکه معنای NULL در هر کدام چنین باشد. حقوق نامعلوم ممکن است به معنی دادهٔ ناقص مالی باشد و صفر فرض کردن آن باعث گزارش غلط شود.

### بررسی رویکرد دو Query و ادغام نتیجه

اسکریپت ورودی در پایان، ایدهٔ اجرای چند خروجی و ادغام آن‌ها را مطرح می‌کند.

```sql
SELECT * FROM #AggFunc06 WHERE Salary + Bonus > 150;
SELECT * FROM #AggFunc06 WHERE Salary > 150 OR Bonus > 150;
```

در دادهٔ چهارسطری فعلی Query اول A و B و Query دوم D را می‌دهد. ادغام دو مجموعه در این نمونه به A، B و D می‌رسد. اما برای دادهٔ عمومی، شرط دوم لزوماً معادل قاعدهٔ «پاداش NULL را صفر کن» نیست. اگر حقوق 200 و پاداش -100 در سیستم مجاز باشد، `Salary > 150` برقرار است ولی مجموع 100 است. اگر Salary=NULL و Bonus=200 باشد، Query دوم آن را می‌پذیرد اما `Salary + ISNULL(Bonus,0)` همچنان NULL است. همچنین اگر سطری در هر دو نتیجه باشد، ادغام با UNION ALL آن را تکرار می‌کند.

برای حفظ معنا در فرض Salary معلوم و Bonus اختیاری، می‌توان معادل روشن زیر را استفاده کرد.

```sql
SELECT * FROM #AggFunc06
WHERE (Bonus IS NOT NULL AND Salary + Bonus > 150)
   OR (Bonus IS NULL AND Salary > 150);
```

در این Query حالت Bonus معلوم و نامعلوم به صورت صریح جدا شده است. با فرض نوع عددی مناسب و بدون سرریز، معادل `Salary + ISNULL(Bonus, 0) > 150` بوده و Salary=NULL همچنان از شرط عبور نمی‌کند. اگر نیاز واقعی اجازهٔ پاداش نامعلوم و حداقل حقوق تضمین‌شده را دارد، باید گزاره را بر اساس همان تعریف مستقل تنظیم کنیم. SQL مساوی بودن خروجی روی یک مجموعهٔ کوچک را به عنوان دلیل هم‌ارزی منطقی برای همهٔ داده‌ها تضمین نمی‌کند.

### تفاوت جمع سطری و تابع جمع تجمعی

نام جدول AggFunc در نمونهٔ آموزشی به Aggregate Functionها اشاره دارد، اما عبارت Salary + Bonus محاسبهٔ **داخل یک سطر** است و SUM یک Aggregate روی **چند سطر** است. رفتار آن‌ها با NULL فرق می‌کند.

```sql
SELECT SUM(Bonus) AS SumOfKnownBonus,
       AVG(CAST(Bonus AS decimal(10,2))) AS AvgKnownBonus,
       AVG(CAST(ISNULL(Bonus,0) AS decimal(10,2))) AS AvgAssumingZero,
       COUNT(*) AS EmployeeCount,
       COUNT(Bonus) AS KnownBonusCount
FROM #AggFunc06;
```

| ستون خروجی | مقدار | دلیل |
|---|---:|---|
| SumOfKnownBonus | 140 | 60 + 80؛ SUM مقادیر NULL را کنار می‌گذارد |
| AvgKnownBonus | 70 | میانگین دو مقدار معلوم |
| AvgAssumingZero | 35 | میانگین چهار مقدار 60، 80، 0، 0 |
| EmployeeCount | 4 | تعداد تمام سطرها |
| KnownBonusCount | 2 | تعداد پاداش‌های غیر NULL |

اگر کل مجموعه بدون مقدار باشد، SUM و AVG معمولاً NULL می‌دهند، ولی COUNT(expression) صفر است. تفاوت میانگین 70 و 35 نمونهٔ بسیار مهمی است که نشان می‌دهد ISNULL داخل Aggregate می‌تواند سطح تحلیل و معنای گزارش را عوض کند. وقتی یک شاخص مالی یا آماری تعریف می‌کنیم، باید بپرسیم میانگین فقط بین افراد دارای مقدار معلوم است یا بین همهٔ افراد با فرض صفر؟

```sql
SELECT SUM(Salary + Bonus) AS SumOfCompletePay,
       SUM(Salary + ISNULL(Bonus, 0)) AS SumAssumingNoMissingBonus
FROM #AggFunc06;
```

در دادهٔ نمونه، SumOfCompletePay برابر 330 (160+170) و SumAssumingNoMissingBonus برابر 680 (160+170+100+250) است. چون جمع Scalar روی سطرهای C و D به NULL منتهی می‌شود، SUM بیرونی آن‌ها را نادیده می‌گیرد. با ISNULL روی Bonus قبل از جمع سطری، هر چهار حقوق در مجموع شمارش می‌شوند. این تفاوت در گزارش حقوق و سود واقعی است و باید سیاست گزارش روشن باشد.

```sql
DROP TABLE #AggFunc06;
```

---

## ۲۴. مقایسهٔ NULL-safe در SQL Server 2022 و نسخه‌های دیگر

برای مقایسهٔ دو مقدار که ممکن است NULL باشند، گاهی نیاز داریم حالت «هر دو ناموجود» را یکسان در نظر بگیریم. از SQL Server 2022 عملگر `IS [NOT] DISTINCT FROM` برای چنین مقایسه‌هایی معرفی شده است و به‌جای UNKNOWN نتیجهٔ TRUE یا FALSE قطعی تولید می‌کند.

```sql
SELECT v.ID, v.A, v.B,
       CASE WHEN v.A IS NOT DISTINCT FROM v.B THEN 'SAME' ELSE 'DIFFERENT' END AS Comparison
FROM (VALUES (1,10,10), (2,10,20), (3,NULL,NULL), (4,10,NULL)) AS v(ID,A,B);
```

| ID | A | B | IS NOT DISTINCT FROM |
|---:|---:|---:|---|
| 1 | 10 | 10 | TRUE |
| 2 | 10 | 20 | FALSE |
| 3 | NULL | NULL | TRUE |
| 4 | 10 | NULL | FALSE |

IS DISTINCT FROM نتیجهٔ مکمل را تولید می‌کند. این Syntax در نسخه‌های قدیمی‌تر SQL Server قابل اجرا نیست. در مقایسهٔ null-safe برای فیلتر WHERE می‌توان از الگوی کلاسیک `(A = B OR (A IS NULL AND B IS NULL))` استفاده کرد. این شکل در WHERE همان سطرهای مورد نظر را انتخاب می‌کند ولی برای حالت یکی NULL و دیگری معلوم، ممکن است نتیجهٔ منطقی UNKNOWN باشد، نه FALSE صریح. برای یک خروجی دوارزشی کامل می‌توان CASE با شرط‌های جداگانه نوشت.

```sql
SELECT v.ID, v.A, v.B,
       CASE WHEN v.A IS NULL AND v.B IS NULL THEN 'SAME'
            WHEN v.A IS NULL OR v.B IS NULL THEN 'DIFFERENT'
            WHEN v.A = v.B THEN 'SAME'
            ELSE 'DIFFERENT' END AS Comparison
FROM (VALUES (1,10,10), (2,10,20), (3,NULL,NULL), (4,10,NULL)) AS v(ID,A,B);
```

این مثال آشنایی تکمیلی برای سناریوی مقایسهٔ داده‌های قبلی و جدید در مهاجرت یا ثبت تغییرات است. هنگام تعیین برابری اطلاعات دو موجودیت، باید تصمیم بگیریم «هر دو فاقد مقدار» از نظر هدف مقایسه مساوی محسوب می‌شود یا همچنان نامعلوم است. [IS DISTINCT FROM](https://learn.microsoft.com/en-us/sql/t-sql/queries/is-distinct-from-transact-sql)

---

## ۲۵. سناریوهای ترکیبی برای فهم عمیق

### سناریوی A. صفحه‌بندی مشتریان با منطقهٔ معلوم و NULL در پایان

Business می‌خواهد مشتریان همراه منطقه و شهر به ترتیب الفبای Region نمایش داده شوند ولی منطقهٔ نامعلوم آخر باشد. اندازهٔ صفحه دوم 10 سطر است.

```sql
SELECT CustomerID, Region, City
FROM dbo.Customers
ORDER BY CASE WHEN Region IS NULL THEN 1 ELSE 0 END,
         Region, City, CustomerID
OFFSET 10 ROWS FETCH NEXT 10 ROWS ONLY;
```

CASE گروه معلوم و نامعلوم را جدا می‌کند. Region و City معیار متن هستند و CustomerID تساوی‌های باقی‌مانده را حل می‌کند. OFFSET روی مجموعهٔ مرتب‌شده اعمال می‌شود. در دادهٔ اولیه 32 مشتری دارای Region معلوم داریم، بنابراین صفحهٔ دوم عمدتاً از گروه معلوم تشکیل می‌شود. چون همهٔ ستون‌های مرتب‌سازی معلوم‌اند، Query به تعریف دقیق‌تر ترتیب نسبت به `ORDER BY Region` رسیده است.

### سناریوی B. نمایش ده مشتری غیرجنوب، با تعریف صریح عدم اطلاع

تعریف اول فقط Region معلوم غیرجنوب را شامل می‌شود؛ تعریف دوم تمام غیرجنوب‌ها و Regionهای نامعلوم را پوشش می‌دهد.

```sql
SELECT CustomerID, State, Region, City
FROM dbo.Customers
WHERE Region <> N'جنوب'
ORDER BY CustomerID
OFFSET 0 ROWS FETCH NEXT 10 ROWS ONLY;

SELECT CustomerID, State, ISNULL(Region, N'نامشخص') AS DisplayRegion, City
FROM dbo.Customers
WHERE Region <> N'جنوب' OR Region IS NULL
ORDER BY CustomerID
OFFSET 0 ROWS FETCH NEXT 10 ROWS ONLY;
```

در هر دو Query حداکثر ده سطر خروجی داریم، پس بررسی فقط تعداد صفحه برای صحت کافی نیست. باید مجموعهٔ واجد شرایط قبل از صفحه‌بندی را بررسی کنیم که به ترتیب 31 و 90 مشتری است. ممکن است UI در هر دو حالت ده مشتری نشان دهد ولی محتوای آن‌ها و تعداد صفحات متفاوت باشد.

### سناریوی C. گزارش کیفیت اطلاعات مشتری

```sql
SELECT COUNT(*) AS TotalCustomers,
       COUNT(Region) AS KnownRegions,
       COUNT(*) - COUNT(Region) AS MissingRegions,
       CAST(100.0 * (COUNT(*) - COUNT(Region)) / NULLIF(COUNT(*),0)
            AS decimal(5,2)) AS MissingPct
FROM dbo.Customers;
```

در دادهٔ اولیه 91 مشتری و 59 منطقهٔ نامشخص داریم. MissingPct برابر حدود 64.84 درصد است. COUNT(Region) مقادیر NULL را نادیده می‌گیرد و NULLIF برای حالت نبود مشتری از تقسیم بر صفر جلوگیری می‌کند. این گزارش می‌تواند در برنامهٔ تکمیل داده به تیم کمک کند اولویت ثبت Regionهای نامشخص را مشخص کند.

### سناریوی D. درخواست API برای آخرین سفارش‌های یک مشتری

```sql
DECLARE @CustomerID int = 71;
DECLARE @PageNumber int = 1;
DECLARE @PageSize int = 5;
DECLARE @Offset bigint = (CONVERT(bigint, @PageNumber) - 1) * @PageSize;

SELECT OrderID, OrderDate, Freight
FROM dbo.Orders
WHERE CustomerID = @CustomerID
ORDER BY OrderDate DESC, OrderID DESC
OFFSET @Offset ROWS FETCH NEXT @PageSize ROWS ONLY;
```

منبع، شرط مشتری، ستون‌های مورد نیاز، ترتیب یکتا و اندازهٔ صفحه همگی روشن هستند. در API واقعی ورودی‌های نوع‌دار و دسترسی مشتری جاری باید اعتبارسنجی شوند. با 31 سفارش مشتری 71 و اندازهٔ 5، هفت صفحهٔ منطقی داریم؛ صفحهٔ هفتم فقط یک سفارش خواهد داشت.

---

## ۲۶. تمرین‌های تشریحی با پاسخ کامل

### تمرین ۱. مرتب‌سازی صعودی و نزولی

تمام سفارش‌ها را از قدیمی‌ترین به جدیدترین نمایش بده و در تاریخ‌های برابر شناسهٔ سفارش کوچک‌تر اول باشد.

```sql
SELECT OrderID, OrderDate FROM dbo.Orders
ORDER BY OrderDate ASC, OrderID ASC;
```

برای ترتیب معکوس هر دو معیار می‌توان DESC نوشت. اگر فقط Date را DESC کنیم و ID را ASC بگذاریم، ترتیب تاریخ معکوس و ترتیب شناسه‌های هر روز همچنان صعودی خواهد بود.

### تمرین ۲. چرا ORDER BY لازم است؟

Query `SELECT OrderID FROM Sales.Orders` در چند اجرا به ترتیب ID دیده شده است. آیا این ترتیب تضمین شده است؟

**پاسخ:** خیر. موتور ممکن است در اجرای دیگر Plan متفاوتی انتخاب کند. قرارداد ترتیب خروجی تنها با ORDER BY معنی پیدا می‌کند. برای ترتیب ID از `ORDER BY OrderID` استفاده می‌کنیم.

### تمرین ۳. Alias مرتب‌سازی

سفارش‌ها را به ترتیب سال نزولی و سپس کارمند صعودی مرتب کن. نام سال OrderYear باشد.

```sql
SELECT OrderID, EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
ORDER BY OrderYear DESC, EmployeeID ASC, OrderID ASC;
```

OrderID به عنوان معیار سوم تساوی‌ها را حل می‌کند. ORDER BY می‌تواند Alias موجود در SELECT را ببیند.

### تمرین ۴. Ordinal Position

`SELECT EmployeeID, YEAR(OrderDate) AS OrderYear FROM dbo.Orders ORDER BY 2,1` چه معنایی دارد؟ اگر ORDER BY 3 بنویسیم چه می‌شود؟

**پاسخ:** موقعیت دوم یعنی OrderYear و موقعیت اول یعنی EmployeeID، هر دو به طور پیش‌فرض ASC. چون فقط دو ستون خروجی داریم، موقعیت 3 نامعتبر است. بهتر است نام ستون‌ها و Alias را صریح بنویسیم تا تغییر SELECT ترتیب را ناخواسته عوض نکند.

### تمرین ۵. مرتب‌سازی ستون نمایش‌نداده‌شده

آیا `SELECT FirstName, LastName FROM dbo.Employees ORDER BY City` معتبر است؟

**پاسخ:** در SELECT عادی معتبر است و City از منبع برای مرتب‌سازی استفاده می‌شود. برای نتیجهٔ یکتا در شهرهای مساوی می‌توان EmployeeID را نیز معیار دوم اضافه کرد. با DISTINCT باید محدودیت حضور معیار ORDER BY در SELECT list را رعایت کنیم.

### تمرین ۶. مرتب‌سازی NULLها در انتها

Regionهای معلوم را صعودی مرتب کن و موارد NULL همیشه آخر باشند.

```sql
SELECT EmployeeID, Region, City FROM dbo.Employees
ORDER BY CASE WHEN Region IS NULL THEN 1 ELSE 0 END,
         Region, EmployeeID;
```

CASE گروه معلوم 0 و نامعلوم 1 ایجاد می‌کند. Region معیار ترتیب در گروه اول و EmployeeID معیار تکمیلی تساوی است.

### تمرین ۷. OFFSET و FETCH روی 20 سطر

`OFFSET 5 ROWS FETCH NEXT 10 ROWS ONLY` از فهرست مرتب 1 تا 20 کدام مقدارها را می‌دهد؟ اگر Offset=18 و Fetch=10 باشد چه می‌شود؟

**پاسخ:** در حالت اول عددهای 6 تا 15، یعنی 10 سطر. در حالت دوم فقط 19 و 20، یعنی 2 سطر باقی‌مانده. FETCH سقف تعداد است و اگر داده کمتر باشد همهٔ موارد باقی‌مانده را می‌دهد.

### تمرین ۸. فرمول صفحه‌بندی

برای PageNumber=7 و PageSize=15 چه Offset لازم است؟

**پاسخ:** `(7-1)*15 = 90`. بنابراین موقعیت 91 تا 105 را می‌خواهیم، اگر تعداد کافی سطر وجود داشته باشد.

```sql
SELECT OrderID, OrderDate FROM dbo.Orders
ORDER BY OrderDate DESC, OrderID DESC
OFFSET 90 ROWS FETCH NEXT 15 ROWS ONLY;
```

### تمرین ۹. آخرین صفحهٔ مشتری 71

مشتری 71 تعداد 31 سفارش دارد. اندازهٔ صفحه 10 است. صفحهٔ چهارم چند رکورد دارد؟

**پاسخ:** Offset = 30 و نتیجه یک سفارش است. صفحهٔ پنجم Offset=40 دارد و خالی است.

```sql
SELECT OrderID, OrderDate FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY OrderDate DESC, OrderID DESC
OFFSET 30 ROWS FETCH NEXT 10 ROWS ONLY;
```

### تمرین ۱۰. این Syntax معتبر است؟

`ORDER BY OrderID FETCH NEXT 5 ROWS ONLY` و `ORDER BY OrderID OFFSET 10 ROWS`.

**پاسخ:** اولی نامعتبر است چون FETCH نیاز به OFFSET دارد. دومی صحیح است و تمام سطرهای بعد از ده سطر اول را برمی‌گرداند. برای دریافت 5 سطر ابتدایی باید OFFSET 0 ROWS قبل از FETCH نوشته شود.

### تمرین ۱۱. تفاوت OFFSET و TOP WITH TIES

اگر 4 سفارش در تاریخ آخر و 4 سفارش در تاریخ قبل ثبت شده باشند، `TOP (5) WITH TIES ORDER BY OrderDate DESC` چند سطر و `OFFSET 0 ROWS FETCH NEXT 5 ROWS ONLY` چند سطر می‌دهد؟

**پاسخ:** TOP با تساوی‌ها هشت سطر و OFFSET/FETCH حداکثر پنج سطر می‌دهد. WITH TIES روی OFFSET/FETCH در SQL Server پشتیبانی نمی‌شود.

### تمرین ۱۲. تکرار در بین صفحه‌ها

اندازهٔ صفحه 2 و ترتیب `[6,5,4,3,2,1]` است. صفحهٔ اول `[6,5]` دریافت می‌شود، سپس سطر 7 اضافه می‌شود. صفحهٔ دوم OFFSET 2 چه می‌دهد؟

**پاسخ:** فهرست جدید `[7,6,5,4,3,2,1]` و صفحهٔ دوم `[5,4]` است. سطر 5 دوباره دیده می‌شود. ORDER BY یکتا مشکل ترتیب تساوی را حل می‌کند، ولی دادهٔ متغیر هنوز می‌تواند Offset را جابه‌جا کند. برای فهرست دینامیک می‌توان Keyset با مرز آخر صفحه را در نظر گرفت.

### تمرین ۱۳. مقایسهٔ NULL

نتیجهٔ `NULL = NULL`، `NULL <> 1`، `NOT (NULL > 1)` و `NULL IS NULL` چیست؟

**پاسخ:** به ترتیب UNKNOWN، UNKNOWN، UNKNOWN و TRUE. NOT نمی‌تواند مقدار نامعلوم را به مقدار قطعی تبدیل کند.

### تمرین ۱۴. منطق سه‌ارزشی

اگر A=FALSE و B=UNKNOWN باشد، A AND B و A OR B چه هستند؟

**پاسخ:** AND برابر FALSE و OR برابر UNKNOWN است. در AND یک FALSE برای رد کل گزاره کافی است؛ در OR از نامعلوم بودن B نمی‌توان TRUE یا FALSE قطعی نتیجه گرفت.

### تمرین ۱۵. تعداد مشتریان غیر جنوب

چرا `WHERE Region <> N'جنوب'` به جای 90 مشتری، 31 مشتری می‌دهد؟

**پاسخ:** یک مشتری جنوب، 31 مشتری دارای منطقهٔ معلوم غیر جنوب و 59 مشتری منطقهٔ NULL دارد. شرط نامساوی برای NULL، UNKNOWN است و WHERE آن را رد می‌کند. برای تمام افراد به‌جز جنوبِ صریح باید `OR Region IS NULL` را اضافه کنیم.

### تمرین ۱۶. یافتن منطقهٔ نامشخص

مشتریانی که منطقهٔ آن‌ها نامشخص است را پیدا کن و تعدادشان را نمایش بده.

```sql
SELECT CustomerID, Region, City FROM dbo.Customers
WHERE Region IS NULL;

SELECT COUNT(*) AS MissingRegionCount FROM dbo.Customers
WHERE Region IS NULL;
```

در دادهٔ نمونه هر دو نمایش از 59 مشتری مربوط به همان حالت Region=NULL استفاده می‌کنند. `COUNT(Region)` با همین شرط صفر خواهد داد زیرا COUNT(expression) مقادیر NULL را نمی‌شمارد.

### تمرین ۱۷. ISNULL در نمایش

برای Region ناموجود متن «ثبت نشده» نمایش بده و در کنار آن مقدار اصلی را نیز نگه دار.

```sql
SELECT CustomerID, Region AS OriginalRegion,
       ISNULL(Region, N'ثبت نشده') AS DisplayRegion
FROM dbo.Customers;
```

دادهٔ ذخیره‌شده تغییر نمی‌کند. ستون DisplayRegion فقط Expression خروجی است و Region اصلی می‌تواند NULL بماند.

### تمرین ۱۸. ISNULL و طول رشته

در متغیر varchar(4) با مقدار NULL، `ISNULL(@Code, 'UNKNOWN')` چه خروجی می‌دهد؟

**پاسخ:** `UNKN`، چون نوع varchar(4) حفظ می‌شود. برای حفظ همهٔ مقدار جایگزین می‌توان `ISNULL(CAST(@Code AS varchar(20)), 'UNKNOWN')` را نوشت.

### تمرین ۱۹. CHECK و NULL

ستون Grade از نوع int NULL است و `CHECK (Grade >= 0)` دارد. درج NULL، -1 و 0 چه رفتاری دارد؟

**پاسخ:** NULL قبول می‌شود چون UNKNOWN است و ستون nullable است، -1 رد می‌شود چون FALSE است و 0 قبول می‌شود چون TRUE است. اگر NULL مجاز نیست، NOT NULL نیز باید تعریف شود.

### تمرین ۲۰. حقوق و پاداش

اگر Salary=250 و Bonus=NULL باشد، نتیجهٔ `Salary+Bonus > 150` و `Salary+ISNULL(Bonus,0)>150` چیست؟

**پاسخ:** حالت اول UNKNOWN و در WHERE حذف خواهد شد. حالت دوم TRUE است و کارمند را نگه می‌دارد، مشروط بر اینکه «پاداش نامعلوم را صفر فرض کن» به‌درستی تعریف شده باشد.

### تمرین ۲۱. میانگین پاداش‌ها

پاداش چهار کارمند 60، 80، NULL و NULL است. AVG روی مقدار اصلی و AVG روی ISNULL(Bonus,0) چه عددی می‌دهد؟

**پاسخ:** AVG روی مقدارهای معلوم 70 و AVG با فرض صفر برای نامعلوم‌ها 35 است. انتخاب فرمول به تعریف شاخص کسب‌وکار بستگی دارد.

### تمرین ۲۲. مقایسهٔ Null-safe

در SQL Server 2022، اگر دو ستون A و B هردو NULL باشند و هدف ما تشخیص برابر بودن وضعیت اطلاعات باشد، چگونه مقایسه کنیم؟

```sql
SELECT v.A, v.B FROM (VALUES (NULL,NULL),(1,NULL),(1,1)) AS v(A,B)
WHERE v.A IS NOT DISTINCT FROM v.B;
```

سطر اول و سوم انتخاب می‌شوند. این عملگر با مقایسهٔ مساوی معمولی فرق دارد و از SQL Server 2022 در دسترس است. در نسخه‌های قدیمی‌تر می‌توان شرط ترکیبی `A = B OR (A IS NULL AND B IS NULL)` را در WHERE به کار برد.

### تمرین ۲۳. کیفیت داده و درصد NULL

اگر Customers دارای 91 سطر و 59 مورد Region=NULL باشد، درصد منطقهٔ نامعلوم چقدر است؟ چه خطایی در تقسیم صحیح ممکن است رخ دهد؟

**پاسخ:** (59 / 91 \times 100\) حدود 64.84 درصد است. اگر `59 / 91 * 100` با int بنویسیم، تقسیم نخست صفر می‌شود. استفاده از `59 * 100.0 / 91` نتیجهٔ اعشاری درست را می‌دهد.

---

## ۲۷. چک‌لیست پایان جلسه

- می‌توانم ASC و DESC، مرتب‌سازی چندستونی، Alias و Ordinal Position را توضیح دهم.
- می‌دانم چرا ترتیب نتیجه بدون ORDER BY تضمین نیست و چگونه ترتیب یکتا تعریف کنم.
- از OFFSET و FETCH برای دریافت محدودهٔ مشخص سطرهای مرتب‌شده استفاده می‌کنم.
- تفاوت TOP، TOP WITH TIES، OFFSET/FETCH و Keyset را در سطح کاربرد می‌شناسم.
- PageNumber، PageSize و Offset را محاسبه و وضعیت صفحهٔ آخر را مدیریت می‌کنم.
- می‌دانم چرا تغییر داده میان درخواست‌های صفحه‌بندی می‌تواند موجب تکرار یا جا افتادن سطر شود.
- تفاوت NULL، صفر، رشتهٔ خالی و UNKNOWN را درک می‌کنم.
- جدول حقیقت سه‌ارزشی AND، OR و NOT را برای فیلتر عملی تحلیل می‌کنم.
- می‌توانم تفاوت رفتار WHERE و CHECK را در برابر UNKNOWN توضیح دهم.
- از IS NULL و IS NOT NULL برای آزمون مقدار ناموجود استفاده می‌کنم.
- می‌دانم ISNULL چگونه مقدار جایگزین تولید می‌کند و چرا ممکن است نوع یا طول خروجی اهمیت داشته باشد.
- تفاوت میانگین مقادیر معلوم و میانگین با فرض مقدار صفر برای اطلاعات نامعلوم را می‌فهمم.
- می‌توانم Queryهای ترکیبی شامل شرط، NULL، مرتب‌سازی و صفحه‌بندی طراحی کنم.

## منابع رسمی تکمیلی

- [ORDER BY و OFFSET / FETCH](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-order-by-clause-transact-sql)
- [TOP در T-SQL](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql)
- [NULL و UNKNOWN](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/null-and-unknown-transact-sql)
- [IS NULL](https://learn.microsoft.com/en-us/sql/t-sql/queries/is-null-transact-sql)
- [SET ANSI_NULLS](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-ansi-nulls-transact-sql)
- [ISNULL Function](https://learn.microsoft.com/en-us/sql/t-sql/functions/isnull-transact-sql)
- [COALESCE](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/coalesce-transact-sql)
- [CHECK Constraint و NULL](https://learn.microsoft.com/en-us/sql/relational-databases/tables/unique-constraints-and-check-constraints)
- [IS DISTINCT FROM](https://learn.microsoft.com/en-us/sql/t-sql/queries/is-distinct-from-transact-sql)
