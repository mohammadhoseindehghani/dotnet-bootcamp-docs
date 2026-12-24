---
title: جلسهٔ یازدهم · OUTER JOIN، سطرهای بدون همتا و بهینه‌سازی اتصال
---

# جلسهٔ یازدهم · چگونه سطرهای بدون همتا را در گزارش حفظ کنیم؟

<div class="lesson-intro">مدیر فروش فهرست همهٔ مشتریان را با تعداد سفارش‌هایشان می‌خواهد. دو مشتری هنوز خرید نکرده‌اند. اگر گزارش آن‌ها را حذف کند، تیم فروش فرصت پیگیری را از دست می‌دهد. اگر برایشان یک سفارش ثبت کند، گزارش تعداد فروش اشتباه می‌شود. در این جلسه هر دو خطا را با دادهٔ واقعی بررسی می‌کنیم.</div>

## ۱. مسئلهٔ اصلی جلسه

در [جلسهٔ دهم](session-10.md) آموختیم که شرط ON تعیین می‌کند کدام دو سطر همتا هستند. امروز یک تصمیم دیگر به آن اضافه می‌کنیم. اگر برای یک سطر هیچ همتایی پیدا نشد، آیا باید آن سطر را در خروجی ببینیم؟

سه درخواست زیر را کنار هم بگذار.

- سفارش‌ها را همراه با نام مشتری نمایش بده.
- همهٔ مشتریان را همراه با سفارش‌هایشان نمایش بده، حتی اگر هنوز سفارش نداده‌اند.
- مشتریانی را پیدا کن که هیچ سفارشی ندارند.

در درخواست اول، واحد گزارش یک سفارش است. در درخواست دوم، مشتری بدون سفارش هم حق حضور دارد. درخواست سوم فقط همان مشتریان بدون سفارش را می‌خواهد. همین تفاوت کوچک در صورت مسئله، نوع پیوند و محل شرط را تعیین می‌کند.

### آماده‌سازی محیط

از [فایل دیتابیس آموزشی](../assets/downloads/sql/TrainingSalesDb.sql) استفاده می‌کنیم. اگر دیتابیس را قبلاً ساخته‌ای، کافی است آن را انتخاب کنی. راهنمای ساخت اولیه در [جلسهٔ سوم](session-03.md) آمده است.

```sql
USE TrainingSalesDb;
GO

SELECT DB_NAME() AS CurrentDatabase;
SELECT COUNT(*) AS CustomersCount FROM dbo.Customers;
SELECT COUNT(*) AS OrdersCount FROM dbo.Orders;
SELECT COUNT(*) AS DetailsCount FROM dbo.OrderDetails;
SELECT COUNT(*) AS EmployeesCount FROM dbo.Employees;
```

| جدول | تعداد اولیه | معنای هر سطر |
|---|---:|---|
| Customers | 91 | یک مشتری |
| Orders | 830 | یک سفارش |
| OrderDetails | 2155 | یک قلم کالا در یک سفارش |
| Employees | 9 | یک کارمند |

بخش‌های مختلف جزوه از جدول‌های موقت با پیشوند # استفاده می‌کنند. مثال ساخت جدول و مثال‌های وابسته به آن را در همان پنجرهٔ SSMS اجرا کن. وقتی اتصال بسته شود، جدول موقت هم از بین می‌رود.

برای مقایسهٔ نتیجه‌ها، قبل از اجرای هر کوئری تعداد سطرها را حدس بزن. در داده‌های آموزشی اعداد مرجع مشخص‌اند. اگر داده‌ها را تغییر داده‌ای، رابطهٔ بین تعدادها همچنان به تو کمک می‌کند.

## ۲. پیوند بیرونی یا OUTER JOIN چیست؟

در INNER JOIN تنها جفت‌هایی وارد نتیجه می‌شوند که شرط ON برای آن‌ها TRUE باشد. اگر یک مشتری هیچ سفارشی نداشته باشد، هیچ جفت معتبری برای او ساخته نمی‌شود.

در OUTER JOIN علاوه بر جفت‌های معتبر، سطرهای بدون همتای یک سمت یا هر دو سمت را هم نگه می‌داریم. به طرفی که سطرهایش حفظ می‌شود، سمت حفظ‌شده یا Preserved Side می‌گوییم.

| نوع اتصال | سمت حفظ‌شده | نتیجه |
|---|---|---|
| INNER JOIN | هیچ‌کدام | فقط جفت‌های معتبر |
| LEFT OUTER JOIN | سمت چپ | جفت‌های معتبر و سطرهای بدون همتای چپ |
| RIGHT OUTER JOIN | سمت راست | جفت‌های معتبر و سطرهای بدون همتای راست |
| FULL OUTER JOIN | هر دو سمت | جفت‌های معتبر و سطرهای بدون همتای هر دو طرف |

در T-SQL کلمهٔ OUTER اختیاری است. LEFT JOIN همان LEFT OUTER JOIN است. برای RIGHT و FULL نیز همین قاعده برقرار است. کلمهٔ JOIN به‌تنهایی به معنای INNER JOIN است.

### سمت چپ و راست را چطور تشخیص بدهیم؟

در عبارت زیر Customers ورودی سمت چپ و Orders ورودی سمت راست است.

```sql
SELECT C.CustomerID, O.OrderID
FROM dbo.Customers AS C
LEFT OUTER JOIN dbo.Orders AS O
    ON C.CustomerID = O.CustomerID
ORDER BY C.CustomerID, O.OrderID;
```

جای ستون‌ها در SELECT اهمیتی ندارد. اگر ابتدا O.OrderID را نمایش بدهی، همچنان مشتریان حفظ می‌شوند. جهت اتصال را از FROM و JOIN بخوان. در زنجیرهٔ چندجدولی، سمت چپ می‌تواند حاصل اتصال چند منبع باشد.

### حفظ شدن دقیقاً چه تضمینی می‌دهد؟

اگر مشتری سه سفارش داشته باشد، سه سطر می‌بینیم. اگر یک سفارش داشته باشد، یک سطر می‌بینیم. اگر هیچ سفارشی نداشته باشد، باز یک سطر می‌بینیم که اطلاعات سفارش در آن NULL است.

بنابراین LEFT JOIN در مرحلهٔ اتصال برای هر سطر سمت چپ **حداقل یک سطر** می‌سازد. شرط WHERE یا اتصال بعدی می‌تواند همین سطر را بعداً حذف کند. برای گزارش نهایی باید کل مسیر را بررسی کنیم.

## ۳. سه مرحلهٔ منطقی OUTER JOIN

برای دیدن همهٔ حالت‌ها، سه مشتری و چهار سفارش فرضی می‌سازیم. در دادهٔ وارداتی ممکن است سفارش به شناسه‌ای اشاره کند که در فایل مشتریان وجود ندارد. برای تمرین این حالت، دو جدول موقت را بدون کلید خارجی می‌سازیم.

```sql
DROP TABLE IF EXISTS #Orders11, #Customers11;

CREATE TABLE #Customers11
(
    CustomerID int PRIMARY KEY,
    CustomerName nvarchar(30) NOT NULL
);

CREATE TABLE #Orders11
(
    OrderID int PRIMARY KEY,
    CustomerID int NULL,
    Amount decimal(10, 2) NOT NULL,
    Note nvarchar(50) NULL
);

INSERT INTO #Customers11 (CustomerID, CustomerName)
VALUES (1, N'مریم'), (2, N'علی'), (3, N'نگار');

INSERT INTO #Orders11 (OrderID, CustomerID, Amount, Note)
VALUES (101, 1, 120, N'ارسال فوری'),
       (102, 1, 250, NULL),
       (103, 2, 80, NULL),
       (104, 4, 300, N'نیازمند بررسی');
```

| مشتری | نام | سفارش‌های مرتبط |
|---:|---|---|
| 1 | مریم | 101 و 102 |
| 2 | علی | 103 |
| 3 | نگار | هیچ‌کدام |

سفارش 104 به مشتری 4 اشاره می‌کند. چنین مشتری‌ای در جدول اول نیست. همین یک سفارش کمک می‌کند تفاوت LEFT و RIGHT را ببینیم.

### مرحلهٔ اول. حاصل‌ضرب دکارتی

در مدل منطقی، ابتدا هر سطر یک ورودی را با هر سطر ورودی دیگر در نظر می‌گیریم. سه مشتری و چهار سفارش، 12 جفت ممکن می‌سازند.

```sql
SELECT C.CustomerID AS CustomerKey, O.OrderID,
       O.CustomerID AS OrderCustomerKey
FROM #Customers11 AS C
CROSS JOIN #Orders11 AS O
ORDER BY C.CustomerID, O.OrderID;
```

برای مشتری 1 چهار جفت داریم. تنها دو سفارش اول متعلق به او هستند. در این مرحله هنوز هیچ شرطی برای تشخیص مالک سفارش اعمال نکرده‌ایم.

### مرحلهٔ دوم. بررسی شرط ON

```sql
SELECT C.CustomerID, O.OrderID, O.CustomerID AS OrderCustomerKey,
       CASE WHEN C.CustomerID = O.CustomerID THEN N'همتا'
            ELSE N'بدون تطبیق' END AS MatchStatus
FROM #Customers11 AS C
CROSS JOIN #Orders11 AS O
ORDER BY C.CustomerID, O.OrderID;
```

| شناسهٔ مشتری | 101 با مشتری 1 | 102 با مشتری 1 | 103 با مشتری 2 | 104 با مشتری 4 |
|---:|---|---|---|---|
| 1 | درست | درست | نادرست | نادرست |
| 2 | نادرست | نادرست | درست | نادرست |
| 3 | نادرست | نادرست | نادرست | نادرست |

فقط سه جفت درست داریم. اگر INNER JOIN بنویسیم، نتیجهٔ پیوند در همین مرحله کامل است.

```sql
SELECT C.CustomerID, C.CustomerName, O.OrderID, O.Amount
FROM #Customers11 AS C
INNER JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
ORDER BY C.CustomerID, O.OrderID;
```

### مرحلهٔ سوم. اضافه کردن سطرهای بدون همتا

حالا به نوع اتصال نگاه می‌کنیم. اگر سمت چپ حفظ شود، نگار یک سطر با ستون‌های خالی سفارش می‌گیرد. اگر سمت راست حفظ شود، سفارش 104 یک سطر با ستون‌های خالی مشتری می‌گیرد. اگر هر دو سمت حفظ شوند، هر دو سطر اضافه می‌شوند.

به ازای هر جفت نامعتبر یک سطر جدید نمی‌سازیم. فقط برای هر **سطر ورودی بدون هیچ همتا** در سمت حفظ‌شده، یک بار سطر تکمیل‌شده با NULL اضافه می‌کنیم.

این سه مرحله روش فهم معنای پرس‌وجو هستند. SQL Server می‌تواند در اجرای واقعی، با استفاده از ایندکس یا الگوریتم‌های اتصال، همتاها را بدون ساخت تمام جفت‌های ممکن پیدا کند.

## ۴. LEFT JOIN از روی دادهٔ کوچک

```sql
SELECT C.CustomerID AS CustomerKey, C.CustomerName,
       O.OrderID, O.CustomerID AS OrderCustomerKey, O.Amount
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
ORDER BY C.CustomerID, O.OrderID;
```

| شناسهٔ مشتری | نام | شمارهٔ سفارش | شناسهٔ مشتری در سفارش | مبلغ |
|---:|---|---:|---:|---:|
| 1 | مریم | 101 | 1 | 120 |
| 1 | مریم | 102 | 1 | 250 |
| 2 | علی | 103 | 2 | 80 |
| 3 | نگار | NULL | NULL | NULL |

در سطر نگار، هم OrderID و هم CustomerID سمت سفارش خالی‌اند. شناسهٔ مشتری سمت چپ همچنان 3 است. اگر فقط O.CustomerID را در SELECT قرار بدهیم، شناسهٔ واقعی نگار را از خروجی پنهان می‌کنیم.

سفارش 104 در گزارش حضور ندارد چون سمت سفارش حفظ نشده و برای آن مشتری متناظر پیدا نشده است.

### NULL خروجی با NULL ذخیره‌شده فرق دارد

در جدول سفارش‌ها، OrderID کلید اصلی است و نمی‌تواند NULL باشد. با وجود این در سطر نگار مقدارش NULL است. این مقدار در نتیجهٔ پیوند ساخته شده و در جدول اصلی ذخیره نشده است.

```sql
SELECT C.CustomerName, O.OrderID, O.Note,
       CASE
           WHEN O.OrderID IS NULL THEN N'سفارش ندارد'
           WHEN O.Note IS NULL THEN N'سفارش بدون یادداشت'
           ELSE N'سفارش همراه یادداشت'
       END AS Status
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
ORDER BY C.CustomerID, O.OrderID;
```

مریم دو سفارش دارد. سفارش 102 یادداشت ندارد. علی هم سفارش بدون یادداشت دارد. نگار اساساً سفارش ندارد. اگر فقط Note را بررسی کنیم، این سه حالت را اشتباه می‌گیریم.

**قاعدهٔ تشخیص همتا** این است که ستونی از طرف مقابل را بررسی کنیم که در یک سطر واقعی حتماً مقدار دارد. کلید اصلی معمولاً انتخاب مناسبی است.

## ۵. RIGHT JOIN و جابه‌جایی سمت حفظ‌شده

در گزارش کنترل دادهٔ وارداتی، همهٔ سفارش‌ها اهمیت دارند. حتی اگر مشتری متناظر پیدا نشود، باید شمارهٔ سفارش را ببینیم.

```sql
SELECT C.CustomerID AS CustomerKey, C.CustomerName,
       O.OrderID, O.CustomerID AS OrderCustomerKey, O.Amount
FROM #Customers11 AS C
RIGHT OUTER JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
ORDER BY O.OrderID;
```

| شناسهٔ مشتری | نام | سفارش | شناسهٔ مشتری در سفارش | مبلغ |
|---:|---|---:|---:|---:|
| 1 | مریم | 101 | 1 | 120 |
| 1 | مریم | 102 | 1 | 250 |
| 2 | علی | 103 | 2 | 80 |
| NULL | NULL | 104 | 4 | 300 |

در آخرین سطر، ستون‌های سمت Customers خالی هستند. شناسهٔ 4 در خود سفارش وجود دارد و همچنان قابل مشاهده است. با همین شناسه می‌توانیم علت نبود مشتری را پیگیری کنیم.

### بازنویسی با LEFT JOIN

```sql
SELECT C.CustomerID AS CustomerKey, C.CustomerName,
       O.OrderID, O.CustomerID AS OrderCustomerKey, O.Amount
FROM #Orders11 AS O
LEFT JOIN #Customers11 AS C ON C.CustomerID = O.CustomerID
ORDER BY O.OrderID;
```

هر دو گزارش چهار سطر یکسان دارند. برای بازنویسی RIGHT به LEFT ورودی‌ها را جابه‌جا می‌کنیم و شرط ارتباط را حفظ می‌کنیم. چون ستون‌های SELECT را صریح نوشتیم، ترتیب ستون‌ها هم ثابت مانده است.

اگر از SELECT ستاره استفاده کنیم، جابه‌جایی جدول‌ها می‌تواند ترتیب ستون‌ها را تغییر بدهد. در گزارش‌هایی که برنامهٔ دیگری آن‌ها را مصرف می‌کند، نام و ترتیب ستون‌ها را صریح تعریف کن.

### فقط سفارش‌هایی که مشتری معتبر ندارند

```sql
SELECT O.OrderID, O.CustomerID, O.Amount
FROM #Customers11 AS C
RIGHT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
WHERE C.CustomerID IS NULL;
```

تنها سفارش 104 برمی‌گردد. شناسهٔ سمت مشتری را بررسی کرده‌ایم. اگر شرط را روی O.CustomerID بگذاریم، سفارش 104 را از دست می‌دهیم چون شناسهٔ 4 در خود سفارش ثبت شده است.

## ۶. FULL JOIN و تطبیق دو منبع

وقتی هر دو طرف ارزش گزارش‌گیری دارند، FULL OUTER JOIN مناسب است. در مثال کوچک، هم مشتری بدون سفارش و هم سفارش بدون مشتری باید دیده شوند.

```sql
SELECT C.CustomerID AS CustomerKey, C.CustomerName,
       O.OrderID, O.CustomerID AS OrderCustomerKey, O.Amount
FROM #Customers11 AS C
FULL OUTER JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
ORDER BY COALESCE(C.CustomerID, O.CustomerID), O.OrderID;
```

| شناسهٔ مشتری | نام | سفارش | شناسهٔ مشتری در سفارش | مبلغ |
|---:|---|---:|---:|---:|
| 1 | مریم | 101 | 1 | 120 |
| 1 | مریم | 102 | 1 | 250 |
| 2 | علی | 103 | 2 | 80 |
| 3 | نگار | NULL | NULL | NULL |
| NULL | NULL | 104 | 4 | 300 |

سه جفت معتبر، یک مشتری بدون سفارش و یک سفارش بدون مشتری داریم. خروجی پنج سطر دارد. برای مرتب‌سازی از COALESCE استفاده کرده‌ایم تا وقتی شناسهٔ سمت مشتری موجود نیست، شناسهٔ ثبت‌شده در سفارش خوانده شود.

### تشخیص منشأ هر سطر

```sql
SELECT COALESCE(C.CustomerID, O.CustomerID) AS DisplayKey,
       C.CustomerName, O.OrderID,
       CASE
           WHEN C.CustomerID IS NULL THEN N'فقط سفارش'
           WHEN O.OrderID IS NULL THEN N'فقط مشتری'
           ELSE N'هر دو'
       END AS RowStatus
FROM #Customers11 AS C
FULL JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
ORDER BY DisplayKey, O.OrderID;
```

در یک گزارش حسابرسی، ستون وضعیت به کاربر نشان می‌دهد هر سطر به چه دلیل در خروجی حضور دارد. برای تشخیص وجود طرف سفارش از OrderID استفاده می‌کنیم، چون CustomerID خود سفارش می‌تواند خالی باشد.

### یک فرمول برای کنترل خروجی

فرض کن تعداد جفت‌های معتبر را M، تعداد سطرهای بدون همتای چپ را L و تعداد سطرهای بدون همتای راست را R نامیده‌ایم.

| نوع پیوند | فرمول | مثال |
|---|---|---:|
| INNER | M | 3 |
| LEFT | M + L | 4 |
| RIGHT | M + R | 4 |
| FULL | M + L + R | 5 |

اکنون فرض کن جدول سفارش‌ها خالی است. INNER و RIGHT هیچ سطری ندارند. LEFT و FULL هر سه مشتری را نشان می‌دهند. در این حالت هر مشتری یک سطر با ستون‌های خالی سفارش دارد.

برای تمرین بدون تغییر جدول از یک زیرپرس‌وجوی خالی استفاده کن.

```sql
SELECT C.CustomerID, O.OrderID
FROM #Customers11 AS C
LEFT JOIN
(
    SELECT OrderID, CustomerID
    FROM #Orders11
    WHERE 1 = 0
) AS O ON O.CustomerID = C.CustomerID
ORDER BY C.CustomerID;
```

نتیجه سه سطر است. وقتی طرف مقابل خالی است، حفظ سطرهای سمت چپ همچنان انجام می‌شود.

## ۷. از نمودار پیوندها تا کوئری درست

تصور کن دو دایره داریم. A مشتریان و B سفارش‌ها را نشان می‌دهد. قسمت میانی، جفت‌های معتبر را نمایش می‌دهد. قسمت چپ، مشتریان بدون سفارش و قسمت راست، سفارش‌های بدون مشتری را نشان می‌دهد.

این تصویر برای انتخاب نوع پیوند مفید است. اما یک مشتری ممکن است چند سفارش داشته باشد. بنابراین اندازهٔ قسمت میانی تعداد واقعی سطرها را نشان نمی‌دهد.

| نیاز گزارش | نوع پیوند | شرط پس از اتصال | تعداد در مثال |
|---|---|---|---:|
| فقط همتاها | INNER | بدون فیلتر | 3 |
| تمام سمت چپ | LEFT | بدون فیلتر | 4 |
| تمام سمت راست | RIGHT | بدون فیلتر | 4 |
| تمام دو سمت | FULL | بدون فیلتر | 5 |
| فقط سمت چپ | LEFT | O.OrderID IS NULL | 1 |
| فقط سمت راست | RIGHT | C.CustomerID IS NULL | 1 |
| فقط اختلاف‌ها | FULL | یکی از دو کلید اصلی NULL باشد | 2 |
| هیچ ناحیه‌ای انتخاب نشود | هر پیوند | شرط همیشه نادرست | 0 |

### فقط سمت چپ

```sql
SELECT C.CustomerID, C.CustomerName
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
WHERE O.OrderID IS NULL;
```

نگار تنها خروجی است. دنبال مشتری‌ای می‌گردیم که در طرف سفارش همتایی پیدا نکرده است. به همین دلیل کلید سفارش را بررسی می‌کنیم.

### فقط سمت راست

```sql
SELECT O.OrderID, O.CustomerID
FROM #Customers11 AS C
RIGHT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
WHERE C.CustomerID IS NULL;
```

سفارش 104 تنها خروجی است. این بار کلید مشتری را بررسی می‌کنیم.

### فقط اختلاف دو طرف

```sql
SELECT C.CustomerID, C.CustomerName, O.OrderID,
       O.CustomerID AS OrderCustomerKey
FROM #Customers11 AS C
FULL JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
WHERE C.CustomerID IS NULL OR O.OrderID IS NULL;
```

خروجی شامل نگار و سفارش 104 است. شرط OR می‌گوید اگر یکی از دو طرف غایب بود، سطر را نگه دار. با AND از هر دو طرف انتظار نبود سطر داریم. در این مثال چنین سطری وجود ندارد.

### چرا بررسی کلید سمت حفظ‌شده اشتباه است؟

```sql
SELECT C.CustomerID, C.CustomerName, O.OrderID
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
WHERE C.CustomerID IS NULL;
```

خروجی خالی است. تمام سطرهای سمت چپ از مشتریان واقعی آمده‌اند و کلید اصلی آن‌ها همیشه مقدار دارد. نگار هم شناسهٔ 3 دارد. برای پیدا کردن فقدان همتا باید ستونی از سمت سفارش را آزمایش کنیم.

اگر کلید اتصال سمت حفظ‌شده از نوع nullable باشد، بررسی آن ممکن است سطرهای دارای کلید خالی را پیدا کند، اما هنوز تمام سطرهای بدون همتا را پوشش نمی‌دهد. نمونهٔ سفارش 104 با شناسهٔ 4 این نکته را نشان می‌دهد.

### معنای ناحیهٔ خالی

```sql
SELECT C.CustomerID, O.OrderID
FROM #Customers11 AS C
FULL JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
WHERE 1 = 0;
```

خروجی صفر سطر است. اصطلاح «هیچ ناحیه‌ای» در یک نمودار آموزشی دستور مستقلی در SQL نیست. اگر اصلاً JOIN ننویسیم و فقط از Customers بخوانیم، سه مشتری خواهیم داشت.

## ۸. مشتریان بدون سفارش در دیتابیس آموزشی

### گزارش اول. مشتریان دارای سفارش

```sql
SELECT C.CustomerID, C.CompanyName, O.OrderID
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
ORDER BY C.CustomerID, O.OrderID;
```

830 سطر داریم. هر سفارش به یک مشتری معتبر مرتبط است. اگر مشتری چند سفارش داشته باشد، نام شرکت در چند سطر تکرار می‌شود.

### گزارش دوم. همهٔ مشتریان

```sql
SELECT C.CustomerID, C.CompanyName, O.OrderID
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
ORDER BY C.CustomerID, O.OrderID;
```

832 سطر داریم. دو سطر اضافه مربوط به مشتریانی هستند که سفارشی ندارند. هر کدام یک بار در خروجی ظاهر می‌شوند.

```sql
SELECT C.CustomerID, C.CompanyName, C.City
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
WHERE O.OrderID IS NULL
ORDER BY C.CustomerID;
```

| شناسه | شرکت | شهر |
|---:|---|---|
| 22 | شرکت IR- AV | سنندج |
| 57 | شرکت IR- CE | زنجان |

مشتری 22 تنها مشتری سنندج است. در زنجان مشتری دیگری هم وجود دارد که سفارش ثبت کرده است. بنابراین «مشتری بدون خرید» و «شهر بدون خرید» دو پرسش متفاوت‌اند.

### گزارش سوم. چند مشتری واقعی در خروجی داریم؟

```sql
SELECT COUNT(*) AS JoinedRows,
       COUNT(DISTINCT C.CustomerID) AS Customers,
       COUNT(DISTINCT O.CustomerID) AS CustomersWithOrders,
       COUNT(O.OrderID) AS Orders
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID;
```

| سطر پیوند | مشتری | مشتری سفارش‌دهنده | سفارش |
|---:|---:|---:|---:|
| 832 | 91 | 89 | 830 |

به شمارش دو شناسهٔ مشتری دقت کن. C.CustomerID برای هر 91 مشتری مقدار دارد. O.CustomerID برای دو سطر تکمیل‌شده خالی است. همین تفاوت باعث می‌شود تعداد مشتریان سفارش‌دهنده 89 باشد.

### کنترل مستقل با NOT EXISTS

```sql
SELECT C.CustomerID, C.CompanyName
FROM dbo.Customers AS C
WHERE NOT EXISTS
(
    SELECT 1
    FROM dbo.Orders AS O
    WHERE O.CustomerID = C.CustomerID
)
ORDER BY C.CustomerID;
```

همان دو مشتری به دست می‌آیند. برای هر مشتری می‌پرسیم آیا حتی یک سفارش مرتبط وجود دارد؟ اگر پاسخ منفی باشد، سطر را نگه می‌داریم.

در گزارش‌هایی که فقط نبود رابطه مهم است، NOT EXISTS معنای سؤال را مستقیم بیان می‌کند. در گزارش‌هایی که ستون‌های طرف مقابل یا تعداد سفارش لازم است، LEFT JOIN هم انتخاب مناسبی است.

### چرا NOT IN به NULL حساس است؟

```sql
SELECT C.CustomerID
FROM #Customers11 AS C
WHERE C.CustomerID NOT IN
(
    SELECT V.CustomerID
    FROM (VALUES (1), (2), (NULL)) AS V(CustomerID)
);
```

با وجود اینکه مشتری 3 در فهرست 1 و 2 نیست، خروجی خالی است. برای مشتری 3 مقایسه با NULL نتیجهٔ UNKNOWN دارد. شرط NOT IN در این وضعیت نمی‌تواند نبود شناسه را با قطعیت تأیید کند.

```sql
SELECT C.CustomerID
FROM #Customers11 AS C
WHERE NOT EXISTS
(
    SELECT 1
    FROM (VALUES (1), (2), (NULL)) AS V(CustomerID)
    WHERE V.CustomerID = C.CustomerID
);
```

این بار مشتری 3 برمی‌گردد. هیچ سطر داخلی با شناسهٔ او تطبیق ندارد. در دیتابیس آموزشی ستون CustomerID در Orders قابلیت پذیرش NULL دارد، پس بهتر است هنگام نوشتن آزمون نبود همتا این ویژگی را در نظر بگیری.

## ۹. تفاوت ON و WHERE در پیوند بیرونی

این بخش یکی از مهم‌ترین تمرین‌های جلسه است. دو پرس‌وجو تنها در محل یک شرط فرق دارند. یکی دو مشتری بدون سفارش را نشان می‌دهد و دیگری تمام 91 مشتری را با شمارهٔ سفارش خالی برمی‌گرداند.

### شرط IS NULL در WHERE

```sql
SELECT C.CustomerID, C.CompanyName, O.OrderID
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
WHERE O.OrderID IS NULL
ORDER BY C.CustomerID;
```

ابتدا پیوند ساخته می‌شود. 830 سفارش واقعی و دو سطر تکمیل‌شده داریم. سپس WHERE روی این 832 سطر اجرا می‌شود. فقط دو سطر با OrderID خالی باقی می‌مانند.

### همان شرط در ON

```sql
SELECT C.CustomerID, C.CompanyName, O.OrderID
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O
    ON C.CustomerID = O.CustomerID
   AND O.OrderID IS NULL
ORDER BY C.CustomerID;
```

OrderID در جدول سفارش‌ها کلید اصلی است. هیچ سفارش واقعی با این شرط تطبیق ندارد. بنابراین در مرحلهٔ تطبیق صفر جفت معتبر داریم. سپس LEFT JOIN همهٔ 91 مشتری را حفظ می‌کند. تمام شماره‌های سفارش در خروجی NULL هستند.

| محل شرط | تعداد جفت معتبر | سطرهای اضافه‌شده برای مشتری بدون همتا | خروجی نهایی |
|---|---:|---:|---:|
| WHERE | 830 | 2 | 2 |
| ON | 0 | 91 | 91 |

در ON، پرسش این است که «کدام سفارش اجازه دارد همتای این مشتری باشد؟» در WHERE، پرسش این است که «کدام سطر از نتیجهٔ پیوند در گزارش بماند؟»

### مثال مبلغ سفارش

در مثال کوچک می‌خواهیم همهٔ مشتریان را همراه با سفارش‌های حداقل 200 واحدی ببینیم.

```sql
SELECT C.CustomerName, O.OrderID, O.Amount
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O
    ON C.CustomerID = O.CustomerID
   AND O.Amount >= 200
ORDER BY C.CustomerID;
```

| مشتری | سفارش | مبلغ |
|---|---:|---:|
| مریم | 102 | 250 |
| علی | NULL | NULL |
| نگار | NULL | NULL |

علی سفارش 80 واحدی دارد. برای این گزارش سفارش واجد شرایطی ندارد و در خروجی با ستون‌های خالی باقی می‌ماند.

```sql
SELECT C.CustomerName, O.OrderID, O.Amount
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
WHERE O.Amount >= 200;
```

این بار فقط مریم و سفارش 102 باقی می‌مانند. مبلغ 80 شرط را برقرار نمی‌کند و مبلغ NULL نگار هم در مقایسه با 200 نتیجهٔ UNKNOWN دارد. WHERE فقط سطرهای TRUE را عبور می‌دهد.

### آیا اضافه کردن OR مشکل را حل می‌کند؟

```sql
SELECT C.CustomerName, O.OrderID, O.Amount
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
WHERE O.Amount >= 200 OR O.OrderID IS NULL
ORDER BY C.CustomerID;
```

مریم و نگار دیده می‌شوند. علی همچنان حذف می‌شود. هنگام اتصال برای علی یک سفارش واقعی وجود داشت، پس سطر خالی برای او ساخته نشد. شرط WHERE بعداً سفارش 80 واحدی او را حذف می‌کند.

اگر هدف حفظ همهٔ مشتریان باشد، شرط مبلغ را در ON قرار بده. اگر هدف مشتریانی باشد که سفارش واجد شرایط دارند یا هیچ سفارشی ندارند، نسخهٔ OR می‌تواند پاسخ همان سؤال باشد.

### شرط روی سمت حفظ‌شده

```sql
SELECT C.CustomerID, C.CustomerName, O.OrderID
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O
    ON C.CustomerID = O.CustomerID
   AND C.CustomerID = 1
ORDER BY C.CustomerID, O.OrderID;
```

چهار سطر داریم. دو سفارش مریم و دو سطر خالی برای علی و نگار. شرط C.CustomerID = 1 در ON فقط اجازه می‌دهد سفارش‌های مریم همتا شوند. اگر می‌خواهیم فقط مشتری 1 در گزارش باشد، شرط را در WHERE بنویسیم.

### مثال واقعی. مشتریان بدون خرید در سال 2015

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

پنج مشتری در این سال خریدی نداشته‌اند. دو نفر در کل تاریخ داده هیچ خریدی ندارند. سه نفر دیگر در سال‌های دیگر خرید داشته‌اند.

برای بازهٔ زمانی از ابتدای سال تا قبل از ابتدای سال بعد استفاده کرده‌ایم. اگر ساعت در ستون تاریخ وجود داشته باشد، سفارش‌های آخرین روز سال هم در گزارش می‌مانند.

### تفکیک سه وضعیت در یک خروجی

```sql
SELECT C.CustomerID,
       COUNT(O.OrderID) AS AllOrders,
       COUNT(CASE WHEN O.OrderDate >= '20150101'
                   AND O.OrderDate < '20160101' THEN O.OrderID END) AS Orders2015,
       CASE
           WHEN COUNT(O.OrderID) = 0 THEN N'هرگز خرید نکرده'
           WHEN COUNT(CASE WHEN O.OrderDate >= '20150101'
                            AND O.OrderDate < '20160101' THEN O.OrderID END) = 0
               THEN N'در سال 2015 خرید نکرده'
           ELSE N'در سال 2015 خرید داشته'
       END AS ActivityStatus
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON O.CustomerID = C.CustomerID
GROUP BY C.CustomerID
ORDER BY C.CustomerID;
```

این بار تمام سفارش‌ها را برای هر مشتری نگه داشته‌ایم و شمارش سال 2015 را جدا انجام داده‌ایم. اگر تاریخ را در ON محدود می‌کردیم، دیگر نمی‌توانستیم از همان مجموعهٔ پیوندشده تعداد کل سفارش‌ها را به دست بیاوریم.

## ۱۰. FULL OUTER JOIN در گزارش تطبیق کارکنان و سمت‌ها

فرض کن واحد منابع انسانی فهرست کارکنان را از یک سامانه و فهرست سمت‌های مجاز را از سامانهٔ دیگری دریافت کرده است. می‌خواهیم ببینیم کدام افراد سمت معتبر دارند، کدام عنوان ثبت‌شده در فهرست مرجع نیست و کدام سمت هنوز به هیچ فردی تخصیص پیدا نکرده است.

### دادهٔ آزمایشی

```sql
DROP TABLE IF EXISTS #Personnel11, #PersonnelType11;

CREATE TABLE #Personnel11
(
    ID int IDENTITY(1, 1) PRIMARY KEY,
    Family nvarchar(50),
    [Type] nvarchar(20)
);

CREATE TABLE #PersonnelType11
(
    ID int IDENTITY(1, 1) PRIMARY KEY,
    Title nvarchar(20)
);

INSERT INTO #Personnel11 (Family, [Type])
VALUES (N'احمدی', N'مدیر عامل'),
       (N'تقوی', N'سرپرست'),
       (N'سعادت', N'مدیر'),
       (N'جعفری', N'نامشخص');

INSERT INTO #PersonnelType11 (Title)
VALUES (N'مدیر عامل'), (N'مدیر'), (N'سرپرست'),
       (N'کارشناس'), (N'تکنسین');

SELECT ID, Family, [Type] FROM #Personnel11 ORDER BY ID;
SELECT ID, Title FROM #PersonnelType11 ORDER BY ID;
```

در جدول اول چهار نفر داریم. در جدول دوم پنج سمت. ستون ID هر جدول مستقل از دیگری شماره‌گذاری شده است. شناسهٔ 2 در جدول اول به تقوی اشاره می‌کند و شناسهٔ 2 در جدول دوم عنوان مدیر را نشان می‌دهد.

شرط ارتباط را بر اساس عنوان ثبت‌شده و عنوان مرجع می‌نویسیم. در طراحی یک سامانهٔ واقعی بهتر است شناسهٔ سمت به صورت کلید خارجی در جدول کارکنان ذخیره شود تا تغییر نام سمت، ارتباط را از بین نبرد.

### اجرای اتصال کامل

```sql
SELECT P.Family, PT.Title
FROM #Personnel11 AS P
FULL OUTER JOIN #PersonnelType11 AS PT
    ON P.[Type] = PT.Title
ORDER BY P.ID, PT.ID;
```

| نام خانوادگی | عنوان مرجع |
|---|---|
| NULL | کارشناس |
| NULL | تکنسین |
| احمدی | مدیر عامل |
| تقوی | سرپرست |
| سعادت | مدیر |
| جعفری | NULL |

جعفری در جدول کارکنان مقدار «نامشخص» دارد. این مقدار در جدول مرجع وجود ندارد. چون در SELECT فقط PT.Title را خوانده‌ایم، عنوان اولیهٔ جعفری دیده نمی‌شود. برای گزارش خطا، هر دو مقدار را کنار هم قرار می‌دهیم.

```sql
SELECT P.ID AS PersonID, P.Family,
       P.[Type] AS EnteredTitle, PT.ID AS TypeID,
       PT.Title AS ReferenceTitle,
       CASE
           WHEN P.ID IS NULL THEN N'سمت بدون کارمند'
           WHEN PT.ID IS NULL THEN N'عنوان خارج از فهرست'
           ELSE N'تطبیق معتبر'
       END AS MatchStatus
FROM #Personnel11 AS P
FULL JOIN #PersonnelType11 AS PT ON P.[Type] = PT.Title
ORDER BY CASE WHEN P.ID IS NULL THEN 1 ELSE 0 END, P.ID, PT.ID;
```

| نام خانوادگی | عنوان ثبت‌شده | عنوان مرجع | وضعیت |
|---|---|---|---|
| احمدی | مدیر عامل | مدیر عامل | معتبر |
| تقوی | سرپرست | سرپرست | معتبر |
| سعادت | مدیر | مدیر | معتبر |
| جعفری | نامشخص | NULL | عنوان خارج از فهرست |
| NULL | NULL | کارشناس | سمت بدون کارمند |
| NULL | NULL | تکنسین | سمت بدون کارمند |

سه همتا، یک سطر فقط در سمت کارکنان و دو سطر فقط در سمت عنوان‌ها داریم. تعداد خروجی 6 است.

### فقط موارد نیازمند پیگیری

```sql
SELECT P.Family, P.[Type] AS EnteredTitle, PT.Title AS ReferenceTitle
FROM #Personnel11 AS P
FULL JOIN #PersonnelType11 AS PT ON P.[Type] = PT.Title
WHERE P.ID IS NULL OR PT.ID IS NULL
ORDER BY P.ID, PT.ID;
```

سه سطر باقی می‌ماند. برای جعفری باید عنوان ثبت‌شده بررسی شود. برای کارشناس و تکنسین باید مشخص شود آیا بدون تخصیص ماندن این سمت‌ها طبیعی است یا خیر.

### چرا اتصال روی ID نتیجهٔ غلط می‌دهد؟

```sql
SELECT P.ID, P.Family, P.[Type] AS EnteredTitle,
       PT.Title AS AssignedByID
FROM #Personnel11 AS P
JOIN #PersonnelType11 AS PT ON P.ID = PT.ID
ORDER BY P.ID;
```

چهار سطر تولید می‌شود و همهٔ افراد ظاهراً سمت دارند. تقوی به اشتباه مدیر و سعادت به اشتباه سرپرست می‌شود. برای جعفری نیز سمت کارشناس به دست می‌آید. برابری دو شمارهٔ مستقل رابطهٔ تجاری ایجاد نمی‌کند.

### یک سمت با چند کارمند

```sql
WITH People AS
(
    SELECT ID, Family, [Type] FROM #Personnel11
    UNION ALL
    SELECT 5, N'کاظمی', N'مدیر'
)
SELECT P.Family, PT.Title
FROM People AS P
FULL JOIN #PersonnelType11 AS PT ON P.[Type] = PT.Title
ORDER BY P.ID, PT.ID;
```

تعداد خروجی از 6 به 7 می‌رسد. عنوان مدیر برای سعادت و کاظمی تکرار می‌شود. اگر هدف یک سطر برای هر سمت باشد، به جای جفت‌های خام باید کارکنان را به تفکیک سمت بشماریم.

```sql
SELECT PT.Title, COUNT(P.ID) AS StaffCount
FROM #PersonnelType11 AS PT
LEFT JOIN #Personnel11 AS P ON P.[Type] = PT.Title
GROUP BY PT.ID, PT.Title
ORDER BY PT.ID;
```

پنج سطر داریم. سه سمت اول هر کدام یک نفر و دو سمت آخر صفر نفر دارند. جعفری در این گزارش شمرده نمی‌شود چون گزارش از سمت‌های معتبر شروع شده است.

## ۱۱. رفتار NULL در انواع JOIN

در [جلسهٔ ششم](session-06.md) دیدیم که مقایسهٔ NULL با یک مقدار، حتی با NULL دیگر، معمولاً UNKNOWN است. حالا با دو جدول کوچک می‌بینیم این رفتار روی تعداد جفت‌ها چه اثری دارد.

### دو جدول با کلیدهای خالی

```sql
DROP TABLE IF EXISTS #J1, #J2;

CREATE TABLE #J1
(
    RowID int IDENTITY(1, 1) PRIMARY KEY,
    ID int NULL
);

CREATE TABLE #J2
(
    RowID int IDENTITY(1, 1) PRIMARY KEY,
    ID int NULL,
    Title varchar(10) NOT NULL
);

INSERT INTO #J1 (ID)
VALUES (1), (2), (NULL), (NULL);

INSERT INTO #J2 (ID, Title)
VALUES (1, 'One'), (2, 'Two'), (NULL, 'Three');

SELECT RowID, ID FROM #J1 ORDER BY RowID;
SELECT RowID, ID, Title FROM #J2 ORDER BY RowID;
```

دو سطر متفاوت در J1 مقدار ID خالی دارند. برای آنکه آن‌ها را در خروجی از هم تشخیص بدهیم، RowID اضافه کرده‌ایم. شرط اتصال همچنان روی ID است.

| سطر J1 | ID |
|---:|---:|
| 1 | 1 |
| 2 | 2 |
| 3 | NULL |
| 4 | NULL |

| سطر J2 | ID | عنوان |
|---:|---:|---|
| 1 | 1 | One |
| 2 | 2 | Two |
| 3 | NULL | Three |

### CROSS JOIN

```sql
SELECT A.RowID AS LeftRow, A.ID AS LeftID,
       B.RowID AS RightRow, B.ID AS RightID, B.Title
FROM #J1 AS A
CROSS JOIN #J2 AS B
ORDER BY A.RowID, B.RowID;
```

چهار سطر در سه سطر برابر 12 جفت است. هر یک از دو سطر دارای ID خالی در سمت چپ، با هر سه سطر سمت راست ترکیب می‌شود. در نتیجه شش سطر با LeftID خالی داریم. چون CROSS JOIN شرط برابری ندارد، NULL باعث کنار گذاشتن سطر نمی‌شود.

### INNER JOIN

```sql
SELECT A.RowID AS LeftRow, A.ID AS LeftID,
       B.RowID AS RightRow, B.ID AS RightID, B.Title
FROM #J1 AS A
INNER JOIN #J2 AS B ON A.ID = B.ID
ORDER BY A.RowID, B.RowID;
```

دو سطر داریم. 1 با One و 2 با Two. هیچ‌یک از دو سطر خالی سمت چپ با Three همتا نمی‌شود. برای پذیرش جفت، شرط ON باید TRUE باشد.

### LEFT JOIN

```sql
SELECT A.RowID AS LeftRow, A.ID AS LeftID,
       B.RowID AS RightRow, B.ID AS RightID, B.Title
FROM #J1 AS A
LEFT JOIN #J2 AS B ON A.ID = B.ID
ORDER BY A.RowID, B.RowID;
```

| سطر چپ | ID چپ | سطر راست | ID راست | عنوان |
|---:|---:|---:|---:|---|
| 1 | 1 | 1 | 1 | One |
| 2 | 2 | 2 | 2 | Two |
| 3 | NULL | NULL | NULL | NULL |
| 4 | NULL | NULL | NULL | NULL |

هر دو سطر دارای کلید خالی در طرف چپ حفظ شده‌اند. اگر فقط ID و Title را نمایش بدهیم، دو سطر ظاهراً مشابه داریم. این دو سطر از دو رکورد مستقل آمده‌اند.

### RIGHT JOIN

```sql
SELECT A.RowID AS LeftRow, A.ID AS LeftID,
       B.RowID AS RightRow, B.ID AS RightID, B.Title
FROM #J1 AS A
RIGHT JOIN #J2 AS B ON A.ID = B.ID
ORDER BY B.RowID;
```

سه سطر داریم. در سطر Three، شناسهٔ سطر چپ NULL و شناسهٔ سطر راست 3 است. عنوان Three از سطر واقعی J2 آمده است.

### FULL JOIN

```sql
SELECT A.RowID AS LeftRow, A.ID AS LeftID,
       B.RowID AS RightRow, B.ID AS RightID, B.Title
FROM #J1 AS A
FULL JOIN #J2 AS B ON A.ID = B.ID
ORDER BY A.RowID, B.RowID;
```

| سطر چپ | ID چپ | سطر راست | ID راست | عنوان |
|---:|---:|---:|---:|---|
| NULL | NULL | 3 | NULL | Three |
| 1 | 1 | 1 | 1 | One |
| 2 | 2 | 2 | 2 | Two |
| 3 | NULL | NULL | NULL | NULL |
| 4 | NULL | NULL | NULL | NULL |

تعداد کل 5 است. دو جفت معتبر، دو سطر بدون همتای چپ و یک سطر بدون همتای راست. در هر سه سطر بدون همتا، IDهای دو طرف خالی‌اند. برای تشخیص منشأ سطر باید RowID را بررسی کنیم.

### مقایسهٔ تعدادها

```sql
SELECT 'CROSS' AS JoinType, COUNT(*) AS ResultRows
FROM #J1 AS A CROSS JOIN #J2 AS B
UNION ALL
SELECT 'INNER', COUNT(*) FROM #J1 AS A JOIN #J2 AS B ON A.ID = B.ID
UNION ALL
SELECT 'LEFT', COUNT(*) FROM #J1 AS A LEFT JOIN #J2 AS B ON A.ID = B.ID
UNION ALL
SELECT 'RIGHT', COUNT(*) FROM #J1 AS A RIGHT JOIN #J2 AS B ON A.ID = B.ID
UNION ALL
SELECT 'FULL', COUNT(*) FROM #J1 AS A FULL JOIN #J2 AS B ON A.ID = B.ID;
```

| اتصال | تعداد |
|---|---:|
| CROSS | 12 |
| INNER | 2 |
| LEFT | 4 |
| RIGHT | 3 |
| FULL | 5 |

## ۱۲. اگر بخواهیم دو NULL همتا محسوب شوند چه کنیم؟

در بعضی گزارش‌های جمع‌بندی، دو مقدار نامعلوم باید در یک دسته قرار بگیرند. برای مثال، هنگام مقایسهٔ تعداد ثبت‌نام‌های دو سامانه به تفکیک منطقه، ممکن است بخواهیم دستهٔ «منطقه ثبت نشده» را نیز مقایسه کنیم.

برای مقایسهٔ شناسهٔ دو شخص، مجهول بودن هر دو شناسه دلیل کافی برای یکسان بودن آن‌ها نیست. قبل از تغییر شرط، معنای NULL را در مسئله مشخص کن.

### شرط صریح برای تطبیق مقدارهای خالی

```sql
SELECT A.RowID AS LeftRow, B.RowID AS RightRow,
       A.ID, B.Title
FROM #J1 AS A
JOIN #J2 AS B
    ON A.ID = B.ID
    OR (A.ID IS NULL AND B.ID IS NULL)
ORDER BY A.RowID, B.RowID;
```

چهار سطر داریم. دو جفت با شناسه‌های 1 و 2 و دو جفت از سطرهای 3 و 4 سمت چپ با سطر Three سمت راست. در این حالت هر دو سطر خالی با یک سطر خالی سمت مقابل جفت می‌شوند.

در SQL Server 2022 و نسخه‌های جدیدتر، می‌توان همین مقایسه را با IS NOT DISTINCT FROM نوشت.

```sql
SELECT A.RowID AS LeftRow, B.RowID AS RightRow, A.ID, B.Title
FROM #J1 AS A
JOIN #J2 AS B ON A.ID IS NOT DISTINCT FROM B.ID
ORDER BY A.RowID, B.RowID;
```

این عبارت برای دو NULL نتیجهٔ TRUE می‌دهد. برای یک مقدار خالی و یک مقدار غیرخالی نتیجهٔ FALSE می‌دهد. برای نسخه‌های قدیمی‌تر از شرط صریح قبلی استفاده کن.

### چرا جایگزینی NULL با صفر خطر دارد؟

```sql
SELECT A.ID AS LeftID, B.ID AS RightID
FROM (VALUES (CAST(NULL AS int)), (0)) AS A(ID)
JOIN (VALUES (0)) AS B(ID)
    ON COALESCE(A.ID, 0) = COALESCE(B.ID, 0);
```

دو سطر برمی‌گردد. یک سطر واقعاً صفر است و سطر دیگر مقدار نامعلوم دارد. هر دو به صفر سمت راست وصل شده‌اند. اگر صفر شناسهٔ معتبر باشد، این روش رابطهٔ نادرست می‌سازد.

### وقتی کلید خالی در هر دو سمت بارها تکرار می‌شود

اگر در سمت چپ 20 سطر خالی و در سمت راست 30 سطر خالی داشته باشیم، شرط تطبیق NULLها برای همین بخش 600 جفت می‌سازد. اگر هدف تنها مقایسهٔ تعداد رکوردهای خالی است، هر سمت را پیش از اتصال در سطح گروه خلاصه کن.

```sql
WITH A AS
(
    SELECT ID, COUNT(*) AS LeftCount FROM #J1 GROUP BY ID
),
B AS
(
    SELECT ID, COUNT(*) AS RightCount FROM #J2 GROUP BY ID
)
SELECT COALESCE(A.ID, B.ID) AS GroupID, A.LeftCount, B.RightCount
FROM A
FULL JOIN B
    ON A.ID = B.ID OR (A.ID IS NULL AND B.ID IS NULL)
ORDER BY GroupID;
```

برای گروه NULL یک سطر با تعداد 2 و 1 داریم. برای 1 و 2 نیز هر طرف یک رکورد دارد. گروه‌بندی مقدارهای NULL را در یک گروه قرار می‌دهد، ولی برابری معمولی در ON دو گروه با کلید NULL را خودبه‌خود به هم وصل نمی‌کند.

## ۱۳. شمارش درست در OUTER JOIN

مدیر فروش از ما می‌خواهد همهٔ مشتریان را همراه با تعداد سفارش‌هایشان نمایش بدهیم. اولین تلاش معمولاً این است که روی مشتری گروه‌بندی کنیم و COUNT ستاره بنویسیم.

### نسخهٔ اول. شمارش سطرهای پیوند

```sql
SELECT C.CustomerID, COUNT(*) AS Num
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
GROUP BY C.CustomerID
ORDER BY 2, C.CustomerID;
```

در ORDER BY عدد 2 به ستون دوم SELECT اشاره می‌کند. در این پرس‌وجو ستون دوم Num است. اگر ترتیب ستون‌های SELECT را تغییر بدهیم، معنای مرتب‌سازی ممکن است عوض شود. در نمونه‌های بعدی از نام ستون استفاده می‌کنیم.

برای مشتریان 22 و 57 مقدار Num برابر 1 است. آیا هر دو یک سفارش دارند؟ خیر. COUNT ستاره تعداد سطرهای نتیجه را می‌شمارد. برای هر مشتری بدون سفارش یک سطر تکمیل‌شده با NULL ساخته شده است.

### نسخهٔ دوم. شمارش کلید سفارش

```sql
SELECT C.CustomerID, COUNT(O.OrderID) AS Num
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
GROUP BY C.CustomerID
ORDER BY Num, C.CustomerID;
```

حالا هر دو مشتری مقدار صفر دارند. COUNT روی یک ستون فقط مقدارهای غیر NULL را می‌شمارد. چون OrderID در هر سفارش واقعی مقدار دارد، شمارش آن تعداد سفارش‌های واقعی را نشان می‌دهد.

### مقایسهٔ دو روش در یک گزارش

```sql
SELECT C.CustomerID,
       COUNT(*) AS RowsAfterJoin,
       COUNT(C.CustomerID) AS CustomerKeyCount,
       COUNT(O.OrderID) AS OrdersCount,
       COUNT(*) - COUNT(O.OrderID) AS AddedRows
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
WHERE C.CustomerID IN (1, 2, 22, 57, 71)
GROUP BY C.CustomerID
ORDER BY C.CustomerID;
```

| مشتری | سطرهای پیوند | شمارش کلید مشتری | شمارش سفارش | سطر اضافه |
|---:|---:|---:|---:|---:|
| 1 | 6 | 6 | 6 | 0 |
| 2 | 4 | 4 | 4 | 0 |
| 22 | 1 | 1 | 0 | 1 |
| 57 | 1 | 1 | 0 | 1 |
| 71 | 31 | 31 | 31 | 0 |

برای مشتری دارای سفارش، تعداد سطرهای پیوند با تعداد سفارش برابر است. برای مشتری بدون سفارش، یک سطر اضافه داریم. اختلاف دو شمارش در این اتصال نشان می‌دهد چند سطر بدون سفارش به خروجی اضافه شده‌اند.

### شمارش مشتریان دارای صفر سفارش

```sql
SELECT C.CustomerID, C.CompanyName, COUNT(O.OrderID) AS Num
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
GROUP BY C.CustomerID, C.CompanyName
HAVING COUNT(O.OrderID) = 0
ORDER BY C.CustomerID;
```

همان دو مشتری 22 و 57 برمی‌گردند. اگر HAVING COUNT(*) = 0 بنویسیم، هیچ گروهی عبور نمی‌کند. هر مشتری حداقل یک سطر دارد.

در نسخهٔ WHERE با کلید خالی، سطرهای بدون همتا را قبل از گروه‌بندی انتخاب می‌کنیم. در نسخهٔ HAVING ابتدا تعداد سفارش هر مشتری را به دست می‌آوریم و سپس گروه‌های دارای صفر سفارش را نگه می‌داریم.

### شمارش در سمت دارای ستون اختیاری

```sql
SELECT C.CustomerName,
       COUNT(*) AS JoinedRows,
       COUNT(O.OrderID) AS OrdersCount,
       COUNT(O.Note) AS NotesCount
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
GROUP BY C.CustomerID, C.CustomerName
ORDER BY C.CustomerID;
```

| نام | سطرهای پیوند | سفارش | یادداشت |
|---|---:|---:|---:|
| مریم | 2 | 2 | 1 |
| علی | 1 | 1 | 0 |
| نگار | 1 | 0 | 0 |

علی سفارش دارد ولی یادداشت ندارد. شمارش Note برای او صفر است. اگر این ستون را به عنوان تعداد سفارش نمایش بدهیم، علی به اشتباه مشتری بدون خرید معرفی می‌شود.

### SUM و AVG برای گروه بدون سفارش

```sql
SELECT C.CustomerName, COUNT(O.OrderID) AS OrdersCount,
       SUM(O.Amount) AS RawTotal,
       COALESCE(SUM(O.Amount), 0) AS DisplayTotal,
       AVG(O.Amount) AS AverageOrder
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
GROUP BY C.CustomerID, C.CustomerName
ORDER BY C.CustomerID;
```

| مشتری | سفارش | جمع خام | جمع نمایشی | میانگین سفارش |
|---|---:|---:|---:|---:|
| مریم | 2 | 370 | 370 | 185 |
| علی | 1 | 80 | 80 | 80 |
| نگار | 0 | NULL | 0 | NULL |

برای نگار هیچ مبلغ واقعی نداریم. می‌توانیم مجموع خرید را طبق قرارداد گزارش صفر نمایش بدهیم. میانگین سفارش برای کسی که هیچ سفارشی ندارد تعریف نشده است. حفظ NULL در این ستون کمک می‌کند نبود سفارش با سفارش رایگان اشتباه نشود.

### میانگین تعداد سفارش هر مشتری

```sql
WITH CustomerCounts AS
(
    SELECT C.CustomerID, COUNT(O.OrderID) AS Num
    FROM dbo.Customers AS C
    LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
    GROUP BY C.CustomerID
)
SELECT COUNT(*) AS Customers,
       SUM(Num) AS Orders,
       AVG(CONVERT(decimal(12, 4), Num)) AS AvgPerCustomer,
       AVG(CASE WHEN Num > 0 THEN CONVERT(decimal(12, 4), Num) END)
           AS AvgPerActiveCustomer
FROM CustomerCounts;
```

در میان همهٔ مشتریان، میانگین 830 تقسیم بر 91 یعنی حدود 9.12 است. در میان مشتریان سفارش‌دهنده، 830 تقسیم بر 89 یعنی حدود 9.33 است. تبدیل به نوع اعشاری باعث می‌شود بخش کسری میانگین حفظ شود. انتخاب مخرج به تعریف شاخص بستگی دارد.

## ۱۴. آیا می‌توان جای جدول‌ها را عوض کرد؟

بخش مهمی از خواندن SQL این است که بدانیم جابه‌جایی دو منبع چه اثری روی معنی نتیجه دارد. در این بخش ستون‌های SELECT را ثابت نگه می‌داریم تا مقایسه روشن باشد.

### CROSS JOIN

```sql
SELECT E.FirstName, E.LastName, O.CustomerID
FROM dbo.Employees AS E
CROSS JOIN dbo.Orders AS O;

SELECT E.FirstName, E.LastName, O.CustomerID
FROM dbo.Orders AS O
CROSS JOIN dbo.Employees AS E;
```

هر دو 7470 سطر دارند. 9 کارمند در 830 سفارش ضرب شده‌اند. هر سفارش با هر کارمند جفت شده است. این پرس‌وجو برای دانستن کارمند واقعی سفارش کافی نیست، چون هیچ شرطی روی EmployeeID نداریم.

اگر چند سفارش متعلق به یک مشتری باشند، نام کارمند و CustomerID ممکن است بارها یکسان دیده شوند. برای تشخیص هر جفت، OrderID و EmployeeID را هم نمایش بده.

### INNER JOIN

```sql
SELECT C.CompanyName, O.OrderID
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID;

SELECT C.CompanyName, O.OrderID
FROM dbo.Orders AS O
JOIN dbo.Customers AS C ON C.CustomerID = O.CustomerID;
```

هر دو 830 سطر دارند. مجموعهٔ جفت‌ها یکسان است. ترتیب نمایش بدون ORDER BY تضمین نمی‌شود. برای مقایسهٔ دو نتیجه، به ترتیب ظاهری سطرها اعتماد نکن.

### LEFT JOIN

```sql
SELECT C.CompanyName, O.OrderID
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID;

SELECT C.CompanyName, O.OrderID
FROM dbo.Orders AS O
LEFT JOIN dbo.Customers AS C ON C.CustomerID = O.CustomerID;
```

پرس‌وجوی اول 832 سطر دارد. همهٔ مشتریان حفظ شده‌اند. پرس‌وجوی دوم 830 سطر دارد چون همهٔ سفارش‌ها مشتری متناظر دارند. در صورت وجود سفارش بدون مشتری، نسخهٔ دوم آن سفارش را نیز حفظ می‌کند.

### بازنویسی معادل با RIGHT JOIN

```sql
SELECT C.CompanyName, O.OrderID
FROM dbo.Orders AS O
RIGHT JOIN dbo.Customers AS C ON C.CustomerID = O.CustomerID;
```

این نسخه 832 سطر دارد و معادل LEFT JOIN با Customers در سمت چپ است. برای حفظ سمت مورد نظر، هنگام جابه‌جایی ورودی‌ها باید جهت اتصال را هم تغییر بدهیم.

### کنترل اختلاف با EXCEPT

```sql
WITH A AS
(
    SELECT C.CustomerID, O.OrderID
    FROM dbo.Customers AS C
    LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
),
B AS
(
    SELECT C.CustomerID, O.OrderID
    FROM dbo.Orders AS O
    LEFT JOIN dbo.Customers AS C ON C.CustomerID = O.CustomerID
)
SELECT CustomerID, OrderID FROM A
EXCEPT
SELECT CustomerID, OrderID FROM B;
```

دو سطر با شناسه‌های 22 و 57 و شمارهٔ سفارش خالی برمی‌گردند. یعنی گزارش A این دو سطر را دارد و B ندارد. برای بررسی جهت دیگر، جای A و B را عوض کن. در دادهٔ فعلی خروجی خالی می‌شود.

EXCEPT برای بررسی اختلاف سطرهای یکتا مناسب است. اگر تعداد تکرار هر سطر اهمیت دارد، پیش از مقایسه هر سمت را بر اساس کلیدهای خروجی گروه‌بندی کن و تعداد تکرار را نیز وارد مقایسه کن.

### یک نکته دربارهٔ جهت شرط

در شرط برابری، C.CustomerID = O.CustomerID و O.CustomerID = C.CustomerID یک معنا دارند. در شرط نابرابری، جابه‌جایی دو عبارت بدون تغییر علامت می‌تواند معنا را عوض کند. مثال A.Amount > B.Amount با B.Amount < A.Amount هم‌ارز است.

## ۱۵. زنجیرهٔ اتصال مشتری، سفارش و قلم

حالا می‌خواهیم تمام مشتریان را همراه با سفارش و اقلامشان نمایش بدهیم. هر مشتری ممکن است چند سفارش و هر سفارش چند قلم داشته باشد. سطرهای بدون همتا ممکن است در هر مرحله ایجاد شوند.

### روش اول. دو LEFT JOIN پشت سر هم

```sql
SELECT C.CustomerID, O.OrderID, OD.ProductID, OD.Qty
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
LEFT JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
ORDER BY C.CustomerID, O.OrderID, OD.ProductID;
```

پس از اتصال اول 832 سطر داریم. پس از اتصال دوم، 2155 قلم واقعی به همراه دو سطر مشتری بدون سفارش دیده می‌شوند. حاصل 2157 سطر است.

برای مشتری 22، اتصال اول OrderID خالی می‌سازد. در اتصال دوم، این شناسه با هیچ قلمی تطبیق ندارد. چون سمت چپ اتصال دوم حفظ می‌شود، سطر مشتری 22 باقی می‌ماند و اطلاعات قلم نیز NULL می‌شود.

### روش دوم. اول سفارش و قلم، سپس RIGHT JOIN به مشتری

```sql
SELECT C.CustomerID, O.OrderID, OD.ProductID, OD.Qty
FROM dbo.Orders AS O
INNER JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
RIGHT JOIN dbo.Customers AS C ON O.CustomerID = C.CustomerID
ORDER BY C.CustomerID, O.OrderID, OD.ProductID;
```

ابتدا تنها سفارش‌های دارای قلم به مجموعهٔ میانی راه پیدا می‌کنند. سپس همهٔ مشتریان حفظ می‌شوند. در دادهٔ فعلی این روش نیز 2157 سطر دارد.

### روش سوم. تعیین صریح گروه اتصال با پرانتز

```sql
SELECT C.CustomerID, O.OrderID, OD.ProductID, OD.Qty
FROM dbo.Customers AS C
LEFT JOIN
(
    dbo.Orders AS O
    INNER JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
)
    ON C.CustomerID = O.CustomerID
ORDER BY C.CustomerID, O.OrderID, OD.ProductID;
```

پرانتز نشان می‌دهد که سمت راست LEFT JOIN یک مجموعهٔ مرکب از سفارش‌های دارای قلم است. این نسخه همان منطق روش دوم را بیان می‌کند. همهٔ مشتریان حفظ می‌شوند، اما سفارش بدون قلم در مجموعهٔ میانی حضور ندارد.

### روش چهارم. LEFT JOIN و سپس INNER JOIN

```sql
SELECT C.CustomerID, O.OrderID, OD.ProductID, OD.Qty
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
INNER JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
ORDER BY C.CustomerID, O.OrderID, OD.ProductID;
```

این بار 2155 سطر داریم. دو مشتری بدون سفارش در مرحلهٔ اول حفظ شده‌اند ولی در مرحلهٔ دوم برای OrderID خالی آن‌ها هیچ قلمی پیدا نمی‌شود. INNER JOIN سطرهای بدون همتا را حذف می‌کند.

### دو پرس‌وجوی دیگر برای مقایسه

```sql
SELECT C.CustomerID, O.OrderID, OD.ProductID, OD.Qty
FROM dbo.Customers AS C
INNER JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
INNER JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
ORDER BY C.CustomerID, O.OrderID, OD.ProductID;

SELECT C.CustomerID, O.OrderID, OD.ProductID, OD.Qty
FROM dbo.Customers AS C
INNER JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
LEFT JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
ORDER BY C.CustomerID, O.OrderID, OD.ProductID;
```

هر دو در دادهٔ فعلی 2155 سطر تولید می‌کنند. در هر دو، مشتریان بدون سفارش از همان اتصال اول حذف شده‌اند. اتصال دوم در نسخهٔ دوم می‌تواند سفارش بدون قلم را حفظ کند. در این داده هیچ سفارش بدون قلمی وجود ندارد.

### بررسی فرض «همهٔ سفارش‌ها قلم دارند»

```sql
SELECT O.OrderID, O.CustomerID
FROM dbo.Orders AS O
LEFT JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
WHERE OD.OrderID IS NULL;
```

خروجی خالی است. برای دیدن تفاوت واقعی این روش‌ها باید داده‌ای داشته باشیم که در آن حداقل یک سفارش بدون قلم وجود داشته باشد. در بخش بعد چنین داده‌ای می‌سازیم.

## ۱۶. آزمایش تفاوت اتصال‌ها با سفارش بدون قلم

در سامانهٔ فروش، ممکن است سفارش به صورت پیش‌نویس ثبت شود و هنوز هیچ کالایی به آن اضافه نشده باشد. چنین سفارشی در جدول Orders وجود دارد ولی در OrderDetails همتایی ندارد.

برای آزمایش از جدول‌های موقت بخش ۳ استفاده می‌کنیم. سفارش 103 علی را بدون قلم می‌گذاریم. سفارش 101 دو قلم و سفارش 102 یک قلم دارد. سفارش 104 هم یک قلم دارد ولی مشتری آن در فهرست نیست.

```sql
DROP TABLE IF EXISTS #Lines11;

CREATE TABLE #Lines11
(
    OrderID int NOT NULL,
    ProductID int NOT NULL,
    Qty int NOT NULL,
    PRIMARY KEY (OrderID, ProductID)
);

INSERT INTO #Lines11 (OrderID, ProductID, Qty)
VALUES (101, 10, 2), (101, 20, 3),
       (102, 30, 4), (104, 10, 1);
```

### حالت اول. مشتری و سفارش بدون قلم باید حفظ شوند

```sql
SELECT C.CustomerName, O.OrderID, D.ProductID, D.Qty
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
LEFT JOIN #Lines11 AS D ON D.OrderID = O.OrderID
ORDER BY C.CustomerID, O.OrderID, D.ProductID;
```

| نام | سفارش | محصول | تعداد |
|---|---:|---:|---:|
| مریم | 101 | 10 | 2 |
| مریم | 101 | 20 | 3 |
| مریم | 102 | 30 | 4 |
| علی | 103 | NULL | NULL |
| نگار | NULL | NULL | NULL |

سفارش علی وجود دارد و شمارهٔ آن حفظ شده است. ستون‌های قلم خالی‌اند. نگار هیچ سفارشی ندارد. با بررسی OrderID می‌توانیم این دو وضعیت را از هم جدا کنیم.

### حالت دوم. فقط سفارش‌های دارای قلم در گزارش مشتری

```sql
SELECT C.CustomerName, O.OrderID, D.ProductID, D.Qty
FROM #Customers11 AS C
LEFT JOIN
(
    #Orders11 AS O
    INNER JOIN #Lines11 AS D ON D.OrderID = O.OrderID
)
    ON C.CustomerID = O.CustomerID
ORDER BY C.CustomerID, O.OrderID, D.ProductID;
```

| نام | سفارش | محصول | تعداد |
|---|---:|---:|---:|
| مریم | 101 | 10 | 2 |
| مریم | 101 | 20 | 3 |
| مریم | 102 | 30 | 4 |
| علی | NULL | NULL | NULL |
| نگار | NULL | NULL | NULL |

تعداد خروجی همچنان پنج سطر است. با این حال شمارهٔ سفارش 103 از بین رفته است. چون سفارش علی پیش از اتصال به مشتری در INNER JOIN حذف شد، علی در مجموعهٔ میانی هیچ همتایی ندارد.

این مثال نشان می‌دهد که حتی یکسان بودن تعداد خروجی و تعداد مشتریان برای تأیید هم‌ارزی دو کوئری کافی نیست.

### حالت سوم. حفظ سفارش‌ها با مشتری معتبر

```sql
SELECT C.CustomerName, O.OrderID, D.ProductID, D.Qty
FROM #Customers11 AS C
JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
LEFT JOIN #Lines11 AS D ON D.OrderID = O.OrderID
ORDER BY C.CustomerID, O.OrderID, D.ProductID;
```

چهار سطر داریم. سه قلم مریم و سفارش بدون قلم علی. نگار در اتصال اول حذف شده است. سفارش 104 نیز به دلیل نبود مشتری معتبر وارد گزارش نشده است.

### حالت چهارم. تنها قلم‌های دارای مشتری و سفارش

```sql
SELECT C.CustomerName, O.OrderID, D.ProductID, D.Qty
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
JOIN #Lines11 AS D ON D.OrderID = O.OrderID
ORDER BY C.CustomerID, O.OrderID, D.ProductID;
```

سه سطر مریم باقی می‌ماند. سفارش علی و سطر خالی نگار به علت نبود قلم حذف می‌شوند.

### حالت پنجم. تمام سفارش‌های سیستم حتی با مشتری نامعتبر

```sql
SELECT O.OrderID, O.CustomerID AS RecordedCustomerID,
       C.CustomerName, D.ProductID, D.Qty
FROM #Orders11 AS O
LEFT JOIN #Customers11 AS C ON C.CustomerID = O.CustomerID
LEFT JOIN #Lines11 AS D ON D.OrderID = O.OrderID
ORDER BY O.OrderID, D.ProductID;
```

پنج سطر داریم. سفارش 104 با شناسهٔ ثبت‌شدهٔ 4 و نام مشتری خالی دیده می‌شود. نگار در این گزارش نیست چون واحد مبنا سفارش است.

### مقایسهٔ پنج گزارش

| شکل اتصال | نگار | سفارش 103 | سفارش 104 | تعداد |
|---|---|---|---|---:|
| مشتری LEFT سفارش LEFT قلم | حاضر | حاضر | غایب | 5 |
| مشتری LEFT مجموعهٔ سفارش دارای قلم | حاضر | غایب | غایب | 5 |
| مشتری INNER سفارش LEFT قلم | غایب | حاضر | غایب | 4 |
| مشتری LEFT سفارش INNER قلم | غایب | غایب | غایب | 3 |
| سفارش LEFT مشتری LEFT قلم | غایب | حاضر | حاضر | 5 |

قبل از تغییر ترتیب یا پرانتزها، این سه وضعیت را در نظر بگیر. اگر دادهٔ آزمایشی فقط سفارش‌های کامل داشته باشد، تفاوت رفتار اتصال‌ها پنهان می‌ماند.

## ۱۷. شمارش چند سطح در یک گزارش

پس از اتصال سه جدول، هم سفارش و هم محصول در خروجی حضور دارند. یک سفارش ممکن است چند قلم داشته باشد. آیا COUNT روی OrderID همیشه تعداد سفارش‌های واقعی را می‌دهد؟

```sql
SELECT C.CustomerID, C.CustomerName,
       COUNT(*) AS JoinedRows,
       COUNT(O.OrderID) AS OrderOccurrences,
       COUNT(DISTINCT O.OrderID) AS OrdersCount,
       COUNT(D.ProductID) AS LinesCount,
       COALESCE(SUM(D.Qty), 0) AS Units
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
LEFT JOIN #Lines11 AS D ON O.OrderID = D.OrderID
GROUP BY C.CustomerID, C.CustomerName
ORDER BY C.CustomerID;
```

| مشتری | سطرهای پیوند | حضور شناسهٔ سفارش | سفارش یکتا | قلم | واحد |
|---|---:|---:|---:|---:|---:|
| مریم | 3 | 3 | 2 | 3 | 9 |
| علی | 1 | 1 | 1 | 0 | 0 |
| نگار | 1 | 0 | 0 | 0 | 0 |

در سطرهای مریم، شمارهٔ سفارش 101 دو بار تکرار شده است. COUNT روی OrderID مقدار 3 را می‌دهد. برای تعداد سفارش از COUNT(DISTINCT O.OrderID) استفاده می‌کنیم.

برای علی سفارش 103 یک بار در خروجی حضور دارد، اما محصولی وجود ندارد. برای نگار هیچ شمارهٔ سفارشی وجود ندارد. به همین دلیل شمارش کلید محصول برای هر دو صفر است.

### محاسبهٔ تعداد سفارش‌های بدون قلم

```sql
SELECT C.CustomerID, C.CustomerName,
       COUNT(DISTINCT O.OrderID) AS AllOrders,
       COUNT(DISTINCT CASE WHEN D.OrderID IS NULL THEN O.OrderID END)
           AS OrdersWithoutLines
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
LEFT JOIN #Lines11 AS D ON D.OrderID = O.OrderID
GROUP BY C.CustomerID, C.CustomerName
ORDER BY C.CustomerID;
```

فقط علی یک سفارش بدون قلم دارد. نگار صفر سفارش بدون قلم دارد. در سطر نگار، D.OrderID خالی است ولی O.OrderID هم خالی است و COUNT آن را نمی‌شمارد.

اگر به‌جای شناسهٔ سفارش، در CASE عدد 1 را برگردانیم، سطر نگار نیز شمرده می‌شود. در این مسئله وجود یک سفارش واقعی بخش مهمی از تعریف شاخص است.

### پیش‌تجمیع برای جلوگیری از دوباره‌شماری مبلغ

```sql
WITH PerOrder AS
(
    SELECT OrderID, COUNT(*) AS LineCount, SUM(Qty) AS Units
    FROM #Lines11
    GROUP BY OrderID
)
SELECT C.CustomerName,
       COUNT(O.OrderID) AS OrdersCount,
       COALESCE(SUM(D.LineCount), 0) AS LinesCount,
       COALESCE(SUM(D.Units), 0) AS Units,
       COALESCE(SUM(O.Amount), 0) AS TotalAmount
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
LEFT JOIN PerOrder AS D ON D.OrderID = O.OrderID
GROUP BY C.CustomerID, C.CustomerName
ORDER BY C.CustomerID;
```

برای مریم مجموع مبلغ 370 است. اگر روی سه سطر خام مریم مبلغ را جمع می‌زدیم، 120 دو بار و 250 یک بار شمرده می‌شد و جمع 490 به دست می‌آمد. در PerOrder هر سفارش فقط یک سطر دارد و مبلغ سفارش یک بار وارد محاسبه می‌شود.

علی 80 واحد مبلغ ثبت‌شده و صفر قلم دارد. اگر گزارش مالی فقط سفارش‌های کامل را می‌خواهد، باید این شرط را در تعریف گزارش لحاظ کنیم. وجود مبلغ به‌تنهایی کامل بودن سفارش را تضمین نمی‌کند.

## ۱۸. گزارش کاربردی با چند وضعیت

تصور کن واحد پشتیبانی سه نوع تماس دارد. مشتری بدون سفارش به راهنمای خرید نیاز دارد. مشتری دارای سفارش بدون قلم به تکمیل پیش‌نویس نیاز دارد. مشتری دارای اقلام در مسیر عادی فروش است.

```sql
SELECT C.CustomerName, O.OrderID, D.ProductID,
       CASE
           WHEN O.OrderID IS NULL THEN N'مشتری بدون سفارش'
           WHEN D.OrderID IS NULL THEN N'سفارش بدون قلم'
           ELSE N'قلم ثبت شده'
       END AS Status
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
LEFT JOIN #Lines11 AS D ON O.OrderID = D.OrderID
ORDER BY C.CustomerID, O.OrderID, D.ProductID;
```

ترتیب WHENها مهم است. برای نگار هم O.OrderID و هم D.OrderID خالی است. اگر اول D.OrderID را بررسی کنیم، او به اشتباه دارای سفارش بدون قلم معرفی می‌شود.

### گزارش یک سطر برای هر مشتری

```sql
WITH PerOrder AS
(
    SELECT OrderID, SUM(Qty) AS Units
    FROM #Lines11
    GROUP BY OrderID
)
SELECT C.CustomerID, C.CustomerName,
       COUNT(O.OrderID) AS OrdersCount,
       COUNT(D.OrderID) AS OrdersWithLines,
       COUNT(O.OrderID) - COUNT(D.OrderID) AS OrdersWithoutLines,
       CASE
           WHEN COUNT(O.OrderID) = 0 THEN N'راهنمای خرید'
           WHEN COUNT(O.OrderID) > COUNT(D.OrderID) THEN N'پیگیری پیش‌نویس'
           ELSE N'فروش عادی'
       END AS NextAction
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
LEFT JOIN PerOrder AS D ON D.OrderID = O.OrderID
GROUP BY C.CustomerID, C.CustomerName
ORDER BY C.CustomerID;
```

هر مشتری یک سطر دارد. اگر مشتری هم سفارش کامل و هم سفارش ناقص داشته باشد، اولویت گزارش پیگیری پیش‌نویس است. این اولویت از ترتیب شرط‌های CASE می‌آید و باید با تعریف واحد پشتیبانی هماهنگ باشد.

### وقتی فیلتر محصول سمت حفظ‌شده را تغییر می‌دهد

```sql
SELECT C.CustomerName, O.OrderID, D.ProductID, D.Qty
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
LEFT JOIN #Lines11 AS D
    ON D.OrderID = O.OrderID
   AND D.ProductID = 10
ORDER BY C.CustomerID, O.OrderID;
```

چهار سطر داریم. سفارش 101 محصول 10 دارد. سفارش 102 و 103 برای این محصول همتا ندارند، ولی شمارهٔ سفارششان باقی می‌ماند. نگار همچنان یک سطر خالی دارد.

اگر شرط D.ProductID = 10 را به WHERE انتقال بدهیم، فقط سفارش 101 باقی می‌ماند. برای پاسخ به پرسش «کدام مشتریان محصول 10 را خریده‌اند؟» این نتیجه مناسب است. برای گزارش همهٔ مشتریان همراه با وضعیت خرید این محصول، باید سطرهای بدون همتا را حفظ کنیم.

## ۱۹. تطبیق دو فایل مستقل با FULL JOIN

یک کاربرد مهم FULL JOIN مقایسهٔ موجودی ثبت‌شده در دو سیستم است. فرض کن سیستم فروش و سیستم انبار برای یک روز، تعداد کالاهای متفاوتی را گزارش کرده‌اند.

```sql
WITH SalesFile AS
(
    SELECT * FROM (VALUES (1, 10), (2, 20), (3, 5))
        AS V(ProductID, Qty)
),
WarehouseFile AS
(
    SELECT * FROM (VALUES (1, 10), (2, 18), (4, 7))
        AS V(ProductID, Qty)
)
SELECT COALESCE(S.ProductID, W.ProductID) AS ProductID,
       S.Qty AS SalesQty, W.Qty AS WarehouseQty,
       CASE
           WHEN S.ProductID IS NULL THEN N'فقط انبار'
           WHEN W.ProductID IS NULL THEN N'فقط فروش'
           WHEN S.Qty <> W.Qty THEN N'اختلاف تعداد'
           ELSE N'مطابق'
       END AS Status
FROM SalesFile AS S
FULL JOIN WarehouseFile AS W ON S.ProductID = W.ProductID
ORDER BY ProductID;
```

| محصول | فروش | انبار | وضعیت |
|---:|---:|---:|---|
| 1 | 10 | 10 | مطابق |
| 2 | 20 | 18 | اختلاف تعداد |
| 3 | 5 | NULL | فقط فروش |
| 4 | NULL | 7 | فقط انبار |

شرط ON روی هویت محصول است. تعداد کالا را بعد از یافتن همتا مقایسه کرده‌ایم. اگر برابری تعداد را هم داخل ON بنویسیم، محصول 2 به دو سطر مجزا تبدیل می‌شود. یکی فقط فروش و دیگری فقط انبار. آن وقت تشخیص اختلاف دو واحدی دشوارتر می‌شود.

### مقایسهٔ فایل‌هایی با چند سطر برای هر کالا

اگر فروش یک محصول در چند فاکتور ثبت شده باشد، ابتدا در هر فایل تعدادها را بر اساس محصول جمع کن. وگرنه دو سطر فروش و سه سطر انبار برای یک کالا، شش جفت می‌سازند.

```sql
WITH SalesFile AS
(
    SELECT ProductID, SUM(Qty) AS Qty
    FROM (VALUES (1, 4), (1, 6), (2, 20), (3, 5)) AS V(ProductID, Qty)
    GROUP BY ProductID
),
WarehouseFile AS
(
    SELECT ProductID, SUM(Qty) AS Qty
    FROM (VALUES (1, 3), (1, 7), (2, 18), (4, 7)) AS V(ProductID, Qty)
    GROUP BY ProductID
)
SELECT COALESCE(S.ProductID, W.ProductID) AS ProductID,
       S.Qty AS SalesQty, W.Qty AS WarehouseQty,
       COALESCE(S.Qty, 0) - COALESCE(W.Qty, 0) AS Difference
FROM SalesFile AS S
FULL JOIN WarehouseFile AS W ON S.ProductID = W.ProductID
WHERE S.ProductID IS NULL OR W.ProductID IS NULL OR S.Qty <> W.Qty
ORDER BY ProductID;
```

فقط محصولات 2، 3 و 4 باقی می‌مانند. اختلاف‌ها به ترتیب 2، 5 و منفی 7 هستند. برای محاسبهٔ اختلاف، نبود محصول در یکی از فایل‌ها را صفر فرض کرده‌ایم. اگر فایل ناقص باشد، باید ابتدا علت نبود رکورد را بررسی کنیم.

### وقتی مقدار واقعی می‌تواند NULL باشد

اگر یک محصول در هر دو فایل وجود داشته باشد اما مقدار یکی از تعدادها نامعلوم باشد، شرط S.Qty <> W.Qty به‌تنهایی آن را پیدا نمی‌کند. در SQL Server 2022 به بعد می‌توان برای تشخیص تفاوت از IS DISTINCT FROM استفاده کرد.

```sql
SELECT V.ProductID, V.SalesQty, V.WarehouseQty
FROM (VALUES (1, 10, 10), (2, 20, NULL), (3, NULL, NULL), (4, 7, 9))
    AS V(ProductID, SalesQty, WarehouseQty)
WHERE V.SalesQty IS DISTINCT FROM V.WarehouseQty;
```

محصول 2 و 4 انتخاب می‌شوند. هر دو مقدار محصول 3 خالی‌اند و از دید این مقایسه تفاوتی ندارند. برای کنترل کیفیت داده، گزارش مقدارهای خالی را جداگانه هم بررسی کن.

## ۲۰. SQL Server چگونه JOIN را اجرا می‌کند؟

تا اینجا دربارهٔ نتیجهٔ منطقی صحبت کردیم. اکنون می‌خواهیم ببینیم موتور برای رسیدن به همان نتیجه چه انتخاب‌هایی دارد.

### ترتیب منطقی با ترتیب فیزیکی فرق دارد

در پرس‌وجوی زیر، از نظر منطقی ابتدا مشتری و سفارش به هم متصل می‌شوند و سپس قلم‌ها به نتیجه اضافه می‌شوند.

```sql
SELECT C.CustomerID, O.OrderID, D.ProductID, D.Qty
FROM dbo.Customers AS C
JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
JOIN dbo.OrderDetails AS D ON D.OrderID = O.OrderID
WHERE C.CustomerID = 1
ORDER BY O.OrderID, D.ProductID;
```

برای مشتری 1 دوازده قلم در شش سفارش داریم. موتور می‌تواند ابتدا سفارش‌های مشتری 1 را محدود کند و سپس به سراغ قلم‌ها برود. ممکن است با توجه به ایندکس‌ها و آمار، مسیر دیگری را انتخاب کند.

Query Optimizer یا بهینه‌ساز، بین مسیرهای مجاز بر اساس تخمین هزینه انتخاب می‌کند. هزینهٔ تخمینی به تعداد سطرهای مورد انتظار، الگوی دسترسی، مرتب بودن داده، حافظه و عوامل دیگر وابسته است. انتخاب موتور لزوماً سریع‌ترین مسیر ممکن برای هر اجرای واقعی نیست.

### سه روش فیزیکی پرکاربرد

| روش | ایدهٔ اصلی | نمونهٔ مناسب برای فهم |
|---|---|---|
| Nested Loops | برای هر سطر ورودی اول، همتا را در ورودی دوم پیدا می‌کند | چند سفارش محدود و جست‌وجوی ارزان اقلام با OrderID |
| Hash Match | روی یک ورودی ساختار هش می‌سازد و کلیدهای ورودی دیگر را جست‌وجو می‌کند | اتصال برابری دو مجموعهٔ بزرگ که ترتیب مناسب ندارند |
| Merge Join | دو جریان مرتب بر اساس کلید اتصال را پیش می‌برد | دو ورودی مرتب با کلیدهای قابل مقایسه |

در Nested Loops ممکن است به ازای هر سفارش یک جست‌وجو در ایندکس اقلام انجام شود. اگر ورودی اول بزرگ شود و هر جست‌وجو هزینهٔ زیادی داشته باشد، تعداد خواندن‌ها بالا می‌رود.

در Hash Match ورودی مناسب برای ساخت جدول هش انتخاب می‌شود. اگر حافظهٔ لازم فراهم نباشد، بخشی از عملیات می‌تواند به tempdb منتقل شود. در Merge Join اگر ترتیب مورد نیاز از ایندکس‌ها به دست نیاید، مرتب‌سازی جداگانه هزینه دارد.

نام روش فیزیکی، جهت حفظ سطرهای نتیجه را تعیین نمی‌کند. ممکن است یک LEFT JOIN در طرح اجرا با عملگر فیزیکی متفاوتی از اجرای دیگر دیده شود. در مشخصات عملگر، Logical Operation و Physical Operation را جدا بخوان.

### چرا اتصال بیرونی محدودیت بیشتری دارد؟

در اتصال داخلی، جابه‌جایی دو ورودی با حفظ شرط‌ها معمولاً همان جفت‌ها را می‌سازد. در پیوند بیرونی باید سطرهای بدون همتای سمت تعیین‌شده هم باقی بمانند. بهینه‌ساز فقط تغییراتی را می‌تواند اعمال کند که نتیجهٔ منطقی را حفظ کنند.

مثلاً در بخش ۱۶ دیدیم که جابه‌جایی گروه سفارش و قلم، شمارهٔ سفارش 103 را حذف می‌کرد. چنین تغییری بدون اثبات هم‌ارزی مجاز نیست.

از طرف دیگر، اگر WHERE سطرهای خالی طرف مقابل را حتماً حذف کند، موتور ممکن است پیوند بیرونی را به پیوند داخلی ساده کند.

```sql
SELECT C.CustomerID, O.OrderID
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
WHERE O.OrderID IS NOT NULL;
```

در دادهٔ آموزشی 830 سطر برمی‌گردد. شرط آخر تمام سطرهای تکمیل‌شده با NULL را حذف می‌کند. چون OrderID واقعی همیشه مقدار دارد، این پرس‌وجو با INNER JOIN هم‌ارز است.

### آیا جدول کوچک‌تر همیشه باید اول باشد؟

خیر. مشتریان 91 سطر و سفارش‌ها 830 سطر دارند. اگر از مشتریان شروع کنیم و فقط سفارش‌های مشتری 1 را بخواهیم، موتور ممکن است با یک جست‌وجوی مناسب مستقیماً به همان سفارش‌ها برسد. اگر همهٔ سفارش‌ها لازم باشند، مسیر متفاوتی می‌تواند اقتصادی‌تر باشد.

در LEFT JOIN قرار دادن جدول کوچک‌تر در سمت چپ به معنای حفظ همهٔ سطرهای آن جدول است. این کار یک انتخاب معنایی هم هست. ابتدا مشخص کن کدام داده باید حفظ شود و سپس طرح اجرا را بررسی کن.

## ۲۱. بررسی طرح اجرا در SSMS

### طرح تخمینی و واقعی

1. پرس‌وجوی مورد نظر را در پنجرهٔ SSMS انتخاب کن.
2. با Ctrl+L طرح تخمینی را ببین. این حالت اجرای پرس‌وجو را لازم ندارد.
3. با Ctrl+M گزینهٔ دریافت طرح واقعی را فعال کن و پرس‌وجو را اجرا کن.
4. در تب Execution Plan مشخصات هر عملگر را بررسی کن. برای مطالعهٔ مسیر داده در نمودار متداول SSMS از سمت راست به چپ حرکت کن.
5. تعداد سطرهای تخمینی را با تعداد واقعی مقایسه کن. در عملگرهایی که چند بار اجرا می‌شوند، تعداد اجرا و مقیاس شمارش سطرها را هم در نظر بگیر.

برای مقایسه به این ویژگی‌ها دقت کن.

| ویژگی | چه چیزی را بررسی می‌کنیم؟ |
|---|---|
| Logical Operation | نوع رابطهٔ منطقی و حفظ سطرها |
| Physical Operation | روش فیزیکی انتخاب‌شده |
| Estimated Number of Rows | تخمین تعداد سطرها |
| Actual Number of Rows | تعداد مشاهده‌شده در اجرا |
| Number of Executions | تعداد دفعات اجرای عملگر |
| Seek Predicates و Predicate | شرط جست‌وجو و شرط بررسی سطرها |
| هشدارهای اجرا | مواردی مانند انتقال دادهٔ موقت به دیسک |

### آزمایش روی دو گزارش مشابه

```sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT C.CustomerID, O.OrderID, OD.ProductID, OD.Qty
FROM dbo.Customers AS C
INNER JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
INNER JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
ORDER BY C.CustomerID, O.OrderID, OD.ProductID;

SELECT C.CustomerID, O.OrderID, OD.ProductID, OD.Qty
FROM dbo.Customers AS C
INNER JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
LEFT JOIN dbo.OrderDetails AS OD ON O.OrderID = OD.OrderID
ORDER BY C.CustomerID, O.OrderID, OD.ProductID;

SET STATISTICS TIME OFF;
SET STATISTICS IO OFF;
```

در تب Messages، تعداد خواندن‌های منطقی و اطلاعات زمان را مشاهده کن. هر دو نتیجه در این داده 2155 سطر دارند. در صورت وجود سفارش بدون قلم، نسخهٔ دوم آن سفارش را حفظ خواهد کرد.

برای تمرین، این مقادیر را برای هر دو نسخه یادداشت کن.

| معیار | نسخهٔ داخلی | نسخهٔ بیرونی |
|---|---|---|
| تعداد سطر خروجی | 2155 | 2155 |
| نوع عملگر اتصال دوم | از طرح اجرا بخوان | از طرح اجرا بخوان |
| خواندن منطقی Orders | از Messages بخوان | از Messages بخوان |
| خواندن منطقی OrderDetails | از Messages بخوان | از Messages بخوان |
| زمان CPU | از Messages بخوان | از Messages بخوان |

اولین اجرا ممکن است هزینهٔ کامپایل و خواندن داده از دیسک داشته باشد. در اجرای بعدی بخشی از داده‌ها ممکن است در حافظه باشند. برای مقایسه، چند بار اجرا کن و شرایط را ثابت نگه دار. زمان نمایش نتیجه در SSMS هم می‌تواند روی تجربهٔ کاربر اثر بگذارد.

### اهمیت ستون‌های انتخابی

```sql
SELECT *
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
WHERE C.CustomerID IN (1, 22)
ORDER BY C.CustomerID, O.OrderID;
```

این پرس‌وجو برای شناخت ستون‌های دو جدول مفید است. شش سفارش مشتری 1 و یک سطر خالی مشتری 22 را می‌بینی. هر دو جدول ستون CustomerID دارند و در خروجی دو ستون هم‌نام ظاهر می‌شود.

```sql
SELECT C.CustomerID, C.CompanyName, O.OrderID, O.OrderDate
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
WHERE C.CustomerID IN (1, 22)
ORDER BY C.CustomerID, O.OrderID;
```

این نسخه همان هفت سطر را فقط با اطلاعات مورد نیاز گزارش نمایش می‌دهد. انتخاب ستون‌های کمتر می‌تواند حجم انتقال داده را کاهش دهد و گاهی امکان استفاده از ایندکس پوشش‌دهنده را فراهم کند. اثر دقیق را باید با طرح و آمار اجرا بررسی کرد.

## ۲۲. آزمایش FORCE ORDER

در یک پرس‌وجوی چندجدولی، بهینه‌ساز معمولاً می‌تواند ترتیب منطقی اتصال‌های داخلی را به شکلی مجاز تغییر دهد. راهنمای FORCE ORDER از موتور می‌خواهد ترتیب اتصال تعیین‌شده در متن پرس‌وجو را حفظ کند.

این گزینه ترتیب سطرهای خروجی را مشخص نمی‌کند. برای ترتیب خروجی به ORDER BY نیاز داریم. همچنین FORCE ORDER به‌تنهایی الگوریتم فیزیکی خاصی را انتخاب نمی‌کند و مانع جابه‌جایی نقش‌های داخلی عملگرها در همهٔ شرایط نمی‌شود.

### مثال با دیتابیس نمونهٔ AdventureWorks2019

در این دیتابیس، Person.Person اطلاعات اشخاص را نگه می‌دارد. Person.PersonPhone شماره‌های تماس و Sales.SalesPerson اطلاعات فروشندگان را دارد. BusinessEntityID شناسهٔ مشترک ارتباط است.

اگر دیتابیس نمونه را نصب کرده‌ای، دو پرس‌وجوی زیر را در پنجره‌ای جدا اجرا کن. نام سه‌بخشی دیتابیس، شِما و جدول را مشخص می‌کند. به این ترتیب نیازی به تغییر دیتابیس جاری تمرین‌های فروش نداریم.

```sql
SELECT P.BusinessEntityID, P.FirstName, P.LastName,
       PP.PhoneNumber, SP.SalesYTD
FROM AdventureWorks2019.Person.Person AS P
JOIN AdventureWorks2019.Person.PersonPhone AS PP
    ON PP.BusinessEntityID = P.BusinessEntityID
JOIN AdventureWorks2019.Sales.SalesPerson AS SP
    ON SP.BusinessEntityID = P.BusinessEntityID;

SELECT P.BusinessEntityID, P.FirstName, P.LastName,
       PP.PhoneNumber, SP.SalesYTD
FROM AdventureWorks2019.Person.Person AS P
JOIN AdventureWorks2019.Person.PersonPhone AS PP
    ON PP.BusinessEntityID = P.BusinessEntityID
JOIN AdventureWorks2019.Sales.SalesPerson AS SP
    ON SP.BusinessEntityID = P.BusinessEntityID
OPTION (FORCE ORDER);
```

هر دو نسخه باید همان جفت‌های شخص، شمارهٔ تماس و فروشنده را برگردانند. اگر یک فروشنده دو شماره داشته باشد، دو سطر برای او دیده می‌شود. شخص بدون شماره یا شخصی که در جدول فروشندگان نیست از خروجی حذف می‌شود.

در نسخهٔ اول موتور می‌تواند ابتدا اشخاص را با فروشندگان محدود کند و سپس شماره‌ها را بخواند. در نسخهٔ دوم ترتیب اتصال نوشته‌شده حفظ می‌شود. ممکن است هر دو طرح یکسان باشند. وجود راهنما به‌تنهایی به معنای تغییر طرح یا کاهش زمان نیست.

### آزمایش مستقل بدون نصب دیتابیس نمونه

برای اجرای همان منطق، چهار شخص، چهار شماره و دو فروشنده می‌سازیم.

```sql
DROP TABLE IF EXISTS #Phone11, #Seller11, #Person11;

CREATE TABLE #Person11
(
    BusinessEntityID int PRIMARY KEY,
    FirstName nvarchar(30) NOT NULL
);

CREATE TABLE #Phone11
(
    BusinessEntityID int NOT NULL,
    PhoneNumber varchar(20) NOT NULL,
    PRIMARY KEY (BusinessEntityID, PhoneNumber)
);

CREATE TABLE #Seller11
(
    BusinessEntityID int PRIMARY KEY,
    SalesYTD decimal(12, 2) NOT NULL
);

INSERT INTO #Person11 (BusinessEntityID, FirstName)
VALUES (1, N'شادی'), (2, N'رضا'), (3, N'فرهاد'), (4, N'سارا');

INSERT INTO #Phone11 (BusinessEntityID, PhoneNumber)
VALUES (1, '1001'), (1, '1002'), (2, '2001'), (4, '4001');

INSERT INTO #Seller11 (BusinessEntityID, SalesYTD)
VALUES (1, 5000), (3, 2500);
```

```sql
SELECT P.BusinessEntityID, P.FirstName, PP.PhoneNumber, SP.SalesYTD
FROM #Person11 AS P
JOIN #Phone11 AS PP ON PP.BusinessEntityID = P.BusinessEntityID
JOIN #Seller11 AS SP ON SP.BusinessEntityID = P.BusinessEntityID
ORDER BY P.BusinessEntityID, PP.PhoneNumber;

SELECT P.BusinessEntityID, P.FirstName, PP.PhoneNumber, SP.SalesYTD
FROM #Person11 AS P
JOIN #Phone11 AS PP ON PP.BusinessEntityID = P.BusinessEntityID
JOIN #Seller11 AS SP ON SP.BusinessEntityID = P.BusinessEntityID
ORDER BY P.BusinessEntityID, PP.PhoneNumber
OPTION (FORCE ORDER);
```

هر دو نتیجه دو سطر دارند. شادی فروشنده است و دو شماره دارد. فرهاد فروشنده است ولی شمارهٔ تماس ندارد. رضا و سارا شماره دارند ولی در فهرست فروشندگان نیستند.

| مسیر منطقی | تعداد سطر مرحلهٔ اول | تعداد سطر نهایی |
|---|---:|---:|
| شخص و تلفن، سپس فروشنده | 4 | 2 |
| شخص و فروشنده، سپس تلفن | 2 | 2 |

این جدول نتیجهٔ منطقی دو ترتیب ممکن را نشان می‌دهد. برای دیدن عملکرد فیزیکی، طرح واقعی را بررسی کن. دادهٔ کوچک تمرین برای مشاهدهٔ معنای اتصال مناسب است و از روی زمان اجرای آن نمی‌توان دربارهٔ کارایی سامانهٔ بزرگ نتیجه گرفت.

### اگر فروشندهٔ بدون شماره هم باید دیده شود

```sql
SELECT P.BusinessEntityID, P.FirstName, PP.PhoneNumber, SP.SalesYTD
FROM #Seller11 AS SP
JOIN #Person11 AS P ON P.BusinessEntityID = SP.BusinessEntityID
LEFT JOIN #Phone11 AS PP ON PP.BusinessEntityID = P.BusinessEntityID
ORDER BY P.BusinessEntityID, PP.PhoneNumber;
```

اکنون سه سطر داریم. دو شمارهٔ شادی و یک سطر خالی برای شمارهٔ فرهاد. برای تغییر جامعهٔ گزارش باید نوع اتصال را اصلاح کنیم. راهنمای بهینه‌سازی برای تغییر نتیجهٔ منطقی طراحی نشده است.

### چه زمانی به راهنمای بهینه‌سازی فکر کنیم؟

ابتدا شرط‌ها، سطح خروجی، آمار و ایندکس‌ها را بررسی کن. اگر یک مشکل تکرارپذیر با دادهٔ نمایندهٔ محیط واقعی مشاهده شد، نسخهٔ دارای راهنما را با نسخهٔ معمولی مقایسه کن. تغییر توزیع داده‌ها در آینده می‌تواند مسیری را که امروز مناسب است، پرهزینه کند. به همین دلیل راهنماهای پرس‌وجو را پس از بررسی گزینه‌های معمول به کار می‌بریم.

## ۲۳. پروژهٔ پایانی. گزارش سالانهٔ همهٔ مشتریان

مدیر فروش برای سال 2015 یک گزارش می‌خواهد. هر مشتری باید یک سطر داشته باشد. مشتریانی که در آن سال سفارش نداشته‌اند هم باید دیده شوند. برای هر مشتری پنج شاخص لازم است.

- تعداد سفارش‌های سال
- تعداد قلم‌های سفارش
- مجموع واحدهای خریداری‌شده
- مجموع هزینهٔ حمل
- تعداد سفارش‌های فاقد قلم

در انتها یک سطر جمع کل هم می‌خواهیم. اگر بعداً تاریخ گزارش تغییر کرد، فقط ابتدا و انتهای بازه باید تغییر کند.

### طراحی گزارش

برای جلوگیری از تکرار هزینهٔ حمل، ابتدا اقلام را به سطح سفارش می‌رسانیم. سپس سفارش‌های سال را به مشتریان وصل می‌کنیم. چون همهٔ مشتریان باید دیده شوند، محدودیت تاریخ در شرط ON قرار می‌گیرد.

```sql
DECLARE @StartDate date = '20150101';
DECLARE @EndDate date = '20160101';

WITH PerOrder AS
(
    SELECT OD.OrderID, COUNT(*) AS LineCount, SUM(OD.Qty) AS Units
    FROM dbo.OrderDetails AS OD
    GROUP BY OD.OrderID
)
SELECT C.CustomerID,
       CASE WHEN GROUPING(C.CustomerID) = 1 THEN N'جمع کل'
            ELSE C.CompanyName END AS CompanyLabel,
       GROUPING(C.CustomerID) AS IsTotal,
       COUNT(O.OrderID) AS OrdersCount,
       COALESCE(SUM(D.LineCount), 0) AS LinesCount,
       COALESCE(SUM(D.Units), 0) AS Units,
       COALESCE(SUM(O.Freight), 0) AS FreightTotal,
       COUNT(O.OrderID) - COUNT(D.OrderID) AS OrdersWithoutLines
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O
    ON O.CustomerID = C.CustomerID
   AND O.OrderDate >= @StartDate
   AND O.OrderDate < @EndDate
LEFT JOIN PerOrder AS D ON D.OrderID = O.OrderID
GROUP BY GROUPING SETS
(
    (C.CustomerID, C.CompanyName),
    ()
)
ORDER BY IsTotal, C.CustomerID;
```

### چرا هر قسمت لازم است؟

PerOrder سفارش دارای قلم را به یک سطر تبدیل می‌کند. اگر سفارشی بدون قلم باشد، در این مجموعه سطر ندارد. اتصال بیرونی به PerOrder اجازه می‌دهد چنین سفارشی در گزارش مشتری بماند.

تعداد سفارش‌ها از O.OrderID و تعداد سفارش‌های دارای قلم از D.OrderID محاسبه می‌شود. اختلاف این دو شمارش، تعداد سفارش‌های بدون قلم است. مشتری بدون سفارش در هر دو شمارش صفر می‌گیرد.

در GROUPING SETS شناسه و نام شرکت را با هم نگه می‌داریم. گروه خالی جمع کل را می‌سازد. GROUPING مشخص می‌کند چه زمانی باید برچسب جمع کل را نمایش بدهیم. این بخش را در [جلسهٔ نهم](session-09.md) با جزئیات بررسی کردیم.

### کنترل نتیجه از مسیر مستقل

```sql
SELECT COUNT(*) AS OrdersCount,
       COUNT(DISTINCT CustomerID) AS ActiveCustomers,
       SUM(Freight) AS FreightTotal
FROM dbo.Orders
WHERE OrderDate >= '20150101' AND OrderDate < '20160101';

SELECT COUNT(*) AS LinesCount, SUM(D.Qty) AS Units
FROM dbo.OrderDetails AS D
JOIN dbo.Orders AS O ON D.OrderID = O.OrderID
WHERE O.OrderDate >= '20150101' AND O.OrderDate < '20160101';
```

در دادهٔ آموزشی، 408 سفارش از 86 مشتری فعال در سال 2015 ثبت شده است. جمع کل گزارش را با این دو پرس‌وجو مقایسه کن. این مقایسه زمانی معتبر است که همهٔ سفارش‌ها مشتری معتبر داشته باشند.

| سطر گزارش | سفارش | قلم | واحد کالا | هزینهٔ حمل | سفارش بدون قلم |
|---|---:|---:|---:|---:|---:|
| مشتری 1 | 3 | 6 | 79 | 114.42 | 0 |
| مشتری 22 | 0 | 0 | 0 | 0 | 0 |
| جمع کل | 408 | 1059 | 25489 | 32468.77 | 0 |

### کنترل جامعهٔ گزارش

```sql
SELECT O.OrderID, O.CustomerID
FROM dbo.Orders AS O
LEFT JOIN dbo.Customers AS C ON C.CustomerID = O.CustomerID
WHERE O.OrderDate >= '20150101'
  AND O.OrderDate < '20160101'
  AND C.CustomerID IS NULL;
```

خروجی خالی است. اگر سفارش بدون مشتری معتبر وجود داشت، در گزارش مشتریان وارد نمی‌شد و باید آن را جداگانه بررسی می‌کردیم.

### بررسی مشتریان فاقد سفارش

```sql
SELECT C.CustomerID, C.CompanyName
FROM dbo.Customers AS C
WHERE NOT EXISTS
(
    SELECT 1
    FROM dbo.Orders AS O
    WHERE O.CustomerID = C.CustomerID
      AND O.OrderDate >= '20150101'
      AND O.OrderDate < '20160101'
)
ORDER BY C.CustomerID;
```

شناسه‌های 13، 22، 40، 57 و 69 باید در گزارش نهایی تعداد سفارش صفر داشته باشند. تعداد کل سطرهای پروژه 92 است. 91 سطر مشتری و یک سطر جمع کل.

### خطای متداول در مصرف گزارش

اگر برنامهٔ سمت کاربر همهٔ سطرهای ستون OrdersCount را جمع کند، عدد 816 به دست می‌آید. 408 سفارش در سطرهای مشتری و همان 408 سفارش در سطر جمع کل شرکت کرده‌اند. برای نمایش مجموع، تنها سطر IsTotal برابر 1 را بخوان یا مجموع سطرهای جزئیات را محاسبه کن.

## ۲۴. تمرین‌های تشریحی با پاسخ

برای تمرین‌ها از جدول‌های موقت همین جلسه استفاده کن. پیش از اجرا، خروجی را با دست بنویس و مشخص کن کدام سمت باید حفظ شود.

### تمرین ۱. پیش‌بینی تعداد پیوند

دو جدول داریم. در سمت چپ کلیدهای 1، 2 و 3 و در سمت راست کلیدهای 1، 1، 2 و 4 هستند. تعداد خروجی چهار نوع پیوند روی برابری کلید چیست؟

**پاسخ.** سه جفت معتبر داریم. کلید 3 فقط در سمت چپ و کلید 4 فقط در سمت راست است. INNER سه، LEFT چهار، RIGHT چهار و FULL پنج سطر تولید می‌کند. CROSS نیز 12 جفت می‌سازد.

### تمرین ۲. جدول راست خالی

جدول سمت چپ 12 سطر و سمت راست صفر سطر دارد. اگر از FULL JOIN استفاده کنیم، چند سطر خواهیم داشت؟

**پاسخ.** 12 سطر. همهٔ سطرهای سمت چپ بدون همتا هستند و حفظ می‌شوند. تمام ستون‌های سمت راست در نتیجه NULL خواهند بود.

### تمرین ۳. چند همتا برای یک کلید

دو رکورد از سمت چپ و سه رکورد از سمت راست کلید 5 دارند. علاوه بر آن، یک سطر فقط در سمت چپ و دو سطر فقط در سمت راست وجود دارد. تعداد FULL JOIN چقدر است؟

**پاسخ.** کلید 5 شش جفت می‌سازد. سه سطر بدون همتا به آن اضافه می‌شوند. حاصل 9 سطر است. تعداد کلیدهای مشترک برای محاسبهٔ تعداد سطرها کافی نیست.

### تمرین ۴. جهت اتصال

نام همهٔ مشتریان را همراه با شمارهٔ سفارش نمایش بده، ولی Orders را اولین جدول FROM قرار بده.

```sql
SELECT C.CustomerID, C.CompanyName, O.OrderID
FROM dbo.Orders AS O
RIGHT JOIN dbo.Customers AS C ON O.CustomerID = C.CustomerID
ORDER BY C.CustomerID, O.OrderID;
```

**پاسخ.** 832 سطر. با اینکه سفارش‌ها ابتدا نوشته شده‌اند، RIGHT JOIN مشتریان سمت راست را حفظ می‌کند.

### تمرین ۵. یافتن سفارش بدون مشتری

```sql
SELECT O.OrderID, O.CustomerID
FROM #Orders11 AS O
LEFT JOIN #Customers11 AS C ON O.CustomerID = C.CustomerID
WHERE C.CustomerID IS NULL;
```

**پاسخ.** سفارش 104 با شناسهٔ ثبت‌شدهٔ 4. اگر به جای C.CustomerID از O.CustomerID استفاده کنیم، نتیجه خالی می‌شود چون مقدار موجود در سفارش 4 است.

### تمرین ۶. انتخاب ستون اختیاری

این پرس‌وجو چند سطر برمی‌گرداند و چرا؟

```sql
SELECT C.CustomerName, O.OrderID
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
WHERE O.Note IS NULL
ORDER BY C.CustomerID;
```

**پاسخ.** سه سطر. سفارش 102 مریم، سفارش 103 علی و سطر بدون سفارش نگار. Note در دو سفارش واقعی نیز NULL است. برای یافتن فقط مشتری بدون سفارش باید OrderID را بررسی کنیم.

### تمرین ۷. شرط اشتباه در ON

```sql
SELECT C.CustomerName, O.OrderID
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O
    ON C.CustomerID = O.CustomerID
   AND O.OrderID IS NULL;
```

**پاسخ.** هر سه مشتری یک سطر با OrderID خالی می‌گیرند. هیچ سفارش واقعی کلید اصلی NULL ندارد. شرط ON همهٔ جفت‌ها را رد می‌کند و مرحلهٔ حفظ سمت چپ سه سطر می‌سازد.

### تمرین ۸. مشتریان بدون سفارش گران

همهٔ مشتریانی را پیدا کن که هیچ سفارش با مبلغ حداقل 200 ندارند.

```sql
SELECT C.CustomerID, C.CustomerName
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O
    ON O.CustomerID = C.CustomerID
   AND O.Amount >= 200
WHERE O.OrderID IS NULL
ORDER BY C.CustomerID;
```

**پاسخ.** علی و نگار. علی یک سفارش ارزان دارد و نگار هیچ سفارشی ندارد. هر دو در مجموعهٔ سفارش‌های واجد شرایط همتا ندارند.

### تمرین ۹. مشتریان دارای سفارش، اما فاقد سفارش گران

```sql
SELECT C.CustomerID, C.CustomerName
FROM #Customers11 AS C
WHERE EXISTS
(
    SELECT 1 FROM #Orders11 AS O
    WHERE O.CustomerID = C.CustomerID
)
AND NOT EXISTS
(
    SELECT 1 FROM #Orders11 AS O
    WHERE O.CustomerID = C.CustomerID AND O.Amount >= 200
);
```

**پاسخ.** فقط علی. شرط نخست حضور دست‌کم یک سفارش را الزامی کرده است. نگار در تمرین قبل پذیرفته شد و اینجا حذف می‌شود.

### تمرین ۱۰. شرط سمت چپ

برای مشتریان 1 و 3 همهٔ سفارش‌ها را نشان بده. مشتری 3 باید باقی بماند.

```sql
SELECT C.CustomerID, O.OrderID
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON O.CustomerID = C.CustomerID
WHERE C.CustomerID IN (1, 3)
ORDER BY C.CustomerID, O.OrderID;
```

**پاسخ.** سه سطر. دو سفارش مریم و یک سطر خالی نگار. اگر شرط شناسه را در ON قرار بدهی، علی هم به صورت یک سطر بدون همتا باقی می‌ماند.

### تمرین ۱۱. شمارش دقیق سفارش

```sql
SELECT C.CustomerName, COUNT(*) AS RowsCount,
       COUNT(O.OrderID) AS OrderCount
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON C.CustomerID = O.CustomerID
GROUP BY C.CustomerID, C.CustomerName
ORDER BY C.CustomerID;
```

**پاسخ.** مریم 2 و 2، علی 1 و 1، نگار 1 و صفر. برای نگار یک سطر پیوند وجود دارد ولی هیچ سفارش واقعی نداریم.

### تمرین ۱۲. گروه‌بندی روی سمت اختیاری

چرا دو مشتری بدون سفارش در پرس‌وجوی زیر در یک گروه قرار می‌گیرند؟

```sql
SELECT O.CustomerID, COUNT(*) AS JoinedRows
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON C.CustomerID = O.CustomerID
GROUP BY O.CustomerID
HAVING O.CustomerID IS NULL;
```

**پاسخ.** کلید گروه از سمت سفارش آمده است. برای هر دو مشتری 22 و 57 مقدار O.CustomerID خالی است. GROUP BY هر دو را در یک گروه NULL با دو سطر قرار می‌دهد. برای گزارش جداگانهٔ هر مشتری از C.CustomerID استفاده کن.

### تمرین ۱۳. شهر بدون سفارش

```sql
SELECT C.City, COUNT(O.OrderID) AS OrdersCount
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON O.CustomerID = C.CustomerID
GROUP BY C.City
HAVING COUNT(O.OrderID) = 0;
```

**پاسخ.** سنندج. مشتری 57 در زنجان بدون سفارش است ولی مشتری دیگری از همان شهر سفارش دارد. برای سؤال شهر بدون سفارش باید گروه را در سطح شهر بسازیم.

### تمرین ۱۴. سمت‌های بدون کارمند

```sql
SELECT PT.ID, PT.Title
FROM #Personnel11 AS P
RIGHT JOIN #PersonnelType11 AS PT ON P.[Type] = PT.Title
WHERE P.ID IS NULL
ORDER BY PT.ID;
```

**پاسخ.** کارشناس و تکنسین با شناسه‌های 4 و 5. ستون P.ID نشان می‌دهد برای عنوان مرجع هیچ کارمندی پیدا نشده است.

### تمرین ۱۵. عنوان ثبت‌شدهٔ نامعتبر

```sql
SELECT P.Family, P.[Type]
FROM #Personnel11 AS P
LEFT JOIN #PersonnelType11 AS PT ON P.[Type] = PT.Title
WHERE PT.ID IS NULL;
```

**پاسخ.** جعفری با عنوان «نامشخص». برای نمایش عنوانی که کاربر ثبت کرده از ستون سمت کارکنان استفاده می‌کنیم. عنوان سمت مرجع در این سطر خالی است.

### تمرین ۱۶. شمارش سطرهای خالی دو طرف

در J1 و J2، FULL JOIN روی برابری ID انجام می‌شود. چند سطر داریم که هر دو ID خالی باشند؟

```sql
SELECT A.RowID AS LeftRow, B.RowID AS RightRow, B.Title
FROM #J1 AS A
FULL JOIN #J2 AS B ON A.ID = B.ID
WHERE A.ID IS NULL AND B.ID IS NULL
ORDER BY A.RowID, B.RowID;
```

**پاسخ.** سه سطر. دو سطر از J1 و یک سطر از J2. برای تشخیص اینکه کدام طرف واقعاً حضور دارد، RowID را بررسی کن.

### تمرین ۱۷. تطبیق صریح NULLها

در دادهٔ J1 و J2 شرط را طوری تغییر بده که دو کلید خالی نیز همتا شوند. FULL JOIN چند سطر دارد؟

```sql
SELECT COUNT(*) AS ResultRows
FROM #J1 AS A
FULL JOIN #J2 AS B
    ON A.ID = B.ID OR (A.ID IS NULL AND B.ID IS NULL);
```

**پاسخ.** چهار سطر. دو جفت معمولی و دو جفت بین دو رکورد خالی سمت اول و یک رکورد خالی سمت دوم. هیچ سطر بدون همتایی باقی نمی‌ماند.

### تمرین ۱۸. شمارش با کلید nullable

```sql
SELECT COUNT(*) AS JoinedRows,
       COUNT(B.ID) AS KnownIDs,
       COUNT(B.RowID) AS ActualRightRows
FROM #J1 AS A
RIGHT JOIN #J2 AS B ON A.ID = B.ID;
```

**پاسخ.** سه سطر، دو شناسهٔ معلوم و سه رکورد واقعی سمت راست. سطر Three در J2 وجود دارد ولی ID آن خالی است. RowID برای شمارش رکورد واقعی مناسب‌تر است.

### تمرین ۱۹. ترتیب اتصال و سفارش ناقص

چرا در زنجیرهٔ مشتری LEFT سفارش LEFT قلم، شمارهٔ سفارش 103 باقی می‌ماند ولی در مشتری LEFT مجموعهٔ سفارش INNER قلم، شمارهٔ 103 حذف می‌شود؟

**پاسخ.** در زنجیرهٔ اول، سطر سفارش 103 جزئی از ورودی حفظ‌شدهٔ اتصال دوم است. در حالت دوم، سفارش 103 پیش از اتصال به مشتری حذف شده است. علی همچنان به عنوان مشتری حفظ می‌شود اما اطلاعات سفارش او دیگر در مجموعهٔ میانی وجود ندارد.

### تمرین ۲۰. سفارش پیش‌نویس

```sql
SELECT O.OrderID, O.CustomerID
FROM #Orders11 AS O
LEFT JOIN #Lines11 AS D ON D.OrderID = O.OrderID
WHERE D.OrderID IS NULL;
```

**پاسخ.** سفارش 103 تنها سفارش بدون قلم است. اگر از مشتریان شروع کنیم، برای مشتری بدون سفارش هم ستون قلم خالی می‌شود. در آن حالت باید وجود O.OrderID را نیز بررسی کنیم.

### تمرین ۲۱. مشتریانی که هیچ قلمی ندارند

```sql
SELECT C.CustomerName, COUNT(D.ProductID) AS LinesCount
FROM #Customers11 AS C
LEFT JOIN #Orders11 AS O ON O.CustomerID = C.CustomerID
LEFT JOIN #Lines11 AS D ON D.OrderID = O.OrderID
GROUP BY C.CustomerID, C.CustomerName
HAVING COUNT(D.ProductID) = 0
ORDER BY C.CustomerID;
```

**پاسخ.** علی و نگار. علی سفارش بدون قلم دارد. نگار هیچ سفارشی ندارد. اگر هدف مشتری دارای سفارش بدون قلم باشد، شرط COUNT(O.OrderID) > 0 را نیز در HAVING قرار بده.

### تمرین ۲۲. تعداد سفارش‌ها پس از پیوند به قلم‌ها

```sql
SELECT COUNT(*) AS JoinedRows,
       COUNT(O.OrderID) AS OrderOccurrences,
       COUNT(DISTINCT O.OrderID) AS OrdersCount,
       COUNT(D.ProductID) AS LinesCount
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O ON O.CustomerID = C.CustomerID
LEFT JOIN dbo.OrderDetails AS D ON D.OrderID = O.OrderID;
```

**پاسخ.** 2157 سطر پیوند، 2155 حضور شمارهٔ سفارش، 830 سفارش یکتا و 2155 قلم. کلید سفارش بعد از اتصال به اقلام ممکن است تکرار شود.

### تمرین ۲۳. شمارش سفارش در یک بازه

تعداد سفارش‌های سال 2015 را برای مشتریان 1، 22 و 71 نشان بده.

```sql
SELECT C.CustomerID, COUNT(O.OrderID) AS Orders2015
FROM dbo.Customers AS C
LEFT JOIN dbo.Orders AS O
    ON O.CustomerID = C.CustomerID
   AND O.OrderDate >= '20150101'
   AND O.OrderDate < '20160101'
WHERE C.CustomerID IN (1, 22, 71)
GROUP BY C.CustomerID
ORDER BY C.CustomerID;
```

**پاسخ.** به ترتیب 3، صفر و 17 سفارش. فیلتر مشتریان در WHERE قرار دارد و فیلتر تاریخ در ON تا مشتری بدون سفارش نیز حفظ شود.

### تمرین ۲۴. تشخیص تغییر معنای گزارش

دو نسخه از یک گزارش 2155 سطر تولید می‌کنند. در اولی آخرین اتصال INNER و در دومی LEFT است. آیا همیشه برابر خواهند بود؟

**پاسخ.** خیر. در دادهٔ فعلی هر سفارش حداقل یک قلم دارد. با ثبت یک سفارش بدون قلم، نسخهٔ LEFT آن را حفظ می‌کند و نسخهٔ INNER حذف می‌کند. برای آزمون هم‌ارزی، دادهٔ مرزی بساز و کلیدهای خروجی را نیز مقایسه کن.

### تمرین ۲۵. مقایسهٔ جمع هزینهٔ حمل

```sql
SELECT SUM(O.Freight) AS FreightFromOrders
FROM dbo.Orders AS O;

SELECT SUM(O.Freight) AS FreightAfterJoin
FROM dbo.Orders AS O
JOIN dbo.OrderDetails AS D ON D.OrderID = O.OrderID;
```

**پاسخ.** جمع مستقیم هزینهٔ حمل 64942.69 است. پس از اتصال به اقلام، جمع خام به 207306.10 می‌رسد چون هزینهٔ حمل سفارش‌های چندقلمی تکرار می‌شود. برای گزارش تعداد واحدها همراه با هزینهٔ حمل، اول اقلام را در سطح سفارش خلاصه کن.

### تمرین ۲۶. فروشنده بدون شمارهٔ تماس

```sql
SELECT P.BusinessEntityID, P.FirstName
FROM #Seller11 AS S
JOIN #Person11 AS P ON S.BusinessEntityID = P.BusinessEntityID
LEFT JOIN #Phone11 AS T ON T.BusinessEntityID = P.BusinessEntityID
WHERE T.BusinessEntityID IS NULL;
```

**پاسخ.** فرهاد با شناسهٔ 3. چون فقط فروشندگان را می‌خواهیم، جدول فروشنده مبنای گزارش است و عدم وجود تلفن با کلید سمت تلفن بررسی می‌شود.

### تمرین ۲۷. اثر FORCE ORDER

اگر بعد از افزودن OPTION (FORCE ORDER) تعداد سطرها تغییر کند، چه چیزی را ابتدا بررسی می‌کنی؟

**پاسخ.** متن دو پرس‌وجو، پارامترها، شرایط هم‌زمانی و تغییر داده بین دو اجرا را بررسی می‌کنم. در دو اجرای یک پرس‌وجوی قطعی روی دادهٔ ثابت، راهنمای ترتیب اتصال باید معنای منطقی نتیجه را حفظ کند. برای مقایسهٔ ترتیب نمایش نیز ORDER BY لازم است.

### تمرین ۲۸. محاسبهٔ وضعیت مشتری بدون اتصال به اقلام

برای تمام مشتریان، وضعیت «فعال» یا «بدون سفارش» را فقط بر اساس وجود سفارش تعیین کن.

```sql
SELECT C.CustomerID, C.CompanyName,
       CASE WHEN EXISTS
       (
           SELECT 1 FROM dbo.Orders AS O
           WHERE O.CustomerID = C.CustomerID
       ) THEN N'فعال'
       ELSE N'بدون سفارش'
       END AS CustomerStatus
FROM dbo.Customers AS C
ORDER BY C.CustomerID;
```

**پاسخ.** 91 سطر داریم. 89 مشتری فعال و دو مشتری بدون سفارش. چون هدف تنها تشخیص وجود رابطه است، لازم نیست برای هر سفارش سطر مستقلی بسازیم.

## ۲۵. چک‌لیست پایانی

برای مرور، یک گزارش دلخواه را با این پرسش‌ها بررسی کن.

- آیا مشخص کرده‌ام کدام سمت باید حتی بدون همتا حفظ شود؟
- آیا شرط ON دقیقاً تعریف همتای معتبر را بیان می‌کند؟
- آیا شرط WHERE سطرهای تکمیل‌شده با NULL را ناخواسته حذف می‌کند؟
- برای تشخیص نبود همتا، آیا ستونی از طرف مقابل انتخاب کرده‌ام که در رکورد واقعی همیشه مقدار دارد؟
- آیا COUNT ستاره، COUNT روی کلید و COUNT با DISTINCT را مطابق واحد گزارش به کار برده‌ام؟
- آیا در زنجیرهٔ اتصال‌ها، سفارش بدون قلم و مشتری بدون سفارش را از هم تشخیص داده‌ام؟
- آیا وقتی چند منبع فرزند دارم، پیش از جمع مبلغ، سطح جزئیات هر منبع را کنترل کرده‌ام؟
- آیا تفاوت میان حفظ یک طرف و تغییر ترتیب فیزیکی اجرای پیوند را می‌دانم؟
- آیا برای بررسی سرعت، طرح واقعی و آمار خواندن داده را با شرایط یکسان مقایسه کرده‌ام؟

### پایان تمرین

```sql
DROP TABLE IF EXISTS #Lines11, #Orders11, #Customers11,
                     #Personnel11, #PersonnelType11, #J1, #J2,
                     #Phone11, #Seller11, #Person11;
```

## منابع رسمی تکمیلی

- [ساختار FROM و انواع پیوند در T-SQL](https://learn.microsoft.com/en-us/sql/t-sql/queries/from-transact-sql)
- [پیوندهای منطقی و روش‌های اجرای فیزیکی SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/performance/joins)
- [رفتار COUNT با سطرها و مقادیر NULL](https://learn.microsoft.com/en-us/sql/t-sql/functions/count-transact-sql)
- [مقایسهٔ مقدارهای خالی با IS DISTINCT FROM](https://learn.microsoft.com/en-us/sql/t-sql/queries/is-distinct-from-transact-sql)
- [راهنماهای پرس‌وجو و FORCE ORDER](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-query)
- [مشاهدهٔ طرح اجرای واقعی در SSMS](https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-an-actual-execution-plan)
- [دیتابیس‌های نمونهٔ AdventureWorks](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure)
