---
title: جلسهٔ شانزدهم · Delegate، Lambda، Func و Action
---

# جلسهٔ شانزدهم · پاس‌دادن رفتار با Delegate و Lambda

<div class="lesson-intro">تاریخ برگزاری: <bdi dir="ltr">1405/09/17</bdi><br>در این جلسه مسئله را با یک Calculator ساده شروع کردیم، محدودیت انتخاب عملیات با string و switch را دیدیم، رفتار را ابتدا با object و کلاس abstract منتقل کردیم و سپس با Delegate، Lambda Expression، Func و Action به راه‌حل کوتاه‌تر و انعطاف‌پذیرتری رسیدیم.</div>

هدف این جلسه فقط حفظ syntax دلیگیت نیست. می‌خواهیم بفهمیم چگونه می‌توانیم **رفتار** را مانند داده به یک متد بدهیم؛ یعنی متد دریافت‌کننده از قبل نداند دقیقاً چه فرمولی اجرا خواهد شد.

```text
تا امروز بیشتر مقدار پاس می‌دادیم:
Calculate(5, 2, "+")

در این جلسه رفتار پاس می‌دهیم:
Calculate(5, 2, (x, y) => x + y)
```

## ۱. نقطهٔ شروع: یک Calculator ساده

```csharp
public static class Calculator
{
    public static int Add(int x, int y)
    {
        return x + y;
    }

    public static int Sub(int x, int y)
    {
        return x - y;
    }

    public static int Mul(int x, int y)
    {
        return x * y;
    }

    public static int Div(int x, int y)
    {
        return x / y;
    }
}
```

استفاده:

```csharp
int x = 5;
int y = 2;

int result = Calculator.Add(x, y);
Console.WriteLine(result);
```

این طراحی ساده و روشن است، اما caller باید خودش بداند کدام متد را صدا بزند. می‌خواهیم متدی داشته باشیم که دو عدد و عملیات موردنظر را دریافت کند.

## ۲. انتخاب عملیات با `string` و `switch`

اولین راه‌حل:

```csharp
public static int Calculate(int x, int y, string operation)
{
    switch (operation)
    {
        case "+":
            return Add(x, y);

        case "-":
            return Sub(x, y);

        case "*":
            return Mul(x, y);

        case "/":
            return Div(x, y);

        default:
            throw new ArgumentException(
                "The operation is not supported.",
                nameof(operation));
    }
}
```

استفاده:

```csharp
int result = Calculator.Calculate(5, 2, "+");
Console.WriteLine(result);
```

این نسخه نسبت به قبل یک پیشرفت دارد: caller نوع عملیات را نیز به `Calculate` می‌دهد. اما مشکلاتی باقی می‌ماند.

### مشکل اول: قرارداد string روشن نیست

از روی امضای متد نمی‌فهمیم چه متن‌هایی معتبر هستند:

```csharp
Calculate(5, 2, "Add");
Calculate(5, 2, "+");
Calculate(5, 2, "plus");
```

فقط کسی که داخل `switch` را دیده باشد می‌داند کدام مقدار درست است. اشتباه تایپی نیز هنگام compile مشخص نمی‌شود.

### مشکل دوم: هر عملیات تازه، `switch` را تغییر می‌دهد

برای این فرمول:

```text
(3 × x) - y
```

باید case تازه و احتمالاً متد تازه‌ای اضافه کنیم. برای محیط مستطیل، مساحت، میانگین یا صدها فرمول دیگر نیز همین اتفاق تکرار می‌شود.

### مشکل سوم: Calculator باید همهٔ آینده را پیش‌بینی کند

هیچ کلاسی نمی‌تواند همهٔ رفتارهایی را که در آینده لازم می‌شوند از قبل بداند.

```text
رفتار تازه
    ↓
تغییر switch
    ↓
تغییر Calculator
    ↓
احتمال خطا و بزرگ‌ترشدن کلاس
```

سؤال اصلی جلسه:

> آیا می‌توانیم به‌جای نام عملیات، خود رفتار را به `Calculate` بدهیم؟

## ۳. رفتار یعنی چه؟

در مثال ما، رفتار چیزی است که:

- دو `int` دریافت می‌کند؛
- یک محاسبه انجام می‌دهد؛
- یک `int` برمی‌گرداند.

```text
دو int ورودی ──► رفتار ──► یک int خروجی
```

جمع، تفریق و فرمول `(3 * x) - y` همگی این شکل را دارند:

```csharp
int Add(int x, int y)
int Sub(int x, int y)
int Test(int x, int y)
```

بدنهٔ آن‌ها متفاوت است، اما شکل ورودی و خروجی آن‌ها یکسان است.

## ۴. راه‌حل اول: پاس‌دادن object دارای رفتار

تا اینجا یاد گرفته‌ایم object می‌تواند data و behavior داشته باشد. پس می‌توانیم رفتار جمع را داخل یک کلاس قرار دهیم:

```csharp
public class OperationAdd
{
    public int Invoke(int x, int y)
    {
        return x + y;
    }
}
```

و آن را به Calculator بدهیم:

```csharp
public static int Calculate(
    int x,
    int y,
    OperationAdd operation)
{
    return operation.Invoke(x, y);
}
```

استفاده:

```csharp
OperationAdd operation = new OperationAdd();

int result = Calculator.Calculate(5, 2, operation);
Console.WriteLine(result);
```

اکنون واقعاً یک object دارای رفتار را پاس داده‌ایم. ولی `Calculate` فقط `OperationAdd` می‌گیرد و نمی‌توانیم `OperationSub` را به همان parameter بدهیم.

## ۵. قرارداد مشترک با کلاس abstract

برای عملیات مختلف یک والد مشترک تعریف می‌کنیم:

```csharp
public abstract class Operation
{
    public abstract int Invoke(int x, int y);
}
```

هر عملیات باید متد `Invoke` را با همان امضا پیاده‌سازی کند:

```csharp
public class OperationAdd : Operation
{
    public override int Invoke(int x, int y)
    {
        return x + y;
    }
}

public class OperationSub : Operation
{
    public override int Invoke(int x, int y)
    {
        return x - y;
    }
}

public class OperationTest : Operation
{
    public override int Invoke(int x, int y)
    {
        return (3 * x) - y;
    }
}
```

حالا `Calculate` به والد وابسته است:

```csharp
public static int Calculate(
    int x,
    int y,
    Operation operation)
{
    return operation.Invoke(x, y);
}
```

هر فرزند `Operation` قابل ارسال است:

```csharp
Operation operation = new OperationTest();

int result = Calculator.Calculate(5, 2, operation);
Console.WriteLine(result); // 13
```

این همان polymorphism است:

```text
Calculator فقط قرارداد Operation را می‌شناسد
                      ↓
object واقعی تعیین می‌کند Invoke چه رفتاری داشته باشد
```

### چرا نام همهٔ متدها `Invoke` است؟

کلاس والد یک قرارداد ثابت تعریف کرده است:

```csharp
public abstract int Invoke(int x, int y);
```

فرزندها نمی‌توانند یکی را `Add` و دیگری را `Sub` بنامند و همچنان آن متد abstract را override کنند. نام، نوع خروجی و parameterها باید با قرارداد هماهنگ باشند.

`Invoke` در اینجا یعنی «رفتاری را که داخل این object قرار گرفته اجرا کن». Calculator لازم نیست نام واقعی فرمول را بداند.

> اگر Visual Studio هنگام ساخت override عبارت `throw new NotImplementedException()` تولید کرد، آن فقط placeholder است. باید آن را با رفتار واقعی مثل `return x + y;` جایگزین کنیم؛ وگرنه هنگام اجرا عمداً Exception ایجاد می‌شود.

## ۶. دستاورد و هزینهٔ راه‌حل object

دستاورد مهم:

- `Calculate` دیگر با اضافه‌شدن فرمول تازه تغییر نمی‌کند؛
- رفتارهای مختلف یک قرارداد مشترک دارند؛
- `switch` و string حذف شده‌اند.

اما برای هر رفتار کوچک باید یک کلاس بسازیم:

```text
OperationAdd
OperationSub
OperationRectangleArea
OperationRectanglePerimeter
OperationTest
...
```

این راه‌حل معتبر است و در طراحی‌های بزرگ کاربرد دارد، اما برای فرمول‌های کوچک ممکن است کد زیادی تولید کند.

سؤال بعدی:

> آیا می‌توانیم خود متد را مستقیم پاس بدهیم، بدون اینکه برای هر رفتار یک object و class جدا بسازیم؟

## ۷. Delegate چیست؟

Delegate یک **type** است که می‌تواند به متدهایی با یک امضای مشخص reference داشته باشد.

تعریف ساده:

> Delegate قراردادی type-safe برای نگهداری و فراخوانی reference یک یا چند متد سازگار است.

مثال رسمی این شکل است:

```csharp
public delegate int PerformCalculation(int x, int y);
```

در پروژه‌ای که از top-level statements استفاده می‌کند، این declaration یک **type declaration** است. بنابراین آن را در فایل جدا، یا بعد از تمام دستورهای top-level در انتهای `Program.cs` قرار می‌دهیم. اگر قبل از دستورهای اجرایی top-level نوشته شود، compiler خطا می‌دهد.

```csharp
int result = Calculator.Calculate(5, 2, Add);
Console.WriteLine(result);

// Type declarations come after top-level statements.
public delegate int PerformCalculation(int x, int y);
```

این declaration می‌گوید هر متدی که قرار است داخل متغیری از نوع `PerformCalculation` قرار بگیرد باید:

1. دو parameter از نوع `int` داشته باشد؛
2. ترتیب parameterها همین باشد؛
3. خروجی آن `int` باشد.

```text
PerformCalculation
ورودی‌ها: int, int
خروجی:    int
```

اسم متد مهم نیست؛ سازگاربودن امضا مهم است.

## ۸. Delegate یک type است

همان‌طور که این typeها را تعریف می‌کنیم:

```csharp
int age;
string name;
Student student;
```

پس از تعریف delegate می‌توانیم متغیری از نوع آن بسازیم:

```csharp
PerformCalculation operation;
```

این متغیر به‌جای نگهداری یک عدد یا Student، reference یک متد سازگار را نگه می‌دارد.

```csharp
int Add(int x, int y)
{
    return x + y;
}

PerformCalculation operation = Add;
```

در خط آخر متد اجرا نشده است، چون پرانتز ننوشته‌ایم:

```csharp
operation = Add;    // reference متد ذخیره می‌شود
int result = Add(2, 3); // متد همین حالا اجرا می‌شود
```

این تفاوت بسیار مهم است.

## ۹. سازگاری امضا

این متدها با `PerformCalculation` سازگارند:

```csharp
int Add(int x, int y) => x + y;
int Sub(int first, int second) => first - second;
int StrangeFormula(int a, int b) => (3 * a) + (2 * b);
```

نام parameterها لازم نیست یکسان باشد. type، تعداد، ترتیب و خروجی اهمیت دارند.

این متدها سازگار نیستند:

```csharp
double Average(int x, int y) => (x + y) / 2.0;
int Square(int x) => x * x;
void Show(int x, int y) => Console.WriteLine(x + y);
int ParseAndAdd(string x, string y) => int.Parse(x) + int.Parse(y);
```

دلیل‌ها:

| متد | مشکل |
| --- | --- |
| `Average` | خروجی `double` است. |
| `Square` | فقط یک parameter دارد. |
| `Show` | خروجی ندارد (`void`). |
| `ParseAndAdd` | نوع ورودی‌ها `string` است. |

Compiler این ناسازگاری‌ها را پیدا می‌کند. به همین دلیل delegate نسبت به ارسال نام عملیات با `string` type-safeتر است.

## ۱۰. نام Delegate چگونه انتخاب می‌شود؟

اسم delegate بخشی از امضا نیست و ما آن را انتخاب می‌کنیم:

```csharp
public delegate int HasanGholi(int x, int y);
```

از نظر C# این نام معتبر است. متدی که `HasanGholi` می‌گیرد، رفتاری با دو ورودی `int` و یک خروجی `int` می‌خواهد.

اما در کد واقعی بهتر است نام مفهوم را منتقل کند:

```csharp
public delegate int PerformCalculation(int x, int y);
```

نام‌هایی مانند این نیز برای تمرین قابل استفاده‌اند:

```csharp
public delegate int IntIntToInt(int x, int y);
public delegate int ThreeIntsToInt(int x, int y, int z);
public delegate string IntIntStringToString(
    int x,
    int y,
    string text);
```

این شیوه سریعاً شکل امضا را نشان می‌دهد، ولی در پروژه بهتر است نامی انتخاب کنیم که **کاربرد** را توضیح دهد، نه فقط typeها را.

## ۱۱. Calculator با Delegate سفارشی

```csharp
public delegate int PerformCalculation(int x, int y);

public static class Calculator
{
    public static int Calculate(
        int x,
        int y,
        PerformCalculation operation)
    {
        return operation.Invoke(x, y);
    }
}
```

متد موردنظر:

```csharp
int Test(int x, int y)
{
    return (3 * x) + (2 * y);
}
```

استفاده:

```csharp
PerformCalculation operation = Test;

int result = Calculator.Calculate(5, 2, operation);
Console.WriteLine(result); // 19
```

یا مستقیم method group را پاس می‌دهیم:

```csharp
int result = Calculator.Calculate(5, 2, Test);
```

`Test` در این خط method group است و compiler آن را به delegate سازگار تبدیل می‌کند.

## ۱۲. `Invoke` در Delegate

Delegate متدی به نام `Invoke` دارد:

```csharp
return operation.Invoke(x, y);
```

این یعنی «متدی که delegate به آن اشاره می‌کند با این argumentها اجرا کن».

شکل کوتاه‌تر و رایج‌تر:

```csharp
return operation(x, y);
```

دو شکل در این مثال رفتار یکسانی دارند:

```csharp
operation.Invoke(5, 2);
operation(5, 2);
```

شکل دوم باعث می‌شود delegate شبیه یک متد معمولی خوانده شود.

## ۱۳. مقایسهٔ object دارای رفتار و Delegate

### با کلاس abstract

```csharp
Operation operation = new OperationAdd();
int result = Calculator.Calculate(5, 2, operation);
```

### با Delegate

```csharp
PerformCalculation operation = Add;
int result = Calculator.Calculate(5, 2, operation);
```

| موضوع | object دارای رفتار | Delegate |
| --- | --- | --- |
| چه چیزی پاس داده می‌شود؟ | object | reference متد |
| قرارداد | کلاس abstract یا interface | امضای delegate |
| مناسب برای | رفتار دارای state یا منطق بزرگ‌تر | callback و رفتار کوچک |
| کد لازم برای هر رفتار | معمولاً کلاس جدا | متد یا lambda |

هیچ‌کدام همیشه جای دیگری را نمی‌گیرد. در این جلسه delegate برای پاس‌دادن مستقیم رفتار مناسب‌تر است.

## ۱۴. متد Expression-bodied

این متد:

```csharp
int RectanglePerimeter(int width, int height)
{
    return (2 * width) + (2 * height);
}
```

چون فقط یک expression را برمی‌گرداند، می‌تواند کوتاه‌تر نوشته شود:

```csharp
int RectanglePerimeter(int width, int height) =>
    (2 * width) + (2 * height);
```

علامت `=>` را در اینجا می‌توان «می‌دهد» یا «برمی‌گرداند» خواند:

```text
(width, height) => محیط مستطیل
```

این هنوز یک متد نام‌دار به نام `RectanglePerimeter` است؛ فقط بدنهٔ آن expression-bodied نوشته شده است.

## ۱۵. Lambda Expression و تابع بی‌نام

اگر فقط برای همین فراخوانی به رفتار نیاز داریم، شاید نام‌گذاری یک متد جدا ضروری نباشد:

```csharp
PerformCalculation add =
    (int x, int y) => x + y;
```

بخش‌های lambda:

```text
(int x, int y)  =>  x + y
       │         │     │
       │         │     └── بدنه یا expression
       │         └── lambda operator
       └── parameterها
```

Lambda expression یک روش کوتاه برای نوشتن **anonymous function** است؛ یعنی رفتاری که لازم نیست متد نام‌دار جداگانه‌ای برای آن تعریف کنیم.

نمونه‌های مختلف:

```csharp
PerformCalculation add =
    (int x, int y) => x + y;

PerformCalculation strange =
    (int x, int y) => (3 * x) + (2 * y);

PerformCalculation perimeter =
    (int width, int height) =>
        (2 * width) + (2 * height);
```

### نکتهٔ اصطلاحی

در گفت‌وگوی روزمره گاهی lambda را «متد بی‌نام» می‌نامیم. اصطلاح دقیق‌تر آن **Lambda Expression** یا anonymous function است. C# یک syntax قدیمی‌تر به نام anonymous method نیز دارد:

```csharp
PerformCalculation add = delegate(int x, int y)
{
    return x + y;
};
```

در کدهای جدید معمولاً lambda کوتاه‌تر و خواناتر است:

```csharp
PerformCalculation add = (x, y) => x + y;
```

## ۱۶. Compiler چگونه typeهای Lambda را می‌فهمد؟

چون سمت چپ نوع delegate مشخص است، می‌توان typeهای parameter را حذف کرد:

```csharp
PerformCalculation add = (x, y) => x + y;
```

Compiler از `PerformCalculation` می‌فهمد `x` و `y` هر دو `int` هستند و خروجی باید `int` باشد.

اگر lambda چند دستور داشته باشد، از block استفاده می‌کنیم:

```csharp
PerformCalculation safeDivide = (x, y) =>
{
    if (y == 0)
    {
        throw new DivideByZeroException();
    }

    return x / y;
};
```

در block lambda برای برگرداندن نتیجه باید `return` بنویسیم.

## ۱۷. پاس‌دادن مستقیم Lambda

همان‌طور که عدد را مستقیم به متد می‌دهیم:

```csharp
Calculator.Calculate(5, 2, Add);
```

می‌توانیم lambda را نیز مستقیم بدهیم:

```csharp
int result = Calculator.Calculate(
    5,
    2,
    (int x, int y) => (3 * x) + (2 * y));
```

یا با type inference:

```csharp
int result = Calculator.Calculate(
    5,
    2,
    (x, y) => (3 * x) + (2 * y));
```

اکنون رفتار بدون `switch`، string، کلاس عملیات یا متغیر واسط به Calculator رسیده است.

```text
Calculate
├── داده: 5
├── داده: 2
└── رفتار: (x, y) => (3 * x) + (2 * y)
```

## ۱۸. Calculator دیگر برای رفتار تازه تغییر نمی‌کند

```csharp
public static int Calculate(
    int x,
    int y,
    PerformCalculation operation)
{
    return operation(x, y);
}
```

جمع:

```csharp
int sum = Calculator.Calculate(5, 2, (x, y) => x + y);
```

مساحت مستطیل:

```csharp
int area = Calculator.Calculate(
    5,
    2,
    (width, height) => width * height);
```

محیط مستطیل:

```csharp
int perimeter = Calculator.Calculate(
    5,
    2,
    (width, height) =>
        (2 * width) + (2 * height));
```

فرمول دلخواه:

```csharp
int custom = Calculator.Calculate(
    5,
    2,
    (x, y) => (3 * x) - y);
```

متد `Calculate` در هیچ‌کدام تغییر نکرد. caller رفتار موردنیاز را تعیین کرده است.

## ۱۹. چرا نمی‌توانیم برای تمام امضاها Delegate سفارشی بسازیم؟

ممکن است رفتارهای مختلف این امضاها را داشته باشند:

```csharp
public delegate int TwoIntsToInt(int x, int y);
public delegate int ThreeIntsToInt(int x, int y, int z);
public delegate string IntIntStringToString(
    int x,
    int y,
    string text);
public delegate bool StudentToBool(Student student);
public delegate void TwoStringsToVoid(
    string firstName,
    string lastName);
```

ساختن یک delegate نام‌دار برای هر ترکیب ممکن تکراری می‌شود. C# چند delegate generic آماده دارد که مهم‌ترین آن‌ها در این مرحله `Func` و `Action` هستند.

## ۲۰. بیشتر بدانیم: Generic یعنی چه؟

Generic اجازه می‌دهد یک type یا ساختار را به‌صورت قالب تعریف کنیم و typeهای واقعی را هنگام استفاده مشخص کنیم.

این مفهوم را قبلاً در `List<T>` دیده‌ایم:

```csharp
List<int> numbers;
List<string> names;
List<Student> students;
```

`List` یک ایدهٔ مشترک است و `T` با `int`، `string` یا `Student` جایگزین می‌شود.

`Func` و `Action` نیز delegateهای generic آماده هستند. فعلاً فقط روش خواندن آن‌ها را نیاز داریم.

## ۲۱. `Func`: رفتار دارای خروجی

`Func` برای متدی استفاده می‌شود که خروجی دارد.

```csharp
Func<int, int, int> operation;
```

قانون خواندن `Func`:

> آخرین type خروجی است و تمام typeهای قبل از آن ورودی هستند.

```text
Func<int, int, int>
     │    │    └── خروجی: int
     │    └─────── ورودی دوم: int
     └──────────── ورودی اول: int
```

پس این دو قرارداد یکسانی دارند:

```csharp
public delegate int PerformCalculation(int x, int y);

Func<int, int, int> operation;
```

## ۲۲. Calculator با `Func`

```csharp
public static class Calculator
{
    public static int Calculate(
        int x,
        int y,
        Func<int, int, int> operation)
    {
        return operation(x, y);
    }
}
```

استفاده:

```csharp
int result = Calculator.Calculate(
    5,
    2,
    (x, y) => (3 * x) + (2 * y));
```

دیگر لازم نیست `PerformCalculation` را خودمان تعریف کنیم، چون `Func<int, int, int>` همان شکل موردنیاز را آماده کرده است.

### `Func` با سه ورودی

```csharp
public static int Calculate(
    int x,
    int y,
    int z,
    Func<int, int, int, int> operation)
{
    return operation(x, y, z);
}
```

سه type اول ورودی و type آخر خروجی است:

```csharp
int result = Calculator.Calculate(
    2,
    3,
    4,
    (x, y, z) => x + y + z);
```

### ورودی‌های متفاوت و خروجی `string`

```csharp
public static string Calculate(
    int x,
    int y,
    string text,
    Func<int, int, string, string> operation)
{
    return operation(x, y, text);
}
```

استفاده:

```csharp
string result = Calculator.Calculate(
    2,
    3,
    "4",
    (x, y, text) =>
        x.ToString() + y.ToString() + text);

Console.WriteLine(result); // 234
```

این lambda سه ورودی می‌گیرد و یک `string` برمی‌گرداند؛ بنابراین با `Func<int, int, string, string>` سازگار است.

## ۲۳. `Func` بدون ورودی

گاهی رفتار هیچ ورودی ندارد و فقط یک مقدار تولید می‌کند:

```csharp
public static int Calculate(Func<int> operation)
{
    return operation();
}
```

در `Func<int>` تنها type موجود، خروجی است:

```text
Func<int>
     └── خروجی int، بدون ورودی
```

استفاده:

```csharp
int result = Calculator.Calculate(() => 25);
Console.WriteLine(result); // 25
```

پرانتز خالی `()` یعنی lambda هیچ parameterی دریافت نمی‌کند.

## ۲۴. `Action`: رفتار بدون خروجی

اگر متد خروجی نداشته باشد و `void` باشد، از `Action` استفاده می‌کنیم.

```csharp
Action<string, string> operation;
```

برخلاف `Func`، تمام typeهای داخل `Action` ورودی هستند و type خروجی وجود ندارد:

```text
Action<string, string>
       │       └── ورودی دوم
       └────────── ورودی اول
خروجی: void
```

> در `Func` آخرین type خروجی است؛ در `Action` همهٔ typeها ورودی‌اند و خروجی همیشه `void` است.

مثال:

```csharp
public static void SayHello(
    string firstName,
    string lastName,
    Action<string, string> operation)
{
    operation(firstName, lastName);
}
```

استفاده:

```csharp
Calculator.SayHello(
    "Rasool",
    "Yekta",
    (firstName, lastName) =>
        Console.WriteLine($"Hello {firstName} {lastName}"));
```

خروجی:

```text
Hello Rasool Yekta
```

### `Action` بدون ورودی

```csharp
Action showMessage = () =>
    Console.WriteLine("Operation completed.");

showMessage();
```

`Action` بدون `<...>` یعنی نه ورودی دارد و نه خروجی.

## ۲۵. انتخاب میان Custom Delegate، `Func` و `Action`

| نیاز | انتخاب معمول |
| --- | --- |
| رفتار خروجی دارد | `Func<...>` |
| رفتار خروجی ندارد | `Action<...>` |
| قرارداد نام‌دار و معنادار برای domain لازم است | custom delegate |

مثلاً `Func<int, int, int>` کوتاه است، اما `PerformCalculation` ممکن است معنی domain را واضح‌تر کند. هر دو معتبرند و انتخاب به خوانایی و نیاز طراحی بستگی دارد.

## ۲۶. مثال کاربردی: فیلتر دانشجوها

نسخهٔ محدود:

```csharp
public List<Student> GetStudentsOlderThan20(
    List<Student> students)
{
    List<Student> result = new List<Student>();

    foreach (Student student in students)
    {
        if (student.Age > 20)
        {
            result.Add(student);
        }
    }

    return result;
}
```

اگر بخواهیم سن بیشتر از ۳۰، کمتر از ۱۸، فعال‌بودن یا نام خاص را بررسی کنیم، آیا باید برای هرکدام متد جدا بنویسیم؟

بخش متغیر این الگوریتم فقط شرط است:

```csharp
student.Age > 20
student.Age < 18
student.IsActive
student.Name == "Mohammad"
```

پس شرط را به متد می‌دهیم.

## ۲۷. معنی `Func<Student, bool>`

```csharp
Func<Student, bool> condition
```

خواندن آن:

```text
یک Student دریافت کن
        ↓
شرط را بررسی کن
        ↓
true یا false برگردان
```

این شکل دقیقاً برای فیلترکردن مناسب است. اگر خروجی `true` باشد، Student را نگه می‌داریم.

## ۲۸. Service عمومی برای فیلترکردن

```csharp
public class StudentService
{
    public List<Student> Filter(
        List<Student> students,
        Func<Student, bool> condition)
    {
        List<Student> result = new List<Student>();

        foreach (Student student in students)
        {
            if (condition(student))
            {
                result.Add(student);
            }
        }

        return result;
    }
}
```

متد `Filter` نمی‌داند شرط چیست. فقط می‌داند برای هر Student باید رفتار دریافتی را اجرا کند.

```csharp
StudentService service = new StudentService();

List<Student> adults = service.Filter(
    students,
    student => student.Age >= 18);

List<Student> olderThan20 = service.Filter(
    students,
    student => student.Age > 20);

List<Student> activeStudents = service.Filter(
    students,
    student => student.IsActive);

List<Student> namedMohammad = service.Filter(
    students,
    student => student.Name == "Mohammad");
```

الگوریتم پیمایش و ساخت لیست فقط یک بار نوشته شده است؛ caller فقط شرط را تغییر می‌دهد.

```text
students + condition
          ↓
       Filter
          ↓
دانشجوهایی که condition برای آن‌ها true است
```

## ۲۹. ارتباط با `Where`

قبلاً چنین کاری را با LINQ و `Where` نیز دیده‌ایم:

```csharp
List<Student> result = students
    .Where(student => student.Age > 20)
    .ToList();
```

`Where` نیز رفتاری شبیه `Func<Student, bool>` دریافت می‌کند: هر عضو را می‌گیرد و مشخص می‌کند نگه داشته شود یا نه.

متدی که خودمان نوشتیم کمک می‌کند منطق پشت `Where` را بهتر بفهمیم:

```text
Where پنهانی جادو نمی‌کند
روی اعضا حرکت می‌کند
شرط را برای هر عضو اجرا می‌کند
اعضای دارای نتیجهٔ true را نگه می‌دارد
```

در پروژهٔ واقعی معمولاً از `Where` استفاده می‌کنیم؛ نوشتن `Filter` برای فهم مفهوم delegate و callback بسیار مفید است.

## ۳۰. مثال حل‌شده: تبدیل نمره‌ها

می‌خواهیم یک عملیات دلخواه روی تمام نمره‌ها انجام دهیم:

```csharp
public static List<int> Transform(
    List<int> numbers,
    Func<int, int> operation)
{
    List<int> result = new List<int>();

    foreach (int number in numbers)
    {
        result.Add(operation(number));
    }

    return result;
}
```

دو برابرکردن:

```csharp
List<int> doubled = Transform(
    scores,
    score => score * 2);
```

اضافه‌کردن یک نمره:

```csharp
List<int> increased = Transform(
    scores,
    score => score + 1);
```

محدودکردن نمره به ۲۰:

```csharp
List<int> normalized = Transform(
    scores,
    score => score > 20 ? 20 : score);
```

`Transform` الگوریتم ثابت را دارد و نحوهٔ تبدیل را از caller می‌گیرد.

## ۳۱. مثال حل‌شده: اجرای پیام دلخواه

```csharp
public static void RegisterStudent(
    List<Student> students,
    Student student,
    Action<Student> onRegistered)
{
    students.Add(student);
    onRegistered(student);
}
```

Caller تصمیم می‌گیرد پس از ثبت چه کاری انجام شود:

```csharp
RegisterStudent(
    students,
    student,
    registeredStudent =>
        Console.WriteLine(
            $"Student {registeredStudent.Name} was registered."));
```

در این مثال رفتار دوم مقدار برنمی‌گرداند؛ بنابراین `Action<Student>` مناسب است.

این الگو یک callback ساده است: متد اصلی پس از انجام کار، رفتاری را که caller داده صدا می‌زند.

## ۳۲. مثال حل‌شده: محاسبهٔ تخفیف

```csharp
public static decimal CalculateFinalPrice(
    decimal price,
    Func<decimal, decimal> discount)
{
    decimal discountAmount = discount(price);
    return price - discountAmount;
}
```

تخفیف ده درصد:

```csharp
decimal finalPrice = CalculateFinalPrice(
    1_000_000m,
    price => price * 0.10m);
```

تخفیف ثابت:

```csharp
decimal finalPrice = CalculateFinalPrice(
    1_000_000m,
    price => 50_000m);
```

متد اصلی روش تخفیف را نمی‌داند؛ فقط رفتار محاسبهٔ مبلغ تخفیف را اجرا می‌کند.

## ۳۳. اشتباه‌های رایج

### اجرای متد به‌جای پاس‌دادن آن

```csharp
PerformCalculation operation = Add;       // درست
// PerformCalculation operation = Add(2, 3); // خروجی int است، نه متد
```

### امضای ناسازگار

```csharp
Func<int, int, int> operation =
    (x, y) => x + y;

// خروجی این lambda رشته است و سازگار نیست:
// operation = (x, y) => $"{x + y}";
```

### اشتباه در خواندن `Func`

در `Func<int, string, bool>`:

- `int` ورودی اول است؛
- `string` ورودی دوم است؛
- `bool` خروجی است.

### درنظرگرفتن type آخر Action به‌عنوان خروجی

`Action<int, string>` دو ورودی دارد و خروجی آن `void` است. قانون «type آخر خروجی است» فقط برای `Func` کاربرد دارد.

### lambda بسیار بزرگ

اگر lambda چندین شرط و ده‌ها خط دارد، تبدیل آن به متد نام‌دار معمولاً خواناتر است:

```csharp
bool CanRegister(Student student)
{
    // قوانین چندمرحله‌ای
    return true;
}

List<Student> result = service.Filter(
    students,
    CanRegister);
```

### نام‌های نامفهوم

برای تمرین می‌توان نام دلخواه گذاشت، اما در پروژه نام‌هایی مانند `PerformCalculation` یا `StudentFilter` از `HasanGholi` یا `int_int_int` قابل‌فهم‌ترند.

### استفاده از delegate بدون نیاز

اگر رفتار هیچ‌گاه تغییر نمی‌کند، اضافه‌کردن delegate فقط کد را پیچیده می‌کند. Delegate زمانی ارزش دارد که caller واقعاً باید رفتار را انتخاب یا ارسال کند.

## ۳۴. مسیر کامل حل مسئله

```text
متدهای جدا برای Add و Sub
          ↓
انتخاب با string و switch
          ↓
مشکل: Calculator باید همهٔ رفتارها را بداند
          ↓
پاس‌دادن object دارای Invoke
          ↓
قرارداد مشترک با Operation abstract
          ↓
مشکل: برای هر رفتار کوچک یک class لازم است
          ↓
Delegate به‌عنوان reference type-safe به متد
          ↓
پاس‌دادن method group
          ↓
Lambda برای رفتار کوتاه و بی‌نام
          ↓
Func و Action برای حذف delegateهای تکراری
          ↓
متدهای عمومی مثل Filter که رفتار را از caller می‌گیرند
```

## ۳۵. پرسش‌های مرور جلسه

1. استفاده از `string` برای انتخاب عملیات چه مشکلاتی دارد؟
2. راه‌حل کلاس abstract چگونه رفتار را منتقل می‌کند؟
3. چرا همهٔ فرزندهای `Operation` متدی به نام `Invoke` دارند؟
4. Delegate چیست و چرا یک type محسوب می‌شود؟
5. compatible signature یعنی چه؟
6. تفاوت `Add` و `Add(2, 3)` هنگام assignment چیست؟
7. `Invoke` چه کاری انجام می‌دهد و شکل کوتاه‌تر آن چیست؟
8. method group چیست؟
9. expression-bodied method چه تفاوتی با lambda دارد؟
10. Lambda Expression چیست؟
11. در `Func<int, string, bool>` ورودی‌ها و خروجی کدام‌اند؟
12. چرا `Action<int, string>` خروجی `string` ندارد؟
13. `Func<int>` چه متدی را نمایش می‌دهد؟
14. `Action` بدون type argument چه شکلی از متد را می‌پذیرد؟
15. `Func<Student, bool>` چرا برای فیلتر مناسب است؟
16. متد `Filter` چگونه بدون دانستن شرط واقعی کار می‌کند؟
17. چه زمانی یک متد نام‌دار از lambda بزرگ بهتر است؟
18. چه زمانی پاس‌دادن رفتار اصلاً لازم نیست؟

## ۳۶. تمرین‌ها

### تمرین ۱: Delegate سفارشی

Delegateای به نام `NumberOperation` تعریف کن که دو `double` بگیرد و یک `double` برگرداند. متدهای جمع، تفریق و میانگین را با آن اجرا کن.

### تمرین ۲: Method group

دو متد سازگار با `Func<int, int, int>` بنویس. یک بار آن‌ها را ابتدا در متغیر delegate قرار بده و بار دیگر مستقیم به `Calculate` ارسال کن.

### تمرین ۳: محیط و مساحت

با یک `Calculate` مبتنی بر `Func<int, int, int>`، محیط و مساحت مستطیل را با دو lambda جدا محاسبه کن. خود Calculator نباید تغییر کند.

### تمرین ۴: Lambda block

یک lambda بنویس که دو عدد بگیرد، صفر بودن عدد دوم را بررسی کند و سپس تقسیم را انجام دهد. برای حالت صفر Exception مناسب ایجاد کن.

### تمرین ۵: سه ورودی

متدی بنویس که سه عدد و `Func<int, int, int, int>` بگیرد. با lambdaهای مختلف مجموع، بزرگ‌ترین مقدار ساده و فرمول `(2 * x) + y - z` را محاسبه کن.

### تمرین ۶: Action

متدی بنویس که نام دانشجو و `Action<string>` بگیرد. یک بار نام را با پیام خوشامد و بار دیگر با حروف بزرگ چاپ کن.

### تمرین ۷: فیلتر دانشجوها

با متد `Filter` این لیست‌ها را تولید کن:

- دانشجوهای ۱۸ سال یا بیشتر؛
- دانشجوهای غیرفعال؛
- دانشجوهایی که نامشان با `A` شروع می‌شود؛
- دانشجوهایی که سنشان بین ۲۰ و ۳۰ است.

### تمرین ۸: تبدیل لیست

متد `Transform` را برای `List<int>` بنویس و با آن مربع اعداد، دو برابر اعداد و قدرمطلق اعداد را تولید کن.

### تمرین ۹: قیمت نهایی

متدی بنویس که قیمت و `Func<decimal, decimal>` بگیرد. سه سیاست تخفیف ثابت، درصدی و بدون تخفیف را با lambda پیاده‌سازی کن.

### تمرین ۱۰: مقایسهٔ طراحی‌ها

یک عملیات تازه به نام توان ساده یا `x * x + y` را با این سه روش پیاده‌سازی کن و حجم تغییرات را مقایسه کن:

1. `switch` و string؛
2. کلاس فرزند `Operation`؛
3. lambda و `Func`.

## جمع‌بندی

Delegate یک type است که reference متدهای دارای امضای سازگار را نگه می‌دارد. به کمک delegate می‌توانیم رفتار را به متد دیگری پاس بدهیم؛ در نتیجه متدی مثل `Calculate` یا `Filter` الگوریتم کلی را نگه می‌دارد و caller بخش متغیر رفتار را تعیین می‌کند.

Lambda Expression راه کوتاه نوشتن یک anonymous function است. می‌توانیم آن را در متغیر delegate قرار دهیم یا مستقیم به متدی مثل `Calculate` بدهیم. `Func` برای رفتار دارای خروجی استفاده می‌شود و آخرین type آن خروجی است. `Action` برای رفتار بدون خروجی است و تمام typeهای آن ورودی هستند.

نکتهٔ اصلی جلسه این نیست که همهٔ متدها را به lambda تبدیل کنیم. باید تشخیص دهیم کجا رفتار متغیر است و پاس‌دادن آن باعث حذف `switch`های رو‌به‌رشد، کاهش تغییرات و قابل‌استفاده‌ترشدن الگوریتم می‌شود.

## پیش‌نیازها و ادامهٔ مسیر

- [جلسهٔ چهارم: متدها](session-04.md)
- [جلسهٔ نهم: ارث‌بری و polymorphism](session-09.md)
- [جلسهٔ یازدهم: Interface، List و extension method](session-11.md)
- [جلسهٔ پانزدهم: فایل و Repository Pattern](session-15.md)

