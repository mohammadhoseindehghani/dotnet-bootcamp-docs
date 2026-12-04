---
title: جلسهٔ چهاردهم · مدیریت خطا و Exception Handling
---

# جلسهٔ چهاردهم · مدیریت خطا با `try` و `catch`

<div class="lesson-intro">تاریخ برگزاری: <bdi dir="ltr">1405/09/10</bdi><br>در ابتدای جلسه ادامهٔ سناریوی گلستان تکمیل شد. سپس با مفهوم خطا، Exception، مدیریت خطا، ساختار <code>try/catch</code>، چند <code>catch</code> و اطلاعات موجود در شیء Exception آشنا شدیم.</div>

در این جزوه قرار نیست فقط شکل نوشتن `try` و `catch` را حفظ کنیم. ابتدا باید بفهمیم هنگام اجرای برنامه چه اتفاقی می‌افتد، چه چیزی قابل پیشگیری است و در چه شرایطی باید برای یک اتفاق ناموفق واکنش مناسبی طراحی کنیم.

> هدف Exception Handling این نیست که برنامه هیچ‌وقت با مشکل روبه‌رو نشود؛ هدف این است که اگر مشکل قابل‌انتظاری رخ داد، برنامه رفتار کنترل‌شده، قابل‌فهم و مناسبی داشته باشد.

## ۱. مروری کوتاه بر انواع خطا

همهٔ خطاهای برنامه یکسان نیستند. برای شروع، آن‌ها را در سه گروه ساده بررسی می‌کنیم.

### خطای کامپایل یا Compile-time error

این خطا پیش از اجرای برنامه و هنگام build شدن کد پیدا می‌شود:

```csharp
int age = "twenty";
```

نمی‌توان یک `string` را مستقیم داخل متغیر `int` قرار داد. برنامه تا زمانی که این خطا اصلاح نشود اجرا نمی‌شود.

مثال‌های دیگر:

- فراموش‌کردن `;`؛
- نوشتن نام متغیری که تعریف نشده است؛
- ارسال آرگومان نامناسب به یک متد؛
- دسترسی به یک عضو `private` از بیرون کلاس.

`try/catch` خطای کامپایل را حل نمی‌کند، چون برنامه هنوز به مرحلهٔ اجرا نرسیده است.

### خطای زمان اجرا یا Runtime error

کد با موفقیت کامپایل می‌شود، اما هنگام اجرا شرایطی پیش می‌آید که ادامهٔ عادی کار ممکن نیست:

```csharp
int number = int.Parse("hello");
```

کد از نظر syntax درست است، اما متن `"hello"` عدد نیست. هنگام اجرا یک `FormatException` رخ می‌دهد.

نمونه‌های دیگر:

- تقسیم عدد صحیح بر صفر؛
- دسترسی به خانه‌ای خارج از محدودهٔ آرایه؛
- تبدیل اشتباه یک object به نوع دیگر؛
- استفاده از referenceای که مقدار آن `null` است.

بحث اصلی این جلسه همین گروه است.

### خطای منطقی یا Logical error

برنامه کامپایل و اجرا می‌شود، اما نتیجهٔ آن اشتباه است:

```csharp
int width = 4;
int height = 5;
int area = width + height; // فرمول مساحت باید ضرب باشد.
```

هیچ Exceptionای رخ نمی‌دهد، اما جواب `9` اشتباه است. `try/catch` معمولاً خطای منطقی را تشخیص نمی‌دهد. برای پیدا کردن آن باید مسئله را درست تحلیل کنیم، خروجی را آزمایش کنیم و کد را بررسی کنیم.

| نوع خطا | چه زمانی مشخص می‌شود؟ | آیا `try/catch` راه‌حل آن است؟ |
| --- | --- | --- |
| Compile-time | پیش از اجرا | خیر؛ باید کد اصلاح شود. |
| Runtime | هنگام اجرا | در بعضی شرایط بله |
| Logical | برنامه اجرا می‌شود ولی جواب غلط است | معمولاً خیر؛ تحلیل و آزمایش لازم است. |

## ۲. Exception چیست؟

Exception را می‌توانیم «گزارش یک وضعیت غیرعادی هنگام اجرای برنامه» در نظر بگیریم.

وقتی .NET نمی‌تواند یک دستور را به شکل عادی ادامه دهد:

1. یک شیء از یکی از کلاس‌های Exception ساخته می‌شود؛
2. اطلاعات خطا داخل آن قرار می‌گیرد؛
3. جریان عادی اجرای کد متوقف می‌شود؛
4. runtime به‌دنبال `catch` مناسبی می‌گردد؛
5. اگر `catch` مناسبی پیدا نشود، برنامه معمولاً متوقف می‌شود و اطلاعات خطا نمایش داده می‌شود.

برای نمونه:

```csharp
int number = int.Parse("abc");
Console.WriteLine("Done");
```

در خط اول `FormatException` رخ می‌دهد. چون آن را مدیریت نکرده‌ایم، اجرای عادی متوقف می‌شود و خط دوم اجرا نخواهد شد.

```text
شروع اجرای Parse
       ↓
آیا متن قابل تبدیل به int است؟
       ├── بله ← عدد ساخته می‌شود و برنامه ادامه می‌یابد.
       └── خیر ← FormatException رخ می‌دهد.
```

Exception فقط یک متن قرمز در کنسول نیست؛ یک **object** است. به همین دلیل type، property و اطلاعات مختلف دارد.

## ۳. مدیریت خطا دقیقاً یعنی چه؟

Error handling یا مدیریت خطا یعنی برای حالت ناموفق برنامه تصمیم بگیریم.

مثلاً اگر کاربر به‌جای سن، کلمه وارد کرد، می‌توانیم:

- پیام واضحی نمایش دهیم؛
- دوباره از او ورودی بگیریم؛
- عملیات جاری را لغو کنیم؛
- مقدار پیش‌فرض مناسبی انتخاب کنیم؛
- اطلاعات فنی خطا را برای بررسی برنامه‌نویس ثبت کنیم.

مدیریت خطا به این معنا نیست که:

- خطا را مخفی کنیم؛
- هر کدی را داخل یک `try` بسیار بزرگ قرار دهیم؛
- هر Exceptionای را بگیریم و هیچ کاری انجام ندهیم؛
- وانمود کنیم عملیات موفق بوده است.

یک برنامهٔ خوب بین دو موضوع تفاوت می‌گذارد:

```text
پیشگیری از وضعیت نامعتبر  ←  validation، if، TryParse
واکنش به شکست عملیات      ←  try، catch و تصمیم مناسب
```

## ۴. آیا همیشه باید از `try/catch` استفاده کنیم؟

خیر. گاهی می‌توانیم پیش از انجام عملیات، ورودی یا وضعیت را بررسی کنیم.

### پیشگیری با `if`

```csharp
int number = 20;
int divisor = 0;

if (divisor != 0)
{
    Console.WriteLine(number / divisor);
}
else
{
    Console.WriteLine("The divisor must not be zero.");
}
```

صفر بودن مقدار یک شرط قابل‌بررسی است؛ بنابراین `if` راه ساده و روشنی است.

### پیشگیری با `TryParse`

```csharp
Console.Write("Enter your age: ");
string? input = Console.ReadLine();

if (int.TryParse(input, out int age))
{
    Console.WriteLine($"Registered age: {age}");
}
else
{
    Console.WriteLine("Age must be an integer.");
}
```

برای ورودی معمول کاربر، `TryParse` اغلب از `Parse` همراه `try/catch` مناسب‌تر است. ورود متن نامعتبر اتفاق عجیبی نیست و می‌توانیم بدون ایجاد Exception آن را بررسی کنیم.

### پس `try/catch` چه زمانی مفید است؟

بعضی عملیات حتی پس از بررسی‌های اولیه هم ممکن است ناموفق شوند. برای مثال:

- ممکن است دادهٔ موردنیاز در زمان اجرا در دسترس نباشد؛
- ممکن است یک کتابخانه یا متد Exception ایجاد کند؛
- ممکن است وضعیت بین بررسی ما و اجرای عملیات تغییر کند؛
- ممکن است کنترل کامل شرایط بیرونی در اختیار برنامه نباشد.

قاعدهٔ سادهٔ این مرحله:

> اگر یک شرط عادی و قابل‌پیش‌بینی را می‌توانی روشن بررسی کنی، validation انجام بده. اگر عملیاتی می‌تواند واقعاً شکست بخورد، Exception مناسب آن را مدیریت کن.

`if` و `try/catch` دشمن یکدیگر نیستند؛ هرکدام مسئلهٔ متفاوتی را حل می‌کنند و گاهی کنار هم استفاده می‌شوند.

## ۵. ساختار پایهٔ `try/catch`

```csharp
try
{
    // کدی که ممکن است Exception ایجاد کند
}
catch
{
    // واکنش برنامه در صورت رخ‌دادن Exception
}
```

مثال:

```csharp
Console.Write("Enter a number: ");
string? input = Console.ReadLine();

try
{
    int number = int.Parse(input!);
    Console.WriteLine($"Double the number: {number * 2}");
}
catch
{
    Console.WriteLine("The input could not be converted to a number.");
}

Console.WriteLine("End of program");
```

اگر ورودی معتبر باشد:

1. کد داخل `try` اجرا می‌شود؛
2. `catch` نادیده گرفته می‌شود؛
3. برنامه بعد از `catch` ادامه پیدا می‌کند.

اگر ورودی نامعتبر باشد:

1. `int.Parse` یک Exception ایجاد می‌کند؛
2. ادامهٔ دستورات همان `try` اجرا نمی‌شود؛
3. کنترل به `catch` منتقل می‌شود؛
4. پس از پایان `catch`، برنامه از بعد آن ادامه می‌یابد.

```text
             ┌── عملیات موفق ──► ادامهٔ try ──┐
ورود به try ─┤                              ├──► ادامهٔ برنامه
             └── Exception ─────► اجرای catch ┘
```

نکتهٔ مهم:

```csharp
try
{
    int number = int.Parse("abc");
    Console.WriteLine("This line will not run.");
}
catch
{
    Console.WriteLine("The error was handled.");
}
```

به‌محض رخ‌دادن Exception، بقیهٔ دستورات داخل همان `try` رد می‌شوند.

## ۶. گرفتن شیء Exception

می‌توانیم نوع Exception و یک نام متغیر برای شیء آن مشخص کنیم:

```csharp
try
{
    int number = int.Parse("abc");
}
catch (FormatException ex)
{
    Console.WriteLine(ex.Message);
}
```

- `FormatException` نوع Exception است؛
- `ex` متغیری است که به شیء خطای رخ‌داده اشاره می‌کند؛
- `ex.Message` توضیح خطا را در اختیار ما می‌گذارد.

نام `ex` اجباری نیست؛ می‌توان نام دیگری انتخاب کرد، اما `ex` نام رایجی است.

## ۷. propertyها و اطلاعات مهم Exception

کلاس پایهٔ `Exception` اطلاعات مفیدی دارد. در این جلسه مهم‌ترین مورد `Message` است.

### `Message`

توضیح کوتاهی دربارهٔ مشکل ایجادشده برمی‌گرداند:

```csharp
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
}
```

برای مثال ممکن است پیامی شبیه این دریافت کنیم:

```text
Input string was not in a correct format.
```

`Message` برای فهمیدن علت فنی خطا مفید است، اما همیشه پیام مناسبی برای کاربر نهایی نیست. بهتر است برای کاربر پیام ساده و فارسی بنویسیم و اطلاعات فنی را برای بررسی برنامه‌نویس نگه داریم:

```csharp
catch (FormatException ex)
{
    Console.WriteLine("Please enter an integer only.");
    Console.WriteLine($"Technical details: {ex.Message}");
}
```

در برنامهٔ واقعی معمولاً جزئیات فنی در log ثبت می‌شود، نه اینکه همهٔ آن به کاربر نمایش داده شود.

### `StackTrace`

مسیر فراخوانی متدها تا محل رخ‌دادن خطا را نشان می‌دهد. این اطلاعات بیشتر برای برنامه‌نویس و اشکال‌زدایی مفید است:

```csharp
Console.WriteLine(ex.StackTrace);
```

فعلاً لازم نیست متن طولانی StackTrace را حفظ کنیم. کافی است بدانیم کمک می‌کند بفهمیم Exception در کدام مسیر و خط کد رخ داده است.

### `InnerException`

گاهی یک Exception به‌خاطر Exception دیگری ایجاد شده است. `InnerException` می‌تواند خطای اصلی و داخلی را نگه دارد. ممکن است مقدار آن `null` باشد.

```csharp
if (ex.InnerException != null)
{
    Console.WriteLine(ex.InnerException.Message);
}
```

### `Source`

نام برنامه یا بخشی را که Exception از آن آمده است نشان می‌دهد:

```csharp
Console.WriteLine(ex.Source);
```

### نام نوع واقعی Exception

با دانشی که از `GetType` داریم می‌توانیم نام کلاس Exception را ببینیم:

```csharp
Console.WriteLine(ex.GetType().Name);
```

خروجی ممکن است `FormatException` یا `DivideByZeroException` باشد.

| اطلاعات | کاربرد ساده |
| --- | --- |
| `Message` | توضیح علت خطا |
| `StackTrace` | مسیر رسیدن برنامه به محل خطا |
| `InnerException` | خطای داخلی و اصلی، اگر وجود داشته باشد |
| `Source` | منبع ایجاد خطا |
| `GetType().Name` | نام نوع واقعی Exception |

## ۸. چند نوع رایج Exception

همهٔ Exceptionها از کلاس پایهٔ `Exception` ارث‌بری می‌کنند. نوع‌های تخصصی‌تر کمک می‌کنند بفهمیم چه مشکلی رخ داده است و برای هر مشکل واکنش مناسب‌تری بنویسیم.

### `FormatException`

قالب داده با نوع موردنظر سازگار نیست:

```csharp
int age = int.Parse("twenty");
```

### `OverflowException`

عدد از محدودهٔ نوع مقصد بزرگ‌تر یا کوچک‌تر است:

```csharp
int number = int.Parse("999999999999999999999");
```

متن فقط شامل رقم است، اما مقدار آن داخل `int` جا نمی‌شود.

### `DivideByZeroException`

تقسیم عدد صحیح بر صفر:

```csharp
int divisor = 0;
int result = 20 / divisor;
```

> این مثال دربارهٔ عددهای صحیح است. رفتار `double` در تقسیم بر صفر متفاوت است و می‌تواند مقادیری مثل `Infinity` یا `NaN` تولید کند.

### `IndexOutOfRangeException`

دسترسی به index نامعتبر آرایه:

```csharp
int[] scores = { 18, 19, 20 };
Console.WriteLine(scores[5]);
```

indexهای معتبر این آرایه `0`، `1` و `2` هستند.

### `NullReferenceException`

تلاش برای دسترسی به عضو یک reference با مقدار `null`:

```csharp
string? name = null;
Console.WriteLine(name.Length);
```

### `InvalidCastException`

تبدیل نوع نامعتبر هنگام اجرا:

```csharp
User user = new Teacher("Ali", "Karimi", "ali", "123456");
Student student = (Student)user;
```

در جلسهٔ قبل دیدیم که بررسی با `is` می‌تواند از این وضعیت پیشگیری کند.

### `ArgumentException` و فرزندان آن

وقتی آرگومان ارسال‌شده به متد قابل‌قبول نیست، ممکن است یکی از این نوع‌ها رخ دهد:

- `ArgumentException`: آرگومان مناسب نیست؛
- `ArgumentNullException`: آرگومان نباید `null` باشد؛
- `ArgumentOutOfRangeException`: مقدار بیرون از محدودهٔ مجاز است.

لازم نیست فهرست همهٔ Exceptionهای .NET را حفظ کنیم. مهم‌تر است پیام، نوع و محل خطا را بخوانیم و دلیل آن را تحلیل کنیم.

## ۹. چند `catch` برای خطاهای مختلف

یک عملیات ممکن است به دلایل متفاوتی شکست بخورد. می‌توانیم برای هر نوع Exception یک `catch` جدا بنویسیم:

```csharp
Console.Write("Enter the first number: ");
string? firstInput = Console.ReadLine();

Console.Write("Enter the second number: ");
string? secondInput = Console.ReadLine();

try
{
    int first = int.Parse(firstInput!);
    int second = int.Parse(secondInput!);
    int result = first / second;

    Console.WriteLine($"Result: {result}");
}
catch (FormatException ex)
{
    Console.WriteLine("Both inputs must be integers.");
    Console.WriteLine(ex.Message);
}
catch (OverflowException ex)
{
    Console.WriteLine("The entered number is outside the int range.");
    Console.WriteLine(ex.Message);
}
catch (DivideByZeroException ex)
{
    Console.WriteLine("Division by zero is not allowed.");
    Console.WriteLine(ex.Message);
}
```

runtime نوع Exception رخ‌داده را بررسی می‌کند و اولین `catch` سازگار را اجرا می‌کند. فقط یکی از این `catch`ها برای یک Exception اجرا می‌شود.

### ترتیب `catch`ها مهم است

نوع تخصصی‌تر باید پیش از نوع عمومی‌تر نوشته شود:

```csharp
try
{
    int number = int.Parse(Console.ReadLine()!);
}
catch (FormatException ex)
{
    Console.WriteLine($"Invalid format: {ex.Message}");
}
catch (Exception ex)
{
    Console.WriteLine($"Unexpected error: {ex.Message}");
}
```

`FormatException` خودش از `Exception` ارث‌بری کرده است. اگر `catch (Exception)` را اول بنویسیم، همهٔ Exceptionها را می‌گیرد و `catch` تخصصی هرگز قابل‌دسترسی نخواهد بود؛ به همین دلیل کامپایلر اجازهٔ این ترتیب را نمی‌دهد.

```text
Exception
└── ...
    ├── FormatException
    ├── OverflowException
    ├── DivideByZeroException
    ├── IndexOutOfRangeException
    └── InvalidCastException
```

علامت `...` یعنی ممکن است بین `Exception` و بعضی از این کلاس‌ها، کلاس‌های والد دیگری نیز وجود داشته باشند. فعلاً فقط لازم است بدانیم همهٔ آن‌ها در نهایت از `Exception` ارث‌بری می‌کنند؛ این نمودار شجره‌نامهٔ کامل کلاس‌ها نیست.

## ۱۰. `catch (Exception)` چه کاربردی دارد؟

این catch می‌تواند همهٔ Exceptionهایی را که از `Exception` ارث‌بری کرده‌اند دریافت کند:

```csharp
catch (Exception ex)
{
    Console.WriteLine(ex.Message);
}
```

اما عمومی‌بودن همیشه به معنی بهتر‌بودن نیست. اگر نوع‌های قابل‌انتظار را می‌شناسیم، بهتر است آن‌ها را جدا مدیریت کنیم:

```csharp
catch (FormatException ex)
{
    Console.WriteLine("The input is not a number.");
}
catch (OverflowException ex)
{
    Console.WriteLine("The number is too large or too small.");
}
catch (Exception ex)
{
    Console.WriteLine("An unexpected error occurred.");
    Console.WriteLine(ex.Message);
}
```

آخرین `catch` یک مسیر پشتیبان است. نباید از آن برای مخفی‌کردن همهٔ مشکلات استفاده کنیم.

## ۱۱. بخش تکمیلی: `finally`

گاهی می‌خواهیم بخشی از کد چه عملیات موفق باشد و چه Exception رخ دهد، اجرا شود. برای این کار از `finally` استفاده می‌کنیم:

```csharp
try
{
    Console.WriteLine("Operation started");
    int number = int.Parse(Console.ReadLine()!);
    Console.WriteLine(number);
}
catch (FormatException ex)
{
    Console.WriteLine($"Invalid input: {ex.Message}");
}
finally
{
    Console.WriteLine("Operation finished.");
}
```

`finally` در هر دو حالت اجرا می‌شود:

- کد داخل `try` موفق باشد؛
- یک Exception رخ دهد و وارد `catch` شویم.

در برنامه‌های بزرگ‌تر از آن برای آزادکردن بعضی منابع استفاده می‌شود. فعلاً مهم است ترتیب اجرای آن را بفهمیم:

```text
try موفق  ───────────────► finally ─► ادامهٔ برنامه
try ناموفق ─► catch ─────► finally ─► ادامهٔ برنامه
```

نوشتن `finally` برای هر `try/catch` اجباری نیست.

## ۱۲. مثال مرحله‌به‌مرحله: ماشین‌حساب تقسیم

نسخهٔ اول بدون مدیریت خطا:

```csharp
Console.Write("First number: ");
int first = int.Parse(Console.ReadLine()!);

Console.Write("Second number: ");
int second = int.Parse(Console.ReadLine()!);

Console.WriteLine(first / second);
```

دو سؤال مطرح می‌شود:

1. اگر کاربر متن وارد کند چه می‌شود؟
2. اگر عدد دوم صفر باشد چه می‌شود؟

نسخهٔ دوم با `try/catch`:

```csharp
try
{
    Console.Write("First number: ");
    int first = int.Parse(Console.ReadLine()!);

    Console.Write("Second number: ");
    int second = int.Parse(Console.ReadLine()!);

    Console.WriteLine($"Result: {first / second}");
}
catch (FormatException)
{
    Console.WriteLine("The input must be an integer.");
}
catch (OverflowException)
{
    Console.WriteLine("The number is outside the int range.");
}
catch (DivideByZeroException)
{
    Console.WriteLine("The second number must not be zero.");
}
```

نسخهٔ سوم با پیشگیری از وضعیت عادی و پیام دقیق:

```csharp
Console.Write("First number: ");
bool firstIsValid = int.TryParse(Console.ReadLine(), out int first);

Console.Write("Second number: ");
bool secondIsValid = int.TryParse(Console.ReadLine(), out int second);

if (!firstIsValid || !secondIsValid)
{
    Console.WriteLine("Both inputs must be integers.");
}
else if (second == 0)
{
    Console.WriteLine("The second number must not be zero.");
}
else
{
    Console.WriteLine($"Result: {first / second}");
}
```

نسخهٔ سوم نشان می‌دهد هدف ما استفادهٔ حداکثری از `try/catch` نیست؛ هدف انتخاب ابزار مناسب و نوشتن رفتار روشن است.

## ۱۳. مثال با آرایه

```csharp
int[] scores = { 18, 16, 20 };

Console.Write("Enter an index: ");

try
{
    int index = int.Parse(Console.ReadLine()!);
    Console.WriteLine($"Score: {scores[index]}");
}
catch (FormatException)
{
    Console.WriteLine("The index must be an integer.");
}
catch (IndexOutOfRangeException)
{
    Console.WriteLine("That index does not exist in the array.");
}
```

می‌توانیم محدوده را نیز پیش از دسترسی بررسی کنیم:

```csharp
if (index >= 0 && index < scores.Length)
{
    Console.WriteLine(scores[index]);
}
else
{
    Console.WriteLine("The index is out of range.");
}
```

بررسی محدوده با `if` برای چنین حالت ساده‌ای خواناتر است.

## ۱۴. مثال مرتبط با پروژهٔ گلستان

فرض کنیم کاربر باید شناسهٔ یک کلاس را وارد کند:

```csharp
Console.Write("Enter the class ID: ");
string? input = Console.ReadLine();

if (!int.TryParse(input, out int classId))
{
    Console.WriteLine("The class ID must be a number.");
}
else
{
    Class? selectedClass = InMemoryDB.Classes
        .FirstOrDefault(item => item.Id == classId);

    if (selectedClass == null)
    {
        Console.WriteLine("No class was found with this ID.");
    }
    else if (selectedClass.RemainingCapacity <= 0)
    {
        Console.WriteLine("The class is full.");
    }
    else
    {
        Console.WriteLine("The class was selected for registration.");
    }
}
```

در این سناریو:

- عدد نبودن ورودی با `TryParse` بررسی شده است؛
- پیدا نشدن کلاس با `if` مدیریت شده است؛
- تکمیل ظرفیت نیز یک قانون عادی برنامه است، نه Exception.

نباید برای هر نتیجهٔ ناموفق، Exception بسازیم یا منتظر Exception بمانیم. «کلاس پیدا نشد» یا «ظرفیت تکمیل است» نتیجه‌های قابل‌انتظار در منطق گلستان هستند.

## ۱۵. خطاهای رایج هنگام استفاده از `try/catch`

### `catch` خالی

```csharp
try
{
    int number = int.Parse(Console.ReadLine()!);
}
catch
{
}
```

این کد خطا را پنهان می‌کند. کاربر و برنامه‌نویس نمی‌فهمند عملیات چرا انجام نشده است.

### پیام موفقیت بعد از شکست

```csharp
try
{
    int number = int.Parse(Console.ReadLine()!);
}
catch (FormatException)
{
    Console.WriteLine("The input is invalid.");
}

Console.WriteLine("The number was registered successfully."); // ممکن است دروغ باشد.
```

پیام موفقیت باید فقط در مسیری چاپ شود که عملیات واقعاً موفق شده است.

### `try` بسیار بزرگ

اگر ده‌ها دستور نامرتبط را داخل یک `try` قرار دهیم، تشخیص اینکه کدام دستور خطا داده دشوار می‌شود. فقط بخش لازم و مرتبط را داخل `try` بگذاریم.

### گرفتن همهٔ خطاها بدون تصمیم مناسب

```csharp
catch (Exception)
{
    Console.WriteLine("Something went wrong!");
}
```

این پیام نه علت را روشن می‌کند و نه واکنش مناسبی دارد. تا جای ممکن Exceptionهای قابل‌انتظار را مشخص مدیریت کنیم.

### استفاده از Exception به‌جای شرط عادی

خالی‌بودن نام، منفی‌بودن سن، تکمیل ظرفیت کلاس و اشتباه‌بودن رمز عبور معمولاً شرایطی هستند که با validation و `if` بررسی می‌شوند.

### نمایش تمام جزئیات فنی به کاربر

`Message` و `StackTrace` برای یادگیری و اشکال‌زدایی مفیدند، اما در برنامهٔ واقعی ممکن است برای کاربر گیج‌کننده باشند یا اطلاعات داخلی برنامه را نشان دهند. پیام کاربر باید ساده باشد و جزئیات فنی در محل مناسب ثبت شود.

## ۱۶. روش تحلیل یک Exception

وقتی با Exception روبه‌رو شدی، فقط متن قرمز را نبند. این مسیر را طی کن:

1. **نام نوع Exception را بخوان.** مثلاً `FormatException`.
2. **Message را بخوان.** چه توضیحی دربارهٔ مشکل داده است؟
3. **شمارهٔ خط و StackTrace را بررسی کن.** خطا دقیقاً کجا رخ داده است؟
4. **مقدار متغیرها را در آن لحظه بررسی کن.** چه ورودی یا وضعیتی باعث مشکل شده است؟
5. **تصمیم بگیر مشکل قابل پیشگیری است یا باید مدیریت شود.** شاید یک `if` یا `TryParse` کافی باشد.
6. **رفتار مناسب طراحی کن.** پیام، تکرار ورودی، لغو عملیات یا ثبت خطا.
7. **حالت ناموفق را دوباره آزمایش کن.** فقط مسیر موفق را تست نکن.

این روش مهم‌تر از حفظ‌کردن فهرست Exceptionهاست.

## ۱۷. پرسش‌های مرور جلسه

1. تفاوت compile-time error، runtime error و logical error چیست؟
2. آیا `try/catch` می‌تواند خطای syntax را برطرف کند؟ چرا؟
3. Exception چیست و هنگام رخ‌دادن آن جریان برنامه چه تغییری می‌کند؟
4. آیا مدیریت خطا یعنی خطا را مخفی کنیم؟
5. چه زمانی `TryParse` از `Parse` همراه `try/catch` مناسب‌تر است؟
6. وقتی Exception در میانهٔ `try` رخ دهد، دستورات بعدی همان block چه می‌شوند؟
7. property به نام `Message` چه اطلاعاتی می‌دهد؟
8. تفاوت `FormatException` و `OverflowException` چیست؟
9. چرا می‌توانیم چند `catch` داشته باشیم؟
10. چرا `catch (Exception)` باید بعد از catchهای تخصصی قرار بگیرد؟
11. آیا تقسیم `int` بر صفر و تقسیم `double` بر صفر رفتار یکسانی دارند؟
12. چرا پیدا نشدن کلاس در پروژهٔ گلستان لزوماً Exception نیست؟

## ۱۸. تمرین‌ها

### تمرین ۱: پیش‌بینی مسیر اجرا

بدون اجرای کد، خروجی ورودی‌های `12` و `hello` را جداگانه بنویس:

```csharp
try
{
    Console.WriteLine("A");
    int number = int.Parse(Console.ReadLine()!);
    Console.WriteLine("B");
}
catch (FormatException)
{
    Console.WriteLine("C");
}

Console.WriteLine("D");
```

### تمرین ۲: تشخیص نوع Exception

برای هر قطعه‌کد، نوع احتمالی Exception را مشخص کن:

```csharp
int.Parse("12.5");
```

```csharp
int.Parse("999999999999999999");
```

```csharp
int[] numbers = { 1, 2 };
Console.WriteLine(numbers[4]);
```

```csharp
int result = 10 / int.Parse("0");
```

### تمرین ۳: ماشین‌حساب امن

دو عدد و یک عملگر از کاربر بگیر. عملیات `+`، `-`، `*` و `/` را پشتیبانی کن. برای این حالت‌ها پیام مناسب نمایش بده:

- ورودی عدد نیست؛
- عملگر شناخته‌شده نیست؛
- تقسیم بر صفر انجام شده است؛
- نتیجه با موفقیت محاسبه شده است.

ابتدا نسخه‌ای با `try/catch` و سپس نسخه‌ای با `TryParse` و `if` بنویس. دو نسخه را مقایسه کن.

### تمرین ۴: انتخاب خانهٔ آرایه

یک آرایهٔ پنج‌عضوی بساز و index را از کاربر بگیر. `FormatException`، `OverflowException` و `IndexOutOfRangeException` را با catchهای جدا مدیریت کن.

سپس همان برنامه را با `TryParse` و بررسی محدوده بازنویسی کن.

### تمرین ۵: نمایش اطلاعات Exception

عمداً یک `FormatException` ایجاد کن و موارد زیر را چاپ کن:

- `Message`؛
- `Source`؛
- `StackTrace`؛
- `GetType().Name`.

توضیح بده کدام اطلاعات برای کاربر و کدام اطلاعات برای برنامه‌نویس مناسب‌تر است.

### تمرین ۶: چند catch

برنامه‌ای بنویس که دو عدد صحیح بگیرد و اولی را بر دومی تقسیم کند. برای `FormatException`، `OverflowException` و `DivideByZeroException` پیام‌های متفاوت نمایش بده و در انتها با `finally` عبارت «عملیات تمام شد» را چاپ کن.

### تمرین ۷: تصمیم بین `if` و `try/catch`

برای هر مورد مشخص کن استفاده از validation/`if` مناسب‌تر است یا `try/catch` و دلیل بنویس:

1. سن کاربر منفی است؛
2. رمز عبور خالی است؛
3. متن ورودی باید به عدد تبدیل شود؛
4. index انتخابی بیرون آرایه است؛
5. ظرفیت کلاس دانشگاه تکمیل شده است؛
6. یک متد از کتابخانه‌ای که استفاده می‌کنیم Exception ایجاد کرده است.

### تمرین ۸: سناریوی گلستان

بخش انتخاب کلاس را طوری بنویس که:

1. شناسه با `TryParse` بررسی شود؛
2. وجود کلاس با `if` بررسی شود؛
3. ظرفیت کلاس بررسی شود؛
4. برای هر مسیر پیام دقیق نمایش داده شود؛
5. توضیح داده شود چرا این شرایط را با `catch (Exception)` مدیریت نکرده‌ای.

## جمع‌بندی

Exception گزارشی از یک وضعیت غیرعادی هنگام اجرای برنامه است. مدیریت خطا به معنی حذف همیشگی خطا یا مخفی‌کردن آن نیست؛ یعنی شرایط ناموفق را بشناسیم و برای آن رفتار مناسبی طراحی کنیم.

هر مسئله‌ای به `try/catch` نیاز ندارد. شرایط عادی و قابل‌پیش‌بینی مثل ورودی نامعتبر، index اشتباه یا تکمیل ظرفیت را اغلب می‌توان با validation، `if` و `TryParse` مدیریت کرد. برای عملیاتی که ممکن است واقعاً با Exception شکست بخورند، کد حساس را در `try` قرار می‌دهیم و با `catch`های تخصصی واکنش مناسب نشان می‌دهیم.

شیء Exception اطلاعاتی مانند `Message`، `StackTrace`، `InnerException` و `Source` دارد. چند `catch` اجازه می‌دهد برای خطاهای مختلف رفتارهای متفاوت داشته باشیم؛ فقط باید نوع‌های تخصصی‌تر را پیش از `Exception` بنویسیم. مهم‌تر از حفظ syntax، توانایی خواندن خطا، فهمیدن دلیل آن و انتخاب ابزار مناسب است.

## پیش‌نیازها و ادامهٔ مسیر

- [جلسهٔ سوم: آرایه، متن و `TryParse`](session-03.md)
- [جلسهٔ دوازدهم: تحلیل پروژهٔ گلستان](session-12.md)
- [جلسهٔ سیزدهم: Service، `throw` و تبدیل نوع‌ها](session-13.md)

