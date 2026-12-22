---
title: جلسهٔ پنجم · فیلتر داده، عملگرها، محاسبات و SELECT حرفه‌ای
---

# جلسهٔ پنجم · فیلتر داده، عملگرها، محاسبات و SELECT حرفه‌ای

<div class="lesson-intro">در این جلسه یاد می‌گیریم چگونه شرط یک پرس‌وجو را دقیق تعریف کنیم، از عملگرهای منطقی، مقایسه‌ای و مجموعه‌ای استفاده کنیم، محاسبات عددی صحیح انجام دهیم، اولویت عملگرها را درک کنیم و SELECT را به گونه‌ای بنویسیم که تنها اطلاعات لازم را با هزینهٔ منطقی دریافت کند.</div>

پیش‌نیاز این درس [مبانی Query Writing و TOP](session-04.md)، [انواع داده و ساخت جدول](session-03.md) و [معماری اجرای کوئری](session-02.md) است. در تمام مثال‌های واقعی از دیتابیس نمونهٔ مشترک دوره استفاده می‌کنیم.

## ۱. آماده‌سازی محیط و نقشهٔ جلسه

[دانلود اسکریپت دیتابیس آموزشی TrainingSalesDb.sql](../assets/downloads/sql/TrainingSalesDb.sql)

اگر دیتابیس را پیش‌تر ایجاد کرده‌ای، همان نمونه را نگه دار و دوباره فایل ایجاد را اجرا نکن. در غیر این صورت مطابق راهنمای جلسهٔ سوم، فایل را در SSMS باز کن، Query > SQLCMD Mode را فعال و کل اسکریپت را یک‌بار روی Instance آزمایشی اجرا کن. سپس Database فعال را بررسی کن.

```sql
USE TrainingSalesDb;
GO
SELECT DB_NAME() AS CurrentDatabase;
SELECT COUNT(*) AS OrderCount FROM dbo.Orders;
SELECT COUNT(*) AS OrderItemCount FROM dbo.OrderDetails;
```

| جدول | تعداد اولیه | معنی هر سطر |
|---|---:|---|
| dbo.Orders | 830 | یک سفارش |
| dbo.OrderDetails | 2155 | یک قلم سفارش |
| dbo.Customers | 91 | یک مشتری |
| dbo.Employees | 9 | یک کارمند |

نتایج عددی ذکرشده برای داده‌های اولیهٔ دیتابیس محاسبه شده‌اند و پس از تغییر داده ممکن است متفاوت شوند. در این درس علاوه بر کوئری‌های واقعی، از مجموعه‌های کوچک VALUES و جدول موقت برای آزمایش حالت‌های مرزی استفاده می‌کنیم.

```text
SQL Query
  FROM       -> Which rows are available?
  WHERE      -> Which rows satisfy the predicate?
  SELECT     -> What should each result row contain?
  Expression -> How should a value be calculated?
  ORDER BY   -> What output order is required?
```

به عنوان مثال در فروشگاه، پرسش «مبلغ نهایی سفارش‌های مشتری 71 بعد از تخفیف» نیازمند چند تصمیم است. آیا فقط قلم سفارش یا مجموع کل سفارش لازم است؟ تخفیف به شکل درصد کامل یا کسر نرخ ذخیره شده؟ مبلغ حمل شامل قیمت نهایی است؟ آیا مبلغ مالیات نیز لحاظ می‌شود؟ قبل از نوشتن SQL باید معنا و Grain نتیجه مشخص شود.

---

## ۲. WHERE، انتخاب سطرهای واجد شرایط

`WHERE` بخشی از دستور SELECT است که یک Search Condition یا Predicate دریافت می‌کند. در مدل منطقی اطلاعات پس از FROM و عملیات مربوط به JOIN وارد مرحلهٔ فیلتر می‌شوند. گزاره برای هر سطر قابل ارزیابی است و فقط سطرهایی که شرطشان TRUE باشد باقی می‌مانند.

گاهی دانشجویان Query را شبیه یک دستور if در C# تصور می‌کنند. تشبیه برای درک معنی شرط مفید است، اما SQL Server چگونگی انتخاب سطرها را بهینه می‌کند؛ موتور الزاماً یک حلقهٔ نوشته‌شدهٔ ما را سطر به سطر طی نمی‌کند. ممکن است با Index تنها محدودهٔ لازم را پیدا کند یا Scan و Filter مناسب را به کار ببرد.

```sql
SELECT OrderID, CustomerID
FROM dbo.Orders;
```

بدون WHERE برای هر سفارش یک سطر در خروجی داریم. اکنون شرط را اضافه کن.

```sql
SELECT OrderID, CustomerID
FROM dbo.Orders
WHERE CustomerID = 71;
```

**FROM** جدول سفارش‌ها را منبع می‌کند، **WHERE** سفارش مرتبط با مشتری 71 را نگه می‌دارد و **SELECT** دو ستون مشخص را برمی‌گرداند. خروجی اولیه 31 سطر است. SELECT داده را حذف یا تغییر نمی‌دهد؛ فقط Result Set مورد نیاز را تولید می‌کند.

| OrderID | CustomerID | نتیجهٔ CustomerID = 71 |
|---:|---:|---|
| 10248 | 85 | FALSE |
| 10324 | 71 | TRUE |
| 10393 | 71 | TRUE |
| 10398 | 71 | TRUE |
| 10440 | 71 | TRUE |

اگر ORDER BY مشخص نشده باشد، ترتیب این سطرها تضمین نشده است. برای مشاهدهٔ ترتیب یکتا با شناسهٔ سفارش چنین بنویس.

```sql
SELECT OrderID, CustomerID
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY OrderID;
```

### تفاوت WHERE و انتخاب ستون

فرض کن جدول Orders شامل OrderID، CustomerID، EmployeeID، OrderDate، ShipperID و Freight است. اگر SELECT OrderID بنویسی همهٔ سطرهای سفارش باقی می‌مانند، ولی تنها یک ستون در نتیجه نمایش داده می‌شود. اگر WHERE CustomerID=71 اضافه کنی، تعداد سطرها کاهش می‌یابد. به عملیات انتخاب ویژگی‌ها Projection و به فیلتر سطرها Selection می‌گوییم.

| Query | تعداد سطر | تعداد ستون |
|---|---:|---:|
| SELECT * FROM dbo.Orders | 830 | 6 |
| SELECT OrderID FROM dbo.Orders | 830 | 1 |
| SELECT * FROM dbo.Orders WHERE CustomerID=71 | 31 | 6 |
| SELECT OrderID FROM dbo.Orders WHERE CustomerID=71 | 31 | 1 |

بنابراین دو محور مستقل داریم، سطرهای لازم و ستون‌های لازم. در بخش SELECT * خواهیم دید که کاهش هر کدام می‌تواند روی هزینهٔ پردازش و انتقال داده اثر بگذارد.

### فیلتر بدون تغییر تعداد مورد انتظار

اگر شرط `WHERE 1 = 1` بنویسیم، گزاره برای تمام سطرها TRUE است و نتیجه مانند حالت بدون WHERE است. شرط `WHERE 1 = 0` برای همه FALSE است و Result Set خالی خواهد بود. این دو الگو گاهی در ساخت Query پویا یا شناخت شکل خروجی به کار می‌روند. در برنامهٔ واقعی، Query پویا باید با Parameterهای نوع‌دار و ساختار کنترل‌شده نوشته شود.

---

## ۳. منطق AND، OR و NOT

SQL برای ترکیب چند شرط از عملگرهای منطقی استفاده می‌کند. در منطق کلاسیک دو مقدار TRUE و FALSE داریم. جدول حقیقت نشان می‌دهد نتیجهٔ عبارت از دو ورودی چگونه به دست می‌آید.

| A | B | A AND B | A OR B | NOT A |
|---|---|---|---|---|
| FALSE | FALSE | FALSE | FALSE | TRUE |
| FALSE | TRUE | FALSE | TRUE | TRUE |
| TRUE | FALSE | FALSE | TRUE | FALSE |
| TRUE | TRUE | TRUE | TRUE | FALSE |

در C# عملگرهای `&&`، `||` و `!` به این مفاهیم نزدیک‌اند. در T-SQL از AND، OR و NOT استفاده می‌کنیم. اگر بخواهیم سفارش هم برای مشتری 71 باشد و هم توسط کارمند 1 ثبت شود، هر دو شرط لازم‌اند.

```sql
SELECT OrderID, CustomerID, EmployeeID
FROM dbo.Orders
WHERE CustomerID = 71 AND EmployeeID = 1;
```

در دادهٔ اولیه 6 سفارش این شرایط را دارند. اگر بخواهیم سفارش‌های مشتری 71 یا تمام سفارش‌های کارمند 1 را ببینیم، OR مناسب است. تعداد سطر خروجی معمولاً بیشتر است زیرا برقرار بودن فقط یکی از دو شرط نیز کافی است.

### مثال دقیق با دادهٔ فرضی

| OrderID | CustomerID | Freight | مشتری 71؟ | حمل بیش از 100؟ |
|---:|---:|---:|---|---|
| 1 | 71 | 150 | T | T |
| 2 | 71 | 50 | T | F |
| 3 | 85 | 200 | F | T |
| 4 | 85 | 40 | F | F |

`WHERE CustomerID = 71 AND Freight > 100` تنها سطر 1 را می‌دهد. نسخهٔ OR سطرهای 1، 2 و 3 را برمی‌گرداند. `WHERE NOT (CustomerID = 71 AND Freight > 100)` سطرهای 2، 3 و 4 را می‌دهد. اگر C# بلد هستی، می‌توانی برای این دادهٔ بدون NULL نتیجه را با یک جدول حقیقت معمولی محاسبه کنی.

### منطق سه‌ارزشی SQL و UNKNOWN

در SQL مقدار NULL به معنای نبود مقدار یا ناشناخته بودن آن است. نتیجهٔ مقایسهٔ یک مقدار با NULL معمولاً UNKNOWN است. این موضوع باعث می‌شود جدول حقیقت کامل‌تر از منطق دوتایی شود.

| A | B | A AND B | A OR B |
|---|---|---|---|
| TRUE | UNKNOWN | UNKNOWN | TRUE |
| FALSE | UNKNOWN | FALSE | UNKNOWN |
| UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN |

NOT روی UNKNOWN نیز UNKNOWN می‌دهد. WHERE فقط TRUE را عبور می‌دهد. در Query زیر از چهار رکورد فرضی استفاده می‌کنیم.

```sql
SELECT v.OrderID, v.CustomerID
FROM (VALUES (1,71), (2,85), (3,NULL), (4,99)) AS v(OrderID, CustomerID)
WHERE v.CustomerID <> 71;
```

خروجی سفارش‌های 2 و 4 است. سطر 3 با NULL، شرط نامساوی را TRUE نمی‌کند. اگر سفارش نامشخص هم باید در خروجی باشد:

```sql
SELECT v.OrderID, v.CustomerID
FROM (VALUES (1,71), (2,85), (3,NULL), (4,99)) AS v(OrderID, CustomerID)
WHERE v.CustomerID <> 71 OR v.CustomerID IS NULL;
```

اکنون سفارش‌های 2، 3 و 4 به دست می‌آیند. در ساختار dbo.Orders، CustomerID nullable است ولی دادهٔ اولیهٔ این دیتابیس 0 مشتری NULL در Orders دارد. ما عمداً با VALUES حالتی را شبیه‌سازی کردیم که بعدها ممکن است به دلیل وارد شدن سفارش مهمان یا دادهٔ نامشخص رخ دهد.

### NOT و قواعد De Morgan

در بسیاری از Queryها بازنویسی منطقی به خوانایی کمک می‌کند. برای کنترل معادل بودن شکل شرط می‌توان از قواعد De Morgan استفاده کرد.

```text
NOT (A AND B) = NOT A OR NOT B
NOT (A OR B)  = NOT A AND NOT B
```

این قواعد با منطق سه‌ارزشی استاندارد SQL نیز برقرارند. اگر می‌خواهیم سفارش‌هایی را که نه مشتری 71 هستند و نه کارمند 3 ثبت کرده مشاهده کنیم:

```sql
SELECT OrderID, CustomerID, EmployeeID
FROM dbo.Orders
WHERE NOT (CustomerID = 71 OR EmployeeID = 3);
```

معادل منطقی `WHERE CustomerID <> 71 AND EmployeeID <> 3` است. اگر CustomerID ممکن است NULL باشد و بخواهیم چنین سطرهایی را نیز حفظ کنیم باید تعریف دقیق دیگری با IS NULL بنویسیم. Negation به تنهایی UNKNOWN را به TRUE تبدیل نمی‌کند.

---

## ۴. عملگرهای مقایسه‌ای

عملگر مقایسه‌ای دو Expression سازگار را بررسی می‌کند. نتیجه به نوع داده، تبدیل‌های ضمنی، Collation برای متن و NULL وابسته است.

| عملگر | معنی | مثال | نتیجهٔ مورد انتظار |
|---|---|---|---|
| = | برابری | Freight = 100 | مقدار دقیق 100 |
| <> / != | نامساوی | EmployeeID <> 3 | کارمند به‌جز 3 |
| > | بزرگ‌تر | Freight > 100 | بیشتر از 100 بدون خود مرز |
| < | کوچک‌تر | Freight < 100 | کمتر از 100 بدون خود مرز |
| >= | بزرگ‌تر یا مساوی | Freight >= 100 | مقدار 100 نیز شامل می‌شود |
| <= | کوچک‌تر یا مساوی | Freight <= 100 | مقدار 100 نیز شامل می‌شود |
| !> | بزرگ‌تر نبودن | Freight !> 100 | معادل <= در مقایسهٔ معمول |
| !< | کوچک‌تر نبودن | Freight !< 100 | معادل >= در مقایسهٔ معمول |

برای کد جدید معمولاً از `<>`، `>=` و `<=` استفاده می‌کنیم تا خوانایی و تطابق با فرم شناخته‌شدهٔ SQL بهتر باشد. هنگام مقایسهٔ مقادیر NULL نتیجه می‌تواند UNKNOWN باشد، بنابراین «نامساوی» را با «تمام سطرها به‌جز یک مقدار» در حضور NULL یکسان فرض نکن.

### عملگرهای مقایسه‌ای روی قیمت، مقدار مرزی

```sql
SELECT v.ProductID, v.Price
FROM (VALUES (1,99.99),(2,100.00),(3,100.01),(4,NULL)) AS v(ProductID, Price)
WHERE v.Price > 100;
```

فقط کالا 3 نتیجه می‌شود. با `>= 100` کالاهای 2 و 3 برمی‌گردند. اگر هنوز قیمت کالا مشخص نیست، در شرایطی که گزارش کالاهای نامعتبر یا فاقد اطلاعات می‌خواهد، `Price IS NULL` شرط جداگانه‌ای خواهد بود.

### مقایسهٔ رشته‌ها

```sql
SELECT CustomerID, City
FROM dbo.Customers
WHERE City = N'تهران';
```

از N پیش از literal برای Unicode استفاده کرده‌ایم. در SQL Server قواعد مقایسهٔ متن از Collation تأثیر می‌گیرند. در Collationهای Case Insensitive ممکن است `Ali` و `ali` برابر باشند؛ در Case Sensitive متفاوت‌اند. مساوی بودن فارسی نیز به نویسهٔ واقعی مانند ی فارسی و ي عربی و قواعد Collation مربوط است. برای جست‌وجوی کاربر، کیفیت و نرمال‌سازی متن در هنگام ورود داده می‌تواند اهمیت داشته باشد.

`LIKE` برای Pattern Matching است و مساوی ساده به دنبال تطابق ارزش مشخص می‌گردد. اگر «نام شهر با ته شروع شود» بخواهیم، `LIKE N'ته%'` مناسب است؛ اگر دقیقاً تهران را بخواهیم، `= N'تهران'` روشن‌تر است. در جلسات و بخش‌های مربوط به جست‌وجوی الگو، Wildcardها را جداگانه بررسی کرده‌ایم.

### نوع داده و تبدیل ضمنی در مقایسه

```sql
SELECT OrderID FROM dbo.Orders WHERE OrderID = 10248;
SELECT OrderID FROM dbo.Orders WHERE OrderID = '10248';
```

هر دو در این مثال معمولاً یک نتیجه دارند، زیرا SQL Server رشتهٔ عددی را در مقایسه با int تبدیل می‌کند. نگارش نخست نوع مناسب شناسه را صریح بیان می‌کند. اگر `'ABC'` را برای مقایسه با int ارسال کنیم ممکن است تبدیل شکست بخورد. در جهت‌های خاص تبدیل ضمنی روی ستون می‌تواند از مسیر مناسب Index جلوگیری کند. در برنامهٔ C# نوع Parameter را مطابق ستون تعریف می‌کنیم تا معنی مقایسه و عملکرد موتور قابل پیش‌بینی‌تر باشد.

## ۵. مقایسهٔ تاریخ، تفاوت بزرگ‌تر و بزرگ‌تر یا مساوی

در اسکریپت اول، دو Query تاریخ سفارش‌ها را بعد از یک مرز بررسی می‌کنند.

```sql
SELECT OrderID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE OrderDate > '2016-01-05';
GO
SELECT OrderID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE OrderDate >= '2016-01-06';
GO
```

در دیتابیس آموزشی OrderDate از نوع datetime است. برای جلوگیری از ابهام قالب تحت LANGUAGE و DATEFORMAT، از literalهای بدون جداکنندهٔ `yyyyMMdd` استفاده می‌کنیم.

```sql
SELECT OrderID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE OrderDate > '20160105';

SELECT OrderID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE OrderDate >= '20160106';
```

در دادهٔ اولیه تمام OrderDateهای Orders در زمان نیمه‌شب ثبت شده‌اند؛ هر دو Query در حال حاضر 262 سطر می‌دهند. اما شرایط از نظر مدل datetime معادل عمومی نیستند. مقدار `'20160105'` به مرز 2016-01-05 00:00:00 تبدیل می‌شود. شرط `>` یعنی هر زمان پس از این لحظه، حتی پنج ثانیه بعد در همان روز.

| تاریخ سفارش | > 2016-01-05 00:00 | >= 2016-01-06 00:00 |
|---|---|---|
| 2016-01-04 23:59 | خیر | خیر |
| 2016-01-05 00:00 | خیر | خیر |
| 2016-01-05 10:00 | بله | خیر |
| 2016-01-05 23:59 | بله | خیر |
| 2016-01-06 00:00 | بله | بله |

برای دیدن این تفاوت مستقل از دادهٔ اصلی، مثال زیر را اجرا کن.

```sql
SELECT v.ID, v.CreatedAt,
       CASE WHEN v.CreatedAt > '20160105' THEN 1 ELSE 0 END AS AfterMidnight,
       CASE WHEN v.CreatedAt >= '20160106' THEN 1 ELSE 0 END AS AfterFullDay
FROM
(
    VALUES
    (1, CAST('2016-01-05T00:00:00' AS datetime2)),
    (2, CAST('2016-01-05T10:00:00' AS datetime2)),
    (3, CAST('2016-01-05T23:59:59.9999999' AS datetime2)),
    (4, CAST('2016-01-06T00:00:00' AS datetime2))
) AS v(ID, CreatedAt);
```

سطرهای 2 و 3 در AfterMidnight برابر 1 و AfterFullDay برابر 0 هستند. اگر ستون از نوع date باشد، هیچ ساعت مستقلی وجود ندارد؛ در آن حالت `> '20160105'` با `>= '20160106'` از نظر تاریخ‌های معتبر معادل است.

### بازهٔ تاریخ نیمه‌باز (Half-open interval)

برای پیدا کردن تمام سفارش‌های روز پنجم ژانویه شامل هر ساعت:

```sql
SELECT OrderID, OrderDate FROM dbo.Orders
WHERE OrderDate >= '20160105' AND OrderDate < '20160106';
```

این بازه شامل شروع روز و فاقد مرز شروع روز بعد است. برای یک ماه از شروع ماه تا قبل از شروع ماه بعد استفاده می‌کنیم. بیان پایان روز به شکل 23:59:59 ممکن است رکوردهای دارای بخش کسری ثانیه را جا بیندازد؛ نوشتن 23:59:59.999 نیز با گرد شدن datetime قدیمی ممکن است به تاریخ بعد منتقل شود. الگوی نیمه‌باز برای date، datetime و datetime2 با دقت‌های مختلف قابل استفاده است.

```sql
DECLARE @FromDate date = '20160101';
DECLARE @ToDateExclusive date = '20160201';

SELECT OrderID, OrderDate, CustomerID
FROM dbo.Orders
WHERE OrderDate >= @FromDate
  AND OrderDate < @ToDateExclusive;
```

اگر درخواست کاربر «از 1 فروردین تا پایان 10 فروردین» است، ابتدا تاریخ‌ها را به مقادیر واقعی تقویم سیستم تبدیل می‌کنیم و سپس حد بالای انحصاری روز بعد را تعیین می‌کنیم. ذخیره و فیلتر مبتنی بر UTC در زمان‌های واقعی نیز باید با منطقهٔ زمانی مورد انتظار گزارش هماهنگ باشد.

---

## ۶. IN و NOT IN، فیلتر با فهرست مشخص

IN برای آزمون عضویت یک مقدار در فهرستی از مقدارهای مشخص است. به جای چند شرط OR می‌توان مجموعه را خواناتر بیان کرد.

```sql
SELECT OrderID, OrderDate
FROM dbo.Orders
WHERE OrderID IN (10248,10253,10320)
ORDER BY OrderID;
```

| OrderID | OrderDate |
|---:|---|
| 10248 | 2014-07-04 |
| 10253 | 2014-07-10 |
| 10320 | 2014-10-03 |

Query معادل با چند مقایسهٔ OR:

```sql
SELECT OrderID, OrderDate FROM dbo.Orders
WHERE OrderID = 10248 OR OrderID = 10253 OR OrderID = 10320;
```

هر سطر باید حداقل یکی از مقادیر را دارا باشد. تکرار یک مقدار داخل فهرست مانند `IN (10248,10248,10320)` باعث تکرار سطر خروجی نمی‌شود، زیرا IN فقط یک Predicate برای همان سطر است.

### NOT IN

```sql
SELECT OrderID, OrderDate FROM dbo.Orders
WHERE OrderID NOT IN (10248,10253,10320);
```

به دلیل غیر NULL بودن OrderID و فهرست مشخص بدون NULL، 827 سطر (830 - 3) باقی می‌مانند. می‌توان منطق آن را چنین نوشت.

```sql
WHERE OrderID <> 10248 AND OrderID <> 10253 AND OrderID <> 10320
```

در این خط تنها Predicate را نشان داده‌ایم؛ برای اجرا باید در یک SELECT کامل باشد. استفاده از OR بین نامساوی‌ها اشتباه رایج است. برای OrderID=10248، شرط `OrderID <> 10253` برقرار است و در صورت OR همان سفارش ناخواسته وارد خروجی می‌شود.

### IN با یک مقدار

```sql
SELECT OrderID, OrderDate FROM dbo.Orders WHERE OrderID IN (10248);
SELECT OrderID, OrderDate FROM dbo.Orders WHERE OrderID = 10248;
```

هر دو یک سفارش را پیدا می‌کنند. `=` در حالتی که واقعاً یک مقدار داریم خواناتر است. Optimizer ممکن است این دو شکل را به Predicate معادل تبدیل کند؛ نمی‌توان نتیجه گرفت مساوی همیشه سریع‌تر از IN تک‌مقداری است. اگر فهرست از پارامترهای فیلتر می‌آید و تعداد اعضا متغیر است، روش ارسال امن و نوع‌دار فهرست را متناسب با Provider انتخاب می‌کنیم، مثلاً Table-Valued Parameter در SQL Server.

### وجود NULL در IN و NOT IN

| Id | IN (1,2,NULL) | NOT IN (1,2,NULL) |
|---:|---|---|
| 1 | TRUE | FALSE |
| 2 | TRUE | FALSE |
| 3 | UNKNOWN | UNKNOWN |
| NULL | UNKNOWN | UNKNOWN |

```sql
SELECT v.Id FROM (VALUES (1),(2),(3),(NULL)) AS v(Id)
WHERE v.Id NOT IN (1,2,NULL);
```

هیچ سطری برنمی‌گردد. علت این است که 1 و 2 با اعضای مشخص Match دارند، و وضعیت 3 به دلیل مقایسه با NULL نامعلوم می‌شود. بنابراین نه 1 و 2 و نه 3 از شرط NOT IN عبور نمی‌کنند. در فهرست ثابت، اگر NULL هیچ معنی عضوی ندارد آن را حذف می‌کنیم. اگر قصد نگه داشتن شناسه‌های نامشخص داریم، باید صریحاً `OR v.Id IS NULL` را اضافه کنیم. در Subqueryهایی که ممکن است خروجی NULL بدهند، NOT EXISTS با شرط تطبیق مناسب اغلب انتخاب مطمئن‌تری است؛ در جلسات Subquery دلیل را عمیق‌تر بررسی خواهیم کرد.

---

## ۷. BETWEEN و NOT BETWEEN، انتخاب محدوده

BETWEEN هر دو مرز را به صورت Inclusive (شامل خود مرز) در نظر می‌گیرد. در اسکریپت اول جلسه می‌خواهیم سفارش‌های ثبت‌شده توسط کارمندان 3 تا 7 را پیدا کنیم.

```sql
SELECT OrderID, EmployeeID
FROM dbo.Orders
WHERE EmployeeID BETWEEN 3 AND 7;
```

یعنی `EmployeeID >= 3 AND EmployeeID <= 7`. از آنجا که EmployeeID از نوع صحیح است، در این مثال می‌توانیم فهرست تک‌تک مقدارها را نیز بنویسیم.

```sql
SELECT OrderID, EmployeeID FROM dbo.Orders
WHERE EmployeeID IN (3,4,5,6,7);
```

هر دو Query در دادهٔ اولیه 464 سفارش را پیدا می‌کنند. اگر نوع ستون اعشاری باشد، BETWEEN بین 3 و 7 مقدار 3.5 را نیز می‌پذیرد ولی IN فقط مقدارهای فهرست را. در Queryهای دارای ده‌ها مقدار متوالی، BETWEEN خواناتر و بیان دقیق‌تر بازه است؛ اگر چند مقدار غیرمتوالی لازم است، IN معنای مناسب‌تری دارد.

### آزمون مرزی و تفاوت با NOT BETWEEN

```sql
SELECT v.N
FROM (VALUES (2.0),(3.0),(3.5),(7.0),(7.1),(NULL)) AS v(N)
WHERE v.N BETWEEN 3 AND 7;
```

خروجی 3.0، 3.5 و 7.0 است؛ مرزهای پایین و بالا داخل بازه‌اند. `NOT BETWEEN 3 AND 7` برای مقدارهای غیر NULL معادل `< 3 OR > 7` است و در نمونه 2.0 و 7.1 را پیدا می‌کند. NULL همچنان UNKNOWN است. اگر مرزها را برعکس بنویسیم، مثلاً BETWEEN 7 AND 3، SQL Server آن‌ها را مرتب نمی‌کند و برای مقادیر غیر NULL در بازهٔ عددی معمول نتیجه FALSE خواهد بود. در برنامه باید پیش از اجرای Query بازهٔ معتبر را مشخص کنیم.

### مثال بازهٔ نمره و قیمت

```sql
SELECT ProductID, ProductName, UnitPrice FROM dbo.Products
WHERE UnitPrice BETWEEN 10 AND 20;
```

این Query قیمت‌های 10 و 20 را نیز شامل می‌شود. اگر مسئله «ارزان‌تر از 20 و حداقل 10» باشد، از `UnitPrice >= 10 AND UnitPrice < 20` استفاده می‌کنیم.

برای بازهٔ زمانی نیز BETWEEN هر دو لحظهٔ مرز را شامل می‌کند. `BETWEEN '20160101' AND '20160131'` فقط تا ابتدای 31 ژانویه را در datetime پوشش می‌دهد. اگر کل ماه مورد نیاز است، الگوی تاریخ نیمه‌باز بخش قبل دقیق‌تر است. نوع داده و مفهوم مرز در انتخاب Predicate تعیین‌کننده‌اند.

---

## ۸. ترکیب WHERE با منطق کسب‌وکار؛ خطای تفاوت AND و OR

در دادهٔ نمونه سؤال این است که «سفارش‌های تاریخ مشخص به بعد که توسط کارمندان 1، 2 یا 3 ثبت شده‌اند» نمایش داده شوند. برای پاسخ، تاریخ و کارمند هم‌زمان باید برقرار باشند.

```sql
SELECT OrderID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE OrderDate >= '20160104'
  AND EmployeeID IN (1, 2, 3);
```

در دادهٔ اولیه 117 سطر نتیجه می‌شود. نمونهٔ دوم ورودی، شرط OR و تاریخ متفاوت را به کار می‌برد.

```sql
SELECT OrderID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE OrderDate >= '20160430'
   OR EmployeeID IN (1, 2, 3);
```

خروجی 355 سفارش است. در این مقایسه هم عملگر منطقی و هم مرز زمان تغییر کرده‌اند؛ برای فهم اثر خود عملگر باید هر دو Query را با یک تاریخ برابر مقایسه کنیم.

| شرط تاریخ | AND با گروه کارمند | OR با همان گروه کارمند |
|---|---:|---:|
| از 2016-01-04 | 117 | 494 |
| از 2016-04-30 | 9 | 355 |

اعداد از دادهٔ اولیه 830 سفارش محاسبه شده‌اند. در حالت OR، سفارش قدیمی هر کارمند عضو فهرست را هم می‌بینیم و سفارش جدید از کارمند خارج از فهرست نیز پذیرفته می‌شود. به همین دلیل اگر مدیر صراحتاً هر دو محدودیت را خواسته باشد، AND درست است.

### جزئیات یکی از نتایج واقعی

برای مرز 2016-04-30، سفارش 11060 متعلق به کارمند 2 با تاریخ 2016-04-30 است و در AND و OR می‌آید. سفارش 10251 با کارمند 3 و تاریخ 2014-07-08 در AND نمی‌آید اما در OR می‌آید. سفارش 11075 با کارمند 8 و تاریخ 2016-05-06 در OR پذیرفته می‌شود ولی در AND رد می‌شود.

| OrderID | EmployeeID | OrderDate | AND از 2016-04-30 | OR از 2016-04-30 |
|---:|---:|---|---|---|
| 11060 | 2 | 2016-04-30 | قبول | قبول |
| 10251 | 3 | 2014-07-08 | رد | قبول |
| 11075 | 8 | 2016-05-06 | رد | قبول |
| 10248 | 5 | 2014-07-04 | رد | رد |

این جدول حقیقت روی رکورد واقعی همان چیزی است که باید هنگام طراحی Predicate تمرین کنیم. چنین تغییر ساده‌ای در یک گزارش دسترسی، سفارش یا پرداخت می‌تواند شمارش اشتباه، افشای داده خارج از دامنهٔ مجاز یا محاسبهٔ مبلغ غلط ایجاد کند.

### مثال دامنهٔ دسترسی در Backend

فرض کن API باید فقط سفارش‌های متعلق به CustomerId جاری و در یکی از دو وضعیت فرضی Paid یا Shipped را نمایش دهد. اگر پراکندگی OR کنترل نشود، سفارش مشتری دیگری می‌تواند وارد نتیجه شود.

```sql
-- Illustrative query for a table containing Status:
-- WHERE CustomerID = @CurrentCustomerId
--   AND (Status = 'Paid' OR Status = 'Shipped')
```

بدون پرانتز، عبارت `CustomerID = @CurrentCustomerId AND Status='Paid' OR Status='Shipped'` به صورت `(CustomerID = ... AND Status='Paid') OR Status='Shipped'` تفسیر می‌شود. برای شرط «مشتری جاری و یکی از دو وضعیت»، پرانتز ضروری است. می‌توان آن را با `AND Status IN ('Paid','Shipped')` هم خواناتر کرد. ستون Status در dbo.Orders آموزشی وجود ندارد و مثال تنها برای شناخت خطر شرط‌های چندقسمتی در API است.

---

## ۹. WHERE و انتخاب Index؛ نقش SARGability

در جلسهٔ دوم آموختیم موتور SQL Server از Query Optimizer برای انتخاب روش اجرا استفاده می‌کند. گزارهٔ WHERE یکی از مهم‌ترین ورودی‌های این انتخاب است؛ اگر شرط را بتوان با ساختار یک Index جست‌وجو کرد، ممکن است نیاز به خواندن سطرها و صفحات کمتری باشد.

فرض کن جدول یک میلیون سفارش دارد و Index مناسب روی CustomerID موجود است. اگر مشتری 71 فقط 31 سفارش داشته باشد، خواندن تمام یک میلیون سفارش ممکن است هزینهٔ زیادی داشته باشد. موتور می‌تواند با جست‌وجوی محدودهٔ CustomerID=71 در ساختار مرتب Index، به رکوردهای مورد نظر برسد. اگر 900 هزار سفارش متعلق به همان مشتری باشد، Scan ممکن است هزینهٔ کمتری از Seek به همراه تعداد بسیار زیادی Lookup داشته باشد.

### آشنایی با SARGable

عبارتی که امکان استفادهٔ مؤثر از Index به عنوان Search Argument برای آن وجود داشته باشد، SARGable نامیده می‌شود. این موضوع با نوع، ساختار ایندکس، کلیدهای قبلی و انتخاب Optimizer نیز ارتباط دارد. گزارهٔ SARGable تضمین نمی‌کند حتماً Index Seek انتخاب شود، ولی فرصت جست‌وجوی مناسب را فراهم می‌کند.

```sql
-- A date predicate expressed as a range
SELECT OrderID, OrderDate
FROM Sales.Orders
WHERE OrderDate >= '20160101'
  AND OrderDate < '20170101';
```

در نسخهٔ Sales.Orders دیتابیس آموزشی، Indexهایی برای آموزش وجود دارد. اصطلاح «Seek» برای یافتن کلید یا بازهٔ مشخص در یک ساختار مرتب و «Scan» برای خواندن گستردهٔ ساختار به کار می‌رود. اگر به شکل زیر روی ستون تاریخ تابع اعمال کنیم:

```sql
SELECT OrderID, OrderDate
FROM Sales.Orders
WHERE YEAR(OrderDate) = 2016;
```

در دادهٔ اولیه هر دو کوئری 270 سفارش سال 2016 را پیدا می‌کنند. در شکل دوم، موتور معمولاً باید YEAR را برای تاریخ‌ها بررسی کند و استفادهٔ مستقیم از بازهٔ مرتب Index دشوارتر می‌شود، مگر Optimizer یا ساختار دیگری مانند Indexed Computed Column بتواند مسیر مناسبی فراهم کند. در شکل اول بازهٔ روی OrderDate مستقیماً بیان شده است.

### نمونه‌های دیگر

| شرط | نکتهٔ طراحی |
|---|---|
| `EmployeeID = 3` | مقایسهٔ مستقیم ستون با مقدار صحیح |
| `OrderID + 1 = 10249` | برای شناسه‌های معمول و بدون سرریز، بهتر است هدف OrderID = 10248 بیان شود |
| `YEAR(OrderDate) = 2016` | برای تاریخ معمول سال، بازهٔ نیمه‌باز روی خود ستون مناسب‌تر است |
| `City LIKE N'ته%'` | امکان استفادهٔ بازه‌ای از ابتدای کلید متنی، وابسته به Collation و Index |
| `City LIKE N'%ران'` | جست‌وجوی پسوند، معمولاً نیازمند بررسی گسترده‌تری است |
| `ISNULL(CustomerID,0)=71` | اگر فقط مشتری 71 لازم است، `CustomerID = 71` روشن‌تر است |

هر بازنویسی باید معنای NULL، Overflow، نوع و بازه را حفظ کند. برای مثال در `OrderID + 1` اگر عدد int نزدیک حد بالا باشد، عبارت اول ممکن است حتی دچار سرریز شود. به همین دلیل هم‌ارزی دقیق را با داده‌های مجاز و نیاز کسب‌وکار تعریف می‌کنیم.

### چرا Optimizer همیشه Index استفاده نمی‌کند؟

در جدول کوچک ممکن است Scan تنها چند صفحه را بخواند و سریع‌تر باشد. اگر شرط بخش بزرگی از داده را برگرداند، امکان دارد خواندن مرتب از جدول مناسب‌تر باشد. آمار قدیمی، نوع پارامتر، ترکیب چند Predicate، نیاز به ORDER BY، طرح Index و ستون‌های SELECT نیز روی تصمیم اثر دارند.

```sql
SELECT i.name AS IndexName, i.type_desc,
       c.name AS ColumnName, ic.key_ordinal, ic.is_included_column
FROM sys.indexes AS i
JOIN sys.index_columns AS ic
  ON i.object_id = ic.object_id AND i.index_id = ic.index_id
JOIN sys.columns AS c
  ON ic.object_id = c.object_id AND ic.column_id = c.column_id
WHERE i.object_id = OBJECT_ID(N'Sales.Orders')
ORDER BY i.name, ic.key_ordinal, ic.index_column_id;
```

با این Query می‌توان نقش ستون‌ها را در Indexهای موجود Sales.Orders دید. `key_ordinal` ترتیب ستون‌های کلیدی و `is_included_column` عضویت ستون به عنوان Included Column را مشخص می‌کند. وجود Index روی OrderDate در ساختار اولیهٔ Sales.Orders، موقعیت خوبی برای مشاهدهٔ Plan دو شکل شرط تاریخ است. در dbo.Orders ساختار Index متفاوت است، بنابراین برای آزمایشی که می‌خواهد تفاوت Index را ببیند باید منبع را دقیق انتخاب کنیم.

برای مشاهدهٔ نتیجه، Actual Execution Plan را با Ctrl+M در SSMS فعال کن و Queryهای بخش قبل را انتخابی اجرا کن. در Messages می‌توان آمار I/O را با این گزینه‌ها مشاهده کرد.

```sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT OrderID, OrderDate FROM Sales.Orders WHERE YEAR(OrderDate) = 2016;
SELECT OrderID, OrderDate FROM Sales.Orders
WHERE OrderDate >= '20160101' AND OrderDate < '20170101';

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

Logical Reads تعداد مراجعه به Pageها در Memory را نشان می‌دهد؛ آن را با تعداد Record یا تعداد درخواست فیزیکی دیسک یکی ندان. CPU Time زمان استفادهٔ CPU و Elapsed Time زمان سپری‌شدهٔ کلی است. در دادهٔ کوچک ممکن است فاصلهٔ کم یا حتی برنامهٔ اجرا مشابه باشد. نتیجه را روی محیط خود ثبت کن. [طراحی Index و Search Argument](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)

---

## ۱۰. Arithmetic Operators، عملگرهای حسابی

در بسیاری از گزارش‌ها فقط ستون ذخیره‌شده را نمی‌خواهیم. باید مبلغ خالص، درصد، میانگین، باقی‌مانده یا مقدار محاسبه‌شده را تولید کنیم. زبان SQL از Expressionهای حسابی در SELECT، WHERE، ORDER BY و قسمت‌های دیگر پشتیبانی می‌کند.

| عملگر | نام | نمونه | نتیجه |
|---|---|---|---:|
| + | Addition | 10 + 3 | 13 |
| - | Subtraction | 10 - 3 | 7 |
| * | Multiplication | 10 * 3 | 30 |
| / | Division | 10 / 3 | 3 (برای int) |
| % | Modulo | 10 % 3 | 1 |

```sql
SELECT 10 + 3 AS Addition,
       10 - 3 AS Subtraction,
       10 * 3 AS Multiplication,
       10 / 3 AS IntegerDivision,
       10 % 3 AS Remainder;
```

رشته‌ای از چند عملگر می‌تواند نتیجهٔ پیچیده‌تری بسازد. عملگر + برای اتصال برخی رشته‌ها هم مورد استفاده قرار می‌گیرد. SQL Server براساس انواع Operandها معنی عملگر را تعیین می‌کند. بنابراین `'10' + '3'` اتصال متن و `'103'` است، ولی `10 + '3'` به دلیل اولویت نوع int معمولاً رشتهٔ عددی را تبدیل و 13 تولید می‌کند. `'Hello' + 3` می‌تواند خطای تبدیل داشته باشد. برای اتصال دادهٔ متنی و عددی در نمایش گزارش، CONCAT یا CAST صریح نقش روشن‌تری دارند.

### تقسیم صحیح و اعشاری

یکی از رایج‌ترین اشکال‌ها در گزارش درصدی تقسیم دو عدد صحیح است.

```sql
SELECT 5 / 2 AS IntResult,
       5.0 / 2 AS DecimalResult,
       CAST(5 AS decimal(10,2)) / 2 AS ConvertedResult,
       CAST(5 / 2 AS decimal(10,2)) AS ConvertedTooLate;
```

| Expression | مقدار عددی |
|---|---:|
| 5 / 2 | 2 |
| 5.0 / 2 | 2.5 |
| CAST(5 AS decimal(10,2)) / 2 | 2.5 |
| CAST(5 / 2 AS decimal(10,2)) | 2.00 |

در حالت آخر تقسیم صحیح قبلاً نتیجه را 2 کرده و تبدیل بعدی فقط نوع و نمایش همان مقدار را عوض می‌کند. اگر مقدار کسری لازم است، پیش از تقسیم باید نوع مناسب ایجاد شود.

مثال: 7 واحد کالا از ظرفیت 20 واحد فروخته شده است.

```sql
SELECT 7 / 20 * 100 AS WrongPercent,
       7 * 100.0 / 20 AS CorrectPercent;
```

اولی 0 و دومی 35 درصد است. اگر در صورت استفاده از عملگر حسابی روی نوع int احتمال سرریز باشد، تبدیل به decimal یا bigint قبل از محاسبه لازم است.

### Modulo و کاربرد آن

`%` باقیماندهٔ تقسیم را تعیین می‌کند. برای عدد صحیح، شرط `Number % 2 = 0` عدد زوج را مشخص می‌کند. به‌عنوان مثال از Digit تعداد رقم‌های زوج را پیدا کنیم.

```sql
SELECT Num FROM dbo.Digit
WHERE Num % 2 = 0
ORDER BY Num;
```

با دادهٔ اولیه 0، 2، 4، 6 و 8 انتظار می‌رود. Modulo برای تقسیم موجودی به بسته‌های کامل هم استفاده می‌شود. اگر 53 کالا و ظرفیت بسته 10 باشد، `53 / 10` پنج بستهٔ کامل و `53 % 10` سه کالای باقی‌مانده را نشان می‌دهد. دربارهٔ مقادیر منفی باید رفتار باقیمانده را از مفهوم ریاضی «مدول همواره مثبت» متمایز کنیم؛ SQL Server برای عدد صحیح می‌تواند باقیماندهٔ منفی برگرداند.

### NULL در محاسبه

```sql
SELECT 100 + NULL AS NullAddition,
       100 * NULL AS NullMultiplication;
```

هر دو NULL می‌شوند. اگر مبلغ تخفیف یک سفارش نامعلوم باشد، مبلغ نهایی ممکن است نیز نامعلوم باشد. تبدیل NULL به صفر با COALESCE یا ISNULL فقط وقتی درست است که قاعدهٔ کسب‌وکار چنین معنایی را تعیین کند.

```sql
SELECT v.Amount, v.DiscountAmount,
       v.Amount - v.DiscountAmount AS NetAmount,
       v.Amount - COALESCE(v.DiscountAmount, 0) AS NetAssumingNoDiscount
FROM (VALUES (100,10),(100,NULL)) AS v(Amount, DiscountAmount);
```

در سطر اول مبلغ نهایی 90 است. در سطر دوم NetAmount برابر NULL و NetAssumingNoDiscount برابر 100 است. نام ستون خروجی دوم تصمیم فرضی ما را آشکار می‌کند. چنین تصمیمی را در گزارش مالی باید با تعریف واقعی داده هماهنگ کرد.

### تقسیم بر صفر و روش کنترل

```sql
-- Intentional error if executed:
-- SELECT 100 / 0;

SELECT v.SalesCount, v.TotalAmount,
       v.TotalAmount / NULLIF(v.SalesCount, 0) AS AverageAmount
FROM (VALUES (5,1000.00),(0,0.00)) AS v(SalesCount, TotalAmount);
```

NULLIF(a,b) اگر دو مقدار برابر باشند NULL و در غیر این صورت مقدار a را برمی‌گرداند. برای مورد صفر، حاصل تقسیم NULL می‌شود و بیانگر میانگین ناموجود است. اگر UI باید صفر یا متن مخصوص نمایش دهد، تصمیم را صریح تعریف کن. از آنجا که SQL Server می‌تواند Expressionها و Predicateها را بهینه یا بازنویسی کند، تکیه بر ترتیب ظاهری AND برای محافظت از یک تقسیم خطرناک مناسب نیست.

### سرریز و دقت نوع عددی

```sql
-- Intentional overflow of int if executed:
-- SELECT 2147483647 + 1;

SELECT CAST(2147483647 AS bigint) + 1 AS BigResult;
```

حد بالای int برابر 2147483647 است. تبدیل قبل از جمع، نتیجهٔ 2147483648 را در bigint قابل نمایش می‌کند. اگر ابتدا جمع با int صورت گیرد و بعد CAST کنیم، ممکن است پیش از تبدیل سرریز رخ دهد.

در decimal، Precision و Scale نتیجه از Operandها و قواعد SQL Server تأثیر می‌گیرند. مثلاً قیمت decimal(18,2) در ضرب با تعداد و ضریب تخفیف می‌تواند نوعی با Precision/Scale بزرگ‌تر ایجاد کند. برای نمایش نهایی یا ذخیرهٔ مبلغ در ستون دارای نوع محدود باید گرد کردن و ظرفیت بازه را کنترل کرد. Float برای اندازه‌گیری تقریبی مناسب است اما در صورتحساب اقتصادی دقیق، Decimal معمولاً مناسب‌تر است. انواع داده و قواعد Precision در جلسهٔ سوم توضیح داده شده‌اند.

---

## ۱۱. محاسبهٔ مبلغ سفارش و تخفیف، اسکریپت دوم جلسه

در جدول dbo.OrderDetails، هر سطر یک قلم از سفارش است و نوع‌های زیر را دارد.

| ستون | معنی | نوع در دیتابیس نمونه |
|---|---|---|
| OrderID | شناسه سفارش | int |
| ProductID | شناسه کالای همان سفارش | int |
| UnitPrice | قیمت یک واحد کالا در زمان سفارش | money |
| Qty | تعداد خرید | smallint |
| Discount | ضریب تخفیف | numeric(4,3) |

تخفیف در دادهٔ تمرین به شکل کسر نرخ یعنی 0.1 برای ده درصد نگهداری می‌شود. اسکریپت جلسه عبارت زیر را محاسبه می‌کند.

```sql
SELECT OrderID, ProductID, Qty, UnitPrice, Discount,
       Qty * UnitPrice * (1 - Discount) AS val
FROM dbo.OrderDetails;
```

ستون val مبلغ خالص بعد از تخفیف است؛ خود مبلغ تخفیف نیست. برای درک بهتر، همهٔ مراحل را در SELECT صریح نشان می‌دهیم.

```sql
SELECT OrderID, ProductID, Qty, UnitPrice, Discount,
       Qty * UnitPrice AS GrossAmount,
       Qty * UnitPrice * Discount AS DiscountAmount,
       Qty * UnitPrice * (1 - Discount) AS NetAmount
FROM dbo.OrderDetails;
```

### فرمول مرحله‌ای

فرض کن سه عدد کالا هر کدام 200 واحد پولی هستند و نرخ تخفیف 0.10 است.

```text
GrossAmount    = 3 * 200              = 600
DiscountAmount = 600 * 0.10           =  60
NetAmount      = 600 - 60             = 540
               = 600 * (1 - 0.10)    = 540
```

| Qty | UnitPrice | Discount | مبلغ اولیه | مبلغ تخفیف | مبلغ خالص |
|---:|---:|---:|---:|---:|---:|
| 3 | 200 | 0.10 | 600 | 60 | 540 |
| 5 | 50 | 0 | 250 | 0 | 250 |
| 2 | 100 | 0.25 | 200 | 50 | 150 |
| 1 | 100 | 1.00 | 100 | 100 | 0 |
| 10 | 25 | 0.125 | 250 | 31.25 | 218.75 |

در ردیف اول 10 درصد تخفیف داریم و 90 درصد مبلغ پرداخت می‌شود. در ردیف چهارم تخفیف کامل یک واحد قیمت را صفر کرده است. در یک سیستم واقعی، مجاز بودن تخفیف کامل یا قیمت صفر به قواعد کسب‌وکار وابسته است و با Constraint مناسب می‌توان دامنه را محافظت کرد.

### دادهٔ واقعی سفارش 10248

```sql
SELECT OrderID, ProductID, Qty, UnitPrice, Discount,
       Qty * UnitPrice AS GrossAmount,
       Qty * UnitPrice * Discount AS DiscountAmount,
       Qty * UnitPrice * (1 - Discount) AS NetAmount
FROM dbo.OrderDetails
WHERE OrderID = 10248
ORDER BY ProductID;
```

نمونهٔ یکی از قلم‌های سفارش 10248، کالای 11 با Qty=12 و UnitPrice=14.00 و Discount=0.000 است. مبلغ اولیه 168 و مبلغ خالص نیز 168 است. این مقدار از دادهٔ درج اولیهٔ دیتابیس گرفته شده است. برای جمع کل کالاهای همان سفارش، از SUM استفاده می‌کنیم:

```sql
SELECT OrderID,
       SUM(Qty * UnitPrice * (1 - Discount)) AS ItemsNetAmount
FROM dbo.OrderDetails
WHERE OrderID = 10248
GROUP BY OrderID;
```

در دادهٔ آغازین جمع مبلغ خالص کالاهای این سفارش 440.00 است. هزینهٔ حمل در Orders و نه OrderDetails ذخیره شده است؛ برای اضافه کردن آن به مجموع، باید Grain سطح سفارش را حفظ کنیم. اگر Freight را همراه هر قلم سفارش JOIN کنیم و مستقیم جمع بزنیم، هزینهٔ حمل ممکن است به تعداد اقلام تکرار شود. جزئیات تجمیع و JOIN در جلسات مربوط کامل بررسی خواهند شد.

### تخفیف 10 و تفاوت نمایش نرخ

اگر DiscountPct=10 به معنی ده درصد باشد، فرمول باید چنین باشد.

```sql
SELECT 600 * (1 - 10 / 100.0) AS NetAmount;
```

نتیجه 540 است. اگر `10 / 100` هر دو int باشند، نتیجه صفر و تخفیف اعمال نمی‌شود. اگر بدون تبدیل مقدار 10 را در `(1 - 10)` بگذاریم، ضریب منفی -9 حاصل خواهد شد. این خطاها نشان می‌دهند طراح داده باید واحد و دامنهٔ ستون‌های مالی را روشن کند. در برنامهٔ فروش معمولاً قید CHECK(Discount BETWEEN 0 AND 1) برای کسر نرخ مفهوم را مستند و کنترل می‌کند.

### دقت نهایی، گرد کردن و قراردادن Alias

نوع money در SQL Server چهار رقم اعشار ثابت دارد؛ مقدار numeric(4,3) تا سه رقم کسری نرخ را پوشش می‌دهد. برای ارائهٔ گزارش با دو رقم اعشار می‌توانیم پس از انتخاب سیاست مالی مناسب صریحاً نتیجه را تبدیل کنیم.

```sql
SELECT OrderID, ProductID,
       CAST(Qty * UnitPrice * (1 - Discount) AS decimal(18,2)) AS NetAmount
FROM dbo.OrderDetails;
```

این تبدیل برای نمایش مبلغ دو اعشاری مفید است. دربارهٔ اینکه ابتدا هر قلم گرد شود یا مجموع نهایی، قواعد کسب‌وکار و پرداخت باید تصمیم بگیرند. مثلاً سه قلم مبلغ 0.333 اگر هر کدام به دو رقم گرد شوند، مجموع 0.99 است؛ اگر ابتدا جمع شوند و سپس گرد شوند، حاصل 1.00 می‌شود. به همین علت فرمول، نوع و زمان گرد کردن باید توافق شده باشد.

---

## ۱۲. متغیر محلی (Variable) و عملگرهای Compound Assignment

در اسکریپت دوم علاوه بر محاسبات ستون‌ها، عملگرهای `+=` و خانوادهٔ آن‌ها معرفی شده‌اند. در T-SQL متغیر محلی با `@` آغاز می‌شود و معمولاً در Scope یک Batch یا Procedure معتبر است.

```sql
DECLARE @X AS int;
SET @X = 5;
SELECT @X += 8;
SELECT @X AS Result;
GO

DECLARE @X AS int;
SET @X = 5;
SELECT @X = @X + 8;
SELECT @X AS Result;
GO
```

هر دو Batch مقدار 13 را نمایش می‌دهند. خط DECLARE نوع را تعیین می‌کند؛ SET مقدار اولیه را 5 قرار می‌دهد. `SELECT @X += 8` مقدار جاری را با 8 جمع می‌کند و دوباره در @X ذخیره می‌کند. آن خط Result Set معمول داده‌ای نمایش نمی‌دهد و `SELECT @X AS Result` نتیجهٔ متغیر را خوانده و نمایش می‌دهد.

GO پایان یک Batch است و توسط ابزار SSMS یا sqlcmd پردازش می‌شود. به همین دلیل می‌توان نام متغیر @X را بعد از GO دوباره تعریف کرد. اگر هر دو DECLARE را بدون GO در همان Batch داشته باشیم، خطای تعریف تکراری متغیر رخ می‌دهد. در C# ارسال مستقیم GO با SqlCommand به موتور معتبر نیست؛ Batchها را جدا ارسال می‌کنیم.

### جدول عملگرهای ترکیبی

| عملگر | معادل معمول | اگر @X=10 و RHS=3 |
|---|---|---:|
| += | @X = @X + 3 | 13 |
| -= | @X = @X - 3 | 7 |
| *= | @X = @X * 3 | 30 |
| /= | @X = @X / 3 | 3 برای نوع int |
| %= | @X = @X % 3 | 1 |
| &= | @X = @X & 3 | 2 |
| ^= | @X = @X ^ 3 | 9 |
| \|= | @X = @X \| 3 | 11 |

عملگرهای سه ردیف آخر بیتی هستند و در بخش اولویت نیز دیده می‌شوند. '&' روی مقادیر صحیح، AND را بیت‌به‌بیت محاسبه می‌کند و با AND گزاره‌ای در WHERE تفاوت دارد.

```sql
DECLARE @X int = 10;
SET @X += 3;
SELECT @X AS AfterAdding;
SET @X *= 2;
SELECT @X AS AfterMultiplying;
SET @X -= 6;
SELECT @X AS AfterSubtracting;
```

خروجی‌ها به ترتیب 13، 26 و 20 هستند. هر خط از مقدار مرحلهٔ قبلی استفاده می‌کند. برای انتساب سادهٔ متغیر، استفاده از SET خواناتر است و در مستندات Microsoft نیز برای انتساب Variable توصیه شده است. SELECT زمانی مفید است که می‌خواهیم چند متغیر را از یک نتیجه تعیین کنیم، ولی رفتار چندسطره باید درست درک شود. [مرجع SELECT Variable](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/select-local-variable-transact-sql)

### متغیر NULL و انتساب از جدول

```sql
DECLARE @Result int;
SELECT @Result AS InitialValue;
SET @Result += 8;
SELECT @Result AS StillNull;
SET @Result = 5;
SET @Result += 8;
SELECT @Result AS FinalValue;
```

دو خروجی اول NULL و خروجی آخر 13 است. متغیر بدون مقداردهی اولیه NULL دارد و جمع NULL با 8 مقدار تولید نمی‌کند. بعد از مقداردهی صحیح نتیجه عوض می‌شود.

```sql
DECLARE @SelectedCustomer int = 71;
SELECT OrderID, CustomerID, OrderDate
FROM dbo.Orders
WHERE CustomerID = @SelectedCustomer;
```

متغیر محلی می‌تواند در Predicate استفاده شود. در برنامهٔ C# بهتر است Parameter مناسب `@CustomerId` را با SqlDbType.Int و مقدار معتبر ارسال کنیم؛ بر خلاف متغیر داده، نام Table یا Keyword را نمی‌توان صرفاً با Parameter در جای Identifier قرار داد. برای SQL دینامیک نیازمند طراحی جداگانه و ساخت امن نام‌ها هستیم.

### تفاوت SET و SELECT هنگام انتساب چندسطره

فرض کن از یک Query می‌خواهیم EmployeeID به متغیر دریافت شود.

```sql
DECLARE @EmpId int = -1;
SELECT @EmpId = EmployeeID
FROM dbo.Orders
WHERE CustomerID = 71;
SELECT @EmpId AS SelectedEmployee;
```

چون 31 سطر با مشتری 71 وجود دارد، SELECT می‌تواند متغیر را چند بار مقداردهی کند و مقدار نهایی تابع سطر نهایی بازگشتی در اجرای موتور است. این روش برای «آخرین کارمند» بدون تعریف ترتیب و محدودیت مناسب قابل اتکا نیست. شکل دقیق‌تر:

```sql
DECLARE @EmpId int;
SET @EmpId =
(
    SELECT TOP (1) EmployeeID
    FROM dbo.Orders
    WHERE CustomerID = 71
    ORDER BY OrderDate DESC, OrderID DESC
);
SELECT @EmpId AS LatestEmployee;
```

برای دادهٔ اولیه نتیجه 1 است (سفارش 11064). اگر هیچ سفارش واجد شرایط نباشد، Scalar Subquery در SET مقدار NULL می‌دهد. SELECT @EmpId = ... FROM ... در صورت دریافت صفر سطر مقدار قبلی متغیر را حفظ می‌کند. SET با Scalar Subquery دارای بیش از یک سطر نیز خطا می‌دهد. برای جمع‌زدن کل یک جدول، از SUM استفاده کن؛ نوشتن `SELECT @Total += Price FROM ...` به عنوان جایگزین Aggregate، به نحوهٔ اجرای چندسطره و بهینه‌سازی وابسته است و برای نتیجهٔ قابل اتکا مناسب نیست.

---

## ۱۳. اولویت اجرای عملگرها (Operator Precedence)

SQL Server از قواعد ثابتی برای تعیین نحوهٔ گروه‌بندی Expression استفاده می‌کند. ترتیب سطح بالاتر قبل از سطح پایین‌تر در تفسیر عبارت اعمال می‌شود. اگر قصد گروه‌بندی دیگری داریم از پرانتز استفاده می‌کنیم.

| سطح (1 بالاترین) | عملگرها |
|---:|---|
| 1 | `~` Bitwise NOT |
| 2 | `*`, `/`, `%` |
| 3 | `+`, `-` علامت و جمع/تفریق و اتصال، `&`, `^`, `\|` عملگرهای بیتی |
| 4 | `=`, `>`, `<`, `>=`, `<=`, `<>`, `!=`, `!>`, `!<` |
| 5 | NOT |
| 6 | AND |
| 7 | ALL، ANY، BETWEEN، IN، LIKE، OR، SOME |
| 8 | `=` وقتی در نقش Assignment است |

در SQL Server 2022 و نسخه‌های جدیدتر، عملگرهای Shift مانند `<<` و `>>` نیز در سطح عملگرهای بیتی مربوط قرار می‌گیرند. این جدول اولویت را برای معنای Expression بیان می‌کند. پرانتز اجازه می‌دهد یک Expression داخلی قبل از ترکیب با بیرونی تفسیر شود. علامت مساوی در `WHERE CustomerID = 71` مقایسه و در `SET @CustomerId = 71` انتساب است؛ در دو زمینه نقش متفاوتی دارد. [جدول Operator Precedence](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/operator-precedence-transact-sql)

### سه محاسبهٔ نمونه از اسکریپت سوم

```sql
SELECT 10 + 2 * 3 AS A;
SELECT 10 + (2 * 3) AS B;
SELECT (10 + 2) * 3 AS C;
```

| عبارت | محاسبهٔ دستی | نتیجه |
|---|---|---:|
| 10 + 2 * 3 | 10 + 6 | 16 |
| 10 + (2 * 3) | 10 + 6 | 16 |
| (10 + 2) * 3 | 12 * 3 | 36 |

در دو حالت اول ضرب اولویت دارد. در حالت سوم پرانتز جمع را به یک Expression واحد قبل از ضرب تبدیل می‌کند. اگر دو عملگر هم‌سطح باشند معمولاً از چپ به راست تفسیر می‌شوند.

```sql
SELECT 20 - 5 - 3 AS LeftToRight,
       20 - (5 - 3) AS WithParentheses,
       20 / 5 * 2 AS MultiplyDivide;
```

نتیجه‌ها 12، 18 و 8 است. پرانتز در عبارت دوم گروه‌بندی متفاوت ایجاد کرده است. در عبارت سوم تقسیم و ضرب هم‌سطح‌اند؛ ابتدا 20 / 5 و سپس 4 * 2.

### تفاوت اولویت معنایی و ترتیب حقیقی اجرای Query

Operator precedence تعیین می‌کند Predicate چگونه تفسیر شود، ولی موتور SQL مجاز است بسیاری از عملیات را برای یک Plan معادل بازنویسی کند. به همین دلیل حتی اگر شرط `Denominator <> 0 AND Numerator / Denominator > 2` بنویسیم، نباید به ترتیب بررسی سطرها برای جلوگیری قطعی از تقسیم بر صفر اعتماد کنیم. عبارت محفوظ مانند `Numerator / NULLIF(Denominator, 0) > 2` دامنهٔ عملیات را به‌صورت مشخص کنترل می‌کند. برای تبدیل متن به عدد نیز TRY_CONVERT می‌تواند راهکاری باشد که حالت تبدیل نامعتبر را NULL می‌کند.

---

## ۱۴. شرط‌های پیچیده، AND قبل از OR

سناریوی اسکریپت سوم جلسه: سفارش‌های مشتری 1 باید فقط از کارمندان 1، 3 یا 5 و سفارش‌های مشتری 85 باید فقط از کارمندان 2، 4 یا 6 انتخاب شوند. هدف این است که هر مشتری با فهرست مخصوص خودش تطبیق داده شود.

```sql
SELECT OrderID, CustomerID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE CustomerID = 1
  AND EmployeeID IN (1, 3, 5)
   OR CustomerID = 85
  AND EmployeeID IN (2, 4, 6);
```

به دلیل اولویت AND نسبت به OR، عبارت فوق معنای زیر را دارد. در نسخهٔ دوم با پرانتز دقیق، نوع گروه‌بندی را برای همکار مشخص می‌کنیم.

```sql
SELECT OrderID, CustomerID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE (CustomerID = 1 AND EmployeeID IN (1,3,5))
   OR (CustomerID = 85 AND EmployeeID IN (2,4,6));
```

هر دو Query در دادهٔ اولیه 6 سطر برمی‌گردانند. شکل سوم از نظر معنا متفاوت است.

```sql
SELECT OrderID, CustomerID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE (CustomerID = 1 OR CustomerID = 85)
  AND EmployeeID IN (1,3,5,2,4,6);
```

این Query عضویت CustomerID در {1,85} و EmployeeID در {1,2,3,4,5,6} را مستقلاً بررسی می‌کند و پیوند اختصاصی هر مشتری به گروه کارمندش از دست می‌رود. در دادهٔ اولیه 11 سطر به دست می‌آید.

### جدول حقیقت با داده‌های واقعی

| OrderID | CustomerID | EmployeeID | دو گروه مستقل (صحیح) | فهرست مشترک گسترده |
|---:|---:|---:|---|---|
| 10274 | 85 | 6 | قبول | قبول |
| 10295 | 85 | 2 | قبول | قبول |
| 10248 | 85 | 5 | رد | قبول |
| 10643 | 1 | 6 | رد | قبول |
| 10692 | 1 | 4 | رد | قبول |
| 10702 | 1 | 4 | رد | قبول |
| 10739 | 85 | 3 | رد | قبول |

پنج شناسهٔ 10248، 10643، 10692، 10702، 10739 فقط در Query گستردهٔ سوم نتیجه می‌شوند. این نمونه از دادهٔ واقعی به ما نشان می‌دهد تفاوت ظریف دسته‌بندی شرط تا چه اندازه می‌تواند خروجی را تغییر دهد.

### سناریوی دیگر: پرداخت نقدی و تخفیف

در فروشگاه فرضی، کاربر می‌خواهد سفارش‌های نقدی بالاتر از 1000 و سفارش‌های اعتباری بالاتر از 2000 را ببیند. اگر شرط را با `PaymentType IN ('Cash','Credit') AND Amount > 1000` جایگزین کنیم، سفارش اعتباری 1500 هم وارد گزارش می‌شود. شکل درست ارتباط نوع پرداخت و مرز مبلغ را حفظ می‌کند.

```sql
SELECT v.Id, v.PaymentType, v.Amount
FROM (VALUES (1,'Cash',1500),(2,'Credit',1500),(3,'Credit',2500),(4,'Cash',500))
     AS v(Id, PaymentType, Amount)
WHERE (v.PaymentType = 'Cash' AND v.Amount > 1000)
   OR (v.PaymentType = 'Credit' AND v.Amount > 2000);
```

سطرهای 1 و 3 پاسخ صحیح‌اند. این تکنیک را می‌توان برای انتخاب دانشجویان دارای شرایط متفاوت در دو رشته، انواع قراردادهای کارکنان یا فیلتر دسترسی API نیز استفاده کرد.

---

## ۱۵. SELECT، ساخت ستون‌های نتیجه

SELECT list تعیین می‌کند هر سطر Result Set چه مقادیری داشته باشد. می‌توان نام ستون‌ها، Literal، Expressionهای حسابی، Functionها، عبارت CASE و توابع تجمیعی مناسب را انتخاب کرد. در این درس چهار دستهٔ اصلی را می‌بینیم.

### انتخاب ستون‌های موجود

```sql
USE TrainingSalesDb;
GO
SELECT CustomerID, ShipperID, Freight
FROM dbo.Orders;
```

همان 830 سطر اولیه را دارد، ولی فقط سه ستون انتخاب شده است. برای انتخاب سریع ستون‌ها در SSMS می‌توان در Object Explorer پوشهٔ Columns یک جدول را به Query Editor کشید و سپس ستون‌های غیرضروری را برداشت. ترتیب ستون‌های SELECT list در خروجی نیز بر همان ترتیب نمایش اثر می‌گذارد. در Reportهای وابسته به قرارداد DTO یا API، نام و نوع ستون‌ها اهمیت دارند.

```sql
SELECT OrderID, OrderDate FROM dbo.Orders;
```

در این مثال تنها شناسه و تاریخ لازم‌اند. Columnهای جدول پشت صحنه تغییر نمی‌کنند. اگر برای فیلتر از EmployeeID استفاده کنیم لازم نیست آن را حتماً در نتیجه نمایش دهیم.

```sql
SELECT OrderID, OrderDate
FROM dbo.Orders
WHERE EmployeeID = 3;
```

ستون WHERE باید از منبع معتبر قابل دسترسی باشد، ولی حضور در SELECT list شرط نیست. به همین ترتیب ORDER BY در SELECT معمولی می‌تواند از ستونی در منبع استفاده کند که نمایش داده نشده، با در نظر گرفتن محدودیت DISTINCT و عملیات مجموعه‌ای که در جلسهٔ چهارم دیدیم.

### SELECT بدون FROM؛ literal و Expression

```sql
SELECT N'علی';
SELECT 1, 5*4, 'Test', N'علی';
```

SQL Server اجازه می‌دهد ثابت‌ها و محاسبات را بدون Table انتخاب کنیم. دستور دوم یک سطر با چهار مقدار 1، 20، Test و علی برمی‌گرداند. اگر برای Expressionها نام انتخاب نکنیم، SSMS ممکن است (No column name) نمایش دهد.

```sql
SELECT 1 AS Number,
       5 * 4 AS ProductValue,
       'Test' AS Code,
       N'علی' AS StudentName;
```

این Query به دلیل نداشتن FROM از یک جدول خاص رکورد واقعی نمی‌خواند. حتی Functionهای بدون آرگومان مانند `GETDATE()` را می‌توان بدون FROM انتخاب کرد. چنین کاربردی برای آزمون Expression و درک نوع داده مفید است.

### Functionهای Scalar و Column محاسباتی خروجی

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders;
```

YEAR(OrderDate) یک Function Scalar است که برای تاریخ یک سطر عدد سال را تولید می‌کند. در دادهٔ آغازین، 830 سطر داریم و سال‌های موجود 2014، 2015 و 2016 هستند. اگر تنها فهرست سال‌ها را بخواهیم DISTINCT مناسب است.

```sql
SELECT DISTINCT YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
ORDER BY OrderYear;
```

خروجی سه سال فوق است. اگر هدف تعداد سفارش در هر سال باشد باید GROUP BY و COUNT داشته باشیم. استفاده از YEAR در SELECT معنی متفاوتی نسبت به استفاده از YEAR در Predicate فیلتر دارد. Function در خروجی روی مقادیر منتخب محاسبه می‌شود؛ با این حال جزئیات واقعی محاسبات تحت Plan می‌تواند تغییر کند.

### سه شکل Alias ستون

اسکریپت چهارم سه روش برای تعریف نام خروجی معرفی می‌کند.

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear FROM dbo.Orders;
GO
SELECT EmployeeID, OrderYear = YEAR(OrderDate) FROM dbo.Orders;
GO
SELECT EmployeeID, YEAR(OrderDate) OrderYear FROM dbo.Orders;
GO
```

هر سه یک Result Set با EmployeeID و OrderYear دارند. AS خواناتر است و مشخص می‌کند پس از Expression نام خروجی آمده است. روش دوم فرم Assignment-style Alias است ولی متغیری را تغییر نمی‌دهد؛ برخلاف `SELECT @X = ...` که به متغیر مقدار می‌دهد. روش سوم در صورت فراموش شدن comma می‌تواند خواندن را مبهم کند.

```sql
SELECT OrderID OrderDate FROM dbo.Orders;
```

این دستور از نظر Syntax معتبر است اما فقط یک ستون خروجی دارد که مقدار OrderID با نام OrderDate نمایش داده می‌شود. اگر قصد انتخاب دو ستون را داشته باشیم باید comma بنویسیم.

برای نام‌های فارسی یا دارای فاصله می‌توان از براکت استفاده کرد.

```sql
SELECT OrderID AS [شناسه سفارش], Freight AS [هزینه حمل]
FROM dbo.Orders;
```

Alias نام واقعی ستون را تغییر نمی‌دهد. برای مصرف برنامه‌ای و DTO، نام پایدار انگلیسی معمولاً مناسب است و برای گزارش انسانی می‌توان Label فارسی اختصاص داد. تکراری بودن نام Aliasهای یک Result Set نیز ممکن است باعث سردرگمی مصرف‌کننده یا Mapping اشتباه شود؛ نام‌های خروجی را با نیاز مشخص انتخاب کن.

### Alias در ORDER BY و WHERE

```sql
SELECT OrderID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
ORDER BY OrderYear DESC, OrderID DESC;
```

استفاده از Alias در ORDER BY معتبر است، زیرا در ترتیب منطقی SELECT پیش از ORDER BY قرار دارد. شکل زیر با فرض نبود ستون اصلی OrderYear در جدول خطا می‌دهد.

```sql
-- Intentional name-resolution error:
-- SELECT OrderID, YEAR(OrderDate) AS OrderYear
-- FROM dbo.Orders
-- WHERE OrderYear = 2016;
```

Predicate WHERE قبل از تعریف Alias خروجی پردازش منطقی می‌شود. برای انتخاب سفارش‌های سال 2016 با معنی مناسب تاریخ، از همان بازهٔ Date استفاده می‌کنیم.

```sql
SELECT OrderID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE OrderDate >= '20160101' AND OrderDate < '20170101'
ORDER BY OrderYear DESC, OrderID DESC;
```

در مسائل دیگر می‌توان Expression را در CTE یا Derived Table تعریف کرد و در Query بیرونی از نام آن استفاده کرد. این روش به معنی تضمین materialization نتیجهٔ میانی نیست؛ برای جدا کردن Scope نام‌گذاری و خوانایی مفید است.

### عبارت‌های خاص، CASE و توابع تجمیعی

SELECT می‌تواند یک عبارت شرطی به عنوان ستون نتیجه تولید کند.

```sql
SELECT OrderID, Freight,
       CASE WHEN Freight >= 100 THEN N'حمل سنگین'
            WHEN Freight >= 50  THEN N'حمل متوسط'
            ELSE N'حمل عادی' END AS FreightCategory
FROM dbo.Orders;
```

CASE وضعیت محاسبه‌شده را در خروجی نمایش می‌دهد و نام Category را به دادهٔ ذخیره‌شده اضافه نمی‌کند. ترتیب WHEN معنا دارد؛ ابتدا Freight >=100 بررسی می‌شود و در غیر این صورت شرط >=50. مرزها صرفاً برای مثال آموزشی انتخاب شده‌اند. اگر Freight nullable باشد، باید تصمیم بگیریم آیا NULL دستهٔ نامعلوم جداگانه دارد. در دیتابیس نمونه Freight NOT NULL است.

توابع SUM، COUNT، AVG، MIN و MAX نیز در SELECT به کار می‌روند و می‌توانند نتیجه را از سطح سطر به سطح مجموعه یا گروه تغییر دهند.

```sql
SELECT COUNT(*) AS OrderCount,
       MIN(OrderDate) AS FirstOrderDate,
       MAX(OrderDate) AS LastOrderDate,
       SUM(Freight) AS TotalFreight,
       AVG(Freight) AS AverageFreight
FROM dbo.Orders
WHERE CustomerID = 71;
```

این Query برای کل سفارش‌های مشتری 71 یک سطر خلاصه برمی‌گرداند. OrderCount برابر 31، FirstOrderDate برابر 2014-10-08 و LastOrderDate برابر 2016-05-01 است. اگر CustomerID نیز در SELECT باشد و گروه‌بندی نداشته باشیم، موتور در Query تجمیعی معمول خطای نیاز به GROUP BY می‌دهد. برای گزارش به ازای هر مشتری، `GROUP BY CustomerID` لازم می‌شود. جزئیات Aggregates و گروه‌بندی در جلسات مخصوص خودشان بررسی خواهد شد.

---

## ۱۶. ترتیب منطقی اجرای SELECT و تفاوت آن با نوشتن دستور

در اسکریپت چهارم ترتیب منطقی FROM، WHERE، GROUP BY، HAVING، SELECT (Expression و DISTINCT)، ORDER BY و TOP / OFFSET-FETCH مرور شده است. برای یک Query block این موارد مدل آموزشی معتبر هستند. اگر JOIN و ON نیز وجود داشته باشند، در ترتیب منطقی قبل از WHERE و طبق جزئیات Join پردازش می‌شوند.

| مرحلهٔ منطقی | بند | نقش |
|---:|---|---|
| 1 | FROM | تعیین منابع |
| 2 | WHERE | اعمال شرط روی سطرهای اولیه |
| 3 | GROUP BY | تشکیل گروه‌ها |
| 4 | HAVING | فیلتر گروه‌ها |
| 5 | SELECT | محاسبه Expressionها و ایجاد خروجی |
| پس از SELECT | DISTINCT | حذف سطرهای تکراری بر اساس ستون‌های نتیجه |
| 6 | ORDER BY | تعریف ترتیب خروجی |
| 7 | TOP یا OFFSET/FETCH | محدود کردن سطرهای خروجی در شکل مربوط |

در Syntax واقعی TOP نزدیک ابتدای SELECT و OFFSET/FETCH بخشی از ORDER BY است. این محدودیت‌ها به طور معمول در یک Scope با هم ترکیب نمی‌شوند. Query Optimizer می‌تواند ترتیب فیزیکی متفاوتی برای تولید همان نتیجه بسازد؛ مثلا Predicate را به اپراتور خواندن نزدیک کند یا Top با Index مرتب زودتر اعمال شود.

### نمونهٔ کامل با گزارش دو کارمند پرکار

می‌خواهیم برای مشتری 71 دو کارمندی را پیدا کنیم که بیشترین سفارش را ثبت کرده‌اند، به شرط اینکه دست‌کم 3 سفارش داشته باشند. برای جلوگیری از ابهام در امتیاز برابر، شناسهٔ کارمند را معیار دوم قرار می‌دهیم.

```sql
SELECT TOP (2) EmployeeID, COUNT(*) AS OrderCount
FROM dbo.Orders
WHERE CustomerID = 71
GROUP BY EmployeeID
HAVING COUNT(*) >= 3
ORDER BY OrderCount DESC, EmployeeID ASC;
```

| مرحله | دادهٔ میانی مورد انتظار |
|---|---|
| FROM | 830 سفارش |
| WHERE | 31 سفارش مشتری 71 |
| GROUP BY | 9 گروه کارمند |
| HAVING | 7 گروه با حداقل 3 سفارش |
| SELECT | EmployeeID و OrderCount |
| ORDER BY | ابتدا تعداد بیشتر و سپس ID کوچک‌تر |
| TOP | دو سطر |

خروجی شامل EmployeeID=1 با 6 سفارش و EmployeeID=2 با 4 سفارش است. کارمندان 2، 4، 6 و 8 هر کدام 4 سفارش دارند، بنابراین معیار دوم مشخص می‌کند کدام در مرز دو سطر قرار گیرد. اگر هدف کسب‌وکار همهٔ کارمندان دارای تعداد برابر رتبهٔ دوم باشد، باید `TOP (2) WITH TIES ... ORDER BY OrderCount DESC` را به کار برد و معیار ID تکمیلی را در Query بیرونی جهت نمایش اضافه کرد. این مثال ترکیبی از درس قبل و مطالب این جلسه است.

### WHERE و HAVING در یک نگاه

WHERE سطرهای ورودی را انتخاب می‌کند؛ در مثال بالا سفارش‌های مشتری 71 ابتدا باقی می‌مانند. HAVING پس از GROUP BY بررسی می‌کند که گروه کارمند دست‌کم سه سفارش داشته باشد. نمی‌توان `WHERE COUNT(*) >= 3` را بدون Group در همان Scope جایگزین کرد. دلیل به زمان و دامنهٔ محاسبهٔ Aggregate مربوط است. برای شرطِ ستون اصلی قبل از Group معمولاً WHERE و برای شرط روی مقدار تجمیع، HAVING مناسب است.

---

## ۱۷. چالش‌های SELECT * در سیستم واقعی

SELECT * تمام ستون‌های قابل انتخاب منبع را در خروجی گسترش می‌دهد. در زمان آشنایی با جدول جدید، دیدن Metadata یا بررسی سریع چند سطر در محیط آزمایشی مفید است. اما در Query برنامه یا گزارش حرفه‌ای باید ستون‌های لازم را مشخص کنیم تا قرارداد و هزینهٔ نتیجه به نیاز واقعی محدود شود.

### مثال سادهٔ دیتابیس آموزشی

```sql
SELECT * FROM dbo.Orders;

SELECT OrderID, OrderDate FROM dbo.Orders;
```

هر دو Query از نظر تعداد سطر 830 خواهند داشت. Query نخست شش ستون و Query دوم دو ستون می‌دهد. اگر Client فقط شناسه و تاریخ را نمایش می‌دهد، چهار ستون دیگر اطلاعاتی اضافی هستند. این تفاوت روی چهار بخش مهم اثر می‌گذارد.

### ۱. I/O اضافی و مصرف منابع

در جدول مبتنی بر Rowstore، صفحات پایه ممکن است شامل همهٔ ستون‌های سطر باشند. حتی اگر فقط دو ستون انتخاب کنیم، Scan همان Data Pageها ممکن است تعداد Logical Read مشابهی داشته باشد. پس کم کردن ستون‌ها الزاماً باعث کاهش I/O در تمام Planها نمی‌شود.

اما انتخاب ستون‌های کمتر می‌تواند به موتور امکان استفاده از Index باریک پوشاننده (Covering Index) را بدهد. اگر تمام ستون‌های لازم مستقیم در Nonclustered Index وجود داشته باشند، موتور ممکن است نیازی به خواندن صفحه‌های اصلی جدول یا Key Lookup نداشته باشد. اگر SELECT * یک ستون بزرگ یا خارج از Index بخواهد، Lookup یا Scan جدول ممکن است لازم شود. Columnstore نیز می‌تواند از انتخاب ستون‌های کمتر از طریق خواندن Segmentهای مورد نیاز بهره‌مند شود.

### ۲. افزایش ترافیک شبکه و منابع Client

SQL Server نتیجه را به Client از طریق پروتکل TDS منتقل می‌کند. اگر Query هر سطر چند ستون بزرگ متنی، JSON یا Binary بفرستد، حجم Result Set بیشتر می‌شود. حتی اگر کارایی موتور یکسان باشد، خواندن و نمایش در SSMS، Serialization در JSON، پردازش DTO و حافظهٔ برنامه می‌تواند بیشتر شود.

فرض کن API فقط Id و Name را نمایش می‌دهد ولی Data Access عکس پروفایل 200 KiB و یادداشت کامل هر 1000 کاربر را نیز می‌خواند. تنها انتقال عکس‌ها در حالت ساده حدود 195 MiB داده ایجاد می‌کند؛ اگر فهرست Id و Name تنها چند ده بایت به ازای هر سطر داشته باشد، تفاوت بسیار زیاد است. در طراحی API باید Projection را پیش از Materialization نتیجه تعریف کنیم.

### ۳. قرارداد خروجی و نگهداری

وقتی یک ستون تازه مانند PasswordHash، InternalNote یا DeletedAt به جدول کاربر اضافه شود، SELECT * ممکن است آن ستون را نیز به Result Set اضافه کند. اگر برنامه خروجی را عمومی منتشر کند، افزایش دامنهٔ داده ممکن است ناخواسته باشد. انتخاب ستون صریح قرارداد را پایدارتر می‌کند. امنیت دسترسی همچنان باید با Permission و طراحی درست اعمال شود؛ انتخاب ستون محدود مکمل آن است.

همچنین کدی که بر اساس index ستون‌های Result Set مقدار می‌خواند، با اضافه یا تغییر ترتیب ستون‌ها حساس می‌شود. تعریف نام و ترتیب مطلوب در SELECT list، نگهداری API و تست رفتار را آسان‌تر می‌کند.

### ۴. اثر بر Optimizer و Plan

در Query با SELECT *، موتور باید تمام Attributeهای لازم را در Plan حفظ کند. این موضوع ممکن است گزینه‌های Index پوشاننده را کم کند. در JOIN، Sort، Hash یا Aggregate، Estimated Row Size و Memory Grant می‌توانند از عرض داده تأثیر بگیرند. اگر حافظه کافی نباشد، عملیات میانی ممکن است در tempdb Spill شود. Optimizer برای Query صریح نیز همچنان نیاز به جست‌وجوی Plan مناسب دارد؛ هدف کاهش دادهٔ لازم در عملیات است، نه ادعای اینکه SELECT * همیشه زمان Compile بسیار بیشتری دارد.

### تحلیل مثال تصویری Execution Plan

در نمونهٔ Plan ارائه‌شده در درس، دو SELECT روی ساختار PurchaseOrderDetail آزمایشی با TOP (5000000) مقایسه شده‌اند. یکی فقط سه ستون `PurchaseOrderID`، `OrderQty` و `ProductID` دارد و دیگری همهٔ ستون‌ها را درخواست می‌کند. در هر دو Plan تعداد سطر خوانده‌شده و برگردانده‌شده در تصویر حدود پنج میلیون است؛ در Tooltip مشاهده می‌شود تخمین عرض و حجم داده متفاوت است.

| شاخص Plan | سه ستون انتخابی | همهٔ ستون‌ها |
|---|---:|---:|
| Actual Number of Rows for All Executions | 5,000,000 | 5,000,000 |
| Number of Rows Read | 5,000,000 | 5,000,000 |
| Estimated Number of Rows | 5,000,000 | 5,000,000 |
| Estimated Row Size | 17 Byte | 60 Byte |
| Estimated Data Size | حدود 81 MiB | حدود 286 MiB |

محاسبهٔ تقریبی این اعداد:

```text
5,000,000 * 17 bytes = 85,000,000 bytes ≈ 81.06 MiB
5,000,000 * 60 bytes = 300,000,000 bytes ≈ 286.10 MiB
Difference ≈ 205.04 MiB
Ratio ≈ 3.53
```

تعداد سطر ثابت است، ولی عرض تخمینی هر سطر و حجم دادهٔ عبوری از اپراتور بیش از سه برابر تغییر کرده‌اند. Estimated Data Size به معنی دقیق تعداد بایت TDS روی شبکه یا فضای فیزیکی خوانده‌شده از دیسک نیست؛ نوع نمایش، سربار و Plan مؤثرند. اگر دو Plan از همان Table Scan استفاده کنند، I/O صفحات پایه ممکن است نزدیک باشد. با این حال دادهٔ خروجی، محاسبات اضافی احتمالی، ظرفیت Memory Grant و هزینهٔ Client می‌توانند متفاوت باشند.

### مدل شبکه و حافظه با عدد ساده

فرض کن در یک Result Set 100 هزار سطر، فقط 30 بایت در هر سطر مورد نیاز است. اگر SELECT * عرض سطر را به 300 بایت برساند:

| حالت | دادهٔ خام فرضی خروجی |
|---|---:|
| ستون‌های لازم | 3,000,000 Byte تقریباً 2.86 MiB |
| تمام ستون‌ها | 30,000,000 Byte تقریباً 28.61 MiB |

ده برابر دادهٔ خام داریم، پیش از Headerهای پروتکل، Encoding و سایر سربارها. اگر چند کاربر هم‌زمان این فهرست را بخواهند، حجم انتقال و حافظهٔ مصرف‌کننده نیز رشد می‌کند. این مدل ساده است و راندمان واقعی به داده و محیط بستگی دارد.

### کاربرد SELECT * در EXISTS و COUNT(*)

دو فرم رایج ستاره رفتار متفاوتی دارند.

```sql
SELECT COUNT(*) AS OrdersCount FROM dbo.Orders;

SELECT CASE WHEN EXISTS
(
    SELECT * FROM dbo.Orders WHERE CustomerID = 71
)
THEN 1 ELSE 0 END AS HasOrders;
```

COUNT(*) تعداد سطرها را می‌خواهد و به معنی برگرداندن تمام ستون‌ها نیست. EXISTS فقط وجود نتیجه را می‌سنجد؛ موتور معمولاً select list داخلی را برای این منظور لازم ندارد. `SELECT 1` داخل EXISTS برای بیان روشن قصد نیز رایج است. مشکل مورد بحث در این جلسه مربوط به SELECT * در Result Setی است که سطرها و ستون‌هایش به مصرف‌کننده تحویل داده می‌شوند، نه این کاربردها.

### مثال .NET و EF Core

فرض کن API تنها شناسه و تاریخ سفارش را لازم دارد. در EF Core یک Projection مشخص می‌تواند در صورت ترجمهٔ موفق، SQL با ستون‌های متناظر تولید کند.

```csharp
var result = await db.Orders
    .Where(o => o.CustomerId == customerId)
    .Select(o => new OrderSummaryDto(o.OrderId, o.OrderDate))
    .ToListAsync();
```

اگر ابتدا `ToListAsync` را روی کل Entity اجرا و سپس Select روی حافظه انجام دهیم، ممکن است کل ستون‌های Entity از قبل خوانده شده باشند. Projection قبل از Materialization به Provider کمک می‌کند نیاز واقعی را در SQL منعکس کند. SQL تولیدشده را می‌توان با ابزار لاگ EF Core بررسی کرد. فیلتر CustomerId نیز به SQL قابل ترجمه است و در صورت استفاده از پارامتر نوع‌دار به Query فرستاده می‌شود.

---

## ۱۸. آزمایش کارایی با Index پوشاننده، بدون تغییر داده‌های اصلی

برای دیدن اثر SELECT *، یک جدول موقت آزمایشی ایجاد می‌کنیم. این مثال مستقل از دادهٔ فروش است و جدول‌های اصلی را دستکاری نمی‌کند. هدف این است که Index باریک برای Query دو ستونی ایجاد شود، ولی ستون پهن توضیحات در Index وجود نداشته باشد.

```sql
DROP TABLE IF EXISTS #WideOrders05;
GO
CREATE TABLE #WideOrders05
(
    OrderID int NOT NULL PRIMARY KEY CLUSTERED,
    CustomerID int NOT NULL,
    OrderDate date NOT NULL,
    Notes varchar(800) NOT NULL
);
GO

WITH Numbered AS
(
    SELECT TOP (10000)
           ROW_NUMBER() OVER (ORDER BY (SELECT NULL)) AS N
    FROM sys.all_objects AS a
    CROSS JOIN sys.all_objects AS b
)
INSERT INTO #WideOrders05 (OrderID, CustomerID, OrderDate, Notes)
SELECT CONVERT(int, N), CONVERT(int, N % 100) + 1,
       DATEADD(day, CONVERT(int, N % 365), CONVERT(date, '20250101')),
       REPLICATE('X', 800)
FROM Numbered;
GO

CREATE INDEX IX_WideOrders05_CustomerID
ON #WideOrders05 (CustomerID) INCLUDE (OrderDate);
GO
```

ROW_NUMBER به سطرهای تولیدشدهٔ نمونه شناسه می‌دهد و modulo مقدارهای CustomerID بین 1 تا 100 را تکرار می‌کند. sys.all_objects به عنوان منبع تولید سطر آزمایشی استفاده شده است؛ تعداد سطر قابل مشاهده در محیط‌های مختلف ممکن است فرق کند، اما در نصب معمول ضرب دو مجموعه برای تولید 10 هزار سطر کافی است. جدول موقت با 800 نویسه Notes در هر سطر پهن‌تری نسبت به Index غیرخوشه‌ای دارد. کلید Clustered یعنی OrderID نیز در برگ‌های Nonclustered Index نقش Row Locator دارد. پس Query نیازمند OrderID و OrderDate می‌تواند از Index پوشاننده بهره ببرد.

```sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT OrderID, OrderDate
FROM #WideOrders05
WHERE CustomerID = 71;

SELECT *
FROM #WideOrders05
WHERE CustomerID = 71;

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

در حالت عادی برای هر مشتری حدود 100 سفارش داریم. Query اول ممکن است با Nonclustered Index Seek به تمام ستون‌های لازم برسد. Query دوم علاوه بر ستون‌های کلیدی Notes را لازم دارد و موتور ممکن است Key Lookup به ساختار Clustered یا Scan دیگری انتخاب کند. با Actual Plan، Estimated Row Size و Logical Reads را مقایسه کن. نتیجهٔ دقیق با تعداد رکورد، تنظیمات و نسخهٔ Engine وابسته است؛ پیش‌بینی ابزار و اعداد تقریبی را با نتیجهٔ واقعی محیط خود مقایسه کن.

بعد از پایان:

```sql
DROP TABLE #WideOrders05;
```

ایندکس آزمایشی فقط به جدول موقت مربوط بود و با حذف آن پاک می‌شود. در سیستم واقعی، ایجاد Index باید همراه بررسی مجموعهٔ بارکاری باشد. اضافه کردن همهٔ ستون‌های یک جدول به INCLUDE می‌تواند فضای ذخیره و هزینهٔ تغییر داده را افزایش دهد. هدف داشتن Index مفید برای درخواست‌های پرتکرار و مناسب است.

### چک‌لیست خواندن Plan برای این آزمایش

1. آیا Source Operator برای هر دو Query یکسان است؟
2. آیا Key Lookup یا Scan وجود دارد؟
3. Estimated Row Size در خروجی یا اپراتورهای میانی چقدر است؟
4. Logical Reads کدام Query کمتر است؟
5. آیا CPU و Elapsed Time از نظر بار کوچک معنای قابل مقایسه دارند؟
6. اگر هر دو Query همان Index یا Scan را استفاده کردند، آیا حداقل تعداد ستون‌های خروجی و حجم انتقال تفاوت دارد؟

از پاک کردن Plan Cache، اجرای DROP CLEANBUFFERS یا اعمال تغییرات سطح Instance برای این تمرین استفاده نمی‌کنیم؛ چنین کارهایی می‌تواند بر سایر مصرف‌کنندگان محیط مشترک اثر بگذارد. مقایسهٔ آزمایشی با چند اجرا، مشاهدهٔ Plan و توضیح خروجی کافی است.

---

## ۱۹. سناریوهای ترکیبی برای تبدیل نیاز به SQL

### سناریوی گزارش فروش یک مشتری در یک بازه

واحد پشتیبانی می‌خواهد سفارش‌های مشتری 71 از ابتدای 2015 تا پایان آن سال را به همراه کارمند ثبت‌کننده و مبلغ حمل مشاهده کند. فرض این است که Grain هر سطر یک سفارش است.

```sql
DECLARE @CustomerID int = 71;
DECLARE @StartDate date = '20150101';
DECLARE @EndDateExclusive date = '20160101';

SELECT OrderID, EmployeeID, OrderDate, Freight
FROM dbo.Orders
WHERE CustomerID = @CustomerID
  AND OrderDate >= @StartDate
  AND OrderDate < @EndDateExclusive
ORDER BY OrderDate, OrderID;
```

سه شرط همزمان داریم. با Parameter نوع‌دار می‌توانیم همان Query را برای مشتری یا بازهٔ دیگر به کار ببریم. تنها چهار ستون مورد نیاز گزارش انتخاب شده‌اند. ترتیب Date و OrderID امکان بررسی منظم سطرها را می‌دهد.

### سناریوی انبار و فیلتر قیمت

می‌خواهیم کالاهایی که دستهٔ آن‌ها 1، 2 یا 3 است، قیمت بین 10 تا 30 دارند و متوقف نشده‌اند، نمایش داده شوند.

```sql
SELECT ProductID, ProductName, CategoryID, UnitPrice
FROM dbo.Products
WHERE CategoryID IN (1,2,3)
  AND UnitPrice BETWEEN 10 AND 30
  AND Discontinued = 0
ORDER BY UnitPrice DESC, ProductID;
```

CategoryID و UnitPrice دو شرایط مستقل و Discontinued یکی از قیود نیاز کسب‌وکار است. کالاهای دارای قیمت مرزی 10 یا 30 نیز در نتیجه قرار می‌گیرند. اگر فقط کالاهایی با UnitPrice کمتر از 30 مدنظر باشد شرط را به بازهٔ `>= 10 AND < 30` تبدیل می‌کنیم.

### سناریوی محاسبهٔ خالص قلم با فیلتر درست

درخواست «تمام اقلام دارای تخفیف مثبت که مبلغ خالصشان بالای 100 است». به ستون Alias خروجی در WHERE همان Scope دسترسی نداریم. یک راه ساده تکرار Expression است.

```sql
SELECT OrderID, ProductID, Qty, UnitPrice, Discount,
       Qty * UnitPrice * (1 - Discount) AS NetAmount
FROM dbo.OrderDetails
WHERE Discount > 0
  AND Qty * UnitPrice * (1 - Discount) > 100
ORDER BY NetAmount DESC, OrderID, ProductID;
```

یک راه دیگر تعریف یک Table Expression است.

```sql
SELECT d.OrderID, d.ProductID, d.NetAmount
FROM
(
    SELECT OrderID, ProductID,
           Qty * UnitPrice * (1 - Discount) AS NetAmount
    FROM dbo.OrderDetails
    WHERE Discount > 0
) AS d
WHERE d.NetAmount > 100
ORDER BY d.NetAmount DESC, d.OrderID, d.ProductID;
```

Alias NetAmount در خروجی بخش داخلی تعریف شده و در Scope بیرونی قابل استفاده است. این تکنیک می‌تواند برای Expressionهای پیچیده خوانایی بیشتری داشته باشد. Optimizer ممکن است بخش داخلی را بازنویسی و ادغام کند. اگر مقادیر مالی با CAST و ROUND تغییر کنند، باید مشخص شود فیلتر قبل یا بعد از گرد کردن اعمال می‌شود؛ نتیجه ممکن است متفاوت باشد.

### سناریوی دانشگاه؛ گزارش دانشجویان واجد شرایط

در یک سیستم آموزشی، دانشجوی «فعال» باید نمره حداقل 12 یا وضعیت پروژهٔ تأییدشده داشته باشد. برای جلوگیری از اشتباه OR، شرط فعال بودن را با پرانتز از گروه شرط‌های تحصیلی جدا می‌کنیم.

```sql
SELECT v.StudentID, v.Grade, v.ProjectApproved
FROM (VALUES (1,18,0,1),(2,8,1,1),(3,19,1,0),(4,NULL,0,1))
     AS v(StudentID, Grade, ProjectApproved, IsActive)
WHERE v.IsActive = 1
  AND (v.Grade >= 12 OR v.ProjectApproved = 1);
```

سطرهای 1 و 2 قبول هستند. دانشجوی 3 غیرفعال است هرچند شرایط علمی را دارد و دانشجوی 4 نمرهٔ نامعلوم و پروژه تأییدنشده دارد. اگر نیاز آموزشی دربارهٔ نمرهٔ NULL تغییر کند، شرط مربوط به آن باید صریحاً بازنگری شود.

### سناریوی API گزارش فهرست سفارش

در endpoint فهرست سفارش‌ها، Client فقط OrderID، OrderDate و Freight لازم دارد. برای یک مشتری مشخص:

```sql
DECLARE @CustomerID int = 71;
DECLARE @Limit int = 10;

SELECT TOP (@Limit) OrderID, OrderDate, Freight
FROM dbo.Orders
WHERE CustomerID = @CustomerID
ORDER BY OrderDate DESC, OrderID DESC;
```

Query حداکثر 10 سفارش آخر همان مشتری را با قرارداد سه ستون برمی‌گرداند. اگر Parameter از کاربر دریافت می‌شود، سرویس باید دسترسی مشتری و دامنهٔ @Limit را پیش از اجرا بررسی کند. استخراج دادهٔ کامل Record برای چنین Endpointی هزینه و دامنهٔ اطلاعات غیرضروری ایجاد می‌کند.

---

## ۲۰. تمرین‌های عملی با پاسخ تشریحی

### تمرین ۱. تفاوت WHERE و SELECT

از جملهٔ «فقط شناسه سفارش‌های مشتری 71» منبع، شرط و ستون خروجی را تعیین کن.

```sql
SELECT OrderID FROM dbo.Orders WHERE CustomerID = 71;
```

منبع Orders، Grain یک سفارش، شرط CustomerID=71 و Projection فقط OrderID است. در دادهٔ اولیه 31 سطر و یک ستون داریم.

### تمرین ۲. مرز عملگر مقایسه‌ای

چه تفاوتی بین `WHERE Freight > 100` و `WHERE Freight >= 100` است؟

**پاسخ:** اولین فقط مبالغ بیشتر از 100 و دومی مبالغ بیشتر از 100 به همراه مقدار دقیق 100 را انتخاب می‌کند. برای بررسی شرط مرزی می‌توان با دادهٔ 99، 100 و 101 تمرین کرد. اگر Freight NULL باشد شرط UNKNOWN می‌شود و سطر عبور نمی‌کند.

### تمرین ۳. تاریخ و ساعت

چرا `OrderDate > '20160105'` معادل عمومی `OrderDate >= '20160106'` نیست؟

**پاسخ:** در datetime سفارش 5 ژانویه ساعت 14:00 در شرط نخست قبول و در دومی رد می‌شود. در دادهٔ اولیه زمان سفارش‌ها نیمه‌شب است و هردو نتیجهٔ 262 سطری دارند. تشابه خروجی یک نمونه اثبات هم‌ارزی عمومی شرط نیست.

### تمرین ۴. سفارش‌های ماه آوریل

تمام سفارش‌ها از شروع آوریل 2016 تا پایان همان ماه را حتی اگر ساعت داشته باشند بخوان.

```sql
SELECT OrderID, OrderDate
FROM dbo.Orders
WHERE OrderDate >= '20160401' AND OrderDate < '20160501'
ORDER BY OrderDate, OrderID;
```

حد بالا انحصاری است و آخرین لحظهٔ 30 آوریل نیز پوشش داده می‌شود.

### تمرین ۵. IN و NOT IN

سفارش‌های دارای شناسه‌های 10248، 10253 و 10320 را بخوان. معکوس شرط چند سطر می‌دهد؟

```sql
SELECT OrderID FROM dbo.Orders WHERE OrderID IN (10248,10253,10320);
SELECT OrderID FROM dbo.Orders WHERE OrderID NOT IN (10248,10253,10320);
```

در دادهٔ اولیه به ترتیب 3 و 827 سطر داریم. OrderID در اینجا NOT NULL و فهرست نیز بدون NULL است. در حضور NULL باید منطق UNKNOWN را لحاظ کرد.

### تمرین ۶. NOT IN دارای NULL

با داده‌های 1، 2 و 3، `WHERE Id NOT IN (1,NULL)` چند سطر می‌دهد؟

**پاسخ:** هیچ سطری. برای 1، IN درست و NOT IN نادرست است؛ برای 2 و 3، مقایسه با NULL نامعلوم است و شرط NOT IN نیز UNKNOWN می‌شود.

### تمرین ۷. BETWEEN

کدام مقدارها از 2، 3، 4.5، 7، 8 در `BETWEEN 3 AND 7` قرار می‌گیرند؟ آیا معادل IN (3,4,5,6,7) است؟

**پاسخ:** 3، 4.5 و 7. در ستون اعشاری معادل IN فهرست اعداد صحیح نیست؛ 4.5 در BETWEEN هست و در IN نیست.

### تمرین ۸. منطق AND و OR

سفارش از 30 آوریل 2016 به بعد و متعلق به کارمندان 1، 2 و 3 باشد. شرط را بنویس و تفاوت OR را شرح بده.

```sql
SELECT OrderID, EmployeeID, OrderDate FROM dbo.Orders
WHERE OrderDate >= '20160430' AND EmployeeID IN (1,2,3);
```

در دادهٔ اولیه 9 سطر است. با OR به همان تاریخ و گروه کارمند، 355 سطر نتیجه خواهد بود چون سفارش‌های قدیمی کارمندان گروه و سفارش‌های جدید سایر کارمندان نیز عبور می‌کنند.

### تمرین ۹. NULL و NOT

اگر CustomerID=NULL باشد، آیا `WHERE NOT (CustomerID=71)` سطر را برمی‌گرداند؟

**پاسخ:** نتیجهٔ `CustomerID=71` برابر UNKNOWN است و NOT آن نیز UNKNOWN. WHERE تنها TRUE را نگه می‌دارد. اگر می‌خواهیم مشتری نامعلوم را نیز لحاظ کنیم `CustomerID <> 71 OR CustomerID IS NULL` می‌نویسیم.

### تمرین ۱۰. درصد تقسیم صحیح

هفت قرارداد از 20 قرارداد تکمیل شده. چرا `7 / 20 * 100` نتیجهٔ صفر می‌دهد و راه درست چیست؟

```sql
SELECT 7 * 100.0 / 20 AS CompletionPercent;
```

تقسیم int ابتدا 0 تولید می‌کند. ایجاد Operand اعشاری پیش از تقسیم به 35 درصد می‌رسد.

### تمرین ۱۱. بسته‌بندی کالا

79 کالا داریم و هر بستهٔ کامل 12 کالا نگه می‌دارد. تعداد بسته و باقیمانده را حساب کن.

```sql
SELECT 79 / 12 AS FullPackages, 79 % 12 AS RemainingItems;
```

6 بستهٔ کامل و 7 کالای باقی‌مانده داریم.

### تمرین ۱۲. محاسبهٔ تخفیف

4 کالا با قیمت واحد 75 و تخفیف 15 درصد داریم. مبلغ اولیه، تخفیف و مبلغ خالص را به دست بیاور.

```sql
SELECT 4 * 75 AS GrossAmount,
       4 * 75 * 0.15 AS DiscountAmount,
       4 * 75 * (1 - 0.15) AS NetAmount;
```

مبلغ اولیه 300، تخفیف 45 و مبلغ خالص 255 است. اگر تخفیف به صورت 15 ذخیره شده، ابتدا `15 / 100.0` را محاسبه می‌کنیم.

### تمرین ۱۳. متغیر و Assignment

نتیجهٔ دستورهای زیر چیست؟

```sql
DECLARE @X int = 5;
SET @X += 8;
SET @X *= 2;
SET @X %= 7;
SELECT @X AS Result;
```

مقدار از 5 به 13 و سپس 26 می‌رسد. باقیماندهٔ 26 / 7 برابر 5 است. اگر @X ابتدا مقداردهی نمی‌شد، اولین `+=` حاصل NULL می‌داد.

### تمرین ۱۴. Scope متغیر

آیا بعد از اجرای GO متغیر @X در Batch قبلی قابل استفاده است؟

**پاسخ:** خیر. GO Batch را پایان می‌دهد. نام @X را می‌توان در Batch بعدی مجدداً DECLARE کرد. Session اتصال ممکن است همان Session بماند؛ Scope متغیر Batch و Scope جدول موقت محلی یکسان نیستند.

### تمرین ۱۵. اولویت عملگرها

نتیجهٔ `10 + 2 * 3` و `(10 + 2) * 3` را تعیین کن. همچنین `30 / 5 + 2 * 3` چه عددی است؟

**پاسخ:** 16، 36 و 12. ضرب و تقسیم قبل از جمع تفسیر می‌شوند مگر پرانتز ترتیب معنایی را تغییر دهد.

### تمرین ۱۶. حفظ ارتباط گروه‌های شرط

شرطی بنویس که مشتری 1 فقط با کارمند 1 یا 3 و مشتری 85 فقط با کارمند 2 یا 4 پذیرفته شود.

```sql
SELECT OrderID, CustomerID, EmployeeID
FROM dbo.Orders
WHERE (CustomerID = 1 AND EmployeeID IN (1,3))
   OR (CustomerID = 85 AND EmployeeID IN (2,4));
```

نوشتن `CustomerID IN (1,85) AND EmployeeID IN (1,2,3,4)` رابطهٔ اختصاصی بین هر مشتری و گروه کارمندان را از دست می‌دهد.

### تمرین ۱۷. Alias یا جاافتادن ویرگول

`SELECT OrderID OrderDate FROM dbo.Orders;` چند ستون می‌دهد؟

**پاسخ:** یک ستون با مقدار OrderID و نام خروجی OrderDate. برای دو ستون باید `SELECT OrderID, OrderDate` بنویسیم. استفاده از AS در نام‌گذاری عمدی خوانایی را بهتر می‌کند.

### تمرین ۱۸. Alias در WHERE و ORDER BY

چرا `WHERE OrderYear=2016` وقتی OrderYear فقط Alias در SELECT است خطا می‌دهد، اما ORDER BY می‌تواند از آن استفاده کند؟

**پاسخ:** WHERE قبل از SELECT از نظر Binding منطقی ارزیابی می‌شود. ORDER BY پس از مرحلهٔ تعریف Alias است. از فیلتر تاریخ روی ستون اصلی یا Table Expression جدا استفاده می‌کنیم.

### تمرین ۱۹. Query بهینه‌تر برای سال

دو شرط `YEAR(OrderDate)=2016` و `OrderDate >= '20160101' AND OrderDate < '20170101'` روی دادهٔ اولیه چه نتیجه‌ای دارند و چرا حالت دوم ممکن است مفید باشد؟

**پاسخ:** هر دو 270 سفارش را انتخاب می‌کنند. حالت دوم بازه را مستقیم روی ستون تاریخ بیان می‌کند و در صورت وجود Index مناسب امکان Seek محدوده‌ای را آسان‌تر می‌سازد. انتخاب Plan قطعی به آمار و هزینه و ساختار Index بستگی دارد.

### تمرین ۲۰. هزینهٔ ستون‌های اضافی

در Plan فرضی 5 میلیون سطر با عرض تخمینی 17 و 60 بایت داریم. Estimated Data Size تقریبی هرکدام چیست؟

**پاسخ:** حدود 81 و 286 MiB. تفاوت بیش از 205 MiB دادهٔ تخمینی است. تعداد سطر مشترک است و صرف این اعداد ثابت نمی‌کند Logical Readهای دو Plan یکسان یا متفاوت باشند. باید Plan و آمار واقعی را بررسی کرد.

### تمرین ۲۱. دریافت نتیجهٔ محدود برای API

فقط شناسه‌ و تاریخ پنج سفارش آخر مشتری 71 را با ترتیب قطعی برگردان.

```sql
SELECT TOP (5) OrderID, OrderDate
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY OrderDate DESC, OrderID DESC;
```

SELECT فقط دو ستون لازم را مشخص می‌کند؛ WHERE فقط همان مشتری، ORDER BY تاریخ و شناسه و TOP سقف پنج سطر را تعریف می‌کند. این مثال کاربرد هم‌زمان تمام بندهای مهم درس را نشان می‌دهد.

### تمرین ۲۲. میانگین بدون تقسیم بر صفر

اگر TotalAmount=0 و Count=0 باشد چگونه Average را حساب کنیم تا خطا رخ ندهد؟

```sql
SELECT 0.0 / NULLIF(0,0) AS AverageAmount;
```

NULLIF مخرج صفر را به NULL تبدیل کرده و نتیجهٔ میانگین NULL است که در این حالت بیانگر فقدان میانگین معتبر خواهد بود. برای کاربر نهایی می‌توانیم طبق نیاز نمایش مناسب تعریف کنیم.

## ۲۱. جمع‌بندی و چک‌لیست یادگیری

- می‌توانم تفاوت فیلتر سطر با انتخاب ستون را توضیح دهم.
- عملگرهای مقایسه‌ای، AND، OR، NOT، IN، NOT IN و BETWEEN را با مثال استفاده می‌کنم.
- در حضور NULL، تفاوت TRUE، FALSE و UNKNOWN و رفتار WHERE را می‌فهمم.
- مرز تاریخ و زمان و تفاوت > و >= را در datetime و date تشخیص می‌دهم.
- می‌دانم چرا شکل Predicate روی امکان استفاده از Index اثر دارد.
- عملگرهای +، -، *، / و %، تقسیم صحیح، دقت Decimal، NULL در محاسبات و تقسیم صفر را می‌شناسم.
- مبلغ اولیه، مبلغ تخفیف و مبلغ خالص را با تعریف صحیح نرخ محاسبه می‌کنم.
- متغیر محلی T-SQL و SET، SELECT assignment، Compound Assignment و Scope مربوط را می‌شناسم.
- اولویت عملگرها و گروه‌بندی درست شرط‌های چندبخشی را رعایت می‌کنم.
- SELECT list شامل ستون، ثابت، Expression، Function و Alias را درست می‌نویسم.
- ترتیب منطقی FROM، WHERE، GROUP BY، HAVING، SELECT، DISTINCT، ORDER BY و TOP را تشخیص می‌دهم.
- می‌توانم هزینه‌های محتمل SELECT * را با توجه به Plan، I/O، عرض داده، شبکه و قرارداد API تحلیل کنم.

## منابع رسمی تکمیلی

- [WHERE در T-SQL](https://learn.microsoft.com/en-us/sql/t-sql/queries/where-transact-sql)
- [عملگرهای منطقی](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/logical-operators-transact-sql)
- [عملگرهای مقایسه‌ای](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/comparison-operators-transact-sql)
- [IN](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/in-transact-sql)
- [BETWEEN](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/between-transact-sql)
- [Arithmetic Operators](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/arithmetic-operators-transact-sql)
- [Operator Precedence](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/operator-precedence-transact-sql)
- [SELECT @local_variable](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/select-local-variable-transact-sql)
- [SELECT](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql)
- [SQL Server Index Architecture and Design Guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)
