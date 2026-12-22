---
title: جلسهٔ هفتم · CASE، توابع تجمعی و GROUP BY
---

# جلسهٔ هفتم · منطق شرطی CASE، توابع تجمعی و گروه‌بندی داده‌ها

<div class="lesson-intro">در این جلسه یاد می‌گیریم چگونه با CASE برای سطرها مقدار شرطی بسازیم، NULL را در شرط و مرتب‌سازی مدیریت کنیم، با Aggregate Functionها اطلاعات را خلاصه کنیم و با GROUP BY گزارش‌هایی در سطح مشتری، کارمند، سال، استان و شهر به دست آوریم.</div>

در [جلسهٔ پنجم](session-05.md) با Expressionها و فیلتر کردن و در [جلسهٔ ششم](session-06.md) با NULL و منطق سه‌ارزشی آشنا شدیم. اکنون این مفاهیم را در گزارش‌های عملی ترکیب می‌کنیم. بعد از این درس قادر خواهیم بود از صدها رکورد سفارش، خروجی معنادار چندسطره برای گزارش‌های سازمانی تولید کنیم.

## ۱. آماده‌سازی دیتابیس نمونه

[دانلود دیتابیس آموزشی TrainingSalesDb.sql](../assets/downloads/sql/TrainingSalesDb.sql)

اگر دیتابیس را قبلاً ایجاد کرده‌ای، همان نمونه را در SSMS انتخاب کن. اگر نصب نشده، مطابق [راهنمای جلسهٔ سوم](session-03.md) فایل را یک بار در محیط آموزشی و SQLCMD Mode اجرا کن. همهٔ Queryهای واقعی این درس روی همان داده‌های مشترک نوشته شده‌اند. نمونه‌های مستقل با VALUES یا جدول موقت نیز برای مشاهدهٔ حالت‌های مرزی به کار می‌روند.

```sql
USE TrainingSalesDb;
GO
SELECT DB_NAME() AS CurrentDatabase;
SELECT COUNT(*) AS ProductsCount FROM dbo.Products;
SELECT COUNT(*) AS OrderDetailsCount FROM dbo.OrderDetails;
SELECT COUNT(*) AS OrdersCount FROM dbo.Orders;
SELECT COUNT(*) AS CustomersCount FROM dbo.Customers;
SELECT COUNT(*) AS EmployeesCount FROM dbo.Employees;
```

| جدول | شمار اولیه | Grain یا معنی هر سطر |
|---|---:|---|
| Products | 77 | یک کالا |
| OrderDetails | 2155 | یک قلم کالا در یک سفارش |
| Orders | 830 | یک سفارش |
| Customers | 91 | یک مشتری |
| Employees | 9 | یک کارمند |

اعداد خروجی نمونه‌ها از فایل دادهٔ آموزشی محاسبه شده‌اند. اگر داده‌ها تغییر کرده‌اند، نتیجهٔ اجرای واقعی ممکن است متفاوت باشد. در همهٔ مثال‌ها باید به معنی هر سطر و سطح گروه‌بندی توجه کنیم؛ مثلاً COUNT روی OrderDetails تعداد اقلام سفارش را می‌شمارد، نه لزوماً تعداد سفارش یا تعداد واحد کالا.

### نقشهٔ راه

```text
CASE expression
    ├── Simple CASE: matching values
    ├── Searched CASE: conditions and ranges
    ├── NULL, ELSE, first match and result types
    └── Conditional ORDER BY
Aggregate functions
    ├── COUNT, SUM, AVG, MIN, MAX
    ├── NULL and empty result sets
    └── Conditional aggregation
GROUP BY
    ├── One grouping key
    ├── Multiple grouping keys
    ├── Grouping columns vs aggregated expressions
    └── Reporting per customer, region or employee/year
```

---

## ۲. CASE چیست و چرا در گزارش‌گیری به آن نیاز داریم؟

فرض کن در جدول Products یک عدد به نام CategoryID ذخیره شده است. کاربر گزارش نمی‌خواهد فقط عدد 1 یا 7 را ببیند، بلکه نام دسته‌بندی را نیاز دارد. یا در یک گزارش قیمت می‌خواهیم دسته‌های اقتصادی، متوسط و گران داشته باشیم. SQL Server با CASE امکان ساخت یک مقدار از روی شرایط را فراهم می‌کند.

CASE یک **Scalar Expression** است. برای هر بار ارزیابی یک مقدار تولید می‌کند. در SELECT می‌تواند به ازای هر سطر یک ستون محاسبه‌شده بسازد. CASE یک مقدار واحد را برمی‌گرداند و تعداد ستون‌ها یا Table مقصد را به صورت شرطی تغییر نمی‌دهد. برای انتخاب مسیر اجرای دستورات مستقل، کنترل جریان T-SQL مانند IF...ELSE وجود دارد.

مثال مستقل با C#:

```csharp
string category;
if (price < 50)
    category = "Low";
else if (price <= 100)
    category = "Medium";
else
    category = "High";
```

معادل شکل اعلانی این تصمیم در SQL می‌تواند چنین باشد.

```sql
SELECT ProductID, UnitPrice,
       CASE
           WHEN UnitPrice < 50 THEN 'Low'
           WHEN UnitPrice <= 100 THEN 'Medium'
           ELSE 'High'
       END AS PriceCategory
FROM dbo.Products;
```

برای دادهٔ Productها که UnitPrice آن‌ها معلوم است، Query برای هر محصول یک برچسب می‌سازد. SELECT دادهٔ موجود را تغییر نمی‌دهد؛ PriceCategory نام ستون Result Set است. اگر UnitPrice nullable بود، لازم بود برای NULL نیز به شکل صریح تصمیم بگیریم، چون در نسخهٔ بالا NULL به ELSE و برچسب High می‌رسد.

### دو فرم CASE

| فرم | منطق | کاربرد رایج |
|---|---|---|
| Simple CASE | مقایسهٔ یک Expression با چند مقدار | تبدیل Status Code، CategoryId و نوع قرارداد به Label |
| Searched CASE | ارزیابی Predicateهای مستقل | بازهٔ عددی، چند شرط ترکیبی و NULL |

هر دو یک Expression خروجی هستند و با END پایان می‌یابند. در هر فرم اولین WHEN که شرط برابری یا گزارهٔ آن TRUE باشد، مقدار THEN مربوطه را تعیین می‌کند. اگر هیچ شرطی برقرار نباشد، ELSE انتخاب می‌شود و در صورت حذف ELSE، نتیجه NULL خواهد بود. [مرجع CASE در T-SQL](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/case-transact-sql)

---

## ۳. Simple CASE، تطبیق یک مقدار با چند گزینه

Syntax عمومی این فرم:

```text
CASE input_expression
    WHEN value1 THEN result1
    WHEN value2 THEN result2
    ...
    [ELSE default_result]
END
```

موتور `input_expression = value1` و سپس `input_expression = value2` و موارد بعدی را در نظر می‌گیرد. WHEN در این فرم مقدار قابل مقایسه است. اگر هدف مقایسهٔ بازه‌ای یا ترکیب شرط‌ها باشد، Searched CASE مناسب است.

### مثال مستقل، کد وضعیت سفارش

```sql
SELECT v.OrderID, v.StatusCode,
       CASE v.StatusCode
           WHEN 0 THEN N'در انتظار پرداخت'
           WHEN 1 THEN N'پرداخت شده'
           WHEN 2 THEN N'ارسال شده'
           WHEN 3 THEN N'لغو شده'
           ELSE N'وضعیت نامشخص'
       END AS StatusText
FROM (VALUES (101,0),(102,1),(103,2),(104,3),(105,9),(106,NULL))
     AS v(OrderID, StatusCode);
```

| OrderID | StatusCode | StatusText |
|---:|---:|---|
| 101 | 0 | در انتظار پرداخت |
| 102 | 1 | پرداخت شده |
| 103 | 2 | ارسال شده |
| 104 | 3 | لغو شده |
| 105 | 9 | وضعیت نامشخص |
| 106 | NULL | وضعیت نامشخص |

در سفارش 105 هیچ WHEN برابر 9 نیست؛ در سفارش 106 مقایسهٔ NULL با مقدارهای معلوم UNKNOWN است. در هر دو حالت ELSE استفاده می‌شود. اگر تفکیک «کد نامعتبر» از «کد ثبت‌نشده» مهم باشد، در Searched CASE از `StatusCode IS NULL` به عنوان شرط جدا استفاده خواهیم کرد. در تولید واقعی می‌توان جدول مرجع Statusها با FK تعریف کرد تا کد نامعتبر وارد Database نشود. CASE برای نمایش و منطق محاسباتی ابزار مفیدی است.

### مثال واقعی Products از اسکریپت اول

```sql
SELECT ProductID, ProductName, CategoryID
FROM dbo.Products;
```

77 کالا داریم که CategoryID آن‌ها از 1 تا 8 است. می‌خواهیم نام آموزشی دسته را در نتیجه نشان دهیم.

```sql
SELECT ProductID, ProductName, CategoryID,
       CASE CategoryID
           WHEN 1 THEN N'نوشیدنی'
           WHEN 7 THEN N'ارگانیک'
           WHEN 8 THEN N'دریایی'
           WHEN 6 THEN N'گوشت و مرغ'
           WHEN 2 THEN N'ادویه‌جات'
           WHEN 3 THEN N'مرباجات'
           WHEN 4 THEN N'محصولات لبنی'
           WHEN 5 THEN N'حبوبات'
           ELSE N'متفرقه'
       END AS CategoryName
FROM dbo.Products
ORDER BY CategoryName, ProductID;
```

نام‌ها طبق نگاشت آموزشی تعریف شده‌اند. ترتیب WHENها در این مثال تغییر معنی نمی‌دهد زیرا همهٔ کدها یکتا و از هم جدا هستند. CategoryName یک مقدار محاسبه‌شده برای هر سطر است؛ ORDER BY CategoryName از Alias استفاده می‌کند و ProductID تساوی محصولات یک دسته را حل می‌کند.

| CategoryID | CategoryName | تعداد کالا در دادهٔ اولیه |
|---:|---|---:|
| 1 | نوشیدنی | 12 |
| 2 | ادویه‌جات | 12 |
| 3 | مرباجات | 13 |
| 4 | محصولات لبنی | 10 |
| 5 | حبوبات | 7 |
| 6 | گوشت و مرغ | 6 |
| 7 | ارگانیک | 5 |
| 8 | دریایی | 12 |
| مجموع | | 77 |

کالاهای ProductID=1 و 2 یک نمونه از گروه 1 هستند. اگر کالایی با کد نامعتبر یا ناموجود اضافه شود، نسخهٔ بالا برچسب متفرقه می‌گیرد. ترتیب نام‌ها به Collation متن فارسی در Database وابسته است، نه ترتیب WHENها. برای ترتیب خاص کسب‌وکار، مانند اول نوشیدنی و سپس لبنیات، می‌توان از CASE دیگری در ORDER BY استفاده کرد.

### چه زمانی CASE انتخاب مناسبی برای نام دسته است؟

یک نگاشت کم‌تعداد و ثابت در گزارش ممکن است با CASE خوانا باشد. اگر دسته‌ها توسط کاربران ایجاد یا ویرایش می‌شوند، جدول Categories مستقل با CategoryID و CategoryName، FK مناسب و JOIN معمولاً انعطاف بیشتری دارد. در این صورت تغییر نام دسته نیازی به ویرایش چندین Query ندارد. CASE در گزارش می‌تواند برای گروه‌بندی موقت چند دستهٔ واقعی نیز استفاده شود. انتخاب نگاشت داخل کوئری یا جدول مرجع به چرخهٔ حیات و قواعد داده وابسته است.

---

## ۴. Searched CASE، تصمیم بر اساس شرط‌های مستقل

فرم Searched برای Predicateهای مختلف استفاده می‌شود و الزاماً یک ستون مشخص را در همهٔ شرط‌ها مقایسه نمی‌کند.

```text
CASE
    WHEN search_condition1 THEN result1
    WHEN search_condition2 THEN result2
    ...
    [ELSE default_result]
END
```

هر عبارت WHEN می‌تواند شامل مقایسه، AND، OR، IN، BETWEEN و IS NULL باشد. برای مقدارهای بازه‌ای، این شکل معمولاً از Simple CASE مستقیم‌تر است.

### دسته‌بندی قیمت در OrderDetails (مثال واقعی)

در اسکریپت اول، قیمت‌های واحد اقلام سفارش را می‌خوانیم.

```sql
SELECT ProductID, UnitPrice FROM dbo.OrderDetails;
```

OrderDetails فهرست **اقلام سفارش** است، نه فهرست یکتای کالاها. یک ProductID ممکن است در سفارش‌های متفاوت ظاهر شود و UnitPrice هر قلم قیمت همان معامله باشد. پس برای این Query، Grain یک قلم سفارش است و 2155 سطر داریم.

```sql
SELECT OrderID, ProductID, UnitPrice,
       CASE
           WHEN UnitPrice < 50 THEN N'کمتر از 50'
           WHEN UnitPrice BETWEEN 50 AND 100 THEN N'بین 50 تا 100'
           WHEN UnitPrice > 100 THEN N'بیشتر از 100'
           ELSE N'نامشخص'
       END AS UnitPriceCategory
FROM dbo.OrderDetails
ORDER BY UnitPrice, OrderID, ProductID;
```

طبق درس پنجم، BETWEEN هر دو مرز را شامل می‌شود. بنابراین قیمت 50 در گروه میانی، 100 نیز در گروه میانی و 100.01 در گروه بیشتر از 100 خواهد بود. اگر قیمت NULL باشد هر سه مقایسه UNKNOWN و نتیجه نامشخص می‌شود. UnitPrice در دادهٔ واقعی OrderDetails اجباری است، اما در مثال مستقل NULL را هم آزمایش می‌کنیم.

```sql
SELECT v.UnitPrice,
       CASE
           WHEN v.UnitPrice < 50 THEN N'کمتر از 50'
           WHEN v.UnitPrice BETWEEN 50 AND 100 THEN N'بین 50 تا 100'
           WHEN v.UnitPrice > 100 THEN N'بیشتر از 100'
           ELSE N'نامشخص'
       END AS PriceCategory
FROM (VALUES (49.99),(50.00),(75.00),(100.00),(100.01),(NULL)) AS v(UnitPrice);
```

| UnitPrice | PriceCategory |
|---:|---|
| 49.99 | کمتر از 50 |
| 50.00 | بین 50 تا 100 |
| 75.00 | بین 50 تا 100 |
| 100.00 | بین 50 تا 100 |
| 100.01 | بیشتر از 100 |
| NULL | نامشخص |

برای دادهٔ واقعی 2155 قلم، تعداد هر دسته به شکل زیر است.

| قیمت واحد قلم سفارش | تعداد سطر |
|---|---:|
| کمتر از 50 | 1986 |
| بین 50 تا 100 | 123 |
| بیشتر از 100 | 46 |
| نامشخص | 0 |
| مجموع | 2155 |

در ادامه با GROUP BY و CASE همین جدول خلاصه را با SQL تولید خواهیم کرد. اگر هدف تعداد **کالاهای متفاوت** در هر گروه قیمت باشد، چون یک ProductID می‌تواند در چند معامله و حتی چند سطح قیمت داشته باشد، باید به طور جداگانه تعریف کنیم قیمت مرجع فعلی Products است یا قیمت تاریخی OrderDetails؛ شمارش DISTINCT ProductID در هر گروه تاریخی ممکن است یک کالا را در بیش از یک گروه بشمارد.

---

## ۵. اولین شرط TRUE، ترتیب WHENها و مرزها

ترتیب WHEN در Searched CASE اهمیت دارد. موتور از اولین شرطی که TRUE شود نتیجه می‌گیرد. بنابراین بازه‌های هم‌پوشان با ترتیب متفاوت می‌توانند خروجی متفاوت داشته باشند.

فرض کن می‌خواهیم برای نمرهٔ 17 برچسب ممتاز، برای 12 تا کمتر از 17 قبول و برای نمره کمتر از 12 مردود تعیین کنیم. نمرهٔ NULL هنوز ثبت نشده است.

```sql
SELECT v.Score,
       CASE
           WHEN v.Score IS NULL THEN N'ثبت نشده'
           WHEN v.Score >= 17 THEN N'ممتاز'
           WHEN v.Score >= 12 THEN N'قبول'
           ELSE N'مردود'
       END AS GradeStatus
FROM (VALUES (20),(17),(16),(12),(11),(0),(NULL)) AS v(Score);
```

| Score | نتیجه |
|---:|---|
| 20 | ممتاز |
| 17 | ممتاز |
| 16 | قبول |
| 12 | قبول |
| 11 | مردود |
| 0 | مردود |
| NULL | ثبت نشده |

اگر WHEN مربوط به `Score >= 12` را قبل از `Score >= 17` قرار دهیم، مقدار 20 در همان شرط اول TRUE می‌شود و دیگر به ممتاز نمی‌رسد. دو روش برای مدیریت هم‌پوشانی داریم. می‌توان شرط‌ها را از خاص به عام مرتب کرد، یا همهٔ بازه‌ها را به طور کامل و بدون تداخل تعریف کرد. در مثال بالا فرض کردیم دامنه نمره 0 تا 20 با CHECK معتبر محافظت شده است. اگر داده قدیمی یا واردشده از منابع بیرونی خارج از بازه داشته باشد، می‌توان ابتدا شرط اعتبارسنجی آن را قرار داد.

```sql
SELECT v.Score,
       CASE
           WHEN v.Score IS NULL THEN N'ثبت نشده'
           WHEN v.Score < 0 OR v.Score > 20 THEN N'نامعتبر'
           WHEN v.Score >= 17 THEN N'ممتاز'
           WHEN v.Score >= 12 THEN N'قبول'
           ELSE N'مردود'
       END AS GradeStatus
FROM (VALUES (-2),(0),(17),(21),(NULL)) AS v(Score);
```

برچسب نامعتبر برای 21 و -2 برمی‌گردد. این الگو می‌تواند در گزارش پاک‌سازی داده مفید باشد؛ خود CASE جلوی ورود دادهٔ نامعتبر را نمی‌گیرد. برای محافظت دائمی از داده باید قواعد Database و برنامه را تعریف کنیم.

### CASE و کنترل Division by Zero

برای Expressionهای Scalar ساده معمولاً CASE شرط‌ها را به ترتیب معنایی بررسی می‌کند. اما نباید فرض کرد هر Expression داخلی تحت هر شرایطی فقط پس از WHEN منتخب ارزیابی می‌شود؛ بعضی Expressionها، خصوصاً توابع تجمعی در WHEN، ممکن است پیش از ارزیابی CASE محاسبه شوند. به همین دلیل کنترل خطا را در خود محاسبه اعمال می‌کنیم.

```sql
SELECT v.Numerator, v.Denominator,
       CASE WHEN v.Denominator = 0 THEN NULL
            ELSE v.Numerator * 1.0 / NULLIF(v.Denominator, 0)
       END AS SafeRatio
FROM (VALUES (10,2),(5,0),(10,NULL)) AS v(Numerator, Denominator);
```

نتیجهٔ سطرها به ترتیب 5، NULL و NULL است. NULLIF صفر را به NULL تبدیل می‌کند و در محاسبه مانع تقسیم بر صفر می‌شود. هنگامی که CASE روی Aggregate قرار می‌گیرد، این نکته مهم‌تر است. مثلاً `MAX(1 / Value)` اگر یک Value صفر داشته باشد، حتی با شرط پیشین CASE ممکن است خطا دهد. راه بهتر محافظت از خود Expression یا تعریف دادهٔ معتبر است.

SQL Server حداکثر 10 سطح تو در توی CASE را پشتیبانی می‌کند. تعداد زیاد شاخهٔ WHEN به تنهایی معنای ده سطح Nest ندارد؛ تو در تو کردن CASE داخل CASE سطح Nesting ایجاد می‌کند. برای نگاشت‌های بسیار پیچیده یا پویا، مدل‌سازی جدول مرجع و تجزیهٔ Query به بخش‌های معنادار اغلب خواناتر است.

---

## ۶. تبدیل Simple CASE به Searched CASE (تمرین کلاسی)

در دادهٔ Employees، ستون TitleofCourtesy عنوان احترام مانند `Mr.`، `Ms.` و `Mrs.` را نگه می‌دارد و ممکن است NULL باشد. تمرین، تبدیل Simple CASE به Searched CASE با ترکیب دو مقدار در IN است. عنوان احترام دادهٔ قطعی هویت یا جنسیت افراد محسوب نمی‌شود؛ در این مثال فقط یک برچسب قراردادی آموزشی از روی فیلد عنوان موجود تولید می‌کنیم.

### فرم Simple

```sql
SELECT EmployeeID, FirstName, TitleofCourtesy,
       CASE TitleofCourtesy
           WHEN 'Ms.' THEN 'Female'
           WHEN 'Mrs.' THEN 'Female'
           WHEN 'Mr.' THEN 'Male'
           ELSE 'Unknown'
       END AS CourtesyGenderLabel
FROM dbo.Employees
ORDER BY EmployeeID;
```

### فرم Searched

```sql
SELECT EmployeeID, FirstName, TitleofCourtesy,
       CASE
           WHEN TitleofCourtesy IN ('Mrs.', 'Ms.') THEN 'Female'
           WHEN TitleofCourtesy = 'Mr.' THEN 'Male'
           ELSE 'Unknown'
       END AS CourtesyGenderLabel
FROM dbo.Employees
ORDER BY EmployeeID;
```

در هر دو Query برچسب خروجی برای عنوان‌ها یکسان است. فرم دوم دو شرط برابر را در IN ترکیب می‌کند. در صورت TitleofCourtesy=NULL، شرط IN و شرط `= 'Mr.'` UNKNOWN بوده و شاخه ELSE اجرا می‌شود.

| EmployeeID | TitleofCourtesy | برچسب قراردادی خروجی |
|---:|---|---|
| 1 | Ms. | Female |
| 2 | Mr. | Male |
| 3 | Ms. | Female |
| 4 | Mrs. | Female |
| 5 | Mr. | Male |
| 6 | Mr. | Male |
| 7 | NULL | Unknown |
| 8 | Ms. | Female |
| 9 | Mr. | Male |

در دادهٔ آموزشی 4 رکورد در هر برچسب اول و دوم و یک رکورد Unknown وجود دارد. این یک گزارش دربارهٔ TitleofCourtesy است؛ در سیستم واقعی اگر نیاز قانونی یا تجاری به اطلاعات خوداظهاری وجود دارد، باید ویژگی مناسب با سیاست دادهٔ معتبر تعریف شود و از استنباط آن از عنوان یا نام افراد خودداری کرد.

### مقایسهٔ تصمیم بین دو فرم

Simple CASE برای نگاشت یک ستون به چند مقدار ثابت مناسب است. Searched CASE انعطاف بیشتر دارد و می‌تواند شرط‌های چندستونی، NULL، بازه‌ها و منطقی را در یک Expression استفاده کند. مثال زیر را در Simple CASE به شکل مستقیم نمی‌توان بیان کرد:

```sql
SELECT ProductID, UnitPrice, Discontinued,
       CASE
           WHEN Discontinued = 1 THEN N'توقف فروش'
           WHEN UnitPrice >= 50 AND Discontinued = 0 THEN N'فعال گران'
           ELSE N'سایر'
       END AS ProductStatus
FROM dbo.Products;
```

در اینجا هم وضعیت فروش و هم قیمت در تصمیم دخیل هستند. ترتیب WHEN هم اهمیت دارد، زیرا محصول متوقف‌شده حتی با قیمت بالا در گروه توقف فروش قرار می‌گیرد.

---

## ۷. CASE بدون ELSE و رفتار آن در مقابل NULL

ELSE اختیاری است. اگر هیچ شرطی TRUE نباشد و ELSE تعریف نشده باشد، SQL Server مقدار NULL برمی‌گرداند. در اسکریپت اول می‌خواهیم شهر تهران را سرمایه یا پایتخت برچسب‌گذاری کنیم.

```sql
SELECT City,
       CASE City
           WHEN N'تهران' THEN N'پایتخت'
       END AS [نوع شهر]
FROM dbo.Customers;
```

در دادهٔ نمونه، 14 مشتری City=تهران دارند و در خروجی برچسب پایتخت دریافت می‌کنند؛ بقیه 77 مشتری NULL می‌گیرند. Alias فارسی را با براکت تعریف کردیم تا نام حاوی فاصله یک Identifier محسوب شود. اگر برای سایر شهرها برچسب لازم باشد، ELSE اضافه می‌کنیم.

```sql
SELECT CustomerID, City,
       CASE City
           WHEN N'تهران' THEN N'پایتخت'
           ELSE N'سایر شهرها'
       END AS CityType
FROM dbo.Customers;
```

در ساختار نمونه City معلوم است. اگر در یک جدول دیگر City nullable باشد، فرم Simple بدون شرط جداگانه ممکن است NULL را نیز به گروه سایر شهرها بفرستد. برای جدا کردن آن:

```sql
SELECT v.City,
       CASE
           WHEN v.City IS NULL THEN N'شهر نامشخص'
           WHEN v.City = N'تهران' THEN N'پایتخت'
           ELSE N'سایر شهرها'
       END AS CityType
FROM (VALUES (N'تهران'), (N'مشهد'), (CAST(NULL AS nvarchar(20)))) AS v(City);
```

### چرا WHEN NULL در Simple CASE به نتیجهٔ مورد انتظار نمی‌رسد؟

```sql
SELECT CASE CAST(NULL AS int)
           WHEN NULL THEN N'نامشخص'
           ELSE N'شاخه دیگر'
       END AS ComparisonResult;
```

Simple CASE برای WHEN NULL نیز از برابری معنایی `NULL = NULL` استفاده می‌کند که در SQL استاندارد UNKNOWN است. نتیجه شاخه دیگر خواهد بود. برای تشخیص NULL باید Searched CASE و IS NULL بنویسیم.

```sql
DECLARE @Value int = NULL;
SELECT CASE WHEN @Value IS NULL THEN N'نامشخص'
            WHEN @Value = 0 THEN N'صفر'
            ELSE N'مقدار معلوم' END AS ComparisonResult;
```

نتیجه نامشخص است. این مثال مستقیم به منطق 3VL درس ششم متصل می‌شود.

---

## ۸. نقش نوع داده در CASE؛ خطاهای متداول

همهٔ THENها و ELSE برای یک Expression خروجی مشارکت می‌کنند. SQL Server نوع نتیجه را طبق قواعد Data Type Precedence از انواع شاخه‌ها تعیین می‌کند. اگر ورودی‌ها انواع ناسازگار داشته باشند، موتور ممکن است نیاز به تبدیل ضمنی پیدا کند و در شاخهٔ منتخب با خطا مواجه شود.

```sql
DECLARE @Flag bit = 0;
-- Intentional conversion error if executed:
-- SELECT CASE WHEN @Flag = 1 THEN 100 ELSE N'نامشخص' END AS Result;
```

عدد int اولویت بالاتری نسبت به nvarchar دارد؛ وقتی شاخهٔ متنی انتخاب شود، تبدیل «نامشخص» به int ممکن نیست. برای گزارش متنی همهٔ شاخه‌ها را در نوع سازگار تعریف می‌کنیم.

```sql
DECLARE @Flag bit = 0;
SELECT CASE WHEN @Flag = 1 THEN CONVERT(nvarchar(30), 100)
            ELSE N'نامشخص' END AS DisplayValue;
```

اگر هدف محاسبهٔ عددی است، از نوع عددی ثابت و NULL یا مقدار عددی معتبر استفاده می‌کنیم.

```sql
SELECT CASE WHEN 1 = 1 THEN CAST(25.50 AS decimal(10,2))
            ELSE CAST(NULL AS decimal(10,2)) END AS Amount;
```

برای CASE نمی‌توان همهٔ THEN/ELSEها را صرفاً literal NULL بدون نوع نوشت، چون موتور باید نوع نتیجه تعیین کند و ممکن است خطای 8133 بدهد. حداقل یک Expression از نوع مشخص یا مقدار غیر literal NULL لازم است.

### CASE در SELECT، WHERE، UPDATE و ORDER BY

در SELECT ستون محاسبه‌شده می‌سازد، در ORDER BY می‌تواند رتبهٔ شرطی تولید کند و در UPDATE مقدار جدید را با توجه به شرایط انتخاب می‌کند. در WHERE می‌توان مقدار حاصل از CASE را مقایسه کرد، ولی خیلی وقت‌ها Predicate مستقیم خواناتر و برای انتخاب Index مناسب‌تر است. مثال:

```sql
SELECT ProductID, ProductName
FROM dbo.Products
WHERE CASE WHEN UnitPrice >= 50 THEN 1 ELSE 0 END = 1;
```

```sql
SELECT ProductID, ProductName
FROM dbo.Products
WHERE UnitPrice >= 50;
```

در دادهٔ نمونه نتیجهٔ مورد انتظار هر دو یکسان است. فرم مستقیم Predicate را روشن‌تر بیان می‌کند و روی ستون اصلی شرط مشخص دارد. از CASE زمانی استفاده می‌کنیم که واقعاً نیاز به محاسبهٔ یک مقدار شرطی داریم.

---

## ۹. CASE و مرتب‌سازی شرطی NULLها (اسکریپت دوم)

در SQL Server، NULL هنگام مرتب‌سازی ASC قبل از سایر مقادیر و در DESC بعد از آن‌ها قرار می‌گیرد. در [جلسهٔ ششم](session-06.md) دیدیم این رفتار از معنای مقایسهٔ `NULL = NULL` با 3VL جداست. این بار با CASE ترتیب را متناسب با نیاز گزارش تنظیم می‌کنیم.

```sql
SELECT CustomerID, Region
FROM dbo.Customers
ORDER BY Region ASC;

SELECT CustomerID, Region
FROM dbo.Customers
ORDER BY Region DESC;
```

در دادهٔ اصلی 59 مشتری دارای Region=NULL هستند. در مرتب‌سازی صعودی آن‌ها ابتدا قرار می‌گیرند و در نزولی به انتهای خروجی منتقل می‌شوند. اما نزولی کردن Region، ترتیب مقادیر **معلوم** را نیز معکوس می‌کند. اگر نیاز UI ترتیب صعودی مقادیر معلوم و NULLها در انتها باشد، DESC ساده پاسخ مناسب نیست.

### ساخت Sort Key با CASE

```sql
SELECT CustomerID, Region,
       CASE WHEN Region IS NULL THEN 1 ELSE 0 END AS NullSortKey
FROM dbo.Customers
ORDER BY NullSortKey ASC, Region ASC, CustomerID ASC;
```

| Region | NullSortKey |
|---|---:|
| جنوب | 0 |
| شمال | 0 |
| غرب | 0 |
| مرکز | 0 |
| NULL | 1 |

موتور ابتدا عدد 0 و سپس عدد 1 را مرتب می‌کند. بنابراین مقادیر معلوم در ابتدای خروجی و رکوردهای NULL در انتها قرار می‌گیرند. سپس داخل گروه 0 طبق Region صعودی مرتب می‌شود. CustomerID معیار نهایی تساویِ سطرهای هم‌Region است.

اگر نیازی به نمایش SortKey در Result Set نباشد، آن را مستقیم در ORDER BY قرار می‌دهیم.

```sql
SELECT CustomerID, Region
FROM dbo.Customers
ORDER BY CASE WHEN Region IS NULL THEN 1 ELSE 0 END,
         Region;
```

در این حالت تنها دو ستون اصلی ظاهر می‌شوند. چون CustomerID هنوز معیار ترتیب نیست، داخل هر Region از جمله گروه NULL، ترتیب قابل پیش‌بینی تضمین نشده است.

### تمرین کامل اسکریپت دوم: Region صعودی، NULL انتها، CustomerID نزولی

```sql
SELECT CustomerID, Region
FROM dbo.Customers
ORDER BY CASE WHEN Region IS NULL THEN 1 ELSE 0 END ASC,
         Region ASC,
         CustomerID DESC;
```

دقیقاً مطابق صورت مسئله، گروه معلوم ابتدا می‌آید، Region در گروه معلوم صعودی است و در صورت برابری Region، CustomerID از بزرگ به کوچک تعیین می‌شود. برای گروه NULL نیز CustomerID نزولی خواهد بود. تعداد کل خروجی 91 سطر است و هیچ سطری حذف نمی‌شود.

بخشی از نتیجهٔ اولیهٔ مورد انتظار در دادهٔ آموزشی (با ترتیب متنی متداول نمونه):

| CustomerID | Region |
|---:|---|
| 67 | جنوب |
| 88 | شمال |
| 82 | شمال |
| 75 | شمال |
| 48 | شمال |
| 35 | شمال |
| 31 | شمال |
| 10 | شمال |
| 65 | غرب |
| 47 | غرب |
| ... | سایر مناطق معلوم |
| 91 | NULL |
| 90 | NULL |
| 87 | NULL |
| ... | NULL |
| 3 | NULL |
| 2 | NULL |
| 1 | NULL |

ترتیب بین نام مناطق معلوم با Collation دیتابیس تعیین می‌شود؛ نمونهٔ بالا بر اساس ترتیب مورد انتظار درس نمایش داده شده است. نتیجهٔ رتبه‌بندی NullSortKey و ترتیب شناسهٔ هر Region در هر Collation سازگار با برابری همان مقدارها حفظ می‌شود.

### مثال دیگر: اولویت دلخواه کسب‌وکار

گاهی ترتیب حروف الفبا خواستهٔ ما نیست. مثلاً سیستم خدمات می‌خواهد مرکز اول، سپس شمال، بعد غرب و جنوب و در انتها منطقهٔ نامعلوم یا سایر مناطق را نشان دهد.

```sql
SELECT CustomerID, Region, City
FROM dbo.Customers
ORDER BY CASE
             WHEN Region = N'مرکز' THEN 1
             WHEN Region = N'شمال' THEN 2
             WHEN Region = N'غرب' THEN 3
             WHEN Region = N'جنوب' THEN 4
             WHEN Region IS NULL THEN 6
             ELSE 5
         END,
         CustomerID;
```

CASE اعداد رتبه تولید می‌کند. این اعداد در حقیقت دادهٔ ذخیره‌شده نیستند و فقط برای ترتیب استفاده می‌شوند. همین تکنیک برای ترتیب وضعیت‌های سفارش از «در انتظار» تا «ارسال شده»، اولویت تیکت‌ها از بحرانی تا عادی و ترتیب سفارشی مراحل یک Workflow کاربرد دارد.

در سیستم بزرگ، CASE در ORDER BY ممکن است نیازمند Sort و Memory Grant باشد. اگر این الگوی ترتیب هر روز با میلیون‌ها سطر اجرا می‌شود، پس از بررسی نیاز و Plan ممکن است ستون محاسباتی قطعی و Index مناسب یا جدول اولویت مرجع طراحی کنیم. در نمونهٔ 91 سطری هدف فهم صحیح ترتیب است.

---

## ۱۰. Aggregate Function چیست؟

تا امروز در بسیاری از SELECTها، هر سطر ورودی یک سطر خروجی می‌داد. مثلاً نمایش 830 سفارش با OrderID و OrderDate. حال ممکن است مدیر بخواهد فقط «تعداد سفارش‌ها» یا «میانگین مبلغ حمل» را بداند. Aggregate Function روی مجموعه‌ای از مقدارها محاسبه انجام می‌دهد و یک مقدار خلاصه برای آن مجموعه تولید می‌کند.

| نوع محاسبه | نمونهٔ نیاز | تابع |
|---|---|---|
| شمارش سطر | چند سفارش وجود دارد؟ | COUNT(*) |
| جمع | مجموع مبالغ حمل چیست؟ | SUM(Freight) |
| میانگین | میانگین هزینهٔ حمل چقدر است؟ | AVG(Freight) |
| کمینه | اولین تاریخ سفارش چه زمانی است؟ | MIN(OrderDate) |
| بیشینه | آخرین تاریخ سفارش چه زمانی است؟ | MAX(OrderDate) |

در مقیاس کلی، اگر GROUP BY نداشته باشیم، مجموعهٔ همهٔ سطرهای واجد شرایط یک گروه ضمنی است. بنابراین چند Aggregate در یک SELECT می‌توانند یک سطر خلاصه با چند ستون تولید کنند. اگر GROUP BY داشته باشیم، به ازای هر گروه یک سطر خلاصه خواهیم داشت.

### Scalar Function در برابر Aggregate Function

```sql
SELECT YEAR(OrderDate) AS OrderYear FROM dbo.Orders;

SELECT MIN(OrderDate) AS FirstOrderDate FROM dbo.Orders;
```

در Query اول YEAR برای هر سطر یک مقدار می‌سازد و 830 سطر برمی‌گرداند. در Query دوم MIN بین مجموعهٔ تاریخ‌ها مقایسه انجام می‌دهد و بدون GROUP BY تنها یک سطر برمی‌گرداند. YEAR در SELECT یک تابع Scalar است؛ MIN یک تابع Aggregate.

CASE نیز یک Scalar Expression است. در ترکیب `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` ابتدا CASE برای هر سطر مقدار می‌سازد و SUM آن مقدارها را در گروه جمع می‌کند. این ترکیب را Conditional Aggregation می‌نامیم و در ادامه تمرین خواهیم کرد.

### چرا تجمیع لازم است؟

یک سیستم فروش ممکن است در روز میلیون‌ها Transaction ذخیره کند. مدیر لزوماً نیاز ندارد همهٔ سطرها را در برنامه دانلود کند تا تعداد سفارش و مجموع مبلغ را محاسبه کند. SQL Server می‌تواند در Database محاسبهٔ مجموعه‌ای را انجام داده و فقط یک سطر خلاصه یا چند گروه لازم را بازگرداند. این روش هم معنای خروجی را روشن می‌کند و هم معمولاً حجم انتقال را کاهش می‌دهد. کارایی محاسبهٔ Aggregate به داده، Index، نوع‌ها، تعداد گروه‌ها و Plan وابسته است.

---

## ۱۱. آزمایش پایهٔ COUNT، SUM، MAX، MIN و AVG (اسکریپت سوم)

اسکریپت سوم یک جدول ساده با نام GroupTable و ستون Score int می‌سازد. در نسخهٔ آموزشی از یک جدول موقت محلی استفاده می‌کنیم تا بتوانیم آزمایش را مستقل از داده‌های کسب‌وکار اجرا کنیم.

```sql
DROP TABLE IF EXISTS #GroupTable07;
GO
CREATE TABLE #GroupTable07
(
    Score int NULL
);
GO
INSERT INTO #GroupTable07 (Score) VALUES (2),(3),(4),(10);
SELECT Score FROM #GroupTable07;
```

دادهٔ اولیه چهار مقدار 2، 3، 4 و 10 دارد. جمع دستی 19، کمینه 2، بیشینه 10 و میانگین 19/4=4.75 است. Query کامل:

```sql
SELECT COUNT(Score) AS Num,
       SUM(Score) AS Total,
       MAX(Score) AS MaxVal,
       MIN(Score) AS MinVal,
       AVG(Score * 1.0) AS Avrg
FROM #GroupTable07;
```

| Num | Total | MaxVal | MinVal | Avrg |
|---:|---:|---:|---:|---:|
| 4 | 19 | 10 | 2 | 4.75 |

در SSMS ممکن است Avrg با رقم‌های صفر انتهایی مانند 4.750000 نمایش داده شود. هر Function روی همان مجموعهٔ سطرها کار می‌کند. Query یک سطر خروجی و پنج ستون خلاصه دارد.

### چرا در AVG از `Score * 1.0` استفاده شده است؟

در SQL Server نتیجهٔ AVG روی int به طور معمول int است. برای این چهار مقدار، AVG(Score) می‌تواند 4 برگرداند و بخش کسری حذف شود. ضرب در literal اعشاری 1.0 نوع Expression را به Decimal تبدیل می‌کند، بدون اینکه مقدار ریاضی هر Score عوض شود.

```sql
SELECT AVG(Score) AS IntAverage,
       AVG(Score * 1.0) AS DecimalAverage,
       AVG(CAST(Score AS decimal(10,2))) AS ExplicitAverage,
       CAST(AVG(Score) AS decimal(10,2)) AS ConvertedTooLate
FROM #GroupTable07;
```

| Expression | مقدار عددی |
|---|---:|
| AVG(Score) | 4 |
| AVG(Score * 1.0) | 4.75 |
| AVG(CAST(Score AS decimal(10,2))) | 4.75 |
| CAST(AVG(Score) AS decimal(10,2)) | 4.00 |

در مورد آخر ابتدا AVG روی int حساب شده و سپس همان نتیجهٔ 4 به Decimal تبدیل می‌شود. بنابراین تبدیل **بعد از محاسبه** اطلاعات بخش کسری را بازنمی‌گرداند. اگر به نتیجهٔ دقیق نیاز داریم نوع Expression داخل Aggregate را پیش از محاسبه تعیین می‌کنیم.

## ۱۲. افزودن NULL و رفتار Aggregate Functionها

حالا مقدار پنجم را به صورت NULL درج می‌کنیم.

```sql
INSERT INTO #GroupTable07 (Score) VALUES (NULL);
SELECT Score FROM #GroupTable07;

SELECT COUNT(Score) AS Num,
       COUNT(*) AS AllRows,
       SUM(Score) AS Total,
       MAX(Score) AS MaxVal,
       MIN(Score) AS MinVal,
       AVG(Score * 1.00) AS Avrg
FROM #GroupTable07;
```

| Num | AllRows | Total | MaxVal | MinVal | Avrg |
|---:|---:|---:|---:|---:|---:|
| 4 | 5 | 19 | 10 | 2 | 4.75 |

در دادهٔ جدید پنج سطر داریم ولی چهار مقدار Score معلوم است. Aggregateهای متداول SUM، AVG، MIN، MAX و COUNT(expression) در محاسبه مقدار NULL را کنار می‌گذارند. COUNT(*) هر سطر را صرف نظر از مقدار ستون‌ها شمارش می‌کند. Avg با چهار مقدار معلوم محاسبه می‌شود، پس همان 4.75 باقی می‌ماند. به دلیل ANSI_WARNINGS در برخی محیط‌ها ممکن است SQL Server پیام `Null value is eliminated by an aggregate or other SET operation` نمایش دهد. این Warning لزوماً خطای اجرا نیست؛ نشان می‌دهد مقادیر NULL در مرحلهٔ مربوط نادیده گرفته شده‌اند.

### مقایسهٔ جداگانه COUNT(Score) و COUNT(*)

```sql
SELECT COUNT(Score) AS KnownScores FROM #GroupTable07;
SELECT COUNT(*) AS TotalRows FROM #GroupTable07;
```

پاسخ 4 و 5 است. اگر ستون Score از نوع NOT NULL بود، در مجموعهٔ دارای سطر تفاوتی از نظر تعداد میان این دو وجود نداشت. ولی ستون nullable می‌تواند دادهٔ نامعلوم داشته باشد؛ در گزارش پوشش داده باید از هر دو استفاده کنیم.

```sql
SELECT COUNT(*) AS TotalStudents,
       COUNT(Score) AS StudentsWithGrade,
       COUNT(*) - COUNT(Score) AS StudentsWithoutGrade
FROM #GroupTable07;
```

در این مدل ساده هر سطر یک دانشجو را نمایندگی می‌کند و نتیجه 5، 4 و 1 است. اگر یک دانشجو چند ثبت‌نام داشته باشد، شمارش سطرها تعداد ثبت‌نام را می‌دهد؛ باید متناسب با Grain Query تصمیم بگیریم.

### AVG با جایگزینی NULL به صفر

```sql
SELECT AVG(Score * 1.0) AS AverageKnownScores,
       AVG(ISNULL(Score, 0) * 1.0) AS AverageAssumingZero
FROM #GroupTable07;
```

نتیجهٔ اول 4.75 و دومی 19/5=3.8 است. در اولی دانشجوی فاقد نمره در مخرج میانگین نیست. در دومی مقدار ناموجود را صفر فرض کرده‌ایم و آن دانشجو نیز در شمارش شرکت می‌کند. این دو گزارش معنی متفاوت دارند. اگر نمره هنوز وارد نشده است، صفر فرض کردن آن می‌تواند میانگین گروه را کاهش دهد و نتیجهٔ آموزشی ناعادلانه ایجاد کند. اگر مقررات آزمون غیبت را نمره صفر تعریف کرده، باید آن وضعیت را با دادهٔ مناسب مدل کنیم.

### مجموعهٔ خالی و فقط NULL

```sql
SELECT COUNT(*) AS RowCount, COUNT(Score) AS KnownScoreCount,
       SUM(Score) AS Total, AVG(Score * 1.0) AS AverageScore,
       MIN(Score) AS MinScore, MAX(Score) AS MaxScore
FROM #GroupTable07
WHERE Score > 100;
```

هیچ سطر واجد شرایط نداریم ولی چون Aggregate سراسری بدون GROUP BY است، همچنان یک سطر نتیجه با RowCount=0، KnownScoreCount=0 و بقیه NULL داریم. اگر WHERE Score IS NULL باشد، RowCount=1 و KnownScoreCount=0 و بقیه همچنان NULL خواهند بود. تفاوت «هیچ سطر موفق به فیلتر نشده» و «سطر وجود دارد ولی مقدارها نامعلوم‌اند» با COUNT(*) مشخص می‌شود.

```sql
SELECT ISNULL(SUM(Score), 0) AS TotalForEmptySet
FROM #GroupTable07 WHERE Score > 100;
```

این Expression نتیجهٔ NULL جمع را به صفر تبدیل می‌کند؛ برای گزارش «مجموع ثبت‌ شده» ممکن است مناسب باشد. در گزارش دیگری که عدم وجود داده باید معلوم بماند، مقدار NULL را حفظ می‌کنیم. ISNULL داخل SUM با ISNULL خارج SUM تفاوت معنایی دارد؛ داخل تابع هر مقدار ناموجود را جایگزین می‌کند و خارج تابع فقط نتیجه نهایی NULL را جایگزین می‌کند. برای مجموعهٔ خالی `SUM(ISNULL(Score,0))` همچنان NULL خواهد بود چون اصلاً سطری برای محاسبه وجود ندارد.

```sql
DROP TABLE #GroupTable07;
```

---

## ۱۳. COUNT و شمارش دقیق بر اساس Grain

COUNT به تعداد مشخصی از آیتم‌های ورودی اشاره دارد. سه شکل اصلی آن:

| شکل | معنی |
|---|---|
| COUNT(*) | تعداد سطرهای گروه، با حفظ تکرار و سطرهای دارای NULL |
| COUNT(Column) | تعداد مقدارهای غیر NULL Expression |
| COUNT(DISTINCT Column) | تعداد مقدارهای یکتای غیر NULL |

```sql
SELECT COUNT(*) AS OrdersCount,
       COUNT(CustomerID) AS OrdersWithKnownCustomer,
       COUNT(DISTINCT CustomerID) AS CustomersWithOrders
FROM dbo.Orders;
```

| OrdersCount | OrdersWithKnownCustomer | CustomersWithOrders |
|---:|---:|---:|
| 830 | 830 | 89 |

در ساختار Orders، CustomerID اجازهٔ NULL دارد اما در فایل دادهٔ اولیه همهٔ سفارش‌ها مقدار معلوم دارند. Customers دارای 91 رکورد است، در حالی که فقط 89 مشتری در Orders ظاهر شده‌اند. دو مشتری 22 و 57 سفارشی در دادهٔ نمونه ندارند. بنابراین `COUNT(DISTINCT CustomerID)` در Orders تعداد کل مشتریان ثبت‌شده در سیستم نیست؛ تعداد مشتریان ظاهرشده در مجموعهٔ سفارش‌هاست.

### COUNT(1) در برابر COUNT(*)

```sql
SELECT COUNT(1) AS A, COUNT(*) AS B FROM dbo.Orders;
```

هر دو تعداد سطرها را می‌دهند؛ 1 برای هر سطر مقدار غیر NULL است. در SQL Server Optimizer معمولاً این شکل‌ها را به شمارش مشابه تبدیل می‌کند. COUNT(*) خواناترین بیان «تعداد سطرهای موجود» است. این شکل به معنی ارسال تمام ستون‌های جدول به برنامه نیست. برای شمارش مقدار معلوم یک ستون معین، COUNT(Column) انتخاب درست است.

### COUNT و COUNT_BIG

COUNT نوع int برمی‌گرداند. برای گروه‌های بسیار بزرگ که شمار سطر احتمال عبور از 2,147,483,647 را دارد، از COUNT_BIG با نتیجه bigint استفاده می‌کنیم. در شرایط معمول با ANSI_WARNINGS/ARITHABORT فعال، سرریز COUNT باعث خطا می‌شود. تبدیل COUNT به bigint بعد از محاسبه راه حل مطمئن نیست؛ خود Aggregate باید از ابتدا COUNT_BIG باشد.

```sql
SELECT COUNT_BIG(*) AS TotalOrders FROM dbo.Orders;
```

تعداد در دادهٔ نمونه همچنان 830 است ولی نوع نتیجه bigint است.

---

## ۱۴. SUM، AVG، MIN و MAX در سناریوهای واقعی

### SUM: جمع مقادیر معلوم

```sql
SELECT SUM(Freight) AS TotalFreight
FROM dbo.Orders;
```

در دادهٔ اولیه مجموع هزینه‌های حمل برابر 64942.69 است. Freight از نوع money و مربوط به حمل هر سفارش است. این مقدار، مجموع درآمد کالاهای فروشگاه نیست. برای مجموع مبلغ خالص اقلام باید در OrderDetails از Qty، UnitPrice و Discount استفاده کنیم.

```sql
SELECT SUM(Qty * UnitPrice * (1 - Discount)) AS ItemsNetAmount
FROM dbo.OrderDetails;
```

در این مثال هر قلم یک سطر است و Qty در مبلغ قلم نقش دارد. جمع UnitPrice به تنهایی مجموع مبلغ فروش نمی‌دهد، زیرا تعداد کالاها و نرخ تخفیف را لحاظ نکرده است. در سیستم مالی، نوع دقیق و سیاست گرد کردن باید با تعریف گزارش سازگار باشد.

### AVG و میانگین وزنی

```sql
SELECT AVG(Freight) AS AverageFreight
FROM dbo.Orders;
```

AVG مجموع مبالغ حمل معلوم را بر شمار همان مقدارهای معلوم تقسیم می‌کند. در ساختار Orders، Freight در دادهٔ نمونه اجباری است، بنابراین میانگین روی 830 سفارش محاسبه می‌شود. اگر بخواهیم از اقلام فروش، میانگین قیمت واحد خریداری‌شده را محاسبه کنیم، رویکرد به تعریف کسب‌وکار بستگی دارد.

- `AVG(UnitPrice)` به هر **قلم سفارش** وزن یکسان می‌دهد.
- اگر می‌خواهیم میانگین قیمت به ازای **هر واحد کالا** باشد، باید به تعداد Qty وزن بدهیم.

```sql
SELECT SUM(CAST(UnitPrice AS decimal(19,4)) * Qty) /
       NULLIF(SUM(CAST(Qty AS bigint)), 0) AS WeightedUnitPrice
FROM dbo.OrderDetails;
```

تقسیم بر مجموع Qty باعث می‌شود قلم 100 عددی بیش از قلم 1 عددی در میانگین اثر داشته باشد. اگر قیمت بعضی اقلام NULL باشد، لازم است Qty متناظر با آن اقلام را هم از مخرج حذف کنیم، مگر اینکه سیاست دیگری تعریف شده باشد. در دیتابیس نمونه UnitPrice و Qty اجباری‌اند. این اختلاف بین میانگین ساده و وزنی در قیمت‌گذاری، تحصیل و ارزیابی عملکرد اهمیت دارد.

مثال کوچک: دو قلم قیمت 10 و 20 داریم. تعداد قلم اول 1 و قلم دوم 9 است. میانگین ساده 15 ولی میانگین وزنی `(10*1 + 20*9)/10 = 19` است. هر دو درست‌اند، اما به دو سؤال متفاوت پاسخ می‌دهند.

### MIN و MAX برای عدد، تاریخ و متن

```sql
SELECT MIN(OrderDate) AS OldestOrder,
       MAX(OrderDate) AS NewestOrder,
       MIN(Freight) AS MinFreight,
       MAX(Freight) AS MaxFreight
FROM dbo.Orders;
```

MIN و MAX می‌توانند روی انواع قابل مقایسه مانند عدد، تاریخ و رشته کار کنند. در دادهٔ آغازین اولین تاریخ سفارش 2014-07-04 و آخرین تاریخ سفارش 2016-05-06 است. روی رشته، کمینه و بیشینه بر اساس قواعد Collation معنا می‌گیرند. روی datetime بخش زمان هم در مقایسه شرکت دارد.

### MAX(OrderDate) و MAX(OrderID) الزاماً از یک سطر نیستند

```sql
SELECT CustomerID,
       MAX(OrderDate) AS LatestOrderDate,
       MAX(OrderID) AS MaxOrderID
FROM dbo.Orders
GROUP BY CustomerID;
```

هر Aggregate مستقل از دیگری محاسبه می‌شود. اگر تاریخ سفارش‌ها اصلاح شوند یا IDها از منبع دیگری منتقل شوند، بزرگ‌ترین OrderID لزوماً متعلق به آخرین OrderDate نیست. اگر نیاز داریم **تمام ستون‌های آخرین سفارش واقعی** یک مشتری را دریافت کنیم، باید یک سطر را با ترتیب دقیق انتخاب کنیم، مثلاً در یک مشتری با TOP (1) و OrderDate DESC / OrderID DESC یا برای همه مشتریان از Window Functionها استفاده کنیم. Aggregate فقط مقدار تاریخ را خلاصه می‌کند؛ ارتباط همهٔ ستون‌های یک سطر را حفظ نمی‌کند.

### DISTINCT داخل Aggregate

`COUNT(DISTINCT ...)` مقدارهای متمایز را می‌شمارد. `SUM(DISTINCT ...)` نیز هر مقدار یکتا را فقط یک بار جمع می‌کند. تفاوت اهمیت زیادی دارد. فرض کن دو سفارش متفاوت مبلغ حمل 100 دارند. جمع واقعی 200 است، ولی SUM(DISTINCT Freight) برابر 100 می‌شود. DISTINCT داخل SUM راه حل عمومی تکرار ناخواستهٔ سطرهای نتیجه JOIN نیست. باید Grain و رابطهٔ سفارش و اقلام را بررسی کنیم.

---

## ۱۵. نوع دادهٔ خروجی Aggregate و جلوگیری از Overflow

نتیجهٔ Aggregate به نوع ورودی و Function بستگی دارد. جدول زیر نوع‌های رایج SQL Server را به شکل خلاصه نشان می‌دهد.

| نوع ورودی | SUM | AVG |
|---|---|---|
| tinyint / smallint / int | int | int |
| bigint | bigint | bigint |
| decimal(p,s) / numeric | decimal(38,s) | decimal(38,max(s,6)) |
| money / smallmoney | money | money |
| float / real | float | float |

MIN و MAX معمولاً نوع Expression ورودی را حفظ می‌کنند. COUNT نوع int و COUNT_BIG نوع bigint دارد. SUM و AVG مستقیم روی نوع bit مجاز نیستند؛ برای محاسبه روی 0/1 می‌توان CAST مناسب انجام داد. [SUM در T-SQL](https://learn.microsoft.com/en-us/sql/t-sql/functions/sum-transact-sql)، [AVG در T-SQL](https://learn.microsoft.com/en-us/sql/t-sql/functions/avg-transact-sql)

### نمونهٔ سرریز SUM روی int

اگر یک جدول دو مقدار 2 میلیارد int داشته باشد، هر مقدار جداگانه در int قابل ذخیره است، ولی جمع آن‌ها برابر 4 میلیارد و خارج از ظرفیت int خواهد بود.

```sql
-- Intentional arithmetic overflow:
-- SELECT SUM(v.N) FROM (VALUES (2000000000),(2000000000)) AS v(N);

SELECT SUM(CONVERT(bigint, v.N)) AS SafeTotal
FROM (VALUES (2000000000),(2000000000)) AS v(N);
```

نتیجهٔ دوم 4000000000 است. مثل تقسیم درس پنجم، تبدیل بعد از SUM ممکن است دیر باشد؛ باید پیش از تجمیع Expression را به نوع مناسب تبدیل کنیم. AVG نیز می‌تواند در محاسبات میانی سرریز داشته باشد، حتی اگر عدد میانگین نهایی ظاهراً کوچک باشد. برای داده‌های عددی بزرگ، ظرفیت کامل محاسبه و نوع نتیجه را در نظر بگیر.

### Other aggregates در سطح آشنایی

SQL Server Functionهای دیگری مانند STDEV، STDEVP، VAR، VARP و CHECKSUM_AGG دارد که برای تحلیل آماری یا کاربردهای خاص مفید هستند. برخی توابع مانند STRING_AGG برای ترکیب رشته‌ها در نسخه‌های جدیدتر SQL Server در دسترس‌اند. این جلسه روی COUNT، SUM، AVG، MIN و MAX تمرکز دارد؛ Window Functionها و توابع تحلیلی در جلسات بعدی توسعه خواهند یافت.

---

## ۱۶. GROUP BY، تبدیل دادهٔ جزئی به گزارش گروهی

بدون GROUP BY، توابع تجمعی روی کل سطرهای واجد شرایط یک گروه ضمنی تشکیل می‌دهند. اما اگر مدیر فروش بخواهد تعداد سفارش‌های **هر مشتری** را بداند، به گروه جداگانه برای هر CustomerID نیاز داریم.

تصور کن دادهٔ کوچک زیر داریم.

| OrderID | CustomerID | Freight |
|---:|---:|---:|
| 101 | 1 | 20 |
| 102 | 2 | 10 |
| 103 | 1 | 30 |
| 104 | 2 | 5 |
| 105 | 3 | 50 |

گروه‌ها به‌طور منطقی شکل زیر دارند.

```text
CustomerID = 1 : [Order 101, Order 103] -> Count = 2, Sum = 50
CustomerID = 2 : [Order 102, Order 104] -> Count = 2, Sum = 15
CustomerID = 3 : [Order 105]            -> Count = 1, Sum = 50
```

```sql
SELECT v.CustomerID, COUNT(v.OrderID) AS OrderCount,
       SUM(v.Freight) AS TotalFreight
FROM (VALUES (101,1,20), (102,2,10), (103,1,30), (104,2,5), (105,3,50))
     AS v(OrderID, CustomerID, Freight)
GROUP BY v.CustomerID
ORDER BY v.CustomerID;
```

| CustomerID | OrderCount | TotalFreight |
|---:|---:|---:|
| 1 | 2 | 50 |
| 2 | 2 | 15 |
| 3 | 1 | 50 |

پس از GROUP BY، Grain خروجی یک مشتری است. هر گروه یک یا چند رکورد دارد. ستون CustomerID به عنوان **Grouping Column** کلید گروه را تعیین می‌کند و OrderID/Freight ورودی Functionهای Aggregate هستند. به عبارت دیگر «ستون‌های گروه‌بندی» مشخص می‌کنند هر سطر خروجی متعلق به چه گروهی است، و «عبارت‌های تجمعی» ارزش‌های محاسبه‌شده برای آن گروه را مشخص می‌کنند.

### شکل کلی دستور

```text
SELECT grouping_expression_1, grouping_expression_2,
       aggregate_function(expression) AS ResultName
FROM table_source
WHERE row_filter
GROUP BY grouping_expression_1, grouping_expression_2
HAVING group_filter
ORDER BY sort_expression
```

WHERE، HAVING و ORDER BY بسته به مسئله اختیاری هستند. GROUP BY را وقتی می‌نویسیم که بخواهیم دسته‌های معین معرفی کنیم. برای یک خلاصهٔ سراسری می‌توانیم آن را حذف کنیم. ترتیب SELECT list لازم نیست مانند ترتیب GROUP BY باشد. Output order تنها با ORDER BY مشخص می‌شود؛ دلیل وجود GROUP BY گروه‌بندی منطقی است و موتور ممکن است از Sort یا Hash یا ترتیب از قبل موجود استفاده کند.

---

## ۱۷. گروه‌بندی تک‌سطحی سفارش‌ها بر اساس CustomerID

در اسکریپت چهارم ابتدا دادهٔ مشتری و سفارش را بدون گروه‌بندی می‌خوانیم.

```sql
SELECT CustomerID, OrderID
FROM dbo.Orders
ORDER BY CustomerID, OrderID;
```

830 سطر داریم. اگر مشتری 71 تعداد 31 سفارش داشته باشد، شناسهٔ مشتری 71 در خروجی 31 بار ظاهر می‌شود. حال گروه‌بندی بر اساس CustomerID و شمارش سفارش‌ها:

```sql
SELECT CustomerID, COUNT(OrderID) AS Num
FROM dbo.Orders
GROUP BY CustomerID
ORDER BY CustomerID;
```

در دادهٔ اولیه، 89 گروه مشتری که حداقل یک سفارش دارند تشکیل می‌شود. OrderID در Orders اجباری است، بنابراین COUNT(OrderID) در این Query معادل COUNT(*) است. در جدول Customers تعداد 91 مشتری داریم، ولی مشتریان بدون سفارش در FROM dbo.Orders اصلاً سطری ندارند و گروهی برای آن‌ها ساخته نمی‌شود.

| CustomerID | Num | توضیح |
|---:|---:|---|
| 1 | 6 | شش سفارش در Orders |
| 71 | 31 | سی‌ویک سفارش در Orders |
| 85 | 5 | پنج سفارش در Orders |
| 22 و 57 | گروهی در نتیجه ندارند | در دادهٔ اولیه سفارشی ثبت نشده |

می‌توان تعداد واقعی گروه‌ها و شمار اولیهٔ سفارش‌ها را به صورت جداگانه کنترل کرد.

```sql
SELECT COUNT(*) AS OrderRows,
       COUNT(DISTINCT CustomerID) AS KnownCustomersInOrders
FROM dbo.Orders;

SELECT COUNT(*) AS CustomerGroups,
       SUM(Num) AS SumOfGroupCounts
FROM
(
    SELECT CustomerID, COUNT(OrderID) AS Num
    FROM dbo.Orders
    GROUP BY CustomerID
) AS groupedOrders;
```

در دادهٔ نمونه CustomerID نامعلوم در Orders وجود ندارد. بنابراین خروجی KnownCustomersInOrders و CustomerGroups هر دو 89 و SumOfGroupCounts برابر 830 است. اگر بعدها CustomerID NULL به Orders اضافه شود، GROUP BY یک گروه NULL نیز تشکیل می‌دهد اما COUNT(DISTINCT CustomerID) آن را نمی‌شمارد. این تفاوت را هنگام کنترل ابعاد گزارش در نظر می‌گیریم.

### چند Aggregate روی یک گروه

مدیر فروش می‌خواهد تعداد، آخرین و اولین سفارش هر مشتری را ببیند.

```sql
SELECT CustomerID,
       COUNT(OrderID) AS Num,
       MAX(OrderDate) AS NewOrder,
       MIN(OrderDate) AS OldestOrder
FROM dbo.Orders
GROUP BY CustomerID
ORDER BY CustomerID;
```

| CustomerID | Num | NewOrder | OldestOrder |
|---:|---:|---|---|
| 1 | 6 | 2016-04-09 | 2015-08-25 |
| 71 | 31 | 2016-05-01 | 2014-10-08 |
| 85 | 5 | 2015-11-12 | 2014-07-04 |

سه تابع تجمعی مستقل‌اند ولی هر سه روی سطرهای همان گروه مشتری اجرا می‌شوند. اگر مجموع Freight نیز خواسته شود می‌توانیم `SUM(Freight) AS TotalFreight` را اضافه کنیم؛ مشتری 71 در دادهٔ اولیه مجموع حمل 6683.70 دارد.

### وضعیت مشتریان بدون سفارش

اگر سؤال «تعداد سفارش **تمام 91 مشتری**، حتی کسانی که سفارشی ندارند» باشد، منبع Orders به تنهایی کافی نیست. به طور مقدماتی می‌توان از Customers و LEFT JOIN استفاده کرد؛ جزئیات JOIN در جلسات بعدی می‌آید.

```sql
SELECT c.CustomerID, COUNT(o.OrderID) AS OrderCount
FROM dbo.Customers AS c
LEFT JOIN dbo.Orders AS o ON o.CustomerID = c.CustomerID
GROUP BY c.CustomerID
ORDER BY c.CustomerID;
```

برای مشتری 22 و 57 که سفارش ندارند، LEFT JOIN یک سطر حفظ‌شده با o.OrderID=NULL تولید می‌کند. COUNT(o.OrderID) این مقدار ناموجود را نادیده می‌گیرد و صفر می‌دهد. اگر COUNT(*) بنویسیم، سطر حفظ‌شده را نیز می‌شمارد و ممکن است نتیجه 1 شود. این مثال به خوبی نشان می‌دهد انتخاب Aggregate باید با شکل ورودی بعد از JOIN هماهنگ باشد.

---

## ۱۸. GROUP BY چندستونی: شهر و استان مشتریان

فرض کن گزارشی می‌خواهیم که از هر استان و شهر چند مشتری ثبت شده است. در این صورت یک CustomerID یا Region به تنهایی کلید مناسب نیست. ترکیب State و City کلید گروه محسوب می‌شود.

```sql
SELECT State, City, COUNT(CustomerID) AS Num
FROM dbo.Customers
GROUP BY State, City
ORDER BY State, City;
```

گروه‌بندی بر اساس **ترکیب همزمان** State و City انجام می‌شود. به عنوان مثال اگر شهری با نام یکسان در دو استان داشته باشیم، دو گروه جدا تشکیل می‌شود. مشتریان City=تهران که State=NULL دارند نیز گروه متفاوتی از City=تهران و State=تهران خواهند داشت.

بخشی از خروجی مورد انتظار اولیه:

| State | City | Num |
|---|---|---:|
| تهران | تهران | 13 |
| فارس | شیراز | 6 |
| اصفهان | اصفهان | 6 |
| یزد | یزد | 5 |
| آذربایجان شرقی | تبریز | 4 |
| خراسان رضوی | مشهد | 4 |
| سمنان | سمنان | 4 |
| NULL | تهران | 1 |
| NULL | شیراز | 1 |
| NULL | اصفهان | 1 |

جدول بالا برای نشان دادن چند گروه انتخاب‌شده و بدون ادعای ترتیب خاص Collation نمایش داده شده است. در کل 33 ترکیب متمایز State-City در دادهٔ اصلی داریم. اگر فقط `GROUP BY City` بنویسیم، 28 نام شهر گروه‌بندی می‌شوند؛ برای مثال تهران 14 مشتری و شیراز 7 مشتری خواهد داشت، زیرا رکوردهای فاقد State نیز با دیگر مشتریان دارای همان City در یک گروه قرار می‌گیرند. این اختلاف نشان‌دهندهٔ تفاوت Grain است.

### آیا ترتیب ستون‌های GROUP BY تعداد گروه را تغییر می‌دهد؟

```sql
SELECT State, City, COUNT(*) AS Num
FROM dbo.Customers
GROUP BY City, State
ORDER BY State, City;
```

ترکیب مشخص‌کنندهٔ گروه همان State و City است، بنابراین نتیجهٔ معنایی گروه‌بندی با نسخهٔ قبلی یکی است. ترتیب فهرست GROUP BY ممکن است بر گزینه‌های اجرای فیزیکی اثر داشته باشد، اما ترتیب نمایش تضمین‌شده ایجاد نمی‌کند. برای ترتیب خروجی همچنان ORDER BY تعیین می‌کنیم.

### گروه‌بندی مقادیر NULL

اگر State=NULL و City=تهران برای یک مشتری باشد و State=NULL و City=شیراز برای مشتری دیگری، دو گروه متفاوت داریم؛ چون ترکیب کامل ستون‌ها مقایسه می‌شود. دو NULL در موقعیت State برای هدف گروه‌بندی یک دسته می‌شوند، حتی اگر مقایسهٔ `NULL = NULL` در WHERE نتیجه UNKNOWN بدهد. این رفتار را با درس ششم مرتبط کن: GROUP BY، DISTINCT و قواعد مقایسهٔ Predicate نقش‌های متفاوتی دارند.

---

## ۱۹. گزارش کارمند و سال؛ گروه‌بندی Expression

در Query چهارم، به ازای هر کارمند در هر سال، تعداد سفارش و مجموع Freight می‌خواهیم. EmployeeID یک ستون اصلی و YEAR(OrderDate) یک Expression گروه‌بندی است.

```sql
SELECT EmployeeID,
       YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num,
       SUM(Freight) AS Rate
FROM dbo.Orders
GROUP BY EmployeeID, YEAR(OrderDate)
ORDER BY EmployeeID, OrderYear;
```

- Grouping Expressions: EmployeeID و YEAR(OrderDate).
- Aggregate Expressions: COUNT(OrderID) و SUM(Freight).
- Grain نتیجه: یک کارمند در یک سال ثبت سفارش.
- Rate در متن تمرین نام Alias مجموع هزینهٔ حمل است، نه نرخ تخفیف یا درصد.
- ORDER BY در نسخهٔ آموزشی علاوه بر کارمند، سال را نیز تعیین کرده تا ترتیب داخل هر کارمند مشخص باشد.

در دادهٔ نمونه 9 کارمند و 3 سال وجود دارد و همهٔ ترکیب‌های کارمند و سال حداقل یک سفارش دارند، بنابراین 27 سطر خروجی می‌گیریم. اگر کارمند یا سالی هیچ سفارش نداشت، گروه آن ترکیب ساخته نمی‌شد. محاسبهٔ کامل از رکوردهای دادهٔ اولیه:

| EmployeeID | OrderYear | Num | Rate (Freight sum) |
|---:|---:|---:|---:|
| 1 | 2014 | 26 | 1871.04 |
| 1 | 2015 | 55 | 4584.47 |
| 1 | 2016 | 42 | 2381.13 |
| 2 | 2014 | 16 | 973.18 |
| 2 | 2015 | 41 | 3796.41 |
| 2 | 2016 | 39 | 3926.82 |
| 3 | 2014 | 18 | 880.03 |
| 3 | 2015 | 71 | 6918.34 |
| 3 | 2016 | 38 | 3086.37 |
| 4 | 2014 | 31 | 1968.59 |
| 4 | 2015 | 81 | 6648.60 |
| 4 | 2016 | 44 | 2728.95 |
| 5 | 2014 | 11 | 1365.37 |
| 5 | 2015 | 18 | 1184.75 |
| 5 | 2016 | 13 | 1368.59 |
| 6 | 2014 | 15 | 766.10 |
| 6 | 2015 | 33 | 2114.17 |
| 6 | 2016 | 19 | 900.20 |
| 7 | 2014 | 11 | 664.32 |
| 7 | 2015 | 36 | 3240.66 |
| 7 | 2016 | 25 | 2760.46 |
| 8 | 2014 | 19 | 1258.40 |
| 8 | 2015 | 54 | 2935.28 |
| 8 | 2016 | 31 | 3294.20 |
| 9 | 2014 | 5 | 532.84 |
| 9 | 2015 | 19 | 1046.09 |
| 9 | 2016 | 19 | 1747.33 |

SQL Server ممکن است نوع money را با چهار رقم اعشار نمایش دهد. جدول بالا برای خوانایی با دو رقم اعشار نمایش داده شده است. جمع ستون Num برابر 830 و جمع Rate برابر 64942.69 است. این آزمون یک روش مفید برای اطمینان از اینکه گروه‌بندی، سطرهای منبع را بدون حذف یا دوباره‌شماری خلاصه کرده است.

### چرا GROUP BY OrderYear در همین Query ممکن است خطا دهد؟

OrderYear یک Alias در SELECT است و از نظر ترتیب منطقی GROUP BY پیش از SELECT پردازش می‌شود. بنابراین `GROUP BY EmployeeID, OrderYear` با فرض نبود ستون اصلی OrderYear معتبر نیست. باید Expression را در GROUP BY تکرار کنیم، یا آن را در یک CTE/Derived Table با Scope جداگانه تعریف کنیم.

```sql
WITH AnnualOrders AS
(
    SELECT EmployeeID, YEAR(OrderDate) AS OrderYear, Freight
    FROM dbo.Orders
)
SELECT EmployeeID, OrderYear, COUNT(*) AS Num,
       SUM(Freight) AS Rate
FROM AnnualOrders
GROUP BY EmployeeID, OrderYear
ORDER BY EmployeeID, OrderYear;
```

در Query بیرونی، OrderYear ستون منبع AnnualOrders است و در GROUP BY در دسترس قرار دارد. این تغییر به خوانایی Expressionهای پیچیده کمک می‌کند. CTE به خودی خود تضمین ذخیره شدن نتیجه میانی را ایجاد نمی‌کند؛ Optimizer ممکن است ساختار را ادغام یا بازنویسی کند.

### گروه‌بندی ماهانه و اهمیت سال

اگر فقط `MONTH(OrderDate)` را گروه‌بندی کنیم، همهٔ ژانویه‌ها در سال‌های مختلف در یک گروه می‌افتند. برای گزارش ماهانهٔ تاریخ‌محور باید هر دو سال و ماه یا تاریخ شروع ماه را تعریف کنیم.

```sql
SELECT YEAR(OrderDate) AS OrderYear,
       MONTH(OrderDate) AS OrderMonth,
       COUNT(*) AS OrderCount
FROM dbo.Orders
GROUP BY YEAR(OrderDate), MONTH(OrderDate)
ORDER BY OrderYear, OrderMonth;
```

اگر نیاز «فروش تجمیعی همهٔ ماه‌های ژانویه بدون توجه به سال» باشد، تنها MONTH معنی متفاوت و مناسب دارد. این تصمیم نیز از Grain خروجی شروع می‌شود.

---

## ۲۰. خطای GROUP BY هنگام استفادهٔ نادرست از ستون‌ها

در اسکریپت ورودی نمونهٔ زیر عمداً نامعتبر است.

```sql
-- Intentionally invalid:
-- SELECT EmployeeID, COUNT(OrderID) AS Num, SUM(Freight) AS Rate
-- FROM dbo.Orders
-- GROUP BY YEAR(OrderDate);
```

علت خطا این است که هر گروه در این Query یک سال است، اما در هر سال ممکن است چند EmployeeID متفاوت وجود داشته باشد. SQL Server نمی‌تواند به طور خودکار تصمیم بگیرد کدام EmployeeID را برای سطر خلاصهٔ آن سال انتخاب کند. در نتیجه برای ستون EmployeeID پیام می‌دهد که ستون در تابع Aggregate یا GROUP BY حضور ندارد. این پیام معمولاً با Error 8120 شناخته می‌شود.

### سه راه بر اساس هدف مسئله

**هدف ۱: گزارش فقط به ازای سال**

```sql
SELECT YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num,
       SUM(Freight) AS Rate
FROM dbo.Orders
GROUP BY YEAR(OrderDate)
ORDER BY OrderYear;
```

اکنون سه سطر داریم؛ شمار سفارش‌ها برای 2014 برابر 152، برای 2015 برابر 408 و برای 2016 برابر 270 است.

**هدف ۲: گزارش هر کارمند در هر سال**

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear,
       COUNT(OrderID) AS Num,
       SUM(Freight) AS Rate
FROM dbo.Orders
GROUP BY EmployeeID, YEAR(OrderDate)
ORDER BY EmployeeID, OrderYear;
```

این Query 27 سطر دارد و Grain همان Employee-Year است.

**هدف ۳: خلاصهٔ کل مجموعه بدون گروه‌بندی**

```sql
SELECT COUNT(OrderID) AS Num, SUM(Freight) AS Rate
FROM dbo.Orders;
```

یک سطر با 830 سفارش و 64942.69 مجموع Freight داریم. این مثال آخر عین هدف نمونهٔ جمع‌بندی اسکریپت است.

### چرا افزودن MIN(EmployeeID) به‌تنهایی همیشه راه حل نیست؟

اگر صرفاً برای حذف خطای GROUP BY، عبارت MIN(EmployeeID) را به SELECT اضافه کنیم، اکنون کوچک‌ترین شناسهٔ کارمند هر سال را نشان می‌دهیم. اگر هدف «کارمند با بیشترین سفارش آن سال» بود، MIN(EmployeeID) پاسخ صحیح نیست. باید ابتدا تعداد سفارش به ازای کارمند و سال را حساب کنیم و سپس بیشترین مقدار گروه را طبق قواعد رتبه‌بندی بیابیم. برطرف شدن خطای Syntax یا Binding به معنی درست شدن گزارش کسب‌وکار نیست.

### قاعدهٔ ستون‌های خروجی در Query گروه‌بندی‌شده

هر Expression ستونی غیرتجمعی در SELECT باید از Grouping keyهای معتبر آن Query ساخته شده باشد. برای مثال `SELECT EmployeeID + 1, COUNT(*) ... GROUP BY EmployeeID` معتبر است، زیرا مقدار Expression برای هر گروه از EmployeeID معین تعیین می‌شود. اما در `SELECT EmployeeID, COUNT(*) ... GROUP BY EmployeeID + 1` SQL Server معمولاً نمی‌تواند EmployeeID را به صورت ستون مستقل در SELECT قبول کند، چون Expression تعیین‌کنندهٔ گروه تغییر کرده است. شکل خواناتر این است که Expression دقیق گروه در SELECT نیز دیده شود یا ابتدا کلید محاسبه‌شده را در Table Expression تعریف کنیم.

برای مثال ممکن است در رابطه‌ای، CustomerID یک PK و CustomerName تابع آن باشد. با این حال در SQL Server، اگر بعد از JOIN بخواهیم CustomerName را به عنوان ستون غیر Aggregate نمایش دهیم، باید Query را مطابق قواعد GROUP BY بنویسیم (مثلاً CustomerID و CustomerName هر دو در GROUP BY یا ابتدا گروه‌بندی بر اساس ID و سپس JOIN). نباید انتظار داشت موتور صرفاً بر اساس وابستگی منطقی کسب‌وکار Syntax غیرمجاز را بپذیرد.

---

## ۲۱. WHERE، GROUP BY، HAVING و ORDER BY در کنار هم

در جلسه‌های قبل WHERE و ORDER BY را یاد گرفتیم. GROUP BY بین این دو قرار می‌گیرد و HAVING برای فیلتر گروه‌ها استفاده می‌شود. HAVING در اسکریپت هفتم محور مستقل نیست ولی برای جلوگیری از اشتباه در استفادهٔ GROUP BY، مفاهیم اولیهٔ آن مهم است.

```text
FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> TOP/OFFSET
```

در مدل منطقی WHERE ابتدا سطرهای ورودی را انتخاب می‌کند، GROUP BY گروه‌ها را می‌سازد و HAVING سپس Predicate روی گروه یا Aggregate را می‌سنجد. SELECT نتیجهٔ گروه و Functionها را می‌سازد. ORDER BY ترتیب خروجی را تعیین می‌کند. موتور ممکن است در اجرای فیزیکی از روش دیگری برای حفظ همان نتیجه استفاده کند.

### مثال: کارمندان سال 2015 که بیش از 40 سفارش دارند

```sql
SELECT EmployeeID, COUNT(*) AS OrderCount
FROM dbo.Orders
WHERE OrderDate >= '20150101' AND OrderDate < '20160101'
GROUP BY EmployeeID
HAVING COUNT(*) > 40
ORDER BY OrderCount DESC, EmployeeID ASC;
```

| EmployeeID | OrderCount |
|---:|---:|
| 4 | 81 |
| 3 | 71 |
| 1 | 55 |
| 8 | 54 |
| 2 | 41 |

WHERE فقط سفارش‌های 2015 (در دادهٔ اولیه 408 سطر) را انتخاب می‌کند. GROUP BY آن‌ها را به گروه‌های کارمند تقسیم می‌کند. HAVING فقط گروه‌های بیش از 40 سفارش را باقی می‌گذارد. استفاده از `WHERE COUNT(*) > 40` در همین Scope معتبر نیست، چون شمار گروه هنوز در مرحله WHERE تعریف نشده است.

### تفاوت فیلتر قبل و بعد از گروه‌بندی

اگر نیاز این باشد که «مجموع Freight سفارش‌های با Freight بالاتر از 100 در هر مشتری» با «مجموع Freight هر مشتری اگر مجموعش بالای 100 باشد» متفاوت است:

```sql
-- Only high-freight rows contribute to each sum.
SELECT CustomerID, SUM(Freight) AS TotalFreight
FROM dbo.Orders
WHERE Freight > 100
GROUP BY CustomerID;

-- All orders contribute; the group is filtered by its sum.
SELECT CustomerID, SUM(Freight) AS TotalFreight
FROM dbo.Orders
GROUP BY CustomerID
HAVING SUM(Freight) > 100;
```

در Query اول، هر سفارش با مبلغ 100 یا کمتر قبل از Aggregate حذف می‌شود. Query دوم تمام سفارش‌های مشتری را در مجموع لحاظ کرده و فقط گروه‌های دارای مجموع بالاتر را نمایش می‌دهد. در مثال فرضی با دو سفارش 70 و 80، Query اول هیچ سطری از این مشتری ندارد ولی Query دوم گروه با مجموع 150 را حفظ می‌کند. انتخاب WHERE یا HAVING به معنای دقیق سؤال وابسته است.

---

## ۲۲. Conditional Aggregation، ترکیب CASE و Aggregate

یکی از کاربردهای مهم CASE، ساختن مقدار عددی شرطی برای محاسبهٔ گزارش در یک Query است. برای مثال می‌خواهیم به ازای هر کارمند تعداد کل سفارش و تعداد سفارش‌های دارای هزینهٔ حمل بالاتر از 100 را محاسبه کنیم. WHERE اگر Freight>100 را اعمال کند، سفارش‌های معمولی را قبل از شمارش کل حذف می‌کند؛ پس به شرط داخل Aggregate نیاز داریم.

```sql
SELECT EmployeeID,
       COUNT(*) AS TotalOrders,
       SUM(CASE WHEN Freight > 100 THEN 1 ELSE 0 END) AS HighFreightOrders,
       SUM(CASE WHEN Freight <= 100 THEN 1 ELSE 0 END) AS OtherOrders
FROM dbo.Orders
GROUP BY EmployeeID
ORDER BY EmployeeID;
```

CASE برای هر سفارش، در صورت برقرار بودن شرط 1 و در غیر این صورت 0 می‌دهد. SUM تعداد وقوع 1 را برای گروه جمع می‌کند. چون Freight در دادهٔ نمونه NOT NULL است، مجموع HighFreightOrders و OtherOrders باید TotalOrders باشد. اگر Freight nullable بود، برای NULL باید شمار جداگانه یا معنای مناسب لحاظ می‌شد.

### COUNT با CASE و تفاوت ELSE 0

```sql
SELECT COUNT(CASE WHEN Freight > 100 THEN 1 END) AS HighFreightCount,
       COUNT(CASE WHEN Freight > 100 THEN 1 ELSE 0 END) AS AllRows,
       SUM(CASE WHEN Freight > 100 THEN 1 ELSE 0 END) AS HighFreightSum
FROM dbo.Orders;
```

در COUNT نخست، سطرهای غیرواجد شرایط به علت نبود ELSE مقدار NULL می‌گیرند و شمارش نمی‌شوند. در COUNT دوم ELSE 0 نیز مقدار غیر NULL است، پس همهٔ سطرها شمارش می‌شوند. SUM در Query سوم صفرها را به جمع اضافه نمی‌کند و تعداد موارد شرطی حاصل می‌شود. این یکی از خطاهای ظریف گزارش‌گیری است: `COUNT(CASE WHEN condition THEN 1 ELSE 0 END)` شمار شرط True را نمی‌دهد؛ تمام نتایج غیر NULL را می‌شمارد.

### مثال PriceCategory و GROUP BY

در بخش Searched CASE، برای قیمت هر قلم دسته‌ای محاسبه کردیم. اکنون تعداد اقلام هر گروه را در یک Query خلاصه می‌کنیم.

```sql
WITH ClassifiedPrices AS
(
    SELECT CASE
               WHEN UnitPrice < 50 THEN N'کمتر از 50'
               WHEN UnitPrice BETWEEN 50 AND 100 THEN N'بین 50 تا 100'
               WHEN UnitPrice > 100 THEN N'بیشتر از 100'
               ELSE N'نامشخص'
           END AS PriceCategory
    FROM dbo.OrderDetails
)
SELECT PriceCategory, COUNT(*) AS ItemCount
FROM ClassifiedPrices
GROUP BY PriceCategory
ORDER BY ItemCount DESC;
```

نتیجهٔ اولیه شامل سه گروه داده‌دار است: کمتر از 50 با 1986، بین 50 تا 100 با 123، بیشتر از 100 با 46. دسته نامشخص رکورد ندارد و GROUP BY گروهی برای آن ایجاد نمی‌کند. اگر گزارش باید حتی گروه‌های خالی را با صفر نمایش دهد، باید فهرست مرجع گروه‌ها را تهیه و تجمیع را با آن ترکیب کنیم، یا Conditional Aggregation با خروجی ستون‌های مستقل استفاده کنیم.

```sql
SELECT COUNT(*) AS TotalItems,
       COUNT(CASE WHEN UnitPrice < 50 THEN 1 END) AS LowPriceItems,
       COUNT(CASE WHEN UnitPrice BETWEEN 50 AND 100 THEN 1 END) AS MediumPriceItems,
       COUNT(CASE WHEN UnitPrice > 100 THEN 1 END) AS HighPriceItems,
       COUNT(CASE WHEN UnitPrice IS NULL THEN 1 END) AS UnknownPriceItems
FROM dbo.OrderDetails;
```

| TotalItems | LowPriceItems | MediumPriceItems | HighPriceItems | UnknownPriceItems |
|---:|---:|---:|---:|---:|
| 2155 | 1986 | 123 | 46 | 0 |

در این فرم حتی گروه خالی نامشخص به صورت یک ستون صفر دیده می‌شود. تفاوت دو فرم در شکل نتیجه است: یکی چند ردیف به ازای دسته و دیگری یک سطر با چند ستون شمارشی.

---

## ۲۳. کارایی Aggregation و GROUP BY از دید Execution Plan

موتور می‌تواند برای محاسبهٔ گروه‌ها از چند روش فیزیکی استفاده کند. برای مثال Stream Aggregate به جریان داده با ترتیب مناسب کلید گروه کمک می‌گیرد؛ اگر ورودی مرتب نباشد ممکن است Sort نیاز شود. Hash Aggregate گروه‌ها را با ساختار Hash در حافظه نگه می‌دارد و برای بعضی ورودی‌های بدون ترتیب مناسب است. اگر حافظه کافی نباشد عملیات می‌تواند به tempdb Spill شود.

در دیتابیس نمونه Sales.Orders ایندکس‌های آموزشی روی CustomerID و OrderDate دارد. برای Query زیر می‌توان Actual Execution Plan را بررسی کرد.

```sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT CustomerID, COUNT(OrderID) AS Num
FROM Sales.Orders
GROUP BY CustomerID;

SELECT CustomerID, YEAR(OrderDate) AS OrderYear, SUM(Freight) AS TotalFreight
FROM Sales.Orders
GROUP BY CustomerID, YEAR(OrderDate);

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

Query اول فقط بر اساس CustomerID گروه‌ها را می‌سازد و شاید بتواند از Index مناسب به صورت مرتب بهره بگیرد. Query دوم کلید گروه مرکب و جمع Freight می‌خواهد، بنابراین ممکن است Plan و نیاز Memory متفاوتی داشته باشد. برای نتیجه قطعی ORDER BY مجزا لازم است؛ حتی اگر Stream Aggregate در یک Plan مشخص خروجی مرتب نشان دهد، SQL ترتیب را بدون ORDER BY تضمین نمی‌کند.

در گزارش‌های بزرگ به تعداد سطر ورودی، تعداد گروه‌ها، عرض کلید گروه، نوع Aggregate و Memory Grant توجه می‌کنیم. Query دارای GROUP BY می‌تواند فقط چند سطر نتیجه تولید کند ولی میلیون‌ها سطر را بخواند. بنابراین کاهش حجم خروجی الزاماً به معنای کم بودن I/O نیست. قبل از تغییر Index، Plan واقعی و نیاز بار کاری را بررسی کن.

---

## ۲۴. سناریوهای ترکیبی پروژه‌ای

### سناریوی A. داشبورد هزینهٔ حمل مشتریان

مدیر فروش می‌خواهد مشتریانی را که حداقل 10 سفارش دارند به ترتیب مجموع هزینهٔ حمل ببیند. ستون تعداد سفارش، مجموع هزینه و سطح هزینه را لازم دارد.

```sql
SELECT CustomerID,
       COUNT(*) AS OrderCount,
       SUM(Freight) AS TotalFreight,
       CASE
           WHEN SUM(Freight) >= 5000 THEN N'بالا'
           WHEN SUM(Freight) >= 1000 THEN N'متوسط'
           ELSE N'پایین'
       END AS FreightLevel
FROM dbo.Orders
GROUP BY CustomerID
HAVING COUNT(*) >= 10
ORDER BY TotalFreight DESC, CustomerID;
```

Grain یک مشتری است. شرط حداقل سفارش، Group شرط دارد پس در HAVING نوشته شده است. CASE روی مجموع Freight هر گروه تصمیم می‌گیرد. مشتری 71 با 31 سفارش و 6683.70 مجموع هزینهٔ حمل در گروه بالا است. حدها برای مثال فرضی انتخاب شده‌اند؛ این دسته‌بندی به معنای مقدار فروش یا ارزش مشتری نیست مگر در قرارداد واقعی همین معیار تعریف شود.

### سناریوی B. گزارش پوشش دادهٔ جغرافیایی به ازای استان

هدف تشخیص تعداد مشتریانی است که Region معلوم یا نامعلوم دارند. برای جلوگیری از اینکه گروه State=NULL بی‌معنا تلقی شود، نام نمایشی جدا طراحی می‌کنیم.

```sql
SELECT ISNULL(State, N'استان نامشخص') AS DisplayState,
       COUNT(*) AS TotalCustomers,
       COUNT(Region) AS KnownRegions,
       COUNT(*) - COUNT(Region) AS MissingRegions
FROM dbo.Customers
GROUP BY State
ORDER BY MissingRegions DESC, DisplayState;
```

GROUP BY روی State اصلی انجام می‌شود؛ ISNULL فقط برای نمایش است. اگر دادهٔ معتبر State=N'استان نامشخص' نیز داشته باشیم، ممکن است دو گروه با Label یکسان ظاهر شوند. برای گزارش قابل تفکیک می‌توان State اصلی یا پرچم IS NULL را نیز در خروجی نشان داد. از نگاشت Label نباید بدون توجه به برخورد نام‌ها برای ادغام گروه‌های داده استفاده کرد.

### سناریوی C. گزارش مدرسه: دانشجویان قبول، مردود و نمره نامعلوم

دادهٔ فرضی دو کلاس و چند نمره:

```sql
WITH Grades AS
(
    SELECT * FROM
    (VALUES (101,1,18), (101,2,11), (101,3,NULL),
            (102,4,20), (102,5,15), (102,6,NULL))
    AS v(ClassID, StudentID, Grade)
)
SELECT ClassID, COUNT(*) AS StudentCount,
       SUM(CASE WHEN Grade >= 12 THEN 1 ELSE 0 END) AS Passed,
       SUM(CASE WHEN Grade < 12 THEN 1 ELSE 0 END) AS Failed,
       SUM(CASE WHEN Grade IS NULL THEN 1 ELSE 0 END) AS NotGraded,
       AVG(CAST(Grade AS decimal(5,2))) AS AverageKnownGrade
FROM Grades
GROUP BY ClassID
ORDER BY ClassID;
```

| ClassID | StudentCount | Passed | Failed | NotGraded | AverageKnownGrade |
|---:|---:|---:|---:|---:|---:|
| 101 | 3 | 1 | 1 | 1 | 14.5 |
| 102 | 3 | 2 | 0 | 1 | 17.5 |

سه وضعیت قبول، مردود و نامعلوم به شکل صریح مدل شده‌اند. اگر ابتدا NULL را با صفر جایگزین می‌کردیم، NotGraded از دست می‌رفت و میانگین‌ها نیز کاهش می‌یافتند. Conditional Aggregation اجازه می‌دهد تمام گزارش در یک Result Set با Grain هر کلاس ساخته شود.

### سناریوی D. درصد سفارش‌های دارای حمل بالا برای هر کارمند

```sql
SELECT EmployeeID,
       COUNT(*) AS OrderCount,
       COUNT(CASE WHEN Freight > 100 THEN 1 END) AS HighFreightCount,
       CAST(100.0 * COUNT(CASE WHEN Freight > 100 THEN 1 END)
            / NULLIF(COUNT(*), 0) AS decimal(6,2)) AS HighFreightPct
FROM dbo.Orders
GROUP BY EmployeeID
ORDER BY HighFreightPct DESC, EmployeeID;
```

COUNT(*) همهٔ سفارش‌ها و COUNT شرطی سفارش‌های دارای Freight>100 را می‌شمارد. ضرب در 100.0 قبل از تقسیم مانع تقسیم صحیح می‌شود. NULLIF نیز رفتار مخرج صفر را مشخص می‌کند. در GROUP BY معمولی، گروه واقعی دست‌کم یک سطر دارد، ولی برای حالت‌های توسعهٔ گزارش و Aggregate سراسری این الگو مفید است. هر کارمند یک درصد مستقل دارد و متوسط سادهٔ درصدها الزاماً با درصد کل فروشگاه یکسان نیست؛ درصد کل نسبت به تعداد سفارش‌های هر کارمند وزن می‌گیرد.

---

## ۲۵. تمرین‌های عملی با پاسخ تشریحی

### تمرین ۱. CASE ساده برای وضعیت

کدهای 0، 1 و 2 به ترتیب «غیرفعال»، «فعال» و «در انتظار» هستند. برای بقیه مقادیر «ناشناخته» نمایش بده.

```sql
SELECT v.ID,
       CASE v.StatusCode
           WHEN 0 THEN N'غیرفعال'
           WHEN 1 THEN N'فعال'
           WHEN 2 THEN N'در انتظار'
           ELSE N'ناشناخته'
       END AS StatusText
FROM (VALUES (1,0),(2,1),(3,2),(4,NULL),(5,9)) AS v(ID,StatusCode);
```

سطرهای 4 و 5 به ELSE می‌رسند. برای تفکیک کد NULL و کد نامعتبر می‌توان از Searched CASE استفاده کرد.

### تمرین ۲. Simple و Searched

آیا می‌شود شرط `UnitPrice BETWEEN 50 AND 100` را در فرم `CASE UnitPrice WHEN ... THEN ... END` به شکل مستقیم قرار داد؟

**پاسخ:** در Simple CASE بعد از WHEN یک مقدار قابل مقایسه با UnitPrice می‌خواهیم؛ برای Predicate بازه‌ای از `CASE WHEN UnitPrice BETWEEN 50 AND 100 THEN ... END` استفاده می‌کنیم. این فرم Searched CASE است.

### تمرین ۳. شرط‌های هم‌پوشان

اگر `WHEN Score >= 12 THEN 'Pass'` قبل از `WHEN Score >= 17 THEN 'Excellent'` باشد، نمره 20 چه Labelی می‌گیرد؟

**پاسخ:** Pass، زیرا اولین شرط TRUE همان >=12 است. برای نمایش ممتاز باید شرط >=17 زودتر قرار گیرد یا بازهٔ Pass به صورت `Score >= 12 AND Score < 17` تعریف شود.

### تمرین ۴. مرز قیمت

قیمت‌های 49.99، 50، 100 و 100.01 را به سه گروه کم‌تر از 50، 50 تا 100 و بیشتر از 100 تقسیم کن.

**پاسخ:** 49.99 در گروه کم، 50 و 100 در متوسط و 100.01 در زیاد است. BETWEEN هر دو حد را شامل می‌شود.

### تمرین ۵. CASE بدون ELSE

دستور `CASE WHEN City = N'تهران' THEN N'پایتخت' END` برای مشهد چه برمی‌گرداند؟

**پاسخ:** NULL. چون هیچ WHEN دیگری وجود ندارد و ELSE نیز تعریف نشده است. برای City=NULL هم همین نتیجه اتفاق می‌افتد؛ برای تفکیک این حالت‌ها ELSE و شرط IS NULL را مناسب بنویسیم.

### تمرین ۶. NULL در Simple CASE

چرا `CASE Region WHEN NULL THEN N'نامشخص' ELSE N'معلوم' END` برای Region=NULL برچسب معلوم می‌دهد؟

**پاسخ:** Simple CASE از برابری استفاده می‌کند و NULL=NULL برابر UNKNOWN است. باید چنین نوشت:

```sql
SELECT CustomerID,
       CASE WHEN Region IS NULL THEN N'نامشخص'
            ELSE N'معلوم' END AS RegionStatus
FROM dbo.Customers;
```

### تمرین ۷. نوع دادهٔ خروجی CASE

اگر THEN عدد 100 و ELSE عبارت `N'نامشخص'` باشد، چه مشکلی ممکن است رخ دهد؟

**پاسخ:** SQL Server نوع نتیجه را با Type Precedence تعیین می‌کند. int اولویت بالاتری نسبت به nvarchar دارد و تبدیل متن نامشخص به int می‌تواند خطا دهد. اگر هدف نمایش متن است، شاخهٔ عددی را قبل از CASE یا در آن به nvarchar تبدیل کن. اگر هدف محاسبه است، شاخه‌ها باید خروجی عددی سازگار داشته باشند.

### تمرین ۸. مرتب‌سازی NULL در انتها

CustomerID و Region را به ترتیب Region صعودی مرتب کن، Region=NULL آخر باشد و در تساوی Region شناسهٔ مشتری نزولی باشد.

```sql
SELECT CustomerID, Region FROM dbo.Customers
ORDER BY CASE WHEN Region IS NULL THEN 1 ELSE 0 END,
         Region ASC, CustomerID DESC;
```

در دادهٔ آغازین 32 مشتری معلوم ابتدا و 59 مشتری نامعلوم انتها قرار می‌گیرند. ترتیب متنی بین Regionهای معلوم از Collation می‌آید و در هر Region شناسه نزولی است.

### تمرین ۹. COUNT و COUNT(*)

در جدول Score مقدارهای 2، 3، 4، 10 و NULL هستند. COUNT(Score) و COUNT(*) چه نتیجه دارند؟

**پاسخ:** COUNT(Score)=4 و COUNT(*)=5. اولی مقدارهای غیر NULL را می‌شمارد و دومی همهٔ سطرها را.

### تمرین ۱۰. AVG روی int

از داده‌های 2، 3، 4، 10 میانگین دقیق 4.75 می‌خواهیم. چرا AVG(int) کافی نیست؟

```sql
SELECT AVG(CAST(v.Score AS decimal(10,2))) AS AverageScore
FROM (VALUES (2),(3),(4),(10)) AS v(Score);
```

نوع بازگشتی AVG(int) از نوع صحیح است و بخش اعشاری را نگه نمی‌دارد. تبدیل پیش از AVG ضروری است. CAST(AVG(int) AS decimal) فقط نتیجه صحیح به‌دست‌آمده را تبدیل می‌کند.

### تمرین ۱۱. مجموعهٔ خالی

در Query سراسری `SELECT COUNT(*), SUM(Score)` اگر WHERE هیچ سطری باقی نگذارد، نتیجه چه خواهد بود؟

**پاسخ:** یک سطر با COUNT=0 و SUM=NULL. اگر Query دارای GROUP BY بر اساس ستون مشخص باشد و سطری نداشته باشیم، معمولاً هیچ گروه و در نتیجه هیچ سطر خروجی نداریم. این دو حالت را در کدهای گزارش‌گیری و DTO در نظر بگیر.

### تمرین ۱۲. میانگین همراه NULL

نمره‌های 10، 20، NULL، NULL و NULL داریم. AVG روی Grade و AVG روی ISNULL(Grade,0) با نوع اعشاری را محاسبه کن.

**پاسخ:** میانگین اول 15 و دومی 6 است. در حالت اول مخرج 2 و در دومی 5 است. معنی NULL در کسب‌وکار تعیین می‌کند کدام گزارش مورد نیاز است.

### تمرین ۱۳. SUM و Overflow

دو ردیف int با مقدار 2 میلیارد داریم. چرا `CAST(SUM(Value) AS bigint)` ممکن است راه حل نباشد؟

**پاسخ:** ممکن است SUM قبل از CAST در int دچار Overflow شود. از `SUM(CAST(Value AS bigint))` استفاده می‌کنیم تا نوع محاسبه از ابتدا ظرفیت بیشتر داشته باشد.

### تمرین ۱۴. تعداد سفارش هر مشتری

تعداد سفارش مشتریان موجود در Orders را به ترتیب تعداد نزولی و سپس شناسه صعودی دریافت کن.

```sql
SELECT CustomerID, COUNT(*) AS OrderCount
FROM dbo.Orders
GROUP BY CustomerID
ORDER BY OrderCount DESC, CustomerID ASC;
```

در دادهٔ آغازین 89 گروه داریم. دو مشتری که سفارش ندارند در این نتیجه ظاهر نمی‌شوند.

### تمرین ۱۵. مشتریان بدون سفارش

چرا برای شمارش سفارش پس از LEFT JOIN از COUNT(o.OrderID) استفاده کنیم؟

**پاسخ:** مشتری بدون سفارش یک سطر حفظ‌شده با ستون‌های سفارش NULL دارد. COUNT(*) آن سطر را می‌شمارد و ممکن است 1 بدهد. COUNT(o.OrderID) برای آن سطر صفر می‌دهد. به معنی سطر پس از Join و Nullable بودن ستون دقت می‌کنیم.

### تمرین ۱۶. گروه‌بندی چند ستونی

فرق `GROUP BY City` و `GROUP BY State, City` چیست؟

**پاسخ:** اولی به ازای هر نام شهر و دومی به ازای هر ترکیب استان و شهر یک گروه می‌سازد. در دادهٔ اولیه 28 گروه شهر و 33 گروه استان-شهر داریم. State نامعلوم در ترکیب کامل گروه جدا می‌تواند ظاهر شود.

### تمرین ۱۷. گزارش هر سال و ماه

تعداد سفارش‌ها را به ازای هر سال و ماه گزارش کن.

```sql
SELECT YEAR(OrderDate) AS OrderYear,
       MONTH(OrderDate) AS OrderMonth,
       COUNT(*) AS OrderCount
FROM dbo.Orders
GROUP BY YEAR(OrderDate), MONTH(OrderDate)
ORDER BY OrderYear, OrderMonth;
```

اگر فقط MONTH را گروه‌بندی کنیم، ماه‌های یکسان سال‌های مختلف ادغام می‌شوند. استفاده از سال و ماه Grain زمانی دقیق‌تری می‌دهد.

### تمرین ۱۸. خطای ستون غیر Aggregate

عبارت `SELECT EmployeeID, COUNT(*) FROM dbo.Orders GROUP BY YEAR(OrderDate)` چرا خطا می‌دهد؟

**پاسخ:** هر گروه یک سال است و EmployeeID می‌تواند در آن سال چند مقدار داشته باشد. ستون باید در کلید گروه‌بندی باشد یا با Aggregate معتبر خلاصه شود. اگر هدف گزارش سالانه است EmployeeID را حذف می‌کنیم و اگر هدف هر کارمند-سال است، EmployeeID را در GROUP BY می‌افزاییم.

### تمرین ۱۹. مجموع هزینهٔ حمل

تعداد کل سفارش و مجموع Freight را بدون گروه‌بندی به دست بیاور.

```sql
SELECT COUNT(*) AS TotalOrders, SUM(Freight) AS TotalFreight
FROM dbo.Orders;
```

دادهٔ اولیه 830 سفارش و مجموع 64942.69 واحد هزینهٔ حمل دارد. Grain خروجی کل مجموعه و تعداد Result Set یک سطر است.

### تمرین ۲۰. WHERE و HAVING

کارمندانی که فقط در 2015 بیش از 50 سفارش داشته‌اند را نمایش بده.

```sql
SELECT EmployeeID, COUNT(*) AS OrderCount
FROM dbo.Orders
WHERE OrderDate >= '20150101' AND OrderDate < '20160101'
GROUP BY EmployeeID
HAVING COUNT(*) > 50
ORDER BY OrderCount DESC, EmployeeID;
```

در دادهٔ اولیه کارمندان 4، 3، 1 و 8 با تعداد 81، 71، 55 و 54 در نتیجه هستند. WHERE سال را پیش از گروه‌بندی و HAVING تعداد گروه را بعد از آن کنترل می‌کند.

### تمرین ۲۱. COUNT شرطی

چه تفاوتی بین `COUNT(CASE WHEN Freight>100 THEN 1 END)` و `COUNT(CASE WHEN Freight>100 THEN 1 ELSE 0 END)` وجود دارد؟

**پاسخ:** فرم اول برای موارد نامطابق NULL می‌دهد و فقط شرط‌های TRUE شمرده می‌شوند. فرم دوم برای موارد نامطابق صفر غیر NULL می‌دهد و COUNT همهٔ سطرها را می‌شمارد. جایگزین صحیح SUM با CASE و ELSE 0 است.

### تمرین ۲۲. Conditional Aggregation برای نمره

تعداد قبول، مردود و نمرهٔ نامعلوم را به‌ازای کلاس تعیین کن.

```sql
SELECT v.ClassID,
       COUNT(*) AS AllStudents,
       COUNT(CASE WHEN v.Grade >= 12 THEN 1 END) AS Passed,
       COUNT(CASE WHEN v.Grade < 12 THEN 1 END) AS Failed,
       COUNT(CASE WHEN v.Grade IS NULL THEN 1 END) AS Missing
FROM (VALUES (1,15),(1,NULL),(1,10),(2,20),(2,18)) AS v(ClassID, Grade)
GROUP BY v.ClassID
ORDER BY v.ClassID;
```

کلاس 1 سه دانشجو شامل یک قبول، یک مردود و یک نامعلوم دارد. کلاس 2 دو دانشجوی قبول دارد. شرط NULL به طور صریح نمایش داده شده است و صفر فرض نمی‌شود.

### تمرین ۲۳. قیمت مساوی در دو قلم سفارش

اگر دو قلم مستقل هر یک مبلغ 100 داشته باشند، SUM(DISTINCT Amount) نتیجه 200 می‌دهد؟

**پاسخ:** خیر، تنها مقدار یکتای 100 جمع می‌شود. SUM معمولی هر دو مقدار واقعی را جمع می‌کند. DISTINCT نباید صرفاً برای اصلاح تکرار ناخواستهٔ داده بدون شناخت Grain استفاده شود.

### تمرین ۲۴. MAX تاریخ و ID سفارش

چرا `MAX(OrderDate), MAX(OrderID)` همیشه مشخصات یک رکورد واقعی آخرین سفارش را نمی‌دهد؟

**پاسخ:** هر Aggregate به طور مستقل بیشینه ستون خودش را محاسبه می‌کند. ممکن است بیشترین Date و بیشترین ID از دو سطر متفاوت باشند. برای آخرین رکورد واقعی یک مشتری باید TOP (1) با ORDER BY OrderDate DESC, OrderID DESC و برای گروه‌های متعدد راهکار مناسب گروهی یا Window Function استفاده کنیم.

---

## ۲۶. چک‌لیست پایانی یادگیری

- می‌توانم Simple CASE و Searched CASE را برای مقادیر ثابت و شرط‌های ترکیبی بنویسم.
- می‌دانم اولویت WHEN، حذف ELSE، منطق سه‌ارزشی و نوع خروجی چه اثری بر CASE دارند.
- می‌توانم با CASE ترتیب NULLها یا اولویت قراردادی در ORDER BY را تعیین کنم.
- تفاوت Expression سطری و Aggregate روی مجموعه را می‌فهمم.
- COUNT، COUNT(*)، COUNT(DISTINCT)، COUNT_BIG، SUM، AVG، MIN، MAX و رفتار آن‌ها با NULL را می‌شناسم.
- می‌توانم میانگین دقیق با نوع اعشاری، میانگین وزنی و جمع ایمن از نظر Overflow را محاسبه کنم.
- برای GROUP BY، Grain و ترکیب کلیدهای گروه‌بندی و Aggregateهای مناسب را تعیین می‌کنم.
- دلیل خطای ستون غیر Aggregate خارج از GROUP BY را توضیح می‌دهم و بر اساس هدف سؤال اصلاح می‌کنم.
- WHERE و HAVING را در ترتیب منطقی اجرا تفکیک می‌کنم.
- می‌توانم با CASE داخل Aggregate، گزارش شرطی چندشاخصی طراحی کنم.
- در گزارش واقعی می‌دانم چرا تعداد گروه‌ها، شمار سطرها، مقادیر ناموجود و واحد مالی باید بررسی شوند.

## منابع رسمی تکمیلی

- [CASE در T-SQL](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/case-transact-sql)
- [Aggregate Functions](https://learn.microsoft.com/en-us/sql/t-sql/functions/aggregate-functions-transact-sql)
- [COUNT](https://learn.microsoft.com/en-us/sql/t-sql/functions/count-transact-sql)
- [COUNT_BIG](https://learn.microsoft.com/en-us/sql/t-sql/functions/count-big-transact-sql)
- [SUM](https://learn.microsoft.com/en-us/sql/t-sql/functions/sum-transact-sql)
- [AVG](https://learn.microsoft.com/en-us/sql/t-sql/functions/avg-transact-sql)
- [MIN](https://learn.microsoft.com/en-us/sql/t-sql/functions/min-transact-sql)
- [MAX](https://learn.microsoft.com/en-us/sql/t-sql/functions/max-transact-sql)
- [SELECT GROUP BY](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-group-by-transact-sql)
- [HAVING](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-having-transact-sql)
