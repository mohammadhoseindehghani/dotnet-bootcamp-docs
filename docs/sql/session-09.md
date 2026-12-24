---
title: جلسهٔ نهم · ROLLUP، CUBE و پیوند جدول‌ها با JOIN
---

# جلسهٔ نهم · از گزارش‌های چندسطحی تا پیوند جدول‌ها

<div class="lesson-intro">یک سفارش را چه کسی ثبت کرده؟ مشتری آن در کدام شهر است؟ چند کالا در آن سفارش وجود دارد؟ گزارش ماهانهٔ هر کارمند چطور به جمع سالانه و جمع کل می‌رسد؟ در این جلسه یاد می‌گیریم داده‌های پراکنده در جدول‌ها را کنار هم قرار بدهیم و از همان داده‌ها گزارش‌هایی بسازیم که در هر سطح، عدد درست را نشان می‌دهند.</div>

## ۱. از یک سؤال ساده شروع کنیم

فرض کن مدیر فروش می‌گوید «برای هر مشتری تعداد سفارش‌ها و تعداد کالاهای خریداری‌شده را می‌خواهم. مشتری بدون خرید را هم نشان بده». برای حل همین سؤال باید سه تصمیم بگیریم.

- **واحد هر سطر خروجی** یک مشتری است. اگر مشتری شش سفارش داشته باشد باید در خروجی یک بار دیده شود.
- **منبع هر عدد** فرق دارد. شمارهٔ سفارش در جدول سفارش‌هاست و تعداد واحد کالا در جدول اقلام است.
- **دامنهٔ گزارش** تمام مشتریان است. از روی جدول سفارش به‌تنهایی نمی‌توان فهمید چه کسی هنوز خرید نکرده است.

در [جلسهٔ هشتم](session-08.md) با گروه‌بندی و فیلتر گروه‌ها آشنا شدیم. اینجا ابتدا یاد می‌گیریم سطوح خلاصه را تشخیص بدهیم. سپس یاد می‌گیریم چگونه سطرهای چند جدول را کنار هم بگذاریم. در پایان همین مسئله را با دادهٔ واقعی حل می‌کنیم.

### آماده‌سازی

اگر دیتابیس جلسات قبل را ساخته‌ای، همان را انتخاب کن. برای ساخت اولیه [اسکریپت دیتابیس آموزشی](../assets/downloads/sql/TrainingSalesDb.sql) را طبق راهنمای [جلسهٔ سوم](session-03.md) اجرا کن. همهٔ مثال‌ها روی جدول‌های شِمای dbo هستند. جدول‌های موقت را در همان پنجرهٔ SSMS نگه دار تا مثال‌های بعدی به آن‌ها دسترسی داشته باشند.

```sql
USE TrainingSalesDb;
GO

SELECT DB_NAME() AS CurrentDatabase;

SELECT 'Customers' AS TableName, COUNT(*) AS RowsCount FROM dbo.Customers
UNION ALL SELECT 'Employees', COUNT(*) FROM dbo.Employees
UNION ALL SELECT 'Orders', COUNT(*) FROM dbo.Orders
UNION ALL SELECT 'OrderDetails', COUNT(*) FROM dbo.OrderDetails
UNION ALL SELECT 'Products', COUNT(*) FROM dbo.Products;
```

| جدول | تعداد اولیه | هر سطر نمایندهٔ چیست؟ | شناسه |
|---|---:|---|---|
| Customers | 91 | یک مشتری | CustomerID |
| Employees | 9 | یک کارمند | EmployeeID |
| Orders | 830 | یک سفارش | OrderID |
| OrderDetails | 2155 | یک قلم کالا در یک سفارش | OrderID و ProductID |
| Products | 77 | یک محصول | ProductID |

در مثال‌ها از سال و ماه میلادی ستون OrderDate استفاده می‌کنیم. اعداد مورد انتظار مربوط به نسخهٔ اولیهٔ داده‌ها هستند. اگر داده‌ها را تغییر داده‌ای، منطق گزارش و رابطهٔ بین اعداد را بررسی کن.

## ۲. تشخیص سطح گزارش با GROUPING و GROUPING_ID

### چرا یک ستون در خروجی گاهی NULL می‌شود؟

یک گزارش از سفارش‌های مشتریان 1 و 2 می‌خواهیم. هر سفارش یک کارمند، یک مشتری و یک تاریخ دارد. می‌خواهیم سه سؤال را با همان ده سفارش جواب بدهیم.

1. هر کارمند برای هر مشتری چند سفارش ثبت کرده؟
2. هر کارمند در هر سال چند سفارش از این دو مشتری ثبت کرده؟
3. هر مشتری در هر سال چند سفارش داده؟

برای سؤال اول، سال را کنار می‌گذاریم. دو سفارش یک کارمند برای یک مشتری حتی اگر در دو سال متفاوت باشند در یک گروه قرار می‌گیرند. برای سؤال دوم مشتری را کنار می‌گذاریم. برای سؤال سوم کارمند را کنار می‌گذاریم.

```sql
SELECT EmployeeID, CustomerID, YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num,
       GROUPING(EmployeeID) AS GEmployee,
       GROUPING(CustomerID) AS GCustomer,
       GROUPING(YEAR(OrderDate)) AS GYear,
       GROUPING_ID(EmployeeID, CustomerID, YEAR(OrderDate)) AS LevelID
FROM dbo.Orders
WHERE CustomerID IN (1, 2)
GROUP BY GROUPING SETS
(
    (EmployeeID, CustomerID),
    (EmployeeID, YEAR(OrderDate)),
    (CustomerID, YEAR(OrderDate))
)
ORDER BY LevelID, EmployeeID, CustomerID, OrderYear;
```

عبارت داخل GROUPING باید با عبارت گروه‌بندی مطابقت داشته باشد. وقتی با YEAR(OrderDate) گروه‌بندی می‌کنیم، همان عبارت را به تابع می‌دهیم. نام مستعار OrderYear در همین SELECT برای این کار در دسترس نیست.

برای هر ستون، GROUPING مقدار صفر می‌دهد اگر ستون در سطح فعلی حضور داشته باشد. اگر آن ستون برای ساخت خلاصه کنار گذاشته شده باشد، مقدار یک می‌دهد. حتی اگر مقدار واقعی ستون در دادهٔ خام NULL باشد، حضورش در کلید گروه با صفر مشخص می‌شود.

### محاسبهٔ شناسه با دست

GROUPING_ID پرچم‌ها را به ترتیب آرگومان‌ها کنار هم می‌گذارد. سمت راست کم‌ارزش‌ترین بیت است. در این مثال وزن کارمند 4، مشتری 2 و سال 1 است.

```text
LevelID = 4 × GEmployee + 2 × GCustomer + 1 × GYear
```

| کلید فعال | کارمند | مشتری | سال | محاسبه | شناسه | تعداد سطر |
|---|---:|---:|---:|---|---:|---:|
| کارمند و مشتری | 0 | 0 | 1 | 0 + 0 + 1 | 1 | 7 |
| کارمند و سال | 0 | 1 | 0 | 0 + 2 + 0 | 2 | 7 |
| مشتری و سال | 1 | 0 | 0 | 4 + 0 + 0 | 4 | 5 |

مثلاً سطر کارمند 3 و سال 2015 دو سفارش دارد. مقدار CustomerID در آن سطر NULL است چون گزارش سفارش‌های هر دو مشتری را کنار هم حساب کرده است. شناسهٔ سطح برابر 2 است.

در سطح مشتری و سال، خروجی کامل به شکل زیر است.

| مشتری | سال | تعداد |
|---:|---:|---:|
| 1 | 2015 | 3 |
| 1 | 2016 | 3 |
| 2 | 2014 | 1 |
| 2 | 2015 | 2 |
| 2 | 2016 | 1 |

در مجموع 19 سطر داریم. هر سطح ده سفارش را پوشش می‌دهد. جمع کردن تمام Numها عدد 30 را تولید می‌کند چون هر سفارش در سه گزارش حضور دارد. برای اعلام تعداد سفارش‌ها یک سطح کامل را انتخاب کن.

### نام‌گذاری سطح برای کاربر گزارش

```sql
SELECT EmployeeID, CustomerID, YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num,
       CASE GROUPING_ID(EmployeeID, CustomerID, YEAR(OrderDate))
           WHEN 1 THEN N'کارمند و مشتری'
           WHEN 2 THEN N'کارمند و سال'
           WHEN 4 THEN N'مشتری و سال'
           ELSE N'سطح دیگر'
       END AS [گروه‌بندی بر اساس]
FROM dbo.Orders
WHERE CustomerID = 1 OR CustomerID = 2
GROUP BY GROUPING SETS
(
    (EmployeeID, CustomerID),
    (EmployeeID, YEAR(OrderDate)),
    (CustomerID, YEAR(OrderDate))
)
ORDER BY GROUPING_ID(EmployeeID, CustomerID, YEAR(OrderDate)),
         EmployeeID, CustomerID, OrderYear;
```

اگر ترتیب آرگومان‌های تابع را به سال، مشتری، کارمند تغییر بدهی، وزن سال 4 می‌شود. سطر کارمند و مشتری حالا شناسهٔ 4 دارد. برای برنامه‌ای که بر اساس شناسه قالب نمایش را انتخاب می‌کند، ترتیب آرگومان‌ها بخشی از قرارداد خروجی است.

## ۳. ROLLUP و ساخت جمع‌های سلسله‌مراتبی

تصور کن در گزارش چاپی بعد از سفارش‌های هر مشتری یک جمع می‌نویسی و در انتهای صفحه هم جمع کل را می‌آوری. با یک کلید، ROLLUP همین دو سطح را تولید می‌کند.

```sql
SELECT CustomerID, COUNT(OrderID) AS Num,
       GROUPING(CustomerID) AS IsGrandTotal
FROM dbo.Orders
GROUP BY ROLLUP (CustomerID)
ORDER BY IsGrandTotal, CustomerID;
```

مشتری 1 شش سفارش و مشتری 2 چهار سفارش دارد. در آخر یک سطر با CustomerID برابر NULL، تعداد 830 و پرچم 1 می‌بینی. در Orders فقط 89 شناسهٔ مشتری وجود دارد، پس خروجی 90 سطر دارد. برای مشتریان 22 و 57 هیچ گروهی ساخته نمی‌شود چون سفارش ندارند.

این سه شکل از نظر مجموعهٔ گروه‌ها معادل‌اند. شکل اول را در کدهای قدیمی می‌بینی.

```sql
SELECT CustomerID, COUNT(*) AS Num
FROM dbo.Orders
GROUP BY CustomerID WITH ROLLUP;

SELECT CustomerID, COUNT(*) AS Num
FROM dbo.Orders
GROUP BY ROLLUP (CustomerID);

SELECT CustomerID, COUNT(*) AS Num
FROM dbo.Orders
GROUP BY GROUPING SETS ((CustomerID), ());
```

پرانتز خالی یعنی یک گروه برای تمام سطرهای ورودی. اگر قبل از گروه‌بندی WHERE داشته باشیم، این جمع فقط روی سطرهای باقی‌مانده محاسبه می‌شود. ترتیب نمایش را با ORDER BY مشخص می‌کنیم.

### نمایش «سرجمع» به جای NULL

```sql
SELECT COALESCE(CONVERT(nvarchar(20), CustomerID), N'سرجمع') AS CustomerLabel,
       COUNT(*) AS Num
FROM dbo.Orders
GROUP BY ROLLUP (CustomerID)
ORDER BY GROUPING(CustomerID), CustomerID;
```

اول شناسهٔ عددی را به متن تبدیل می‌کنیم تا عبارت متنی «سرجمع» با نوع شناسه سازگار باشد. اگر مستقیم COALESCE(CustomerID, N'سرجمع') بنویسیم، اولویت نوع int می‌تواند باعث تلاش برای تبدیل متن به عدد و خطای تبدیل شود. مرتب‌سازی را روی ستون عددی انجام می‌دهیم تا 10 قبل از 2 قرار نگیرد.

در داده‌ای که NULL واقعی دارد، COALESCE به‌تنهایی دو معنای متفاوت را یکی می‌کند. مثال زیر روی مشتریان این تفاوت را روشن می‌کند.

```sql
SELECT CASE
           WHEN GROUPING(Region) = 1 THEN N'همهٔ مناطق'
           WHEN Region IS NULL THEN N'منطقه ثبت نشده'
           ELSE Region
       END AS RegionLabel,
       COUNT(*) AS Num
FROM dbo.Customers
GROUP BY ROLLUP (Region)
ORDER BY GROUPING(Region), Region;
```

گروه منطقهٔ ثبت‌نشده 59 مشتری دارد و گروه همهٔ مناطق 91 مشتری. هر دو در ستون خام Region مقدار NULL دارند. پرچم GROUPING به ما می‌گوید کدام برچسب درست است.

## ۴. ROLLUP چندسطحی و اهمیت ترتیب ستون‌ها

برای هر کارمند، گزارش ماهانه می‌خواهیم. آخر هر سال جمع همان سال و آخر گزارش هر کارمند جمع تمام سال‌ها را می‌خواهیم. در نهایت یک جمع کل برای همهٔ کارمندان منتخب لازم است.

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear,
       MONTH(OrderDate) AS OrderMonth,
       COUNT(OrderID) AS Num,
       GROUPING(EmployeeID) AS GEmployee,
       GROUPING(YEAR(OrderDate)) AS GYear,
       GROUPING(MONTH(OrderDate)) AS GMonth,
       GROUPING_ID(EmployeeID, YEAR(OrderDate), MONTH(OrderDate)) AS LevelID
FROM dbo.Orders
WHERE EmployeeID IN (1, 2)
GROUP BY ROLLUP (EmployeeID, YEAR(OrderDate), MONTH(OrderDate))
ORDER BY GEmployee, EmployeeID, GYear, OrderYear, GMonth, OrderMonth;
```

برای پیش‌بینی نتیجه، از فهرست کامل شروع کن و هر بار آخرین عضو را حذف کن. با سه ستون چهار مجموعهٔ گروه‌بندی به دست می‌آید.

| کلید گروه | پرچم‌ها | شناسه | تعداد سطر | معنای هر سطر |
|---|---|---:|---:|---|
| کارمند، سال، ماه | 000 | 0 | 46 | سفارش‌های یک کارمند در یک ماه مشخص |
| کارمند، سال | 001 | 1 | 6 | جمع ماه‌های یک سال برای یک کارمند |
| کارمند | 011 | 3 | 2 | جمع همهٔ سال‌های یک کارمند |
| خالی | 111 | 7 | 1 | جمع کل سفارش‌های دو کارمند |

یعنی 55 سطر. برای کنترل نتیجه، سطرهای سالانه را با جمع سال‌ها و سطرهای کارمند را با جمع کل مقایسه کن.

| کارمند | 2014 | 2015 | 2016 | همهٔ سال‌ها |
|---|---:|---:|---:|---:|
| 1 | 26 | 55 | 42 | 123 |
| 2 | 16 | 41 | 39 | 96 |
| مجموع | 42 | 96 | 81 | 219 |

سطر آخر این جدول آموزشی حاصل جمع دستی است. در ROLLUP بالا تنها عدد 219 از آن سطر وجود دارد. برای دیدن 42، 96 و 81 به عنوان مجموع سالانهٔ تمام کارمندان باید گروه سال را هم درخواست کنیم.

### تغییر ترتیب چگونه گزارش را تغییر می‌دهد؟

```sql
SELECT YEAR(OrderDate) AS OrderYear, EmployeeID, COUNT(*) AS Num
FROM dbo.Orders
WHERE EmployeeID IN (1, 2)
GROUP BY ROLLUP (YEAR(OrderDate), EmployeeID)
ORDER BY GROUPING(YEAR(OrderDate)), OrderYear,
         GROUPING(EmployeeID), EmployeeID;
```

اینجا ابتدا کارمند حذف می‌شود و سال باقی می‌ماند. در نتیجه شش سطر کارمند و سال، سه جمع سالانه و یک جمع کل داریم. با جابه‌جایی دو کلید در ROLLUP قبلی، دو جمع کارمند به جای سه جمع سالانه به دست می‌آید.

برای گزارش کامل همهٔ کارمندان، شرط WHERE را از نمونهٔ سه‌ستونی حذف کن. انتظار داریم 192 گروه ماهانه، 27 گروه کارمند و سال، 9 گروه کارمند و یک جمع کل با تعداد 830 داشته باشیم. مجموع سطرهای خروجی 229 است.

### چرا 46 سطر ماهانه داریم؟

در بازهٔ داده‌ها 23 ترکیب سال و ماه وجود دارد. دو کارمند در هر 23 ماه حداقل یک سفارش داشته‌اند. 2 ضرب در 23 برابر 46 است. اگر در یک ماه هیچ سفارشی ثبت نشده بود، آن کلید از دادهٔ خام ساخته نمی‌شد. برای نمایش ماه‌های صفر باید تقویم را جداگانه بسازیم و به سفارش‌ها پیوند بدهیم.

## ۵. CUBE و گزارش از تمام زاویه‌ها

فرض کن مدیر علاوه بر جمع هر کارمند و هر سال، می‌خواهد بداند در ماه ژانویه، یعنی ماه شمارهٔ 1 میلادی، طی چند سال چه تعداد سفارش ثبت شده است. این بار ماه را بدون سال هم بررسی می‌کنیم تا رفتار فصلی را ببینیم.

CUBE همهٔ زیرمجموعه‌های کلیدهای داده‌شده را تولید می‌کند. با یک کلید، دو سطح داریم و نتیجه همانند ROLLUP تک‌ستونی است.

```sql
SELECT CustomerID, COUNT(OrderID) AS Num,
       GROUPING(CustomerID) AS IsTotal
FROM dbo.Orders
GROUP BY CUBE (CustomerID)
ORDER BY IsTotal, CustomerID;

SELECT CustomerID, COUNT(OrderID) AS Num,
       GROUPING(CustomerID) AS IsTotal
FROM dbo.Orders
GROUP BY CustomerID WITH CUBE;
```

با سه کلید، هر کلید می‌تواند حاضر یا حذف‌شده باشد. بنابراین 2 به توان 3 یعنی 8 مجموعهٔ گروه‌بندی داریم.

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear,
       MONTH(OrderDate) AS OrderMonth,
       COUNT(*) AS Num,
       GROUPING(EmployeeID) AS GEmployee,
       GROUPING(YEAR(OrderDate)) AS GYear,
       GROUPING(MONTH(OrderDate)) AS GMonth,
       GROUPING_ID(EmployeeID, YEAR(OrderDate), MONTH(OrderDate)) AS LevelID
FROM dbo.Orders
WHERE EmployeeID IN (1, 2)
GROUP BY CUBE (EmployeeID, YEAR(OrderDate), MONTH(OrderDate))
ORDER BY LevelID, EmployeeID, OrderYear, OrderMonth;
```

| شناسه | کلیدهای باقی‌مانده | معنای گزارش | دو کارمند | همهٔ کارمندان |
|---:|---|---|---:|---:|
| 0 | کارمند، سال، ماه | جزئیات ماهانه | 46 | 192 |
| 1 | کارمند، سال | جمع سالانهٔ هر کارمند | 6 | 27 |
| 2 | کارمند، ماه | هر شمارهٔ ماه برای یک کارمند در همهٔ سال‌ها | 24 | 108 |
| 3 | کارمند | مجموع هر کارمند | 2 | 9 |
| 4 | سال، ماه | هر ماه تقویمی برای همهٔ کارمندان | 23 | 23 |
| 5 | سال | مجموع هر سال | 3 | 3 |
| 6 | ماه | هر شمارهٔ ماه در همهٔ سال‌ها | 12 | 12 |
| 7 | هیچ‌کدام | جمع کل | 1 | 1 |
| | | تعداد سطرها | 117 | 375 |

برای دیدن ستون آخر، شرط WHERE را بردار. در گزارش دو کارمند، جمع Num در هر سطح برابر 219 است. در گزارش کامل هر سطح 830 سفارش دارد. عدد 8 تعداد **مجموعه‌های گروه‌بندی** است و تعداد سطرها به تعداد کلیدهای واقعاً موجود در داده وابسته است.

### ماه بدون سال چه معنایی دارد؟

اگر OrderMonth برابر 7 و OrderYear برابر NULL باشد و شناسهٔ سطح 6 باشد، همهٔ سفارش‌های ماه ژوئیه در سال‌های مختلف با هم جمع شده‌اند. برای گزارش روند ماه‌به‌ماه باید سال و ماه را با هم نگه داریم. برای مقایسهٔ فصل‌های تکرارشونده، حذف سال می‌تواند هدفمند باشد.

در همین داده سال 2014 از ژوئیه شروع می‌شود و سال 2016 تا مه ادامه دارد. هنگام مقایسهٔ ماه‌ها دقت کن تعداد دفعات حضور هر ماه در بازهٔ داده یکسان نیست.

### بررسی هر سطح با یک کوئری کنترلی

```sql
WITH Report AS
(
    SELECT GROUPING_ID(EmployeeID, YEAR(OrderDate), MONTH(OrderDate)) AS LevelID,
           COUNT(*) AS Num
    FROM dbo.Orders
    WHERE EmployeeID IN (1, 2)
    GROUP BY CUBE (EmployeeID, YEAR(OrderDate), MONTH(OrderDate))
)
SELECT LevelID, COUNT(*) AS OutputRows, SUM(Num) AS CoveredOrders
FROM Report
GROUP BY LevelID
ORDER BY LevelID;
```

این کنترل به‌خصوص وقتی مفید است که چند سطح در یک فایل اکسل یا پاسخ API قرار می‌گیرند. قبل از جمع زدن، سطح مورد نظر را انتخاب کن. اگر یک سطح به خاطر HAVING ناقص شده باشد، مجموع آن فقط گروه‌های باقی‌مانده را پوشش می‌دهد.

## ۶. مقایسهٔ مستقیم CUBE و ROLLUP برای مشتریان 5 و 7

```sql
SELECT CustomerID, EmployeeID, COUNT(OrderID) AS Num,
       GROUPING(CustomerID) AS GCustomer,
       GROUPING(EmployeeID) AS GEmployee
FROM dbo.Orders
WHERE CustomerID IN (5, 7)
GROUP BY CUBE (CustomerID, EmployeeID)
ORDER BY 1, 2;

SELECT CustomerID, EmployeeID, COUNT(OrderID) AS Num,
       GROUPING(CustomerID) AS GCustomer,
       GROUPING(EmployeeID) AS GEmployee
FROM dbo.Orders
WHERE CustomerID IN (5, 7)
GROUP BY ROLLUP (CustomerID, EmployeeID)
ORDER BY 1, 2;
```

در ORDER BY عدد 1 یعنی اولین ستون SELECT و 2 یعنی دومین ستون. با تغییر ترتیب ستون‌ها معنای مرتب‌سازی عوض می‌شود. برای کدهای نگهداری‌شونده نام ستون‌ها را بنویس.

| مشتری / کارمند | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | مجموع |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 5 | 4 | 1 | 6 | 1 | 2 | — | — | 2 | 2 | 18 |
| 7 | — | 1 | 2 | 3 | 1 | 2 | — | 1 | 1 | 11 |
| مجموع | 4 | 2 | 8 | 4 | 3 | 2 | — | 3 | 3 | 29 |

خط تیره یعنی آن ترکیب در داده وجود ندارد. در SQL این گزارش به شکل سطری است. جدول بالا شکل جدولی همان اطلاعات برای مطالعه است.

- 14 زوج مشتری و کارمند وجود دارد.
- ROLLUP دو جمع مشتری و یک جمع کل اضافه می‌کند. حاصل 17 سطر است.
- CUBE علاوه بر آن‌ها 8 جمع کارمند تولید می‌کند. حاصل 25 سطر است.
- کارمند 7 هیچ سفارشی برای این دو مشتری ندارد. در هیچ‌کدام از دو گزارش گروه مستقل برای او ساخته نمی‌شود.

برای استخراج فقط جمع هر کارمند، شرط زیر را بعد از GROUP BY و قبل از ORDER BY بگذار.

```sql
HAVING GROUPING(CustomerID) = 1 AND GROUPING(EmployeeID) = 0
```

اگر تنها همین یک سطح را می‌خواهی، GROUP BY EmployeeID با همان WHERE ساده‌تر است. اگر فقط چند سطح دلخواه لازم است، آن‌ها را با GROUPING SETS انتخاب کن. پنج بُعد در CUBE به 32 مجموعهٔ گروه‌بندی می‌رسند. پیش از ساخت گزارش بررسی کن کدام سطوح واقعاً مصرف می‌شوند.

### مثال مالی با میانگین

میانگین هزینهٔ حمل در سطح کل با میانگین سادهٔ میانگین‌های کارمندان برابر نیست، مگر در شرایط خاص. ROLLUP به‌طور مستقل روی سطرهای هر سطح محاسبه انجام می‌دهد.

```sql
SELECT EmployeeID, COUNT(Freight) AS KnownFreightCount,
       SUM(Freight) AS TotalFreight,
       AVG(Freight) AS AvgFreight
FROM dbo.Orders
WHERE EmployeeID IN (1, 2)
GROUP BY ROLLUP (EmployeeID)
ORDER BY GROUPING(EmployeeID), EmployeeID;
```

برای کنترل میانگین کل، مجموع هزینه‌ها را بر تعداد هزینه‌های غیر NULL تقسیم کن. اگر یک کارمند 123 سفارش و دیگری 96 سفارش داشته باشد، دادن وزن برابر به دو میانگین می‌تواند پاسخ متفاوتی ایجاد کند.

## ۷. چرا به JOIN نیاز داریم؟

یک فروشگاه برای هر سفارش نام شرکت، نشانی و نام کارمند را دوباره ذخیره می‌کند. حالا اگر شرکت نامش را تغییر بدهد، چند سطر باید اصلاح شود؟ اگر تنها یکی از آن‌ها اصلاح شود، گزارش‌های مختلف دو نام متفاوت برای یک شرکت نشان می‌دهند.

در طراحی رابطه‌ای، اطلاعات مشتری در Customers نگهداری می‌شود و در Orders با CustomerID به آن مشتری اشاره می‌کنیم. به همین ترتیب نام کارمند در Employees و مشخصات محصول در Products قرار دارد. این تفکیک یکی از نتایج نرمال‌سازی است که در [جلسهٔ اول](session-01.md) آموختیم.

```text
Customers.CustomerID  ──< Orders.CustomerID
Employees.EmployeeID  ──< Orders.EmployeeID
Orders.OrderID        ──< OrderDetails.OrderID
Products.ProductID    ──< OrderDetails.ProductID
```

علامت سمت راست نشان می‌دهد که یک شناسه می‌تواند در چند سطر جدول سمت راست تکرار شود. هر مشتری می‌تواند چند سفارش داشته باشد و هر سفارش می‌تواند چند قلم داشته باشد.

### رابطهٔ ذخیره‌شده و رابطهٔ مورد استفاده در پرس‌وجو

کلید خارجی در زمان ورود یا تغییر داده به حفظ یکپارچگی کمک می‌کند. JOIN هنگام خواندن داده، جفت سطرهایی را که با شرط ما سازگارند در خروجی کنار هم می‌گذارد. SQL Server از روی نام یکسان ستون‌ها شرط اتصال را حدس نمی‌زند. حتی اگر کلید خارجی تعریف شده باشد، باید شرط ON را خودمان بنویسیم.

مثلاً در سفارش 10643، مقدار CustomerID برابر 1 و EmployeeID برابر 6 است. اگر اشتباهاً CustomerID را به EmployeeID وصل کنیم، ممکن است یک سطر با نام کاملاً معتبر به دست آید. با این حال نام، متعلق به کارمند دیگری است. برای کنترل صحت باید معنای شناسه‌ها را بشناسیم.

```sql
SELECT OrderID, CustomerID, EmployeeID, OrderDate, Freight
FROM dbo.Orders
WHERE OrderID = 10643;
```

### نقشهٔ انواع پیوند

| پرسش | ابزار |
|---|---|
| همهٔ ترکیب‌های ممکن را می‌خواهم | CROSS JOIN |
| فقط جفت‌هایی را می‌خواهم که شرط را برقرار می‌کنند | INNER JOIN |
| همهٔ سطرهای سمت چپ را لازم دارم | LEFT OUTER JOIN |
| همهٔ سطرهای سمت راست را لازم دارم | RIGHT OUTER JOIN |
| همهٔ سطرهای هر دو طرف را لازم دارم | FULL OUTER JOIN |
| دو نقش از یک جدول دارم | SELF JOIN با نوع اتصال مناسب |
| تطبیق به چند ستون وابسته است | شرط ترکیبی در ON |
| تطبیق بر پایهٔ فاصله یا بازه است | شرط غیرمساوی در ON |

نوع اتصال تعیین می‌کند با سطرهای بدون همتا چه کنیم. شکل شرط تعیین می‌کند چه سطرهایی همتا باشند. یک اتصال می‌تواند هم‌زمان از نوع LEFT، روی همان جدول و با شرط ترکیبی باشد.

## ۸. CROSS JOIN و حاصل‌ضرب دکارتی

فرض کن برای هر یک از دو شعبه، سه شیفت کاری داریم. می‌خواهیم فهرست همهٔ انتخاب‌های ممکن را بسازیم.

```sql
SELECT B.BranchName, S.ShiftName
FROM (VALUES (N'شمال'), (N'جنوب')) AS B(BranchName)
CROSS JOIN (VALUES (N'صبح'), (N'عصر'), (N'شب')) AS S(ShiftName)
ORDER BY B.BranchName, S.ShiftName;
```

| شعبه | شیفت |
|---|---|
| شمال | صبح |
| شمال | عصر |
| شمال | شب |
| جنوب | صبح |
| جنوب | عصر |
| جنوب | شب |

به ازای هر سطر سمت چپ، همهٔ سطرهای سمت راست را داریم. اگر تعداد سطرها m و n باشد، خروجی m ضرب در n سطر دارد. اگر یکی از طرفین خالی باشد حاصل صفر است. هر سطر ورودی به‌صورت مستقل مشارکت می‌کند، حتی اگر مقدار نمایش‌داده‌شده تکراری باشد.

### مثال مشتری و کارمند

```sql
SELECT CustomerID FROM dbo.Customers;
SELECT EmployeeID, FirstName, LastName FROM dbo.Employees;

SELECT C.CustomerID, E.EmployeeID
FROM dbo.Customers AS C
CROSS JOIN dbo.Employees AS E
ORDER BY C.CustomerID, E.EmployeeID;
```

91 مشتری و 9 کارمند داریم. نتیجه 819 سطر است. مشتری 1 با کارمندان 1 تا 9 جفت می‌شود و سپس مشتری 2 با همان 9 کارمند. این گزارش نامزدهای تخصیص مشتری به کارمند را نشان می‌دهد. برای دانستن اینکه چه کسی واقعاً سفارش مشتری را ثبت کرده، به Orders نیاز داریم.

```sql
SELECT C.CustomerID, E.EmployeeID
FROM dbo.Customers AS C
CROSS JOIN dbo.Employees AS E
WHERE C.CustomerID > 90
ORDER BY C.CustomerID, E.EmployeeID;
```

تنها مشتری 91 شرط را دارد و 9 ترکیب باقی می‌ماند. در نمایش منطقی، ابتدا ترکیب‌ها ساخته و سپس فیلتر می‌شوند. موتور می‌تواند شرط مشتری را زودتر اعمال کند و فقط همان 9 جفت را بسازد.

### دو سبک نگارش

```sql
-- نگارش صریح SQL-92
SELECT C.CustomerID, E.EmployeeID
FROM dbo.Customers AS C
CROSS JOIN dbo.Employees AS E
WHERE C.CustomerID > 90;

-- نگارش قدیمی با کاما، رایج در SQL-89
SELECT C.CustomerID, E.EmployeeID
FROM dbo.Customers AS C, dbo.Employees AS E
WHERE C.CustomerID > 90;
```

در هر دو نمونه شرط فقط مشتری را فیلتر می‌کند. شکل صریح قصد نویسنده را روشن می‌کند. CROSS JOIN در SQL Server بخش ON ندارد. اگر قرار باشد دو طرف را با شرطی به هم مرتبط کنیم، معمولاً JOIN و ON خواناتر است.

### هزینهٔ یک اشتباه کوچک

```sql
SELECT COUNT_BIG(*) AS PairCount
FROM dbo.Customers AS C
CROSS JOIN dbo.Orders AS O;
```

91 ضرب در 830 برابر 75530 است. به هر مشتری تمام سفارش‌ها نسبت داده شده‌اند. اگر در ادامه GROUP BY C.CustomerID و COUNT(O.OrderID) بنویسیم، هر مشتری 830 سفارش خواهد داشت. اجرای موفق و خروجی مرتب می‌تواند چنین خطایی را پنهان کند.

قبل از اجرای اتصال روی جدول‌های بزرگ، با شمارش ورودی‌ها اندازهٔ احتمالی را محاسبه کن. یک میلیون سطر در ده هزار سطر، ده میلیارد ترکیب می‌سازد. حتی نمایش چند ستون کوچک از چنین مجموعه‌ای هزینهٔ زیادی دارد.

## ۹. نام ستون، نام جدول و Alias

در Customers و Orders هر دو ستونی به نام CustomerID دارند. SQL Server برای انتخاب آن باید بداند از کدام طرف بخواند.

```sql
-- نمونهٔ آموزشی خطادار
SELECT CustomerID, EmployeeID
FROM dbo.Customers
CROSS JOIN dbo.Orders;
```

پیام Ambiguous column name می‌گوید مرجع ستون مبهم است. EmployeeID در این مثال فقط در Orders وجود دارد و به‌تنهایی مبهم نیست. برای خوانایی هر دو ستون را مشخص می‌کنیم.

```sql
SELECT Customers.CustomerID, Orders.EmployeeID
FROM dbo.Customers
CROSS JOIN dbo.Orders;

SELECT C.CustomerID, O.EmployeeID
FROM dbo.Customers AS C
CROSS JOIN dbo.Orders AS O;
```

dbo.Orders یعنی شِما و جدول. O.EmployeeID یعنی نام مستعار منبع و ستون. این دو کاربرد نقطه را با هم اشتباه نگیر.

```sql
-- نمونهٔ آموزشی خطادار
SELECT C.CustomerID, Orders.EmployeeID
FROM dbo.Customers AS C
CROSS JOIN dbo.Orders AS O;
```

وقتی برای Orders نام O تعریف شده باشد، در همین پرس‌وجو از O استفاده می‌کنیم. مراجعه به Orders.EmployeeID در این حالت ممکن است خطای «شناسهٔ چندبخشی قابل اتصال نیست» با شمارهٔ 4104 بدهد. اصلاح آن O.EmployeeID است.

### نام‌گذاری ستون‌های خروجی

```sql
SELECT C.CustomerID AS SelectedCustomerID,
       O.CustomerID AS OrderCustomerID,
       O.OrderID
FROM dbo.Customers AS C
CROSS JOIN dbo.Orders AS O
WHERE C.CustomerID = 1 AND O.OrderID = 10248;
```

سطر خروجی 1، 85 و 10248 است. این مثال عمداً نشان می‌دهد که انتخاب ستون درست، رابطهٔ درست ایجاد نمی‌کند. برای ارتباط واقعی مشتری و سفارش، برابری دو شناسه را در ON می‌نویسیم.

## ۱۰. INNER JOIN از روی یک مثال کوچک

یک جدول مشتری و یک جدول سفارش فرضی بسازیم. مشتری 1 دو سفارش دارد، مشتری 2 یک سفارش دارد و مشتری 3 هنوز سفارش نداده است. در دادهٔ وارداتی، سفارش 104 به مشتری 4 اشاره می‌کند که در فایل مشتریان موجود نیست.

```sql
DROP TABLE IF EXISTS #Orders09, #Customers09;

CREATE TABLE #Customers09
(
    CustomerID int PRIMARY KEY,
    CustomerName nvarchar(40) NOT NULL
);

CREATE TABLE #Orders09
(
    OrderID int PRIMARY KEY,
    CustomerID int NULL,
    Amount decimal(10, 2) NOT NULL
);

INSERT INTO #Customers09 (CustomerID, CustomerName)
VALUES (1, N'الهام'), (2, N'رضا'), (3, N'سارا');

INSERT INTO #Orders09 (OrderID, CustomerID, Amount)
VALUES (101, 1, 100), (102, 1, 250), (103, 2, 90), (104, 4, 300);
```

این مثال عمداً کلید خارجی ندارد تا بتوانیم دادهٔ ناقص را بررسی کنیم. در دیتابیس عملیاتی با کلید خارجی معتبر، درج شناسهٔ ناموجود معمولاً رد می‌شود.

```sql
SELECT C.CustomerID, C.CustomerName, O.OrderID, O.Amount
FROM #Customers09 AS C
INNER JOIN #Orders09 AS O
    ON C.CustomerID = O.CustomerID
ORDER BY C.CustomerID, O.OrderID;
```

| مشتری | نام | سفارش | مبلغ |
|---:|---|---:|---:|
| 1 | الهام | 101 | 100 |
| 1 | الهام | 102 | 250 |
| 2 | رضا | 103 | 90 |

مدل ذهنی اتصال داخلی دو مرحله دارد. ابتدا 3 ضرب در 4 یعنی 12 جفت ممکن را در نظر بگیر. برای هر جفت، شرط ON را ارزیابی کن. تنها 3 جفت با نتیجهٔ TRUE باقی می‌مانند. سارا همتا ندارد و سفارش 104 هم مشتری متناظر ندارد.

در نمودارهای دایره‌ای، اشتراک دو دایره نشان می‌دهد چه کلیدهایی همتا دارند. این تصویر تعداد جفت‌ها را نشان نمی‌دهد. در مثال ما دو کلید مشترک داریم ولی سه سطر خروجی. اگر یک کلید در سمت چپ دو بار و در سمت راست سه بار تکرار شود، برای همان کلید شش جفت به دست می‌آید.

### پیش‌بینی تعداد جفت‌ها با شمارش هر کلید

```sql
WITH LeftCounts AS
(
    SELECT CustomerID, COUNT_BIG(*) AS L
    FROM #Customers09
    GROUP BY CustomerID
),
RightCounts AS
(
    SELECT CustomerID, COUNT_BIG(*) AS R
    FROM #Orders09
    GROUP BY CustomerID
)
SELECT A.CustomerID, A.L, B.R, A.L * B.R AS Pairs
FROM LeftCounts AS A
JOIN RightCounts AS B ON A.CustomerID = B.CustomerID;
```

برای کلید 1 حاصل 1 ضرب در 2 و برای کلید 2 حاصل 1 ضرب در 1 است. این روش برای بررسی اتصال دو جدول بزرگ با کلیدهای تکراری مفید است. اگر شرط اتصال فقط برابری همین کلید باشد، مجموع Pairs تعداد سطرهای پیوند داخلی است.

## ۱۱. INNER JOIN روی سفارش‌ها و کارمندان

در T-SQL کلمهٔ INNER اختیاری است. JOIN بدون تعیین نوع، اتصال داخلی است.

```sql
SELECT E.EmployeeID, E.FirstName, E.LastName, O.OrderID
FROM dbo.Employees AS E
JOIN dbo.Orders AS O
    ON E.EmployeeID = O.EmployeeID
ORDER BY E.EmployeeID, O.OrderID;
```

نام هر کارمند به ازای هر سفارش او تکرار می‌شود. مثلاً کارمند 1 دارای 123 سفارش است. اگر تنها نام او را در SELECT ببینی، ممکن است تصور کنی 123 سطر تکراری داریم. با افزودن OrderID می‌بینی هر سطر یک سفارش متفاوت است.

در دادهٔ اولیه هر سفارش دقیقاً یک کارمند متناظر دارد. بنابراین 830 سطر خروجی داریم. با حذف OrderID از SELECT همچنان 830 سطر می‌ماند. اگر هدف یک سطر به ازای هر کارمند باشد، باید سطح گزارش را تغییر بدهیم.

```sql
SELECT E.EmployeeID, E.FirstName, E.LastName,
       COUNT(O.OrderID) AS Num
FROM dbo.Employees AS E
JOIN dbo.Orders AS O ON E.EmployeeID = O.EmployeeID
GROUP BY E.EmployeeID, E.FirstName, E.LastName
ORDER BY E.EmployeeID;
```

گروه‌بندی فقط با نام و نام خانوادگی می‌تواند دو کارمند هم‌نام را ادغام کند. شناسه را در کلید گروه نگه می‌داریم. برای نمایش نام‌ها نیز آن‌ها را در GROUP BY قرار می‌دهیم.

### فیلتر روی نام خانوادگی

```sql
SELECT E.FirstName, E.LastName, O.OrderID
FROM dbo.Employees AS E
JOIN dbo.Orders AS O ON E.EmployeeID = O.EmployeeID
WHERE E.LastName LIKE N'[^ا]%'
ORDER BY E.EmployeeID, O.OrderID;
```

در الگوی LIKE، عبارت داخل کروشه یک نویسه را بررسی می‌کند. علامت ^ در ابتدای مجموعه، آن را منفی می‌کند. بنابراین اولین نویسه باید خارج از مجموعهٔ مشخص‌شده باشد و درصد ادامهٔ متن را پوشش می‌دهد. پیشوند N برای متن یونیکد است.

در دادهٔ نمونه نام خانوادگی «اسماعیلی» با «ا» شروع می‌شود. کارمند 5 با 42 سفارش حذف می‌شود و با مقایسهٔ معمول این داده 788 سطر باقی می‌ماند. قواعد مقایسهٔ رشته‌ها به Collation وابسته‌اند. اگر نام خانوادگی NULL باشد، نتیجهٔ LIKE نامعلوم است و سطر از WHERE عبور نمی‌کند.

### سبک قدیمی و خطر جا افتادن شرط

```sql
SELECT E.EmployeeID, E.FirstName, E.LastName, O.OrderID
FROM dbo.Employees AS E, dbo.Orders AS O
WHERE E.EmployeeID = O.EmployeeID;
```

این نمونه با INNER JOIN قبلی از نظر جفت‌های خروجی برابر است. اگر هنگام ویرایش شرط WHERE حذف شود، 9 ضرب در 830 یعنی 7470 جفت تولید می‌شود. در نگارش صریح، حذف ON از JOIN عادی خطای ساختاری می‌دهد. جدا کردن شرط ارتباط در ON و شرط انتخاب گزارش در WHERE باعث می‌شود بررسی کد آسان‌تر باشد.

## ۱۲. ترکیب JOIN با GROUP BY و TOP

### کدام شهرها بیشتر از 50 سفارش دارند؟

نام شهر در Customers است و شمارهٔ سفارش در Orders. ابتدا مشتری هر سفارش را پیدا می‌کنیم، سپس بر اساس شهر گروه می‌سازیم.

```sql
SELECT C.City, COUNT(O.OrderID) AS Num
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
GROUP BY C.City
HAVING COUNT(O.OrderID) > 50
ORDER BY Num DESC, C.City;
```

| شهر | تعداد سفارش |
|---|---:|
| تهران | 139 |
| شیراز | 60 |
| اصفهان | 57 |
| مشهد | 56 |
| تبریز | 52 |
| یزد | 51 |

هر مشتری ممکن است چند سفارش داشته باشد. چون در این اتصال هر سفارش فقط به یک مشتری وصل می‌شود، شمارش OrderID همان شمارش سفارش است. برای تعداد مشتریان سفارش‌دهندهٔ هر شهر، COUNT(DISTINCT C.CustomerID) را هم به SELECT اضافه کن.

### شهر با کمترین تعداد سفارش

```sql
SELECT TOP (1) WITH TIES C.City, COUNT(O.OrderID) AS Num
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
GROUP BY C.City
ORDER BY Num;
```

ترتیب پیش‌فرض صعودی است. زنجان با 2 سفارش در ابتدای فهرست شهرهای دارای سفارش قرار دارد. WITH TIES در صورت برابری تعداد، همهٔ شهرهای هم‌رتبه را نگه می‌دارد. اگر City را هم به همان ORDER BY اضافه کنیم، برابری روی هر دو ستون سنجیده می‌شود و شهرهای متفاوت دیگر هم‌رتبه محسوب نمی‌شوند.

در جدول مشتریان 28 شهر داریم و در گزارش داخلی 27 شهر سفارش دارند. پس برای پرسش «کمترین تعداد در میان همهٔ شهرهای مشتریان» باید شهر بدون سفارش را هم وارد کنیم. در بخش اتصال بیرونی این گزارش را می‌سازیم.

### سه محصول با بیشترین تعداد واحد فروخته‌شده

```sql
SELECT TOP (3) WITH TIES P.ProductID, P.ProductName,
       SUM(OD.Qty) AS Total
FROM dbo.Products AS P
JOIN dbo.OrderDetails AS OD ON P.ProductID = OD.ProductID
GROUP BY P.ProductID, P.ProductName
ORDER BY Total DESC;
```

| شناسه | محصول | تعداد واحد |
|---:|---|---:|
| 60 | پنیر خامه‌ای | 1577 |
| 59 | کره | 1496 |
| 31 | دوغ | 1397 |

### اگر فقط با نام محصول گروه‌بندی کنیم چه می‌شود؟

در این مثال دو تعریف متفاوت از «محصول» داریم. برای تحلیل هر شناسهٔ کالا، پرس‌وجوی بالا مناسب است. برای تحلیل فروش زیر یک نام مشترک، پرس‌وجوی زیر را اجرا کن.

```sql
SELECT TOP (3) WITH TIES P.ProductName, SUM(OD.Qty) AS Total
FROM dbo.Products AS P
JOIN dbo.OrderDetails AS OD ON P.ProductID = OD.ProductID
GROUP BY P.ProductName
ORDER BY Total DESC;
```

| نام محصول | تعداد واحد |
|---|---:|
| پنیر خامه‌ای | 1577 |
| کره | 1496 |
| سرشیر | 1477 |

دو محصول با نام سرشیر داریم. شناسهٔ 7 تعداد 763 واحد و شناسهٔ 69 تعداد 714 واحد فروش داشته‌اند. جمع آن‌ها 1477 است. این دو محصول حتی تأمین‌کنندگان متفاوتی دارند. وقتی کلید گروه فقط نام باشد، سرشیر در رتبهٔ سوم قرار می‌گیرد و دوغ به رتبهٔ چهارم می‌رود. این مثال نشان می‌دهد چرا باید قبل از نوشتن TOP تعریف گروه را مشخص کنیم.

```sql
SELECT P.ProductID, P.ProductName, P.SupplierID, SUM(OD.Qty) AS Units
FROM dbo.Products AS P
JOIN dbo.OrderDetails AS OD ON P.ProductID = OD.ProductID
WHERE P.ProductName = N'سرشیر'
GROUP BY P.ProductID, P.ProductName, P.SupplierID
ORDER BY P.ProductID;
```

### تفاوت تعداد اقلام، تعداد سفارش و تعداد واحد

اگر یک قلم سفارش 12 واحد داشته باشد، COUNT یک قلم می‌شمارد و SUM مقدار 12 را به تعداد واحدها اضافه می‌کند. برای تعداد سفارش‌هایی که آن محصول در آن‌ها حضور دارد می‌توان COUNT(DISTINCT OD.OrderID) را محاسبه کرد. برای مبلغ فروش باید قیمت معامله و تخفیف را هم در نظر گرفت.

```sql
SELECT P.ProductID, P.ProductName,
       COUNT(*) AS LineCount,
       COUNT(DISTINCT OD.OrderID) AS OrderCount,
       SUM(OD.Qty) AS Units,
       SUM(OD.Qty * OD.UnitPrice * (1 - OD.Discount)) AS NetSales
FROM dbo.Products AS P
JOIN dbo.OrderDetails AS OD ON P.ProductID = OD.ProductID
GROUP BY P.ProductID, P.ProductName
ORDER BY NetSales DESC, P.ProductID;
```

قیمت UnitPrice در قلم سفارش قیمت ثبت‌شده برای همان معامله است. استفاده از قیمت فعلی جدول محصول ممکن است مبلغ فروش تاریخی را تغییر بدهد. در این مثال Discount یک نسبت است و مقدار 0.25 یعنی 25 درصد تخفیف.

## ۱۳. اتصال با کلید ترکیبی

فرض کن یک سازمان دو شعبه دارد. هر شعبه پرونده‌هایش را با شماره‌های 10 و 20 شماره‌گذاری می‌کند. برای پیدا کردن صاحب پرونده باید هم شمارهٔ شعبه را بدانیم و هم شمارهٔ پرونده را.

### ساخت دادهٔ آزمایشی

در مثال زیر ID1 شمارهٔ شعبه و ID2 شمارهٔ پرونده است. هر بازرسی شمارهٔ مستقل Serial دارد. برای تمرین از جدول موقت استفاده می‌کنیم تا جدول‌های اصلی تغییر نکنند.

```sql
DROP TABLE IF EXISTS #Composite2, #Composite1;

CREATE TABLE #Composite1
(
    ID1 int NOT NULL,
    ID2 int NOT NULL,
    Family nvarchar(50) NOT NULL,
    PRIMARY KEY (ID1, ID2)
);

CREATE TABLE #Composite2
(
    ID1 int NOT NULL,
    ID2 int NOT NULL,
    Serial int IDENTITY(1, 1) PRIMARY KEY,
    CheckedDate date NOT NULL DEFAULT CONVERT(date, GETDATE())
);

INSERT INTO #Composite1 (ID1, ID2, Family)
VALUES (1, 10, N'احمدی'), (1, 20, N'سعادت'),
       (2, 10, N'پایدار'), (2, 20, N'رضایی');

INSERT INTO #Composite2 (ID1, ID2)
VALUES (1, 10), (1, 10), (1, 20), (1, 20),
       (2, 10), (1, 10), (1, 10), (2, 10);

SELECT * FROM #Composite1 ORDER BY ID1, ID2;
SELECT * FROM #Composite2 ORDER BY Serial;
```

ستون CheckedDate تاریخ روز ورود را می‌گیرد. برای ذخیرهٔ تاریخ از نوع date استفاده می‌کنیم تا بتوانیم بازه‌های زمانی را مستقیماً مقایسه کنیم. تبدیل ضمنی GETDATE به char(10) می‌تواند به قالب جلسه وابسته شود و بخشی از متن تاریخ را قطع کند.

در جدول اول ترکیب دو شناسه یکتاست. در جدول دوم تکرار ترکیب طبیعی است چون بازرسی‌های مختلف یک پرونده در سطرهای جدا ثبت می‌شوند. اگر بخواهیم در طراحی واقعی ورود بازرسی برای پروندهٔ ناموجود را ممنوع کنیم، از کلید خارجی ترکیبی روی همان دو ستون استفاده می‌کنیم.

### اتصال درست

```sql
SELECT C1.ID1, C1.ID2, C1.Family, C2.Serial
FROM #Composite1 AS C1
JOIN #Composite2 AS C2
    ON C1.ID1 = C2.ID1
   AND C1.ID2 = C2.ID2
ORDER BY C2.Serial;
```

برای هر بازرسی دقیقاً یک پرونده پیدا می‌شود. نتیجه 8 سطر دارد. در دادهٔ نمونه، پروندهٔ احمدی 4 بازرسی، سعادت 2، پایدار 2 و رضایی صفر بازرسی دارد. رضایی در اتصال داخلی ظاهر نمی‌شود.

### حذف یکی از شرط‌ها

```sql
SELECT C1.Family, C1.ID2 AS FileID,
       C2.ID2 AS CheckedFileID, C2.Serial
FROM #Composite1 AS C1
JOIN #Composite2 AS C2 ON C1.ID1 = C2.ID1
ORDER BY C2.Serial, C1.ID2;
```

در شعبهٔ 1 شش بازرسی داریم. هر کدام به هر دو پروندهٔ آن شعبه متصل می‌شوند و 12 سطر می‌سازند. در شعبهٔ 2 نیز دو بازرسی به دو پرونده وصل می‌شوند و 4 سطر می‌سازند. حالا 16 سطر داریم. حتی رضایی با وجود نداشتن بازرسی، دو بار در خروجی ظاهر می‌شود.

برای دیدن جفت‌های اشتباه به‌طور مستقیم، شرط زیر را به همین پرس‌وجو اضافه کن.

```sql
WHERE C1.ID2 <> C2.ID2
```

هشت جفت اشتباه باقی می‌ماند. اگر تنها نام خانوادگی را انتخاب کنی، تشخیص این خطا دشوار می‌شود. هنگام عیب‌یابی، شناسه‌های هر دو طرف را در خروجی نشان بده.

### آزمون تعداد همتا برای هر بازرسی

```sql
SELECT C2.Serial, COUNT(C1.ID1) AS MatchCount
FROM #Composite2 AS C2
LEFT JOIN #Composite1 AS C1
    ON C1.ID1 = C2.ID1
   AND C1.ID2 = C2.ID2
GROUP BY C2.Serial
HAVING COUNT(C1.ID1) <> 1;
```

در دادهٔ فعلی خروجی خالی است. اگر بازرسی بدون پرونده وجود داشته باشد، تعداد همتا صفر می‌شود و آن شماره گزارش می‌شود. اگر روی جدولی بدون کلید یکتا کار کنی، همین آزمون همتای چندگانه را هم پیدا می‌کند.

این الگو برای سامانه‌های چندمستاجری هم کاربرد دارد. فرض کن شمارهٔ فاکتور در هر شرکت از 1 شروع می‌شود. اتصال تنها با InvoiceNo می‌تواند سطرهای شرکت‌های مختلف را با هم ترکیب کند. در شرط اتصال، CompanyID را نیز لحاظ کن.

## ۱۴. SELF JOIN و نقش‌های متفاوت یک جدول

در فهرست کارکنان، اطلاعات مدیر و زیردست هر دو در Employees قرار دارد. برای نمایش نام مدیر به دو نقش از همین جدول نیاز داریم. یک بار جدول را از دید کارمند و یک بار از دید مدیر می‌خوانیم.

SELF JOIN دستور مستقل در T-SQL نیست. نامی است برای اتصال یک منبع به خودش. هر نقش نام مستعار جداگانه می‌گیرد و می‌توان از CROSS، INNER یا OUTER استفاده کرد.

### همهٔ زوج‌های کارمندان

```sql
SELECT E1.EmployeeID AS FirstID, E1.FirstName AS FirstPerson,
       E1.LastName AS FirstFamily,
       E2.EmployeeID AS SecondID, E2.FirstName AS SecondPerson,
       E2.LastName AS SecondFamily
FROM dbo.Employees AS E1
CROSS JOIN dbo.Employees AS E2
ORDER BY E1.FirstName, E1.LastName, E2.EmployeeID;
```

با 9 کارمند، 81 زوج مرتب داریم. برای درک بهتر، فقط سه شناسهٔ اول را در نظر بگیر.

| نفر اول | نفر دوم | نوع زوج |
|---:|---:|---|
| 1 | 1 | فرد با خودش |
| 1 | 2 | دو فرد متفاوت |
| 1 | 3 | دو فرد متفاوت |
| 2 | 1 | تصویر معکوس زوج 1 و 2 |
| 2 | 2 | فرد با خودش |
| 2 | 3 | دو فرد متفاوت |
| 3 | 1 | تصویر معکوس زوج 1 و 3 |
| 3 | 2 | تصویر معکوس زوج 2 و 3 |
| 3 | 3 | فرد با خودش |

در گزارش مسیرهای رفت‌وبرگشت، جهت اهمیت دارد. در تشکیل تیم دونفره، ترتیب انتخاب اعضا اهمیتی ندارد. پس قبل از انتخاب عملگر باید بدانیم آیا جابه‌جایی دو نفر معنای زوج را تغییر می‌دهد.

### پیوند با برابری

```sql
SELECT E1.EmployeeID AS FirstID, E2.EmployeeID AS SecondID,
       E1.FirstName, E2.FirstName
FROM dbo.Employees AS E1
JOIN dbo.Employees AS E2 ON E1.EmployeeID = E2.EmployeeID;
```

چون EmployeeID یکتاست، هر فرد تنها با خودش جفت می‌شود. حاصل 9 سطر است. اگر به جای شناسه نام خانوادگی را مقایسه کنیم، احتمال دارد دو شخص متفاوت هم با یکدیگر جفت شوند.

### مدیر مستقیم هر کارمند

```sql
SELECT E.EmployeeID, E.FirstName AS EmployeeName,
       E.mgrid AS ManagerID, M.FirstName AS ManagerName
FROM dbo.Employees AS E
JOIN dbo.Employees AS M ON E.mgrid = M.EmployeeID
ORDER BY E.EmployeeID;
```

در سطر کارمند 3، مقدار mgrid برابر 2 است. بنابراین از نقش M اطلاعات کارمند 2، یعنی بهزاد، را می‌خوانیم. مدیر مستقیم کارمند 2، کارمند 1 است. برای کارمند 1 مقدار mgrid برابر NULL است و در پیوند داخلی حذف می‌شود. خروجی 8 سطر دارد.

برای نمایش رأس سازمان هم JOIN را به LEFT JOIN تبدیل کن. 9 سطر داری و نام مدیر کارمند 1 خالی است. این اتصال فقط یک پله از ساختار سازمانی را پیمایش می‌کند.

## ۱۵. Equi Join و Non-Equi Join

وقتی شرط تطبیق با برابری نوشته شود، اتصال را Equi Join می‌نامیم. شرط‌هایی مثل بزرگ‌تر، کوچک‌تر، نابرابر یا عضویت در بازه مواردی از اتصال غیرمساوی هستند. هر دو روی جدول‌های مختلف یا دو نقش از یک جدول کاربرد دارند.

### همهٔ تیم‌های دونفرهٔ بدون تکرار

```sql
SELECT E1.EmployeeID AS FirstID, E1.FirstName AS FirstName1,
       E1.LastName AS LastName1,
       E2.EmployeeID AS SecondID, E2.FirstName AS FirstName2,
       E2.LastName AS LastName2
FROM dbo.Employees AS E1
JOIN dbo.Employees AS E2 ON E1.EmployeeID > E2.EmployeeID
ORDER BY E1.EmployeeID, E2.EmployeeID;
```

برای هر دو شناسهٔ متفاوت تنها یکی از دو جهت شرط را برقرار می‌کند. برای زوج 2 و 1، عبارت 2 بزرگ‌تر از 1 درست است و عبارت 1 بزرگ‌تر از 2 نادرست. هیچ شناسه‌ای هم از خودش بزرگ‌تر نیست.

کارمند 1 هیچ شناسهٔ کوچک‌تری ندارد. کارمند 2 یک انتخاب دارد و کارمند 9 هشت انتخاب. از جمع اعداد صفر تا هشت، 36 زوج به دست می‌آید. فرمول عمومی برای n شناسهٔ یکتا برابر n ضرب در (n منهای 1) تقسیم بر 2 است. برای کارکرد این فرمول لازم نیست شناسه‌ها پشت سر هم باشند.

با جایگزینی علامت کوچک‌تر، همان 36 تیم با ترتیب معکوس اعضا نمایش داده می‌شوند. با بزرگ‌تر یا مساوی، 9 زوج فرد با خودش نیز اضافه می‌شود.

### همهٔ زوج‌های جهت‌دار به جز فرد با خودش

```sql
SELECT E1.EmployeeID AS SenderID, E1.FirstName AS SenderName,
       E2.EmployeeID AS ReceiverID, E2.FirstName AS ReceiverName
FROM dbo.Employees AS E1
JOIN dbo.Employees AS E2 ON E1.EmployeeID <> E2.EmployeeID
ORDER BY E1.EmployeeID, E2.EmployeeID;
```

این بار هر کارمند می‌تواند به 8 نفر دیگر پیام بفرستد. 9 ضرب در 8 برابر 72 است. زوج‌های 1 به 2 و 2 به 1 هر دو معتبرند.

| شرط | فرد با خودش | هر دو جهت | تعداد برای 9 شناسهٔ یکتا |
|---|---|---|---:|
| CROSS JOIN | بله | بله | 81 |
| برابری | بله | خیر | 9 |
| نابرابری | خیر | بله | 72 |
| بزرگ‌تر یا کوچک‌تر | خیر | خیر | 36 |
| بزرگ‌تر یا مساوی | بله | خیر | 45 |

می‌توان منطق نابرابری را به شکل CROSS JOIN و سپس WHERE نیز نوشت. برای اتصال داخلی، این دو شکل همان جفت‌ها را تولید می‌کنند. موتور ممکن است بدون ساخت همهٔ زوج‌های ممکن به نتیجه برسد.

### مثال کاربردی. تعیین ردهٔ خرید با بازهٔ مبلغ

در جدول موقت سفارش‌ها مبلغ‌های 100، 250، 90 و 300 داریم. هر سفارش را به یک رده وصل می‌کنیم.

```sql
SELECT O.OrderID, O.Amount, B.BandName
FROM #Orders09 AS O
JOIN (VALUES
    (0,   100, N'پایه'),
    (100, 250, N'متوسط'),
    (250, 500, N'ویژه')
) AS B(LowAmount, HighAmount, BandName)
    ON O.Amount >= B.LowAmount
   AND O.Amount < B.HighAmount
ORDER BY O.OrderID;
```

سفارش 103 در ردهٔ پایه، 101 در متوسط و 102 و 104 در ویژه قرار می‌گیرند. کران پایین را شامل کرده‌ایم و کران بالا را کنار گذاشته‌ایم. مبلغ 100 فقط در متوسط قرار می‌گیرد.

اگر برای هر دو بازهٔ مجاور از BETWEEN استفاده کنیم، مبلغ 100 در هر دو بازه قرار می‌گیرد. هر دو همتا به خروجی می‌آیند و یک سفارش دوبار شمرده می‌شود. اگر بین بازه‌ها فاصله باشد، برخی سفارش‌ها هیچ همتایی ندارند. برای بررسی پوشش بازه‌ها از LEFT JOIN و شمارش همتا استفاده کن.

```sql
SELECT O.OrderID, COUNT(B.LowAmount) AS Matches
FROM #Orders09 AS O
LEFT JOIN (VALUES (0, 100), (100, 250), (250, 500))
    AS B(LowAmount, HighAmount)
    ON O.Amount >= B.LowAmount
   AND O.Amount < B.HighAmount
GROUP BY O.OrderID
HAVING COUNT(B.LowAmount) <> 1;
```

در دادهٔ فعلی خروجی خالی است. مقدار 500 یا بیشتر در این نمونه خارج از همهٔ رده‌ها قرار می‌گیرد. برای پوشش همهٔ مبلغ‌های بزرگ‌تر می‌توان کران بالای آخرین رده را NULL گذاشت و شرط آن را با OR و IS NULL کامل کرد.

### مثال زمانی. قیمت معتبر در تاریخ فروش

فرض کن هر محصول چند قیمت با دوره‌های اعتبار متفاوت دارد. در این اتصال ابتدا محصول باید یکسان باشد و سپس تاریخ فروش در دورهٔ اعتبار قیمت قرار بگیرد.

```sql
SELECT S.SaleID, S.SaleDate, P.Price
FROM (VALUES
    (1, 10, CONVERT(date, '20250131')),
    (2, 10, CONVERT(date, '20250201'))
) AS S(SaleID, ProductID, SaleDate)
JOIN (VALUES
    (10, CONVERT(date, '20250101'), CONVERT(date, '20250201'), 80),
    (10, CONVERT(date, '20250201'), CONVERT(date, '20250301'), 95)
) AS P(ProductID, ValidFrom, ValidTo, Price)
    ON S.ProductID = P.ProductID
   AND S.SaleDate >= P.ValidFrom
   AND S.SaleDate < P.ValidTo;
```

فروش اول با قیمت 80 و فروش دوم با قیمت 95 تطبیق دارد. شرط برابری و شرط بازه در یک اتصال کنار هم استفاده شده‌اند. تنها مقایسهٔ تاریخ ممکن است قیمت محصول دیگری را به فروش نسبت بدهد.

## ۱۶. اتصال چند جدول و ترتیب منطقی

برای نمایش نام شرکت در کنار محصول خریداری‌شده باید از مشتری به سفارش و سپس از سفارش به اقلام آن برسیم. برای نمایش نام محصول یک گام دیگر لازم است.

```sql
SELECT C.CompanyName, O.OrderID, OD.ProductID, OD.Qty
FROM dbo.Customers AS C
JOIN dbo.Orders AS O
    ON C.CustomerID = O.CustomerID
JOIN dbo.OrderDetails AS OD
    ON O.OrderID = OD.OrderID
ORDER BY C.CustomerID, O.OrderID, OD.ProductID;
```

از دید منطقی در این نگارش ابتدا Customers و Orders را با شرط اول به هم پیوند می‌دهیم. حاصل، اطلاعات مشتری و سفارش را در یک سطر دارد. سپس هر سطر با اقلام سفارش متناظر جفت می‌شود.

| مرحله | واحد هر سطر | تعداد در دادهٔ آموزشی |
|---|---|---:|
| Customers | مشتری | 91 |
| Customers و Orders | سفارش دارای مشتری | 830 |
| افزودن OrderDetails | قلم سفارش | 2155 |
| افزودن Products با ProductID | قلم همراه با نام محصول | 2155 |

افزودن Products تعداد سطرها را تغییر نمی‌دهد چون هر قلم دقیقاً یک محصول متناظر دارد. افزودن OrderDetails تعداد سطرها را افزایش می‌دهد چون هر سفارش ممکن است چند قلم داشته باشد.

### یک سفارش را از ابتدا تا انتها دنبال کنیم

```sql
SELECT C.CustomerID, C.CompanyName, O.OrderID, O.OrderDate,
       E.FirstName, E.LastName,
       P.ProductID, P.ProductName, OD.Qty,
       OD.UnitPrice, OD.Discount, O.Freight
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON O.CustomerID = C.CustomerID
JOIN dbo.Employees AS E ON E.EmployeeID = O.EmployeeID
JOIN dbo.OrderDetails AS OD ON OD.OrderID = O.OrderID
JOIN dbo.Products AS P ON P.ProductID = OD.ProductID
WHERE O.OrderID = 10643
ORDER BY P.ProductID;
```

مشتری 1 با نام شرکت IR- AA در تاریخ 25 اوت 2015 سفارشی ثبت کرده است. کارمند 6، سعید دهقان، سفارش را ثبت کرده و هزینهٔ حمل 29.46 است.

| محصول | نام | تعداد | قیمت واحد | تخفیف |
|---:|---|---:|---:|---:|
| 28 | کشک محلی | 15 | 45.60 | 25٪ |
| 39 | آب میوه طبیعی | 21 | 18 | 25٪ |
| 46 | ماهی شیر | 2 | 12 | 25٪ |

تعداد اقلام 3 و تعداد واحد کالا 38 است. مبلغ قبل از تخفیف برابر 684 به‌علاوهٔ 378 به‌علاوهٔ 24، یعنی 1086 است. مبلغ بعد از تخفیف 814.50 و با هزینهٔ حمل 843.96 می‌شود.

در هر سه سطر مقدار Freight برابر 29.46 است. اگر آن را روی این سه سطر جمع کنیم، 88.38 می‌شود. یک هزینهٔ حمل را سه بار حساب کرده‌ایم. همین اتفاق برای هر عددی که در سطح سفارش ذخیره شده است رخ می‌دهد.

### ترتیب منطقی و اجرای واقعی

در یک زنجیرهٔ ساده از INNER JOIN می‌توان نتیجهٔ هر مرحله را با دادهٔ کوچک دنبال کرد. در Query Plan ممکن است SQL Server جدول دیگری را زودتر بخواند یا ترتیب بعضی اتصال‌ها را تغییر بدهد. هدف این است که همان نتیجهٔ منطقی با هزینهٔ مناسب تولید شود.

در SSMS با Ctrl+L می‌توان طرح تخمینی را دید. با Ctrl+M پیش از اجرا، طرح واقعی نیز دریافت می‌شود. در طرح، تعداد سطرهای تخمینی و واقعی را روی عملگرهای اتصال مقایسه کن. اختلاف زیاد می‌تواند سرنخی برای بررسی آمار داده، فیلترها یا توزیع کلیدها باشد.

- **Nested Loops** برای هر سطر ورودی بیرونی در ورودی دیگر به دنبال همتا می‌گردد. وقتی ورودی اول کوچک و جست‌وجو در دومی ارزان است، می‌تواند مناسب باشد.
- **Hash Match** برای اتصال‌های برابری می‌تواند از یک ورودی ساختار هش بسازد و با سطرهای ورودی دیگر آن را جست‌وجو کند.
- **Merge Join** از ترتیب کلیدها در دو ورودی بهره می‌گیرد. اگر داده از قبل مرتب باشد، می‌تواند دو جریان را هم‌زمان پیش ببرد.

INNER و LEFT نوع نتیجهٔ منطقی را مشخص می‌کنند. نام عملگر فیزیکی به روش اجرای انتخاب‌شده مربوط است. نوشتن JOIN به این معنی نیست که موتور حتماً همهٔ جفت‌ها را در حافظه تولید می‌کند.

## ۱۷. گزارش استان تهران در دو سطح

### سطح اول. یک سطر برای هر سفارش

```sql
SELECT C.CustomerID, C.CompanyName, O.OrderID,
       SUM(OD.Qty) AS Quantity
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
WHERE C.State = N'تهران'
GROUP BY C.CustomerID, C.CompanyName, O.OrderID
ORDER BY C.CustomerID, O.OrderID;
```

پس از اتصال و فیلتر 364 قلم سفارش داریم. با گروه‌بندی در سطح سفارش، 132 سطر به دست می‌آید. برای دو مشتری اول، خروجی به شکل زیر است.

| مشتری | سفارش | مجموع تعداد واحد |
|---:|---:|---:|
| 1 | 10643 | 38 |
| 1 | 10692 | 20 |
| 1 | 10702 | 21 |
| 1 | 10835 | 17 |
| 1 | 10952 | 18 |
| 1 | 11011 | 60 |
| 2 | 10308 | 6 |
| 2 | 10625 | 18 |
| 2 | 10759 | 10 |
| 2 | 10926 | 29 |

برای تمرکز روی این ده سطر، شرط زیر را به WHERE اضافه کن.

```sql
AND C.CustomerID IN (1, 2)
```

مشتری 1 در شش سفارش 174 واحد و مشتری 2 در چهار سفارش 63 واحد خرید کرده است. برای رسیدن به گزارش سطح مشتری، شمارهٔ سفارش را از کلید گروه حذف می‌کنیم.

### سطح دوم. یک سطر برای هر مشتری

```sql
SELECT C.CustomerID, C.CompanyName,
       COUNT(DISTINCT O.OrderID) AS NumOrders,
       SUM(OD.Qty) AS TotalQuantity
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
WHERE C.State = N'تهران'
GROUP BY C.CustomerID, C.CompanyName
ORDER BY C.CustomerID;
```

| مشتری | تعداد سفارش | تعداد واحد |
|---:|---:|---:|
| 1 | 6 | 174 |
| 2 | 4 | 63 |
| 12 | 6 | 115 |
| 15 | 5 | 133 |
| 27 | 6 | 54 |
| 37 | 19 | 1684 |
| 44 | 15 | 794 |
| 50 | 7 | 320 |
| 61 | 9 | 394 |
| 71 | 31 | 4958 |
| 74 | 4 | 48 |
| 79 | 6 | 253 |
| 89 | 14 | 1063 |
| مجموع | 132 | 10053 |

سطر مجموع را برای کنترل دستی اضافه کرده‌ایم. خود پرس‌وجو 13 سطر برمی‌گرداند. برای ساخت مجموع در SQL می‌توان از GROUPING SETS روی جفت شناسه و نام شرکت و گروه خالی استفاده کرد.

### چرا DISTINCT فقط برای سفارش لازم است؟

سفارش 10643 با سه قلم در خروجی اتصال سه بار ظاهر می‌شود. COUNT(O.OrderID) هر سه را حساب می‌کند و COUNT(DISTINCT O.OrderID) یک سفارش می‌شمارد. در طرف دیگر، هر قلم تعداد مستقل دارد و باید همهٔ تعدادها جمع شوند.

اگر دو قلم متفاوت هر کدام 10 واحد باشند، SUM(Qty) برابر 20 و SUM(DISTINCT Qty) برابر 10 است. DISTINCT مقدار را یکتا می‌کند. برای جلوگیری از دوباره‌شماری باید شناسهٔ موجودیت مورد شمارش را بشناسیم.

### چرا گزارش شهر تهران 139 سفارش داشت؟

```sql
SELECT C.CustomerID, C.City, C.State, COUNT(O.OrderID) AS Num
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON O.CustomerID = C.CustomerID
WHERE C.City = N'تهران'
  AND (C.State <> N'تهران' OR C.State IS NULL)
GROUP BY C.CustomerID, C.City, C.State;
```

مشتری 6 شهر تهران، استان ثبت‌نشده و 7 سفارش دارد. شرط شهر او را شامل می‌شود. در شرط استان، مقایسهٔ NULL با تهران نتیجهٔ UNKNOWN دارد و سطر از WHERE عبور نمی‌کند. اختلاف 139 و 132 دقیقاً همین 7 سفارش است.

اگر در پروژهٔ واقعی استان خالی باشد، تصمیم دربارهٔ تکمیل آن به قواعد دادهٔ سازمان بستگی دارد. برای گزارش کنترل کیفیت می‌توان سطرهای شهر مشخص و استان نامعلوم را جداگانه شمارش کرد.

## ۱۸. جلوگیری از جمع چندبارهٔ مبلغ سفارش

می‌خواهیم برای هر مشتری تعداد سفارش‌ها، مجموع تعداد کالا و مجموع هزینهٔ حمل را داشته باشیم. یک راه مطمئن این است که ابتدا اقلام را به سطح سفارش برگردانیم.

```sql
WITH PerOrder AS
(
    SELECT OrderID, SUM(Qty) AS Units,
           SUM(Qty * UnitPrice * (1 - Discount)) AS NetSales
    FROM dbo.OrderDetails
    GROUP BY OrderID
)
SELECT O.CustomerID,
       COUNT(O.OrderID) AS OrderCount,
       SUM(D.Units) AS TotalUnits,
       SUM(O.Freight) AS TotalFreight,
       SUM(D.NetSales) AS TotalNetSales
FROM dbo.Orders AS O
JOIN PerOrder AS D ON D.OrderID = O.OrderID
GROUP BY O.CustomerID
ORDER BY O.CustomerID;
```

در PerOrder هر OrderID فقط یک بار ظاهر می‌شود. اتصال به Orders نیز برای هر سفارش دارای قلم یک سطر می‌سازد. حالا جمع Freight درست است. در دادهٔ آموزشی تمام 830 سفارش حداقل یک قلم دارند. اگر سفارش بدون قلم هم باید در گزارش بماند، از LEFT JOIN به PerOrder استفاده کن.

### چرا SUM(DISTINCT Freight) راه‌حل عمومی نیست؟

```sql
SELECT SUM(Freight) AS TotalFreight,
       SUM(DISTINCT Freight) AS DistinctAmounts
FROM (VALUES (1, 20), (2, 20), (3, 35)) AS O(OrderID, Freight);
```

سه سفارش مستقل داریم. دو سفارش هزینهٔ حمل یکسان دارند. مجموع صحیح 75 است. حذف مقدار تکراری، 55 را برمی‌گرداند. یکتایی OrderID به معنای یکتایی Freight نیست.

### مثال پیشرفته. دو مجموعهٔ فرزند برای یک سفارش

فرض کن یک سفارش سه قلم و دو پرداخت دارد. اگر هر دو جدول را مستقیم با OrderID به سفارش وصل کنیم، به ازای هر قلم دو پرداخت می‌بینیم و 6 سطر ساخته می‌شود. هر پرداخت سه بار و هر قلم دو بار در جمع‌ها اثر می‌گذارد.

```sql
WITH Items AS
(
    SELECT OrderID, SUM(Qty) AS Units
    FROM (VALUES (1, 2), (1, 3), (1, 4)) AS I(OrderID, Qty)
    GROUP BY OrderID
),
Payments AS
(
    SELECT OrderID, SUM(Amount) AS Paid
    FROM (VALUES (1, 50), (1, 70)) AS P(OrderID, Amount)
    GROUP BY OrderID
)
SELECT I.OrderID, I.Units, P.Paid
FROM Items AS I
JOIN Payments AS P ON P.OrderID = I.OrderID;
```

حاصل یک سفارش، 9 واحد و 120 واحد پول پرداخت‌شده است. اگر مستقیم به سطرهای خام وصل می‌شدیم، مجموع تعداد 18 و مجموع پرداخت 360 می‌شد. برای هر مجموعهٔ فرزند ابتدا واحد گزارش مشترک را پیدا کن و بعد آن را به مجموعهٔ دیگر وصل کن.

## ۱۹. OUTER JOIN و مفهوم سمت حفظ‌شده

گاهی نبود همتا بخشی از پاسخ است. مدیر فروش به مشتریان بدون سفارش نیاز دارد. تیم مالی می‌خواهد سفارش‌هایی را ببیند که شناسهٔ مشتری آن‌ها در فایل مرجع پیدا نمی‌شود. در این موارد باید مشخص کنیم کدام طرف اتصال حق دارد بدون همتا در خروجی باقی بماند.

### سه مرحلهٔ منطقی

با همان جدول‌های موقت بخش ۱۰ جلو می‌رویم.

1. همهٔ جفت‌های ممکن را در نظر بگیر. سه مشتری و چهار سفارش، 12 جفت می‌سازند.
2. شرط ON را بررسی کن. سه جفت معتبر داریم.
3. برای هر سطر بدون همتا در سمت حفظ‌شده، یک سطر اضافه کن. ستون‌های طرفی که همتا ندارد با NULL پر می‌شوند.

در نتیجهٔ این مرحله هیچ تغییری در جدول‌های اصلی رخ نمی‌دهد. NULLهای جدید فقط بخشی از خروجی پیوند هستند.

### LEFT OUTER JOIN

```sql
SELECT C.CustomerID AS CustomerKey, C.CustomerName,
       O.OrderID, O.CustomerID AS OrderCustomerKey, O.Amount
FROM #Customers09 AS C
LEFT OUTER JOIN #Orders09 AS O
    ON C.CustomerID = O.CustomerID
ORDER BY C.CustomerID, O.OrderID;
```

| شناسهٔ مشتری | نام | سفارش | شناسهٔ مشتری در سفارش | مبلغ |
|---:|---|---:|---:|---:|
| 1 | الهام | 101 | 1 | 100 |
| 1 | الهام | 102 | 1 | 250 |
| 2 | رضا | 103 | 2 | 90 |
| 3 | سارا | NULL | NULL | NULL |

تمام مشتریان حاضرند. سارا یک سطر دارد و ستون‌های سفارش او NULL هستند. الهام با دو سفارش دو سطر دارد. حفظ تمام مشتریان تضمین می‌کند هر مشتری دست‌کم یک سطر داشته باشد. سفارش 104 مشتری متناظر ندارد و در این گزارش دیده نمی‌شود.

### RIGHT OUTER JOIN

```sql
SELECT C.CustomerID AS CustomerKey, C.CustomerName,
       O.OrderID, O.CustomerID AS OrderCustomerKey, O.Amount
FROM #Customers09 AS C
RIGHT OUTER JOIN #Orders09 AS O
    ON C.CustomerID = O.CustomerID
ORDER BY O.OrderID;
```

سه جفت اول همان نتیجهٔ اتصال داخلی‌اند. سطر چهارم سفارش 104 با شناسهٔ مشتری 4 و مبلغ 300 است. نام و شناسهٔ سمت Customers برای این سطر NULL هستند. سارا در این گزارش وجود ندارد.

با جابه‌جایی دو منبع می‌توان همان خروجی را با LEFT JOIN ساخت. ترتیب ستون‌های SELECT را ثابت نگه دار تا شکل خروجی نیز حفظ شود.

```sql
SELECT C.CustomerID AS CustomerKey, C.CustomerName,
       O.OrderID, O.CustomerID AS OrderCustomerKey, O.Amount
FROM #Orders09 AS O
LEFT JOIN #Customers09 AS C
    ON C.CustomerID = O.CustomerID
ORDER BY O.OrderID;
```

### FULL OUTER JOIN

```sql
SELECT C.CustomerID AS CustomerKey, C.CustomerName,
       O.OrderID, O.CustomerID AS OrderCustomerKey, O.Amount
FROM #Customers09 AS C
FULL OUTER JOIN #Orders09 AS O
    ON C.CustomerID = O.CustomerID
ORDER BY COALESCE(C.CustomerID, O.CustomerID), O.OrderID;
```

| شناسهٔ مشتری | نام | سفارش | شناسهٔ مشتری در سفارش | مبلغ |
|---:|---|---:|---:|---:|
| 1 | الهام | 101 | 1 | 100 |
| 1 | الهام | 102 | 1 | 250 |
| 2 | رضا | 103 | 2 | 90 |
| 3 | سارا | NULL | NULL | NULL |
| NULL | NULL | 104 | 4 | 300 |

سه جفت معتبر و دو سطر بدون همتا داریم. در سطر سفارش 104 مقدار O.CustomerID همچنان 4 است چون از خود جدول سفارش آمده است. فقط ستون‌های سمت مشتری NULL می‌شوند.

کلمهٔ OUTER در هر سه شکل اختیاری است. LEFT JOIN، RIGHT JOIN و FULL JOIN همان معنای شکل کامل را دارند.

### مقایسهٔ خروجی‌ها

| نوع اتصال | جفت‌های معتبر | مشتری بدون سفارش | سفارش بدون مشتری | مجموع سطر |
|---|---:|---:|---:|---:|
| CROSS | همهٔ 12 ترکیب | در ترکیب‌ها حضور دارد | در ترکیب‌ها حضور دارد | 12 |
| INNER | 3 | 0 | 0 | 3 |
| LEFT | 3 | 1 | 0 | 4 |
| RIGHT | 3 | 0 | 1 | 4 |
| FULL | 3 | 1 | 1 | 5 |

در CROSS JOIN شرط تطبیق وجود ندارد. هیچ سطری برای نبود همتا با NULL تکمیل نمی‌شود. در LEFT و RIGHT تعداد خروجی برابر است اما محتوای سطر چهارم فرق دارد. شمارش سطر به‌تنهایی برای تأیید صحت اتصال کافی نیست.

## ۲۰. یافتن سطرهای بدون همتا

### مشتریانی که هیچ سفارشی ندارند

```sql
SELECT C.CustomerID, C.CompanyName, C.City
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON O.CustomerID = C.CustomerID
WHERE O.OrderID IS NULL
ORDER BY C.CustomerID;
```

مشتریان 22 و 57 برمی‌گردند. برای تشخیص نبود همتا از OrderID استفاده کرده‌ایم چون در جدول سفارش‌ها این ستون نمی‌تواند NULL باشد. اگر از ستونی استفاده کنیم که در رکورد واقعی هم امکان دارد NULL باشد، ممکن است یک سفارش موجود را به اشتباه بدون همتا تشخیص بدهیم.

این الگو را گاهی Anti Join می‌نامند. می‌توان همان سؤال را با NOT EXISTS هم بیان کرد.

```sql
SELECT C.CustomerID, C.CompanyName, C.City
FROM dbo.Customers AS C
WHERE NOT EXISTS
(
    SELECT 1
    FROM dbo.Orders AS O
    WHERE O.CustomerID = C.CustomerID
)
ORDER BY C.CustomerID;
```

برای هر مشتری بررسی می‌کنیم آیا دست‌کم یک سفارش با همان شناسه وجود دارد. اگر وجود نداشته باشد، مشتری برمی‌گردد. عدد 1 در SELECT داخلی برای این آزمون اهمیتی ندارد. وجود سطر مهم است.

در این مسئله، اگر زیرپرس‌وجوی NOT IN حاوی NULL باشد، ممکن است هیچ مشتری‌ای برنگردد. ستون CustomerID در Orders قابلیت پذیرش NULL دارد. به همین دلیل برای سؤال «هیچ سفارش متناظری وجود ندارد» استفاده از NOT EXISTS روشن است.

### سفارش‌های بدون مشتری معتبر

```sql
SELECT O.OrderID, O.CustomerID
FROM #Customers09 AS C
RIGHT JOIN #Orders09 AS O ON C.CustomerID = O.CustomerID
WHERE C.CustomerID IS NULL;
```

خروجی سفارش 104 است. اگر سفارش با شناسهٔ مشتری NULL نیز در ورودی داشته باشیم، آن سطر هم با هیچ مشتری تطبیق ندارد. برای تمایز شناسهٔ خالی از شناسهٔ نامعتبر، مقدار O.CustomerID را جدا بررسی می‌کنیم.

### فقط اختلاف دو منبع

```sql
SELECT COALESCE(C.CustomerID, O.CustomerID) AS CustomerKey,
       C.CustomerName, O.OrderID,
       CASE WHEN C.CustomerID IS NULL THEN N'سفارش بدون مشتری'
            ELSE N'مشتری بدون سفارش' END AS Issue
FROM #Customers09 AS C
FULL JOIN #Orders09 AS O ON C.CustomerID = O.CustomerID
WHERE C.CustomerID IS NULL OR O.OrderID IS NULL
ORDER BY CustomerKey;
```

دو سطر داریم. مشتری 3 بدون سفارش و سفارش 104 بدون مشتری. در این گزارش هدف بررسی خطاهای ورود داده است. برای مقایسهٔ دو فهرست کالا یا دو فایل صورتحساب نیز می‌توان از همین روش استفاده کرد.

### پیوند دو کلید NULL

```sql
SELECT A.RowID AS LeftID, B.RowID AS RightID,
       A.Code AS LeftCode, B.Code AS RightCode
FROM (VALUES (1, CAST(NULL AS int)), (2, 10)) AS A(RowID, Code)
FULL JOIN (VALUES (3, CAST(NULL AS int)), (4, 10)) AS B(RowID, Code)
    ON A.Code = B.Code;
```

سه سطر خواهیم داشت. کدهای 10 همتا هستند. دو کد NULL با هم برابر تشخیص داده نمی‌شوند و هرکدام به عنوان سطری بدون همتا باقی می‌مانند. اگر فقط دو ستون Code را نمایش بدهیم، دو سطر کاملاً یکسان با دو NULL می‌بینیم. شناسهٔ سطر نشان می‌دهد دو منبع مختلف داریم.

اگر قاعدهٔ کسب‌وکار عمداً کدهای نامعلوم را همتا بداند، شرط آن را صریح بنویس.

```sql
ON A.Code = B.Code OR (A.Code IS NULL AND B.Code IS NULL)
```

در مثال بالا تعداد خروجی به دو سطر می‌رسد. اگر دو طرف به‌ترتیب 10 و 20 کد خالی داشته باشند، این شرط 200 جفت برای کدهای خالی می‌سازد. قبل از چنین تصمیمی معنای NULL را بررسی کن.

## ۲۱. تفاوت حیاتی ON و WHERE در اتصال بیرونی

مدیر می‌گوید «تمام مشتریان را همراه با سفارش‌های حداقل 200 واحدی‌شان نشان بده». در دادهٔ کوچک تنها سفارش 102 از مشتریان موجود به حد نصاب می‌رسد.

### حالت اول. شرط در ON

```sql
SELECT C.CustomerID, C.CustomerName, O.OrderID, O.Amount
FROM #Customers09 AS C
LEFT JOIN #Orders09 AS O
    ON C.CustomerID = O.CustomerID
   AND O.Amount >= 200
ORDER BY C.CustomerID;
```

| مشتری | نام | سفارش | مبلغ |
|---:|---|---:|---:|
| 1 | الهام | 102 | 250 |
| 2 | رضا | NULL | NULL |
| 3 | سارا | NULL | NULL |

رضا سفارش 90 واحدی دارد اما برای این گزارش همتای واجد شرایط ندارد. در مرحلهٔ حفظ سمت چپ، هم رضا و هم سارا به خروجی اضافه می‌شوند.

### حالت دوم. شرط در WHERE

```sql
SELECT C.CustomerID, C.CustomerName, O.OrderID, O.Amount
FROM #Customers09 AS C
LEFT JOIN #Orders09 AS O ON C.CustomerID = O.CustomerID
WHERE O.Amount >= 200
ORDER BY C.CustomerID;
```

این بار فقط سفارش 102 برمی‌گردد. ابتدا سه سفارش معتبر و یک سطر برای سارا داریم. سپس شرط مبلغ روی خروجی اعمال می‌شود. سفارش 90 واحدی رضا حذف می‌شود و مقایسهٔ مبلغ NULL سارا با 200 هم UNKNOWN است.

اگر هدف این باشد که تنها مشتریان دارای سفارش واجد شرایط را نمایش بدهیم، همین خروجی مناسب است. در آن صورت استفاده از INNER JOIN هدف را مستقیم‌تر بیان می‌کند.

### آیا افزودن OR با NULL مشکل را حل می‌کند؟

```sql
SELECT C.CustomerID, O.OrderID, O.Amount
FROM #Customers09 AS C
LEFT JOIN #Orders09 AS O ON C.CustomerID = O.CustomerID
WHERE O.Amount >= 200 OR O.OrderID IS NULL;
```

الهام و سارا باقی می‌مانند. رضا حذف می‌شود چون یک سفارش دارد و در مرحلهٔ اتصال سطر NULL برایش ساخته نشده است. برای حفظ تمام مشتریان، شرط واجد شرایط بودن سفارش را در ON قرار بده.

### فیلتر روی سمت حفظ‌شده

```sql
SELECT C.CustomerID, O.OrderID
FROM #Customers09 AS C
LEFT JOIN #Orders09 AS O
    ON C.CustomerID = O.CustomerID
   AND C.CustomerID = 1;
```

این پرس‌وجو چهار سطر دارد. دو سفارش الهام به همراه یک سطر خالی برای رضا و یک سطر خالی برای سارا. شرط C.CustomerID = 1 در ON فقط روی یافتن همتا اثر دارد. اگر می‌خواهی تنها مشتری 1 در گزارش باشد، شرط را در WHERE بگذار.

### نمونهٔ واقعی. مشتریان و سفارش‌های سال 2015

```sql
SELECT C.CustomerID, C.CompanyName,
       COUNT(O.OrderID) AS Orders2015
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O
    ON C.CustomerID = O.CustomerID
   AND O.OrderDate >= '20150101'
   AND O.OrderDate < '20160101'
GROUP BY C.CustomerID, C.CompanyName
ORDER BY C.CustomerID;
```

هر 91 مشتری حضور دارند. مشتری 1 سه سفارش و مشتری 2 دو سفارش در این سال دارند. مشتریان 22 و 57 صفر می‌گیرند. برای یافتن کسانی که در همین سال سفارش ندارند، HAVING COUNT(O.OrderID) = 0 را پیش از ORDER BY اضافه کن.

مفهوم «سفارش ندارد» در این پرس‌وجو به بازهٔ زمانی وابسته است. مشتری ممکن است در سال‌های دیگر خرید داشته باشد. برای فهرست مشتریانی که در کل تاریخ هیچ سفارشی ندارند، شرط تاریخ را بردار.

## ۲۲. شمارش و جمع در LEFT JOIN

```sql
SELECT C.CustomerID, C.CustomerName,
       COUNT(*) AS JoinedRows,
       COUNT(O.OrderID) AS ActualOrders,
       SUM(O.Amount) AS RawTotal,
       COALESCE(SUM(O.Amount), 0) AS DisplayTotal
FROM #Customers09 AS C
LEFT JOIN #Orders09 AS O ON C.CustomerID = O.CustomerID
GROUP BY C.CustomerID, C.CustomerName
ORDER BY C.CustomerID;
```

| مشتری | سطر پیوند | تعداد سفارش | جمع خام | جمع نمایشی |
|---:|---:|---:|---:|---:|
| 1 | 2 | 2 | 350 | 350 |
| 2 | 1 | 1 | 90 | 90 |
| 3 | 1 | 0 | NULL | 0 |

COUNT ستاره سطرها را می‌شمارد و سطر تکمیل‌شده با NULL هم یک سطر است. COUNT روی کلید طرف سفارش فقط سفارش‌های موجود را می‌شمارد. در گروه مشتری 3 مقدار قابل جمعی نداریم و SUM برابر NULL است. برای گزارش درآمد مشتری بدون سفارش، صفر می‌تواند قرارداد مناسب نمایش باشد.

اگر مبلغ ثبت‌نشده هم مجاز باشد، صفر کردن SUM ممکن است دادهٔ ناقص را پنهان کند. می‌توان تعداد سفارش‌ها و تعداد مبلغ‌های ثبت‌شده را کنار هم گزارش کرد تا تفاوت مشخص باشد.

### تعداد سفارش همهٔ شهرها، حتی شهرهای بدون خرید

```sql
SELECT TOP (1) WITH TIES C.City,
       COUNT(O.OrderID) AS Num
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
GROUP BY C.City
ORDER BY Num;
```

حالا سنندج با صفر سفارش کمترین تعداد را دارد. مشتری 22 تنها مشتری این شهر است. مشتری 57 در زنجان سفارش ندارد، اما سایر مشتریان زنجان در مجموع 2 سفارش ثبت کرده‌اند. پس زنجان صفر نمی‌گیرد.

در اتصال داخلی کمترین تعداد متعلق به زنجان بود. تفاوت دو پاسخ از تعریف جامعهٔ گزارش می‌آید. در این پرس‌وجو تمام شهرهای موجود در Customers را بررسی کرده‌ایم. برای گزارش همهٔ شهرهای کشور، حتی شهرهایی که هیچ مشتری‌ای ندارند، باید جدول مرجع شهرها را مبنا قرار بدهیم.

### تعداد بازرسی هر پرونده

```sql
SELECT C.ID1, C.ID2, C.Family, COUNT(I.Serial) AS Inspections
FROM #Composite1 AS C
LEFT JOIN #Composite2 AS I
    ON I.ID1 = C.ID1 AND I.ID2 = C.ID2
GROUP BY C.ID1, C.ID2, C.Family
ORDER BY C.ID1, C.ID2;
```

نتیجه به ترتیب 4، 2، 2 و صفر است. با این گزارش می‌توان پرونده‌های فاقد بازرسی را با HAVING COUNT(I.Serial) = 0 پیدا کرد. شمارهٔ شعبه و پرونده در هر دو بخش اتصال و گروه‌بندی حضور دارند.

## ۲۳. زنجیرهٔ اتصال‌ها و حفظ سطرهای بدون همتا

این بار نام مشتری را کنار محصول خریداری‌شده می‌خواهیم و تأکید داریم حتی مشتری بدون سفارش هم نمایش داده شود.

```sql
SELECT C.CustomerID, O.OrderID, OD.ProductID
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
JOIN dbo.OrderDetails AS OD ON OD.OrderID = O.OrderID
WHERE C.CustomerID IN (1, 22, 57);
```

پس از LEFT JOIN مشتریان 22 و 57 با OrderID خالی در خروجی میانی حضور دارند. در مرحلهٔ بعد شرط برابری با OrderID اقلام برای آن‌ها برقرار نمی‌شود و اتصال داخلی هر دو را حذف می‌کند.

برای حفظ مشتریان در تمام مسیر، اتصال‌های بعدی را نیز متناسب با هدف انتخاب کن.

```sql
SELECT C.CustomerID, O.OrderID, OD.ProductID, P.ProductName
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
LEFT JOIN dbo.OrderDetails AS OD ON OD.OrderID = O.OrderID
LEFT JOIN dbo.Products AS P ON P.ProductID = OD.ProductID
WHERE C.CustomerID IN (1, 22, 57)
ORDER BY C.CustomerID, O.OrderID, OD.ProductID;
```

مشتری 1 به تعداد اقلامش سطر دارد. برای 22 و 57 هر کدام یک سطر با اطلاعات سفارش و محصول خالی داریم. اگر تنها به سفارش‌های دارای قلم نیاز داریم ولی مشتری بدون چنین سفارشی هم باید بماند، می‌توان ابتدا اتصال داخلی سفارش و قلم را در یک زیرپرس‌وجو انجام داد و سپس حاصل را به مشتریان با LEFT JOIN متصل کرد.

### مثال. مشتریان و محصولات یک دستهٔ خاص

```sql
WITH SelectedLines AS
(
    SELECT O.CustomerID, O.OrderID, OD.ProductID, OD.Qty
    FROM dbo.Orders AS O
    JOIN dbo.OrderDetails AS OD ON OD.OrderID = O.OrderID
    JOIN dbo.Products AS P ON P.ProductID = OD.ProductID
    WHERE P.CategoryID = 4
)
SELECT C.CustomerID,
       COUNT(DISTINCT L.OrderID) AS MatchingOrders,
       COALESCE(SUM(L.Qty), 0) AS MatchingUnits
FROM dbo.Customers AS C
LEFT JOIN SelectedLines AS L ON L.CustomerID = C.CustomerID
GROUP BY C.CustomerID
ORDER BY C.CustomerID;
```

در اینجا فقط اقلام دستهٔ 4 در مجموعهٔ میانی هستند. اگر سفارشی هم محصول دستهٔ 4 و هم محصول دستهٔ دیگر داشته باشد، سفارش یک بار شمرده می‌شود و تنها تعداد واحدهای دستهٔ 4 جمع می‌شود. هر 91 مشتری در گزارش حضور دارند.

برای پرسش متفاوت «تعداد کل واحدهای سفارش‌هایی که حداقل یک محصول از دستهٔ 4 داشته‌اند» ابتدا باید سفارش‌های واجد شرایط را با EXISTS انتخاب کنیم و سپس همهٔ اقلام آن سفارش‌ها را جمع بزنیم.

## ۲۴. پروژهٔ پایانی. گزارش مشتریان و جمع کل

اکنون سؤال اول جلسه را کامل حل می‌کنیم. تمام مشتریان، تعداد سفارش‌ها، تعداد واحد کالا و هزینهٔ حمل را می‌خواهیم. در انتها یک سطر جمع کل هم لازم است.

### طراحی پیش از نوشتن کوئری

1. جدول مرجع Customers است. مشتری بدون خرید نیز باید باقی بماند.
2. اقلام را به سطح سفارش می‌رسانیم تا هر هزینهٔ حمل فقط یک بار مشارکت کند.
3. سفارش را به مشتری وصل می‌کنیم و به ازای هر مشتری تجمیع انجام می‌دهیم.
4. گروه خالی را برای جمع کل اضافه می‌کنیم. شناسه و نام شرکت را با هم در یک سطح قرار می‌دهیم.
5. تعداد و مجموع‌ها را با دادهٔ منبع کنترل می‌کنیم.

```sql
WITH PerOrder AS
(
    SELECT OD.OrderID, SUM(OD.Qty) AS Units
    FROM dbo.OrderDetails AS OD
    GROUP BY OD.OrderID
)
SELECT C.CustomerID,
       CASE WHEN GROUPING(C.CustomerID) = 1 THEN N'جمع کل'
            ELSE C.CompanyName END AS CompanyLabel,
       GROUPING(C.CustomerID) AS IsTotal,
       COUNT(O.OrderID) AS NumOrders,
       COALESCE(SUM(D.Units), 0) AS TotalUnits,
       COALESCE(SUM(O.Freight), 0) AS TotalFreight
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON O.CustomerID = C.CustomerID
LEFT JOIN PerOrder AS D ON D.OrderID = O.OrderID
GROUP BY GROUPING SETS
(
    (C.CustomerID, C.CompanyName),
    ()
)
ORDER BY IsTotal, C.CustomerID;
```

این گزارش 92 سطر دارد. 91 مشتری و یک جمع کل. جمع کل 830 سفارش و 51317 واحد کالا است. برای مشتری 1 تعداد 6 و 174، برای مشتری 2 تعداد 4 و 63 و برای مشتریان 22 و 57 هر دو عدد صفر است.

اگر ROLLUP را با دو آرگومان مستقل CustomerID و CompanyName بنویسیم، یک سطح میانی با شناسه و بدون نام نیز به دست می‌آید. در این گزارش نام و شناسه متعلق به یک مشتری هستند و باید با هم ظاهر شوند. می‌توان همین دو سطح را با عبارت زیر نیز ساخت.

```sql
GROUP BY ROLLUP ((C.CustomerID, C.CompanyName))
```

پرانتز داخلی دو ستون را به‌عنوان یک واحد در سلسله‌مراتب نگه می‌دارد.

### کنترل مستقل گزارش

```sql
SELECT COUNT(*) AS OrdersCount, SUM(Freight) AS FreightTotal
FROM dbo.Orders;

SELECT COUNT(*) AS LinesCount, SUM(Qty) AS UnitsTotal
FROM dbo.OrderDetails;

SELECT COUNT(*) AS OrphanOrders
FROM dbo.Orders AS O
WHERE NOT EXISTS
(
    SELECT 1 FROM dbo.Customers AS C
    WHERE C.CustomerID = O.CustomerID
);
```

تعداد سفارش‌های بدون مشتری متناظر در دادهٔ اولیه صفر است. اگر در دادهٔ دیگری این تعداد مثبت باشد، جمع کل گزارش مشتریان می‌تواند از تعداد همهٔ سفارش‌ها کمتر باشد. برای کنترل درست، دامنهٔ دو گزارش را یکسان کن یا سفارش‌های بدون مشتری را در گزارشی جداگانه نشان بده.

### یک گزارش تکمیلی. پوشش کارمندان در هر ماه

برای دیدن ماه‌های بدون سفارش، ابتدا ترکیب‌های مورد انتظار را می‌سازیم. در این مثال فقط سه ماه اول سال 2015 را بررسی می‌کنیم.

```sql
WITH Months AS
(
    SELECT MonthStart
    FROM (VALUES
        (CONVERT(date, '20150101')),
        (CONVERT(date, '20150201')),
        (CONVERT(date, '20150301'))
    ) AS M(MonthStart)
)
SELECT E.EmployeeID, M.MonthStart,
       COUNT(O.OrderID) AS OrdersCount
FROM dbo.Employees AS E
CROSS JOIN Months AS M
LEFT JOIN dbo.Orders AS O
    ON O.EmployeeID = E.EmployeeID
   AND O.OrderDate >= M.MonthStart
   AND O.OrderDate < DATEADD(month, 1, M.MonthStart)
GROUP BY E.EmployeeID, M.MonthStart
ORDER BY E.EmployeeID, M.MonthStart;
```

ابتدا 9 کارمند و 3 ماه را با CROSS JOIN به 27 ترکیب تبدیل کردیم. بعد با LEFT JOIN سفارش‌های همان کارمند و همان ماه را پیدا کردیم. اگر یک ترکیب هیچ سفارشی نداشته باشد، همچنان یک سطر با تعداد صفر خواهیم داشت.

تاریخ پایان هر ماه را از ابتدای ماه بعد به دست می‌آوریم. این روش برای ماه‌های 28، 29، 30 و 31 روزه کار می‌کند و سفارش‌های آخرین روز با ساعت‌های مختلف را نیز پوشش می‌دهد.

## ۲۵. تمرین‌های تشریحی با پاسخ

برای هر تمرین قبل از اجرای SQL سه چیز را یادداشت کن. هر سطر چه چیزی را نشان می‌دهد؟ کدام سطرها باید حفظ شوند؟ تعداد خروجی را چطور می‌توان مستقل از کوئری کنترل کرد؟

### تمرین ۱. رمزگشایی شناسهٔ گروه

در گزارش سه‌ستونی کارمند، سال و ماه، شناسهٔ سطح 5 است. چه چیزی را گزارش می‌کند؟

**پاسخ.** عدد 5 در مبنای دو برابر 101 است. کارمند و ماه کنار گذاشته شده‌اند و سال باقی مانده است. در گزارش کامل سه سطر داریم. سال 2014 تعداد 152، سال 2015 تعداد 408 و سال 2016 تعداد 270 سفارش دارد.

### تمرین ۲. ترتیب آرگومان‌ها

اگر در همان گزارش، تابع را با ترتیب ماه، سال و کارمند بنویسیم، شناسهٔ سطح کارمند و سال چند خواهد بود؟

**پاسخ.** ماه حذف شده است و اکنون اولین آرگومان با وزن 4 است. بنابراین شناسهٔ جدید 4 است. تغییر ترتیب آرگومان تابع تعداد گروه‌ها را تغییر نمی‌دهد.

### تمرین ۳. حذف جمع کل

گزارش ماهانه و سالانهٔ هر کارمند را می‌خواهیم. جمع مستقل هر کارمند و جمع کل لازم نیست.

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear,
       MONTH(OrderDate) AS OrderMonth, COUNT(*) AS Num
FROM dbo.Orders
GROUP BY EmployeeID, ROLLUP (YEAR(OrderDate), MONTH(OrderDate))
HAVING GROUPING(YEAR(OrderDate)) = 0
ORDER BY EmployeeID, OrderYear, GROUPING(MONTH(OrderDate)), OrderMonth;
```

**پاسخ.** EmployeeID بیرون از ROLLUP قرار دارد و همواره حفظ می‌شود. ROLLUP روی دو کلید تاریخ، سطح بدون سال را هم می‌سازد. HAVING آن سطح را کنار می‌گذارد. در نتیجه 192 سطر ماهانه و 27 سطر سالانه، یعنی 219 سطر داریم. با GROUPING SETS می‌توان مستقیماً همین دو سطح را درخواست کرد.

### تمرین ۴. جمع سالانهٔ همهٔ کارمندان

از CUBE سه‌ستونی فقط جمع سالانهٔ کل شرکت را انتخاب کن.

```sql
SELECT YEAR(OrderDate) AS OrderYear, COUNT(*) AS Num
FROM dbo.Orders
GROUP BY CUBE (EmployeeID, YEAR(OrderDate), MONTH(OrderDate))
HAVING GROUPING_ID(EmployeeID, YEAR(OrderDate), MONTH(OrderDate)) = 5
ORDER BY OrderYear;
```

**پاسخ.** همان سه عدد تمرین ۱ به دست می‌آیند. برای کنترل، پرس‌وجو را با GROUP BY YEAR(OrderDate) ساده مقایسه کن.

### تمرین ۵. حسابرسی یک گزارش چندسطحی

چرا جمع Num در CUBE دو کارمند برابر 1752 است؟

**پاسخ.** 219 سفارش در هشت سطح مشارکت می‌کنند. برای گزارش تعداد کل از سطح 7 استفاده کن. اگر به همان گزارش فیلتر HAVING با حداقل تعداد سفارش اضافه شود، بعضی سطوح دیگر تمام 219 سفارش را پوشش نمی‌دهند.

### تمرین ۶. دو سطح با نام یکسان

برای هر مشتری و جمع کل، شناسه و نام را در یک گروه نگه دار. چرا ROLLUP روی دو ستون مستقل خروجی بیشتری دارد؟

**پاسخ.** با 91 مشتری، ROLLUP مستقل 91 سطر شناسه و نام، 91 سطر فقط شناسه و یک جمع کل تولید می‌کند. با پرانتز اضافی تنها 92 سطر داریم.

```sql
SELECT CustomerID, CompanyName, COUNT(*) AS Num
FROM dbo.Customers
GROUP BY ROLLUP ((CustomerID, CompanyName));
```

در این تمرین Num تعداد مشتریان هر گروه است. برای شمارش سفارش‌ها باید جدول سفارش را نیز وارد کنیم.

### تمرین ۷. انتخاب‌های ممکن در برابر فعالیت واقعی

چند زوج مشتری و کارمند ممکن است؟ چند زوج واقعاً سفارش ثبت کرده‌اند؟

```sql
SELECT COUNT(*) AS PossiblePairs
FROM dbo.Customers AS C
CROSS JOIN dbo.Employees AS E;

SELECT COUNT(*) AS ActualPairs
FROM
(
    SELECT CustomerID, EmployeeID
    FROM dbo.Orders
    GROUP BY CustomerID, EmployeeID
) AS Pairs;
```

**پاسخ.** 819 زوج ممکن و 464 زوج واقعی داریم. اختلاف 355 زوج است. در سفارش‌های واقعی هر زوج ممکن است چند بار ظاهر شود.

### تمرین ۸. فهرست زوج‌های بدون سفارش

```sql
SELECT C.CustomerID, E.EmployeeID
FROM dbo.Customers AS C
CROSS JOIN dbo.Employees AS E
WHERE NOT EXISTS
(
    SELECT 1
    FROM dbo.Orders AS O
    WHERE O.CustomerID = C.CustomerID
      AND O.EmployeeID = E.EmployeeID
)
ORDER BY C.CustomerID, E.EmployeeID;
```

**پاسخ.** 355 سطر. اگر شرط EmployeeID را حذف کنی، تنها مشتریان بدون هیچ سفارش باقی می‌مانند و هر کدام با 9 کارمند جفت می‌شوند. در نتیجه 18 سطر خواهی داشت.

### تمرین ۹. رفع ابهام نام ستون

چرا این پرس‌وجو خطا دارد؟

```sql
SELECT CustomerID, O.OrderID
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID;
```

**پاسخ.** CustomerID در هر دو منبع وجود دارد. حتی با شرط برابری، SQL Server به مرجع مشخص نیاز دارد. از C.CustomerID یا O.CustomerID استفاده کن. در اتصال داخلی این دو مقدار برابرند. در اتصال بیرونی ممکن است یکی از آن‌ها NULL باشد.

### تمرین ۱۰. تشخیص شرط اشتباه

یک گزارش تعداد سفارش همهٔ مشتریان را برابر 830 نشان می‌دهد. اولین موردی که باید بررسی کنی چیست؟

**پاسخ.** شرط اتصال را بررسی کن. اگر هر مشتری با تمام سفارش‌ها جفت شده باشد، هر گروه 830 سطر دارد. با نمایش C.CustomerID و O.CustomerID در کنار OrderID می‌توان تشخیص داد آیا سفارش به صاحب خودش وصل شده است.

### تمرین ۱۱. چند مشتری برای کارمند 1؟

```sql
SELECT COUNT(*) AS OrdersCount,
       COUNT(DISTINCT CustomerID) AS CustomersCount
FROM dbo.Orders
WHERE EmployeeID = 1;
```

**پاسخ.** 123 سفارش از 65 مشتری متفاوت. اگر اطلاعات مشتری یا کارمند در خروجی لازم نیست، برای این دو عدد نیازی به اتصال نداریم.

### تمرین ۱۲. پیدا کردن مشتریان پرخرید

مشتریان دارای بیشتر از 20 سفارش را همراه با نام شرکت نمایش بده.

```sql
SELECT C.CustomerID, C.CompanyName, COUNT(O.OrderID) AS Num
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON O.CustomerID = C.CustomerID
GROUP BY C.CustomerID, C.CompanyName
HAVING COUNT(O.OrderID) > 20
ORDER BY Num DESC;
```

**پاسخ.** مشتری 71 با 31 سفارش، مشتری 20 با 30 سفارش و مشتری 63 با 28 سفارش. برای گزارش فقط سال 2015، شرط تاریخ را در WHERE و پیش از GROUP BY قرار بده.

### تمرین ۱۳. دو محصول هم‌نام

اگر دو محصول سرشیر را با نام گروه‌بندی کنیم، آیا شمارش سفارش‌ها با جمع تعداد سفارش هر یک از دو شناسه همیشه برابر است؟

**پاسخ.** اگر یک سفارش هر دو محصول را داشته باشد در هر گروه شناسه یک بار شمرده می‌شود. در گروه نام باید تنها یک بار شمرده شود. برای شمارش سفارش‌های دارای هر نوع سرشیر، از COUNT(DISTINCT OD.OrderID) همراه با فیلتر نام استفاده کن.

### تمرین ۱۴. واحد فروش و تعداد سفارش

```sql
SELECT COUNT(*) AS Lines,
       COUNT(DISTINCT OrderID) AS OrdersCount,
       SUM(Qty) AS Units
FROM dbo.OrderDetails
WHERE ProductID = 60;
```

**پاسخ.** 51 قلم، 51 سفارش و 1577 واحد. محصول 60 در هر سفارش حداکثر یک بار به عنوان یک قلم ثبت شده است. برابری تعداد قلم و سفارش در این فیلتر به ساختار کلید جدول وابسته است.

### تمرین ۱۵. اتصال ترکیبی ناقص

اگر دو جدول پرونده و بازرسی را فقط با ID2 وصل کنیم، چند سطر داریم؟

**پاسخ.** برای شمارهٔ پروندهٔ 10 شش بازرسی و دو پرونده وجود دارد. برای شمارهٔ 20 دو بازرسی و دو پرونده وجود دارد. حاصل 12 به‌علاوهٔ 4 برابر 16 است. حذف ID1 باعث می‌شود بازرسی‌های یک شعبه به پرونده‌های شعبهٔ دیگر نسبت داده شوند.

### تمرین ۱۶. پرونده‌های بدون بازرسی

```sql
SELECT C.ID1, C.ID2, C.Family
FROM #Composite1 AS C
WHERE NOT EXISTS
(
    SELECT 1
    FROM #Composite2 AS I
    WHERE I.ID1 = C.ID1 AND I.ID2 = C.ID2
);
```

**پاسخ.** تنها پروندهٔ رضایی با کلید 2 و 20. اگر شرط ID1 را حذف کنی، بازرسی پروندهٔ 20 شعبهٔ 1 به اشتباه به عنوان همتا شناخته می‌شود.

### تمرین ۱۷. تعیین تعداد تیم‌ها

اگر دو کارمند جدید استخدام شوند، تعداد تیم‌های دونفرهٔ بدون ترتیب چقدر می‌شود؟

**پاسخ.** با 11 نفر، 11 ضرب در 10 تقسیم بر 2 برابر 55 است. نسبت به 36 تیم قبلی، 19 تیم جدید داریم. هر یک از دو نفر جدید با 9 نفر قبلی یک تیم می‌سازد و یک تیم هم بین خودشان شکل می‌گیرد.

### تمرین ۱۸. همکاران زیر نظر یک مدیر

```sql
SELECT A.mgrid AS ManagerID,
       A.EmployeeID AS FirstEmployee,
       B.EmployeeID AS SecondEmployee
FROM dbo.Employees AS A
JOIN dbo.Employees AS B
    ON A.mgrid = B.mgrid
   AND A.EmployeeID < B.EmployeeID
ORDER BY A.mgrid, A.EmployeeID, B.EmployeeID;
```

**پاسخ.** پنج زوج داریم. زیر نظر مدیر 2 یک زوج، زیر نظر مدیر 3 یک زوج و زیر نظر مدیر 5 سه زوج. شرط اول هم‌مدیری را بررسی می‌کند و شرط دوم زوج‌های خودی و معکوس را کنار می‌گذارد.

### تمرین ۱۹. مدیران بدون زیردست مستقیم

```sql
SELECT M.EmployeeID, M.FirstName, M.LastName
FROM dbo.Employees AS M
LEFT JOIN dbo.Employees AS E ON E.mgrid = M.EmployeeID
WHERE E.EmployeeID IS NULL
ORDER BY M.EmployeeID;
```

**پاسخ.** کارمندان 4، 6، 7، 8 و 9 هیچ زیردست مستقیمی ندارند. در این سؤال به دنبال سطرهایی هستیم که هیچ کارمند دیگری به آن‌ها به عنوان مدیر اشاره نکرده باشد.

### تمرین ۲۰. مرز بازه‌ها

برای بازه‌های بستهٔ 0 تا 100 و 100 تا 250، مبلغ 100 چند همتا دارد؟

**پاسخ.** دو همتا. برای تخصیص یکتا در این مثال، شرط اول را با کوچک‌تر از 100 و شرط دوم را با بزرگ‌تر یا مساوی 100 شروع کن. برای مبلغ 250 نیز باید تکلیف عضویت در ردهٔ بعدی مشخص باشد.

### تمرین ۲۱. شمارش سفارش در سطح قلم

مشتری 1 در اتصال Customers، Orders و OrderDetails چند سطر دارد؟ چند سفارش دارد؟

```sql
SELECT COUNT(*) AS Lines,
       COUNT(DISTINCT O.OrderID) AS OrdersCount,
       SUM(OD.Qty) AS Units
FROM dbo.Orders AS O
JOIN dbo.OrderDetails AS OD ON OD.OrderID = O.OrderID
WHERE O.CustomerID = 1;
```

**پاسخ.** 12 قلم، 6 سفارش و 174 واحد. در این تمرین چون تنها شناسهٔ مشتری را لازم داریم، Orders برای فیلتر کافی است.

### تمرین ۲۲. تعداد مشتریان بدون خرید در سال 2015

```sql
SELECT C.CustomerID, C.CompanyName
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O
    ON O.CustomerID = C.CustomerID
   AND O.OrderDate >= '20150101'
   AND O.OrderDate < '20160101'
WHERE O.OrderID IS NULL
ORDER BY C.CustomerID;
```

**پاسخ.** 5 مشتری در آن سال سفارش ندارند. 86 مشتری متفاوت در سال 2015 سفارش داشته‌اند. از این پنج نفر، دو مشتری در کل تاریخ داده‌ها هیچ سفارشی ندارند.

### تمرین ۲۳. تفاوت شمارش سطر و شمارش سفارش

```sql
SELECT COUNT(*) AS JoinedRows,
       COUNT(O.OrderID) AS OrderCount,
       COUNT(DISTINCT C.CustomerID) AS CustomerCount
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID;
```

**پاسخ.** 832 سطر پیوند، 830 سفارش و 91 مشتری. دو مشتری بدون سفارش هر کدام یک سطر به خروجی اضافه می‌کنند.

### تمرین ۲۴. مقایسهٔ دو فهرست

فهرست اول شناسه‌های 1، 2، 3 و فهرست دوم 2، 3، 4 را دارد. فقط اختلاف‌ها را پیدا کن.

```sql
SELECT COALESCE(A.ID, B.ID) AS ID,
       CASE WHEN A.ID IS NULL THEN N'فقط فهرست دوم'
            ELSE N'فقط فهرست اول' END AS SourceName
FROM (VALUES (1), (2), (3)) AS A(ID)
FULL JOIN (VALUES (2), (3), (4)) AS B(ID) ON A.ID = B.ID
WHERE A.ID IS NULL OR B.ID IS NULL
ORDER BY ID;
```

**پاسخ.** شناسهٔ 1 فقط در فهرست اول و شناسهٔ 4 فقط در فهرست دوم است. چون شناسه‌ها در دو فهرست یکتا و غیر NULL هستند، تشخیص نبود همتا با همین ستون کافی است.

### تمرین ۲۵. خطای شرط روی سمت راست

با دادهٔ کوچک بخش ۱۰، تمام مشتریان و تعداد سفارش‌های حداقل 200 واحدی را نمایش بده.

```sql
SELECT C.CustomerID, COUNT(O.OrderID) AS Num
FROM #Customers09 AS C
LEFT JOIN #Orders09 AS O
    ON C.CustomerID = O.CustomerID
   AND O.Amount >= 200
GROUP BY C.CustomerID
ORDER BY C.CustomerID;
```

**پاسخ.** برای مشتریان 1، 2 و 3 به ترتیب 1، صفر و صفر. مشتری 2 سفارش دارد اما مبلغ آن کافی نیست. با انتقال شرط مبلغ به WHERE فقط مشتری 1 باقی می‌ماند.

### تمرین ۲۶. مشتری بدون سفارش در یک زنجیرهٔ اتصال

چرا با وجود LEFT JOIN اول، مشتری 22 در گزارش محصول دیده نمی‌شود؟

**پاسخ.** اگر اتصال بعدی به OrderDetails از نوع داخلی باشد، OrderID خالی مشتری 22 با هیچ قلمی تطبیق نمی‌یابد. برای حفظ سطر، اتصال‌های بعدی را هم بیرونی کن یا ابتدا سفارش‌های دارای قلم را در یک مجموعهٔ مستقل بساز.

### تمرین ۲۷. جمع کل استان تهران

گزارش تعداد سفارش و تعداد واحد کالا را برای هر مشتری استان تهران و جمع کل بساز.

```sql
SELECT C.CustomerID, C.CompanyName,
       GROUPING(C.CustomerID) AS IsTotal,
       COUNT(DISTINCT O.OrderID) AS NumOrders,
       SUM(OD.Qty) AS Units
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON O.CustomerID = C.CustomerID
JOIN dbo.OrderDetails AS OD ON OD.OrderID = O.OrderID
WHERE C.State = N'تهران'
GROUP BY ROLLUP ((C.CustomerID, C.CompanyName))
ORDER BY IsTotal, C.CustomerID;
```

**پاسخ.** 13 سطر مشتری و یک جمع کل. سطر آخر 132 سفارش و 10053 واحد دارد. اگر به جای DISTINCT تعداد سطرهای پیوند را بشماری، در سطر آخر 364 قلم خواهی داشت.

### تمرین ۲۸. کنترل هزینهٔ حمل

چطور مطمئن می‌شوی گزارش پایانی هزینهٔ حمل را دوبار جمع نکرده است؟

**پاسخ.** ابتدا هزینهٔ حمل را مستقل از جدول سفارش حساب کن. سپس آن را با سطر IsTotal برابر 1 در پروژهٔ پایانی مقایسه کن. در دادهٔ اولیه هر دو عدد باید 64942.69 باشند. برای کنترل دقیق‌تر، گزارش را برای یک سفارش چندقلمی مثل 10643 هم آزمایش کن. هزینهٔ حمل آن باید 29.46 باشد.

## ۲۶. جمع‌بندی و کنترل یادگیری

پیش از رفتن به جلسهٔ بعد، تلاش کن این موارد را بدون نگاه کردن به پاسخ‌ها انجام بدهی.

- از روی ترتیب ستون‌های ROLLUP، همهٔ سطوح را با دست بنویس و توضیح بده چرا با تغییر ترتیب، جمع‌های میانی تغییر می‌کنند.
- از روی پرچم‌های GROUPING، شناسهٔ GROUPING_ID را بساز و مقدار NULL واقعی را از خلاصه تشخیص بده.
- برای CUBE سه‌ستونی هشت مجموعهٔ گروه‌بندی را بنویس و توضیح بده چرا تعداد خروجی لزوماً هشت سطر نیست.
- برای دو جدول کوچک، تعداد جفت‌های CROSS و INNER و سطرهای حفظ‌شدهٔ LEFT، RIGHT و FULL را پیش‌بینی کن.
- با استفاده از Alias مشخص کن هر ستون از کجا می‌آید و نقش هر منبع در اتصال چیست.
- برای کلید ترکیبی، تمام اجزای لازم را در ON بنویس و اثر حذف یک جزء را با شمارش همتاها نشان بده.
- با SELF JOIN مدیر مستقیم، زوج‌های جهت‌دار و تیم‌های بدون ترتیب را بساز.
- یک اتصال بازه‌ای بنویس و نقاط مرزی آن را آزمایش کن.
- برای حفظ مشتری بدون سفارش، شرط تاریخ را در جای مناسب قرار بده و تعداد سفارش را با کلید طرف سفارش بشمار.
- در گزارش چندجدولی، واحد هر سطر را در هر مرحله تعیین کن و هزینهٔ حمل را فقط یک بار برای هر سفارش جمع بزن.

اگر در گزارش عدد غیرمنتظره‌ای دیدی، ابتدا یک شناسهٔ مشخص را انتخاب کن. تمام کلیدهای دو طرف را نشان بده، سطرها را پیش از گروه‌بندی بشمار و سپس هر اتصال را جداگانه اضافه کن. سفارش 10643 برای چنین آزمایشی مناسب است چون سه قلم و یک هزینهٔ حمل دارد.

### پایان تمرین

جدول‌های موقت این جلسه با بسته شدن اتصال حذف می‌شوند. برای پاک کردن آن‌ها در همان پنجره می‌توانی دستور زیر را اجرا کنی.

```sql
DROP TABLE IF EXISTS #Composite2, #Composite1, #Orders09, #Customers09;
```

## منابع رسمی تکمیلی

- [ساختار GROUP BY، GROUPING SETS، ROLLUP و CUBE](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-group-by-transact-sql)
- [تشخیص ستون‌های خلاصه با GROUPING](https://learn.microsoft.com/en-us/sql/t-sql/functions/grouping-transact-sql)
- [نحوهٔ محاسبهٔ GROUPING_ID](https://learn.microsoft.com/en-us/sql/t-sql/functions/grouping-id-transact-sql)
- [ساختار FROM و انواع JOIN در T-SQL](https://learn.microsoft.com/en-us/sql/t-sql/queries/from-transact-sql)
- [اتصال‌های منطقی و روش‌های اجرای فیزیکی در SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins)
- [بررسی وجود سطر با EXISTS](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/exists-transact-sql)
