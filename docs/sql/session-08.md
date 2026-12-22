---
title: جلسهٔ هشتم · GROUP BY پیشرفته، AVG، HAVING و GROUPING SETS
---

# جلسهٔ هشتم · گروه‌بندی حرفه‌ای، میانگین صحیح، HAVING و گزارش‌های چندسطحی

<div class="lesson-intro">در این جلسه قوانین مهم GROUP BY را عمیق‌تر یاد می‌گیریم، بررسی می‌کنیم چرا AVG گاهی پاسخ مسئلهٔ واقعی را نمی‌دهد، تفاوت WHERE و HAVING را با داده‌های واقعی می‌سنجیم و با GROUPING SETS چند گزارش گروهی را در یک کوئری می‌سازیم. در پایان رفتار GROUP BY ALL و روش‌های مناسب برای حفظ گروه‌های بدون داده را بررسی می‌کنیم.</div>

پیش‌نیاز اصلی، [جلسهٔ هفتم؛ CASE، توابع تجمعی و GROUP BY](session-07.md) است. مفهوم NULL و منطق سه‌ارزشی در [جلسهٔ ششم](session-06.md) و اولویت عملگرها، محاسبات و WHERE در [جلسهٔ پنجم](session-05.md) توضیح داده شده‌اند. این جلسه تمرکز ویژه‌ای بر **معنای گزارش** دارد؛ Query می‌تواند کاملاً معتبر و بدون خطا اجرا شود ولی اگر سطح گروه‌بندی یا مخرج میانگین اشتباه تعیین شود پاسخ کسب‌وکار نادرست خواهد بود.

## ۱. آماده‌سازی محیط و نقشهٔ جلسه

[دانلود دیتابیس آموزشی TrainingSalesDb.sql](../assets/downloads/sql/TrainingSalesDb.sql)

اگر دیتابیس جلسه‌های پیشین را ساخته‌ای، همان نمونه را انتخاب کن. در غیر این صورت طبق راهنمای جلسهٔ سوم فایل فوق را یک‌بار در محیط SQL Server آزمایشی و SQLCMD Mode اجرا کن. برای بعضی مثال‌ها جدول موقت جداگانه با دادهٔ کوچک می‌سازیم؛ این جدول‌ها فقط برای همان Session تمرین هستند.

```sql
USE TrainingSalesDb;
GO
SELECT DB_NAME() AS CurrentDatabase;
SELECT COUNT(*) AS OrdersCount FROM dbo.Orders;
SELECT COUNT(*) AS CustomersCount FROM dbo.Customers;
SELECT COUNT(*) AS EmployeesCount FROM dbo.Employees;
```

| جدول | شمار اولیه | معنای هر سطر |
|---|---:|---|
| dbo.Orders | 830 | یک سفارش |
| dbo.Customers | 91 | یک مشتری |
| dbo.Employees | 9 | یک کارمند |

نتایج عددی این جزوه با فایل دادهٔ اولیه تطبیق داده شده‌اند و در صورت تغییر دادهٔ واقعی ممکن است متفاوت باشند.

```text
GROUP BY rules
    ├── Grouping keys and select list
    ├── Grouping expressions
    └── NULL groups
AVG
    ├── Non-null row count
    ├── Missing days vs zero orders
    └── Correct denominator and data type
HAVING
    ├── Filter rows with WHERE
    ├── Filter groups with HAVING
    └── TOP after aggregation
GROUPING SETS
    ├── Multiple report levels
    ├── GROUPING / GROUPING_ID
    └── Rollup, cube and grand total concepts
GROUP BY ALL
    ├── Legacy behavior
    └── Conditional aggregation / left join alternatives
```

---

## ۲. مرور GROUP BY و معنی Grouping Key

در جلسهٔ هفتم دیدیم GROUP BY سطرهای واجد شرایط را بر اساس مقدار یا ترکیب مقادیر مشخص به گروه تبدیل می‌کند و Aggregateها مانند COUNT و SUM برای هر گروه یک مقدار محاسبه می‌کنند.

فرض کن دادهٔ سفارش به شکل زیر است.

| OrderID | EmployeeID | OrderYear | Freight |
|---:|---:|---:|---:|
| 1 | 10 | 2025 | 20 |
| 2 | 10 | 2025 | 30 |
| 3 | 20 | 2025 | 40 |
| 4 | 10 | 2026 | 10 |
| 5 | 20 | 2026 | 50 |

اگر Grouping Key فقط EmployeeID باشد، دو گروه 10 و 20 ساخته می‌شوند. اگر کلید `(EmployeeID, OrderYear)` باشد چهار گروه داریم. یعنی «تعداد سطرهای خروجی» تابع Grain و کلید گروه‌بندی است، نه تعداد ستون‌هایی که به کاربر نشان می‌دهیم.

```sql
SELECT v.EmployeeID, v.OrderYear,
       COUNT(*) AS OrderCount, SUM(v.Freight) AS TotalFreight
FROM (VALUES (1,10,2025,20),(2,10,2025,30),(3,20,2025,40),
             (4,10,2026,10),(5,20,2026,50))
     AS v(OrderID, EmployeeID, OrderYear, Freight)
GROUP BY v.EmployeeID, v.OrderYear
ORDER BY v.EmployeeID, v.OrderYear;
```

| EmployeeID | OrderYear | OrderCount | TotalFreight |
|---:|---:|---:|---:|
| 10 | 2025 | 2 | 50 |
| 10 | 2026 | 1 | 10 |
| 20 | 2025 | 1 | 40 |
| 20 | 2026 | 1 | 50 |

از نظر منطقی به ازای هر ترکیب Employee-Year یک گروه داریم. SELECT list ستون‌ها و مقدارهای خلاصه را تعیین می‌کند. ORDER BY ترتیب نمایش را مشخص می‌کند. GROUP BY به تنهایی تضمین مرتب بودن نتیجه را نمی‌دهد؛ ممکن است موتور از Hash Aggregate یا Stream Aggregate استفاده کند.

## ۳. آیا همهٔ ستون‌های GROUP BY باید در SELECT باشند؟ (اسکریپت اول)

در درس قبل یاد گرفتیم ستون غیرتجمعی در SELECT باید با کلید گروه‌بندی سازگار باشد. اما عکس آن الزام همیشگی نیست؛ می‌توان ستونی را در GROUP BY داشت ولی در خروجی نشان نداد.

### مثال واقعی به ازای هر کارمند و سال

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num,
       SUM(Freight) AS Rate
FROM dbo.Orders
GROUP BY EmployeeID, YEAR(OrderDate)
ORDER BY EmployeeID, OrderYear;
```

در دادهٔ نمونه 9 کارمند و سه سال (2014 تا 2016) وجود دارد و هر ترکیب حداقل یک سفارش دارد، پس 27 سطر نتیجه می‌شود. حال EmployeeID را از SELECT برداریم ولی Grouping Key را تغییر ندهیم.

```sql
SELECT YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num,
       SUM(Freight) AS Rate
FROM dbo.Orders
GROUP BY EmployeeID, YEAR(OrderDate)
ORDER BY OrderYear, EmployeeID;
```

دستور دوم معتبر است و همچنان 27 سطر خروجی دارد. موتور همچنان به ازای هر کارمند-سال گروه می‌سازد؛ تنها EmployeeID را نمایش نمی‌دهد. این تغییر ممکن است برای مخاطب مبهم باشد، چون چند سطر با OrderYear یکسان می‌بیند و نمی‌داند هر سطر متعلق به کدام کارمند است.

برای نمونه، بخشی از گزارش سال 2014 در دادهٔ اصلی:

| EmployeeID در گروه (نمایش‌نداده‌شده در Query دوم) | OrderYear | Num | Rate |
|---:|---:|---:|---:|
| 1 | 2014 | 26 | 1871.04 |
| 2 | 2014 | 16 | 973.18 |
| 3 | 2014 | 18 | 880.03 |

اگر EmployeeID را مخفی کنیم سه سطر 2014 باقی می‌ماند؛ حذف یک ستون از SELECT باعث ادغام خودکار گروه‌ها نمی‌شود. حتی اگر دو گروه از نظر ستون‌های نمایش‌داده‌شده کاملاً شبیه باشند، همچنان دو گروه مستقل‌اند؛ SQL معمولاً نتیجهٔ ALL را نمایش می‌دهد.

### اگر هدف گزارش واقعاً یک سطر به ازای هر سال باشد

```sql
SELECT YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num,
       SUM(Freight) AS Rate
FROM dbo.Orders
GROUP BY YEAR(OrderDate)
ORDER BY OrderYear;
```

در این شکل، EmployeeID از **Grouping Key** حذف شده است. بنابراین به جای 27 گروه، سه گروه سال داریم. تعداد سفارش‌های سال‌ها در دادهٔ اصلی 152، 408 و 270 است. این تغییر در معنی گزارش اتفاق افتاده، زیرا Grain از کارمند-سال به سال تبدیل شده است.

### قاعده را با مثال به خاطر بسپار

| SELECT | GROUP BY | رفتار |
|---|---|---|
| EmployeeID, COUNT(*) | EmployeeID | معتبر؛ گروه کارمند |
| COUNT(*) | EmployeeID | معتبر؛ هر گروه یک شمارش بدون ID نمایشی |
| YEAR(OrderDate), COUNT(*) | EmployeeID, YEAR(OrderDate) | معتبر؛ گروه کارمند-سال با کارمند پنهان |
| EmployeeID, COUNT(*) | YEAR(OrderDate) | نامعتبر؛ EmployeeID در گروه سال یکتا نیست |
| COUNT(*) | بدون GROUP BY | معتبر؛ یک گروه ضمنی کل نتیجه |

اگر Queryی دارای Aggregate و ستون غیرتجمعی است، ستون غیرتجمعی باید از Grouping Key معتبر قابل تعیین باشد. اما تمام کلیدهای گروه‌بندی الزاماً به صورت مستقیم در SELECT list نمایش داده نمی‌شوند.

---

## ۴. عبارت GROUP BY و ستون پایه؛ خطای استفاده از تاریخ کامل

فرض کن دادهٔ فروش روزانه‌ای داریم که تاریخ شمسی به صورت عدد `yyyyMMdd` ذخیره شده است. نمونهٔ اسکریپت اول یک جدول با DateShamsi، ProductID و OrderCount ایجاد می‌کند. برای اینکه تمرین به جداول کاربری وابسته نباشد، از Local Temporary Table استفاده می‌کنیم.

```sql
DROP TABLE IF EXISTS #GroupTable08;
GO
CREATE TABLE #GroupTable08
(
    Id int IDENTITY(1,1) NOT NULL PRIMARY KEY,
    DateShamsi int NOT NULL,
    ProductID int NOT NULL,
    OrderCount int NOT NULL
);
GO
INSERT INTO #GroupTable08 (DateShamsi, ProductID, OrderCount)
VALUES (14010601,1,100),
       (14040604,1,300),
       (14010601,2,500),
       (14020602,2,550),
       (14010603,2,100),
       (14020604,2,150),
       (14030605,2,400);
```

| DateShamsi | ProductID | OrderCount |
|---:|---:|---:|
| 14010601 | 1 | 100 |
| 14040604 | 1 | 300 |
| 14010601 | 2 | 500 |
| 14020602 | 2 | 550 |
| 14010603 | 2 | 100 |
| 14020604 | 2 | 150 |
| 14030605 | 2 | 400 |

Granularity این جدول یک رکورد شمارش محصول در تاریخ مشخص است؛ OrderCount خودش تعداد سفارش گزارش‌شدهٔ آن رکورد است. مجموع سفارش‌ها با SUM(OrderCount) محاسبه می‌شود، نه COUNT(*) که فقط تعداد رکوردهای گزارش را می‌شمارد.

### نمونهٔ نامعتبر اسکریپت

```sql
-- Intentionally invalid:
-- SELECT DateShamsi, SUM(OrderCount) AS OrderCountAvg
-- FROM #GroupTable08
-- GROUP BY LEFT(DateShamsi,4);
```

چرا خطا دارد؟ LEFT روی تاریخ 14010601 و 14010603 هر دو مقدار 1401 برمی‌گرداند. در گروه سال 1401 چند تاریخ کامل داریم؛ SQL Server نمی‌تواند یکی از تاریخ‌های کامل را برای سطر خلاصهٔ سال انتخاب کند. Grouping Key «سال استخراج‌شده» است و DateShamsi کامل در کلید گروه یا Aggregate قرار ندارد. Alias اولیهٔ OrderCountAvg نیز از نظر معنا دقیق نیست، زیرا SUM محاسبه می‌شود.

### نسخهٔ صحیح، انتخاب همان Expression گروه‌بندی

```sql
SELECT LEFT(CONVERT(varchar(8), DateShamsi), 4) AS [Year],
       SUM(OrderCount) AS TotalOrders
FROM #GroupTable08
GROUP BY LEFT(CONVERT(varchar(8), DateShamsi), 4)
ORDER BY [Year];
```

در اسکریپت اولیه LEFT(DateShamsi,4) مستقیماً استفاده شده بود که SQL Server عدد را به رشته تبدیل ضمنی می‌کند. در مثال آموزشی تبدیل را صریح نوشته‌ایم تا معلوم باشد LEFT تابع کاراکتری است. هر دو شرط می‌توانند برای شکل هشت‌رقمی فعلی سال را استخراج کنند، اما تبدیل صریح خواناتر است.

| Year | TotalOrders |
|---|---:|
| 1401 | 700 |
| 1402 | 700 |
| 1403 | 400 |
| 1404 | 300 |

مجموع کل 2100 سفارش است. برای سال 1401، 100 + 500 + 100 برابر 700 است. اگر هدف «هر سال و هر محصول» باشد، ProductID را به کلید گروه‌بندی اضافه می‌کنیم.

```sql
SELECT LEFT(CONVERT(varchar(8), DateShamsi), 4) AS [Year],
       ProductID,
       SUM(OrderCount) AS TotalOrders
FROM #GroupTable08
GROUP BY LEFT(CONVERT(varchar(8), DateShamsi), 4), ProductID
ORDER BY [Year], ProductID;
```

در سال 1401 برای محصول 1 مجموع 100 و برای محصول 2 مجموع 600 داریم. این گروه‌بندی Grain را از سال به سال-محصول تغییر می‌دهد.

### آیا همیشه باید از عین Expression استفاده کرد؟

قاعدهٔ دقیق این است که Expressionهای غیرتجمعی خروجی باید از Grouping Keyهای معتبر قابل تعیین باشند. مثال زیر معتبر است، چون ستون DateShamsi خود در GROUP BY قرار دارد و LEFT تابعی از همان مقدار گروه‌بندی‌شده است.

```sql
SELECT DateShamsi, LEFT(CONVERT(varchar(8), DateShamsi),4) AS [Year],
       SUM(OrderCount) AS TotalOrders
FROM #GroupTable08
GROUP BY DateShamsi
ORDER BY DateShamsi;
```

اینجا Grain یک تاریخ کامل است و چند تاریخ با سال 1401 می‌توانند چند سطر جدا تولید کنند. برعکس، اگر فقط سال را Group کنیم، انتخاب تاریخ کامل نامعتبر است. جهت وابستگی مهم است؛ از تاریخ کامل می‌توان سال را به دست آورد، ولی از سال نمی‌توان تاریخ یکتای یک سطر ورودی را بازیابی کرد.

### Alias در GROUP BY

```sql
-- Invalid if Year is only an alias in the SELECT list:
-- SELECT LEFT(CONVERT(varchar(8), DateShamsi),4) AS [Year], SUM(OrderCount)
-- FROM #GroupTable08
-- GROUP BY [Year];
```

در T-SQL معمول، GROUP BY پیش از SELECT از نظر منطقی Bind می‌شود و Alias خروجی در همان Scope در دسترس نیست. اگر بخواهیم Expression را یک بار بنویسیم، می‌توان آن را در CTE یا Derived Table تعریف کرد.

```sql
WITH DailyOrders AS
(
    SELECT LEFT(CONVERT(varchar(8), DateShamsi),4) AS [Year],
           OrderCount
    FROM #GroupTable08
)
SELECT [Year], SUM(OrderCount) AS TotalOrders
FROM DailyOrders
GROUP BY [Year]
ORDER BY [Year];
```

در Query بیرونی Year از ستون‌های منبع DailyOrders است و بنابراین معتبر است. این تکنیک باعث بهبود خوانایی می‌شود؛ CTE به خودی خود ذخیرهٔ فیزیکی نتیجه را تضمین نمی‌کند.

### نکتهٔ طراحی تاریخ شمسی و تاریخ واقعی

این داده با هدف آموزش Grouping Expression به صورت int هشت رقمی تولید شده است. استخراج سال شمسی در این مثال از الگوی مشخص `yyyyMMdd` استفاده می‌کند. می‌توان برای اعداد هشت‌رقمی معتبر با تقسیم صحیح `DateShamsi / 10000` نیز سال را به دست آورد. در پروژهٔ واقعی، تاریخ رخداد را معمولاً به صورت نوع date/datetime2 با قاعدهٔ زمانی مشخص ذخیره می‌کنیم و برای گزارش شمسی از تبدیل تقویم یا Date Dimension معتبر استفاده می‌کنیم. ذخیرهٔ تاریخ به int به تنهایی صحت تاریخ، روز ماه یا محاسبات فاصلهٔ زمانی را تضمین نمی‌کند. اگر Date Dimension دارای ShamsiYear و ShamsiMonth باشد می‌توان Grouping را روی مقادیر معتبر تقویم گزارش انجام داد. `YEAR()` روی تاریخ میلادی مانند date سال میلادی را برمی‌گرداند و جایگزین خودکار تبدیل به تقویم شمسی نیست.

---

## ۵. GROUP BY با NULL، یک گروه با مقدار نامعلوم

در مقایسهٔ Predicate عادی، `NULL = NULL` نتیجه UNKNOWN دارد. اما GROUP BY برای تشکیل گزارش، همهٔ NULLهای موجود در یک کلید گروه را کنار هم قرار می‌دهد. این قاعده از رفتار WHERE جداست.

```sql
SELECT Region, COUNT(CustomerID) AS CNT
FROM dbo.Customers
GROUP BY Region
ORDER BY CNT DESC;
```

| Region | CNT |
|---|---:|
| NULL | 59 |
| مرکز | 16 |
| غرب | 8 |
| شمال | 7 |
| جنوب | 1 |
| مجموع | 91 |

در دادهٔ اولیهٔ Customers، Region nullable و CustomerID اجباری است. بنابراین طبق COUNT(CustomerID)، همهٔ 59 سطر گروه NULL شمارش می‌شوند. این 59 مشتری دارای شناسه‌اند ولی Region آن‌ها نامعلوم است. اگر به جای آن `COUNT(Region)` بنویسیم، قدر مطلق گروه NULL تغییر نمی‌کند ولی شمارش مقدار معلوم Region در آن گروه 0 خواهد بود.

```sql
SELECT Region,
       COUNT(*) AS CustomerCount,
       COUNT(CustomerID) AS KnownCustomerIds,
       COUNT(Region) AS KnownRegionCount
FROM dbo.Customers
GROUP BY Region
ORDER BY CustomerCount DESC;
```

| Region | CustomerCount | KnownCustomerIds | KnownRegionCount |
|---|---:|---:|---:|
| NULL | 59 | 59 | 0 |
| مرکز | 16 | 16 | 16 |
| غرب | 8 | 8 | 8 |
| شمال | 7 | 7 | 7 |
| جنوب | 1 | 1 | 1 |

گروه NULL به دلیل عدم اطلاع دربارهٔ منطقه تشکیل شده است. نمی‌توانیم نتیجه بگیریم این 59 مشتری واقعاً در یک منطقهٔ جغرافیایی هستند؛ تنها در سطح دادهٔ ثبت‌شده ویژگی Region مشترک نامعلوم دارند.

### برچسب‌گذاری گروه NULL در گزارش

```sql
SELECT ISNULL(Region, N'نامشخص') AS DisplayRegion,
       COUNT(*) AS CustomerCount
FROM dbo.Customers
GROUP BY Region
ORDER BY CustomerCount DESC;
```

Group ابتدا بر اساس مقدار واقعی Region شکل می‌گیرد و سپس Label نمایشی تعیین می‌شود. اگر در دادهٔ واقعی Region=N'نامشخص' یک مقدار متنی معتبر باشد، ممکن است دو گروه با Label یکسان در گزارش ظاهر شوند؛ یکی متن واقعی و دیگری گروه NULL. در چنین حالتی بهتر است Region اصلی و یک ستون نمایشگر وضعیت NULL را جدا نگه داریم.

```sql
SELECT Region,
       CASE WHEN Region IS NULL THEN N'ثبت نشده' ELSE Region END AS DisplayRegion,
       CASE WHEN Region IS NULL THEN 1 ELSE 0 END AS IsMissingRegion,
       COUNT(*) AS CustomerCount
FROM dbo.Customers
GROUP BY Region
ORDER BY IsMissingRegion, CustomerCount DESC;
```

اگر نیاز واقعی ادغام منطقهٔ NULL و مقدار متنی نامشخص است، می‌توان عمداً `GROUP BY ISNULL(Region,N'نامشخص')` را استفاده کرد. این تصمیم Grain گروه‌بندی را تغییر می‌دهد، زیرا دو وضعیت داده را در یک گروه ترکیب می‌کند.

---

## ۶. مرور AVG: میانگین چه مجموعه‌ای؟

تابع AVG مجموع مقدارهای غیر NULL ورودی را بر تعداد **مقدارهای غیر NULL همان Expression** تقسیم می‌کند. به لحاظ مدل محاسباتی:

```text
AVG(Expression) = SUM(Expression) / COUNT(Expression)
```

این رابطه معنای محاسبه را بیان می‌کند، اما در SQL Server برای فرمول دستی باید Data Type، تقسیم صحیح و Overflow را هم در نظر بگیریم. برای مثال AVG(int) عدد صحیح برمی‌گرداند و میانگین 4.75 را به مقدار صحیح 4 تبدیل می‌کند. در گزارش اعشاری باید ورودی Aggregate را به Decimal مناسب تبدیل کنیم.

```sql
SELECT AVG(v.N) AS IntAverage,
       AVG(CAST(v.N AS decimal(10,2))) AS DecimalAverage,
       SUM(CAST(v.N AS decimal(19,4))) /
           NULLIF(COUNT(v.N),0) AS ManualAverage
FROM (VALUES (2),(3),(4),(10),(NULL)) AS v(N);
```

نتیجهٔ AVG صحیح 4 و میانگین اعشاری و دستی 4.75 است؛ NULL نه در SUM و نه در COUNT(v.N) حساب می‌شود. COUNT(*) برابر 5 است و اگر به اشتباه مخرج را COUNT(*) بگذاریم، میانگین 3.8 می‌گیریم؛ یعنی ناخواسته مقدار نامعلوم را صفر فرض کرده‌ایم.

### میانگین صحیح یا غلط بودن تابع؟

خود AVG مقدار میانگین Expression ورودی را طبق تعریفش محاسبه می‌کند. مشکل زمانی ایجاد می‌شود که مخرج مورد نظر کسب‌وکار با تعداد رکوردهای ورودی فرق دارد. مثلا «میانگین تعداد سفارش روزانه» به تعداد روزها مربوط است و «میانگین شمارش هر رکورد گزارشی» به تعداد رکوردها. اگر در بعضی روزها سطر ثبت نشده، این دو عدد معادل نیستند. این موضوع محور مهم اسکریپت اول جلسه است.

---

## ۷. مثال اصلی AVG و روزهای فاقد رکورد

می‌خواهیم میانگین تعداد سفارش هر محصول در پنج روز اول ماه ششم سال 1401 را حساب کنیم. داده روزانه برای بعضی محصولات تنها در روزهایی که سفارش ثبت شده وجود دارد. جدول کوچک اسکریپت اول را مستقل ایجاد می‌کنیم.

```sql
DROP TABLE IF EXISTS #GroupTableAVG08;
GO
CREATE TABLE #GroupTableAVG08
(
    Id int IDENTITY(1,1) NOT NULL PRIMARY KEY,
    DateShamsi int NOT NULL,
    ProductID int NOT NULL,
    OrderCount int NOT NULL
);
GO
INSERT INTO #GroupTableAVG08 (DateShamsi, ProductID, OrderCount)
VALUES (14010601, 1, 100),
       (14010604, 1, 300),
       (14010601, 2, 500),
       (14010602, 2, 550),
       (14010603, 2, 100),
       (14010604, 2, 150),
       (14010605, 2, 400);
```

| DateShamsi | ProductID | OrderCount |
|---:|---:|---:|
| 14010601 | 1 | 100 |
| 14010604 | 1 | 300 |
| 14010601 | 2 | 500 |
| 14010602 | 2 | 550 |
| 14010603 | 2 | 100 |
| 14010604 | 2 | 150 |
| 14010605 | 2 | 400 |

برای محصول 1 فقط دو رکورد داریم و برای محصول 2 پنج رکورد. حالا Query معمولی AVG را اجرا کنیم.

```sql
SELECT ProductID, AVG(OrderCount) AS OrderCountAvg
FROM #GroupTableAVG08
GROUP BY ProductID
ORDER BY ProductID;
```

| ProductID | جمع OrderCount | تعداد رکوردهای موجود | AVG(OrderCount) |
|---:|---:|---:|---:|
| 1 | 400 | 2 | 200 |
| 2 | 1700 | 5 | 340 |

از دید AVG نتیجهٔ 200 کاملاً صحیح است؛ 100 و 300 دو مقدار موجود هستند. اما اگر خواستهٔ مدیر «میانگین تعداد سفارش **در هر یک از پنج روز**» باشد و نبود رکورد به معنای صفر سفارش باشد، محصول 1 در سه روز بدون سفارش نیز باید در مخرج شمارش قرار گیرد.

| روز | محصول 1 | محصول 2 |
|---|---:|---:|
| 14010601 | 100 | 500 |
| 14010602 | 0 | 550 |
| 14010603 | 0 | 100 |
| 14010604 | 300 | 150 |
| 14010605 | 0 | 400 |
| مجموع پنج روز | 400 | 1700 |
| میانگین واقعی روزانه بر مبنای پنج روز | 80 | 340 |

برای محصول 1، 400 ÷ 5 = 80 است. محصول 2 چون برای هر پنج روز سطر دارد، نتیجه همان 340 می‌شود. تفاوت 200 و 80 ناشی از مخرج متفاوت است، نه نقص در AVG.

### سه نوع نبود داده را از هم تفکیک کنیم

1. روزی که رکورد وجود دارد و OrderCount=0 است. صفر یک مقدار معلوم است و AVG آن را می‌شمارد.
2. روزی که رکورد وجود دارد ولی OrderCount=NULL است. دادهٔ شمارش نامعلوم است و AVG مقدار را نادیده می‌گیرد.
3. روزی که اصلاً رکورد وجود ندارد. هیچ سطری برای Aggregate وجود ندارد که حتی با ISNULL بررسی شود.

در نمونهٔ GroupTableAVG08 مقدار OrderCount اجباری است، پس روزهای غایب مورد سوم هستند. اینکه نبود سطر به معنی «هیچ سفارش ثبت نشده» یا «فرایند جمع‌آوری داده ناقص بوده» است باید از کسب‌وکار تأیید شود. اگر اطلاعات روز واقعاً نامعلوم باشد، گزارش 80 می‌تواند برآورد فرضی و نه میانگین اندازه‌گیری‌شده باشد؛ در این حالت بهتر است پوشش داده نیز گزارش شود.

---

## ۸. راه‌های صحیح محاسبه میانگین روزانه

### روش ۱. تقسیم بر تعداد روزهای مشخص

اسکریپت اصلی بعد از AVG از SUM(OrderCount)/5 استفاده می‌کند. در نسخهٔ آموزشی نوع Decimal و محدودهٔ تاریخ را صریح مشخص می‌کنیم.

```sql
SELECT ProductID,
       SUM(CAST(OrderCount AS decimal(19,2))) / 5 AS AverageDailyOrders
FROM #GroupTableAVG08
WHERE DateShamsi BETWEEN 14010601 AND 14010605
GROUP BY ProductID
ORDER BY ProductID;
```

| ProductID | AverageDailyOrders |
|---:|---:|
| 1 | 80 |
| 2 | 340 |

در این سناریو مخرج 5 ثابت است چون بازه دقیقاً پنج روز دارد. CAST برای جلوگیری از تقسیم صحیح و برای ظرفیت جمع مناسب است. اگر از SUM(int) / 5 استفاده شود و مجموع مضرب 5 نباشد، بخش کسری از دست می‌رود. مثلاً مجموع 402 بر 5 باید 80.4 شود؛ تقسیم صحیح 80 می‌دهد. اگر بازهٔ تاریخ تغییر کند، مخرج نیز باید بر اساس تعداد روز مناسب دوباره محاسبه شود.

### چرا COUNT(DISTINCT DateShamsi) کافی نیست؟

```sql
SELECT ProductID,
       COUNT(DISTINCT DateShamsi) AS RecordedDays,
       SUM(OrderCount) AS TotalOrders,
       SUM(CAST(OrderCount AS decimal(19,2))) /
           NULLIF(COUNT(DISTINCT DateShamsi),0) AS AverageRecordedDay
FROM #GroupTableAVG08
GROUP BY ProductID
ORDER BY ProductID;
```

برای محصول 1 RecordedDays=2 و AverageRecordedDay=200 است؛ این فرمول میانگین روزهای **دارای رکورد** را می‌دهد. اگر در یک روز چند رکورد برای همان محصول باشد، `AVG(OrderCount)` وزن هر رکورد را یکسان می‌گیرد، در حالی که جمع روزانه به تعداد روزهای متمایز نسبت داده می‌شود. برای میانگین همهٔ پنج روز باید مخرج 5 یا تقویم کامل استفاده شود.

### روش ۲. تولید تقویم کامل و LEFT JOIN

در گزارش‌های روزانهٔ واقعی، داشتن فهرست همه تاریخ‌های بازه و همهٔ محصولات مورد نظر بسیار مفید است. اگر یک محصول در هیچ روزی سفارش نداشته باشد، Queryی که فقط GroupTableAVG08 را می‌خواند اصلاً گروهی برای آن محصول تولید نمی‌کند. برای دیدن روزهای بدون رکورد و محصولات بدون سفارش، به یک منبع مستقل برای تقویم و فهرست محصولات نیاز داریم.

مثال آموزشی سه محصول دارد؛ محصول 3 عمداً هیچ رکوردی در جدول سفارش نمونه ندارد.

```sql
WITH Days AS
(
    SELECT v.DateShamsi
    FROM (VALUES (14010601),(14010602),(14010603),(14010604),(14010605))
         AS v(DateShamsi)
), Products AS
(
    SELECT v.ProductID FROM (VALUES (1),(2),(3)) AS v(ProductID)
), DailyOrders AS
(
    SELECT ProductID, DateShamsi, SUM(OrderCount) AS DailyCount
    FROM #GroupTableAVG08
    WHERE DateShamsi BETWEEN 14010601 AND 14010605
    GROUP BY ProductID, DateShamsi
)
SELECT p.ProductID,
       d.DateShamsi,
       ISNULL(o.DailyCount, 0) AS DailyCount
FROM Products AS p
CROSS JOIN Days AS d
LEFT JOIN DailyOrders AS o
    ON o.ProductID = p.ProductID
   AND o.DateShamsi = d.DateShamsi
ORDER BY p.ProductID, d.DateShamsi;
```

CROSS JOIN تمام جفت‌های محصول-روز را می‌سازد (3 × 5 = 15 سطر). LEFT JOIN اگر DailyOrders برای آن جفت سطری داشته باشد شمارش روزانه را می‌آورد و در غیر این صورت مقدارهای o به NULL تبدیل خواهند شد. اینجا با فرض کسب‌وکاری نبود سفارش معادل صفر، ISNULL(DailyCount,0) صفر را برمی‌گرداند.

گروه‌بندی داخل DailyOrders نیز مهم است: اگر چند رکورد برای همان روز و محصول وجود داشته باشد، ابتدا SUM آن‌ها را به یک شمارش روزانه تبدیل می‌کند. بدون این مرحله ممکن است LEFT JOIN یک روز را چند بار تکرار کند و میانگین دوباره اشتباه شود.

اکنون نسخهٔ خلاصهٔ همان گزارش:

```sql
WITH Days AS
(
    SELECT v.DateShamsi
    FROM (VALUES (14010601),(14010602),(14010603),(14010604),(14010605))
         AS v(DateShamsi)
), Products AS
(
    SELECT v.ProductID FROM (VALUES (1),(2),(3)) AS v(ProductID)
), DailyOrders AS
(
    SELECT ProductID, DateShamsi, SUM(OrderCount) AS DailyCount
    FROM #GroupTableAVG08
    WHERE DateShamsi BETWEEN 14010601 AND 14010605
    GROUP BY ProductID, DateShamsi
)
SELECT p.ProductID,
       COUNT(*) AS TotalDays,
       COUNT(o.DailyCount) AS RecordedDays,
       SUM(ISNULL(o.DailyCount, 0)) AS TotalOrders,
       AVG(CAST(ISNULL(o.DailyCount, 0) AS decimal(19,2))) AS AverageDailyOrders
FROM Products AS p
CROSS JOIN Days AS d
LEFT JOIN DailyOrders AS o
    ON o.ProductID = p.ProductID
   AND o.DateShamsi = d.DateShamsi
GROUP BY p.ProductID
ORDER BY p.ProductID;
```

| ProductID | TotalDays | RecordedDays | TotalOrders | AverageDailyOrders |
|---:|---:|---:|---:|---:|
| 1 | 5 | 2 | 400 | 80 |
| 2 | 5 | 5 | 1700 | 340 |
| 3 | 5 | 0 | 0 | 0 |

برای هر محصول دقیقاً پنج روز در مجموعهٔ ورودی ساخته‌ایم. AVG روی 5 مقدار (از جمله صفرهای فرضی) کار می‌کند. هم‌زمان RecordedDays نشان می‌دهد چند روز دادهٔ واقعی گزارش‌شده است. در پروژهٔ داده‌ای واقعی، به جای VALUES ثابت می‌توان از جدول Calendar/Date Dimension و جدول Products مستقل استفاده کرد. این مثال برای آشنایی با ایده است و CROSS JOIN و LEFT JOIN در جلسات مستقل خود با تمام رفتارها بررسی می‌شوند.

### میانگین در سطح روز، جلسه یا رکورد؟

فرض کن در یک روز سه بار شمار سفارش محصول ثبت شده است: 10، 15 و 25، و روز دیگر تنها یک بار عدد 50 ثبت شده. اگر هر رکورد تعداد یک بخش مستقل از سفارش‌های همان روز است، مجموع روز اول 50 و روز دوم 50 است. AVG روی چهار رکورد برابر 25 است ولی میانگین روزانه 50. اگر هر رکورد مقدار تجمعی یک Snapshot از همان روز باشد، جمع سادهٔ سه رکورد روز اول ممکن است غلط و تنها Snapshot نهایی 25 مناسب باشد. قبل از Aggregate باید معنی OrderCount و Grain ورودی را دقیق بدانیم. میانگین خوب از مدل دادهٔ خوب شروع می‌شود.

### میانگین گروه‌ها و میانگین وزنی

فرض کن در کلاس اول 2 دانشجو با میانگین 18 و کلاس دوم 8 دانشجو با میانگین 12 داریم. میانگین سادهٔ میانگین‌های کلاس‌ها `(18+12)/2=15` است. میانگین نمرهٔ همهٔ دانشجوها `(2*18 + 8*12)/10 = 13.2` است. اگر هدف یک شاخص با وزن مساوی برای هر کلاس باشد 15 معنی دارد؛ اگر هدف میانگین کل دانشجویان باشد 13.2. در همین مثال محصولات، میانگینِ میانگین‌های روزهای ثبت‌شده (200 و 340) نیز لزوماً میانگین سفارش همهٔ محصول-روزهای مورد نیاز نیست.

---

## ۹. WHERE قبل از GROUP BY؛ فیلتر سطرهای اولیه (اسکریپت دوم)

در [جلسهٔ پنجم](session-05.md) WHERE را برای انتخاب سطرها بررسی کردیم. اکنون اثر آن را روی ورودی تابع تجمعی می‌بینیم. نمونهٔ اول درخواست شمارش سفارش کارمندها به جز کارمند 9 است.

```sql
SELECT EmployeeID, COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE EmployeeID <> 9
GROUP BY EmployeeID
ORDER BY EmployeeID;
```

در ابتدا 830 سفارش داریم. کارمند 9 تعداد 43 سفارش دارد. WHERE همهٔ سطرهای او را پیش از گروه‌بندی حذف می‌کند؛ 787 سفارش باقی می‌مانند و سپس 8 گروه کارمند تشکیل می‌شوند.

| EmployeeID | Num |
|---:|---:|
| 1 | 123 |
| 2 | 96 |
| 3 | 127 |
| 4 | 156 |
| 5 | 42 |
| 6 | 67 |
| 7 | 72 |
| 8 | 104 |

کارمند 9 اصلاً سطر خروجی ندارد، زیرا پس از WHERE هیچ سفارش مربوط به او در منبع گروه‌بندی باقی نمانده است. اگر بخواهیم گروه 9 را نیز با شمارش صفر نگه داریم باید شکل گزارش را تغییر دهیم؛ این موضوع در بخش GROUP BY ALL بررسی می‌شود.

### مثال فیلتر بر اساس ستونی که در SELECT یا GROUP BY نیست

در اسکریپت دوم می‌خواهیم تعداد سفارش‌های هر کارمند را تنها برای مشتریان دارای ID کمتر از 50 بدانیم.

```sql
SELECT EmployeeID, COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE CustomerID < 50
GROUP BY EmployeeID
ORDER BY EmployeeID;
```

CustomerID در WHERE استفاده شده است ولی در SELECT و GROUP BY حضور ندارد. این کاملاً معتبر است، زیرا Predicate قبل از تشکیل گروه روی هر سطر سفارش ارزیابی می‌شود. نتیجهٔ اولیه:

| EmployeeID | Num (CustomerID < 50) |
|---:|---:|
| 1 | 67 |
| 2 | 43 |
| 3 | 75 |
| 4 | 88 |
| 5 | 15 |
| 6 | 37 |
| 7 | 36 |
| 8 | 56 |
| 9 | 30 |

برای مثال کارمند 1 مجموعاً 123 سفارش دارد اما 67 سفارش او مشتری با ID کمتر از 50 دارند. WHERE قبل از شمارش تعیین کرده فقط کدام سفارش‌ها در Num مشارکت می‌کنند. اگر CustomerID nullable و مقدار NULL داشته باشد، CustomerID < 50 نتیجه UNKNOWN دارد و آن سفارش حذف می‌شود.

### شرط WHERE روی ستون گروه‌بندی

می‌توان روی ستون گروه‌بندی نیز شرط گذاشت. مثل EmployeeID<>9. اگر فقط همین شرط مستقل روی کلید گروه باشد، در GROUP BY معمولی، نوشتن همان شرط در HAVING ممکن است نتیجه معنایی یکسان داشته باشد؛ اما WHERE روشن‌تر بیان می‌کند سطرهای مربوط به کارمند 9 از ابتدا لازم نیستند. Optimizer نیز گاهی Predicateهای مناسب را به مراحل قبلی منتقل می‌کند. این هم‌ارزی را برای GROUP BY ALL یا حالات دارای Grouping Sets به صورت کورکورانه فرض نمی‌کنیم، چون سطح گروه و placeholder NULL می‌توانند معنا را عوض کنند.

---

## ۱۰. HAVING، فیلتر روی حاصل گروه‌بندی

صورت مسئله: همهٔ مشتریانی را ببینیم که بیش از 20 سفارش داشته‌اند. عدد 20 باید با **تعداد سفارش‌های هر مشتری** مقایسه شود و این تعداد پس از GROUP BY به دست می‌آید. بنابراین WHERE روی سطر خام نمی‌تواند مستقیم Count گروه را ارزیابی کند.

### دو Query نامعتبر در اسکریپت

```sql
-- Invalid: Num is a SELECT alias defined after WHERE.
-- SELECT CustomerID, COUNT(OrderID) AS Num
-- FROM dbo.Orders
-- WHERE Num > 20
-- GROUP BY CustomerID;

-- Invalid: aggregate of the same query level in WHERE.
-- SELECT CustomerID, COUNT(OrderID) AS Num
-- FROM dbo.Orders
-- WHERE COUNT(OrderID) > 20
-- GROUP BY CustomerID;
```

در مورد اول، Num یک Alias خروجی است و هنگام Binding WHERE در دسترس نیست. در مورد دوم، COUNT(OrderID) متعلق به نتیجهٔ یک گروه است و WHERE همان Scope قبل از تشکیل گروه کار می‌کند. این خطاها از قواعد منطقی Query ناشی می‌شوند.

### شکل صحیح

```sql
SELECT CustomerID, COUNT(OrderID) AS Num
FROM dbo.Orders
GROUP BY CustomerID
HAVING COUNT(OrderID) > 20
ORDER BY Num DESC, CustomerID ASC;
```

| CustomerID | Num |
|---:|---:|
| 71 | 31 |
| 20 | 30 |
| 63 | 28 |

در دادهٔ نمونه از 89 گروه مشتری، فقط سه گروه Count بیشتر از 20 دارند. `HAVING COUNT(OrderID) >= 20` با `> 20` از نظر معنی فرق دارد؛ در مجموعه‌ای که مشتری با دقیقاً 20 سفارش داشته باشیم نتیجهٔ دو شرط متفاوت خواهد بود. مرز را از صورت مسئله انتخاب کنیم.

### HAVING و نام مستعار (Alias)

در SQL Server، SELECT Alias مانند Num در HAVING همان Query معمولاً قابل استفاده نیست. می‌نویسیم `HAVING COUNT(OrderID) > 20` حتی اگر Count در SELECT با Alias Num ظاهر شده باشد. ORDER BY می‌تواند از Num استفاده کند، چون در ترتیب منطقی بعد از SELECT است.

اگر می‌خواهیم شرط روی Alias ساده‌تر نوشته شود، می‌توان خروجی گروه‌بندی را در CTE قرار داد.

```sql
WITH CustomerOrders AS
(
    SELECT CustomerID, COUNT(OrderID) AS Num
    FROM dbo.Orders
    GROUP BY CustomerID
)
SELECT CustomerID, Num
FROM CustomerOrders
WHERE Num > 20
ORDER BY Num DESC, CustomerID;
```

در Query بیرونی، Num یک ستون از منبع CustomerOrders است و WHERE روی آن معتبر است. این روش نتیجهٔ معنایی HAVING در نمونه را حفظ می‌کند. بنابراین عبارت «در WHERE هیچ Aggregateای نمی‌تواند استفاده شود» باید دقیق‌تر مطرح شود؛ Aggregate مستقیم در WHERE همان Query Level نامعتبر است، اما WHERE می‌تواند با نتیجهٔ تجمیع در Subquery یا منبع دیگر کار کند. مثلاً شرط `Freight > (SELECT AVG(Freight) FROM dbo.Orders)` مقایسه با نتیجهٔ Scalar Subquery دیگری است.

---

## ۱۱. ترتیب منطقی WHERE، GROUP BY، HAVING و SELECT

```text
FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> TOP
```

برای JOIN، مراحل منطقی مربوط به ON و JOIN نیز پیش از WHERE در نظر گرفته می‌شوند. Optimizer ممکن است اجرای فیزیکی دیگری بسازد، اما این مدل تعیین می‌کند چه نام‌ها و چه مفهوم‌هایی در هر مرحله قابل دسترسی‌اند.

| مرحله | ورودی | نمونه |
|---|---|---|
| WHERE | سطر قبل از گروه‌بندی | OrderDate >= ...، EmployeeID <> 8 |
| GROUP BY | سطرهای باقی‌مانده | CustomerID، EmployeeID و Year |
| HAVING | گروه ساخته‌شده | COUNT(*) > 70، SUM(Freight) > 1000 |
| SELECT | گروه یا سطر معتبر | کلید گروه و Aggregateها |
| ORDER BY | خروجی قابل نمایش | Num DESC، CustomerID ASC |

### آزمایش کوچک تفاوت WHERE و HAVING

```sql
SELECT v.CustomerID, SUM(v.Amount) AS TotalAmount
FROM (VALUES (1,70),(1,80),(2,120),(2,20),(3,60)) AS v(CustomerID,Amount)
WHERE v.Amount > 100
GROUP BY v.CustomerID;

SELECT v.CustomerID, SUM(v.Amount) AS TotalAmount
FROM (VALUES (1,70),(1,80),(2,120),(2,20),(3,60)) AS v(CustomerID,Amount)
GROUP BY v.CustomerID
HAVING SUM(v.Amount) > 100;
```

| Query | خروجی |
|---|---|
| WHERE Amount > 100 | مشتری 2 با مجموع 120 |
| HAVING SUM(Amount) > 100 | مشتری 1 با مجموع 150 و مشتری 2 با مجموع 140 |

در Query اول فقط سطرهای دارای مبلغ بالای 100 برای محاسبه باقی می‌مانند. در Query دوم تمام سفارش‌ها در مجموع شرکت می‌کنند و بعد گروه‌های دارای مجموع بالای 100 حفظ می‌شوند. مشتری 1 هیچ سفارش منفرد بالای 100 ندارد ولی مجموعش 150 است. این مثال تفاوت فیلتر روی سطر و فیلتر روی گروه را کاملاً نشان می‌دهد.

---

## ۱۲. استفادهٔ همزمان WHERE و HAVING

در اسکریپت دوم درخواست «کارمندانی با بیش از 70 سفارش، به جز کارمند 8» وجود دارد. ابتدا سطرهای کارمند 8 را حذف و سایر گروه‌ها را بر اساس تعداد سفارش فیلتر می‌کنیم.

```sql
SELECT EmployeeID, COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE EmployeeID <> 8
GROUP BY EmployeeID
HAVING COUNT(OrderID) > 70
ORDER BY Num DESC, EmployeeID;
```

| EmployeeID | Num |
|---:|---:|
| 4 | 156 |
| 3 | 127 |
| 1 | 123 |
| 2 | 96 |
| 7 | 72 |

کارمند 8 با 104 سفارش در گروه‌های ورودی تشکیل نمی‌شود. کارمندان 5، 6 و 9 کمتر یا مساوی 70 سفارش دارند و توسط HAVING رد می‌شوند. نتیجه پنج گروه است. اگر شرط EmployeeID<>8 را به HAVING منتقل کنیم، در GROUP BY عادی بر اساس EmployeeID ممکن است نتیجهٔ یکسانی حاصل شود، ولی WHERE نشان می‌دهد این سطرها از ابتدا مورد نیاز نیستند و برای بار کاری نیز می‌تواند مستقیم‌تر باشد.

### گزارش سالانهٔ مشتری 71، مثال دیگر اسکریپت

هر سال، تعداد سفارش و مجموع هزینهٔ ارسال مشتری 71 را می‌خواهیم.

```sql
SELECT CustomerID,
       YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS NumOrders,
       SUM(Freight) AS TotalFreight
FROM dbo.Orders
WHERE CustomerID = 71
GROUP BY CustomerID, YEAR(OrderDate)
ORDER BY OrderYear;
```

| CustomerID | OrderYear | NumOrders | TotalFreight |
|---:|---:|---:|---:|
| 71 | 2014 | 3 | 429.99 |
| 71 | 2015 | 17 | 3113.50 |
| 71 | 2016 | 11 | 3140.21 |
| مجموع | | 31 | 6683.70 |

سطر مجموع در جدول بالا برای کنترل دستی است؛ Query اصلی فقط سه سطر سال دارد. برای خودکار ساختن سطر مجموع به GROUPING SETS یا ROLLUP می‌رسیم. این مثال دو مرحله دارد: WHERE فقط 31 سفارش مشتری 71 را عبور می‌دهد و GROUP BY سه گروه کاربر-سال می‌سازد. اگر فقط YEAR(OrderDate) را GROUP کنیم و CustomerID را در SELECT نیاوریم، از آنجا که WHERE فقط یک مشتری را نگه داشته، تعدادها و مبالغ سالانه همان خواهند بود. وقتی ستون CustomerID را در خروجی غیرتجمعی می‌خواهیم، تعریف صریح آن در GROUP BY مطابق قواعد SQL Server مناسب است.

### نمونهٔ کاربردی ترکیبی در پروژه

می‌خواهیم کارمندانی را پیدا کنیم که در سال 2015 حداقل 20 سفارش مشتریان خاص ثبت کرده‌اند و مجموع حمل آن گروه بیش از 1000 است.

```sql
SELECT EmployeeID, COUNT(*) AS Num, SUM(Freight) AS TotalFreight
FROM dbo.Orders
WHERE OrderDate >= '20150101' AND OrderDate < '20160101'
  AND CustomerID IN (1,20,63,71,85)
GROUP BY EmployeeID
HAVING COUNT(*) >= 20 AND SUM(Freight) > 1000
ORDER BY TotalFreight DESC, EmployeeID;
```

شرط تاریخ و مجموعه مشتری روی سطرها اعمال می‌شود. پس از تشکیل هر گروه کارمند، تعداد و مجموع Freight بررسی می‌شوند. هر دو شرط گروهی باید TRUE باشند. ممکن است این Query با دادهٔ فعلی فقط چند گروه یا حتی هیچ گروهی بدهد؛ اعتبار Query از تعریف صحیح مسئله و نه لزوماً وجود نتیجه می‌آید.

---

## ۱۳. TOP بعد از GROUP BY؛ پنج مشتری برتر

در اسکریپت دوم می‌خواهیم پنج مشتری دارای بیشترین سفارش را پیدا کنیم.

```sql
SELECT TOP (5) CustomerID,
       COUNT(OrderID) AS Num
FROM dbo.Orders
GROUP BY CustomerID
ORDER BY Num DESC, CustomerID ASC;
```

| CustomerID | Num |
|---:|---:|
| 71 | 31 |
| 20 | 30 |
| 63 | 28 |
| 24 | 19 |
| 37 | 19 |

ابتدا 89 گروه مشتری ساخته می‌شود، سپس تعداد هر گروه مرتب می‌شود و پنج سطر نتیجه برمی‌گردد. در نسخهٔ اصلی فقط ORDER BY Num DESC آمده بود؛ برای ترتیب قطعی در صورت تساوی CustomerID را نیز اضافه کردیم. در دادهٔ اولیه دو مشتری 24 و 37 هر دو 19 سفارش دارند و به عنوان رتبه‌های چهارم و پنجم نمایش داده می‌شوند.

اگر مدیر می‌خواهد تمامی مشتریان هم‌رتبهٔ پنجم را نیز ببیند، باید TOP WITH TIES را طبق معیار تعداد انتخاب کند:

```sql
SELECT TOP (5) WITH TIES CustomerID, COUNT(OrderID) AS Num
FROM dbo.Orders
GROUP BY CustomerID
ORDER BY Num DESC;
```

در دادهٔ اولیه همین پنج مشتری وجود دارند زیرا مشتری ششم 18 سفارش دارد. ولی در صورت تساوی بیشتر، تعداد خروجی می‌تواند بیش از پنج شود. برای حفظ همهٔ مشتری‌های هم‌رتبه و هم‌زمان مرتب‌سازی خروجی بر اساس ID، می‌توان ترتیب ID را در Query بیرونی تعریف کرد. اگر CustomerID یکتا را در ORDER BY همان TOP WITH TIES اضافه کنیم، برابری Count همراه با ID دیگر تساوی محسوب نمی‌شود. این همان بحث جلسهٔ ششم دربارهٔ معیارهای مرزی است.

### اشتباه: TOP روی سفارش‌های خام انجام شود

اگر ابتدا TOP(5) سفارش را انتخاب و بعد آن‌ها را بر اساس CustomerID گروه‌بندی کنیم، تعداد سفارش‌های هر مشتری تنها در همان پنج سفارش محاسبه می‌شود. چنین نتیجه‌ای مفهوم «پنج مشتری برتر کل فروشگاه» را ندارد. هنگام طراحی گزارش، اول Grain مورد نیاز را بساز و سپس TOP را در Scope مناسب اعمال کن.

---

## ۱۴. نقش ستون‌ها در SELECT، WHERE، GROUP BY و HAVING

در اسکریپت دوم چند مثال مهم دربارهٔ قواعد حضور ستون‌ها آمده است. این موارد را با دادهٔ واقعی بررسی می‌کنیم.

### ۱. ستون در WHERE باشد ولی در SELECT نباشد

همان Query CustomerID<50 نمونهٔ معتبر این حالت بود.

```sql
SELECT EmployeeID, COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE CustomerID < 50
GROUP BY EmployeeID;
```

CustomerID فقط سطرها را محدود می‌کند. لازم نیست در خروجی یا کلید گروه‌بندی حاضر باشد.

### ۲. Aggregate در HAVING باشد ولی در SELECT نمایش داده نشود

```sql
SELECT EmployeeID, CustomerID
FROM dbo.Orders
GROUP BY EmployeeID, CustomerID
HAVING COUNT(OrderID) > 5
ORDER BY EmployeeID, CustomerID;
```

| EmployeeID | CustomerID | تعداد واقعی سفارش (نمایش داده نشده در Query) |
|---:|---:|---:|
| 1 | 71 | 6 |
| 2 | 63 | 6 |
| 3 | 5 | 6 |
| 8 | 24 | 6 |

در SELECT Count را نشان نداده‌ایم ولی HAVING بر اساس آن گروه‌ها را بررسی می‌کند. برای خروجی قابل بررسی می‌توان COUNT(OrderID) AS Num را افزود. در HAVING می‌توان شرطی از Grouping Key معتبر یا Aggregate تعریف کرد؛ وجود آن در SELECT الزام‌آور نیست. برای مثال `HAVING EmployeeID > 1` در گروه‌بندی EmployeeID معتبر است، اما معمولاً شرط مستقیم روی سطرها را در WHERE می‌گذاریم.

### ۳. یک ستون در دو نقش

```sql
SELECT c.City, COUNT(c.City) AS Num
FROM dbo.Customers AS c
GROUP BY c.City
ORDER BY c.City;
```

City هم کلید گروه و هم Expression ورودی COUNT است. این دو نقش مستقل‌اند؛ City گروه را تعیین می‌کند و COUNT(City) تعداد مقادیر معلوم در گروه را می‌شمارد. در دیتابیس نمونه City اجباری است و در نتیجه تعداد مشتریان هر شهر با COUNT(*) معادل است. در ساختار دارای City NULL، گروه NULL به وجود می‌آید ولی COUNT(City) برای آن صفر می‌شود؛ برای تعداد سطرهای گروه معمولاً COUNT(*) مناسب است.

دادهٔ اولیه 28 گروه شهر دارد و تعداد مشتریان تهران در این Query برابر 14 است. این شمارش کل مشتری تهران است، در حالی که اگر State و City را همزمان گروه‌بندی کنیم، 13 مشتری State تهران و یک مشتری با State نامعلوم برای City تهران در دو گروه مستقل قرار می‌گیرند.

### ۴. Aggregate بدون GROUP BY

```sql
SELECT COUNT(c.City) AS Num
FROM dbo.Customers AS c
WHERE c.State IN (N'یزد', N'کرمان');
```

تعداد مشتریان دارای استان یزد یا کرمان در دادهٔ نمونه برابر 8 است. SQL Server بدون GROUP BY تمام سطرهای واجد شرایط را یک گروه ضمنی در نظر می‌گیرد. اگر City در SELECT به عنوان ستون غیر Aggregate اضافه شود، برای به ازای هر شهر باید آن را Group کنیم.

### ۵. HAVING بدون GROUP BY

HAVING برای یک گروه سراسری نیز معتبر است، در صورتی که SELECT با سطح تجمع سازگار باشد.

```sql
SELECT COUNT(*) AS Num
FROM dbo.Customers
HAVING COUNT(*) > 0;
```

یک سطر با Num=91 برمی‌گردد. اگر شرط False باشد، حتی همان یک سطر خلاصه نیز حذف می‌شود. نمونهٔ نامعتبر اسکریپت:

```sql
-- Invalid: CustomerID is neither grouped nor aggregated.
-- SELECT c.CustomerID FROM dbo.Customers AS c
-- HAVING COUNT(c.State) > 0;
```

وجود HAVING دارای COUNT باعث می‌شود Query با گروه ضمنی کل مجموعه رفتار کند، ولی CustomerID نمایندهٔ یک سطر معین نیست و نمی‌تواند به صورت غیرتجمعی انتخاب شود. اگر واقعاً به ازای هر مشتری می‌خواهیم State معلوم را بررسی کنیم، Query سادهٔ زیر از همه روشن‌تر است:

```sql
SELECT CustomerID FROM dbo.Customers
WHERE State IS NOT NULL;
```

یا اگر صورت مسئله به عمد می‌خواهد گروه مشتری و COUNT(State) را ارزیابی کند:

```sql
SELECT CustomerID FROM dbo.Customers
GROUP BY CustomerID
HAVING COUNT(State) > 0;
```

در ساختار اولیهٔ مشتریان با CustomerID یکتا، هر گروه یک سطر دارد و شرط COUNT(State)>0 معادل معلوم بودن State است. در دادهٔ نمونه شش مشتری State نامعلوم دارند، بنابراین 85 مشتری دارای State معلوم‌اند. Query نخست برای همین خواسته مستقیم‌تر است.

---

## ۱۵. چند گزارش گروهی از یک منبع؛ GROUPING SETS

گاهی مدیر فروش از سفارش‌های یک مجموعهٔ مشخص سه گزارش مختلف می‌خواهد. برای مثال از سفارش‌های مشتریان 1 و 2:

1. تعداد سفارش به ازای هر کارمند و مشتری.
2. تعداد سفارش به ازای هر مشتری و سال.
3. تعداد سفارش به ازای هر کارمند و سال.

هر گزارش Grouping Key متفاوتی دارد. اگر هر سه را در یک GROUP BY معمولی با کلید `(EmployeeID, CustomerID, YEAR(OrderDate))` ترکیب کنیم، یک گزارش به ازای **ترکیب هر سه ویژگی** خواهیم داشت. این Grain ریزتر از هر سه گزارش مورد نیاز است و با ساخت سه گروه‌بندی مستقل تفاوت دارد.

### دادهٔ اولیهٔ مشتری 1 و 2

```sql
SELECT OrderID, EmployeeID, CustomerID, OrderDate
FROM dbo.Orders
WHERE CustomerID IN (1,2)
ORDER BY CustomerID, OrderDate, OrderID;
```

در دیتابیس آموزشی مشتری 1 دارای 6 سفارش و مشتری 2 دارای 4 سفارش است. پس هر گزارش از 10 سفارش مشترک استفاده می‌کند، ولی روش گروه‌بندی فرق دارد.

### گزارش اول: کارمند-مشتری

```sql
SELECT EmployeeID, CustomerID, COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE CustomerID = 1 OR CustomerID = 2
GROUP BY EmployeeID, CustomerID
ORDER BY EmployeeID, CustomerID;
```

| EmployeeID | CustomerID | Num |
|---:|---:|---:|
| 1 | 1 | 2 |
| 3 | 1 | 1 |
| 3 | 2 | 2 |
| 4 | 1 | 2 |
| 4 | 2 | 1 |
| 6 | 1 | 1 |
| 7 | 2 | 1 |
| مجموع | | 10 |

نتیجه هفت گروه است. سال در این گزارش نقشی ندارد و همه سال‌ها در هر جفت کارمند-مشتری ترکیب شده‌اند. سطر مجموع در جدول برای کنترل دستی است و در Query اصلی وجود ندارد.

### گزارش دوم: مشتری-سال

```sql
SELECT CustomerID, YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE CustomerID IN (1,2)
GROUP BY CustomerID, YEAR(OrderDate)
ORDER BY CustomerID, OrderYear;
```

| CustomerID | OrderYear | Num |
|---:|---:|---:|
| 1 | 2015 | 3 |
| 1 | 2016 | 3 |
| 2 | 2014 | 1 |
| 2 | 2015 | 2 |
| 2 | 2016 | 1 |
| مجموع | | 10 |

پنج گروه تشکیل می‌شوند. EmployeeID در این سطح گزارش حذف شده، به این معنا که سفارش‌های همهٔ کارمندان هر سال و مشتری با هم جمع شده‌اند.

### گزارش سوم: کارمند-سال

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE CustomerID IN (1,2)
GROUP BY EmployeeID, YEAR(OrderDate)
ORDER BY EmployeeID, OrderYear;
```

| EmployeeID | OrderYear | Num |
|---:|---:|---:|
| 1 | 2016 | 2 |
| 3 | 2015 | 2 |
| 3 | 2016 | 1 |
| 4 | 2015 | 2 |
| 4 | 2016 | 1 |
| 6 | 2015 | 1 |
| 7 | 2014 | 1 |
| مجموع | | 10 |

این گزارش هفت گروه دارد. هر سه گزارش از یک مجموعهٔ 10 سفارش شروع شده‌اند، ولی مجموعۀ ستون‌های گروه‌بندی متفاوت است. پس مجموع تعداد هر گزارش برابر 10 است، زیرا هر سفارش در یکی از گروه‌های همان گزارش شرکت می‌کند.

---

## ۱۶. GROUPING SETS چگونه کار می‌کند؟

SQL Server با GROUPING SETS اجازه می‌دهد چند مجموعهٔ مستقل از Grouping Keyها را در یک دستور مشخص کنیم. Syntax عمومی:

```text
GROUP BY GROUPING SETS
(
    (grouping_expression_1, grouping_expression_2),
    (grouping_expression_3),
    ()
)
```

هر عنصر داخل پرانتز یک مجموعهٔ گروه‌بندی است. `()` گروه‌بندی خالی (Grand Total) است که خلاصهٔ کل مجموعهٔ واجد شرایط را تولید می‌کند. در اسکریپت سوم، همان سه مجموعهٔ دوستونی را در یک Query ترکیب می‌کنیم:

```sql
SELECT EmployeeID, CustomerID,
       YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE CustomerID IN (1,2)
GROUP BY GROUPING SETS
(
    (EmployeeID, CustomerID),
    (EmployeeID, YEAR(OrderDate)),
    (CustomerID, YEAR(OrderDate))
);
```

در هر سه مجموعه یک یا دو ستون موجود و یک ستون از سه ستون خروجی در آن مجموعه حضور ندارد. SQL Server برای ستون گروه‌بندی‌نشده در آن سطح، NULL placeholder قرار می‌دهد. در Group اول OrderYear، در Group دوم CustomerID و در Group سوم EmployeeID به صورت NULL دیده خواهد شد. این NULLها همیشه به معنی مقدار ناموجود اولیهٔ داده نیستند؛ ممکن است به معنی «همهٔ اعضای این بعد در سطح خلاصهٔ فعلی» باشند.

نتیجهٔ کامل شامل 19 سطر است (7 + 7 + 5). برای خوانایی جدول زیر آن‌ها را بر اساس سطح گزارش مرتب کرده‌ایم. Query اصلی بدون ORDER BY ترتیب مشخصی درخواست نکرده است.

| EmployeeID | CustomerID | OrderYear | Num | نوع گزارش |
|---:|---:|---:|---:|---|
| 1 | 1 | NULL | 2 | کارمند-مشتری |
| 3 | 1 | NULL | 1 | کارمند-مشتری |
| 3 | 2 | NULL | 2 | کارمند-مشتری |
| 4 | 1 | NULL | 2 | کارمند-مشتری |
| 4 | 2 | NULL | 1 | کارمند-مشتری |
| 6 | 1 | NULL | 1 | کارمند-مشتری |
| 7 | 2 | NULL | 1 | کارمند-مشتری |
| 1 | NULL | 2016 | 2 | کارمند-سال |
| 3 | NULL | 2015 | 2 | کارمند-سال |
| 3 | NULL | 2016 | 1 | کارمند-سال |
| 4 | NULL | 2015 | 2 | کارمند-سال |
| 4 | NULL | 2016 | 1 | کارمند-سال |
| 6 | NULL | 2015 | 1 | کارمند-سال |
| 7 | NULL | 2014 | 1 | کارمند-سال |
| NULL | 1 | 2015 | 3 | مشتری-سال |
| NULL | 1 | 2016 | 3 | مشتری-سال |
| NULL | 2 | 2014 | 1 | مشتری-سال |
| NULL | 2 | 2015 | 2 | مشتری-سال |
| NULL | 2 | 2016 | 1 | مشتری-سال |

**مهم:** هر سفارش در هر کدام از سه گزارش یک بار شمارش شده است. اگر Num را در تمام 19 سطر یک‌جا SUM کنیم، حاصل 30 خواهد بود. اما تعداد سفارش‌های اصلی تنها 10 است. جمع 30 به معنی 30 سفارش واقعی نیست؛ سه سطح مختلف گزارش همگی همان 10 سفارش را خلاصه کرده‌اند. در Layer گزارش باید Dimension و سطح هر سطر مشخص باشد، تا subtotalها یا گروه‌های متفاوت با هم دوباره جمع نشوند.

### قانون حضور ستون‌های SELECT

عبارت‌های عادی و غیرتجمعی SELECT باید در حداقل یکی از مجموعه‌های GROUPING SETS به عنوان کلیدهای گروه‌بندی حضور داشته باشند یا از کلید معتبر قابل تعیین باشند. در مثال فوق EmployeeID، CustomerID و YEAR(OrderDate) هر کدام در بعضی مجموعه‌ها وجود دارند. SQL Server به طور منطقی گروه‌هایی را که آن ستون یا Expression در آن‌ها حذف شده با NULL علامت‌گذاری می‌کند. اگر مثلاً OrderID خام را در SELECT اضافه کنیم در حالی که در هیچ مجموعه‌ای گروه‌بندی نشده و Aggregate نیست، Query سطح‌های مختلف اطلاعات را ناسازگار ترکیب می‌کند و خطای Binding خواهد داشت.

### GROUPING SETS از نظر منطقی شبیه UNION ALL

```sql
SELECT EmployeeID, CustomerID,
       CAST(NULL AS int) AS OrderYear,
       COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE CustomerID IN (1,2)
GROUP BY EmployeeID, CustomerID

UNION ALL

SELECT EmployeeID, CAST(NULL AS int) AS CustomerID,
       YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE CustomerID IN (1,2)
GROUP BY EmployeeID, YEAR(OrderDate)

UNION ALL

SELECT CAST(NULL AS int) AS EmployeeID,
       CustomerID, YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE CustomerID IN (1,2)
GROUP BY CustomerID, YEAR(OrderDate);
```

هر بخش چهار ستون با ترتیب و نوع سازگار تولید می‌کند. UNION ALL سه Result Set را کنار هم قرار می‌دهد. GROUPING SETS همان معنا را با تعریف متمرکز کلیدها و Aggregate ارائه می‌کند. در صورتی که گروه‌های یکسان به طور عمدی چند بار درخواست شوند، SQL Server لزوماً آن‌ها را حذف نمی‌کند. UNION بدون ALL نیز ممکن است سطرهای برابر خروجی را حذف کند و در نتیجه متفاوت باشد. جزئیات Set Operationها در درس مربوط بررسی خواهد شد. [GROUPING SETS در مستندات SQL Server](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-group-by-transact-sql#group-by-grouping-sets-)

از نظر کارایی نمی‌توان گفت UNION ALL همیشه سه بار Scan و GROUPING SETS همیشه یک بار Scan انجام می‌دهد. Optimizer با توجه به ساختار، Index، حجم داده و شکل گروه‌ها Plan انتخاب می‌کند. تعریف یک منبع مشترک در GROUPING SETS می‌تواند امکان استفادهٔ مشترک از پردازش یا کاهش تکرار کد را فراهم کند. برای قضاوت قطعی باید Actual Plan و I/O را ببینیم.

---

## ۱۷. مرتب‌سازی سفارشی GROUPING SETS با CASE

در Query اولیهٔ اسکریپت سوم ترتیب زیر برای سطح‌های گزارش نوشته شده است.

```sql
SELECT EmployeeID, CustomerID,
       YEAR(OrderDate) AS OrderYear, COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE CustomerID IN (1,2)
GROUP BY GROUPING SETS
(
    (EmployeeID,CustomerID),
    (EmployeeID,YEAR(OrderDate)),
    (CustomerID,YEAR(OrderDate))
)
ORDER BY CASE
             WHEN YEAR(OrderDate) IS NULL THEN 1
             WHEN EmployeeID IS NULL THEN 3
             WHEN CustomerID IS NULL THEN 2
         END,
         EmployeeID, CustomerID, OrderYear;
```

در دادهٔ نمونه OrderDate و EmployeeID اجباری‌اند و WHERE نیز فقط CustomerID=1 یا 2 را قبول می‌کند. بنابراین در این Query خاص هر NULL مشاهده‌شده در سه ستون گزارش به دلیل حذف آن کلید از Grouping Set است. CASE به کمک این ویژگی، گروه کارمند-مشتری را رتبه 1، گروه کارمند-سال را رتبه 2 و گروه مشتری-سال را رتبه 3 قرار می‌دهد. معیارهای تکمیلی EmployeeID، CustomerID و OrderYear برای مرتب کردن گروه‌های هم‌رتبه اضافه شده‌اند تا نمایش قابل پیش‌بینی‌تر باشد.

اما در دادهٔ دیگری که مقدار واقعی NULL مجاز است، تشخیص نوع گروه با IS NULL به تنهایی ممکن است اشتباه باشد. راه درست و عمومی استفاده از توابع GROUPING و GROUPING_ID است که موتور اطلاعات سطح گروه‌بندی را مستقیماً ارائه می‌دهد.

---

## ۱۸. تفاوت NULL داده‌ای با NULL خلاصه؛ تابع GROUPING

فرض کن سه مشتری با Region=غرب و دو مشتری با Region=NULL داریم. می‌خواهیم تعداد به ازای هر Region و سپس مجموع کل را نمایش دهیم.

```sql
SELECT Region, COUNT(*) AS Num
FROM dbo.Customers
GROUP BY GROUPING SETS ((Region), ());
```

در دادهٔ اصلی، پنج گروه Region و یک سطر مجموع داریم. مسئله آن است که Region=NULL در گروه واقعی برابر 59 مشتری، و Region=NULL در سطر مجموع برابر 91 مشتری است. هر دو در خروجی NULL دیده می‌شوند، ولی معنایشان متفاوت است.

تابع `GROUPING(Region)` مقدار 1 نشان می‌دهد Region برای آن سطر خروجی در سطح گروه‌بندی حاضر نیست؛ مقدار 0 نشان می‌دهد Region یکی از کلیدهای گروه فعلی است، حتی اگر **خود مقدار داده** NULL باشد.

```sql
SELECT Region,
       GROUPING(Region) AS IsTotal,
       COUNT(*) AS Num
FROM dbo.Customers
GROUP BY GROUPING SETS ((Region), ())
ORDER BY IsTotal, Num DESC;
```

| Region | IsTotal | Num |
|---|---:|---:|
| NULL | 0 | 59 |
| مرکز | 0 | 16 |
| غرب | 0 | 8 |
| شمال | 0 | 7 |
| جنوب | 0 | 1 |
| NULL | 1 | 91 |

برای Label گزارش بهتر است اول نوع NULL را تشخیص دهیم.

```sql
SELECT CASE
           WHEN GROUPING(Region) = 1 THEN N'کل مشتریان'
           WHEN Region IS NULL THEN N'منطقه نامشخص'
           ELSE Region
       END AS RegionLabel,
       COUNT(*) AS Num
FROM dbo.Customers
GROUP BY GROUPING SETS ((Region), ())
ORDER BY GROUPING(Region), Num DESC;
```

اگر فقط از `ISNULL(Region,N'کل مشتریان')` استفاده کنیم، هر دو سطر NULL را به کل مشتریان برچسب می‌زنیم و گزارش اشتباه نمایش داده می‌شود. GROUPING کمک می‌کند معلوم شود NULL از دادهٔ اصلی آمده یا از حذف آن بعد در سطح خلاصه. [مستندات GROUPING](https://learn.microsoft.com/en-us/sql/t-sql/functions/grouping-transact-sql)

### GROUPING داخل Query مشتری 1 یا 2

```sql
SELECT EmployeeID, CustomerID, YEAR(OrderDate) AS OrderYear,
       GROUPING(EmployeeID) AS EmployeeOmitted,
       GROUPING(CustomerID) AS CustomerOmitted,
       GROUPING(YEAR(OrderDate)) AS YearOmitted,
       COUNT(*) AS Num
FROM dbo.Orders
WHERE CustomerID IN (1,2)
GROUP BY GROUPING SETS
(
    (EmployeeID, CustomerID),
    (EmployeeID, YEAR(OrderDate)),
    (CustomerID, YEAR(OrderDate))
);
```

| Grouping Set | EmployeeOmitted | CustomerOmitted | YearOmitted |
|---|---:|---:|---:|
| EmployeeID, CustomerID | 0 | 0 | 1 |
| EmployeeID, Year | 0 | 1 | 0 |
| CustomerID, Year | 1 | 0 | 0 |

عدد 0 یعنی آن ستون یا Expression در کلید گروه حاضر است و 1 یعنی در این سطح حذف شده است. این معیار به مقدار واقعی ستون وابسته نیست. به همین دلیل برای تفکیک خلاصه‌ها قابل اتکاتر از IS NULL است.

---

## ۱۹. GROUPING_ID، شناسهٔ سطح گزارش

وقتی چند Grouping Set داریم، می‌خواهیم نوع گزارش هر سطر را با یک مقدار عددی مشخص کنیم. GROUPING_ID مجموعهٔ flagهای GROUPING را به یک عدد صحیح تبدیل می‌کند. ترتیب آرگومان‌های تابع هر بیت را مشخص می‌کند. آرگومان آخر، بیت کم‌ارزش‌تر است.

برای مثال:

```sql
GROUPING_ID(EmployeeID, CustomerID, YEAR(OrderDate))
```

یعنی وزن EmployeeID برابر 4، CustomerID برابر 2 و Year برابر 1 است. در سطح‌هایی که ستون حذف شده، وزن مربوط به آن ستون در مقدار نهایی شرکت می‌کند.

| Grouping Set | بیت Employee | بیت Customer | بیت Year | GroupingID |
|---|---:|---:|---:|---:|
| Employee, Customer, Year | 0 | 0 | 0 | 0 |
| Employee, Customer | 0 | 0 | 1 | 1 |
| Employee, Year | 0 | 1 | 0 | 2 |
| Customer, Year | 1 | 0 | 0 | 4 |
| مجموع کل `()` | 1 | 1 | 1 | 7 |

سه مجموعهٔ اسکریپت فقط GroupingIDهای 1، 2 و 4 را تولید می‌کنند. اگر کنار آنها `()` را نیز اضافه کنیم سطر مجموع کل با ID=7 ظاهر خواهد شد.

```sql
SELECT EmployeeID, CustomerID, YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num,
       GROUPING_ID(EmployeeID, CustomerID, YEAR(OrderDate)) AS GroupingLevel
FROM dbo.Orders
WHERE CustomerID IN (1,2)
GROUP BY GROUPING SETS
(
    (EmployeeID, CustomerID),
    (EmployeeID, YEAR(OrderDate)),
    (CustomerID, YEAR(OrderDate)),
    ()
)
ORDER BY GroupingLevel, EmployeeID, CustomerID, OrderYear;
```

اکنون چهار سطح با 20 سطر داریم (7+7+5+1). سطر Grand Total مقدار Num=10 و GroupingLevel=7 خواهد داشت. با افزودن این سطح، مجموع همه Numها 40 می‌شود که باز هم چهار خلاصه از 10 سفارش است، نه تعداد کل 40 سفارش.

### استفاده در قرارداد API

API می‌تواند سطرها را با فیلد GroupingLevel یا ReportType مشخص به Frontend بفرستد. Frontend بر اساس نوع گزارش در جدول مناسب نمایش می‌دهد و فقط سطر Grand Total را در عنوان مجموع قرار می‌دهد. اگر فیلدهای EmployeeID یا CustomerID nullable باشند، کد C# باید بین مقدار واقعی null و حذف بعد در سطح گروه تمایز قائل شود. این موضوع خصوصاً در Report خروجی grouped data و chartهای چندسطحی اهمیت دارد.

```sql
SELECT CASE GROUPING_ID(EmployeeID, CustomerID, YEAR(OrderDate))
           WHEN 1 THEN N'کارمند و مشتری'
           WHEN 2 THEN N'کارمند و سال'
           WHEN 4 THEN N'مشتری و سال'
           WHEN 7 THEN N'مجموع کل'
           ELSE N'سطح دیگر'
       END AS ReportType,
       EmployeeID, CustomerID, YEAR(OrderDate) AS OrderYear,
       COUNT(*) AS Num
FROM dbo.Orders
WHERE CustomerID IN (1,2)
GROUP BY GROUPING SETS
(
    (EmployeeID,CustomerID),
    (EmployeeID,YEAR(OrderDate)),
    (CustomerID,YEAR(OrderDate)),
    ()
)
ORDER BY GROUPING_ID(EmployeeID,CustomerID,YEAR(OrderDate)),
         EmployeeID, CustomerID, OrderYear;
```

عدد GroupingID به ترتیب آرگومان‌ها وابسته است؛ اگر ترتیب آرگومان را عوض کنیم وزن بیت‌ها تغییر می‌کند. در CASE و قرارداد Client باید ترتیب ثابت و مشخصی انتخاب کنیم. [مستندات GROUPING_ID](https://learn.microsoft.com/en-us/sql/t-sql/functions/grouping-id-transact-sql)

---

## ۲۰. ROLLUP و CUBE، آشنایی با شکل‌های رایج Grouping Sets

موضوع اصلی درس GROUPING SETS است، ولی SQL Server دو راه کوتاه برای تعریف ترکیب‌های خاص گروه‌بندی دارد. این دو برای گزارش سلسله‌مراتبی و چندبعدی کاربرد دارند.

### ROLLUP: جزئیات، subtotal سلسله‌مراتبی و مجموع کل

```sql
SELECT CustomerID, YEAR(OrderDate) AS OrderYear,
       COUNT(*) AS Num,
       GROUPING_ID(CustomerID, YEAR(OrderDate)) AS GroupLevel
FROM dbo.Orders
WHERE CustomerID IN (1,2)
GROUP BY ROLLUP (CustomerID, YEAR(OrderDate))
ORDER BY GROUPING_ID(CustomerID, YEAR(OrderDate)), CustomerID, OrderYear;
```

معادل منطقی:

```text
GROUPING SETS
(
    (CustomerID, Year),
    (CustomerID),
    ()
)
```

در دادهٔ نمونه پنج گروه مشتری-سال، دو subtotal مشتری و یک سطر کل داریم؛ مجموع هشت سطر. Rowهای subtotal برای CustomerID=1 و 2 به ترتیب Num=6 و 4 و Grand Total برابر 10 است. ROLLUP نسبت به ترتیب ستون‌ها حساس است. `ROLLUP (Year, CustomerID)` سطرهای subtotal سال و نه مشتری را ایجاد می‌کند.

### CUBE: تمام زیرمجموعه‌های کلیدهای گروه‌بندی

```sql
SELECT CustomerID, YEAR(OrderDate) AS OrderYear,
       COUNT(*) AS Num,
       GROUPING_ID(CustomerID, YEAR(OrderDate)) AS GroupLevel
FROM dbo.Orders
WHERE CustomerID IN (1,2)
GROUP BY CUBE (CustomerID, YEAR(OrderDate));
```

معادل چهار مجموعهٔ زیر است. برای n بعد مستقل، CUBE تعداد 2^n مجموعهٔ گروه‌بندی ایجاد می‌کند (تعداد سطرها به داده و تعداد گروه هر سطح وابسته است).

```text
(CustomerID, Year), (CustomerID), (Year), ()
```

در مثال بالا پنج گروه مشتری-سال، دو گروه مشتری، سه گروه سال و یک کل، یعنی یازده سطر خواهیم داشت. با اضافه شدن بعدهای بیشتر، تعداد سطح‌های گزارش سریع رشد می‌کند؛ بهتر است انتخاب سطح‌ها بر اساس نیاز واقعی باشد. GROUPING SETS کنترل صریح دارد و می‌توان تنها مجموعه‌های مورد نیاز را تعریف کرد.

---

## ۲۱. GROUP BY ALL، رفتار قدیمی SQL Server (اسکریپت چهارم)

در GROUP BY معمولی ابتدا WHERE سطرها را حذف می‌کند و سپس گروه‌های موجود در سطرهای باقی‌مانده شکل می‌گیرند. GROUP BY ALL column-expression در SQL Server یک Syntax قدیمی برای سازگاری با Queryهای قدیمی است که گروه‌های موجود در منبع را حتی اگر هیچ‌یک از سطرهایشان از WHERE عبور نکنند در خروجی نگه می‌دارد. به‌علت وضعیت پشتیبانی و خوانایی، در توسعهٔ جدید بهتر است از روش‌های معادل با منطق صریح استفاده کنیم.

### GROUP BY معمولی در مقابل GROUP BY ALL

```sql
SELECT EmployeeID, COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE EmployeeID BETWEEN 1 AND 3
GROUP BY EmployeeID
ORDER BY EmployeeID;
```

نتیجه سه گروه:

| EmployeeID | Num |
|---:|---:|
| 1 | 123 |
| 2 | 96 |
| 3 | 127 |

سطرهای کارمندان 4 تا 9 قبل از Group حذف می‌شوند. حال فرمی را که اسکریپت ورودی معرفی کرده اجرا می‌کنیم (روی نسخهٔ SQL Server پشتیبان این Syntax قدیمی).

```sql
SELECT EmployeeID, COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE EmployeeID BETWEEN 1 AND 3
GROUP BY ALL EmployeeID
ORDER BY EmployeeID;
```

| EmployeeID | Num |
|---:|---:|
| 1 | 123 |
| 2 | 96 |
| 3 | 127 |
| 4 | 0 |
| 5 | 0 |
| 6 | 0 |
| 7 | 0 |
| 8 | 0 |
| 9 | 0 |

در این فرم گروه‌های کارمندان 4 تا 9 که در منبع Orders وجود داشته‌اند حفظ می‌شوند، ولی هیچ سطر واجد شرط در Aggregateشان شرکت نکرده است. COUNT(OrderID) برای مجموعهٔ خالی صفر می‌دهد؛ SUM(Freight)، AVG(Freight)، MIN و MAX برای گروه فاقد مقدار معمولاً NULL می‌دهند. GROUP BY ALL سفارش‌های حذف‌شده را در شمارش گروه وارد نمی‌کند و تنها خود گروهِ فاقد دادهٔ واجد شرایط را نمایش می‌دهد.

### افزودن HAVING به GROUP BY ALL

```sql
SELECT EmployeeID, COUNT(OrderID) AS Num
FROM dbo.Orders
WHERE EmployeeID BETWEEN 1 AND 3
GROUP BY ALL EmployeeID
HAVING COUNT(OrderID) > 100
ORDER BY EmployeeID;
```

فقط EmployeeIDهای 1 و 3 با Num های 123 و 127 باقی می‌مانند. Employee 2 مقدار 96 دارد و گروه‌های دیگر صفر؛ HAVING همهٔ گروه‌های نامطابق را پس از محاسبهٔ Aggregate رد می‌کند. حضور ALL به معنی عبور از شرط HAVING نیست.

### محدودیت GROUP BY ALL و تفاوت آن با محصولات دیگر

طبق راهنمای فعلی Microsoft، فرم `GROUP BY ALL <columns>` برای سازگاری با کدهای قدیمی SQL Server است و برای توسعهٔ جدید توصیه نمی‌شود. در برخی محصولات دیگر، از جمله یک Syntax دیگر در Fabric Data Warehouse، عبارت `GROUP BY ALL` بدون فهرست ستون‌ها معنی «گروه‌بندی خودکار ستون‌های غیرتجمعی SELECT» دارد. این رفتار با GROUP BY ALL قدیمی SQL Server که هنگام WHERE گروه‌های خالی را نگه می‌دارد، متفاوت است. مثال اسکریپت این جلسه مربوط به SQL Server و فرم دارای EmployeeID است. همچنین استفاده از GROUP BY ALL قدیمی با برخی Queryهای جدول راه دور دارای WHERE و ترکیب‌های گروه‌بندی دیگر محدودیت دارد. [راهنمای GROUP BY ALL در مستندات GROUP BY](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-group-by-transact-sql)

---

## ۲۲. راهکارهای جایگزین GROUP BY ALL در توسعهٔ جدید

### روش ۱. Conditional Aggregation

برای نگه داشتن همهٔ کارمندانی که در منبع Orders سفارش دارند، WHERE محدودکننده را حذف می‌کنیم و شرط را داخل CASE قرار می‌دهیم.

```sql
SELECT EmployeeID,
       COUNT(CASE WHEN EmployeeID BETWEEN 1 AND 3 THEN OrderID END) AS Num
FROM dbo.Orders
GROUP BY EmployeeID
ORDER BY EmployeeID;
```

به ازای همهٔ 9 EmployeeID یک گروه داریم. برای سطرهای کارمند 1 تا 3، CASE OrderID را به COUNT می‌دهد و در دیگر گروه‌ها NULL می‌دهد. بنابراین خروجی 123، 96، 127 و شش مقدار صفر است و با هدف COUNT در Query GROUP BY ALL اسکریپت هماهنگ است. OrderID در ساختار اجباری است؛ به همین دلیل می‌توان در این مثال از `SUM(CASE WHEN EmployeeID BETWEEN 1 AND 3 THEN 1 ELSE 0 END)` نیز استفاده کرد.

برای SUM با همان رفتار گروهِ خالی، باید دقت کنیم ELSE 0 همیشه مناسب نیست. اگر می‌خواهیم SUM گروه‌های نامطابق NULL باشد:

```sql
SELECT EmployeeID,
       SUM(CASE WHEN EmployeeID BETWEEN 1 AND 3 THEN Freight END) AS FreightForSelectedEmployees
FROM dbo.Orders
GROUP BY EmployeeID
ORDER BY EmployeeID;
```

CASE فاقد ELSE در گروه‌های نامطابق فقط NULL می‌دهد و SUM به NULL می‌رسد. اگر قرارداد گزارش صفر را می‌خواهد، می‌توان ELSE 0 یا COALESCE بعد از SUM را با توجه به معنای داده به‌کار برد. در AVG نیز ELSE 0 می‌تواند مخرج را تغییر دهد و برای محاسبهٔ میانگین شرطی روی مقادیر واجد شرایط معمولاً CASE بدون ELSE مناسب‌تر است.

### روش ۲. LEFT JOIN روی جدول مرجع گروه‌ها

Business ممکن است بخواهد همهٔ کارمندان موجود در Employees، حتی کارمندی که تاکنون هیچ سفارشی ثبت نکرده است، در خروجی باشند. GROUP BY ALL تنها گروه‌های موجود در منبع اصلی را حفظ می‌کند و از کارمندی که هیچ ردیفی در Orders ندارد گروه جدیدی نمی‌سازد. در این حالت از جدول مرجع کارمندان استفاده می‌کنیم.

```sql
SELECT e.EmployeeID,
       COUNT(o.OrderID) AS Num
FROM dbo.Employees AS e
LEFT JOIN dbo.Orders AS o
  ON o.EmployeeID = e.EmployeeID
 AND o.EmployeeID BETWEEN 1 AND 3
GROUP BY e.EmployeeID
ORDER BY e.EmployeeID;
```

برای هر کارمند، حتی اگر سفارش واجد شرایط نداشته باشد، LEFT JOIN سطری با ستون‌های o برابر NULL حفظ می‌کند. COUNT(o.OrderID) صفر می‌دهد. اگر COUNT(*) بنویسیم، برای کارمند بی‌سفارش سطر حفظ‌شده را هم می‌شمارد و ممکن است به غلط 1 شود. شرط مربوط به جدول سمت راست را در ON نوشته‌ایم تا کارمندهای بدون Match از بین نروند. اگر آن را به WHERE منتقل کنیم، سطرهای حفظ‌شده با o.EmployeeID=NULL ممکن است حذف شوند و هدف گزارش نقض شود. این تفاوت اساسی LEFT JOIN در جلسات JOIN توضیح داده خواهد شد.

### روش ۳. LEFT JOIN از گروه‌های واقعی منبع به تجمیع فیلترشده

اگر می‌خواهیم کاملاً مشابه Group By All قدیمی، تنها گروه‌هایی را که قبلاً در Orders وجود داشته‌اند نگه داریم:

```sql
WITH AllGroups AS
(
    SELECT DISTINCT EmployeeID FROM dbo.Orders
), FilteredCounts AS
(
    SELECT EmployeeID, COUNT(OrderID) AS Num
    FROM dbo.Orders
    WHERE EmployeeID BETWEEN 1 AND 3
    GROUP BY EmployeeID
)
SELECT g.EmployeeID, ISNULL(f.Num, 0) AS Num
FROM AllGroups AS g
LEFT JOIN FilteredCounts AS f ON f.EmployeeID = g.EmployeeID
ORDER BY g.EmployeeID;
```

EmployeeID در Orders اولیه NOT NULL است، بنابراین Match روی برابری عادی کافی است. اگر کلید گروه nullable باشد، باید مقایسهٔ null-safe مناسب در JOIN داشته باشیم تا گروه NULL منبع با گروه NULL تجمیع مطابقت کند. در این فرم Group universe دقیقاً از DISTINCT EmployeeID در Orders تعریف شده است؛ هیچ کارمند جدیدی بیرون از منبع ساخته نمی‌شود.

### تفاوت روش‌ها در یک نگاه

| روش | گروه‌هایی که می‌بینیم | کاربرد |
|---|---|---|
| GROUP BY معمولی با WHERE | گروه‌های دارای حداقل یک سطر واجد شرایط | گزارش فعالیت واقعی |
| GROUP BY ALL قدیمی | گروه‌های موجود در منبع، حتی اگر هیچ سطر واجد شرایط ندارند | خواندن کدهای قدیمی |
| Conditional Aggregate | گروه‌های منبع پیش از شرط داخلی CASE | گزارش چند شاخص در یک Query |
| LEFT JOIN جدول مرجع | تمام موجودیت‌های مرجع، حتی بدون هیچ رکورد در Transaction Table | گزارش پوشش کامل محصولات، مشتریان یا کارمندان |
| GROUPING SETS | چند مجموعهٔ گروه‌بندی متفاوت بر اساس دادهٔ فیلترشده | گزارش چندسطحی، subtotal و total |

GROUP BY ALL و GROUPING SETS اهداف جداگانه‌ای دارند. اولی گروه‌های حذف‌شدهٔ WHERE را حفظ می‌کند و دومی چند سطح خلاصه از سطرهای واجد شرایط تشکیل می‌دهد. GROUPING SETS به خودی خود گروهی را که هیچ سطری در مجموعهٔ فیلترشده ندارد به یک Dimension کامل تبدیل نمی‌کند.

## ۲۳. سناریوهای ترکیبی در یک پروژهٔ واقعی

### داشبورد سلامت فروش

مدیر فروش به ازای هر کارمند تعداد کل سفارش‌ها، تعداد سفارش‌های سال 2015، تعداد مشتریان متفاوت در همان سال و مجموع هزینهٔ حمل آن سال را می‌خواهد. کارمندانی که در سال 2015 حداقل 10 سفارش دارند در گزارش بمانند.

```sql
SELECT
    EmployeeID,
    COUNT(*) AS LifetimeOrders,
    COUNT(CASE WHEN OrderDate >= '20150101'
                AND OrderDate < '20160101' THEN 1 END) AS Orders2015,
    COUNT(DISTINCT CASE WHEN OrderDate >= '20150101'
                         AND OrderDate < '20160101'
                        THEN CustomerID END) AS Customers2015,
    SUM(CASE WHEN OrderDate >= '20150101'
              AND OrderDate < '20160101' THEN Freight ELSE 0 END) AS Freight2015
FROM dbo.Orders
GROUP BY EmployeeID
HAVING COUNT(CASE WHEN OrderDate >= '20150101'
                   AND OrderDate < '20160101' THEN 1 END) >= 10
ORDER BY Orders2015 DESC, EmployeeID;
```

اگر شرط سال را فقط در WHERE قرار دهیم، LifetimeOrders هم به تعداد سفارش همان سال تبدیل می‌شود. در عوض Conditional Aggregate اجازه می‌دهد دو مجموعهٔ متفاوت را در یک گروه مقایسه کنیم. COUNT با عبارت CASE بدون ELSE مقدار NULL را برای سفارش خارج از بازه تولید می‌کند و این سفارش در شاخص همان سال شمرده نمی‌شود. COUNT DISTINCT تعداد مشتریان یکتا را محاسبه می‌کند، بنابراین مشتری دارای چند سفارش تنها یک بار در شاخص مشتریان لحاظ می‌شود.

شرط HAVING پس از تشکیل گروه برای هر کارمند ارزیابی می‌شود. شرط سال با بازهٔ نیمه‌باز نوشته شده تا در صورت وجود ساعت در ستون تاریخ هم همهٔ سفارش‌های سال را شامل شود.

### گزارش حجم سفارش‌ها همراه با مجموع کل

مدیر می‌خواهد تعداد سفارش سالانهٔ هر کارمند، جمع هر سال برای کلیهٔ کارمندان و جمع کلی را در یک خروجی داشته باشد.

```sql
SELECT
    YEAR(OrderDate) AS OrderYear,
    EmployeeID,
    GROUPING(YEAR(OrderDate)) AS IsAllYears,
    GROUPING(EmployeeID) AS IsAllEmployees,
    COUNT(*) AS Num
FROM dbo.Orders
GROUP BY GROUPING SETS
(
    (YEAR(OrderDate), EmployeeID),
    (YEAR(OrderDate)),
    ()
)
ORDER BY IsAllYears, OrderYear, IsAllEmployees, EmployeeID;
```

هر سطر دقیقاً به یکی از سه سطح تعلق دارد. مصرف‌کنندهٔ گزارش باید بر اساس پرچم‌ها تشخیص دهد آیا سطر جزئیات است یا subtotal یا Grand Total. در این نمونه همهٔ 830 سفارش در سطح جزئیات یک بار، در سطح سال یک بار و در مجموع کل یک بار مشارکت دارند. اگر همهٔ سطرهای Num را دوباره جمع کنیم 2490 حاصل می‌شود. مجموع واقعی جداگانه در سطر Grand Total برابر با 830 است.

### متوسط فعالیت روزانهٔ فروشگاه

فرض کن تیم پشتیبانی در یک بازهٔ پنج‌روزه به ترتیب 20، 0، 15، 0 و 25 درخواست داشته است. اگر فقط روزهای دارای درخواست ثبت شده باشند AVG خام عدد 20 را می‌دهد. با تعریف همهٔ پنج روز به عنوان مخرج، مقدار صحیح شاخص فعالیت روزانه برابر 60 تقسیم بر 5 یعنی 12 است. اگر دو روز تعطیل بوده و شاخص مورد نظر میانگین روزهای کاری است، مخرج به 3 تغییر می‌کند و پاسخ 20 خواهد شد. تقویم، ساعات فعالیت و تعریف شاخص باید با هم سازگار باشند.

## ۲۴. تمرین‌های تشریحی همراه با پاسخ

ابتدا Query هر مسئله را مستقل بنویس، خروجی را پیش‌بینی کن و سپس با پاسخ مقایسه کن. تمرین‌ها روی TrainingSalesDb و جدول‌های موقت معرفی‌شده در همین جلسه قابل بررسی هستند.

### تمرین ۱. کلید گروه‌بندی پنهان

گزارش تعداد سفارش هر کارمند در هر سال نوشته شده ولی تنها سال و تعداد در SELECT هستند. چند گروه خواهیم داشت؟

**پاسخ:** تعداد گروه‌ها با ترکیب EmployeeID و YEAR(OrderDate) تعیین می‌شود. در دیتای آموزشی 27 گروه داریم. حذف EmployeeID از SELECT هیچ گروهی را ادغام نمی‌کند. برای اینکه گزارش خوانا باشد EmployeeID را نیز نمایش می‌دهیم.

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear, COUNT(*) AS Num
FROM dbo.Orders
GROUP BY EmployeeID, YEAR(OrderDate)
ORDER BY EmployeeID, OrderYear;
```

### تمرین ۲. گزارش تنها به ازای هر سال

```sql
SELECT YEAR(OrderDate) AS OrderYear, COUNT(*) AS Num
FROM dbo.Orders
GROUP BY YEAR(OrderDate)
ORDER BY OrderYear;
```

**پاسخ:** در اینجا سه گروه وجود دارد، زیرا Grain یک سال است. مجموع تعداد سفارش سه گروه 830 است.

### تمرین ۳. ستون غیرمجاز

چرا SELECT OrderDate, COUNT(*) همراه با GROUP BY YEAR(OrderDate) خطا می‌دهد؟

**پاسخ:** در یک گروه سال ممکن است چندین تاریخ سفارش باشد. باید YEAR(OrderDate) را انتخاب کنیم، تاریخ‌ها را به کلید گروه اضافه کنیم یا تابع معناداری مانند MIN(OrderDate) برای اولین تاریخ سفارش سال بنویسیم. انتخاب هر راهکار به هدف گزارش بستگی دارد.

### تمرین ۴. یافتن اولین و آخرین تاریخ هر سال

```sql
SELECT YEAR(OrderDate) AS OrderYear,
       MIN(OrderDate) AS FirstOrderDate,
       MAX(OrderDate) AS LastOrderDate
FROM dbo.Orders
GROUP BY YEAR(OrderDate)
ORDER BY OrderYear;
```

**پاسخ:** هر دو تاریخ از سطرهای همان سال به دست می‌آیند. لزوماً تاریخ آغاز و پایان تقویمی سال نیستند.

### تمرین ۵. گروه NULL

```sql
SELECT Region, COUNT(*) AS Num, COUNT(Region) AS KnownRegions
FROM dbo.Customers
GROUP BY Region;
```

**پاسخ:** گروه Region برابر NULL تعداد 59 مشتری دارد و KnownRegions در همان گروه صفر است. COUNT(*) مشتری‌ها را شمارش می‌کند و COUNT(Region) تنها مقادیر غیر NULL را می‌شمارد.

### تمرین ۶. میانگین روزهای ثبت‌شده

در پنج روز برای محصول 1 تنها مقادیر 100 و 300 ثبت شده‌اند. AVG چه نتیجه‌ای می‌دهد؟

**پاسخ:** 200. اگر نبود رکورد به معنی صفر فروش باشد و همهٔ روزها مشمول شاخص باشند، میانگین روزانهٔ بازه 80 است.

### تمرین ۷. میانگین وزنی

تیم اول 2 سفارش با متوسط 100 و تیم دوم 8 سفارش با متوسط 200 دارد. میانگین همهٔ سفارش‌ها چقدر است؟

**پاسخ:** (2 × 100 + 8 × 200) / 10 = 180. میانگین سادهٔ میانگین دو تیم 150 است و در صورت متفاوت بودن اندازهٔ گروه‌ها شاخص دیگری را نشان می‌دهد.

### تمرین ۸. سفارش‌ها بدون کارمند 9

```sql
SELECT EmployeeID, COUNT(*) AS Num
FROM dbo.Orders
WHERE EmployeeID <> 9
GROUP BY EmployeeID
ORDER BY EmployeeID;
```

**پاسخ:** هشت گروه باقی می‌ماند. 43 سفارش حذف می‌شود و مجموع Num برابر 787 است.

### تمرین ۹. کارمندان با بیشتر از 100 سفارش

```sql
SELECT EmployeeID, COUNT(*) AS Num
FROM dbo.Orders
GROUP BY EmployeeID
HAVING COUNT(*) > 100
ORDER BY EmployeeID;
```

**پاسخ:** کارمندان 1 (123)، 3 (127)، 4 (156) و 8 (104). اگر تعداد دقیقاً 100 باشد شرط > 100 برقرار نمی‌شود.

### تمرین ۱۰. شرط همزمان روی سطر و گروه

```sql
SELECT EmployeeID, COUNT(*) AS Num
FROM dbo.Orders
WHERE EmployeeID <> 8
GROUP BY EmployeeID
HAVING COUNT(*) > 70
ORDER BY EmployeeID;
```

**پاسخ:** پنج کارمند 1، 2، 3، 4 و 7 باقی می‌مانند. ابتدا تمام سطرهای کارمند 8 حذف شده و سپس تعداد سفارش سایر کارمندان مقایسه می‌شود.

### تمرین ۱۱. اصلاح Alias

```sql
SELECT EmployeeID, COUNT(*) AS Num
FROM dbo.Orders
GROUP BY EmployeeID
HAVING COUNT(*) > 20
ORDER BY Num DESC;
```

**پاسخ:** Alias با نام Num در ORDER BY قابل استفاده است. در HAVING همان COUNT(*) را می‌نویسیم یا نتیجه را به Query بیرونی منتقل می‌کنیم. در این دیتابیس همهٔ 9 کارمند بیشتر از 20 سفارش دارند.

### تمرین ۱۲. تعداد سفارش و هزینه حمل مشتری 71

```sql
SELECT YEAR(OrderDate) AS OrderYear,
       COUNT(*) AS Num, SUM(Freight) AS TotalFreight
FROM dbo.Orders
WHERE CustomerID = 71
GROUP BY YEAR(OrderDate)
ORDER BY OrderYear;
```

**پاسخ:** سال 2014 دارای 3 سفارش با هزینه 429.99، سال 2015 دارای 17 سفارش با هزینه 3113.50 و سال 2016 دارای 11 سفارش با هزینه 3140.21 است.

### تمرین ۱۳. پنج مشتری برتر

```sql
SELECT TOP (5) CustomerID, COUNT(*) AS Num
FROM dbo.Orders
GROUP BY CustomerID
ORDER BY Num DESC, CustomerID;
```

**پاسخ:** مشتریان 71، 20، 63، 24 و 37 با تعداد 31، 30، 28، 19 و 19. CustomerID صعودی تعیین می‌کند در تعداد برابر کدام مشتری ابتدا ظاهر شود.

### تمرین ۱۴. شمارش سفارش مشتریان کوچک‌تر از 50

```sql
SELECT EmployeeID, COUNT(*) AS Num
FROM dbo.Orders
WHERE CustomerID < 50
GROUP BY EmployeeID
ORDER BY EmployeeID;
```

**پاسخ:** فیلتر به CustomerID مربوط است ولی گزارش بر اساس EmployeeID تشکیل می‌شود. برای هر کارمند تعداد سفارش‌هایی را می‌گیریم که متعلق به این مجموعهٔ مشتریان باشند.

### تمرین ۱۵. زوج کارمند و مشتری پرتکرار

```sql
SELECT EmployeeID, CustomerID, COUNT(*) AS Num
FROM dbo.Orders
GROUP BY EmployeeID, CustomerID
HAVING COUNT(*) > 5
ORDER BY EmployeeID, CustomerID;
```

**پاسخ:** چهار زوج (1,71)، (2,63)، (3,5) و (8,24) وجود دارند که هر کدام 6 سفارش دارند. واحد خروجی یک زوج است.

### تمرین ۱۶. تعداد شهرها

```sql
SELECT COUNT(DISTINCT City) AS CityCount
FROM dbo.Customers;
```

**پاسخ:** 28 شهر متفاوت غیر NULL وجود دارد. COUNT(City) تعداد رکوردهایی را می‌شمارد که City دارند و ممکن است یک شهر را بارها بشمارد.

### تمرین ۱۷. تعداد مشتریان دو استان

```sql
SELECT COUNT(*) AS Num
FROM dbo.Customers
WHERE State IN (N'یزد', N'کرمان');
```

**پاسخ:** 8 مشتری. چون GROUP BY نداریم یک سطر Aggregate دریافت می‌کنیم.

### تمرین ۱۸. HAVING بدون کلید

```sql
SELECT COUNT(*) AS Num
FROM dbo.Orders
HAVING COUNT(*) > 1000;
```

**پاسخ:** هیچ سطری برنمی‌گردد. کل مجموعه یک گروه ضمنی است و شرط برای 830 سفارش برقرار نیست.

### تمرین ۱۹. دو سطح گزارش

```sql
SELECT CustomerID, YEAR(OrderDate) AS OrderYear, COUNT(*) AS Num
FROM dbo.Orders
WHERE CustomerID IN (1, 2)
GROUP BY GROUPING SETS
(
    (CustomerID, YEAR(OrderDate)),
    (CustomerID)
);
```

**پاسخ:** پنج گروه مشتری-سال و دو گروه مشتری، در مجموع هفت سطر. گروه مشتری 1 تعداد 6 و مشتری 2 تعداد 4 سفارش دارد.

### تمرین ۲۰. تشخیص مجموع کل

```sql
SELECT Region, GROUPING(Region) AS IsTotal, COUNT(*) AS Num
FROM dbo.Customers
GROUP BY GROUPING SETS ((Region), ());
```

**پاسخ:** گروه Region نامعلوم با IsTotal برابر صفر و Num برابر 59 دیده می‌شود. گروه مجموع کل IsTotal برابر یک دارد و Num برابر 91 است. Region در هر دو NULL است.

### تمرین ۲۱. تعداد سطرهای گزارش سه‌سطحی

برای دو مشتری 1 و 2 در Grouping Sets اصلی جلسه، با افزودن () تعداد سطرها چقدر است؟

**پاسخ:** 7 سطر کارمند-مشتری، 5 سطر مشتری-سال، 7 سطر کارمند-سال و یک مجموع کل، یعنی 20 سطر. مجموع Num بین همهٔ سطوح 40 است، زیرا 10 سفارش در چهار سطح لحاظ می‌شوند.

### تمرین ۲۲. خواندن GROUPING_ID

اگر ترتیب آرگومان‌ها EmployeeID، CustomerID و YEAR(OrderDate) باشد، شناسه گروه کارمند-سال چیست؟

**پاسخ:** CustomerID در آن سطح حذف می‌شود. بیت متناظر آرگومان وسط 1 و سایر بیت‌ها صفر هستند. عدد باینری 010 برابر 2 است. اگر هر سه حذف شوند شناسه 7 خواهد بود.

### تمرین ۲۳. گزارش صفر برای کارمندان خارج از بازه

```sql
SELECT EmployeeID,
       COUNT(CASE WHEN EmployeeID BETWEEN 1 AND 3 THEN OrderID END) AS Num
FROM dbo.Orders
GROUP BY EmployeeID
ORDER BY EmployeeID;
```

**پاسخ:** همهٔ 9 گروه ظاهر می‌شوند. تعداد برای سه کارمند اول به ترتیب 123، 96 و 127 و برای شش کارمند بعدی صفر است. این روش برای دادهٔ فعلی نقش GROUP BY ALL قدیمی را در گزارش تعداد دارد.

### تمرین ۲۴. اثر HAVING بر GROUP BY ALL

پس از حفظ گروه‌های فیلترشده با تعداد صفر، اگر HAVING COUNT(OrderID) > 100 اعمال شود چه گروه‌هایی باقی می‌مانند؟

**پاسخ:** در مثال EmployeeID بین 1 و 3، تنها کارمندان 1 و 3 باقی می‌مانند. گروه 2 تعداد 96 و گروه‌های خارج از بازه تعداد صفر دارند. HAVING همچنان می‌تواند گروه‌های نهایی را حذف کند.

### تمرین ۲۵. محصول بدون فروش

برای نمایش تمام محصولات حتی محصولی که هرگز سفارشی نداشته، آیا GROUP BY روی جدول فروش کافی است؟

**پاسخ:** ابتدا باید مجموعهٔ محصولات از جدول مرجع تعریف شود. با LEFT JOIN به جدول فروش و COUNT روی کلید غیر NULL جدول فروش، گروه محصول بدون فروش تعداد صفر می‌گیرد. COUNT(*) برای آن محصول یک سطر ناشی از LEFT JOIN را هم می‌شمارد و نتیجهٔ 1 می‌دهد.

### تمرین ۲۶. تشخیص خطای گزارش جمع کل

گزارشی شامل subtotal سالانه و Grand Total به همراه جزئیات کارمندان داریم. توسعه‌دهندهٔ API تمام Numها را در سمت برنامه جمع می‌کند. چرا عدد سه برابر تعداد سفارش‌ها می‌شود؟

**پاسخ:** هر سفارش در سه سطح گزارش مشارکت کرده است. باید تعداد سفارش کل را از سطح Grand Total دریافت کرد یا فقط سطرهای یک سطح کامل و غیر هم‌پوشان را جمع کرد. GROUPING یا GROUPING_ID برای تشخیص سطح مفید است.

## ۲۵. چک‌لیست پایانی یادگیری

- می‌توانم قبل از نوشتن GROUP BY معنی یک سطر خروجی و کلید گروه را مشخص کنم.
- می‌دانم حذف ستون گروه‌بندی از SELECT بر تعداد گروه‌ها اثری ندارد.
- تفاوت گروه‌بندی توسط ستون کامل و توسط یک Expression را درک می‌کنم.
- می‌توانم رفتار NULL در GROUP BY، COUNT و AVG را توضیح دهم.
- مخرج صحیح میانگین، روزهای بدون داده و چند رکورد در یک روز را بررسی می‌کنم.
- برای روزهای بدون فعالیت می‌توانم از تقویم، LEFT JOIN و تجمیع در سطح روز استفاده کنم.
- WHERE و HAVING را بر اساس هدف شرط و ترتیب منطقی پردازش به کار می‌برم.
- می‌دانم چگونه TOP را بر اساس Aggregate و با ترتیب قطعی بنویسم.
- GROUPING SETS را برای چند سطح گزارش به شکل مستقل می‌نویسم.
- NULL واقعی را با GROUPING از NULL ناشی از خلاصه‌سازی متمایز می‌کنم.
- GROUPING_ID را برای شناسایی سطح خلاصه و طراحی قرارداد خروجی API استفاده می‌کنم.
- تفاوت GROUPING SETS، ROLLUP و CUBE را می‌شناسم.
- رفتار GROUP BY ALL در کد قدیمی و راهکارهای Conditional Aggregation و LEFT JOIN را درک می‌کنم.
- هنگام جمع کردن خروجی گزارش چندسطحی، از شمارش چندبارهٔ یک سفارش جلوگیری می‌کنم.

در پایان تمرین‌ها می‌توان جدول‌های موقت نمونه را پاک کرد تا اجرای مجدد جلسه از ابتدا آسان باشد.

```sql
DROP TABLE IF EXISTS #GroupTable08, #GroupTableAVG08;
```

## منابع رسمی تکمیلی

- [SELECT GROUP BY در SQL Server](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-group-by-transact-sql)
- [SELECT HAVING](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-having-transact-sql)
- [AVG](https://learn.microsoft.com/en-us/sql/t-sql/functions/avg-transact-sql)
- [COUNT](https://learn.microsoft.com/en-us/sql/t-sql/functions/count-transact-sql)
- [GROUPING](https://learn.microsoft.com/en-us/sql/t-sql/functions/grouping-transact-sql)
- [GROUPING_ID](https://learn.microsoft.com/en-us/sql/t-sql/functions/grouping-id-transact-sql)
- [SELECT و ترتیب منطقی پردازش](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql)
