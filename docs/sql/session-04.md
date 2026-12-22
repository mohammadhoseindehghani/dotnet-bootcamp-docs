---
title: جلسهٔ چهارم · منطق کوئری‌نویسی، SELECT، Schema، DISTINCT و TOP
---

# جلسهٔ چهارم · از مسئله تا کوئری؛ منطق SQL، SELECT، Schema، DISTINCT و TOP

<div class="lesson-intro">در جلسهٔ سوم ساخت دیتابیس، جدول و اولین پرس‌وجوها را یاد گرفتیم. در این جلسه روش فکر کردن برای حل مسئله با SQL را تمرین می‌کنیم، ریشهٔ ریاضی زبان را می‌شناسیم و ساختار SELECT و FROM، نام‌گذاری و Schema، حذف تکرار از نتیجه و محدود کردن خروجی با TOP و WITH TIES را به‌صورت عمیق و عملی بررسی می‌کنیم.</div>

پیش‌نیاز این جلسه، [مبانی طراحی رابطه‌ای](session-01.md)، [ترتیب منطقی و فیزیکی پردازش کوئری](session-02.md) و [ساخت دیتابیس و دستورات ابتدایی](session-03.md) است. مثال‌های این جلسه روی SQL Server و دیتابیس نمونهٔ فروش طراحی شده‌اند. عددهای خروجی نمونه‌های واقعی از رکوردهای فایل آموزشی محاسبه شده‌اند؛ اگر داده‌ها را بعد از نصب تغییر بدهی، نتیجه می‌تواند متفاوت باشد.

## ۱. نقشهٔ راه جلسه

```text
Business requirement
        ↓
Understand meaning, grain, keys and relationships
        ↓
Relational model + Set theory + Predicate logic
        ↓
SQL / T-SQL
        ↓
FROM + WHERE + SELECT
        ↓
Schema and object names
        ↓
DISTINCT: unique result rows
        ↓
ORDER BY + TOP / PERCENT / WITH TIES
```

در پایان باید بتوانی یک سؤال مبهم مانند «پنج سفارش مهم را نشان بده» به پرسش دقیقی دربارهٔ داده تبدیل کنی، تشخیص دهی مهم به معنای جدیدترین، بیشترین مبلغ حمل یا بیشترین فروش است، و مشخص کنی در صورت برابر بودن معیار سفارش پنجم چه رفتار مورد انتظار است.

## ۲. آماده‌سازی دیتابیس نمونه TrainingSalesDb

[دانلود اسکریپت کامل TrainingSalesDb.sql](../assets/downloads/sql/TrainingSalesDb.sql)

همان فایل آموزشی جلسهٔ سوم شامل تمام ساختار و داده‌های مورد نیاز این جلسه است. نسخه‌های ورودی تولیدشده برای SQL Server 2014، 2016 و 2022 از نظر ۱۴ جدول، تعریف اشیا و ۶۸۹۲ دستور INSERT یکسان‌اند. بنابراین برای کار روی نسخه‌های مدرن نیازی به بارگیری چند دیتابیس متفاوت نیست. فایل یکپارچهٔ آموزشی از مسیر پیش‌فرض فایل‌های Data و Log در Instance استفاده می‌کند.

### راه‌اندازی قدم‌به‌قدم

1. اگر دیتابیس را در جلسهٔ سوم ساخته‌ای، همان Instance را باز کن و مرحلهٔ نصب را رد کن.
2. در غیر این صورت فایل بالا را در SSMS با File > Open > File باز کن؛ Drag & Drop فایل به Query Editor نیز ممکن است.
3. نام Instance اتصال را بررسی کن. برای دستورهای ساخت و مطالعه از محیط توسعهٔ شخصی استفاده کن.
4. از منوی Query گزینهٔ SQLCMD Mode را فعال کن. دستور ابتدایی `:ON ERROR EXIT` برای توقف اسکریپت هنگام خطا در این حالت استفاده می‌شود.
5. تمام فایل را با F5 یا Execute اجرا کن. منتظر پایان درج داده و نمایش شمارش جدول‌ها بمان.
6. Databases را در Object Explorer Refresh کن. اگر Database از قبل وجود داشته باشد، فایل برای حفظ اطلاعات موجود متوقف می‌شود. برای استفاده از دیتابیس موجود فقط USE را اجرا کن.

اگر در دستور CREATE DATABASE به‌جای مسیر پیش‌فرض از FILENAME استفاده کنی، مسیر فایل باید متعلق به میزبان SQL Server باشد، نه صرفاً رایانه‌ای که SSMS روی آن باز است. پوشه باید برای فایل‌های Data و Log هر دو وجود داشته باشد و حساب سرویس Database Engine مجوز لازم را داشته باشد. جزئیات نصب موتور، Filegroup و Compatibility Level در دو جلسهٔ قبل تشریح شده است.

```sql
USE TrainingSalesDb;
GO
SELECT DB_NAME() AS CurrentDatabase;
SELECT COUNT(*) AS OrdersCount FROM dbo.Orders;
SELECT COUNT(*) AS CustomersCount FROM dbo.Customers;
SELECT COUNT(*) AS EmployeesCount FROM dbo.Employees;
SELECT COUNT(*) AS OrderDetailsCount FROM dbo.OrderDetails;
```

| جدول | تعداد اولیه | معنای هر سطر |
|---|---:|---|
| dbo.Orders | 830 | یک سفارش |
| dbo.Customers | 91 | یک مشتری |
| dbo.Employees | 9 | یک کارمند |
| dbo.OrderDetails | 2155 | یک قلم کالا در سفارش |
| dbo.Products | 77 | یک کالا |
| dbo.Suppliers | 29 | یک تأمین‌کننده |

در کنار این جدول‌ها، Sales، HR، Production و Stats نیز Schemaهای دیتابیس هستند. برای یادگیری نام‌گذاری از هر دو مجموعهٔ dbo و Schemaهای تخصصی استفاده می‌کنیم. `dbo.Orders` و `Sales.Orders` در ابتدای نصب دادهٔ مشابه دارند، ولی دو شیء مستقل هستند و اعمال تغییر روی یکی دیگری را خودکار به‌روزرسانی نمی‌کند.

### شناخت روابط قبل از کوئری‌نویسی

```text
Customers (CustomerID) 1 <--- N Orders (CustomerID)
Employees (EmployeeID) 1 <--- N Orders (EmployeeID)
Orders (OrderID)       1 <--- N OrderDetails (OrderID)
Products (ProductID)   1 <--- N OrderDetails (ProductID)
Suppliers (SupplierID) 1 <--- N Products (SupplierID)
```

ارتباط‌ها در سطح منطقی از ستون‌های شناسه قابل فهم‌اند. در اسکریپت آموزشی، نسخهٔ ساختاریافتهٔ Sales، HR و Production دارای کلیدها و قیود مشخص است؛ جدول‌های dbo برای تمرین‌های مختلف نگه داشته شده‌اند و ممکن است همهٔ Constraints متناظر روی آن‌ها تعریف نشده باشند. در یک پروژهٔ واقعی باید تعریف قیدها را نیز از Metadata بررسی کرد.

---

## ۳. قبل از نوشتن کوئری چگونه فکر کنیم؟

بخش مهم Query Writing پیش از باز کردن SSMS اتفاق می‌افتد. سه مهارت پایه لازم داریم.

1. **درک دقیق مسئله:** سؤال چه چیزی از ما می‌خواهد و خروجی با چه شرایطی صحیح است؟
2. **شناخت کسب‌وکار (Business):** مفاهیم مانند فروش، ثبت سفارش، سفارش تکمیل‌شده، مشتری فعال یا درآمد چه تعریف عملیاتی دارند؟
3. **شناخت پایگاه داده:** این واقعیت‌ها در کدام جدول، ستون، رابطه و سطح دانه‌بندی نگه داشته شده‌اند؟

با یک مثال دانشگاه شروع کنیم. مدیر می‌گوید «دانشجویان برتر را پیدا کنید». آیا منظور پنج نفر با بالاترین معدل است؟ دانشجویان دارای نمرهٔ کامل در یک کلاس خاص؟ دانشجویان با بالاترین تعداد واحد پاس‌شده؟ آیا فقط ترم جاری؟ اگر رتبهٔ پنجم چند نفر باشند، همه پذیرفته می‌شوند؟ هر پاسخ می‌تواند به Query متفاوتی برسد.

### مرحلهٔ اول، تعریف دقیق خروجی

پرسش «کارمندانی که برای مشتری 71 سفارش ثبت کرده‌اند» با «سفارش‌های مشتری 71 و شمارهٔ کارمند هر سفارش» فرق دارد. در حالت اول هر سطر خروجی یک کارمند است و در حالت دوم یک سفارش. به تعریف «یک سطر خروجی نمایندهٔ چه چیزی است» **Grain** یا دانه‌بندی می‌گوییم.

| سؤال | Grain | ستون‌های مناسب |
|---|---|---|
| سفارش‌های مشتری 71 | یک سفارش | OrderID، CustomerID، EmployeeID، OrderDate |
| کارمندان ثبت‌کنندهٔ سفارش برای مشتری 71 | یک کارمند | EmployeeID |
| کارمندان مشتری 71 در هر سال | یک جفت کارمند-سال | EmployeeID، OrderYear |
| تعداد سفارش‌های هر کارمند برای مشتری 71 | یک کارمند | EmployeeID، OrderCount |
| پنج سفارش جدید مشتری 71 | یک سفارش تا سقف پنج سطر | OrderID، OrderDate، EmployeeID |

در همهٔ درخواست‌های بالا دادهٔ اصلی یک جدول است، ولی شکل نتیجه و گاهی تعداد سطر متفاوت خواهد بود. ابتدا شکل خروجی را روی کاغذ در چند ستون مشخص کن.

### مرحلهٔ دوم، شناخت روابط و محدودیت‌ها

OrderID به سفارش مربوط است، EmployeeID در Orders شناسهٔ کارمند ثبت‌کنندهٔ آن سفارش است، و CustomerID مشتری مرتبط را مشخص می‌کند. اگر به نام کارمند نیاز داشته باشیم، باید از Employees نیز اطلاعات بگیریم. اگر مبلغ کالاهای سفارش لازم باشد، باید OrderDetails را بررسی کنیم. Freight در Orders مبلغ حمل است و با مبلغ نهایی فروش کالاها یکسان نیست. در درخواست «پنج سفارش گران» باید این ابهام پیش از کوئری‌نویسی حل شود.

### مرحلهٔ سوم، تقسیم مسئله به بخش‌های کوچک

مثال «فهرست کارمندانی که در سال 2015 برای مشتری 71 سفارش ثبت کرده‌اند، مرتب بر اساس شناسهٔ کارمند» را مرحله‌ای حل می‌کنیم.

```sql
SELECT OrderID, EmployeeID, OrderDate, CustomerID
FROM dbo.Orders;
```

این مرحله بررسی منبع داده است. سپس مشتری را فیلتر می‌کنیم.

```sql
SELECT OrderID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE CustomerID = 71;
```

اکنون محدودهٔ زمان را اضافه می‌کنیم. چون OrderDate از نوع datetime است، پایان بازه را به شکل انحصاری تعریف می‌کنیم.

```sql
SELECT OrderID, EmployeeID, OrderDate
FROM dbo.Orders
WHERE CustomerID = 71
  AND OrderDate >= '20150101'
  AND OrderDate <  '20160101';
```

در مرحلهٔ بعد فقط شناسهٔ کارمند را نگه می‌داریم و چون هر کارمند ممکن است چند سفارش داشته باشد، تکرار نتیجه را حذف می‌کنیم.

```sql
SELECT DISTINCT EmployeeID
FROM dbo.Orders
WHERE CustomerID = 71
  AND OrderDate >= '20150101'
  AND OrderDate <  '20160101'
ORDER BY EmployeeID;
```

بر اساس دادهٔ اولیه، خروجی هشت شناسهٔ 1، 2، 3، 4، 5، 6، 7، 8 است. با تقسیم پرسش به منبع، شرط، خروجی، یکتایی و ترتیب می‌توانیم نقطهٔ بروز اشتباه را راحت‌تر پیدا کنیم.

### مرحلهٔ چهارم، ترکیب و تجمیع در صورت نیاز

اگر سؤال به جای فهرست، تعداد سفارش‌ها را بخواهد، DISTINCT کافی نیست؛ باید شمارش گروهی داشته باشیم.

```sql
SELECT EmployeeID, COUNT(*) AS OrderCount
FROM dbo.Orders
WHERE CustomerID = 71
GROUP BY EmployeeID
ORDER BY OrderCount DESC, EmployeeID ASC;
```

این نمونه برای شناخت تفاوت Query گزارش‌گیری و Query فهرست است. GROUP BY در جلسات مربوط به خودش کامل تشریح خواهد شد. وقتی چند منبع داریم، باید پس از ترکیب آن‌ها Grain حاصل را بررسی کنیم. یک سفارش دارای سه قلم کالا بعد از JOIN با OrderDetails ممکن است به سه سطر تبدیل شود؛ در این حالت شمارش سطرها الزاماً شمارش سفارش‌ها نیست.

### مرحلهٔ پنجم، خوانایی و آزمون

یک Query را به‌گونه‌ای بنویس که تیم بتواند معنای آن را بخواند. Aliasهای کوتاه اما معنادار، یک شرط در هر خط، نام Schema، ترتیب بندها و پرانتز صحیح کمک‌کننده‌اند. برای شرط‌های پیچیده، چند دادهٔ نمونهٔ معتبر، نامعتبر و مرزی بنویس. مثال مرزی برای TOP، داده‌هایی است که مقدار رتبهٔ پنجم با رتبهٔ ششم برابر باشد. مثال مرزی برای تاریخ، سفارش ثبت‌شده در ساعت 23:59 آخرین روز ماه است.

در نهایت خروجی را با توقع کسب‌وکار و سپس در صورت نیاز با Execution Plan مقایسه کن. Query سریع با خروجی غلط کار مسئله را حل نمی‌کند. بعد از تأیید معنی و صحت نتیجه، کارایی، مصرف شبکه، حجم خروجی و ایندکس را بررسی می‌کنیم.

### نمونهٔ تحلیل یک درخواست مبهم

مدیر ارسال می‌گوید «پنج سفارش اول را بده». موارد زیر ممکن است منظورهای متفاوت او باشند.

| منظور | معیار SELECT/WHERE/ORDER BY |
|---|---|
| پنج سفارش قدیمی‌تر | ORDER BY OrderDate ASC |
| پنج سفارش جدیدتر | ORDER BY OrderDate DESC |
| پنج سفارش با بالاترین هزینهٔ حمل | ORDER BY Freight DESC |
| پنج سفارش جدید یک مشتری | WHERE CustomerID = ... و ORDER BY OrderDate DESC |
| پنج رتبهٔ اول همراه با تمام هم‌امتیازها | TOP (5) WITH TIES و معیار رتبه‌بندی مشخص |

در داده‌های OrderDate برابر، معیار تکمیلی OrderID می‌تواند ترتیب را مشخص کند. اگر هدف کسب‌وکار حفظ تمام هم‌رتبه‌های تاریخ پایانی است، باید معنی معیارهای WITH TIES را نیز دقیق بدانیم. در بخش TOP هر دو رفتار را با دادهٔ واقعی بررسی خواهیم کرد.

---

## ۴. پیدایش SQL و پایهٔ ریاضی مدل رابطه‌ای

در 1970 ادگار فرانک کاد در IBM مدل رابطه‌ای داده را معرفی کرد. ایدهٔ او این بود که داده‌ها و روابط در قالب ساختارهای ریاضی قابل تعریف باشند و جزئیات مسیر دسترسی و ذخیره‌سازی فیزیکی تا حد ممکن از مصرف‌کنندهٔ داده جدا شوند. از آن پس پروژه‌های پژوهشی مانند System R تلاش کردند این مدل را به موتور مدیریت دادهٔ قابل استفاده تبدیل کنند.

دونالد چمبرلین و ریموند بویس در دههٔ 1970 زبان SEQUEL (Structured English Query Language) را توسعه دادند. مقالهٔ اولیهٔ SEQUEL در 1974 منتشر شد و نام زبان در ادامه به SQL (Structured Query Language) تغییر کرد. استاندارد ANSI SQL در 1986 و استاندارد ISO در 1987 منتشر شد. استاندارد طی سال‌ها با ویژگی‌های جدید گسترش یافت.

```text
Set Theory      Predicate Logic
        \       /
       Relational Model
                |
              SQL
                |
     T-SQL / PL-SQL / other dialects
```

T-SQL نسخه و توسعهٔ SQL در Microsoft SQL Server است و امکانات خاص موتور مانند کنترل جریان، متغیرها، TRY/CATCH و توابع اختصاصی دارد. PL/SQL نیز زبان رویه‌ای و توسعهٔ SQL در محیط Oracle است. وقتی برنامه‌ای از ویژگی اختصاصی استفاده کند، ممکن است برای انتقال به موتور دیگر نیاز به تغییر داشته باشد. مفاهیم SELECT، WHERE، JOIN، GROUP BY و بسیاری از اصول مدل‌سازی در موتورهای رابطه‌ای مشترک‌اند. [تاریخچه و معرفی SQL، IBM](https://www.ibm.com/think/topics/structured-query-language)

## ۵. نظریهٔ مجموعه‌ها (Set Theory)

در ریاضیات مجموعه، تعدادی عضو مشخص دارد. عضو یک مجموعه می‌تواند عدد، شیء یا Tuple باشد. مجموعهٔ `A = {1, 3, 5}` از سه عضو متمایز تشکیل شده است. اگر 3 دوباره نوشته شود، عضویت مجموعه تغییر نمی‌کند. ترتیب نوشتاری اجزا نیز معنی مجموعه را تعیین نمی‌کند؛ مجموعهٔ {5, 3, 1} همان A است.

در مدل رابطه‌ای، Relation را می‌توان مجموعه‌ای از Tupleها از دامنه‌های مشخص دانست. مثال رابطهٔ Student با ویژگی‌های StudentId و StudentName به صورت زیر است.

```text
Student = {
    (1, 'Sara'),
    (2, 'Ali'),
    (3, 'Sara')
}
```

دو Tuple با نام Sara متفاوت‌اند، زیرا StudentId آن‌ها فرق دارد. تعریف هویت به ویژگی‌های موجودیت و قواعد کسب‌وکار وابسته است. دو دانشجو حتی با نام کامل یکسان ممکن است موجودیت مستقل باشند. اگر فقط نام دانشجویان را انتخاب کنیم، در مدل مجموعه‌ای نتیجه به `{Sara, Ali}` تبدیل می‌شود. اما SQL در حالت معمول انتخاب نام‌ها را به صورت سه سطر حفظ می‌کند؛ برای رفتار مجموعه‌ای باید DISTINCT را درخواست کنیم.

### تفاوت مدل رابطه‌ای و نتیجهٔ SQL

در نظریهٔ رابطه‌ای استاندارد، Relation یک Set از Tupleهاست. در SQL بسیاری از Tableها و Result Setها می‌توانند تکرار داشته باشند، یعنی Bag یا Multiset از سطرها. جدول SQL بدون Unique Constraint ممکن است حتی سطرهای یکسان داشته باشد. جدول دارای PK سطرهای دارای کلیدهای مختلف دارد، اما انتخاب فقط برخی ستون‌ها می‌تواند مقادیر تکراری تولید کند.

| ویژگی | Set ریاضی | خروجی معمول SQL با SELECT ALL |
|---|---|---|
| تکرار عضو یکسان | شمارش عضویت یک‌بار | تعداد وقوع هر سطر حفظ می‌شود |
| ترتیب ذاتی | ندارد | تضمین ترتیب خروجی فقط با ORDER BY |
| هویت | بر اساس تمام مقدار عضو یا Tuple | وابسته به ستون‌های خروجی و قیدهای منبع |

مثلاً سفارش‌های یک مشتری هر کدام رویداد مستقلی‌اند. دو سفارش مختلف ممکن است توسط همان کارمند در یک روز ثبت شوند و مبلغ حمل مساوی داشته باشند. اگر فقط EmployeeID را انتخاب کنیم تکرار طبیعی است. DISTINCT هنگامی مناسب است که پرسش واقعاً فهرست یکتای کارمندان را بخواهد.

### عملیات مجموعه‌ای با مثال

فرض کن گروه A کارمندانی هستند که مشتری 1 برای آن‌ها سفارش داشته و گروه B کارمندانی که مشتری 85 برای آن‌ها ثبت سفارش دارند. برای یک مثال ذهنی کوچک:

```text
A = {1, 3, 5, 7}
B = {2, 3, 5, 8}
A ∪ B = {1, 2, 3, 5, 7, 8}
A ∩ B = {3, 5}
A - B = {1, 7}
```

اجتماع تمام اعضای هر دو، اشتراک فقط اعضای مشترک و تفاضل اعضای A را که در B وجود ندارند مشخص می‌کند. در SQL Server به ترتیب UNION، INTERSECT و EXCEPT برای این نوع عملیات کاربرد دارند. UNION ALL تکرار وقوع سطرها را حفظ می‌کند. جزئیات ترکیب چند مجموعهٔ نتیجه در بخش Set Operations بررسی خواهد شد.

### Selection و Projection

دو مفهوم پایهٔ جبر رابطه‌ای بسیار نزدیک به Query Writing هستند.

| مفهوم | معنی | معادل رایج در SQL |
|---|---|---|
| Selection یا σ | فیلتر سطرها با گزاره | WHERE |
| Projection یا π | انتخاب ویژگی‌ها یا ستون‌ها | SELECT column list |
| Join | ترکیب Relationها طبق شرط مرتبط | JOIN ... ON |

نام SELECT در زبان SQL نباید باعث شود Selection ریاضی را با انتخاب ستون اشتباه بگیریم. SELECT list ستون‌ها را تعیین می‌کند ولی WHERE روی عضویت سطرها شرط می‌گذارد. Projection در مدل ریاضی نتیجهٔ مجموعه‌ای دارد؛ SELECT در SQL معمولاً از Bag semantics استفاده می‌کند.

به مثال فرضی زیر نگاه کن.

| CustomerID | City | IsActive |
|---:|---|---:|
| 1 | Tehran | 1 |
| 2 | Tabriz | 1 |
| 3 | Tehran | 1 |
| 4 | Shiraz | 0 |

Selection شرط IsActive=1 سه سطر اول را حفظ می‌کند. Projection روی City در SQL سه مقدار Tehran، Tabriz و Tehran تولید می‌کند؛ DISTINCT آن را به دو نام شهر تبدیل می‌کند. به کمک این مدل ذهنی تصمیم می‌گیریم چه زمانی حذف تکرار درست است.

## ۶. منطق گزاره‌ها و منطق محمول‌ها (Predicate Logic)

گزاره جمله‌ای است که بتوان دربارهٔ درست یا نادرست بودن آن تصمیم گرفت. مثلاً «سفارش شمارهٔ 10324 متعلق به مشتری 71 است» با مراجعه به دادهٔ ثبت‌شده قابل ارزیابی است. Predicate یک شرط وابسته به مقدار یا Tuple است؛ `CustomerID = 71` برای هر سطر جدول Orders بررسی می‌شود.

در منطق کلاسیک، نتیجه TRUE یا FALSE است. SQL برای دادهٔ فاقد مقدار یا NULL از UNKNOWN نیز استفاده می‌کند. بنابراین مدل فیلترینگ SQL دارای منطق سه‌ارزشی است.

| CustomerID | شرط CustomerID = 71 | نتیجه در WHERE |
|---:|---|---|
| 71 | TRUE | سطر وارد خروجی می‌شود |
| 85 | FALSE | سطر حذف می‌شود |
| NULL | UNKNOWN | سطر حذف می‌شود |

### تعریف موجودیت و قیود جامعیت با منطق

فرض کن قاعدهٔ کسب‌وکار این است که هر کارمند یک شمارهٔ یکتا دارد و مبلغ حمل سفارش منفی نیست. قید PRIMARY KEY هویت و یکتایی و CHECK شرط مجاز بودن مقدار را کنترل می‌کند.

```sql
CREATE TABLE #DeliveryRule04
(
    DeliveryID int NOT NULL PRIMARY KEY,
    Fee decimal(12,2) NOT NULL CHECK (Fee >= 0)
);
INSERT INTO #DeliveryRule04 (DeliveryID, Fee) VALUES (1, 500);
-- Run the following separately to observe a constraint error:
-- INSERT INTO #DeliveryRule04 (DeliveryID, Fee) VALUES (2, -100);
DROP TABLE #DeliveryRule04;
```

در حالت NOT NULL، قید Fee >= 0 مبلغ منفی را رد می‌کند. CHECK مربوط به مقدار nullable می‌تواند UNKNOWN را بپذیرد؛ برای اجباری بودن مقدار، NOT NULL نیز لازم است. این تفاوت نشان می‌دهد شرط در WHERE و CHECK به یک شکل برای UNKNOWN تصمیم نمی‌گیرند. WHERE تنها TRUE را انتخاب می‌کند و CHECK برای نتیجهٔ FALSE مانع درج یا تغییر می‌شود.

### AND، OR و NOT با دادهٔ نامعلوم

| A | B | A AND B | A OR B |
|---|---|---|---|
| TRUE | TRUE | TRUE | TRUE |
| TRUE | FALSE | FALSE | TRUE |
| FALSE | FALSE | FALSE | FALSE |
| TRUE | UNKNOWN | UNKNOWN | TRUE |
| FALSE | UNKNOWN | FALSE | UNKNOWN |
| UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN |

NOT، TRUE و FALSE را معکوس می‌کند و UNKNOWN همچنان UNKNOWN می‌ماند. مثلاً شرط `CustomerID <> 71` سطر با NULL را نمایش نمی‌دهد. اگر کسب‌وکار می‌خواهد سفارش‌های غیر 71 به همراه سفارش‌هایی که مشتری نامشخص دارند نمایش داده شوند، باید این حالت را صریح بنویسیم.

```sql
SELECT OrderID, CustomerID
FROM dbo.Orders
WHERE CustomerID <> 71 OR CustomerID IS NULL;
```

### منطق محمول‌ها و مفهوم «وجود دارد»

«مشتری‌ای که حداقل یک سفارش دارد» یک گزارهٔ وجودی است. SQL برای این مفهوم EXISTS دارد؛ مثلاً در پرسش «آیا مشتری 71 سفارش دارد؟» از نمونهٔ زیر استفاده می‌کنیم.

```sql
SELECT CASE WHEN EXISTS
(
    SELECT 1 FROM dbo.Orders WHERE CustomerID = 71
)
THEN N'سفارش دارد' ELSE N'سفارش ندارد' END AS Answer;
```

EXISTS وجود حداقل یک سطر را می‌سنجد. در درس Subquery کاربرد شرط‌های وجودی و نفی آن‌ها را بیشتر بررسی خواهیم کرد. در Queryهای مرکب نیز این منطق به ما کمک می‌کند قبل از اجرا نتیجهٔ مورد نیاز را دقیق تعریف کنیم.

### مثال تمرینی منطق فیلتر

```sql
SELECT v.StudentId, v.Grade
FROM (VALUES (1,18), (2,0), (3,NULL), (4,20)) AS v(StudentId, Grade)
WHERE v.Grade >= 10;
```

خروجی StudentIdهای 1 و 4 است. نمرهٔ 0 نتیجهٔ FALSE و NULL نتیجهٔ UNKNOWN دارد. اگر سؤال «چه دانشجوهایی هنوز نمره نگرفته‌اند یا مردود شده‌اند؟» باشد، باید شرط `Grade < 10 OR Grade IS NULL` بنویسیم که دانشجوهای 2 و 3 را برمی‌گرداند. این مثال با حداقل اطلاعات نشان می‌دهد چرا شناخت معنای NULL و عملگرها ضروری است.

---

## ۷. SQL، زبان اعلانی در برابر زبان دستوری

SQL به زبان انگلیسی شباهت دارد و واژه‌هایی مثل SELECT، FROM، WHERE، ORDER BY و CREATE معمولاً از روی اسمشان قابل حدس‌اند. Syntax سادهٔ بسیاری از Queryها به شروع یادگیری کمک می‌کند، ولی در مسائل پیچیده باید هم قواعد زبان و هم معنی رابطه‌ها را درک کنیم.

### Imperative (دستوری)

در زبان C# برای فیلتر کردن لیستی از سفارش‌ها به شیوهٔ دستوری، برنامه‌نویس ممکن است چنین بنویسد.

```csharp
var selected = new List<Order>();
foreach (var order in orders)
{
    if (order.CustomerId == 71)
    {
        selected.Add(order);
    }
}
```

در این کد ترتیب گام‌ها شامل ساخت لیست، شروع حلقه، بررسی شرط و افزودن نتیجه توسط برنامه‌نویس تعیین شده است.

### Declarative (اعلانی)

```sql
SELECT OrderID, CustomerID
FROM dbo.Orders
WHERE CustomerID = 71;
```

در SQL می‌گوییم سفارش‌های دارای CustomerID برابر 71 را با دو ستون معین می‌خواهیم. موتور بر اساس داده، ساختار Index، Statistics و تخمین هزینه، روش مناسب خواندن را تصمیم می‌گیرد. ممکن است از Index Seek، Scan، Parallel Plan یا روش دیگری استفاده کند. در C# هم LINQ ساختار اعلانی مشابهی دارد، ولی چگونگی اجرای LINQ به Provider بستگی دارد. LINQ to Objects داده‌های حافظه را پردازش می‌کند، در حالی که EF Core تلاش می‌کند Expression قابل پشتیبانی را به SQL ترجمه کند.

```csharp
var selected = orders.Where(o => o.CustomerId == 71)
                     .Select(o => new { o.OrderId, o.CustomerId });
```

T-SQL امکانات دستوری نیز دارد، مانند WHILE، IF و متغیر. شناخت این امکانات مفید است ولی Query کار با مجموعهٔ سطرها را می‌توان غالباً بدون حلقه‌های دستی حل کرد. مثلاً به جای خواندن همهٔ 830 سفارش در برنامه برای پیدا کردن مشتری 71، می‌توان شرط را در SQL تعریف و فقط نتیجهٔ لازم را از شبکه دریافت کرد.

### Set-based thinking

برای افزایش فرضی هزینهٔ حمل سفارش‌های یک محدوده، می‌توان مجموعهٔ سطرهای واجد شرایط را با یک شرط مشخص کرد. در مرحلهٔ یادگیری بهتر است ابتدا همان مجموعه را به کمک SELECT مشاهده کنیم.

```sql
SELECT OrderID, Freight AS OldFreight,
       Freight * 1.10 AS ProposedFreight
FROM dbo.Orders
WHERE OrderDate >= '20160401' AND OrderDate < '20160501';
```

این SELECT دادهٔ واقعی را تغییر نمی‌دهد و مبلغ پیشنهادی را محاسبه می‌کند. عملیات چندسطرهٔ UPDATE نیز می‌تواند مطابق همین Predicate تعریف شود، ولی برای تغییر واقعی داده باید تراکنش، دامنهٔ شرط و اثر تغییر را بررسی کرد. در این جلسه بیشتر با پرس‌وجوهای خواندنی کار می‌کنیم.

## ۸. گروه‌های دستورات زبان SQL

دستورهای SQL را از نظر نقش به چند خانوادهٔ پرکاربرد تقسیم می‌کنیم.

| گروه | نام کامل | نمونه | وظیفه |
|---|---|---|---|
| DDL | Data Definition Language | CREATE، ALTER، DROP | تعریف و تغییر ساختار اشیا |
| DML | Data Manipulation Language | INSERT، UPDATE، DELETE، MERGE | درج، تغییر و حذف داده |
| DQL (طبقه‌بندی آموزشی رایج) | Data Query Language | SELECT | خواندن و تحلیل داده |
| DCL | Data Control Language | GRANT، REVOKE، DENY | تعریف یا مدیریت مجوزها |
| TCL | Transaction Control Language | BEGIN TRANSACTION، COMMIT، ROLLBACK | واحد تغییر و کنترل تراکنش |

در بسیاری از منابع، SELECT نیز زیرمجموعهٔ DML است چون به پرس‌وجو و کار با داده مربوط است. CREATE/ALTER/DROP برای ساختار اشیا در دستهٔ DDL قرار می‌گیرند. SQL Server ویژگی‌های اختصاصی مانند DENY را در کنار قواعد استاندارد مجوز دارد.

### CRUD در برنامهٔ فروشگاه

| عملیات برنامه | دستور نمونه | مثال |
|---|---|---|
| Create | INSERT | ثبت سفارش جدید |
| Read | SELECT | مشاهدهٔ سفارش‌های مشتری |
| Update | UPDATE | اصلاح وضعیت سفارش |
| Delete | DELETE | حذف سبد موقت طبق قاعده |

Create در CRUD به ایجاد **رکورد داده** اشاره دارد؛ CREATE TABLE برای تعریف **ساختار** است. در پروژهٔ C# وقتی API ایجاد مشتری فراخوانی می‌شود، برنامه معمولاً یک INSERT روی جدول موجود انجام می‌دهد، نه CREATE DATABASE یا CREATE TABLE. تفکیک این مفاهیم به طراحی درست لایهٔ داده کمک می‌کند.

### ارتباط با جامعیت و افزونگی

RDBMS امکانات تعریف ساختار، Constraints، رابطه‌ها و تراکنش را فراهم می‌کند. با نرمال‌سازی می‌توان افزونگی نامطلوب را کاهش داد. اگر نام مشتری در یک جدول جدا و سفارش‌ها از طریق CustomerID مرتبط باشند، یک Query می‌تواند اطلاعات مورد نیاز را هنگام خواندن ترکیب کند. خود SQL تضمین نمی‌کند طراحی یک جدول نرمال باشد؛ این مسئولیت طراحی، تعریف قیود و رویه‌های درست تغییر داده است.

---

## ۹. ساختار کامل نمونهٔ SELECT و اجزای دستور

کلمات SELECT، FROM و WHERE اجزای دستوری‌اند. نام Table و Column با توجه به Metadata پایگاه داده معنا پیدا می‌کنند. مقادیر literal مانند عدد 100 یا رشتهٔ `N'تهران'` دادهٔ ثابت هستند. Expression می‌تواند محاسبه، تابع یا ترکیب ستون‌ها باشد.

```sql
SELECT CustomerID, City, ContactName
FROM TrainingSalesDb.dbo.Customers
WHERE CustomerID > 80;
```

در منابع آموزشی Microsoft ممکن است مثال مشابه زیر را در دیتابیس نمونهٔ AdventureWorks ببینی.

```sql
-- Example for AdventureWorks, if installed under this database name:
-- SELECT BusinessEntityID, PersonType, NameStyle
-- FROM AdventureWorks.Person.Person
-- WHERE BusinessEntityID > 100;
```

در نسخه‌های رایج AdventureWorks، جدول Person در Schema `Person` قرار دارد. برای اجرای واقعی مثال باید نام Database نصب‌شده را مطابق محیط خود مشخص کنیم. در مسیر این کلاس، TrainingSalesDb دادهٔ مشترک مورد نیاز را فراهم می‌کند و مثال‌های اصلی به AdventureWorks وابسته نیستند.

| جزء | مفهوم | نمونه |
|---|---|---|
| SELECT | تعیین ستون و Expression خروجی | CustomerID, City |
| FROM | تعیین منبع سطرها | TrainingSalesDb.dbo.Customers |
| WHERE | تعریف Predicate برای انتخاب سطر | CustomerID > 80 |
| ORDER BY | مشخص کردن ترتیب خروجی | CustomerID DESC |

شکل گسترده‌تر SELECT برای مرور به صورت زیر است. بخش‌های داخل براکت در نمایش Syntax اختیاری هستند؛ در اجرای واقعی آن براکت‌های مستندسازی نوشته نمی‌شوند.

```text
SELECT [ALL | DISTINCT] [TOP (expression) [PERCENT] [WITH TIES]]
       select_list
[INTO new_table]
[FROM table_source]
[WHERE search_condition]
[GROUP BY group_by_expression]
[HAVING search_condition]
[ORDER BY order_expression [ASC | DESC]]
```

### SELECT در مسئلهٔ پیچیدهٔ فروش روزانه

یک گزارش روزانه به ازای هر مشتری ممکن است به CustomerID، تاریخ، مبلغ جمع سفارش‌ها و اولین شناسهٔ سفارش در آن روز نیاز داشته باشد. مفهوم تصویر یک Query بزرگ با SUM، MIN و GROUP BY، سپس استفاده از نتیجهٔ آن در عملیات MERGE برای به‌روزرسانی یا درج جدول گزارش است. برای درک آن مسئله را به دو گام تقسیم می‌کنیم: ابتدا جدول یا نتیجهٔ تجمیعی را می‌سازیم، سپس در صورت نیاز آن را با دادهٔ هدف تطبیق می‌دهیم. در این جلسه فقط خروجی خواندنی را نمایش می‌دهیم.

```sql
SELECT CustomerID,
       CAST(OrderDate AS date) AS OrderDay,
       SUM(Freight) AS DailyFreight,
       MIN(OrderID) AS FirstOrderID
FROM dbo.Orders
GROUP BY CustomerID, CAST(OrderDate AS date)
ORDER BY CustomerID, OrderDay;
```

در دیتابیس تمرین، Freight مبلغ حمل است، بنابراین SUM(Freight) مجموع مبلغ حمل روزانه را محاسبه می‌کند. برای فروش واقعی کالاها باید Quantity در OrderDetails، UnitPrice تاریخی و Discount و تعریف مبلغ خالص را بررسی کنیم. MIN(OrderID) کوچک‌ترین شناسه در گروه است و لزوماً با اولین زمان سفارش برابر نیست، مگر ترتیب ID طبق قواعد داده با زمان ثبت سازگار باشد. MERGE یک دستور تغییر داده است که منبع و هدف را با شرط ON تطبیق می‌دهد و می‌تواند در شرایط تعیین‌شده اقدام متفاوتی انجام دهد؛ طراحی آن نیازمند توجه به یکتایی منبع، تراکنش و هم‌زمانی است و در درس تغییر داده تکمیل می‌شود.

### Logical Processing Order

در محدودهٔ Queryهای این جلسه، ترتیب منطقی ساده به این شکل است.

```text
FROM -> WHERE -> SELECT -> DISTINCT -> ORDER BY -> TOP
```

اگر JOIN، ON، GROUP BY و HAVING هم داشته باشیم، ترتیب کامل‌تر را در [جلسهٔ دوم](session-02.md) دیده‌ایم. جایگاه TOP در متن قبل از select list است ولی انتخاب سطرها بر اساس ORDER BY تعریف‌شده رخ می‌دهد. Optimizer می‌تواند برای کارایی از Plan فیزیکی معادل استفاده کند. برای نمونه ممکن است بدون اجرای Sort جدا، اطلاعات را از Index دارای ترتیب مناسب بخواند.

### SELECT بدون جدول

```sql
SELECT 5 * 4 AS Result, N'سلام' AS Message;
```

SQL Server برای این Query یک سطر با نتیجهٔ 20 و متن سلام برمی‌گرداند و FROM لازم نیست. SELECT برای بازیابی دادهٔ Table و همچنین محاسبهٔ Expression، فراخوانی Function و تولید Result Set کاربرد دارد.

---

## ۱۰. FROM و منابع داده

FROM مشخص می‌کند Query از کجا دادهٔ خود را دریافت کند. منبع می‌تواند Table، View، Table Expression، مجموعهٔ VALUES، Function جدولی یا ترکیب چند منبع با Join باشد.

```sql
SELECT OrderID, CustomerID, EmployeeID, OrderDate
FROM dbo.Orders;
```

خروجی این Query همهٔ 830 سفارش اولیه را با چهار ستون نمایش می‌دهد. اگر همهٔ ستون‌ها لازم باشد می‌توان `SELECT *` نوشت، ولی هنگام برنامه‌نویسی و تهیهٔ گزارش معمولاً فهرست صریح Project بهتر است تا قرارداد خروجی روشن بماند.

### نام مستعار Table (Alias)

```sql
SELECT o.OrderID, o.CustomerID
FROM dbo.Orders AS o;
```

o یک نام در Scope همین Query است. در JOIN چند Table ممکن است ستون CustomerID داشته باشند؛ Alias مشخص می‌کند ستون از کدام منبع می‌آید. پس از تعریف Alias، استفاده از نام پایهٔ جدول به‌عنوان Qualifier در همان Query ممکن است با خطای Binding مواجه شود. برای مثال `SELECT Orders.OrderID FROM dbo.Orders AS o` به جای `o.OrderID` نام مناسبی برای منبع Alias شده نیست. استفاده از AS در Alias جدول اختیاری است ولی خوانایی دارد.

### نام کامل اشیا و بخش‌های آن

```text
[ServerName].[DatabaseName].[SchemaName].[ObjectName]
```

| شکل | نمونه | نحوهٔ حل نام |
|---|---|---|
| چهار‌بخشی | [ReportingServer].[SalesArchive].[dbo].[Orders] | نام Linked Server پیکربندی‌شده و دیتابیس/Schema/شیء مقصد |
| سه‌بخشی | TrainingSalesDb.dbo.Orders | دیتابیس مشخص در Instance جاری |
| دوبخشی استاندارد | dbo.Orders | Schema مشخص در Database جاری |
| همراه با حذف Schema | TrainingSalesDb..Orders | Database صریح، Schema طبق قواعد حل نام؛ قابل ابهام |
| تک‌بخشی | Orders | Database جاری و Schema پیش‌فرض یا dbo طبق قواعد نام‌گذاری |

چهاربخشی معمولاً برای Linked Server استفاده می‌شود؛ نام Server در این جایگاه به تنهایی موجب اتصال خودکار به یک میزبان تازه نمی‌شود. باید Linked Server، Provider، تنظیم امنیت و مجوز اتصال از قبل تعریف شده باشند. Query راه دور می‌تواند نیازمند انتقال داده و هزینهٔ شبکه باشد. [راهنمای Linked Server](https://learn.microsoft.com/en-us/sql/relational-databases/linked-servers/create-linked-servers-sql-server-database-engine)

### آزمایش نام سه‌بخشی و دو‌بخشی

```sql
USE master;
GO
SELECT DB_NAME() AS CurrentDatabase;
SELECT OrderID, CustomerID FROM TrainingSalesDb.dbo.Orders;
GO
USE TrainingSalesDb;
GO
SELECT OrderID, CustomerID FROM dbo.Orders;
```

کوئری اول در زمینهٔ master اجرا می‌شود ولی مسیر سه‌بخشی منبع را صریحاً TrainingSalesDb مشخص کرده است. کوئری دوم پس از USE در Database مناسب اجرا می‌شود. هویت حساب جاری باید برای منبع مجوز داشته باشد. اجرای `SELECT * FROM dbo.Orders` در master معمولاً خطا خواهد داشت چون Table مورد نظر در آن Database نیست.

`TrainingSalesDb..Orders` دارای جای خالی Schema است. در بسیاری از Queryها ممکن است dbo.Orders را پیدا کند ولی انتخاب صریح dbo برای خوانایی و کنترل رفتار بهتر است؛ Schema پیش‌فرض User می‌تواند Sales باشد و همان نام در آن نیز وجود دارد.

### Identifier دارای فاصله و کاراکتر ویژه

در اسکریپت نخست جلسه، جدولی با نام `Order Details` برای نمایش مفهوم Delimited Identifier ایجاد می‌شود. در مثال آموزشی خود از نامی استفاده می‌کنیم که با OrderDetails واقعی تداخل نداشته باشد.

```sql
USE TrainingSalesDb;
GO
CREATE TABLE dbo.[Order Details Demo04]
(
    ID int NOT NULL
);
INSERT INTO dbo.[Order Details Demo04] (ID) VALUES (1), (2);
SELECT ID FROM dbo.[Order Details Demo04] ORDER BY ID;
GO
```

براکت نام چندبخشی داخل یک Identifier را مشخص می‌کند. `[Order Details Demo04]` یک نام شیء واحد است و کلمات آن به عنوان Tokenهای جدا خوانده نمی‌شوند. اگر نام Schema جدا است، برای هر بخش به صورت خودش Delimiter قرار می‌دهیم. `[dbo].[Order Details Demo04]` درست است؛ `[dbo.Order Details Demo04]` یک Identifier با نقطه در نام است و معنای دوبخشی معمول را ندارد.

برای بررسی وجود جدول در نسخه‌های قدیمی‌تر و حذف نمونهٔ آموزشی:

```sql
IF OBJECT_ID(N'dbo.[Order Details Demo04]', N'U') IS NOT NULL
    DROP TABLE dbo.[Order Details Demo04];
GO
```

نوع U در OBJECT_ID نمایانگر User Table است. معادل از SQL Server 2016 به بعد چنین است.

```sql
DROP TABLE IF EXISTS dbo.[Order Details Demo04];
```

این دو مثال روش‌های جایگزین برای حذف خود جدول کوچک ساخته‌شده در تمرین‌اند. OBJECT_ID ممکن است در نبود Metadata Visibility نیز NULL برگرداند. DROP TABLE داده‌ها و ساختار شیء را حذف می‌کند و انتخاب نام دقیق Schema حیاتی است.

## ۱۱. SCHEMA، سازمان‌دهی اشیا و دسترسی‌ها

Schema در یک Database فضای نامی از اشیا مانند جدول، View، Procedure و Function است. یک شیء معمولاً به یک Schema تعلق دارد و نام کاملش در محیط همان Database مشخص است. دو جدول هم‌نام می‌توانند در دو Schema مختلف وجود داشته باشند.

```text
TrainingSalesDb
    dbo
      Customers / Orders / OrderDetails / Products
    Sales
      Customers / Orders / OrderDetails
    HR
      Employees
    Production
      Products / Suppliers
    Stats
```

Schema از نظر معنای مسئولیت می‌تواند مرتبط با یک حوزهٔ عملیاتی باشد. مثلاً Sales برای اطلاعات فروش، HR برای کارمندان، Inventory برای انبار. Schema ساختار منطقی است؛ Filegroup محل تخصیص فایل و ساختار فیزیکی را مدیریت می‌کند. انتخاب نام Schema به تنهایی فایل یا پوشهٔ فیزیکی جدا ایجاد نمی‌کند.

### Schema پیش‌فرض و مالک

`dbo` یکی از Schemaهای رایج و پیش‌فرض بسیاری از Userهاست. هر User می‌تواند Default Schema خاصی داشته باشد. Default Schema برای حل نام‌های یک‌بخشی و ایجاد برخی اشیای بدون Schema صریح به کار می‌رود، در حالی که مالک Schema می‌تواند Principal دیگری باشد. داشتن Schema پیش‌فرض Sales به User مجوز خودکار SELECT روی تمام جدول‌های Sales نمی‌دهد. مجوزها مستقل از Default Schema کنترل می‌شوند.

```sql
SELECT SCHEMA_NAME() AS DefaultSchema;
SELECT schema_id, name, principal_id FROM sys.schemas ORDER BY name;
```

SCHEMA_NAME بدون آرگومان Schema پیش‌فرض جاری را می‌خواند. sys.schemas فهرست Schemaها و Principal مالک را ارائه می‌دهد. برای مشاهدهٔ Default Schema کاربران نیز:

```sql
SELECT name, type_desc, default_schema_name
FROM sys.database_principals
WHERE name IN (N'dbo', N'TrainingReader');
```

User آموزشی TrainingReader بدون Login و با Default Schema برابر Sales ایجاد شده است. این مورد برای فهم تفاوت Schema پیش‌فرض و نام دوبخشی مناسب است و به معنی ایجاد Login قابل ورود برای کاربران بیرونی نیست.

### آزمایش جدول هم‌نام، اسکریپت دوم جلسه

در این آزمایش Demo04 و dbo هر کدام جدولی با نام `TblSession04` دارند. پیش از ایجاد، می‌توان وجود Schema را دید. اگر این Schema از اجرای قبلی وجود دارد، علت را بررسی کن؛ برای حذف Schema باید ابتدا اشیای آن حذف شوند.

```sql
SELECT SCHEMA_ID(N'Demo04') AS SchemaId;
GO
CREATE SCHEMA Demo04 AUTHORIZATION dbo;
GO
CREATE TABLE Demo04.TblSession04 (ID int NOT NULL);
GO
```

ابتدا فقط Table داخل Demo04 ایجاد شده است. اگر Default Schema کاربر dbo باشد، اجرای نام یک‌بخشی زیر ممکن است Invalid object name بدهد.

```sql
-- Intentional name-resolution error when no table exists in the default schema or dbo:
-- SELECT * FROM TblSession04;
```

با نام دوبخشی منبع را دقیق مشخص می‌کنیم.

```sql
INSERT INTO Demo04.TblSession04 (ID) VALUES (1),(2),(3),(4),(5);
SELECT ID FROM Demo04.TblSession04 ORDER BY ID;
GO
CREATE TABLE dbo.TblSession04 (ID int NOT NULL);
GO
INSERT INTO dbo.TblSession04 (ID) VALUES (100),(200),(300),(400),(500);
SELECT ID FROM dbo.TblSession04 ORDER BY ID;
SELECT ID FROM Demo04.TblSession04 ORDER BY ID;
```

| منبع | مقدارهای ID |
|---|---|
| Demo04.TblSession04 | 1, 2, 3, 4, 5 |
| dbo.TblSession04 | 100, 200, 300, 400, 500 |

اگر Default Schema جاری dbo باشد، `SELECT ID FROM TblSession04` به dbo.TblSession04 حل می‌شود. هر دو جدول به صورت مستقل وجود دارند. Schema فلش یا پوشهٔ نمایش در SSMS فقط به فهم سازمان‌دهی کمک می‌کند. تغییر دادهٔ هر جدول مستقیماً روی معنای شیء دیگر اثر ندارد.

### مشاهدهٔ Schema جدول با Metadata

```sql
SELECT TABLE_CATALOG, TABLE_SCHEMA, TABLE_NAME, TABLE_TYPE
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_NAME = N'TblSession04';
```

دو سطر از TABLE_SCHEMA متفاوت می‌بینیم. برای اطلاعات مربوط به ObjectID نیز می‌توان از Catalog View جدید استفاده کرد.

```sql
SELECT t.object_id, s.name AS SchemaName, t.name AS TableName
FROM sys.tables AS t
JOIN sys.schemas AS s ON s.schema_id = t.schema_id
WHERE t.name = N'TblSession04';
```

ObjectID دو جدول متفاوت است. اگر نام بدون Schema در OBJECT_ID استفاده شود، نتیجه می‌تواند وابسته به زمینهٔ User باشد. `sys.tables` و سایر Catalog Viewها فقط اطلاعات قابل مشاهده برای هویت جاری را نشان می‌دهند.

### مجوز در سطح Schema

در یک سامانهٔ آموزشی ممکن است بخواهیم گروه گزارش‌گیر Sales فقط جدول‌ها و Viewهای فروش را بخواند. مدیریت تک‌تک مجوزها با بزرگ شدن تعداد اشیا دشوار می‌شود. می‌توان یک Role ایجاد کرد و روی Schema مجوز خواندن تعیین نمود. مثال مستقل زیر منطق این کار را روی Demo04 نشان می‌دهد. اجرای این تمرین نیازمند مجوز مدیریت کاربران و نقش‌ها در Database آزمایشی است؛ پس از مشاهده، تراکنش را Rollback می‌کنیم تا نقش آزمایشی باقی نماند.

```sql
BEGIN TRANSACTION;
CREATE ROLE Demo04Readers;
GRANT SELECT ON SCHEMA::Demo04 TO Demo04Readers;

-- Optional: map a development-only user to the role.
-- ALTER ROLE Demo04Readers ADD MEMBER TrainingReader;

SELECT name, type_desc
FROM sys.database_principals
WHERE name = N'Demo04Readers';
ROLLBACK TRANSACTION;
```

`SCHEMA::Demo04` هدف مجوز را سطح Schema مشخص می‌کند، نه یک Table خاص. این Grant می‌تواند روی اشیای قابل انتخاب فعلی و آیندهٔ همان Schema اثر بگذارد. مجوزهای مؤثر کاربر می‌توانند از Roleهای متعدد، سطح Database، Schema، شیء یا استثناهای دیگر ناشی شوند. REVOKE مجوز صریح را برمی‌دارد و DENY می‌تواند در بسیاری از حالات یک مجوز به‌ارث‌رسیده را رد کند. ترتیب و استثناهای Security در SQL Server جزئیات بیشتری دارند که در درس تخصصی بررسی می‌شوند.

### حذف Demoهای ساختاری بعد از تمرین

```sql
DROP TABLE IF EXISTS Demo04.TblSession04, dbo.TblSession04;
GO
DROP SCHEMA IF EXISTS Demo04;
GO
```

DROP SCHEMA فقط زمانی موفق می‌شود که Schema اشیای وابستهٔ مانع حذف نداشته باشد. اگر Schema مورد استفادهٔ بخش‌های دیگر باشد، نباید آن را صرفاً برای اجرای مجدد نمونه حذف کرد. این دستورها فقط برای دو جدول Demo و Schema ساخته‌شده در این تمرین هستند. نام Logical Database، Schema، Table و Filegroup را در ذهن جدا نگه دار.

---

## ۱۲. DISTINCT، حذف تکرار از Result Set

در SQL Server پیش‌فرض SELECT برابر ALL است. ALL به موتور می‌گوید تکرار سطرها را حفظ کند. DISTINCT روی مجموعهٔ ستون‌های موجود در SELECT list اعمال می‌شود و هر ترکیب یکتای مقادیر را یک بار در خروجی نشان می‌دهد.

```sql
SELECT ALL EmployeeID FROM dbo.Orders WHERE CustomerID = 71;

SELECT EmployeeID FROM dbo.Orders WHERE CustomerID = 71;
```

دو Query بالا از نظر معنا معادل‌اند. در دادهٔ اولیه، مشتری 71 تعداد 31 سفارش دارد. هر سطر اطلاعات یکی از آن سفارش‌هاست، بنابراین حتی اگر چند سفارش متعلق به کارمند یکسان باشند، SELECT ALL همه را برمی‌گرداند.

### DISTINCT روی یک ستون، اسکریپت سوم جلسه

```sql
SELECT DISTINCT EmployeeID
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY EmployeeID;
```

در فایل دادهٔ اولیه، 31 سفارش مشتری 71 توسط 9 کارمند متفاوت ثبت شده‌اند. جدول زیر فراوانی سفارش هر کارمند را نشان می‌دهد و به ما کمک می‌کند تکرارها را درک کنیم.

| EmployeeID | تعداد سفارش‌های مشتری 71 |
|---:|---:|
| 1 | 6 |
| 2 | 4 |
| 3 | 2 |
| 4 | 4 |
| 5 | 3 |
| 6 | 4 |
| 7 | 3 |
| 8 | 4 |
| 9 | 1 |

حاصل SELECT DISTINCT تنها شناسه‌های 1 تا 9 است، هر شناسه یک بار. ترتیب 1 تا 9 به دلیل ORDER BY درخواست شده است. اگر ORDER BY وجود نداشته باشد، موتور می‌تواند نتیجهٔ همان مجموعه را با ترتیب دیگری برگرداند. DISTINCT عملیات حذف تکرار در Result Set است و دادهٔ ذخیره‌شده در Orders را تغییر نمی‌دهد.

### مثال ردگیری قدم‌به‌قدم

فرض کن از کل دادهٔ مشتری 71 فقط پنج سفارش زیر را به عنوان نمونهٔ ذهنی بررسی کنیم.

| OrderID | EmployeeID | OrderYear |
|---:|---:|---:|
| 10393 | 1 | 2014 |
| 10612 | 1 | 2015 |
| 10713 | 1 | 2015 |
| 10398 | 2 | 2014 |
| 10657 | 2 | 2015 |

اگر SELECT EmployeeID بنویسیم، نتیجه می‌تواند 1، 1، 1، 2، 2 باشد. اگر DISTINCT EmployeeID باشد، تنها 1 و 2 باقی می‌مانند. اگر DISTINCT روی EmployeeID و OrderYear اعمال شود، جفت (1,2015) فقط یک بار نمایش داده می‌شود ولی جفت (1,2014) سطر دیگری است. در این نمونه چهار ترکیب متمایز داریم.

### DISTINCT روی چند ستون

```sql
SELECT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY EmployeeID, OrderYear;
```

YEAR از datetime بخش سال را استخراج می‌کند. بدون DISTINCT تعداد سطرهای Query همچنان 31 خواهد بود. اکنون یکتایی را روی ترکیب دو مقدار اعمال می‌کنیم.

```sql
SELECT DISTINCT EmployeeID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY EmployeeID, OrderYear;
```

خروجی محاسبه‌شده از دادهٔ نمونه 16 سطر دارد.

| EmployeeID | OrderYear |
|---:|---:|
| 1 | 2014 |
| 1 | 2015 |
| 1 | 2016 |
| 2 | 2014 |
| 2 | 2015 |
| 2 | 2016 |
| 3 | 2015 |
| 4 | 2015 |
| 4 | 2016 |
| 5 | 2015 |
| 6 | 2015 |
| 6 | 2016 |
| 7 | 2015 |
| 7 | 2016 |
| 8 | 2015 |
| 9 | 2014 |

کارمند شمارهٔ 1 سه سطر دارد، چون در سه سال متفاوت سفارش ثبت کرده است. DISTINCT به این معنا نیست که فقط ستون اول یکتا شود. تمام ستون‌های SELECT در معیار یکتایی شرکت می‌کنند. این موضوع یکی از رایج‌ترین منابع سوءبرداشت است.

### مقایسهٔ سه سؤال بسیار نزدیک

| Query | Grain خروجی | تعداد سطر در دادهٔ اولیه برای CustomerID=71 |
|---|---|---:|
| SELECT EmployeeID | یک سفارش | 31 |
| SELECT DISTINCT EmployeeID | یک کارمند | 9 |
| SELECT DISTINCT EmployeeID, YEAR(OrderDate) | یک کارمند در یک سال | 16 |
| SELECT DISTINCT OrderID, EmployeeID | یک سفارش | 31 |

در حالت آخر، چون هر OrderID اولیه یکتا است، تمام ترکیب‌ها یکتا خواهند بود. افزودن OrderID به DISTINCT برای هدف یافتن فهرست یکتای کارمندان نتیجه را تغییر می‌دهد.

### DISTINCT و NULL

```sql
SELECT DISTINCT v.Region
FROM (VALUES (N'شمال'), (N'شمال'), (NULL), (NULL), (N'جنوب')) AS v(Region);
```

خروجی سه مقدار متفاوت مطابق مقایسهٔ رشته‌ای دارد: شمال، جنوب و NULL. در حذف تکرار SELECT DISTINCT، NULLهای هم‌جایگاه به عنوان یک گروه در نظر گرفته می‌شوند. در عین حال در WHERE مقایسهٔ NULL = NULL نتیجهٔ UNKNOWN دارد. این دو رفتار مربوط به دو عملیات متفاوت‌اند. COUNT(DISTINCT Region) تعداد مقادیر متمایز غیر NULL را می‌شمارد، یعنی در این داده 2، در حالی که SELECT DISTINCT Region سه سطر می‌دهد.

### Collation و یکتایی متن

فرض کنیم دو مقدار انگلیسی `Ali` و `ali` داریم. در Collation با Case Insensitivity (CI) ممکن است به عنوان مقدار برابر در DISTINCT شناخته شوند و تنها یک مقدار خروجی دیده شود. در Collation با CS هر دو مقدار می‌توانند باقی بمانند. همین ملاحظات در حروف عربی و فارسی، Accent، Unicode و فاصله‌های پایانی نیز ممکن است اثر داشته باشد. هنگام استخراج فهرست یکتای شهر یا نام، کیفیت داده و قواعد Collation را بشناس.

### COUNT(DISTINCT) در برابر SELECT DISTINCT

```sql
SELECT COUNT(*) AS OrdersCount,
       COUNT(DISTINCT EmployeeID) AS UniqueEmployees
FROM dbo.Orders
WHERE CustomerID = 71;
```

خروجی یک سطر با OrdersCount=31 و UniqueEmployees=9 خواهد بود. Query بالا فهرست کارمندان را نمی‌دهد بلکه تعداد آن‌ها را محاسبه می‌کند. برای شمارش جفت کارمند-سال در SQL Server از یک Table Expression استفاده می‌کنیم:

```sql
SELECT COUNT(*) AS EmployeeYearCount
FROM
(
    SELECT DISTINCT EmployeeID, YEAR(OrderDate) AS OrderYear
    FROM dbo.Orders
    WHERE CustomerID = 71
) AS employeeYears;
```

نتیجه 16 است. در T-SQL معمول SQL Server، دستور `COUNT(DISTINCT EmployeeID, YEAR(OrderDate))` برای چند Expression به این شکل معتبر نیست. اتصال رشته‌ای تصنعی دو مقدار برای شمارش نیز ممکن است برخورد یا ابهام ایجاد کند. بهتر است ابتدا ترکیب واقعی ستون‌ها را یکتا کنیم.

### مسائل متداول استفاده از DISTINCT

اگر دو مشتری نام خانوادگی یکسان دارند و هدف گزارش «تعداد مشتریان» است، DISTINCT روی نام ممکن است دو موجودیت متفاوت را به یک مقدار تبدیل کند. اگر Join باعث چند برابر شدن مبلغ سفارش شود، DISTINCT روی مبلغ نیز ممکن است دو مبلغ واقعی و مساوی را ادغام کند. پیش از حذف تکرار باید بدانیم چه ویژگی‌هایی هویت Grain خروجی را تعیین می‌کنند.

تصور کن دو سفارش متفاوت هر کدام Freight=100 دارند. مجموع درست هزینهٔ حمل 200 است. `SUM(DISTINCT Freight)` فقط 100 را جمع می‌کند چون مقدار مبلغ تکراری است. این کار معنای سؤال را عوض می‌کند و راه‌حل عمومی حذف سطرهای اضافی نیست. برای اصلاح گزارش باید رابطه‌ها و Grain را بررسی کنیم.

### DISTINCT از دید Execution Plan

برای حذف تکرار، موتور می‌تواند از Hash Aggregate، Stream Aggregate یا Distinct Sort بهره بگیرد. اگر Index مناسب از قبل داده را با کلیدهای یکتا یا ترتیب مناسب فراهم کند، Optimizer شاید مسیر سبک‌تری انتخاب کند. DISTINCT روی ستون‌های عریض یا تعداد زیادی سطر ممکن است به حافظه و CPU بیشتر یا Sort/Hash و Spill در tempdb نیاز داشته باشد. از DISTINCT برای برآوردن معنای خروجی استفاده می‌کنیم و سپس کارایی را ارزیابی می‌کنیم.

در SSMS کلید Ctrl+M را برای Actual Execution Plan فعال کن و SELECT ساده در برابر SELECT DISTINCT را اجرا کن. اپراتورهای دو Plan را مقایسه کن؛ روی دادهٔ کوچک ممکن است تفاوت زمان محسوس نباشد. خلاصهٔ مهم، تفاوت Shape نتیجه و هزینهٔ تخمینی است. اگر می‌خواهی فقط یک فهرست شهرها داشته باشی، SELECT DISTINCT City طبیعی و خوانا است.

---

## ۱۳. چالش DISTINCT همراه ORDER BY

در حالت SELECT معمولی می‌توان روی ستونی از منبع که در خروجی نیست مرتب کرد.

```sql
SELECT FirstName, LastName, State
FROM dbo.Employees
ORDER BY EmployeeID;
```

ORDER BY می‌تواند EmployeeID را برای تعیین ترتیب استفاده کند، حتی اگر EmployeeID در نتیجه نمایش داده نشود. هر سطر منبع هنوز هویت و مقدار EmployeeID خود را دارد. حال فرض کن فقط Stateهای متمایز را می‌خواهیم.

```sql
SELECT DISTINCT State FROM dbo.Employees;
```

دادهٔ نمونه دارای 9 کارمند در دو استان تهران و البرز است. پس مجموعهٔ نتیجه دو مقدار استان خواهد بود، ولی ترتیب آن تضمین نشده است.

```sql
SELECT DISTINCT State, EmployeeID
FROM dbo.Employees
ORDER BY EmployeeID;
```

این Query دارای 9 سطر است، زیرا EmployeeID در دادهٔ نمونه برای هر کارمند متفاوت است. ترکیب State و EmployeeID یکتاست. ترتیب توسط EmployeeID تعیین شده و استان یک بار برای هر کارمند مربوطه تکرار می‌شود.

### چرا این Query خطا دارد؟

```sql
-- Intentionally invalid in SQL Server:
-- SELECT DISTINCT State
-- FROM dbo.Employees
-- ORDER BY EmployeeID;
```

SQL Server پیام `ORDER BY items must appear in the select list if SELECT DISTINCT is specified` را می‌دهد. پس از DISTINCT روی State، سطر تهران نمایندهٔ چند کارمند با IDهای متفاوت و سطر البرز نمایندهٔ گروه دیگری است. موتور باید بداند EmployeeID کدام کارمند قرار است معیار ترتیب استان تهران باشد. در نتیجه مرتب‌سازی به این شکل ابهام دارد و SQL Server آن را نمی‌پذیرد.

### سه راه متناسب با سه خواسته

**خواستهٔ ۱: فهرست استان‌ها بر اساس نام استان**

```sql
SELECT DISTINCT State FROM dbo.Employees ORDER BY State;
```

دو سطر داریم. Collation ترتیب متن را تعیین می‌کند.

**خواستهٔ ۲: نمایش همهٔ کارکنان و استان، مرتب با شناسهٔ کارمند**

```sql
SELECT EmployeeID, State FROM dbo.Employees ORDER BY EmployeeID;
```

خروجی در دادهٔ نمونه 9 سطر است. افزودن DISTINCT در این حالت با فرض یکتایی کارمند معمولاً بی‌اثر است.

**خواستهٔ ۳: فهرست استان‌ها به ترتیب کمترین شناسهٔ کارمند مربوط**

```sql
SELECT State, MIN(EmployeeID) AS FirstEmployeeID
FROM dbo.Employees
GROUP BY State
ORDER BY FirstEmployeeID, State;
```

بر اساس دادهٔ اولیه، تهران با FirstEmployeeID=1 و البرز با FirstEmployeeID=5 نمایش داده می‌شود. حالا معیار ترتیب برای هر استان یک مقدار مشخص است. اگر بخواهیم تنها نام استان در نمایش نهایی دیده شود، می‌توانیم نتیجهٔ تجمیع را در یک Table Expression قرار دهیم.

```sql
SELECT State
FROM
(
    SELECT State, MIN(EmployeeID) AS FirstEmployeeID
    FROM dbo.Employees
    GROUP BY State
) AS stateGroups
ORDER BY FirstEmployeeID, State;
```

چون Query بیرونی DISTINCT ندارد و Table Expression به ازای هر استان یک سطر تعریف کرده، معیار FirstEmployeeID در منبع موجود است و ترتیب مشخص می‌ماند. این راه‌حل نوع مسئله را شفاف می‌کند: یک استان در هر سطر با یک معیار تعریف‌شده برای ترتیب.

---

## ۱۴. TOP، محدود کردن تعداد سطرهای خروجی

TOP در T-SQL برای دریافت تعداد یا درصد معینی از سطرهای نتیجه به کار می‌رود. قالب اصلی آن چنین است.

```text
SELECT TOP (expression) [PERCENT] [WITH TIES] select_list
FROM table_source
[WHERE search_condition]
[ORDER BY sort_expression]
```

expression در حالت شمارشی به bigint تبدیل می‌شود و در حالت PERCENT یک مقدار عددی درصدی است. استفاده از پرانتز همیشه خواناتر است و برای Expressionها و دستورهای دیگر ضروری است. در برخی نگارش‌های قدیمی SELECT، عدد ثابت بدون پرانتز نیز پذیرفته می‌شود.

### TOP بدون ORDER BY

```sql
SELECT TOP (5) OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders;
```

این Query حداکثر پنج سطر از منبع برمی‌گرداند. چون معیار ORDER BY نداریم، معلوم نیست کدام پنج سفارش انتخاب شوند. ممکن است هنگام اجرای آزمایشی OrderIDهای 10248 تا 10252 را ببینی و با تغییر برنامهٔ اجرا یا ساختار داده نتیجه فرق کند. این رفتار انتخاب تصادفی آماری هم محسوب نمی‌شود؛ تنها ترتیب انتخاب تضمین نشده است.

```sql
SELECT TOP (1000) * FROM dbo.Orders;
```

دادهٔ اولیه 830 سفارش دارد. بنابراین TOP (1000) حداکثر 1000 سطر می‌خواهد و چون فقط 830 سطر موجود است، همهٔ 830 سطر نتیجه می‌شوند. TOP (0) نتیجهٔ خالی با ساختار ستون‌ها می‌دهد. TOP مقدار منفی معتبر برای شمارش نیست. اگر PERCENT استفاده کنیم مقدار در بازهٔ درصدی مجاز باید تعیین شود.

### TOP با ORDER BY، پنج سفارش قدیمی و جدید

```sql
SELECT TOP (5) OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders
ORDER BY OrderDate ASC, OrderID ASC;
```

این Query پنج سفارش قدیمی‌تر را به ترتیب تاریخ و در صورت برابری تاریخ با شناسهٔ کوچک‌تر انتخاب می‌کند. در دادهٔ آغازین، پنج شناسهٔ اول به ترتیب 10248، 10249، 10250، 10251 و 10252 هستند. برای جدیدترین‌ها جهت مرتب‌سازی را تغییر می‌دهیم.

```sql
SELECT TOP (5) OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders
ORDER BY OrderDate DESC, OrderID DESC;
```

خروجی مورد انتظار از دادهٔ اصلی به این شکل است.

| OrderID | OrderDate | CustomerID | EmployeeID |
|---:|---|---:|---:|
| 11077 | 2016-05-06 | 65 | 1 |
| 11076 | 2016-05-06 | 9 | 4 |
| 11075 | 2016-05-06 | 68 | 8 |
| 11074 | 2016-05-06 | 73 | 7 |
| 11073 | 2016-05-05 | 58 | 2 |

تعیین OrderID DESC به‌عنوان معیار دوم، پنج سطر را به شکل قابل پیش‌بینی میان سفارش‌های دارای تاریخ برابر مشخص کرده است. اگر دادهٔ جدید ثبت شود، نتیجه می‌تواند عوض شود ولی معنی Query همان آخرین پنج سفارش طبق معیارهای نوشته‌شده باقی می‌ماند.

### TOP همراه WHERE

```sql
SELECT TOP (5) OrderID, OrderDate, EmployeeID
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY OrderDate DESC, OrderID DESC;
```

ابتدا سفارش‌های مشتری 71 فیلتر می‌شوند. سپس تاریخ و ID ترتیب آن‌ها را تعیین می‌کند و پنج سطر مربوط به خود مشتری انتخاب می‌شوند. از دادهٔ اولیه شناسه‌های 11064، 11031، 11030، 11002 و 10984 را انتظار داریم.

اگر ابتدا پنج سفارش کل فروشگاه را انتخاب کنیم و بعد CustomerID=71 را در Query بیرونی بررسی کنیم، ممکن است هیچ‌یک متعلق به این مشتری نباشد. جایگاه فیلتر به معنی سؤال وابسته است. این مثال را با یک Table Expression می‌توان دید.

```sql
SELECT latest.OrderID, latest.CustomerID
FROM
(
    SELECT TOP (5) OrderID, CustomerID, OrderDate
    FROM dbo.Orders
    ORDER BY OrderDate DESC, OrderID DESC
) AS latest
WHERE latest.CustomerID = 71;
```

در دادهٔ آغازین خروجی دوم خالی است، زیرا در پنج سفارش نهایی کل فروشگاه CustomerID=71 وجود ندارد. Query نخست پنج سطر برای مشتری برمی‌گرداند. این مثال ترتیب منطقی پردازش در Scopeهای جداگانه را نشان می‌دهد.

### TOP و مقدار متغیر

```sql
DECLARE @PageSize int = 3;
SELECT TOP (@PageSize) ProductID, ProductName, UnitPrice
FROM dbo.Products
ORDER BY UnitPrice DESC, ProductID ASC;
```

مقدار @PageSize تعداد سطرهای مورد نیاز را مشخص می‌کند. اگر این مقدار از API دریافت می‌شود، آن را در دامنهٔ مناسب مثل 1 تا 100 طبق نیاز برنامه اعتبارسنجی و با Parameter نوع‌دار ارسال می‌کنیم. به جای اتصال رشته‌های ورودی کاربر به متن SQL، استفاده از Parameter برای جلوگیری از تفسیر داده به عنوان بخشی از دستور مهم است.

## ۱۵. TOP PERCENT، انتخاب بر اساس درصد

```sql
SELECT TOP (5) PERCENT OrderID, OrderDate
FROM dbo.Orders
ORDER BY OrderDate DESC, OrderID DESC;
```

در PERCENT تعداد خروجی از درصد تعداد سطرهای نتیجه محاسبه و در صورت کسری بودن به عدد صحیح بالا گرد می‌شود.

```text
N = 830
Percentage = 5
830 * 5 / 100 = 41.5
CEILING(41.5) = 42
```

بنابراین در دادهٔ اولیه 42 سطر برمی‌گردد. اگر شرط WHERE باعث شود فقط 31 سطر باقی بماند، TOP (5) PERCENT روی همان 31 سطر اعمال می‌شود؛ 31 × 0.05 = 1.55 و نتیجه بدون WITH TIES دو سطر خواهد بود.

```sql
SELECT TOP (5) PERCENT OrderID, OrderDate, EmployeeID
FROM dbo.Orders
WHERE CustomerID = 71
ORDER BY OrderDate DESC, OrderID DESC;
```

به دلیل معیارهای ترتیب، 11064 و 11031 برمی‌گردند. در نمونهٔ اصلی بدون ORDER BY نیز تعداد نتیجه 42 خواهد بود اما عضویت آن سطرها مشخص نیست.

| تعداد سطر منبع | TOP (10) PERCENT | توضیح |
|---:|---:|---|
| 0 | 0 | سطری وجود ندارد |
| 1 | 1 | 0.1 به بالا گرد می‌شود |
| 9 | 1 | 0.9 به بالا گرد می‌شود |
| 20 | 2 | نتیجه صحیح است |
| 21 | 3 | 2.1 به بالا گرد می‌شود |
| 830 | 83 | 83 سطر |

PERCENT نسبت به تعداد کل سطرهای واجد شرایط است و با تغییر تعداد داده، تعداد خروجی تغییر می‌کند. برای داشبوردی که همیشه مثلاً حداکثر پنج نتیجه نشان می‌دهد، TOP (5) مناسب است. برای گزینش گروه بالایی از نظر درصد تعداد رکوردهای واجد شرایط، TOP (5) PERCENT معنا پیدا می‌کند. Percent در اینجا درصد مبلغ فروش یا نسبت سهم از درآمد نیست؛ درصد تعداد سطرهاست. [مرجع TOP](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql)

## ۱۶. WITH TIES، حفظ تمام سطرهای هم‌رتبهٔ مرز

فرض کن مسابقه‌ای داریم که سه نفر اول جایزه می‌گیرند و تمام افرادی که با رتبهٔ سوم امتیاز برابر دارند نیز باید جایزه بگیرند. TOP (3) سه سطر را حداکثر بازمی‌گرداند. WITH TIES باعث می‌شود تمام سطرهایی که مقادیر ORDER BY آن‌ها با آخرین سطر منتخب برابر است حفظ شوند.

| PlayerId | Name | Score |
|---:|---|---:|
| 1 | Sara | 100 |
| 2 | Ali | 95 |
| 3 | Mina | 90 |
| 4 | Reza | 90 |
| 5 | Nima | 90 |
| 6 | Maryam | 85 |

```sql
SELECT TOP (3) WITH TIES v.PlayerId, v.Name, v.Score
FROM (VALUES (1,N'Sara',100), (2,N'Ali',95), (3,N'Mina',90),
             (4,N'Reza',90), (5,N'Nima',90), (6,N'Maryam',85))
     AS v(PlayerId, Name, Score)
ORDER BY v.Score DESC;
```

امتیاز مرز انتخاب 90 است. بنابراین همهٔ رکوردهای 100، 95 و هر سه مورد 90 باقی می‌مانند و تعداد خروجی 5 خواهد بود. سطر 85 حذف می‌شود. WITH TIES تنها در SELECT دارای ORDER BY معتبر است، زیرا بدون معیار ترتیب، تعریف تساویِ مرز مشخص نیست. ترتیب داخلی سطرهای هم‌رتبه اگر معیار دیگری تعریف نشده باشد تضمین ندارد.

### مثال واقعی اسکریپت چهارم جلسه

ابتدا یک فهرست از سفارش‌ها، سپس 15 سفارش آخر را نمایش می‌دهیم.

```sql
SELECT OrderID, OrderDate FROM dbo.Orders;

SELECT TOP (15) OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders ORDER BY OrderDate DESC;
```

در Query دوم برای تاریخ‌های مساوی ممکن است ترتیب داخلی یا عضویت آخرین گروه ثابت نباشد. حال پنج سفارش را همراه تمام سفارش‌های دارای همان تاریخِ مرز انتخاب می‌کنیم.

```sql
SELECT TOP (5) WITH TIES OrderID, OrderDate, CustomerID, EmployeeID
FROM dbo.Orders
ORDER BY OrderDate DESC;
```

در دادهٔ اولیه چهار سفارش در 2016-05-06 و چهار سفارش در 2016-05-05 وجود دارد. بنابراین پنجمین سطر روی تاریخ 2016-05-05 قرار می‌گیرد و **هشت سفارش** برمی‌گردد. مجموعهٔ سطرهای خروجی:

| OrderID | OrderDate | CustomerID | EmployeeID |
|---:|---|---:|---:|
| 11077 | 2016-05-06 | 65 | 1 |
| 11076 | 2016-05-06 | 9 | 4 |
| 11075 | 2016-05-06 | 68 | 8 |
| 11074 | 2016-05-06 | 73 | 7 |
| 11073 | 2016-05-05 | 58 | 2 |
| 11072 | 2016-05-05 | 20 | 4 |
| 11071 | 2016-05-05 | 46 | 1 |
| 11070 | 2016-05-05 | 44 | 2 |

ترتیب نمایش در جدول بالا برای خوانایی بر اساس ID نزولی چیده شده است؛ Query فقط تاریخ را مشخص کرده و ترتیب IDهای داخل هر روز می‌تواند متفاوت باشد.

### تأثیر چند ستون ORDER BY روی Ties

```sql
SELECT TOP (5) WITH TIES OrderID, OrderDate, CustomerID
FROM dbo.Orders
ORDER BY OrderDate DESC, OrderID DESC;
```

اکنون ملاک تساوی ترکیب OrderDate و OrderID است. OrderID در دادهٔ سفارش‌ها یکتاست؛ بنابراین هیچ سطر دیگری نمی‌تواند با پنجمین سطر روی هر دو معیار برابر باشد و نتیجه معمولاً دقیقاً پنج سطر است. اگر هدف کسب‌وکار حفظ همهٔ سفارش‌های هم‌تاریخِ مرز و در عین حال نمایش پایدار IDها باشد، می‌توان انتخاب Ties و مرتب‌سازی نهایی را در دو Scope انجام داد.

```sql
SELECT selected.OrderID, selected.OrderDate, selected.CustomerID
FROM
(
    SELECT TOP (5) WITH TIES OrderID, OrderDate, CustomerID
    FROM dbo.Orders
    ORDER BY OrderDate DESC
) AS selected
ORDER BY selected.OrderDate DESC, selected.OrderID DESC;
```

این Query هشت سطر را حفظ می‌کند و ترتیب نمایش را بر اساس تاریخ و ID مشخص می‌سازد. ORDER BY بیرونی برای نمایش نهایی است و مجموعهٔ سطرهای منتخب در بخش داخلی را تغییر نمی‌دهد.

### WITH TIES و TOP PERCENT

می‌توان درصد و Ties را نیز ترکیب کرد.

```sql
SELECT TOP (10) PERCENT WITH TIES ProductID, ProductName, UnitPrice
FROM dbo.Products
ORDER BY UnitPrice DESC;
```

جدول اولیه 77 محصول دارد؛ 10 درصد آن 7.7 است که به 8 گرد می‌شود. اگر قیمت محصول هشتم با محصول‌های بعدی مساوی باشد، WITH TIES همهٔ آن‌ها را نیز در نتیجه حفظ می‌کند. برای قیمت مرزی باید به دادهٔ واقعی نگاه کنیم. درصد تعیین‌کنندهٔ ظرفیت اولیه است و WITH TIES می‌تواند تعداد سطرهای نتیجه را افزایش دهد.

### تفاوت TOP WITH TIES با چند مقدار متمایز برتر

فرض کن چهار سفارش در جدیدترین روز ثبت شده‌اند و چهار سفارش در روز بعدی. TOP (5) WITH TIES در این داده دو تاریخ متمایز را پوشش می‌دهد. اگر سؤال «پنج تاریخ اخیر که در آن‌ها سفارش ثبت شده» باشد، Grain خروجی تاریخ است و باید ابتدا تاریخ‌های متمایز را انتخاب کنیم.

```sql
SELECT DISTINCT TOP (5) CAST(OrderDate AS date) AS OrderDay
FROM dbo.Orders
ORDER BY OrderDay DESC;
```

با دادهٔ نمونه خروجی تاریخ‌های 2016-05-06، 2016-05-05، 2016-05-04، 2016-05-01 و 2016-04-30 است. اگر تمام سفارش‌های مربوط به پنج روز آخر را بخواهیم، باید تاریخ‌های انتخاب‌شده را به سفارش‌ها مرتبط کنیم. DISTINCT قبل از TOP از نظر منطقی روی خروجی اعمال می‌شود، درست مانند تعیین Grain پیش از محدود کردن تعداد سطرها.

### TOP و ORDER BY در گزارش‌های صفحه‌بندی

برای نمایش صفحهٔ اول می‌توان TOP (10) با ORDER BY قطعی استفاده کرد. وقتی کاربر صفحهٔ دوم را می‌خواهد، لازم است مکان شروع صفحهٔ بعد نیز تعریف شود. OFFSET/FETCH یا Keyset Pagination از راهکارهای رایج هستند و در بخش‌های بعدی Query پردازش خواهند شد. ترتیب قطعی برای جلوگیری از جابه‌جایی غیرقابل پیش‌بینی سطرهای دارای معیار مشابه مهم است. اگر داده بین دو Query تغییر کند، حتی ORDER BY یکتا هم به تنهایی Snapshot یکسانِ تمام درخواست‌های صفحه‌بندی را تضمین نمی‌کند.

FROM و TOP در Query فیزیکی می‌توانند به Optimizer اطلاع دهند که فقط تعداد محدودی از سطرها لازم است. در شرایط مناسب، موتور می‌تواند Index مرتب یا Top N Sort به کار ببرد؛ در Queryهای دیگری ممکن است به اسکن و مرتب‌سازی تعداد زیادی سطر نیاز باشد. بنابراین TOP کم به معنی همواره کم‌هزینه بودن Query نیست.

---

## ۱۷. آزمایشگاه ترکیبی، گزارش‌های واقعی فروشگاه

در هر سناریو ابتدا Grain و معیار را مشخص می‌کنیم، سپس مراحل Query را در یک عبارت ترکیب می‌کنیم. فرض ادامهٔ کار همان دادهٔ اولیه است.

### سناریوی A. پنج سفارش با بیشترین Freight

هر سطر یک سفارش است و Freight مبلغ حمل همان سفارش. معیار اصلی بیشترین Freight و معیار دوم OrderID صعودی است تا در صورت برابری ترتیب مشخص شود.

```sql
SELECT TOP (5) OrderID, CustomerID, Freight
FROM dbo.Orders
ORDER BY Freight DESC, OrderID ASC;
```

| OrderID | CustomerID | Freight |
|---:|---:|---:|
| 10540 | 63 | 1007.64 |
| 10372 | 62 | 890.78 |
| 11030 | 71 | 830.75 |
| 10691 | 63 | 810.05 |
| 10514 | 20 | 789.95 |

مشتری 63 در دو سفارش ظاهر شده است. این تکرار درست است، چون هدف پنج سفارش بوده است. اگر هدف پنج مشتری با بیشترین Freight مجموع بود، ابتدا باید مبلغ حمل هر مشتری را گروه‌بندی و تجمیع کنیم، سپس TOP را روی گروه‌ها اعمال کنیم.

### سناریوی B. شهرهایی که مشتری در آن‌ها ثبت شده است

```sql
SELECT DISTINCT City
FROM dbo.Customers
ORDER BY City;
```

Grain یک شهر است. اگر می‌خواهیم استان را نیز ببینیم، ترکیب City و State می‌تواند معنی دقیق‌تری داشته باشد؛ ممکن است دو شهر هم‌نام در استان‌های مختلف وجود داشته باشند.

```sql
SELECT DISTINCT State, City
FROM dbo.Customers
ORDER BY State, City;
```

NULL در State به عنوان استان نامشخص در داده وجود دارد و DISTINCT آن را مطابق ترکیب مقادیر نگه می‌دارد. اگر گزارش فقط مشتریان با استان معلوم را می‌خواهد، `WHERE State IS NOT NULL` را قبل از DISTINCT اضافه می‌کنیم.

### سناریوی C. گزارش دو Schema هم‌نام

```sql
SELECT COUNT(*) AS DboOrders FROM dbo.Orders;
SELECT COUNT(*) AS SalesOrders FROM Sales.Orders;
```

در دیتابیس تازه هر دو 830 سطر دارند. چون دو جدول مستقل‌اند بعد از تغییر یکی ممکن است تعدادشان متفاوت شود. اگر برای API از `Orders` بدون نام Schema استفاده کنیم، تغییر Default Schema در یک User ممکن است دسترسی منبع متفاوتی ایجاد کند. برای کد برنامه از نام دوبخشی مشخص استفاده می‌کنیم.

### سناریوی D. پنج کارمند بر اساس تاریخ استخدام

```sql
SELECT TOP (5) EmployeeID, FirstName, LastName, Hiredate
FROM dbo.Employees
ORDER BY Hiredate ASC, EmployeeID ASC;
```

معنی Query پنج کارمند با قدیمی‌ترین تاریخ استخدام است. اگر همهٔ افراد هم‌تاریخ کارمند پنجم نیز باید مشمول شوند، WITH TIES با فقط Hiredate ASC استفاده می‌شود.

ترتیب تاریخ‌های ورود اولیه به صورت 2002-04-01 (3)، 2002-05-01 (1)، 2002-08-14 (2)، 2003-05-03 (4)، 2003-10-17 (5 و 6) است. بنابراین برای مرز پنج نفر، WITH TIES شش سطر می‌دهد و TOP (4) فقط چهار سطر خواهد داشت. این شمارش مثال خوبی برای آزمودن معیار مرز قبل از نوشتن گزارش است.

---

## ۱۸. تمرین‌های عملی با پاسخ تشریحی

### تمرین ۱. تحلیل مسئله

مدیر فروش می‌گوید «لیست مشتریان مهم را بده». قبل از Query چه سؤال‌هایی می‌پرسی؟

**پاسخ:** تعریف مهم را مشخص می‌کنیم؛ تعداد سفارش، مبلغ فروش، آخرین خرید، وضعیت حساب یا معیار دیگری؟ بازهٔ زمانی چیست؟ نتیجه به ازای مشتری است یا سفارش؟ چند رکورد یا چند رتبه لازم است؟ در برابر مقادیر مساوی چه رفتاری می‌خواهیم؟ بعد از شناخت جدول‌ها و ستون‌های مرتبط، می‌توان Query دقیق نوشت.

### تمرین ۲. رابطه و مجموعه

دو دانشجو نام Sara یکسان ولی StudentId متفاوت دارند. SELECT DISTINCT StudentName چه تعداد مقدار Sara می‌دهد و آیا به معنی یک دانشجوست؟

**پاسخ:** نام Sara یک بار در خروجی می‌آید. Grain نام است و به تعداد دانشجویان واقعی اشاره نمی‌کند. DISTINCT روی StudentId و StudentName هر دو دانشجو را حفظ می‌کند.

### تمرین ۳. دسته‌بندی دستورها

CREATE TABLE، INSERT INTO، GRANT SELECT و COMMIT چه دسته‌هایی هستند؟

**پاسخ:** به ترتیب DDL، DML، DCL و TCL. SELECT را می‌توان در طبقه‌بندی آموزشی DQL و در برخی منابع در DML دانست.

### تمرین ۴. SQL و C#

چرا یک SELECT دارای WHERE می‌تواند جایگزین حلقهٔ فیلتر داخل C# شود؟

**پاسخ:** اگر منبع SQL Server است، شرط در موتور پایگاه داده قابل ارزیابی است و تنها سطرهای لازم به برنامه برمی‌گردند. SQL روش declarative تعیین نتیجه را ارائه می‌دهد. موتور مسیر اجرا را انتخاب می‌کند. اگر منبع از قبل در حافظه باشد LINQ to Objects رفتار متناسب با محیط حافظه دارد.

### تمرین ۵. نام کامل Table

در master هستی ولی می‌خواهی در TrainingSalesDb فهرست سفارش‌ها را ببینی. بدون USE چه می‌نویسی؟

```sql
SELECT OrderID, CustomerID FROM TrainingSalesDb.dbo.Orders;
```

نام سه‌بخشی Database را صریحاً مشخص می‌کند. مجوز دسترسی به Database و Table باید وجود داشته باشد.

### تمرین ۶. فضای نام Schema

آیا `dbo.Orders` و `Sales.Orders` در یک Database دو نام برای یک جدول هستند؟

**پاسخ:** هر کدام ObjectID مستقل دارند. در دیتابیس آموزشی ساختار و دادهٔ اولیه مشابه است اما تغییرها مستقل اعمال می‌شوند. با نام دوبخشی می‌توان منبع را دقیق تعیین کرد.

### تمرین ۷. نام دارای فاصله

چگونه ستون ID را از جدول `[Order Details Demo04]` واقع در dbo بخوانیم؟

```sql
SELECT ID FROM dbo.[Order Details Demo04];
```

براکت نام دارای فاصله را به صورت یک Identifier معرفی می‌کند. این دستور فقط وقتی اجرا می‌شود که در آزمایش مربوط جدول را ساخته باشیم و هنوز حذف نکرده باشیم.

### تمرین ۸. Schema پیش‌فرض و Security

اگر Default Schema کاربر Sales باشد، آیا خودکار اجازهٔ خواندن Sales.Orders را خواهد داشت؟

**پاسخ:** Default Schema روی Name Resolution و ایجاد بدون Schema صریح اثر دارد. مجوز دسترسی از Permissionها و Roleهای کاربر می‌آید؛ لازم است مجوز کافی روی شیء یا سطح Schema/Database داشته باشد.

### تمرین ۹. فهرست یکتای مشتریان سفارش‌دهنده

فهرست CustomerIDهایی را که سفارش ثبت کرده‌اند و شناسه مشخص دارند نمایش بده.

```sql
SELECT DISTINCT CustomerID
FROM dbo.Orders
WHERE CustomerID IS NOT NULL
ORDER BY CustomerID;
```

در Grain یک مشتری، تکرار سفارش‌ها حذف می‌شود. NULL با قاعدهٔ صریح کنار گذاشته شده است. فهرست ممکن است شامل همهٔ مشتریان Customers نباشد زیرا مشتری بدون سفارش در Orders سطری ندارد.

### تمرین ۱۰. فهرست مشتری در هر سال

ترکیب یکتای CustomerID و سال سفارش، بدون مشتری نامشخص را برگردان.

```sql
SELECT DISTINCT CustomerID, YEAR(OrderDate) AS OrderYear
FROM dbo.Orders
WHERE CustomerID IS NOT NULL
ORDER BY CustomerID, OrderYear;
```

CustomerID می‌تواند در چند سال تکرار شود و ترکیب Customer-Year یکتاست.

### تمرین ۱۱. DISTINCT و NULL

فهرست Region در مثال `{NULL, NULL, N'شمال', N'شمال', N'جنوب'}` بعد از DISTINCT چند سطر و COUNT(DISTINCT Region) چه عددی دارد؟

**پاسخ:** DISTINCT سه سطر شامل NULL، شمال و جنوب خواهد داشت. COUNT(DISTINCT Region) دو مقدار غیر NULL را می‌شمارد.

### تمرین ۱۲. خطای DISTINCT و ORDER BY

چرا `SELECT DISTINCT State FROM dbo.Employees ORDER BY EmployeeID;` خطا می‌دهد و چگونه فهرست استان‌ها را به ترتیب نام برمی‌گردانیم؟

```sql
SELECT DISTINCT State FROM dbo.Employees ORDER BY State;
```

پس از حذف تکرار استان‌ها، یک EmployeeID یکتا برای هر استان تعریف نشده است. اگر هدف ترتیب بر حسب کمترین ID باشد، باید معیار MIN(EmployeeID) را با GROUP BY مشخص کنیم.

### تمرین ۱۳. سقف تعداد سطرها

در جدول 830 سطری، TOP (1)، TOP (830)، TOP (1000) و TOP (0) چند سطر بدون Ties می‌دهند؟

**پاسخ:** به ترتیب 1، 830، 830 و صفر. بدون ORDER BY مشخص نیست کدام سطر در TOP (1) انتخاب می‌شود.

### تمرین ۱۴. پنج سفارش جدید یک کارمند

پنج سفارش آخر EmployeeID=3 را با ترتیب قطعی برگردان.

```sql
SELECT TOP (5) OrderID, CustomerID, OrderDate
FROM dbo.Orders
WHERE EmployeeID = 3
ORDER BY OrderDate DESC, OrderID DESC;
```

WHERE ابتدا منبع مورد نیاز را محدود می‌کند. ORDER BY تاریخ و ID را مشخص و TOP پنج سطر را انتخاب می‌کند.

### تمرین ۱۵. درصد و گرد کردن

اگر نتیجهٔ WHERE شامل 23 سطر باشد، TOP (5) PERCENT چند سطر بدون WITH TIES می‌دهد؟

**پاسخ:** 23 × 0.05 = 1.15 و SQL Server آن را به بالا گرد می‌کند، پس دو سطر داریم.

### تمرین ۱۶. هم‌رتبه‌ها

امتیازهای بازیکنان 100، 95، 90، 90، 90 و 85 هستند. TOP (3) WITH TIES با Score DESC چند نفر را نمایش می‌دهد؟

**پاسخ:** پنج نفر. مرز انتخاب 90 است و تمام افراد با امتیاز 90 باقی می‌مانند. افزودن PlayerID یکتا به همان ORDER BY معیار هم‌رتبگی را عوض می‌کند و نتیجه دوباره حداکثر سه نفر خواهد شد.

### تمرین ۱۷. پنج سفارش آخر و هم‌تاریخ‌ها

در TrainingSalesDb پنج سفارش آخر را همراه با همهٔ سفارش‌های ثبت‌شده در تاریخ سفارش پنجم و با ID نزولی در هر تاریخ بخوان.

```sql
SELECT x.OrderID, x.OrderDate, x.CustomerID
FROM
(
    SELECT TOP (5) WITH TIES OrderID, OrderDate, CustomerID
    FROM dbo.Orders
    ORDER BY OrderDate DESC
) AS x
ORDER BY x.OrderDate DESC, x.OrderID DESC;
```

در دادهٔ اولیه هشت سطر خواهیم دید، چون چهار سفارش در تاریخ آخرین روز و چهار سفارش در تاریخ روز قبلی قرار دارند. انتخاب با تاریخ تنها صورت می‌گیرد و مرتب‌سازی نمایش با ID در Scope بیرونی مشخص می‌شود.

### تمرین ۱۸. پنج روز متمایز اخیر

چگونه پنج تاریخ اخیر ثبت سفارش را مستقل از تعداد سفارش‌های هر روز انتخاب می‌کنی؟

```sql
SELECT DISTINCT TOP (5) CAST(OrderDate AS date) AS OrderDay
FROM dbo.Orders
ORDER BY OrderDay DESC;
```

DISTINCT برای حذف تکرار تاریخ و TOP برای انتخاب پنج تاریخ از مجموعهٔ یکتا استفاده می‌شود. اگر گزارش تمام سفارش‌های آن روزها لازم باشد باید این تاریخ‌ها را با منبع Orders مرتبط کنیم.

### تمرین ۱۹. پرسش دربارهٔ کارایی

آیا SELECT TOP (1) همیشه فقط یک سطر از دیسک می‌خواند؟

**پاسخ:** خیر. اگر برای تعیین بیشترین Freight لازم باشد همهٔ 830 سطر بررسی یا مرتب شوند، موتور ممکن است بسیاری از صفحات را بخواند. اگر Index مناسبی با ترتیب مرتبط داشته باشیم، ممکن است مسیر کوتاه‌تری انتخاب کند. تعداد سطرهای خروجی با حجم پردازش فیزیکی مساوی نیست.

### تمرین ۲۰. تشخیص تکرار نامطلوب در گزارش

گزارش مالی دو سفارش متفاوت با Freight مساوی 100 دارد. آیا SUM(DISTINCT Freight) خروجی صحیح 200 می‌دهد؟

**پاسخ:** خیر. SUM(DISTINCT Freight) مقدار 100 را فقط یک بار جمع می‌کند. هویت سفارش و هویت مبلغ متفاوت است. اگر هدف جمع مبالغ سفارش‌هاست، هر سفارش معتبر باید در محاسبه یک بار شرکت کند. تکرار ناخواستهٔ حاصل از JOIN را با بررسی Grain و رابطه اصلاح می‌کنیم.

## ۱۹. چک‌لیست پایان جلسه

- می‌توانم سؤال کسب‌وکار را به خروجی دقیق، Grain، منبع، شرط‌ها و معیار ترتیب تبدیل کنم.
- ارتباط مدل رابطه‌ای با نظریهٔ مجموعه‌ها، Selection، Projection و Predicate Logic را می‌فهمم.
- می‌توانم تفاوت رفتار Set و Bag در SQL و معنی منطق سه‌ارزشی را توضیح دهم.
- تفاوت Declarative و Imperative و دسته‌های DDL، DML، DQL، DCL و TCL را می‌شناسم.
- از ساختار SELECT و FROM و نام‌های یک تا چهاربخشی درست استفاده می‌کنم.
- می‌توانم Schema ایجاد کنم، Metadata آن را ببینم و نقش Schema در کنترل دسترسی را توضیح دهم.
- تفاوت SELECT ALL و DISTINCT و یکتایی تک‌ستونی و ترکیبی را درک می‌کنم.
- دلیل محدودیت ORDER BY در Query دارای DISTINCT را می‌فهمم و راه درست جایگزین را بر اساس معنی مسئله انتخاب می‌کنم.
- می‌توانم TOP را به صورت شمارشی، درصدی و WITH TIES به کار ببرم، معیار تساوی را مشخص کنم و خروجی قطعی طراحی کنم.

## منابع تکمیلی

- [معرفی و تاریخچهٔ SQL، IBM](https://www.ibm.com/think/topics/structured-query-language)
- [مقالهٔ اولیهٔ SEQUEL، IBM Research](https://research.ibm.com/publications/sequel-a-struciured-english-query-language)
- [SELECT در T-SQL](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql)
- [TOP، PERCENT و WITH TIES](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql)
- [CREATE SCHEMA](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-schema-transact-sql)
- [ORDER BY](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-order-by-clause-transact-sql)
- [Linked Servers](https://learn.microsoft.com/en-us/sql/relational-databases/linked-servers/create-linked-servers-sql-server-database-engine)
