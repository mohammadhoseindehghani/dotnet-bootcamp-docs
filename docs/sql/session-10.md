---
title: جلسهٔ دهم · طراحی شرط JOIN و اتصال چند جدول
---

# جلسهٔ دهم · چگونه شرط درست JOIN را بنویسیم؟

<div class="lesson-intro">یک کوئری می‌تواند بدون خطا اجرا شود و به هر محصول چند بار فروش نسبت بدهد. در این جلسه یاد می‌گیریم قبل از اجرای کوئری، جفت‌های معتبر را تعریف کنیم، تعداد سطرها را پیش‌بینی کنیم و علت اختلاف گزارش با دادهٔ اصلی را پیدا کنیم.</div>

## ۱. مسئلهٔ جلسه

فرض کن انباردار می‌خواهد فهرست محصولاتی را ببیند که هم سند دارند و هم حداقل یک تراکنش. اولین پاسخ معمولاً اتصال سه جدول است. حالا اگر یک محصول دو سند و سه تراکنش داشته باشد، انتظار داری چند سطر در خروجی ببینی؟

- اگر قرار است هر محصول یک بار نمایش داده شود، یک سطر لازم است.
- اگر هدف بررسی تاریخچهٔ تراکنش‌ها باشد، سه سطر لازم است.
- اگر می‌خواهیم هر تراکنش را کنار هر سند همان محصول ببینیم، شش سطر لازم است.

پیش از انتخاب JOIN، باید معلوم کنیم **هر سطر خروجی نمایندهٔ چیست**. به این ویژگی سطح جزئیات یا Grain می‌گوییم. در [جلسهٔ نهم](session-09.md) با انواع پیوند آشنا شدیم. این جلسه از همان مفاهیم برای طراحی شرط، بررسی چند مسیر اتصال و حل مسئلهٔ انبار استفاده می‌کند.

### محیط تمرین

از [دیتابیس آموزشی](../assets/downloads/sql/TrainingSalesDb.sql) جلسات قبل استفاده می‌کنیم. اگر هنوز آن را نساخته‌ای، راهنمای [جلسهٔ سوم](session-03.md) را ببین. مثال‌های کوچک با جدول موقت ساخته می‌شوند. آن‌ها را در همان پنجرهٔ SSMS اجرا کن تا تا پایان اتصال در دسترس باشند.

```sql
USE TrainingSalesDb;
GO

SELECT DB_NAME() AS CurrentDatabase;
SELECT COUNT(*) AS EmployeesCount FROM dbo.Employees;
SELECT COUNT(*) AS CustomersCount FROM dbo.Customers;
SELECT COUNT(*) AS OrdersCount FROM dbo.Orders;
SELECT COUNT(*) AS LinesCount FROM dbo.OrderDetails;
SELECT COUNT(*) AS ProductsCount FROM dbo.Products;
```

| جدول | تعداد اولیه | واحد سطر |
|---|---:|---|
| Employees | 9 | کارمند |
| Customers | 91 | مشتری |
| Orders | 830 | سفارش |
| OrderDetails | 2155 | یک محصول در یک سفارش |
| Products | 77 | محصول با شناسهٔ مستقل |

در تمام مثال‌ها از شِمای dbo استفاده می‌کنیم. اعداد به دادهٔ اولیه مربوط‌اند. در صورت تغییر داده‌ها، شمارش مبنا را دوباره انجام بده. اگر مثالی عمداً خطا دارد، آن را جداگانه اجرا کن تا بتوانی پیام خطا را بررسی کنی.

### چهار پرسش برای هر اتصال

1. کدام جدول یا مجموعهٔ میانی اطلاعات مورد نیاز را دارد؟
2. چه شرطی دو سطر را به یکدیگر مرتبط می‌کند؟
3. برای هر سطر چه تعداد همتا ممکن است وجود داشته باشد؟
4. با سطرهای بدون همتا چه کنیم؟

در ادامه اول سراغ مسئله‌ای می‌رویم که هر دو طرفش یک جدول است. سپس اتصال داخلی، کلید ترکیبی، شرط غیرمساوی، زنجیرهٔ چند جدول و در نهایت اتصال با چند شرط از چند منبع را بررسی می‌کنیم.

## ۲. SELF JOIN و نقش‌های مختلف یک جدول

می‌خواهیم برای یک کارگاه آموزشی، زوج‌های دونفره از کارکنان بسازیم. دادهٔ هر دو نفر در Employees است. چطور می‌توانیم در یک سطر نام دو کارمند مختلف را داشته باشیم؟

```sql
SELECT EmployeeID, FirstName, LastName, mgrid
FROM dbo.Employees
ORDER BY EmployeeID;
```

| شناسه | نام و نام خانوادگی | شناسهٔ مدیر مستقیم |
|---:|---|---:|
| 1 | سحر تقوی | NULL |
| 2 | بهزاد فکری | 1 |
| 3 | علی پایدار | 2 |
| 4 | زهره تهرانی | 3 |
| 5 | کامران اسماعیلی | 2 |
| 6 | سعید دهقان | 5 |
| 7 | پیمان سلامی | 5 |
| 8 | زهرا یکتا | 3 |
| 9 | محمد رضا زنده دل | 5 |

در پرس‌وجوی زیر دو بار به یک جدول اشاره می‌کنیم. E1 نقش نفر اول و E2 نقش نفر دوم را دارد. هر کدام می‌توانند مستقل از دیگری به یک سطر از Employees اشاره کنند.

```sql
SELECT E1.FirstName AS FirstPerson, E1.LastName AS FirstFamily,
       E2.FirstName AS SecondPerson, E2.LastName AS SecondFamily
FROM dbo.Employees AS E1
CROSS JOIN dbo.Employees AS E2
ORDER BY E1.FirstName, E1.LastName, E2.EmployeeID;
```

SQL Server برای اجرای این پرس‌وجو دو جدول دائمی نمی‌سازد. نام مستعار فقط کمک می‌کند بفهمیم هر ستون از کدام نقش خوانده می‌شود. دستور مستقلی به نام SELF JOIN هم در T-SQL وجود ندارد. در این مثال از CROSS JOIN برای اتصال جدول به خودش استفاده کرده‌ایم.

### چرا تعداد سطرها 81 است؟

نفر اول 9 انتخاب دارد. به ازای هر انتخاب، نفر دوم هم 9 انتخاب دارد. در مجموع 9 ضرب در 9 برابر 81 است. برای دیدن سازوکار، فقط سه نفر اول را انتخاب کن.

```sql
SELECT E1.EmployeeID AS FirstID, E2.EmployeeID AS SecondID
FROM dbo.Employees AS E1
CROSS JOIN dbo.Employees AS E2
WHERE E1.EmployeeID <= 3 AND E2.EmployeeID <= 3
ORDER BY FirstID, SecondID;
```

| نفر اول | نفر دوم | توضیح |
|---:|---:|---|
| 1 | 1 | فرد با خودش |
| 1 | 2 | زوج دو نفر متفاوت |
| 1 | 3 | زوج دو نفر متفاوت |
| 2 | 1 | معکوس زوج 1 و 2 |
| 2 | 2 | فرد با خودش |
| 2 | 3 | زوج دو نفر متفاوت |
| 3 | 1 | معکوس زوج 1 و 3 |
| 3 | 2 | معکوس زوج 2 و 3 |
| 3 | 3 | فرد با خودش |

برای ساخت تیم، دو نوع سطر باید بررسی شود.

- **زوج خودی** یا Self Pair. بهزاد فکری با خودش یک تیم دونفره نمی‌سازد.
- **زوج معکوس** یا Mirrored Pair. تیم بهزاد و پیمان همان اعضای تیم پیمان و بهزاد را دارد.

اما اگر گزارشی برای ارسال پیام بین افراد بسازیم، پیام بهزاد به پیمان با پیام پیمان به بهزاد دو رویداد متفاوت است. اینجا حذف زوج معکوس اشتباه است. قبل از نوشتن شرط، معنای نقش‌ها را مشخص کن.

### چرا DISTINCT مشکل زوج معکوس را حل نمی‌کند؟

```sql
SELECT DISTINCT E1.EmployeeID AS FirstID, E2.EmployeeID AS SecondID
FROM dbo.Employees AS E1
CROSS JOIN dbo.Employees AS E2
WHERE E1.EmployeeID IN (2, 7)
  AND E2.EmployeeID IN (2, 7)
ORDER BY FirstID, SecondID;
```

چهار ترکیب 2 و 2، 2 و 7، 7 و 2 و 7 و 7 باقی می‌ماند. DISTINCT تمام ستون‌های انتخابی را با ترتیبشان مقایسه می‌کند. زوج 2 و 7 با زوج 7 و 2 برابر نیست. در بخش اتصال غیرمساوی با یک شرط ساده هر دو مشکل را حل می‌کنیم.

## ۳. SELF JOIN در ساختار سازمانی

ستون mgrid در سطر هر کارمند به EmployeeID مدیر او اشاره می‌کند. مثلاً سطر کارمند 6 مقدار 5 دارد. برای نمایش نام مدیر، باید سطر کارمند 5 را پیدا کنیم.

```sql
SELECT E.EmployeeID, E.FirstName AS EmployeeName,
       E.mgrid AS ManagerID, M.FirstName AS ManagerName
FROM dbo.Employees AS E
INNER JOIN dbo.Employees AS M
    ON E.mgrid = M.EmployeeID
ORDER BY E.EmployeeID;
```

نتیجه برای سعید دهقان، مدیر کامران اسماعیلی است. برای کامران، مدیر بهزاد فکری است. کارمند 1 مدیر ثبت‌شده ندارد و به دلیل نبود همتا در اتصال داخلی حذف می‌شود. خروجی 8 سطر دارد.

اگر شرط را به E.EmployeeID = M.EmployeeID تغییر دهیم، هر فرد به سطر خودش وصل می‌شود. حتی اگر عنوان ستون دوم را ManagerName بگذاریم، مقدار آن همچنان نام خود فرد است. نام مستعار ستون نمی‌تواند رابطهٔ اشتباه را اصلاح کند.

### حفظ مدیر ارشد با LEFT JOIN

```sql
SELECT E.EmployeeID, E.FirstName AS EmployeeName,
       M.EmployeeID AS ManagerID, M.FirstName AS ManagerName
FROM dbo.Employees AS E
LEFT JOIN dbo.Employees AS M ON E.mgrid = M.EmployeeID
ORDER BY E.EmployeeID;
```

اکنون 9 سطر داریم. اطلاعات مدیر برای کارمند 1 خالی است. اگر بخواهیم بین «مدیر تعریف نشده» و «شناسهٔ مدیر نامعتبر است» تفاوت بگذاریم، هم E.mgrid و هم M.EmployeeID را نمایش می‌دهیم.

### دو پله در سازمان

```sql
SELECT E.EmployeeID, E.FirstName AS EmployeeName,
       M.FirstName AS ManagerName,
       G.FirstName AS SeniorManagerName
FROM dbo.Employees AS E
LEFT JOIN dbo.Employees AS M ON E.mgrid = M.EmployeeID
LEFT JOIN dbo.Employees AS G ON M.mgrid = G.EmployeeID
WHERE E.EmployeeID IN (1, 2, 6)
ORDER BY E.EmployeeID;
```

| کارمند | مدیر مستقیم | مدیرِ مدیر |
|---|---|---|
| سحر | NULL | NULL |
| بهزاد | سحر | NULL |
| سعید | کامران | بهزاد |

در اتصال دوم، مبدأ رابطه M است. اگر دوباره از E.mgrid استفاده کنیم، مدیر مستقیم را دو بار می‌خوانیم. هر نام مستعار یک نقش مستقل دارد و شرط باید مسیر مورد نظر را دنبال کند.

### شمارش تعداد زیردستان مستقیم

```sql
SELECT M.EmployeeID, M.FirstName, M.LastName,
       COUNT(E.EmployeeID) AS DirectReports
FROM dbo.Employees AS M
LEFT JOIN dbo.Employees AS E ON E.mgrid = M.EmployeeID
GROUP BY M.EmployeeID, M.FirstName, M.LastName
ORDER BY M.EmployeeID;
```

کارمند 1 یک زیردست، کارمندان 2 و 3 هر کدام دو زیردست و کارمند 5 سه زیردست دارند. پنج نفر دیگر صفر می‌گیرند. COUNT روی شناسهٔ سمت E کارمندان واقعی را می‌شمارد. COUNT ستاره برای هر مدیر بدون زیردست یک سطر خالی را هم حساب می‌کرد.

## ۴. فرایند منطقی INNER JOIN

دو جدول کوچک داریم. سه مشتری با شناسه‌های 1، 2 و 3 و سه سفارش با شناسه‌های 100، 200 و 300. سفارش 200 به مشتری 4 اشاره می‌کند که در فهرست مشتریان موجود نیست.

```sql
SELECT C.CustomerID, C.CustomerName, O.OrderID,
       O.CustomerID AS OrderCustomerID, O.OrderDate
FROM (VALUES
    (1, N'مینا'), (2, N'رضا'), (3, N'لیلا')
) AS C(CustomerID, CustomerName)
INNER JOIN (VALUES
    (100, 1, CONVERT(date, '20140129')),
    (200, 4, CONVERT(date, '20140130')),
    (300, 3, CONVERT(date, '20140131'))
) AS O(OrderID, CustomerID, OrderDate)
    ON C.CustomerID = O.CustomerID
ORDER BY O.OrderID;
```

### گام اول. جفت‌های ممکن

سه مشتری و سه سفارش داریم. برای فهم منطق، 9 جفت را در ذهن بساز. در جدول زیر نتیجهٔ شرط برابری برای هر جفت آمده است.

| مشتری | سفارش 100 با مشتری 1 | سفارش 200 با مشتری 4 | سفارش 300 با مشتری 3 |
|---:|---|---|---|
| 1 | درست | نادرست | نادرست |
| 2 | نادرست | نادرست | نادرست |
| 3 | نادرست | نادرست | درست |

### گام دوم. انتخاب جفت‌های معتبر

فقط جفت‌هایی که ON برای آن‌ها TRUE است وارد نتیجهٔ اتصال داخلی می‌شوند. برای شرط برابری، اگر یکی از طرفین NULL باشد، نتیجه UNKNOWN است و آن جفت نیز انتخاب نمی‌شود.

| مشتری | نام | سفارش | شناسهٔ مشتری در سفارش | تاریخ سفارش |
|---:|---|---:|---:|---|
| 1 | مینا | 100 | 1 | 2014-01-29 |
| 3 | لیلا | 300 | 3 | 2014-01-31 |

مشتری 2 سفارش ندارد. سفارش 200 هم مشتری معتبر ندارد. هیچ‌کدام در خروجی نمی‌آیند. تاریخ از همان سطر سفارش خوانده می‌شود و JOIN تاریخ را تغییر نمی‌دهد.

این توضیح مدل منطقی پرس‌وجو است. موتور SQL Server برای اجرای واقعی می‌تواند با جست‌وجوی کلیدها یا روش‌های دیگر همتاها را پیدا کند.

### آیا «رکورد مشترک» یعنی دو سطر کاملاً یکسان؟

نام مشتری و تاریخ سفارش دو ویژگی متفاوت هستند. آنچه در مثال قبلی مشترک است مقدار کلید رابطه است. ممکن است برای یک کلید چند همتا داشته باشیم.

```sql
SELECT C.CompanyID, C.CompanyName, F.FoodName
FROM (VALUES
    (15, N'بهار'), (16, N'دریا'), (17, N'سپید'),
    (18, N'آفتاب'), (19, N'کوهستان')
) AS C(CompanyID, CompanyName)
JOIN (VALUES
    (18, N'کیک'), (15, N'چیپس'), (15, N'بیسکویت'),
    (15, N'برنج'), (16, N'غلات'), (17, N'شکلات'),
    (20, N'پاستا')
) AS F(CompanyID, FoodName)
    ON C.CompanyID = F.CompanyID
ORDER BY C.CompanyID, F.FoodName;
```

چهار شناسهٔ مشترک داریم. شرکت 15 سه محصول دارد و شرکت‌های 16، 17 و 18 هر کدام یک محصول. حاصل 6 سطر است. شرکت 19 و محصول متعلق به شناسهٔ 20 همتا ندارند.

نمودار اشتراک دو دایره برای فهم وجود همتا مناسب است. برای پیش‌بینی تعداد خروجی باید تعداد تکرار هر کلید را در هر طرف بدانیم.

### فرمول تعداد جفت‌ها

اگر شرط تنها برابری یک کلید باشد، برای هر کلید مشترک تعداد سطرهای سمت چپ را در تعداد سطرهای سمت راست ضرب می‌کنیم و حاصل‌ها را جمع می‌زنیم.

```sql
SELECT A.Code, A.ItemName, B.SlotName
FROM (VALUES (1, N'الف'), (1, N'ب'), (2, N'ج')) AS A(Code, ItemName)
JOIN (VALUES (1, N'صبح'), (1, N'ظهر'), (1, N'عصر'), (2, N'شب'))
    AS B(Code, SlotName)
    ON A.Code = B.Code
ORDER BY A.Code, A.ItemName, B.SlotName;
```

کلید 1 دو سطر در سمت چپ و سه سطر در سمت راست دارد. شش جفت می‌سازد. کلید 2 یک جفت می‌سازد. مجموع خروجی 7 سطر است. اگر انتظار یک سطر به ازای هر کلید داری، این مثال نشان می‌دهد چرا باید یکتایی کلید را بررسی کنی.

## ۵. INNER JOIN روی دادهٔ فروش

### نام کارمند ثبت‌کنندهٔ هر سفارش

```sql
SELECT E.FirstName, E.LastName, O.OrderID
FROM dbo.Employees AS E
JOIN dbo.Orders AS O
    ON E.EmployeeID = O.EmployeeID
ORDER BY O.OrderID;
```

در اینجا JOIN همان INNER JOIN است. اولین سفارش با شمارهٔ 10248 به کارمند 5 مربوط است. در جدول کارمندان نام و نام خانوادگی او را پیدا می‌کنیم. یک سطر از Employees می‌تواند برای بسیاری از سفارش‌ها استفاده شود.

```sql
SELECT E.EmployeeID, E.FirstName, E.LastName,
       COUNT(O.OrderID) AS OrdersCount
FROM dbo.Employees AS E
JOIN dbo.Orders AS O ON E.EmployeeID = O.EmployeeID
GROUP BY E.EmployeeID, E.FirstName, E.LastName
ORDER BY E.EmployeeID;
```

| کارمند | تعداد سفارش |
|---:|---:|
| 1 | 123 |
| 2 | 96 |
| 3 | 127 |
| 4 | 156 |
| 5 | 42 |
| 6 | 67 |
| 7 | 72 |
| 8 | 104 |
| 9 | 43 |

تعداد کل 830 است. اگر کارمند 4 در خروجی اول 156 بار تکرار شود، عادی است چون 156 سفارش دارد. برای بررسی تکرار غیرمنتظره، شناسهٔ سفارش را کنترل کن.

```sql
SELECT O.OrderID, COUNT(*) AS Matches
FROM dbo.Orders AS O
JOIN dbo.Employees AS E ON E.EmployeeID = O.EmployeeID
GROUP BY O.OrderID
HAVING COUNT(*) > 1;
```

خروجی خالی است. این آزمون فقط چند همتا را پیدا می‌کند. برای یافتن سفارش‌های بدون همتا هم باید از LEFT JOIN و شمارش شناسهٔ کارمند استفاده کنیم.

```sql
SELECT O.OrderID, COUNT(E.EmployeeID) AS Matches
FROM dbo.Orders AS O
LEFT JOIN dbo.Employees AS E ON E.EmployeeID = O.EmployeeID
GROUP BY O.OrderID
HAVING COUNT(E.EmployeeID) <> 1;
```

هیچ سفارشی با تعداد همتای متفاوت از یک وجود ندارد. این آزمون از مقایسهٔ سادهٔ تعداد کل قابل اعتمادتر است. ممکن است در یک اتصال اشتباه، یک سفارش حذف و سفارش دیگری دو بار ظاهر شود و تعداد کل تغییر نکند.

### فیلتر نام خانوادگی با LIKE

```sql
SELECT E.FirstName, E.LastName, O.OrderID
FROM dbo.Employees AS E
JOIN dbo.Orders AS O ON E.EmployeeID = O.EmployeeID
WHERE E.LastName LIKE N'[^ا]%'
ORDER BY E.EmployeeID, O.OrderID;
```

- پیشوند N متن الگو را به صورت یونیکد مشخص می‌کند.
- کروشه مجموعه‌ای برای تطبیق یک نویسه است.
- علامت ^ در ابتدای مجموعه یعنی نویسه باید خارج از آن مجموعه باشد.
- علامت درصد ادامهٔ رشته با هر طولی را می‌پذیرد.

الگو فقط اولین نویسه را بررسی می‌کند. برای مثال «پایدار» با «پ» شروع می‌شود و وجود «ا» در ادامهٔ نام مانع انتخابش نیست. «اسماعیلی» با «ا» شروع می‌شود و حذف می‌شود.

```sql
SELECT EmployeeID, LastName,
       CASE WHEN LastName LIKE N'[^ا]%' THEN N'انتخاب می‌شود'
            ELSE N'حذف می‌شود' END AS Result
FROM dbo.Employees
ORDER BY EmployeeID;
```

کارمند 5 دارای 42 سفارش است. با این داده 788 سفارش باقی می‌ماند. قواعد مقایسهٔ متن به Collation وابسته‌اند. اگر نام با فاصله آغاز شود، اولین نویسه همان فاصله است. برای داده‌های دارای فاصلهٔ اضافی، پاک‌سازی و قواعد مقایسه را جداگانه بررسی کن.

### شکل قدیمی و شکل صریح اتصال

```sql
SELECT E.EmployeeID, E.FirstName, E.LastName, O.OrderID
FROM dbo.Employees AS E
INNER JOIN dbo.Orders AS O
    ON E.EmployeeID = O.EmployeeID;

SELECT E.EmployeeID, E.FirstName, E.LastName, O.OrderID
FROM dbo.Employees AS E, dbo.Orders AS O
WHERE E.EmployeeID = O.EmployeeID;
```

در نگارش صریح رایج از SQL-92 شرط رابطه در ON است. در نگارش قدیمی با کاما، رایج در SQL-89، شرط رابطه در WHERE نوشته شده است. هر دو در این مثال همان 830 جفت را تولید می‌کنند.

```sql
SELECT COUNT_BIG(*) AS PairCount
FROM dbo.Employees AS E, dbo.Orders AS O;
```

با جا افتادن شرط، 9 ضرب در 830 یعنی 7470 جفت تولید می‌شود. هر سفارش به همهٔ کارمندان نسبت داده شده است. در نگارش صریح، حذف ON از INNER JOIN باعث خطای ساختاری می‌شود. برای خواندن و نگهداری پرس‌وجو، رابطهٔ جدول‌ها را در ON و محدودیت گزارش را در WHERE بنویس.

### آیا شرط فیلتر را می‌توان در ON نوشت؟

```sql
SELECT E.EmployeeID, O.OrderID
FROM dbo.Employees AS E
JOIN dbo.Orders AS O
    ON E.EmployeeID = O.EmployeeID
   AND E.EmployeeID = 5;

SELECT E.EmployeeID, O.OrderID
FROM dbo.Employees AS E
JOIN dbo.Orders AS O ON E.EmployeeID = O.EmployeeID
WHERE E.EmployeeID = 5;
```

هر دو شکل 42 سفارش کارمند 5 را برمی‌گردانند. در اتصال داخلی هر دو شرط باید برقرار باشند. در اتصال بیرونی جای شرط ممکن است نتیجه را تغییر بدهد، چون پس از ارزیابی ON سطرهای بدون همتای سمت حفظ‌شده اضافه می‌شوند.

## ۶. سه مسئلهٔ گزارش‌گیری با اتصال داخلی

### شهرهایی با بیش از 50 سفارش

برای این سؤال نام شهر را از Customers می‌خوانیم و تعداد سفارش‌ها را از Orders به دست می‌آوریم. اگر فقط Customers را گروه‌بندی کنیم، تعداد مشتریان هر شهر را داریم.

```sql
SELECT C.City, COUNT(O.OrderID) AS Num
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
GROUP BY C.City
HAVING COUNT(O.OrderID) > 50
ORDER BY Num DESC, C.City;
```

| شهر | سفارش |
|---|---:|
| تهران | 139 |
| شیراز | 60 |
| اصفهان | 57 |
| مشهد | 56 |
| تبریز | 52 |
| یزد | 51 |

در گام اول هر سفارش به یک مشتری وصل می‌شود. در گام دوم سطرها بر اساس شهر به گروه تبدیل می‌شوند. در گام سوم HAVING گروه‌های دارای حداکثر 50 سفارش را کنار می‌گذارد. شرط روی مجموع گروه است و نمی‌توان آن را با WHERE روی یک سفارش منفرد بررسی کرد.

اگر عبارت «بیش از 50 سفارش» را به «بیش از 50 مشتری سفارش‌دهنده» تغییر دهیم، باید شناسهٔ مشتری را بشماریم. یک مشتری با 12 سفارش همچنان یک مشتری است.

```sql
SELECT C.City, COUNT(DISTINCT C.CustomerID) AS ActiveCustomers,
       COUNT(O.OrderID) AS NumOrders
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
GROUP BY C.City
ORDER BY NumOrders DESC, C.City;
```

### کمترین تعداد سفارش

```sql
SELECT TOP (1) C.City, COUNT(O.OrderID) AS Num
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
GROUP BY C.City
ORDER BY Num;
```

زنجان با 2 سفارش کمترین تعداد را در میان شهرهای دارای سفارش دارد. ترتیب پیش‌فرض صعودی است. با TOP (1) تنها یک سطر انتخاب می‌شود. اگر چند شهر تعداد مساوی داشته باشند، این عبارت به‌تنهایی تضمین نمی‌کند کدام شهر انتخاب شود.

اگر دقیقاً یک شهر لازم است، برای شکستن تساوی نام شهر را به ترتیب اضافه کن. اگر تمام شهرهای هم‌رتبه لازم‌اند، از WITH TIES استفاده کن و فقط تعداد را معیار تساوی قرار بده.

```sql
SELECT TOP (1) WITH TIES C.City, COUNT(O.OrderID) AS Num
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
GROUP BY C.City
ORDER BY Num;
```

در این نسخه سنندج با صفر سفارش به دست می‌آید. مشتری 22 در سنندج هیچ سفارشی ندارد. با LEFT JOIN او در گزارش می‌ماند و COUNT روی OrderID مقدار صفر می‌دهد. این دو مسئله جامعهٔ متفاوتی دارند.

### سه نام محصول با بیشترین فروش بر حسب واحد

```sql
SELECT TOP (3) WITH TIES P.ProductName, SUM(OD.Qty) AS Total
FROM dbo.Products AS P
JOIN dbo.OrderDetails AS OD ON P.ProductID = OD.ProductID
GROUP BY P.ProductName
ORDER BY Total DESC;
```

| نام محصول | تعداد واحد فروش |
|---|---:|
| پنیر خامه‌ای | 1577 |
| کره | 1496 |
| سرشیر | 1477 |

مقدار کره را با جمع مستقیم اقلام شناسهٔ 59 بررسی کن. در فایل دادهٔ آموزشی حاصل 1496 است. با تغییر داده‌ها یا نسخهٔ نمونه، اعداد گزارش نیز تغییر می‌کنند.

```sql
SELECT ProductID, COUNT(*) AS Lines, SUM(Qty) AS Units
FROM dbo.OrderDetails
WHERE ProductID IN (7, 59, 60, 69)
GROUP BY ProductID
ORDER BY ProductID;
```

برای سرشیر دو شناسه داریم. محصول 7 تعداد 763 واحد و محصول 69 تعداد 714 واحد دارد. گروه‌بندی با نام، این دو را در یک گروه با مجموع 1477 قرار می‌دهد. اگر گزارش انبار برای هر شناسهٔ کالا باشد، این دو کالا باید جدا شمرده شوند.

```sql
SELECT TOP (3) WITH TIES P.ProductID, P.ProductName,
       SUM(OD.Qty) AS Total
FROM dbo.Products AS P
JOIN dbo.OrderDetails AS OD ON P.ProductID = OD.ProductID
GROUP BY P.ProductID, P.ProductName
ORDER BY Total DESC;
```

در این گزارش محصول 60 با 1577 واحد، محصول 59 با 1496 واحد و محصول 31 یعنی دوغ با 1397 واحد در سه رتبهٔ اول هستند. هیچ‌یک از دو شناسهٔ سرشیر به‌تنهایی در سه رتبهٔ اول نیست.

### اگر رتبهٔ سوم مشترک باشد چه می‌شود؟

```sql
SELECT TOP (3) WITH TIES V.ProductID, V.Units
FROM (VALUES (10, 90), (11, 80), (12, 70), (13, 70), (14, 60))
    AS V(ProductID, Units)
ORDER BY V.Units DESC;
```

چهار محصول برمی‌گردند. شناسه‌های 12 و 13 هر دو فروش 70 دارند. اگر در همین ORDER BY، شناسه را هم اضافه کنی، تساوی روی ترکیب تعداد و شناسه بررسی می‌شود و فقط سه محصول باقی می‌مانند.

در گزارش واقعی، اگر تعداد فروش ملاک رتبه و شناسه ملاک ترتیب نمایش باشد، انتخاب هم‌رتبه‌ها را در یک پرس‌وجوی داخلی انجام بده و ترتیب نهایی را در پرس‌وجوی بیرونی تعیین کن.

```sql
SELECT R.ProductID, R.Units
FROM
(
    SELECT TOP (3) WITH TIES V.ProductID, V.Units
    FROM (VALUES (10, 90), (11, 80), (12, 70), (13, 70), (14, 60))
        AS V(ProductID, Units)
    ORDER BY V.Units DESC
) AS R
ORDER BY R.Units DESC, R.ProductID;
```

## ۷. Composite Join و هویت چندستونی

دانشگاهی را تصور کن که در هر دانشکده، شمارهٔ دانشجو از 1 شروع می‌شود. شمارهٔ 15 در دانشکدهٔ مهندسی و شمارهٔ 15 در دانشکدهٔ هنر به دو نفر متفاوت اشاره می‌کنند. شناسهٔ درست دانشجو ترکیب دانشکده و شمارهٔ داخلی است.

در مثال این بخش ID1 شمارهٔ شعبه و ID2 شمارهٔ پرونده است. هر پرونده می‌تواند چند بار بازرسی شود. جدول اول صاحب پرونده و جدول دوم رویدادهای بازرسی را نگه می‌دارد.

### ساخت جدول‌های تمرینی

```sql
DROP TABLE IF EXISTS #Checks10, #Cases10;

CREATE TABLE #Cases10
(
    ID1 int NOT NULL,
    ID2 int NOT NULL,
    Family nvarchar(50) NOT NULL,
    PRIMARY KEY (ID1, ID2)
);

CREATE TABLE #Checks10
(
    ID1 int NOT NULL,
    ID2 int NOT NULL,
    Serial int IDENTITY(1, 1) PRIMARY KEY,
    CheckedDate date NOT NULL DEFAULT CONVERT(date, GETDATE())
);

INSERT INTO #Cases10 (ID1, ID2, Family)
VALUES (1, 10, N'احمدی'), (1, 20, N'سعادت'),
       (2, 10, N'پایدار'), (2, 20, N'رضایی');

INSERT INTO #Checks10 (ID1, ID2)
VALUES (1, 10), (1, 10), (1, 20), (1, 20),
       (2, 10), (1, 10), (1, 10), (2, 10);

SELECT * FROM #Cases10 ORDER BY ID1, ID2;
SELECT * FROM #Checks10 ORDER BY Serial;
```

PRIMARY KEY روی دو ستون یعنی هر ترکیب فقط یک بار در جدول پرونده مجاز است. ID1 می‌تواند در چند سطر تکرار شود و ID2 هم همین‌طور. در جدول بازرسی، کلید مستقل Serial است و تکرار زوج شناسه‌ها مجاز است.

ستون تاریخ از نوع date انتخاب شده تا مقدار به‌صورت تاریخ ذخیره شود. اگر GETDATE را به یک رشتهٔ ده‌حرفی تبدیل کنیم، نتیجه به قالب تبدیل وابسته می‌شود و ممکن است بخشی از تاریخ یا زمان از دست برود. در این مثال تاریخ فقط زمان ثبت را نشان می‌دهد و در شناسایی صاحب پرونده نقشی ندارد.

### تحلیل داده پیش از اتصال

| شعبه | پرونده | صاحب پرونده | تعداد بازرسی |
|---:|---:|---|---:|
| 1 | 10 | احمدی | 4 |
| 1 | 20 | سعادت | 2 |
| 2 | 10 | پایدار | 2 |
| 2 | 20 | رضایی | 0 |

چون هر بازرسی در دادهٔ نمونه پروندهٔ معتبر دارد و هر پرونده یکتاست، انتظار داریم اتصال داخلی 8 سطر تولید کند.

```sql
SELECT C1.Family, C2.Serial, C2.ID1, C2.ID2
FROM #Cases10 AS C1
JOIN #Checks10 AS C2
    ON C1.ID1 = C2.ID1
   AND C1.ID2 = C2.ID2
ORDER BY C2.Serial;
```

برای بازرسی پروندهٔ 10 شعبهٔ 1، شرط اول هر دو پروندهٔ شعبهٔ 1 را می‌پذیرد. شرط دوم پروندهٔ 20 را حذف می‌کند. فقط احمدی باقی می‌ماند. برای پروندهٔ 10 شعبهٔ 2 همین روند به پایدار می‌رسد.

### آزمایش حذف یک شرط

```sql
SELECT C1.Family, C2.Serial,
       C1.ID1 AS CaseBranch, C1.ID2 AS CaseNumber,
       C2.ID1 AS CheckBranch, C2.ID2 AS CheckedNumber
FROM #Cases10 AS C1
JOIN #Checks10 AS C2 ON C1.ID1 = C2.ID1
ORDER BY C2.Serial, C1.ID2;
```

تعداد سطرها 16 شده است. شش بازرسی شعبهٔ 1 هر کدام به دو پروندهٔ آن شعبه وصل شده‌اند. دو بازرسی شعبهٔ 2 هم هر کدام دو همتا دارند. در این خروجی حتی برای رضایی دو بازرسی دیده می‌شود.

```sql
SELECT C1.Family, C2.Serial, C1.ID2 AS CaseNumber, C2.ID2 AS CheckedNumber
FROM #Cases10 AS C1
JOIN #Checks10 AS C2 ON C1.ID1 = C2.ID1
WHERE C1.ID2 <> C2.ID2
ORDER BY C2.Serial;
```

این پرس‌وجو هشت جفت اشتباه را جدا می‌کند. برای عیب‌یابی همین روش را استفاده کن. کلیدهای دو طرف را در خروجی نشان بده و ببین کدام جزء در جفت موجود متفاوت است.

### AND و OR در اتصال ترکیبی

```sql
SELECT C2.Serial, COUNT(*) AS Matches
FROM #Checks10 AS C2
JOIN #Cases10 AS C1
    ON C1.ID1 = C2.ID1
    OR C1.ID2 = C2.ID2
GROUP BY C2.Serial
ORDER BY C2.Serial;
```

هر بازرسی سه همتا دارد. برای پروندهٔ 1 و 10، جفت‌های 1 و 10، 1 و 20، 2 و 10 پذیرفته می‌شوند. تنها 2 و 20 هیچ جزء مشترکی ندارد. نتیجه 24 جفت است. وقتی دو ستون با هم هویت یک پرونده را مشخص می‌کنند، هر دو باید برابر باشند.

### چرا چسباندن دو شناسه خطر دارد؟

```sql
SELECT CONCAT(1, 23) AS FirstKey,
       CONCAT(12, 3) AS SecondKey;
```

هر دو خروجی 123 هستند، در حالی که دو زوج متفاوت داریم. تبدیل کلید عددی به متن همچنین قواعد تبدیل نوع و مقایسهٔ رشته را وارد مسئله می‌کند. در شرط اتصال، هر جزء را جداگانه با ستون متناظر مقایسه کن.

### بررسی یک همتا برای هر بازرسی

```sql
SELECT I.Serial, COUNT(C.ID1) AS Matches
FROM #Checks10 AS I
LEFT JOIN #Cases10 AS C
    ON I.ID1 = C.ID1 AND I.ID2 = C.ID2
GROUP BY I.Serial
HAVING COUNT(C.ID1) <> 1;
```

خروجی خالی است. اگر پروندهٔ متناظر وجود نداشته باشد، شمارش صفر می‌شود. در یک منبع وارداتی بدون کلید یکتا ممکن است چند همتا هم پیدا شود. این آزمایش هر دو نوع مشکل را گزارش می‌کند.

در طراحی دائمی می‌توان یک کلید خارجی ترکیبی از جدول بازرسی به کلید ترکیبی پرونده تعریف کرد. در تمرین، جدول‌های موقت را بدون این محدودیت نگه می‌داریم تا بتوانیم رفتار دادهٔ ناقص را هم بررسی کنیم.

## ۸. نمونهٔ واقعی کلید ترکیبی در جزئیات سفارش

OrderID به‌تنهایی یک قلم را مشخص نمی‌کند. یک سفارش می‌تواند چند محصول داشته باشد. ProductID هم به‌تنهایی کافی نیست چون همان محصول در سفارش‌های مختلف دیده می‌شود.

```sql
SELECT OrderID, ProductID, Qty, UnitPrice, Discount
FROM dbo.OrderDetails
WHERE OrderID = 10643
ORDER BY ProductID;
```

| سفارش | محصول | تعداد | قیمت واحد | تخفیف |
|---:|---:|---:|---:|---:|
| 10643 | 28 | 15 | 45.60 | 0.25 |
| 10643 | 39 | 21 | 18 | 0.25 |
| 10643 | 46 | 2 | 12 | 0.25 |

حالا فرض کن یک فایل اصلاحیه داریم. تعداد محصول 39 در سفارش 10643 باید 20 شود. فقط می‌خواهیم قبل از اعمال تغییر، مقدار قدیم و جدید را کنار هم ببینیم.

```sql
SELECT OD.OrderID, OD.ProductID, OD.Qty AS OldQty, R.NewQty
FROM dbo.OrderDetails AS OD
JOIN (VALUES (10643, 39, 20)) AS R(OrderID, ProductID, NewQty)
    ON R.OrderID = OD.OrderID
   AND R.ProductID = OD.ProductID;
```

یک سطر برمی‌گردد. مقدار فعلی 21 و مقدار پیشنهادی 20 است. اگر تنها با OrderID وصل کنیم، اصلاحیه به هر سه محصول نسبت داده می‌شود. اگر تنها ProductID را مقایسه کنیم، سفارش‌های دیگر دارای محصول 39 هم وارد خروجی می‌شوند.

### وقتی تنها بخشی از کلید لازم است

```sql
SELECT O.OrderID, O.OrderDate, OD.ProductID, OD.Qty
FROM dbo.Orders AS O
JOIN dbo.OrderDetails AS OD ON OD.OrderID = O.OrderID
WHERE O.OrderID = 10643;
```

این اتصال عمداً فقط با OrderID انجام می‌شود. می‌خواهیم یک سربرگ سفارش را کنار تمام اقلام آن داشته باشیم. سه سطر درست است. برای اتصال اقلام به Products نیز ProductID کافی است. شرط اتصال را بر اساس رابطهٔ دو منبع انتخاب می‌کنیم. لازم نیست همهٔ ستون‌های کلید یک جدول در هر اتصال استفاده شوند.

## ۹. Equi Join و Non-Equi Join

در اتصال برابری یا Equi Join، شرط تطبیق بر پایهٔ مساوی بودن مقادیر است. اگر شرط رابطه به نابرابری، تقدم، تأخر یا بازه وابسته باشد، با اتصال غیرمساوی سروکار داریم.

دو تصمیم مستقل داریم. نوع اتصال تعیین می‌کند با سطرهای بدون همتا چه کنیم. شرط ON تعیین می‌کند چه چیزی همتا محسوب شود. به همین دلیل INNER JOIN می‌تواند با شرط مساوی یا غیرمساوی نوشته شود.

### چهار پرس‌وجو روی یک جدول

برای مقایسهٔ دقیق، شناسهٔ دو طرف را نمایش می‌دهیم. ابتدا تمام ترکیب‌ها را می‌سازیم.

```sql
SELECT E1.EmployeeID AS FirstID, E1.FirstName AS FirstName1,
       E1.LastName AS LastName1,
       E2.EmployeeID AS SecondID, E2.FirstName AS FirstName2,
       E2.LastName AS LastName2
FROM dbo.Employees AS E1
CROSS JOIN dbo.Employees AS E2
ORDER BY E1.EmployeeID, E2.EmployeeID;
```

خروجی 81 سطر دارد. اگر فقط زوج‌های خودی را بخواهیم، برابری شناسه‌ها کافی است.

```sql
SELECT E1.EmployeeID AS FirstID, E1.FirstName AS FirstName1,
       E1.LastName AS LastName1,
       E2.EmployeeID AS SecondID, E2.FirstName AS FirstName2,
       E2.LastName AS LastName2
FROM dbo.Employees AS E1
JOIN dbo.Employees AS E2 ON E1.EmployeeID = E2.EmployeeID
ORDER BY E1.EmployeeID;
```

چون EmployeeID یکتاست، هر شخص تنها یک همتا دارد. در مجموع 9 سطر و در هر سطر نام یک نفر در هر دو نقش تکرار می‌شود.

### ساخت تیم‌های بدون ترتیب

```sql
SELECT E1.EmployeeID AS FirstID, E1.FirstName AS FirstName1,
       E1.LastName AS LastName1,
       E2.EmployeeID AS SecondID, E2.FirstName AS FirstName2,
       E2.LastName AS LastName2
FROM dbo.Employees AS E1
JOIN dbo.Employees AS E2 ON E1.EmployeeID > E2.EmployeeID
ORDER BY E1.EmployeeID, E2.EmployeeID;
```

برای هر دو فرد متفاوت، دقیقاً یکی از دو جهت شرط را برقرار می‌کند. در مثال بهزاد با شناسهٔ 2 و پیمان با شناسهٔ 7، سطر 7 و 2 پذیرفته می‌شود و سطر 2 و 7 کنار می‌رود. فرد با خودش هم پذیرفته نمی‌شود چون هیچ شناسه‌ای از خودش بزرگ‌تر نیست.

| شناسهٔ نفر اول | شناسه‌های قابل انتخاب برای نفر دوم | تعداد |
|---:|---|---:|
| 1 | هیچ‌کدام | 0 |
| 2 | 1 | 1 |
| 3 | 1 و 2 | 2 |
| 4 | 1 تا 3 | 3 |
| 5 | 1 تا 4 | 4 |
| 6 | 1 تا 5 | 5 |
| 7 | 1 تا 6 | 6 |
| 8 | 1 تا 7 | 7 |
| 9 | 1 تا 8 | 8 |

جمع تعدادها 36 است. راه دوم برای محاسبه این است که از 81 زوج، 9 زوج خودی را کم کنیم و 72 زوج باقی‌مانده را بر 2 تقسیم کنیم. برای n شناسهٔ یکتا، تعداد تیم‌ها برابر n ضرب در (n منهای 1) تقسیم بر 2 است.

اگر علامت کوچک‌تر را به کار ببری، همان تیم‌ها را با ترتیب عکس اعضا می‌بینی. بزرگ‌تر بودن شناسه در این تمرین فقط یک قرارداد برای انتخاب یکی از دو جهت است. از روی آن نمی‌توان دربارهٔ سن، سابقه یا رتبهٔ شغلی افراد نتیجه گرفت.

### همهٔ زوج‌ها به جز فرد با خودش

```sql
SELECT E1.EmployeeID AS FirstID, E1.FirstName AS FirstName1,
       E1.LastName AS LastName1,
       E2.EmployeeID AS SecondID, E2.FirstName AS FirstName2,
       E2.LastName AS LastName2
FROM dbo.Employees AS E1
JOIN dbo.Employees AS E2 ON E1.EmployeeID <> E2.EmployeeID
ORDER BY E1.EmployeeID, E2.EmployeeID;
```

در این حالت 72 سطر داریم. سحر تقوی با هر یک از هشت نفر دیگر یک بار در نقش نفر اول و یک بار در نقش نفر دوم دیده می‌شود. هر کارمند 8 انتخاب برای طرف مقابل دارد.

این حالت برای تعیین فرستنده و گیرنده، ارزیاب و ارزیابی‌شونده یا مبدأ و مقصد مناسب است. در این سناریوها نقش‌های دو طرف معنی متفاوتی دارند.

### مقایسه با CROSS JOIN و WHERE

```sql
SELECT E1.EmployeeID AS FirstID, E2.EmployeeID AS SecondID
FROM dbo.Employees AS E1
CROSS JOIN dbo.Employees AS E2
WHERE E1.EmployeeID <> E2.EmployeeID
ORDER BY FirstID, SecondID;
```

همان 72 زوج برمی‌گردند. از دید منطقی ابتدا همهٔ جفت‌ها را در نظر می‌گیریم و سپس نامعتبرها را کنار می‌گذاریم. این هم‌ارزی برای اتصال داخلی است. در اتصال بیرونی بین مرحلهٔ ON و WHERE مرحلهٔ حفظ سطرهای بدون همتا وجود دارد.

### آزمایش همهٔ عملگرها در یک خروجی

```sql
SELECT COUNT(*) AS AllPairs,
       COUNT(CASE WHEN A.EmployeeID = B.EmployeeID THEN 1 END) AS SelfPairs,
       COUNT(CASE WHEN A.EmployeeID <> B.EmployeeID THEN 1 END) AS DirectedPairs,
       COUNT(CASE WHEN A.EmployeeID > B.EmployeeID THEN 1 END) AS UniqueTeams,
       COUNT(CASE WHEN A.EmployeeID >= B.EmployeeID THEN 1 END) AS WithSelf
FROM dbo.Employees AS A
CROSS JOIN dbo.Employees AS B;
```

| تمام زوج‌ها | خودی | جهت‌دار | تیم یکتا | تیم همراه خودی |
|---:|---:|---:|---:|---:|
| 81 | 9 | 72 | 36 | 45 |

در CASE بدون ELSE، شرط نادرست مقدار NULL می‌دهد. COUNT فقط مقدارهای غیر NULL را می‌شمارد. اگر ELSE 0 اضافه کنیم، صفر هم شمرده می‌شود و تمامی شمارش‌ها 81 خواهند شد.

## ۱۰. کاربردهای اتصال غیرمساوی

### همکارانی که مدیر مستقیم یکسان دارند

دو نفر باید مدیر مشترک داشته باشند و هر تیم تنها یک بار نمایش داده شود. شرط اول برابری و شرط دوم نابرابری است.

```sql
SELECT A.mgrid AS ManagerID,
       A.EmployeeID AS FirstID, A.FirstName AS FirstPerson,
       B.EmployeeID AS SecondID, B.FirstName AS SecondPerson
FROM dbo.Employees AS A
JOIN dbo.Employees AS B
    ON A.mgrid = B.mgrid
   AND A.EmployeeID < B.EmployeeID
ORDER BY A.mgrid, A.EmployeeID, B.EmployeeID;
```

| مدیر | نفر اول | نفر دوم |
|---:|---:|---:|
| 2 | 3 | 5 |
| 3 | 4 | 8 |
| 5 | 6 | 7 |
| 5 | 6 | 9 |
| 5 | 7 | 9 |

برای مدیر 1 فقط یک زیردست داریم و هیچ تیمی ساخته نمی‌شود. برای مدیر 5 سه زیردست داریم و سه تیم ممکن است. در این مسئله، شرط برابری دامنهٔ مقایسه را به همکاران یک مدیر محدود می‌کند.

### پیدا کردن سفارش‌های بعدی یک مشتری

به دنبال تمام جفت سفارش‌های مشتری 1 هستیم که سفارش دوم پس از سفارش اول ثبت شده باشد.

```sql
SELECT A.CustomerID, A.OrderID AS EarlierOrder,
       B.OrderID AS LaterOrder,
       A.OrderDate AS EarlierDate, B.OrderDate AS LaterDate,
       DATEDIFF(day, A.OrderDate, B.OrderDate) AS DayGap
FROM dbo.Orders AS A
JOIN dbo.Orders AS B
    ON A.CustomerID = B.CustomerID
   AND A.OrderDate < B.OrderDate
WHERE A.CustomerID = 1
ORDER BY A.OrderDate, B.OrderDate;
```

مشتری 1 شش سفارش در شش تاریخ متفاوت دارد. 15 جفت به دست می‌آید. سفارش نخست با پنج سفارش بعدی و سفارش دوم با چهار سفارش بعدی جفت می‌شود. اگر هدف فقط سفارش بلافاصله بعدی باشد، این شرط به‌تنهایی کافی نیست.

برای نمونه، سفارش 10643 با 10692 و 10702 هر دو جفت می‌شود. در گزارش «فاصله تا سفارش بعدی» تنها 10692 را می‌خواهیم. می‌توان با NOT EXISTS بررسی کرد که بین این دو تاریخ سفارش دیگری وجود نداشته باشد.

```sql
SELECT A.OrderID AS EarlierOrder, B.OrderID AS NextOrder,
       DATEDIFF(day, A.OrderDate, B.OrderDate) AS DayGap
FROM dbo.Orders AS A
JOIN dbo.Orders AS B
    ON B.CustomerID = A.CustomerID
   AND B.OrderDate > A.OrderDate
WHERE A.CustomerID = 1
  AND NOT EXISTS
  (
      SELECT 1
      FROM dbo.Orders AS X
      WHERE X.CustomerID = A.CustomerID
        AND X.OrderDate > A.OrderDate
        AND X.OrderDate < B.OrderDate
  )
ORDER BY A.OrderDate;
```

پنج جفت داریم. آخرین سفارش همتای بعدی ندارد. اگر چند سفارش دقیقاً در یک زمان ثبت شوند، این نسخه همهٔ سفارش‌های تاریخ بعدی را می‌تواند برگرداند. برای تعریف یک ترتیب قطعی می‌توان زمان و شناسه را با هم معیار قرار داد.

### رده‌بندی مقدار سفارش

جدول رده‌ها را به‌صورت یک مجموعهٔ کوچک با VALUES می‌سازیم. به هر مقدار، رده‌ای متناسب با آن نسبت می‌دهیم.

```sql
SELECT O.OrderID, O.Units, B.BandName
FROM (VALUES (1, 9), (2, 10), (3, 19), (4, 20), (5, 50))
    AS O(OrderID, Units)
JOIN (VALUES
    (0, 10, N'کم'),
    (10, 20, N'متوسط'),
    (20, 100, N'زیاد')
) AS B(MinUnits, MaxUnits, BandName)
    ON O.Units >= B.MinUnits AND O.Units < B.MaxUnits
ORDER BY O.OrderID;
```

مقدار 9 در گروه کم، 10 و 19 در متوسط و 20 و 50 در زیاد قرار می‌گیرند. بازهٔ اول از صفر شروع می‌شود و تا قبل از 10 ادامه دارد. این قرارداد باعث می‌شود مقدار مرزی 10 فقط در یک بازه قرار بگیرد.

اگر به جای دو شرط از BETWEEN استفاده کنیم، هر دو انتها شامل می‌شوند. مقدار 10 در دو گروه و مقدار 20 نیز در دو گروه قرار می‌گیرد. گزارش پنج سفارش به هفت سطر تبدیل می‌شود.

### کنترل بازه‌های دارای شکاف یا هم‌پوشانی

```sql
SELECT O.OrderID, O.Units, COUNT(B.MinUnits) AS Matches
FROM (VALUES (1, 9), (2, 10), (3, 19), (4, 20), (5, 50))
    AS O(OrderID, Units)
LEFT JOIN (VALUES (0, 10), (10, 20), (25, 40))
    AS B(MinUnits, MaxUnits)
    ON O.Units BETWEEN B.MinUnits AND B.MaxUnits
GROUP BY O.OrderID, O.Units
HAVING COUNT(B.MinUnits) <> 1
ORDER BY O.OrderID;
```

مقدار 10 دو همتا دارد و مقدار 50 هیچ همتایی ندارد. برای دیدن شکاف بین 20 و 25، مقدار 22 را به دادهٔ آزمایش اضافه کن. این آزمایش نشان می‌دهد چرا باید هم نقاط مرزی و هم مقدارهای خارج از دامنه را بررسی کنیم.

### مثال زمانی. تداخل رزرو اتاق

دو رزرو زمانی با هم تداخل دارند اگر شروع هر رزرو پیش از پایان رزرو دیگر باشد. فرض می‌کنیم ساعت پایان یک رزرو می‌تواند ساعت شروع رزرو بعدی باشد.

```sql
WITH Bookings AS
(
    SELECT *
    FROM (VALUES
        (1, 101, 9, 11),
        (2, 101, 10, 12),
        (3, 101, 12, 14),
        (4, 102, 10, 12)
    ) AS B(BookingID, RoomID, StartHour, EndHour)
)
SELECT A.RoomID, A.BookingID AS FirstBooking, B.BookingID AS SecondBooking
FROM Bookings AS A
JOIN Bookings AS B
    ON A.RoomID = B.RoomID
   AND A.BookingID < B.BookingID
   AND A.StartHour < B.EndHour
   AND B.StartHour < A.EndHour;
```

تنها رزروهای 1 و 2 تداخل دارند. رزروهای 2 و 3 در ساعت 12 به هم می‌رسند، ولی زمانی را مشترک اشغال نمی‌کنند. رزرو 4 در اتاق دیگری است. اگر شرط اتاق را حذف کنیم، گزارش برای اتاق‌های مستقل هم هشدار تولید می‌کند.

## ۱۱. اتصال چند جدول و واحد هر سطر

در گزارش فروش می‌خواهیم نام شرکت، شمارهٔ سفارش، شناسهٔ کالا و تعداد واحد را کنار هم بخوانیم.

- نام شرکت در Customers است.
- شمارهٔ سفارش و شناسهٔ مشتری در Orders قرار دارد.
- شناسهٔ محصول و تعداد واحد در OrderDetails است.

جدول Orders مسیر ارتباط مشتری با قلم سفارش را فراهم می‌کند. هر شرط ON باید رابطهٔ همان مرحله را بیان کند.

```sql
SELECT C.CompanyName, O.OrderID, OD.ProductID, OD.Qty
FROM dbo.Customers AS C
JOIN dbo.Orders AS O
    ON C.CustomerID = O.CustomerID
JOIN dbo.OrderDetails AS OD
    ON O.OrderID = OD.OrderID
ORDER BY O.OrderID, OD.ProductID;
```

در مرحلهٔ اول 830 سفارش با نام مشتری داریم. در مرحلهٔ دوم 2155 قلم سفارش با اطلاعات مشتری داریم. در خروجی، شمارهٔ یک سفارش به تعداد اقلامش تکرار می‌شود.

### کنترل مرحله به مرحله

```sql
SELECT COUNT(*) AS OrdersWithCustomer
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID;

SELECT COUNT(*) AS LinesWithCustomer,
       COUNT(DISTINCT O.OrderID) AS DistinctOrders,
       COUNT(DISTINCT C.CustomerID) AS ActiveCustomers,
       SUM(OD.Qty) AS Units
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID;
```

| شاخص | مقدار |
|---|---:|
| سفارش دارای مشتری | 830 |
| قلم دارای مشتری | 2155 |
| شمارهٔ سفارش متفاوت | 830 |
| مشتری سفارش‌دهنده | 89 |
| تعداد واحد کالا | 51317 |

89 مشتری سفارش‌دهنده داریم. دو مشتری بدون سفارش از اتصال داخلی کنار می‌روند. با اضافه شدن اقلام، تعداد سفارش‌های متفاوت ثابت مانده است. اگر تعداد سفارش‌های متفاوت کمتر شود، باید بررسی کنیم کدام سفارش‌ها هیچ قلم متناظری ندارند.

### دنبال کردن یک سفارش مشخص

```sql
SELECT C.CustomerID, C.CompanyName, O.OrderID,
       P.ProductName, OD.ProductID, OD.Qty
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON O.CustomerID = C.CustomerID
JOIN dbo.OrderDetails AS OD ON OD.OrderID = O.OrderID
JOIN dbo.Products AS P ON P.ProductID = OD.ProductID
WHERE O.OrderID = 10643
ORDER BY OD.ProductID;
```

شرکت IR- AA با شناسهٔ 1 سه قلم در این سفارش دارد. 15 واحد کشک محلی، 21 واحد آب میوه طبیعی و 2 واحد ماهی شیر. در گزارش جزئیات سه سطر لازم است. در گزارش سفارش، این سه سطر باید به یک سطر با مجموع 38 واحد تبدیل شوند.

### چند جدول و چند شرط چه فرقی دارند؟

در این مثال چهار جدول داریم و در هر مرحله یک شرط برابری کافی است. در مثال پرونده و بازرسی فقط دو جدول داشتیم ولی برای تطبیق به دو شرط نیاز بود. تعداد جدول‌ها به منابع اطلاعات بستگی دارد و تعداد شرط‌ها به هویت و رابطهٔ داده‌ها.

## ۱۲. دامنهٔ نام مستعار در JOIN

پرس‌وجوی زیر عمداً نادرست است. پیش از اجرا سعی کن مشخص کنی SQL Server در کدام خط نمی‌تواند مرجع ستون را پیدا کند.

```sql
-- نمونهٔ آموزشی خطادار
SELECT C.CustomerID, C.CompanyName,
       COUNT(DISTINCT O.OrderID) AS NumOrders,
       SUM(OD.Qty) AS TotalQuantity
FROM dbo.Customers AS C
JOIN dbo.OrderDetails AS OD
    ON O.OrderID = OD.OrderID
JOIN dbo.Orders AS O
    ON C.CustomerID = O.CustomerID
WHERE C.State = N'تهران'
GROUP BY C.CustomerID, C.CompanyName;
```

در ON اول به O.OrderID اشاره شده در حالی که نقش O هنوز معرفی نشده است. در این نقطه دو ورودی اتصال C و OD هستند. این خطا معمولاً با شمارهٔ 4104 و پیام The multi-part identifier could not be bound دیده می‌شود.

ممکن است بپرسی چرا در SELECT، که بالاتر نوشته شده، استفاده از O مجاز است؟ چون SELECT به نتیجهٔ کل FROM دسترسی دارد. هر ON به ورودی‌های همان اتصال دسترسی دارد. ترتیب نوشتن SELECT در ابتدای متن با دامنهٔ ستون‌های آن فرق دارد.

### راه‌حل اول. از مشتری به سفارش و سپس قلم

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

### راه‌حل دوم. از قلم به سفارش و سپس مشتری

```sql
SELECT C.CustomerID, C.CompanyName,
       COUNT(DISTINCT O.OrderID) AS NumOrders,
       SUM(OD.Qty) AS TotalQuantity
FROM dbo.OrderDetails AS OD
JOIN dbo.Orders AS O ON O.OrderID = OD.OrderID
JOIN dbo.Customers AS C ON C.CustomerID = O.CustomerID
WHERE C.State = N'تهران'
GROUP BY C.CustomerID, C.CompanyName
ORDER BY C.CustomerID;
```

هر دو شکل 13 سطر یکسان تولید می‌کنند. در هر مرحله نام‌های مورد نیاز در دسترس هستند. برای اتصال‌های داخلی ساده، نوشتن مسیر معکوس با حفظ شرط‌ها نتیجهٔ یکسانی دارد. برای اتصال‌های بیرونی باید سمت حفظ‌شده را نیز بررسی کنیم.

### راه‌حل سوم. ساخت مجموعهٔ میانی

```sql
WITH OrderLines AS
(
    SELECT O.CustomerID, O.OrderID, OD.ProductID, OD.Qty
    FROM dbo.Orders AS O
    JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
)
SELECT C.CustomerID, C.CompanyName,
       COUNT(DISTINCT L.OrderID) AS NumOrders,
       SUM(L.Qty) AS TotalQuantity
FROM dbo.Customers AS C
JOIN OrderLines AS L ON C.CustomerID = L.CustomerID
WHERE C.State = N'تهران'
GROUP BY C.CustomerID, C.CompanyName
ORDER BY C.CustomerID;
```

داخل CTE دو منبع سفارش و قلم را به هم وصل کرده‌ایم. بیرون از CTE به ستون‌های خروجی آن با نام L دسترسی داریم. نام‌های O و OD فقط داخل تعریف CTE معتبرند. اگر بخواهیم ستون دیگری را بیرون بخوانیم، باید آن را در خروجی مجموعهٔ میانی قرار بدهیم.

### ترتیب منطقی و اجرای فیزیکی

اعتبار نام‌ها هنگام بررسی ساختار پرس‌وجو تعیین می‌شود. پس از آن، بهینه‌ساز SQL Server ممکن است ترتیب دسترسی به جدول‌ها را تغییر دهد. از روی ترتیب نوشته‌شده در FROM نمی‌توان نتیجه گرفت کدام جدول حتماً زودتر خوانده می‌شود.

در SSMS طرح اجرا را با Ctrl+M فعال کن و دو شکل اول را اجرا کن. در هر عملگر اتصال، تعداد سطرهای واقعی و ستون‌های شرط را بررسی کن. حتی اگر طرح‌های اجرا متفاوت باشند، انتظار داریم خروجی این دو پرس‌وجو برابر باشد.

## ۱۳. گزارش سفارش‌های استان تهران

در این بخش یک مجموعهٔ ثابت را از سه زاویه بررسی می‌کنیم. ابتدا قلم‌های خرید را می‌بینیم، سپس تعداد کالا را برای هر سفارش به دست می‌آوریم و در پایان خلاصهٔ هر شرکت را می‌سازیم.

### گام اول. انتخاب قلم‌های سفارش

```sql
SELECT C.CustomerID, C.CompanyName, O.OrderID, OD.ProductID, OD.Qty
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON O.CustomerID = C.CustomerID
JOIN dbo.OrderDetails AS OD ON OD.OrderID = O.OrderID
WHERE C.State = N'تهران'
ORDER BY C.CustomerID, O.OrderID, OD.ProductID;
```

خروجی 364 سطر دارد. هر سطر یک قلم است. در این مرحله هنوز هیچ گروه‌بندی انجام نشده است. برای بررسی اختلاف در یک گزارش، ابتدا همین سطح را ببین و سپس به سراغ جمع‌ها برو.

### گام دوم. مجموع تعداد واحد برای هر سفارش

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

اکنون 132 سطر داریم. هر سفارش یک سطر دارد و تعداد تمام اقلام آن در ستون Quantity جمع شده است. بخشی از خروجی را در جدول زیر می‌بینی.

| مشتری | سفارش | تعداد واحد |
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
| 89 | 10904 | 50 |
| 89 | 11032 | 90 |
| 89 | 11066 | 80 |

برای شرکت اول، مجموع 38، 20، 21، 17، 18 و 60 برابر 174 است. شرکت دوم در چهار سفارش 63 واحد خرید داشته است. سه سطر شرکت 89 در جدول بالا تنها بخشی از سفارش‌های آن شرکت هستند.

### گام سوم. خلاصهٔ شرکت‌ها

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

| شناسه | شرکت | سفارش | واحد کالا |
|---:|---|---:|---:|
| 1 | IR- AA | 6 | 174 |
| 2 | IR- AB | 4 | 63 |
| 12 | IR- AL | 6 | 115 |
| 15 | IR- AO | 5 | 133 |
| 27 | IR- BA | 6 | 54 |
| 37 | IR- BK | 19 | 1684 |
| 44 | IR- BR | 15 | 794 |
| 50 | IR- BX | 7 | 320 |
| 61 | IR- CI | 9 | 394 |
| 71 | IR- CS | 31 | 4958 |
| 74 | IR- CV | 4 | 48 |
| 79 | IR- DA | 6 | 253 |
| 89 | IR- DK | 14 | 1063 |
| مجموع | 13 شرکت | 132 | 10053 |

برای رسیدن به سطح شرکت، OrderID را از کلید گروه کنار گذاشتیم. اما در تابع شمارش هنوز به آن نیاز داریم. هر شمارهٔ سفارش ممکن است چند بار در سطرهای یک شرکت وجود داشته باشد. DISTINCT داخل COUNT هر شماره را یک بار حساب می‌کند.

### چهار شاخص متفاوت برای یک شرکت

```sql
SELECT C.CustomerID,
       COUNT(*) AS Lines,
       COUNT(DISTINCT O.OrderID) AS OrdersCount,
       COUNT(DISTINCT OD.ProductID) AS DifferentProducts,
       SUM(OD.Qty) AS Units
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON O.CustomerID = C.CustomerID
JOIN dbo.OrderDetails AS OD ON OD.OrderID = O.OrderID
WHERE C.CustomerID = 1
GROUP BY C.CustomerID;
```

برای شرکت 1 تعداد سطرهای اقلام 12، تعداد سفارش‌ها 6 و تعداد واحدها 174 است. ستون DifferentProducts مقدار 11 دارد. یک محصول در دو سفارش مستقل، دو قلم و یک محصول یکتا محسوب می‌شود.

اگر بخواهیم نام محصول را هم به این گزارش اضافه کنیم، باید تصمیم بگیریم آیا می‌خواهیم گزارش به سطح شرکت و محصول تغییر کند. اضافه کردن ProductName به GROUP BY تعداد گروه‌ها را تغییر می‌دهد و هر سفارش دارای چند محصول ممکن است در چند گروه دیده شود.

### چرا 139 سفارش شهر تهران با 132 سفارش استان تهران فرق دارد؟

```sql
SELECT C.CustomerID, C.City, C.State, COUNT(*) AS Num
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
WHERE C.City = N'تهران'
  AND (C.State IS NULL OR C.State <> N'تهران')
GROUP BY C.CustomerID, C.City, C.State;
```

مشتری 6 با هفت سفارش در شهر تهران است و مقدار استان او NULL است. شرط C.State = N'تهران' برای این مشتری UNKNOWN می‌شود. آن هفت سفارش در گزارش شهر حضور دارند و در گزارش استان حذف می‌شوند.

برای رفع چنین اختلافی اول ستون فیلتر را بررسی کن. دو گزارش با عنوان ظاهراً مشابه ممکن است جامعهٔ متفاوتی داشته باشند.

## ۱۴. جمع هزینهٔ حمل بدون دوباره‌شماری

در جدول Orders، هزینهٔ حمل یک ویژگی سفارش است. در جدول OrderDetails، تعداد یک ویژگی قلم است. پس از پیوند این دو جدول، هزینهٔ حمل به تعداد اقلام تکرار می‌شود.

```sql
SELECT O.OrderID, COUNT(*) AS Lines,
       SUM(OD.Qty) AS Units,
       MIN(O.Freight) AS FreightForOneOrder,
       SUM(O.Freight) AS RepeatedFreight
FROM dbo.Orders AS O
JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
WHERE O.OrderID = 10643
GROUP BY O.OrderID;
```

سفارش 10643 سه قلم دارد. هزینهٔ حمل ثبت‌شده 29.46 است. جمع مستقیم هزینهٔ حمل روی سه سطر 88.38 می‌شود. در گروه یک سفارش، MIN همان مقدار ثبت‌شده را برمی‌گرداند چون هزینهٔ حمل در هر سه سطر یکسان است. اگر گروه را به مشتری تغییر بدهیم، MIN فقط کمترین هزینهٔ حمل بین سفارش‌های مشتری را برمی‌گرداند.

### راه‌حل. اول تجمیع اقلام برای هر سفارش

```sql
WITH PerOrder AS
(
    SELECT OrderID, SUM(Qty) AS Units
    FROM dbo.OrderDetails
    GROUP BY OrderID
)
SELECT C.CustomerID, C.CompanyName,
       COUNT(O.OrderID) AS NumOrders,
       SUM(D.Units) AS TotalQuantity,
       SUM(O.Freight) AS FreightTotal
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
JOIN PerOrder AS D ON D.OrderID = O.OrderID
WHERE C.State = N'تهران'
GROUP BY C.CustomerID, C.CompanyName
ORDER BY C.CustomerID;
```

در مجموعهٔ PerOrder به ازای هر شمارهٔ سفارش یک سطر داریم. پس از اتصال، هر هزینهٔ حمل یک بار حضور دارد. برای مشتری 1 تعداد سفارش 6، تعداد واحدها 174 و مجموع هزینهٔ حمل 225.58 است.

اگر سفارش بدون قلم هم باید در گزارش دیده شود، اتصال به PerOrder را به LEFT JOIN تغییر بده و برای تعداد واحدها دربارهٔ معنای NULL تصمیم بگیر. برای گزارش «تعداد واحد ثبت‌شده» می‌توانیم نبود قلم را صفر حساب کنیم. برای گزارش «سفارش ناقص» لازم است نبود قلم را جداگانه نشان دهیم.

### چرا SUM با DISTINCT مناسب نیست؟

```sql
SELECT SUM(Freight) AS RealTotal,
       SUM(DISTINCT Freight) AS DistinctAmounts
FROM (VALUES (101, 20), (102, 20), (103, 30)) AS O(OrderID, Freight);
```

مجموع واقعی 70 است. دو سفارش جداگانه هر کدام 20 واحد هزینه داشته‌اند. با DISTINCT فقط 20 و 30 باقی می‌مانند و جمع 50 می‌شود. برای جلوگیری از دوباره‌شماری، باید سفارش را با شناسهٔ خودش یکتا کنیم.

### کنترل مستقل هزینهٔ حمل

```sql
SELECT COUNT(*) AS NumOrders, SUM(O.Freight) AS FreightTotal
FROM dbo.Orders AS O
WHERE O.CustomerID = 1;
```

خروجی مستقیم جدول سفارش باید با نتیجهٔ گزارش تجمیع‌شده برای مشتری 1 برابر باشد. در این داده همهٔ سفارش‌ها قلم دارند. در دادهٔ دیگر، اگر گزارش فقط سفارش‌های دارای قلم را شامل می‌شود، کنترل مستقل هم باید همین شرط را داشته باشد.

## ۱۵. چند جدول و چند شرط در یک اتصال

تا اینجا در هر مرحله، جدول تازه را با یک منبع قبلی مرتبط کردیم. اما گاهی یک جدول تازه باید هم‌زمان با دو منبع قبلی سازگار باشد. مثال انبار را با سه جدول کوچک بررسی می‌کنیم.

| جدول | هر سطر | ستون‌های مهم |
|---|---|---|
| Product | شناسنامهٔ محصول | ProductID، ProductNumber، ReorderPoint |
| TransactionHistory | یک رویداد مربوط به محصول | ProductID، ReferenceOrderLineID، TransactionDate، Quantity |
| ProductDocument | یک سند مربوط به محصول | ProductID، DocumentNode، ModifiedDate |

ProductID شناسهٔ عددی محصول است. ProductNumber کد قابل نمایش به کاربر است. ReorderPoint نقطهٔ سفارش مجدد است. مقدار 750 به معنی موجودی فعلی انبار نیست. برای تعیین نیاز به سفارش مجدد، موجودی واقعی و قواعد انبار نیز لازم‌اند.

در جدول تراکنش، ReferenceOrderLineID شمارهٔ ردیف مرجع است. در دادهٔ نمونه همهٔ ردیف‌ها این مقدار را برابر 1 دارند. برای شناسایی یکتای محصول نمی‌توان از این مقدار استفاده کرد.

### ساخت جدول‌ها با دادهٔ کامل

سه جدول موقت زیر مستقل از جدول‌های فروش هستند. نام آن‌ها را با پیشوند # مشخص کرده‌ایم تا تمرین روی جدول‌های دائمی اثر نگذارد.

```sql
DROP TABLE IF EXISTS #ProductDocument, #TransactionHistory, #Product;

CREATE TABLE #Product
(
    ProductID int NOT NULL PRIMARY KEY,
    ProductNumber nvarchar(25) NOT NULL,
    ReorderPoint smallint NOT NULL
);

CREATE TABLE #TransactionHistory
(
    ProductID int NOT NULL,
    ReferenceOrderLineID int NOT NULL,
    TransactionDate datetime NOT NULL,
    Quantity int NOT NULL
);

CREATE TABLE #ProductDocument
(
    ProductID int NOT NULL,
    DocumentNode varchar(20) NOT NULL,
    ModifiedDate datetime NOT NULL
);

SELECT * FROM #Product;
SELECT * FROM #TransactionHistory;
SELECT * FROM #ProductDocument;
```

سه SELECT در این مرحله ستون‌ها را نمایش می‌دهند و هیچ سطری ندارند. حالا داده‌ها را وارد می‌کنیم.

```sql
INSERT INTO #Product (ProductID, ProductNumber, ReorderPoint)
VALUES
    (1, N'AR-53811', 750),
    (2, N'BA-8327', 750),
    (323, N'CR-9981', 750),
    (325, N'DC-8732', 750),
    (326, N'DC-9824', 750),
    (341, N'FW-1000', 750),
    (342, N'FW-1200', 750),
    (343, N'FW-1400', 750),
    (344, N'FW-3400', 750),
    (345, N'FW-3800', 750),
    (346, N'FW-5160', 750),
    (347, N'FW-5800', 750),
    (348, N'FW-7160', 750),
    (349, N'FW-9160', 750),
    (359, N'HJ-1213', 750),
    (360, N'HJ-1220', 750),
    (361, N'HJ-1420', 750);

INSERT INTO #TransactionHistory
    (ProductID, ReferenceOrderLineID, TransactionDate, Quantity)
VALUES
    (2, 1, '2013-08-04T00:00:00.000', 1),
    (1, 1, '2013-08-04T00:00:00.000', 13),
    (323, 1, '2013-08-05T00:00:00.000', 7),
    (344, 1, '2013-08-08T00:00:00.000', 3);

INSERT INTO #ProductDocument (ProductID, DocumentNode, ModifiedDate)
VALUES
    (1, '0x6AC0', '2013-12-29T13:51:58.103'),
    (2, '0x6AC0', '2013-12-29T13:51:58.103'),
    (361, '0x6AC0', '2013-12-29T13:51:58.103');

SELECT * FROM #Product ORDER BY ProductID;
SELECT * FROM #TransactionHistory ORDER BY ProductID;
SELECT * FROM #ProductDocument ORDER BY ProductID;
```

حرف T میان تاریخ و ساعت، قالب زمانی را روشن می‌کند. مقدار DocumentNode در این تمرین از نوع varchar است و به صورت متن ذخیره می‌شود. ظاهر شبیه عدد هگزادسیمال باعث نمی‌شود نوع ستون به دادهٔ دودویی تبدیل شود.

### پیش‌بینی بدون اجرای JOIN

| شناسه | دارای شناسنامه | دارای تراکنش | دارای سند |
|---:|---|---|---|
| 1 | بله | بله | بله |
| 2 | بله | بله | بله |
| 323 | بله | بله | خیر |
| 344 | بله | بله | خیر |
| 361 | بله | خیر | بله |
| 12 شناسهٔ دیگر | بله | خیر | خیر |

فهرست شناسنامه‌ها 17 عضو دارد. چهار محصول تراکنش دارند و سه محصول سند دارند. دو محصول در هر سه فهرست وجود دارند. در این داده هر کدام از آن دو محصول دقیقاً یک سند و یک تراکنش دارند.

### مرحلهٔ اول. اتصال تراکنش و سند

```sql
SELECT T.ProductID AS TransactionProduct, D.ProductID AS DocumentProduct,
       T.Quantity, D.DocumentNode
FROM #TransactionHistory AS T
INNER JOIN #ProductDocument AS D
    ON D.ProductID = T.ProductID
ORDER BY T.ProductID;
```

از 4 ضرب در 3 یعنی 12 جفت ممکن، تنها دو جفت شناسهٔ یکسان دارند. این مرحله اطلاعات تراکنش و سند محصولات 1 و 2 را کنار هم قرار می‌دهد. هنوز نام یا شمارهٔ محصول را نداریم.

### مرحلهٔ دوم. اتصال شناسنامه با دو شرط

```sql
SELECT P.ProductID, P.ProductNumber, P.ReorderPoint,
       T.TransactionDate, D.DocumentNode
FROM #TransactionHistory AS T
INNER JOIN #ProductDocument AS D
    ON D.ProductID = T.ProductID
INNER JOIN #Product AS P
    ON T.ProductID = P.ProductID
   AND D.ProductID = P.ProductID
ORDER BY P.ProductID;
```

| محصول | شمارهٔ محصول | نقطهٔ سفارش | تاریخ تراکنش | سند |
|---:|---|---:|---|---|
| 1 | AR-53811 | 750 | 2013-08-04 | 0x6AC0 |
| 2 | BA-8327 | 750 | 2013-08-04 | 0x6AC0 |

در ON دوم، نام‌های T و D هر دو در دسترس هستند. شرط اول می‌گوید محصول تراکنش با شناسنامه یکسان باشد. شرط دوم می‌گوید محصول سند هم با همان شناسنامه یکسان باشد. هیچ محصولی نباید شناسنامهٔ محصول دیگری را دریافت کند.

### آیا هر دو شرط در ON دوم ضروری‌اند؟

در این نمونه، اتصال اول فقط جفت‌هایی را نگه می‌دارد که T.ProductID و D.ProductID برابرند. اگر در مرحلهٔ دوم T.ProductID با P.ProductID برابر باشد، D.ProductID هم با P.ProductID برابر است. بنابراین در این زنجیرهٔ خاص، شرط دوم نتیجه را تغییر نمی‌دهد.

```sql
SELECT P.ProductID, P.ProductNumber, P.ReorderPoint,
       T.TransactionDate, D.DocumentNode
FROM #TransactionHistory AS T
JOIN #ProductDocument AS D ON D.ProductID = T.ProductID
JOIN #Product AS P ON P.ProductID = T.ProductID
ORDER BY P.ProductID;
```

این استدلال به برابری مرحلهٔ اول وابسته است. در نمونهٔ بعد شرط مرحلهٔ اول را تغییر می‌دهیم و می‌بینیم چرا نمی‌توان به‌طور کلی یکی از شرط‌ها را حذف کرد.

### مسیر جایگزین از شناسنامه به دو جدول فرزند

```sql
SELECT P.ProductID, P.ProductNumber, P.ReorderPoint,
       T.TransactionDate, D.DocumentNode
FROM #Product AS P
JOIN #TransactionHistory AS T ON T.ProductID = P.ProductID
JOIN #ProductDocument AS D ON D.ProductID = P.ProductID
ORDER BY P.ProductID;
```

همان دو محصول به دست می‌آیند. این شکل برای کسی که شناسنامه را مبنای گزارش می‌داند خواناست. در هر مرحله یک منبع جدید به همان شناسهٔ اصلی وصل می‌شود.

## ۱۶. تفاوت دو نوع رابطهٔ سه‌جدولی

در یک مسئله، هر سه جدول دربارهٔ یک شناسهٔ مشترک صحبت می‌کنند. در مسئله‌ای دیگر، جدول مرکزی دو شناسهٔ متفاوت دارد که هر کدام به یک جدول جداگانه اشاره می‌کنند. تشخیص این دو ساختار به نوشتن شرط درست کمک می‌کند.

### حالت اول. شناسهٔ مشترک

در مثال انبار هر سه جدول ProductID دارند. می‌خواهیم محصولی را پیدا کنیم که در هر سه منبع حضور دارد.

```sql
SELECT ProductID FROM #Product
INTERSECT
SELECT ProductID FROM #TransactionHistory
INTERSECT
SELECT ProductID FROM #ProductDocument;
```

خروجی 1 و 2 است. INTERSECT شناسه‌های مشترک را به شکل یکتا برمی‌گرداند. برای گزارش صرفاً شناسه‌ها مناسب است. اگر به زمان هر تراکنش و نام سند نیاز داشته باشیم، باید اطلاعات متناظر را هم بخوانیم.

### حالت دوم. دو رابطهٔ مستقل

در جدول Orders شناسهٔ مشتری و شناسهٔ کارمند داریم. یکی به Customers و دیگری به Employees اشاره می‌کند.

```sql
SELECT O.OrderID, C.CompanyName,
       E.FirstName, E.LastName,
       O.CustomerID, O.EmployeeID
FROM dbo.Orders AS O
JOIN dbo.Customers AS C ON C.CustomerID = O.CustomerID
JOIN dbo.Employees AS E ON E.EmployeeID = O.EmployeeID
WHERE O.OrderID IN (10248, 10643)
ORDER BY O.OrderID;
```

در سفارش 10248 مشتری 85 و کارمند 5 داریم. در سفارش 10643 مشتری 1 و کارمند 6 داریم. دو رابطه به یک سفارش مربوط‌اند، ولی CustomerID و EmployeeID در دو فضای شناسهٔ متفاوت تعریف شده‌اند.

اگر شرط C.CustomerID = E.EmployeeID را به این اتصال اضافه کنیم، تنها سفارش‌هایی می‌مانند که شمارهٔ مشتری و کارمند به صورت اتفاقی یکسان است. این برابری هیچ معنای تجاری در مسئلهٔ ما ندارد.

### نمونه‌ای که هر دو شرط در ON دوم لازم‌اند

سازمان برای هر شعبه و هر نوع محصول، نرخ جداگانه‌ای تعریف می‌کند. جدول سفارش شامل شعبه و شمارهٔ سفارش است و اقلام، نوع محصول را نگه می‌دارند. نرخ باید با شعبهٔ سفارش و نوع محصول قلم هم‌زمان سازگار باشد.

```sql
SELECT O.OrderID, O.BranchID, L.ProductID, L.Qty, R.UnitPrice,
       L.Qty * R.UnitPrice AS LineTotal
FROM (VALUES (101, 1), (102, 2)) AS O(OrderID, BranchID)
JOIN (VALUES (101, 7, 2), (101, 8, 1), (102, 7, 3))
    AS L(OrderID, ProductID, Qty)
    ON O.OrderID = L.OrderID
JOIN (VALUES (1, 7, 100), (1, 8, 120), (2, 7, 90), (2, 8, 110))
    AS R(BranchID, ProductID, UnitPrice)
    ON R.BranchID = O.BranchID
   AND R.ProductID = L.ProductID
ORDER BY O.OrderID, L.ProductID;
```

| سفارش | شعبه | محصول | تعداد | نرخ | مبلغ |
|---:|---:|---:|---:|---:|---:|
| 101 | 1 | 7 | 2 | 100 | 200 |
| 101 | 1 | 8 | 1 | 120 | 120 |
| 102 | 2 | 7 | 3 | 90 | 270 |

در اتصال دوم، BranchID از نقش O و ProductID از نقش L می‌آید. این دو شرط اطلاعات مستقل دارند. اگر شرط شعبه حذف شود، محصول 7 در سفارش 101 هم نرخ 100 و هم نرخ 90 می‌گیرد. اگر شرط محصول حذف شود، همان قلم هر دو نرخ شعبهٔ 1 را می‌گیرد.

در هر دو حالت تعداد خروجی از 3 به 6 می‌رسد. مبلغ صحیح 590 است. با حذف شرط شعبه، مجموع 1180 می‌شود. با حذف شرط محصول، مجموع 1260 می‌شود. برای کنترل صحت، باید هم تعداد سطرها و هم مقادیر را آزمایش کنیم.

### وقتی کلید جدول تازه سه جزء دارد

فرض کن نرخ‌ها در طول زمان تغییر می‌کنند. در این حالت شعبه و محصول به‌تنهایی دیگر کافی نیست. باید اعتبار زمانی نرخ را نیز بررسی کنیم. نمونهٔ زیر یک قلم را به قیمتی متصل می‌کند که در تاریخ سفارش معتبر بوده است.

```sql
SELECT O.OrderID, L.ProductID, O.OrderDate, R.UnitPrice
FROM (VALUES (101, 1, CONVERT(date, '20250201')))
    AS O(OrderID, BranchID, OrderDate)
JOIN (VALUES (101, 7)) AS L(OrderID, ProductID)
    ON L.OrderID = O.OrderID
JOIN (VALUES
    (1, 7, CONVERT(date, '20250101'), CONVERT(date, '20250201'), 100),
    (1, 7, CONVERT(date, '20250201'), CONVERT(date, '20250301'), 110)
) AS R(BranchID, ProductID, ValidFrom, ValidTo, UnitPrice)
    ON R.BranchID = O.BranchID
   AND R.ProductID = L.ProductID
   AND O.OrderDate >= R.ValidFrom
   AND O.OrderDate < R.ValidTo;
```

قیمت 110 انتخاب می‌شود. شرط زمانی از نوع غیرمساوی است و همراه با دو شرط برابری در یک ON آمده است. اگر روز اول فوریه در هر دو بازه گنجانده شود، دو نرخ برای یک قلم خواهیم داشت.

## ۱۷. چرا یک محصول با چند سند و تراکنش تکرار می‌شود؟

در دادهٔ اولیه هر محصول مشترک تنها یک تراکنش و یک سند دارد. ممکن است از نتیجهٔ دو سطری نتیجه بگیریم که اتصال سه‌جدولی همیشه هر محصول را یک بار برمی‌گرداند. برای آزمایش این فرض، دادهٔ بیشتری را موقتاً با UNION ALL به مجموعهٔ میانی اضافه می‌کنیم.

### آزمایش بدون تغییر دادهٔ پایه

```sql
WITH T AS
(
    SELECT ProductID, Quantity FROM #TransactionHistory
    UNION ALL
    SELECT 1, 5
    UNION ALL
    SELECT 1, 2
),
D AS
(
    SELECT ProductID, DocumentNode FROM #ProductDocument
    UNION ALL
    SELECT 1, 'DOC-02'
)
SELECT P.ProductID, T.Quantity, D.DocumentNode
FROM #Product AS P
JOIN T ON T.ProductID = P.ProductID
JOIN D ON D.ProductID = P.ProductID
WHERE P.ProductID = 1
ORDER BY T.Quantity, D.DocumentNode;
```

محصول 1 حالا سه تراکنش با تعدادهای 13، 5 و 2 و دو سند دارد. هر تراکنش با هر سند همان محصول جفت می‌شود.

| محصول | تعداد تراکنش | سند |
|---:|---:|---|
| 1 | 2 | 0x6AC0 |
| 1 | 2 | DOC-02 |
| 1 | 5 | 0x6AC0 |
| 1 | 5 | DOC-02 |
| 1 | 13 | 0x6AC0 |
| 1 | 13 | DOC-02 |

اگر این شش سطر را برای بررسی ارتباط همهٔ سندها و رویدادها بخواهیم، نتیجه درست است. اگر هدف محاسبهٔ تعداد واحدهای تراکنش باشد، جمع خام 40 می‌دهد. مقدار واقعی 20 است. هر تراکنش دو بار شمرده شده است.

### راه‌حل اول. فقط وجود هر دو رابطه را بررسی کنیم

```sql
SELECT P.ProductID, P.ProductNumber, P.ReorderPoint
FROM #Product AS P
WHERE EXISTS
(
    SELECT 1 FROM #TransactionHistory AS T
    WHERE T.ProductID = P.ProductID
)
AND EXISTS
(
    SELECT 1 FROM #ProductDocument AS D
    WHERE D.ProductID = P.ProductID
)
ORDER BY P.ProductID;
```

برای هر محصول دو سؤال می‌پرسیم. آیا حداقل یک تراکنش وجود دارد؟ آیا حداقل یک سند وجود دارد؟ اگر هر دو پاسخ مثبت باشند، همان سطر شناسنامه برمی‌گردد. چون ProductID در شناسنامه یکتاست، هر محصول حداکثر یک بار دیده می‌شود.

عدد 1 در SELECT داخلی فقط برای بیان وجود یک سطر است. حتی اگر چند سند پیدا شود، شرط EXISTS همان پاسخ درست را می‌دهد.

### راه‌حل دوم. هر تراکنش را یک بار نشان بدهیم

```sql
SELECT P.ProductID, P.ProductNumber,
       T.TransactionDate, T.Quantity
FROM #Product AS P
JOIN #TransactionHistory AS T ON T.ProductID = P.ProductID
WHERE EXISTS
(
    SELECT 1
    FROM #ProductDocument AS D
    WHERE D.ProductID = P.ProductID
)
ORDER BY P.ProductID, T.TransactionDate;
```

این بار هر تراکنش یک سطر دارد. شرط سند صرفاً یک فیلتر است. اگر محصول 1 سه تراکنش و دو سند داشته باشد، همین الگو سه سطر برای آن محصول می‌دهد.

### راه‌حل سوم. خلاصهٔ مستقل تراکنش‌ها و سندها

```sql
WITH T AS
(
    SELECT ProductID, Quantity FROM #TransactionHistory
    UNION ALL SELECT 1, 5
    UNION ALL SELECT 1, 2
),
D AS
(
    SELECT ProductID, DocumentNode FROM #ProductDocument
    UNION ALL SELECT 1, 'DOC-02'
),
TransactionSummary AS
(
    SELECT ProductID, COUNT(*) AS TransactionCount,
           SUM(Quantity) AS TotalQuantity
    FROM T
    GROUP BY ProductID
),
DocumentSummary AS
(
    SELECT ProductID, COUNT(*) AS DocumentCount
    FROM D
    GROUP BY ProductID
)
SELECT P.ProductID, P.ProductNumber,
       TS.TransactionCount, TS.TotalQuantity, DS.DocumentCount
FROM #Product AS P
JOIN TransactionSummary AS TS ON TS.ProductID = P.ProductID
JOIN DocumentSummary AS DS ON DS.ProductID = P.ProductID
ORDER BY P.ProductID;
```

| محصول | تعداد تراکنش | مجموع تعداد | تعداد سند |
|---:|---:|---:|---:|
| 1 | 3 | 20 | 2 |
| 2 | 1 | 1 | 1 |

هر مجموعهٔ خلاصه به ازای هر محصول یک سطر دارد. در زمان اتصال دیگر ترکیب سه تراکنش با دو سند ساخته نمی‌شود. این روش برای گزارش پرداخت‌ها و اقلام سفارش، تماس‌ها و تیکت‌های مشتری یا دوره‌ها و گواهی‌های دانشجو هم کاربرد دارد.

### راه‌حل چهارم. فقط آخرین سند هر محصول

گاهی گزارش باید کنار هر تراکنش نام آخرین سند محصول را نشان دهد. قبل از اتصال، یک سند را طبق قاعدهٔ مشخص انتخاب می‌کنیم.

```sql
SELECT P.ProductID, T.TransactionDate, T.Quantity,
       Latest.DocumentNode, Latest.ModifiedDate
FROM #Product AS P
JOIN #TransactionHistory AS T ON T.ProductID = P.ProductID
CROSS APPLY
(
    SELECT TOP (1) D.DocumentNode, D.ModifiedDate
    FROM #ProductDocument AS D
    WHERE D.ProductID = P.ProductID
    ORDER BY D.ModifiedDate DESC, D.DocumentNode DESC
) AS Latest
ORDER BY P.ProductID, T.TransactionDate;
```

برای هر سطر سمت چپ، بخش داخل APPLY سندهای همان محصول را بررسی می‌کند. با TOP (1) تنها یک سطر به خروجی اضافه می‌شود. اگر سندی وجود نداشته باشد، CROSS APPLY آن تراکنش را حذف می‌کند. با OUTER APPLY تراکنش حفظ می‌شود و ستون‌های سند خالی خواهند بود.

در زمان برابر، نام سند برای شکستن تساوی استفاده شده است. اگر در سامانهٔ واقعی چند سند هم‌نام و هم‌زمان داریم، شناسهٔ یکتای نسخه را نیز به ترتیب اضافه می‌کنیم. اگر هدف سند معتبر در لحظهٔ تراکنش باشد، باید تاریخ سند را با زمان تراکنش مقایسه کنیم. در دادهٔ نمونه اسناد دسامبر بعد از تراکنش‌های اوت ثبت شده‌اند.

## ۱۸. گزارش وضعیت تمام محصولات

اکنون می‌خواهیم برای هر 17 محصول بدانیم تراکنش یا سند دارد یا خیر. حتی محصولاتی که هیچ‌کدام را ندارند باید در گزارش باقی بمانند.

```sql
WITH StatusByProduct AS
(
    SELECT P.ProductID, P.ProductNumber,
           CASE WHEN EXISTS
           (
               SELECT 1 FROM #TransactionHistory AS T
               WHERE T.ProductID = P.ProductID
           ) THEN 1 ELSE 0 END AS HasTransaction,
           CASE WHEN EXISTS
           (
               SELECT 1 FROM #ProductDocument AS D
               WHERE D.ProductID = P.ProductID
           ) THEN 1 ELSE 0 END AS HasDocument
    FROM #Product AS P
)
SELECT ProductID, ProductNumber, HasTransaction, HasDocument,
       CASE
           WHEN HasTransaction = 1 AND HasDocument = 1 THEN N'هر دو'
           WHEN HasTransaction = 1 THEN N'فقط تراکنش'
           WHEN HasDocument = 1 THEN N'فقط سند'
           ELSE N'هیچ‌کدام'
       END AS ProductStatus
FROM StatusByProduct
ORDER BY ProductID;
```

در مرحلهٔ اول وضعیت هر رابطه را جداگانه محاسبه کردیم. در مرحلهٔ دوم با CASE یک برچسب قابل نمایش ساختیم. شرط هر دو را اول نوشته‌ایم تا محصول دارای هر دو رابطه در شاخهٔ فقط تراکنش قرار نگیرد.

| وضعیت | شناسه‌های نمونه | تعداد |
|---|---|---:|
| هر دو | 1 و 2 | 2 |
| فقط تراکنش | 323 و 344 | 2 |
| فقط سند | 361 | 1 |
| هیچ‌کدام | 325 و 326 و ده محصول دیگر | 12 |

### گزارش استثنا برای انباردار

```sql
SELECT P.ProductID, P.ProductNumber
FROM #Product AS P
WHERE EXISTS
(
    SELECT 1 FROM #TransactionHistory AS T
    WHERE T.ProductID = P.ProductID
)
AND NOT EXISTS
(
    SELECT 1 FROM #ProductDocument AS D
    WHERE D.ProductID = P.ProductID
)
ORDER BY P.ProductID;
```

محصولات 323 و 344 تراکنش دارند ولی سند ندارند. این دو سطر می‌توانند مبنای پیگیری واحد مستندسازی باشند.

برای پیدا کردن محصولاتی که سند دارند ولی تراکنش ندارند، جای EXISTS و NOT EXISTS را عوض کن. تنها محصول 361 برمی‌گردد.

### خطای رایج هنگام اتصال دو جدول اختیاری

```sql
SELECT P.ProductID, T.Quantity, D.DocumentNode
FROM #Product AS P
LEFT JOIN #TransactionHistory AS T ON T.ProductID = P.ProductID
LEFT JOIN #ProductDocument AS D ON D.ProductID = T.ProductID
WHERE P.ProductID IN (1, 323, 361);
```

در محصول 361 تراکنش نداریم. بنابراین T.ProductID خالی است و شرط اتصال سند برقرار نمی‌شود. سند موجود در جدول ProductDocument از دید گزارش پنهان می‌ماند.

```sql
SELECT P.ProductID, T.Quantity, D.DocumentNode
FROM #Product AS P
LEFT JOIN #TransactionHistory AS T ON T.ProductID = P.ProductID
LEFT JOIN #ProductDocument AS D ON D.ProductID = P.ProductID
WHERE P.ProductID IN (1, 323, 361)
ORDER BY P.ProductID;
```

حالا هر دو جدول فرزند مستقیماً به شناسنامه وصل شده‌اند. برای 361 مقدار Quantity خالی است و سند دیده می‌شود. برای 323 مقدار Quantity برابر 7 است و سند خالی است. اگر تعداد سندها و تراکنش‌ها بیشتر شود، خطر چندبرابر شدن سطرها همچنان وجود دارد و باید از روش خلاصه‌سازی مستقل استفاده کنیم.

## ۱۹. روش عملی عیب‌یابی JOIN

### گام اول. فرضیهٔ یکتایی را آزمایش کن

```sql
SELECT ProductID, COUNT(*) AS Copies
FROM #Product
GROUP BY ProductID
HAVING COUNT(*) > 1;
```

در جدول دارای کلید اصلی خروجی خالی است. همین آزمون برای یک فایل وارداتی که هنوز محدودیت یکتایی ندارد مهم است. برای کلید ترکیبی همهٔ اجزای کلید را در GROUP BY قرار بده.

### گام دوم. تعداد همتا را برای هر کلید محاسبه کن

```sql
WITH T AS
(
    SELECT ProductID, COUNT_BIG(*) AS Transactions
    FROM #TransactionHistory
    GROUP BY ProductID
),
D AS
(
    SELECT ProductID, COUNT_BIG(*) AS Documents
    FROM #ProductDocument
    GROUP BY ProductID
)
SELECT P.ProductID,
       COALESCE(T.Transactions, 0) AS TransactionCount,
       COALESCE(D.Documents, 0) AS DocumentCount,
       COALESCE(T.Transactions, 0) * COALESCE(D.Documents, 0) AS ExpectedPairs
FROM #Product AS P
LEFT JOIN T ON P.ProductID = T.ProductID
LEFT JOIN D ON P.ProductID = D.ProductID
ORDER BY P.ProductID;
```

برای محصول 1 و 2 مقدار ExpectedPairs برابر 1 است. بقیه صفر می‌گیرند. این ستون تعداد جفت‌های اتصال داخلی سه‌جدولی را پیش‌بینی می‌کند. فرمول زمانی درست است که دو جدول فرزند تنها بر اساس محصول به یکدیگر مرتبط باشند و هیچ شرط دیگری بین آن‌ها وجود نداشته باشد.

### گام سوم. کلیدهای حذف‌شده را پیدا کن

```sql
SELECT T.ProductID
FROM #TransactionHistory AS T
EXCEPT
SELECT D.ProductID
FROM #ProductDocument AS D;
```

شناسه‌های 323 و 344 خروجی هستند. EXCEPT شناسه‌های موجود در ورودی اول و غایب در ورودی دوم را به شکل یکتا برمی‌گرداند. برای دیدن تمام رویدادهای مربوط به آن دو شناسه به جای شناسهٔ یکتا، از NOT EXISTS روی جدول تراکنش استفاده کن.

### گام چهارم. یک شناسه را ردیابی کن

```sql
SELECT * FROM #Product WHERE ProductID = 1;
SELECT * FROM #TransactionHistory WHERE ProductID = 1;
SELECT * FROM #ProductDocument WHERE ProductID = 1;
```

اگر گزارش نهایی تعداد غیرمنتظره‌ای برای محصول 1 نشان می‌دهد، با این سه خروجی شروع کن. تعداد رکوردهای هر جدول را بررسی کن و شرط‌های اتصال را یکی‌یکی به دادهٔ کوچک اضافه کن.

### گام پنجم. نتیجهٔ دو پیاده‌سازی را مقایسه کن

```sql
WITH A AS
(
    SELECT P.ProductID
    FROM #Product AS P
    WHERE EXISTS
        (SELECT 1 FROM #TransactionHistory AS T WHERE T.ProductID = P.ProductID)
      AND EXISTS
        (SELECT 1 FROM #ProductDocument AS D WHERE D.ProductID = P.ProductID)
),
B AS
(
    SELECT P.ProductID
    FROM #Product AS P
    JOIN #TransactionHistory AS T ON P.ProductID = T.ProductID
    JOIN #ProductDocument AS D ON P.ProductID = D.ProductID
)
SELECT ProductID FROM A
EXCEPT
SELECT ProductID FROM B;
```

خروجی خالی است. برای بررسی اختلاف در جهت دیگر، جای A و B را عوض کن. چون EXCEPT خروجی را یکتا می‌کند، این بررسی فقط حضور شناسه‌ها را کنترل می‌کند. برای تشخیص تعداد تکرار، هر دو طرف را با GROUP BY و COUNT خلاصه کن و تعدادها را هم در مقایسه قرار بده.

### گام ششم. در کار با دادهٔ بزرگ به هزینه توجه کن

در اتصال برابری، وجود ایندکس روی کلیدهای جست‌وجو می‌تواند به یافتن همتا کمک کند. برای نمونه، اگر معمولاً سندهای هر محصول را بر اساس تاریخ می‌خوانیم، ایندکسی با شروع ProductID و سپس ModifiedDate می‌تواند مفید باشد. تصمیم نهایی به حجم داده، تعداد درخواست‌ها و طرح اجرا وابسته است.

اتصال غیرمساوی دو مجموعهٔ بزرگ می‌تواند تعداد بسیار زیادی جفت تولید کند. اگر تنها زوج‌های یک اتاق یا مشتری لازم هستند، آن شرط را هم در ON بنویس. قبل از بهینه‌سازی سرعت، مطمئن شو که شرط‌ها همان جفت‌های مورد نیاز را تولید می‌کنند.

## ۲۰. تمرین‌های تشریحی

قبل از دیدن پاسخ، ابتدا تعداد سطرهای مورد انتظار را بنویس. اگر پاسخ متفاوت بود، به جای افزودن DISTINCT، کلیدهای دو سمت و تعداد همتاها را بررسی کن.

### تمرین ۱. سه نقش در یک جدول

برای پیشنهاد یک گروه سه‌نفره از کارمندان، هر گروه را فقط یک بار نمایش بده. نقش‌های اعضا یکسان هستند.

```sql
SELECT A.EmployeeID AS Member1, B.EmployeeID AS Member2,
       C.EmployeeID AS Member3
FROM dbo.Employees AS A
JOIN dbo.Employees AS B ON A.EmployeeID < B.EmployeeID
JOIN dbo.Employees AS C ON B.EmployeeID < C.EmployeeID
ORDER BY Member1, Member2, Member3;
```

**پاسخ.** 84 گروه. برای سه عضو متفاوت، از شش ترتیب ممکن فقط ترتیب صعودی پذیرفته می‌شود. تعداد گروه‌ها برابر 9 ضرب در 8 ضرب در 7 تقسیم بر 6 است. شرط A کوچک‌تر از C از دو شرط موجود نتیجه می‌شود.

### تمرین ۲. زوج‌های خودی و معکوس

با 12 کارمند، تعداد کل زوج‌ها، زوج‌های بدون فرد با خودش و تیم‌های بدون ترتیب چقدر است؟

**پاسخ.** 144 زوج کامل، 132 زوج جهت‌دار بدون فرد با خودش و 66 تیم بدون ترتیب. تعداد زوج‌های خودی 12 است. برای تیم، از هر دو جهت فقط یکی را نگه می‌داریم.

### تمرین ۳. همکاران یک شهر

همهٔ زوج‌های کارمندان ساکن یک شهر را بدون تکرار نمایش بده.

```sql
SELECT A.City, A.EmployeeID AS FirstID, B.EmployeeID AS SecondID
FROM dbo.Employees AS A
JOIN dbo.Employees AS B
    ON A.City = B.City
   AND A.EmployeeID < B.EmployeeID
ORDER BY A.City, A.EmployeeID, B.EmployeeID;
```

**پاسخ.** 9 زوج داریم. سه نفر در تهران 3 زوج و چهار نفر در کرج 6 زوج می‌سازند. پردیس و شهریار هر کدام یک کارمند دارند و زوجی نمی‌سازند. اگر شهر دو کارمند NULL باشد، برابری شهر برایشان برقرار نمی‌شود.

### تمرین ۴. یافتن مدیر کارمند 7

```sql
SELECT E.FirstName, E.LastName,
       M.FirstName AS ManagerFirstName, M.LastName AS ManagerLastName
FROM dbo.Employees AS E
JOIN dbo.Employees AS M ON M.EmployeeID = E.mgrid
WHERE E.EmployeeID = 7;
```

**پاسخ.** پیمان سلامی به کامران اسماعیلی گزارش می‌دهد. مقدار mgrid در سطر پیمان 5 است. برای خواندن نام مدیر، از نقش M با شناسهٔ 5 استفاده می‌کنیم.

### تمرین ۵. مدیران دارای حداقل دو زیردست

```sql
SELECT M.EmployeeID, M.FirstName, COUNT(E.EmployeeID) AS DirectReports
FROM dbo.Employees AS M
JOIN dbo.Employees AS E ON E.mgrid = M.EmployeeID
GROUP BY M.EmployeeID, M.FirstName
HAVING COUNT(E.EmployeeID) >= 2
ORDER BY M.EmployeeID;
```

**پاسخ.** مدیران 2، 3 و 5 به ترتیب 2، 2 و 3 زیردست مستقیم دارند. شرط تعداد پس از گروه‌بندی بررسی می‌شود.

### تمرین ۶. یک شرط اتصال ناقص

جدول اول برای کلید 10 سه سطر و جدول دوم برای همین کلید چهار سطر دارد. در اتصال برابری چند سطر برای این کلید ساخته می‌شود؟

**پاسخ.** 12 جفت. اگر انتظار چهار سطر داشته باشیم، باید بررسی کنیم آیا سه رکورد طرف اول در واقع متعلق به سه نسخه، سه شعبه یا سه دورهٔ زمانی متفاوت هستند. ممکن است جزء دیگری از کلید لازم باشد.

### تمرین ۷. حذف شرط فیلتر نام خانوادگی

از گزارش نام خانوادگی با الگوی منفی، شرط WHERE را حذف کن. تعداد سطرها چقدر تغییر می‌کند؟

**پاسخ.** از 788 به 830 می‌رسد. 42 سفارش کارمند 5 دوباره وارد گزارش می‌شود. حذف شرط فیلتر نام، رابطهٔ کارمند و سفارش را تغییر نمی‌دهد.

### تمرین ۸. نام خانوادگی دارای «ا» در هر موقعیت

```sql
SELECT EmployeeID, LastName
FROM dbo.Employees
WHERE LastName LIKE N'%ا%'
ORDER BY EmployeeID;
```

**پاسخ.** الگو از هر دو طرف درصد دارد. وجود حرف «ا» در هر جای نام کافی است. برای مثال پایدار و اسماعیلی هر دو انتخاب می‌شوند. برای انتخاب نام‌هایی که فقط با این حرف شروع می‌شوند از الگوی N'ا%' استفاده کن.

### تمرین ۹. تشخیص اتصال اشتباه با تعداد سطر درست

دو سفارش داریم. در گزارش اشتباه، سفارش اول دو بار به دو مشتری وصل شده و سفارش دوم حذف شده است. آیا مقایسهٔ تعداد کل خطا را نشان می‌دهد؟

**پاسخ.** خیر. هر دو گزارش دو سطر دارند. با LEFT JOIN از سفارش و گروه‌بندی بر اساس OrderID تعداد همتای هر سفارش را بشمار. برای سفارش اول 2 و برای سفارش دوم صفر به دست می‌آید.

### تمرین ۱۰. شهرهای مرزی

در گزارش شهرها شرط HAVING را از بیشتر از 50 به حداقل 51 تغییر بده. آیا نتیجه فرق می‌کند؟

**پاسخ.** تعداد سفارش عدد صحیح است. هر دو شرط همان شش شهر را انتخاب می‌کنند. اگر شرط را به بیشتر از 51 تغییر بدهیم، یزد با 51 سفارش حذف می‌شود و پنج شهر باقی می‌مانند.

### تمرین ۱۱. شهرهای دارای کمترین تعداد مشتری فعال

```sql
SELECT TOP (1) WITH TIES C.City,
       COUNT(DISTINCT C.CustomerID) AS ActiveCustomers
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
GROUP BY C.City
ORDER BY ActiveCustomers;
```

**پاسخ.** بیرجند، زاهدان، زنجان، شهرکرد و یاسوج هر کدام یک مشتری سفارش‌دهنده دارند. برای مثال زنجان دو سفارش از یک مشتری دارد. سنندج به دلیل نبود سفارش در اتصال داخلی دیده نمی‌شود.

### تمرین ۱۲. آیا دو نام یکسان به معنی دو محصول یکسان است؟

```sql
SELECT ProductName, COUNT(*) AS ProductCount
FROM dbo.Products
GROUP BY ProductName
HAVING COUNT(*) > 1;
```

**پاسخ.** سرشیر دو شناسه دارد. برای گزارش بر اساس محصول، شناسه را در کلید گروه نگه دار. برای گزارش بر اساس عنوان مشترک، گروه‌بندی با نام را آگاهانه انتخاب کن.

### تمرین ۱۳. نقش شرط ترکیبی

در مثال پرونده‌ها فقط شرط ID2 را نگه دار. چند سطر ایجاد می‌شود؟

```sql
SELECT COUNT(*) AS PairCount
FROM #Cases10 AS C
JOIN #Checks10 AS I ON C.ID2 = I.ID2;
```

**پاسخ.** 16 سطر. برای هر شمارهٔ پرونده در دو شعبه یک همتا داریم. شمارهٔ پرونده برای شناسایی مالک به‌تنهایی کافی نیست.

### تمرین ۱۴. پیدا کردن پروندهٔ بدون بازرسی

```sql
SELECT C.ID1, C.ID2, C.Family
FROM #Cases10 AS C
LEFT JOIN #Checks10 AS I ON I.ID1 = C.ID1 AND I.ID2 = C.ID2
WHERE I.Serial IS NULL;
```

**پاسخ.** رضایی با شناسهٔ شعبه 2 و پروندهٔ 20. اگر تنها با شعبه وصل کنیم، بازرسی‌های پروندهٔ پایدار به رضایی نسبت داده می‌شوند و این پرونده از فهرست استثنا حذف می‌شود.

### تمرین ۱۵. بازرسی‌های گمشده

یک بازرسی فرضی برای پروندهٔ 99 شعبهٔ 1 به ورودی اضافه کن. بدون تغییر جدول، آن را در فهرست بازرسی‌های بدون پرونده پیدا کن.

```sql
WITH Checks AS
(
    SELECT ID1, ID2, Serial FROM #Checks10
    UNION ALL
    SELECT 1, 99, 100
)
SELECT I.Serial, I.ID1, I.ID2
FROM Checks AS I
LEFT JOIN #Cases10 AS C ON I.ID1 = C.ID1 AND I.ID2 = C.ID2
WHERE C.ID1 IS NULL;
```

**پاسخ.** فقط سریال 100 برمی‌گردد. با INNER JOIN این سطر پیش از بررسی حذف می‌شد. در مرحلهٔ کنترل کیفیت بهتر است منبعی که احتمال خطا در آن وجود دارد حفظ شود.

### تمرین ۱۶. مرز بازهٔ مبلغ

ردهٔ اول از 0 تا 100 و ردهٔ دوم از 100 تا 200 است. چطور مبلغ 100 را فقط به ردهٔ دوم نسبت بدهیم؟

**پاسخ.** شرط را به شکل Amount >= MinAmount و Amount < MaxAmount بنویس. مرز 100 در بازهٔ اول پذیرفته نمی‌شود و در دوم پذیرفته می‌شود. برای مقدار 200 هم باید بازهٔ بعدی یا قاعدهٔ پایان دامنه تعریف شود.

### تمرین ۱۷. زوج‌های سفارش در یک مشتری

برای مشتری 2 چند زوج سفارش با تاریخ متفاوت و بدون ترتیب معکوس داریم؟

```sql
SELECT A.OrderID AS EarlierOrder, B.OrderID AS LaterOrder
FROM dbo.Orders AS A
JOIN dbo.Orders AS B
    ON A.CustomerID = B.CustomerID
   AND A.OrderDate < B.OrderDate
WHERE A.CustomerID = 2
ORDER BY A.OrderDate, B.OrderDate;
```

**پاسخ.** مشتری 2 چهار سفارش با تاریخ‌های مختلف دارد. شش جفت به دست می‌آید. اگر دو تاریخ برابر بودند، آن دو سفارش با شرط کوچک‌تر جفت نمی‌شدند.

### تمرین ۱۸. تشخیص خطای نام مستعار

در عبارت زیر خطا کجاست؟

```sql
-- نمونهٔ آموزشی خطادار
SELECT C.CompanyName, OD.Qty
FROM dbo.Customers AS C
JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID;
```

**پاسخ.** در ON اول، O هنوز در دسترس نیست. Orders را پیش از OrderDetails معرفی کن یا از OrderDetails شروع کن و سپس به Orders و Customers برس. اگر از همان نام مستعار در SELECT استفاده شود، دامنهٔ کامل FROM در دسترس است.

### تمرین ۱۹. کنترل نام شرکت و مجموع واحدها

در گزارش مشتری 1، تعداد قلم، سفارش، محصول یکتا و واحد را به دست بیاور.

```sql
SELECT COUNT(*) AS Lines, COUNT(DISTINCT O.OrderID) AS OrdersCount,
       COUNT(DISTINCT D.ProductID) AS ProductsCount,
       SUM(D.Qty) AS Units
FROM dbo.Orders AS O
JOIN dbo.OrderDetails AS D ON D.OrderID = O.OrderID
WHERE O.CustomerID = 1;
```

**پاسخ.** 12 قلم، 6 سفارش، 11 محصول متفاوت و 174 واحد. یک شناسهٔ محصول در دو قلم دیده شده است. برای یافتن آن، ProductID را در GROUP BY قرار بده و شرط HAVING COUNT(*) > 1 را اضافه کن.

### تمرین ۲۰. فهرست سفارش‌های با بیش از 50 واحد

```sql
SELECT O.OrderID, SUM(D.Qty) AS Units
FROM dbo.Orders AS O
JOIN dbo.OrderDetails AS D ON D.OrderID = O.OrderID
WHERE O.CustomerID = 1
GROUP BY O.OrderID
HAVING SUM(D.Qty) > 50;
```

**پاسخ.** سفارش 11011 با 60 واحد. چون هدف بررسی مجموع یک سفارش است، شرط مجموع را بعد از گروه‌بندی قرار می‌دهیم.

### تمرین ۲۱. اثر فیلتر زودهنگام

اگر در تمرین قبلی به جای HAVING، شرط D.Qty > 50 را در WHERE قرار بدهیم، چه سؤالی پاسخ داده می‌شود؟

**پاسخ.** تنها قلم‌هایی با تعداد بیش از 50 وارد محاسبه می‌شوند. یک سفارش با دو قلم 30 و 25 واحدی در گزارش مجموع پذیرفته می‌شود، ولی با فیلتر سطری هیچ قلمی از آن باقی نمی‌ماند.

### تمرین ۲۲. محصولات دارای تراکنش بدون سند

```sql
SELECT DISTINCT T.ProductID
FROM #TransactionHistory AS T
LEFT JOIN #ProductDocument AS D ON D.ProductID = T.ProductID
WHERE D.ProductID IS NULL
ORDER BY T.ProductID;
```

**پاسخ.** 323 و 344. DISTINCT در اینجا برای نمایش یک بار هر محصول به کار رفته است. اگر بخواهیم تمام تراکنش‌های فاقد سند را بررسی کنیم، باید مشخصات هر تراکنش را هم نمایش بدهیم.

### تمرین ۲۳. کدام محصولات سند دارند؟

```sql
SELECT P.ProductID, P.ProductNumber
FROM #Product AS P
WHERE EXISTS
(
    SELECT 1 FROM #ProductDocument AS D
    WHERE P.ProductID = D.ProductID
)
ORDER BY P.ProductID;
```

**پاسخ.** محصولات 1، 2 و 361. وجود تراکنش در این سؤال شرط نشده است. با افزودن شرط وجود تراکنش، محصول 361 حذف می‌شود.

### تمرین ۲۴. چندبرابر شدن تعداد

یک محصول چهار تراکنش با تعدادهای 2، 2، 3 و 5 و سه سند دارد. اتصال خام چند سطر و چه مجموعی تولید می‌کند؟

**پاسخ.** 12 سطر. مجموع واقعی 12 واحد است و روی خروجی خام برابر 36 می‌شود. SUM با DISTINCT مقدارهای 2، 3 و 5 را جمع می‌کند و عدد 10 می‌دهد. راه‌حل درست جمع کردن تراکنش‌ها در سطح محصول پیش از پیوند به خلاصهٔ سندهاست.

### تمرین ۲۵. تاریخ سند پیش از تراکنش

می‌خواهیم فقط تراکنش‌هایی را ببینیم که در زمان ثبت، حداقل یک سند برای محصول وجود داشته است.

```sql
SELECT T.ProductID, T.TransactionDate, T.Quantity
FROM #TransactionHistory AS T
WHERE EXISTS
(
    SELECT 1 FROM #ProductDocument AS D
    WHERE D.ProductID = T.ProductID
      AND D.ModifiedDate <= T.TransactionDate
);
```

**پاسخ.** در دادهٔ نمونه هیچ سطری برنمی‌گردد. تراکنش‌ها در اوت 2013 و تاریخ ثبت‌شدهٔ سندها در دسامبر همان سال است. این تمرین ModifiedDate را معیار زمانی فرض کرده است. در پروژهٔ واقعی برای اثبات وجود سند در گذشته باید تاریخ ایجاد یا تاریخچهٔ نسخه‌ها در دسترس باشد.

### تمرین ۲۶. مقایسهٔ مبلغ نرخ‌های دو شعبه

برای سفارش 101 در مثال نرخ‌ها، دو محصول با تعداد 2 و 1 داریم. اگر نرخ‌های شعبهٔ 2 به اشتباه اعمال شود، مجموع چقدر است؟

**پاسخ.** دو واحد محصول 7 با نرخ 90 و یک واحد محصول 8 با نرخ 110، مجموع 290. مبلغ درست شعبهٔ 1 برابر 320 است. یک اتصال ممکن است تعداد سطر درست ولی نرخ اشتباه بدهد. بررسی هر دو ستون کلید لازم است.

### تمرین ۲۷. گزارش نهایی انبار

تمام محصولات را همراه با تعداد تراکنش، مجموع واحدهای تراکنش و تعداد سندها بیاور. محصول بدون فعالیت باید صفر داشته باشد.

```sql
WITH T AS
(
    SELECT ProductID, COUNT(*) AS TransactionCount, SUM(Quantity) AS Units
    FROM #TransactionHistory
    GROUP BY ProductID
),
D AS
(
    SELECT ProductID, COUNT(*) AS DocumentCount
    FROM #ProductDocument
    GROUP BY ProductID
)
SELECT P.ProductID, P.ProductNumber,
       COALESCE(T.TransactionCount, 0) AS TransactionCount,
       COALESCE(T.Units, 0) AS Units,
       COALESCE(D.DocumentCount, 0) AS DocumentCount
FROM #Product AS P
LEFT JOIN T ON T.ProductID = P.ProductID
LEFT JOIN D ON D.ProductID = P.ProductID
ORDER BY P.ProductID;
```

**پاسخ.** 17 سطر. مجموع تعداد تراکنش‌ها 4، مجموع واحدها 24 و تعداد سندها 3 است. محصول 361 یک سند و صفر تراکنش دارد. محصول 323 هفت واحد در یک تراکنش دارد و سند ندارد. محصول 325 در هر سه ستون عدد صفر می‌گیرد.

## ۲۱. جمع‌بندی

اگر بتوانی قبل از نوشتن کوئری به سؤال‌های زیر پاسخ بدهی، برای طراحی اتصال‌های چندجدولی آماده‌ای.

- آیا هر سطر خروجی یک شخص، یک زوج، یک سفارش، یک قلم یا یک محصول است؟
- آیا شرط رابطه به برابری یک ستون، چند ستون یا یک بازه نیاز دارد؟
- آیا همهٔ نام‌های مستعار مورد استفاده در ON همان مرحله در دسترس هستند؟
- آیا یک سطر می‌تواند چند همتا داشته باشد؟ در آن صورت چند سطر باید در گزارش دیده شود؟
- آیا فقط وجود همتا را می‌خواهیم یا باید جزئیات هر همتا را نیز بخوانیم؟
- آیا سفارش، تراکنش یا مبلغی در اثر اتصال چند بار شمرده می‌شود؟
- آیا مشتری یا محصول بدون همتا باید باقی بماند؟
- آیا با یک نمونهٔ کوچک و شمارش مستقل می‌توان درستی نتیجه را بررسی کرد؟

تمرین مهم این جلسه را یک بار بدون نگاه به جزوه انجام بده. از جدول شناسنامهٔ محصول شروع کن و سه گزارش بساز. در اولی فقط محصولات دارای سند و تراکنش را نمایش بده. در دومی تمام جفت‌های سند و تراکنش هر محصول را نشان بده. در سومی تمام محصولات را با تعداد سند و مجموع تراکنش‌ها گزارش کن. سپس یک سند اضافی برای محصول 1 در یک CTE بساز و ببین کدام خروجی باید تغییر کند.

### پاک کردن جدول‌های تمرینی

جدول‌های موقت با پایان اتصال حذف می‌شوند. اگر می‌خواهی در همان پنجره تمرین را دوباره شروع کنی، این دستور را اجرا کن.

```sql
DROP TABLE IF EXISTS #ProductDocument, #TransactionHistory, #Product,
                     #Checks10, #Cases10;
```

## منابع رسمی تکمیلی

- [ساختار FROM و انواع JOIN و APPLY](https://learn.microsoft.com/en-us/sql/t-sql/queries/from-transact-sql)
- [روش‌های اتصال و اجرای فیزیکی در SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins)
- [خطای 4104 و شناسایی مرجع ستون](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/mssqlserver-4104-database-engine-error)
- [الگوهای جست‌وجوی LIKE](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/like-transact-sql)
- [TOP و WITH TIES](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql)
- [آزمون وجود سطر با EXISTS](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/exists-transact-sql)
- [مقایسهٔ مجموعه‌ها با EXCEPT و INTERSECT](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/set-operators-except-and-intersect-transact-sql)
