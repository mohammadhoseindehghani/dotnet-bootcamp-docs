---
title: جلسهٔ هفدهم · Generic، Dictionary، LINQ و IEnumerable
---

# جلسهٔ هفدهم · Genericها و کار با داده‌ها به کمک LINQ

<div class="lesson-intro">تاریخ برگزاری: <bdi dir="ltr">1405/09/19</bdi><br>در این جلسه از تکرار متدها برای typeهای مختلف به Generic Method و Generic Class رسیدیم، کلاس‌های دارای چند type parameter را دیدیم، با Dictionary و Result&lt;T&gt; آشنا شدیم و در ادامه Generic Extension Method، LINQ و IEnumerable&lt;T&gt; را با مثال‌های عملی بررسی کردیم.</div>

هدف Generic این است که یک الگوریتم یا ساختار را یک بار بنویسیم، بدون اینکه type safety را از دست بدهیم. سپس می‌بینیم بسیاری از ابزارهایی که قبلاً استفاده کرده‌ایم—مثل `List<T>`، `Func<T, TResult>` و `Action<T>`—از ابتدا generic بوده‌اند.

## ۱. مسئلهٔ تکرار برای typeهای مختلف

می‌خواهیم اولین عضو یک آرایه را برگردانیم:

```csharp
public static class Utility
{
    public static int GetFirst(int[] array)
    {
        return array[0];
    }

    public static string GetFirst(string[] array)
    {
        return array[0];
    }

    public static double GetFirst(double[] array)
    {
        return array[0];
    }
}
```

استفاده:

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };
string[] names = { "Rasool", "Reza", "Hasan", "Zahra" };
double[] prices = { 12.5, 13.5, 14.5, 15.5 };

int firstNumber = Utility.GetFirst(numbers);
string firstName = Utility.GetFirst(names);
double firstPrice = Utility.GetFirst(prices);

Console.WriteLine(firstNumber);
Console.WriteLine(firstName);
Console.WriteLine(firstPrice);
```

هر سه overload دقیقاً یک کار انجام می‌دهند:

```text
آرایه را بگیر
عضو index صفر را برگردان
```

فقط type ورودی و خروجی فرق دارد. اگر `Student[]`، `bool[]` یا `Course[]` نیز اضافه شود، باید همان الگوریتم را دوباره بنویسیم.

## ۲. چرا overload به‌تنهایی کافی نیست؟

Overload زمانی مفید است که یک عملیات برای ورودی‌های مختلف رفتار واقعاً متفاوتی داشته باشد. اما در این مثال بدنه‌ها تکراری‌اند.

مشکلات:

- کد تکراری زیاد می‌شود؛
- برای هر type تازه باید متد تازه بنویسیم؛
- تغییر الگوریتم باید در همهٔ overloadها تکرار شود؛
- احتمال فراموش‌کردن یکی از نسخه‌ها بالا می‌رود.

به یک جای خالی برای type نیاز داریم:

```text
یک آرایه از «هر type مشخص» بگیر
عضوی از همان type برگردان
```

## ۳. راه‌حل موقت با `object`

با دانسته‌های قبلی می‌توانیم از `object` استفاده کنیم:

```csharp
public static object GetFirst(object[] array)
{
    return array[0];
}
```

استفاده:

```csharp
object[] numbers = { 1, 2, 3, 4, 5 };
object[] names = { "Rasool", "Reza", "Hasan", "Zahra" };
object[] prices = { 12.5, 13.5, 14.5, 15.5 };

int firstNumber = (int)Utility.GetFirst(numbers);
string firstName = (string)Utility.GetFirst(names);
double firstPrice = (double)Utility.GetFirst(prices);
```

### مزیت

یک متد می‌تواند مقدارهایی با typeهای مختلف بگیرد.

### مشکل اول: cast اجباری

خروجی متد فقط `object` است. caller باید type واقعی را بداند و cast کند.

### مشکل دوم: خطای زمان اجرا

این کد compile می‌شود ولی هنگام اجرا خطا می‌دهد:

```csharp
object[] names = { "Rasool", "Reza" };
int value = (int)Utility.GetFirst(names);
```

Compiler نمی‌تواند cast اشتباه را زود تشخیص دهد؛ `InvalidCastException` هنگام اجرا رخ می‌دهد.

### مشکل سوم: Boxing

قرارگرفتن `int` و `double` داخل `object[]` باعث Boxing می‌شود. هنگام cast دوباره Unboxing انجام می‌شود.

### مشکل چهارم: از دست‌رفتن معنی type

امضای متد نمی‌گوید خروجی باید با type اعضای آرایه یکسان باشد:

```csharp
object GetFirst(object[] array)
```

Genericها دقیقاً برای حل این مشکل ساخته شده‌اند.

## ۴. اولین Generic Method

```csharp
public static T GetFirst<T>(T[] array)
{
    return array[0];
}
```

بیایید syntax را بخش‌بندی کنیم:

```text
public static T GetFirst<T>(T[] array)
              │         │   │
              │         │   └── آرایه‌ای از T
              │         └────── معرفی type parameter
              └──────────────── خروجی از همان T
```

`T` یک type واقعی و ثابت نیست؛ **type parameter** است. هنگام استفاده، type واقعی جای آن قرار می‌گیرد.

```csharp
Utility.GetFirst<int>(numbers);
```

در این فراخوانی، `T` برابر `int` می‌شود:

```text
T[]  → int[]
T    → int
```

برای رشته:

```text
T[]  → string[]
T    → string
```

## ۵. استفادهٔ صریح از Generic Method

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };
string[] names = { "Rasool", "Reza", "Hasan", "Zahra" };
double[] prices = { 12.5, 13.5, 14.5, 15.5 };

int firstNumber = Utility.GetFirst<int>(numbers);
string firstName = Utility.GetFirst<string>(names);
double firstPrice = Utility.GetFirst<double>(prices);
```

عبارت داخل angle bracket نوع جایگزین `T` را تعیین می‌کند:

```csharp
GetFirst<int>
GetFirst<string>
GetFirst<double>
```

یک الگوریتم داریم، اما compiler برای هر استفاده رابطهٔ typeها را کنترل می‌کند.

## ۶. Type Inference

معمولاً لازم نیست type را صریح بنویسیم:

```csharp
int firstNumber = Utility.GetFirst(numbers);
string firstName = Utility.GetFirst(names);
double firstPrice = Utility.GetFirst(prices);
```

Compiler از نوع argument می‌فهمد `T` چیست:

```text
argument از نوع int[] است
parameter از نوع T[] است
پس T باید int باشد
```

این قابلیت **generic type inference** نام دارد. نوشتن `<int>` غلط نیست، اما وقتی compiler می‌تواند type را بفهمد، حذف آن خواناتر است.

## ۷. Type safety بدون cast

Generic Method این رابطه را تضمین می‌کند:

```text
ورودی T[] است
خروجی T است
```

پس این assignment اشتباه هنگام compile مشخص می‌شود:

```csharp
string[] names = { "Rasool", "Sara" };

// خروجی string است و داخل int قرار نمی‌گیرد:
// int first = Utility.GetFirst(names);
```

دیگر cast دستی، Boxing غیرضروری و حدس‌زدن type خروجی لازم نیست.

## ۸. چند Generic Method کاربردی

```csharp
public static class Utility
{
    public static T GetFirst<T>(T[] array)
    {
        return array[0];
    }

    public static T GetLast<T>(T[] array)
    {
        return array[array.Length - 1];
    }

    public static T GetMiddle<T>(T[] array)
    {
        return array[array.Length / 2];
    }
}
```

استفاده با typeهای مختلف:

```csharp
int lastNumber = Utility.GetLast(numbers);
string middleName = Utility.GetMiddle(names);
double firstPrice = Utility.GetFirst(prices);
```

برای آرایه با تعداد زوج، `array.Length / 2` عضو سمت راستِ دو عضو میانی را برمی‌گرداند. مثلاً در آرایهٔ چهارعضوی index برابر `2` می‌شود.

### نسخهٔ امن‌تر برای آرایهٔ خالی

تمام متدهای بالا فرض می‌کنند آرایه حداقل یک عضو دارد. بهتر است قرارداد را بررسی کنیم:

```csharp
public static T GetFirst<T>(T[] array)
{
    if (array.Length == 0)
    {
        throw new ArgumentException(
            "The array must contain at least one item.",
            nameof(array));
    }

    return array[0];
}
```

Generic بودن، نیاز به validation را حذف نمی‌کند.

## ۹. مثال Generic Method: جابه‌جایی دو مقدار

بدون Generic باید برای هر type یک نسخه بنویسیم. نسخهٔ generic:

```csharp
public static void Swap<T>(ref T first, ref T second)
{
    T temporary = first;
    first = second;
    second = temporary;
}
```

استفاده:

```csharp
int x = 10;
int y = 20;
Utility.Swap(ref x, ref y);

string firstName = "Ali";
string secondName = "Sara";
Utility.Swap(ref firstName, ref secondName);
```

متغیر `temporary` نیز از نوع `T` است، بنابراین برای `int`، `string` یا `Student` کار می‌کند.

## ۱۰. مثال Generic Method با دو type parameter

یک متد generic فقط به یک type parameter محدود نیست:

```csharp
public static string Describe<TValue, TLabel>(
    TValue value,
    TLabel label)
{
    return $"{label}: {value}";
}
```

استفاده:

```csharp
string first = Utility.Describe<int, string>(20, "Age");
string second = Utility.Describe<double, int>(19.5, 101);
```

با inference:

```csharp
string text = Utility.Describe(20, "Age");
```

Compiler از دو argument، `TValue` و `TLabel` را جداگانه تشخیص می‌دهد.

## ۱۱. آیا کلاس هم می‌تواند Generic باشد؟

بله. وقتی چندین member یک کلاس با یک type مشترک کار می‌کنند، type parameter را روی خود کلاس قرار می‌دهیم:

```csharp
public static class Utility<T>
{
    public static T GetFirst(T[] array)
    {
        return array[0];
    }

    public static T GetLast(T[] array)
    {
        return array[array.Length - 1];
    }

    public static T GetMiddle(T[] array)
    {
        return array[array.Length / 2];
    }
}
```

استفاده:

```csharp
int firstNumber = Utility<int>.GetFirst(numbers);
string firstName = Utility<string>.GetFirst(names);
double firstPrice = Utility<double>.GetFirst(prices);
```

اینجا type هنگام انتخاب کلاس مشخص می‌شود:

```csharp
Utility<int>
Utility<string>
Utility<Student>
```

تمام متدهای همان کلاس از `T` استفاده می‌کنند.

## ۱۲. Generic Method یا Generic Class؟

### Generic Method

```csharp
public static T GetFirst<T>(T[] array)
```

مناسب زمانی است که فقط یک یا چند متد مستقل به type parameter نیاز دارند.

### Generic Class

```csharp
public class Box<T>
```

مناسب زمانی است که data و چند member کلاس همگی با همان type کار می‌کنند.

| پرسش | انتخاب مناسب |
| --- | --- |
| فقط یک عملیات با typeهای مختلف کار می‌کند؟ | Generic Method |
| خود object باید مقداری از type مشخص نگه دارد؟ | Generic Class |
| چند property و method از یک T مشترک استفاده می‌کنند؟ | Generic Class |

## ۱۳. مثال Generic Class: جعبهٔ مقدار

```csharp
public class Box<T>
{
    public Box(T value)
    {
        Value = value;
    }

    public T Value { get; set; }
}
```

استفاده:

```csharp
Box<int> numberBox = new Box<int>(25);
Box<string> messageBox = new Box<string>("Hello");
Box<Student> studentBox = new Box<Student>(student);
```

هر object type مشخص خود را دارد:

```text
Box<int>      فقط int نگه می‌دارد
Box<string>   فقط string نگه می‌دارد
Box<Student>  فقط Student نگه می‌دارد
```

## ۱۴. کلاس Generic با دو type parameter

گاهی یک کلاس باید دو type مستقل داشته باشد:

```csharp
public class Pair<TKey, TValue>
{
    public Pair(TKey key, TValue value)
    {
        Key = key;
        Value = value;
    }

    public TKey Key { get; set; }
    public TValue Value { get; set; }
}
```

استفاده‌های متفاوت:

```csharp
Pair<int, string> studentName =
    new Pair<int, string>(101, "Sara");

Pair<string, double> productPrice =
    new Pair<string, double>("Laptop", 1250.50);

Pair<string, Student> studentByUserName =
    new Pair<string, Student>("sara.a", student);
```

`TKey` و `TValue` نام‌های قراردادی‌اند. می‌توانیم نام دیگری انتخاب کنیم، اما نام معنادار خوانایی را بالا می‌برد.

## ۱۵. مثال دفترچه با دو type

```csharp
public class Contact<TName, TNumber>
{
    public Contact(TName name, TNumber number)
    {
        Name = name;
        Number = number;
    }

    public TName Name { get; set; }
    public TNumber Number { get; set; }

    public override string ToString()
    {
        return $"{Name}: {Number}";
    }
}

public class ContactBook<TName, TNumber>
{
    public List<Contact<TName, TNumber>> Items { get; set; }
        = new List<Contact<TName, TNumber>>();

    public void Add(TName name, TNumber number)
    {
        Items.Add(new Contact<TName, TNumber>(name, number));
    }

    public Contact<TName, TNumber> GetFirst()
    {
        return Items.First();
    }
}
```

استفاده:

```csharp
ContactBook<string, string> mobileContacts = new();
mobileContacts.Add("Sara", "09121234567");

ContactBook<int, long> numericContacts = new();
numericContacts.Add(101, 989121234567);
```

متد `First` از LINQ است و جلوتر آن را دقیق‌تر بررسی می‌کنیم. این متد فرض می‌کند حداقل یک عضو وجود دارد و برای collection خالی Exception ایجاد می‌کند.

## ۱۶. Genericهایی که قبلاً استفاده کرده بودیم

Generic مفهوم کاملاً تازه‌ای نیست؛ قبلاً بدون دانستن جزئیات از آن استفاده کرده‌ایم.

### `List<T>`

```csharp
List<int> numbers;
List<string> names;
List<Student> students;
```

### `Func` و `Action`

```csharp
Func<int, int, int> calculate;
Func<Student, bool> condition;
Action<string> showMessage;
```

### نتیجه

```text
T یک جای خالی type-safe است
و هنگام استفاده با type واقعی پر می‌شود
```

### مدل سادهٔ Student برای مثال‌های این جلسه

در مثال‌های Dictionary و LINQ از این مدل ساده استفاده می‌کنیم:

```csharp
public class Student
{
    public Student(
        string name,
        int age,
        int score,
        bool isActive = true)
    {
        Name = name;
        Age = age;
        Score = score;
        IsActive = isActive;
    }

    public int Id { get; set; }
    public string UserName { get; set; } = "";
    public string Name { get; set; }
    public int Age { get; set; }
    public int Score { get; set; }
    public bool IsActive { get; set; }
}
```

این مدل فقط برای اجرای مثال‌های جزوه است و می‌توان آن را با Student پروژهٔ گلستان هماهنگ کرد.

## ۱۷. آشنایی با `Dictionary<TKey, TValue>`

`Dictionary` یک collection generic است که داده را به‌شکل **key/value** نگه می‌دارد.

```text
Key          Value
-----------  ----------------
101          Student object
102          Student object
103          Student object
```

Key برای پیدا کردن Value استفاده می‌شود و در هر Dictionary باید یکتا باشد.

```csharp
Dictionary<int, string> studentNames =
    new Dictionary<int, string>();
```

- `int` type کلید است؛
- `string` type مقدار است.

## ۱۸. افزودن و خواندن مقدار در Dictionary

```csharp
Dictionary<int, string> studentNames = new();

studentNames.Add(101, "Sara");
studentNames.Add(102, "Ali");
studentNames.Add(103, "Mina");

string name = studentNames[102];
Console.WriteLine(name); // Ali
```

با indexer و key به value می‌رسیم:

```csharp
studentNames[102]
```

اگر key وجود نداشته باشد، خواندن با indexer یک `KeyNotFoundException` ایجاد می‌کند.

## ۱۹. افزودن یا تغییر با Indexer

```csharp
studentNames[104] = "Reza"; // افزودن، چون key وجود ندارد
studentNames[104] = "Hasan"; // تغییر value همان key
```

اما `Add` برای key تکراری خطا می‌دهد:

```csharp
studentNames.Add(101, "Another Student");
```

پس:

| روش | key جدید | key موجود |
| --- | --- | --- |
| `Add` | اضافه می‌کند | Exception |
| indexer | اضافه می‌کند | مقدار را جایگزین می‌کند |

## ۲۰. خواندن امن با `TryGetValue`

```csharp
if (studentNames.TryGetValue(105, out string? name))
{
    Console.WriteLine(name);
}
else
{
    Console.WriteLine("Student was not found.");
}
```

`TryGetValue` دو کار را یک‌جا انجام می‌دهد:

1. وجود key را بررسی می‌کند؛
2. اگر وجود داشت value را داخل متغیر `name` قرار می‌دهد.

برای خواندن value معمولاً از ترکیب `ContainsKey` و indexer بهتر است، چون lookup را دوبار تکرار نمی‌کنیم.

## ۲۱. Dictionary با objectهای Student

```csharp
Dictionary<int, Student> studentsById = new();

studentsById.Add(
    101,
    new Student("Rasool", 40, 20));

studentsById.Add(
    102,
    new Student("Sara", 22, 16));

if (studentsById.TryGetValue(102, out Student? student))
{
    Console.WriteLine(student.Name);
}
```

در این سناریو شناسهٔ دانشجو key و خود Student value است.

### پیمایش Dictionary

```csharp
foreach (KeyValuePair<int, Student> item in studentsById)
{
    Console.WriteLine($"{item.Key}: {item.Value.Name}");
}
```

`KeyValuePair<TKey, TValue>` نیز یک type generic است.

## ۲۲. چند کاربرد واقعی Dictionary

### کد درس به نام درس

```csharp
Dictionary<string, string> courseNames = new()
{
    ["CS101"] = "C# Basics",
    ["DB201"] = "SQL Server",
    ["WEB301"] = "ASP.NET Core"
};
```

### شمارش تکرار کلمه‌ها

```csharp
string[] words = { "csharp", "sql", "csharp", "web" };
Dictionary<string, int> counts = new();

foreach (string word in words)
{
    if (counts.ContainsKey(word))
    {
        counts[word]++;
    }
    else
    {
        counts[word] = 1;
    }
}
```

### تنظیمات برنامه

```csharp
Dictionary<string, string> settings = new()
{
    ["Theme"] = "Dark",
    ["Language"] = "fa",
    ["PageSize"] = "20"
};
```

Dictionary زمانی مناسب است که با یک key یکتا بخواهیم سریع به value برسیم.

## ۲۳. آشنایی کوتاه با Result Pattern

گاهی یک عملیات علاوه بر data باید موفقیت یا شکست و پیام را نیز برگرداند. یک مدل generic می‌تواند برای dataهای مختلف استفاده شود:

```csharp
public class Result<T>
{
    public bool IsSuccess { get; }
    public string? Message { get; }
    public T? Data { get; }

    private Result(
        bool isSuccess,
        string? message,
        T? data)
    {
        IsSuccess = isSuccess;
        Message = message;
        Data = data;
    }

    public static Result<T> Success(
        T data,
        string? message = null)
    {
        return new Result<T>(true, message, data);
    }

    public static Result<T> Failure(string message)
    {
        return new Result<T>(false, message, default);
    }
}
```

استفاده برای Student:

```csharp
Result<Student> result =
    Result<Student>.Success(student, "Student was found.");
```

استفاده برای لیست:

```csharp
Result<List<Student>> result =
    Result<List<Student>>.Success(students);
```

شکست:

```csharp
Result<Student> result =
    Result<Student>.Failure("Student was not found.");
```

`T` اجازه می‌دهد همان ساختار نتیجه برای Student، Course، عدد یا List استفاده شود.

> Result Pattern جای تمام Exceptionها را نمی‌گیرد. انتخاب میان Result و Exception به قرارداد برنامه بستگی دارد. فعلاً هدف دیدن یک کاربرد واقعی Generic Class است.

## ۲۴. بازگشت به مسئلهٔ «به شرط اینکه»

یک لیست عدد داریم و فقط عددهای بزرگ‌تر از ۲۰ را می‌خواهیم:

```csharp
List<int> numbers = new List<int>
{
    11, 52, 13, 31, 14, 7, 44, 9, 10
};

List<int> result = new List<int>();

foreach (int number in numbers)
{
    if (number > 20)
    {
        result.Add(number);
    }
}
```

قسمت متغیر الگوریتم فقط شرط است. از جلسهٔ Delegate می‌دانیم می‌توانیم شرط را با `Func<int, bool>` دریافت کنیم.

## ۲۵. Extension Method برای `List<int>`

```csharp
public static class ListExtensions
{
    public static List<int> BeSharteInke(
        this List<int> list,
        Func<int, bool> condition)
    {
        List<int> result = new List<int>();

        foreach (int number in list)
        {
            if (condition(number))
            {
                result.Add(number);
            }
        }

        return result;
    }
}
```

استفاده:

```csharp
List<int> selected = numbers.BeSharteInke(
    (int x) => x > 20 || x < 10);
```

یا عددهای زوج:

```csharp
List<int> evenNumbers = numbers.BeSharteInke(
    (int x) => x % 2 == 0);
```

## ۲۶. چرا type پارامتر Lambda را حذف می‌کنیم؟

امضای متد مشخص کرده است:

```csharp
Func<int, bool> condition
```

پس compiler می‌داند parameter ورودی lambda باید `int` باشد:

```csharp
numbers.BeSharteInke((x) => x % 2 == 0);
```

این همان type inference است.

اگر lambda فقط یک parameter داشته باشد، پرانتز نیز اختیاری است:

```csharp
numbers.BeSharteInke(x => x % 2 == 0);
```

هر سه شکل یک معنی دارند:

```csharp
(int x) => x % 2 == 0
(x) => x % 2 == 0
x => x % 2 == 0
```

برای صفر یا بیش از یک parameter پرانتز لازم است.

## ۲۷. Generic Extension Method برای همهٔ Listها

نسخهٔ قبلی فقط برای `List<int>` بود. آن را generic می‌کنیم:

```csharp
public static class ListExtensions
{
    public static List<T> BeSharteInke<T>(
        this List<T> list,
        Func<T, bool> condition)
    {
        List<T> result = new List<T>();

        foreach (T item in list)
        {
            if (condition(item))
            {
                result.Add(item);
            }
        }

        return result;
    }
}
```

اکنون برای هر `List<T>` کار می‌کند:

```csharp
List<int> evenNumbers = numbers
    .BeSharteInke(number => number % 2 == 0);

List<string> longNames = names
    .BeSharteInke(name => name.Length > 4);

List<Student> activeStudents = students
    .BeSharteInke(student => student.IsActive);
```

Compiler از `List<int>` یا `List<Student>` نوع `T` را تشخیص می‌دهد.

## ۲۸. همین ایده قبلاً در LINQ وجود دارد

کاری که با `BeSharteInke` انجام دادیم، شبیه `Where` است:

```csharp
List<int> evenNumbers = numbers
    .Where(number => number % 2 == 0)
    .ToList();
```

LINQ مجموعه‌ای از ابزارهای query برای داده‌هاست. بسیاری از متدهای آن به‌شکل Generic Extension Method روی `IEnumerable<T>` تعریف شده‌اند.

در پروژه‌های معمول .NET این متدها از کتابخانه‌های استاندارد framework و namespace زیر می‌آیند:

```csharp
using System.Linq;
```

در Console Projectهای جدید ممکن است implicit usings باعث شود بدون نوشتن این خط نیز LINQ در دسترس باشد. معمولاً برای LINQ استاندارد نیازی به نصب NuGet package جدا نداریم.

## ۲۹. `IEnumerable<T>` چیست؟

`IEnumerable<T>` یک interface است که مفهوم سادهٔ زیر را بیان می‌کند:

> می‌توان اعضای این مجموعه را یکی‌یکی پیمایش کرد.

آرایه، `List<T>` و بسیاری از collectionهای دیگر این قرارداد را پیاده‌سازی می‌کنند. به همین دلیل `foreach` روی آن‌ها کار می‌کند.

```text
IEnumerable<Student>
        ▲
        │ پیاده‌سازی قرارداد پیمایش
List<Student>
```

از نظر آموزشی گاهی آن را «والد مشترک collectionها» می‌نامند، اما دقیق‌تر این است که بگوییم یک **interface مشترک برای پیمایش** است؛ نه اینکه الزاماً کلاس پدر همهٔ collectionهای دنیا باشد.

## ۳۰. چرا LINQ روی List کار می‌کند؟

متدهایی مثل `Where` برای `IEnumerable<T>` نوشته شده‌اند. چون `List<T>` خودش `IEnumerable<T>` است، می‌توانیم آن extension methodها را روی List صدا بزنیم.

```text
Where برای IEnumerable<T> تعریف شده
                ▲
                │ List<T> این قرارداد را دارد
                │
          students.Where(...)
```

همین متد روی آرایه نیز قابل استفاده است:

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };

IEnumerable<int> evenNumbers =
    numbers.Where(number => number % 2 == 0);
```

## ۳۱. چرا خروجی `Where` یک `IEnumerable<T>` است؟

```csharp
IEnumerable<Student> result = students.Where(
    student => student.Age > 20);
```

`Where` قول می‌دهد خروجی قابل پیمایش است، اما قول نمی‌دهد حتماً یک `List<Student>` باشد. این انعطاف اجازه می‌دهد LINQ نتیجه را بدون ساخت فوری List نمایش دهد.

اگر واقعاً List لازم داریم:

```csharp
List<Student> result = students
    .Where(student => student.Age > 20)
    .ToList();
```

پس از `ToList`، memberهای مخصوص List مثل `Add` و `Remove` نیز در دسترس‌اند.

## ۳۲. Deferred Execution به زبان ساده

بسیاری از queryهای LINQ مثل `Where` همان لحظه تمام اعضا را بررسی نمی‌کنند. آن‌ها ابتدا «روش انجام query» را می‌سازند و هنگام پیمایش اجرا می‌شوند.

```csharp
IEnumerable<int> query = numbers
    .Where(number => number > 20);

// query هنگام foreach واقعاً پیمایش می‌شود.
foreach (int number in query)
{
    Console.WriteLine(number);
}
```

`ToList` query را همان لحظه اجرا و نتیجه را داخل یک List ذخیره می‌کند:

```csharp
List<int> result = numbers
    .Where(number => number > 20)
    .ToList();
```

```text
Where       ساختن مسیر query
foreach     اجرای query هنگام پیمایش
ToList      اجرای query و ذخیرهٔ نتیجه در List
```

برای شروع همین مدل ذهنی کافی است.

## ۳۳. `Where`: فیلترکردن

```csharp
List<int> evenNumbers = numbers
    .Where(number => number % 2 == 0)
    .ToList();
```

چند مثال Student:

```csharp
List<Student> adults = students
    .Where(student => student.Age >= 18)
    .ToList();

List<Student> passedStudents = students
    .Where(student => student.Score >= 10)
    .ToList();

List<Student> activeAdults = students
    .Where(student =>
        student.IsActive && student.Age >= 18)
    .ToList();
```

`Where` می‌تواند صفر، یک یا چند عضو برگرداند و به‌خاطر خالی‌بودن نتیجه Exception ایجاد نمی‌کند.

## ۳۴. شرط ترکیبی روی Student

```csharp
List<Student> students = new List<Student>
{
    new Student("Rasool", 40, 20),
    new Student("Reza", 30, 19),
    new Student("Hasan", 20, 18),
    new Student("Ali", 18, 17),
    new Student("Sara", 22, 16),
    new Student("Mina", 31, 12),
    new Student("Zahra", 25, 10)
};

List<Student> result = students
    .Where(student =>
        student.Age > 25 &&
        student.Score < 17 &&
        student.Name.StartsWith("R") &&
        student.Name.Length > 5)
    .ToList();
```

این query ممکن است لیست خالی برگرداند؛ چون باید **تمام** شرط‌های متصل با `&&` هم‌زمان درست باشند. خالی‌شدن نتیجه خطا نیست.

برای فهم بهتر، شرط‌ها را یکی‌یکی اضافه کن و پس از هر مرحله نتیجه را بررسی کن.

## ۳۵. `Any`: آیا حداقل یک عضو وجود دارد؟

بدون شرط:

```csharp
bool hasAnyStudent = students.Any();
```

با شرط:

```csharp
bool hasMinorStudent = students.Any(
    student => student.Age < 18);

bool hasPerfectScore = students.Any(
    student => student.Score == 20);
```

`Any` به‌محض پیدا کردن اولین عضو مناسب متوقف می‌شود. اگر فقط وجود عضو مهم است، از این روش استفاده کن:

```csharp
bool exists = students.Any(student => student.Id == id);
```

نه این روش غیرضروری:

```csharp
bool exists = students
    .Where(student => student.Id == id)
    .Count() > 0;
```

## ۳۶. `First` و `FirstOrDefault`

### `First`

اولین عضو را برمی‌گرداند و اگر نتیجه خالی باشد Exception ایجاد می‌کند:

```csharp
Student firstAdult = students.First(
    student => student.Age >= 18);
```

### `FirstOrDefault`

اگر عضو پیدا نشود، مقدار پیش‌فرض type را برمی‌گرداند:

```csharp
Student? student = students.FirstOrDefault(
    item => item.Id == 999);

if (student == null)
{
    Console.WriteLine("Student was not found.");
}
```

برای reference type، مقدار پیش‌فرض معمولاً `null` است. برای `int` مقدار پیش‌فرض `0` است؛ بنابراین باید دقت کنیم صفر شاید خودش یک مقدار معتبر باشد.

## ۳۷. `Single` و `SingleOrDefault`

`Single` می‌گوید انتظار داریم **دقیقاً یک عضو** وجود داشته باشد:

```csharp
Student student = students.Single(
    item => item.Id == 101);
```

حالت‌ها:

| تعداد عضو مطابق | `Single` |
| --- | --- |
| صفر | Exception |
| یک | همان عضو |
| بیشتر از یک | Exception |

`SingleOrDefault` صفر عضو را قبول می‌کند، ولی بیشتر از یک عضو را نه:

| تعداد عضو مطابق | `SingleOrDefault` |
| --- | --- |
| صفر | مقدار پیش‌فرض، مثل `null` |
| یک | همان عضو |
| بیشتر از یک | Exception |

```csharp
Student? student = students.SingleOrDefault(
    item => item.UserName == userName);
```

این انتخاب زمانی معنی دارد که `UserName` باید یکتا باشد و وجود نداشتن نیز قابل‌قبول است.

## ۳۸. مقایسهٔ First و Single

| متد | صفر عضو | یک عضو | چند عضو | مفهوم |
| --- | --- | --- | --- | --- |
| `First` | Exception | اولی | اولی | حداقل یکی لازم است. |
| `FirstOrDefault` | default | اولی | اولی | ممکن است هیچ‌کدام نباشد. |
| `Single` | Exception | همان | Exception | دقیقاً یکی باید باشد. |
| `SingleOrDefault` | default | همان | Exception | صفر یا دقیقاً یکی مجاز است. |

از نظر اجرا، `First` پس از یافتن اولین عضو می‌تواند متوقف شود. `Single` باید بررسی کند عضو دوم وجود ندارد؛ بنابراین ممکن است اعضای بیشتری را بررسی کند. اما انتخاب اصلی باید بر اساس **معنی و انتظار داده** باشد، نه صرفاً سرعت.

اگر انتظار uniqueness داریم، `Single` خطای دادهٔ تکراری را آشکار می‌کند. `First` آن را مخفی می‌کند و فقط اولین مورد را می‌دهد.

## ۳۹. `Find` در `List<T>`

`Find` متد خود `List<T>` است، نه یکی از operatorهای LINQ:

```csharp
Student? student = students.Find(
    item => item.Id == 101);
```

مثل `FirstOrDefault` اولین عضو مطابق را می‌دهد و اگر پیدا نشود default برمی‌گرداند.

تفاوت مهم:

- `Find` فقط روی `List<T>` موجود است؛
- `FirstOrDefault` روی `IEnumerable<T>` کار می‌کند، پس برای آرایه و collectionهای دیگر نیز قابل استفاده است.

در کدهایی که با LINQ و `IEnumerable<T>` کار می‌کنند، `FirstOrDefault` معمولاً هماهنگ‌تر است؛ اما `Find` برای List کاملاً معتبر است.

## ۴۰. `OrderBy` و `OrderByDescending`

مرتب‌سازی صعودی:

```csharp
List<Student> byAge = students
    .OrderBy(student => student.Age)
    .ToList();
```

مرتب‌سازی نزولی:

```csharp
List<Student> byScoreDescending = students
    .OrderByDescending(student => student.Score)
    .ToList();
```

مرتب‌سازی چندمرحله‌ای:

```csharp
List<Student> ordered = students
    .OrderByDescending(student => student.Score)
    .ThenBy(student => student.Name)
    .ToList();
```

ابتدا Score نزولی است و دانشجوهای دارای Score برابر با Name مرتب می‌شوند.

`OrderBy` معمولاً List اصلی را تغییر نمی‌دهد؛ یک ترتیب خروجی تازه تولید می‌کند.

## ۴۱. `Select`: تبدیل شکل داده

`Where` اعضا را انتخاب یا حذف می‌کند. `Select` هر عضو را به شکل دیگری تبدیل می‌کند.

فقط نام‌ها:

```csharp
List<string> names = students
    .Select(student => student.Name)
    .ToList();
```

ساختن متن:

```csharp
List<string> summaries = students
    .Select(student =>
        $"{student.Name} - {student.Score}")
    .ToList();
```

افزایش عددها:

```csharp
List<int> doubled = numbers
    .Select(number => number * 2)
    .ToList();
```

Type ورودی و خروجی می‌تواند متفاوت باشد:

```text
Student ──Select──► string
int     ──Select──► double
```

## ۴۲. چند LINQ Method کاربردی دیگر

### `All`

آیا همهٔ اعضا شرط را دارند؟

```csharp
bool allPassed = students.All(
    student => student.Score >= 10);
```

### `Count`

```csharp
int adultCount = students.Count(
    student => student.Age >= 18);
```

### `Sum` و `Average`

```csharp
int totalScore = students.Sum(student => student.Score);
double averageScore = students.Average(
    student => student.Score);
```

### `Min` و `Max`

```csharp
int minimumAge = students.Min(student => student.Age);
int maximumScore = students.Max(student => student.Score);
```

### `Distinct`

```csharp
List<int> uniqueNumbers = numbers
    .Distinct()
    .ToList();
```

برای objectهای custom، معنی برابر بودن می‌تواند نیازمند طراحی بیشتر باشد؛ فعلاً آن را با typeهای ساده تمرین کن.

## ۴۳. زنجیره‌کردن LINQ Methodها

می‌توانیم چند عملیات را پشت سر هم انجام دهیم:

```csharp
List<string> names = students
    .Where(student =>
        student.Age >= 18 && student.IsActive)
    .OrderByDescending(student => student.Score)
    .ThenBy(student => student.Name)
    .Select(student => student.Name)
    .ToList();
```

این زنجیره را مرحله‌به‌مرحله بخوان:

1. فقط دانشجوهای فعال و بزرگسال؛
2. مرتب‌سازی Score به‌شکل نزولی؛
3. سپس مرتب‌سازی Name؛
4. تبدیل Studentها به نام؛
5. اجرای query و ساخت List.

```text
students
   ↓ Where
فیلترشده‌ها
   ↓ OrderByDescending / ThenBy
مرتب‌شده‌ها
   ↓ Select
نام‌ها
   ↓ ToList
List<string>
```

## ۴۴. بیشترین کاربرد Delegate در LINQ

اکثر متدهای LINQ برای بخش متغیر رفتار، delegate دریافت می‌کنند:

```csharp
Where(Func<T, bool> predicate)
Any(Func<T, bool> predicate)
FirstOrDefault(Func<T, bool> predicate)
OrderBy(Func<T, TKey> keySelector)
Select(Func<T, TResult> selector)
```

ما معمولاً این delegateها را با lambda می‌فرستیم:

```csharp
student => student.Age > 20
student => student.Name
student => student.Score
```

پس Session Delegate مقدمهٔ مستقیم فهم LINQ بود.

## ۴۵. اشتباه‌های رایج

### استفاده از `object` به‌جای Generic

باعث cast، خطای runtime و Boxing می‌شود. وقتی رابطهٔ typeها مشخص است، Generic معمولاً انتخاب بهتری است.

### تصور اینکه `T` یک keyword خاص و ثابت است

`T` فقط یک نام رایج برای type parameter است. می‌توانیم `TItem`، `TKey` یا `TResult` بنویسیم.

### استفاده از First بدون توجه به خالی‌بودن

اگر نبودن عضو طبیعی است، `FirstOrDefault` همراه بررسی `null` مناسب‌تر است.

### استفاده از Single وقتی uniqueness تضمین نشده

اگر چند عضو مطابق وجود داشته باشد، `Single` و `SingleOrDefault` Exception ایجاد می‌کنند.

### فراموش‌کردن `ToList`

خروجی `Where` معمولاً `IEnumerable<T>` است. فقط وقتی واقعاً List لازم داریم `ToList` می‌زنیم؛ لازم نیست پس از هر query بی‌دلیل List بسازیم.

### تصور اینکه Where همان لحظه اجرا شده است

`Where` معمولاً deferred است. `foreach`، `ToList`، `Count` و عملیات مشابه query را اجرا می‌کنند.

### استفاده از Count برای بررسی وجود

برای سؤال «آیا حداقل یکی هست؟» از `Any` استفاده کن تا پس از اولین match متوقف شود.

### زنجیرهٔ بسیار پیچیده

اگر query خوانا نیست، آن را به چند متغیر معنادار تقسیم کن. کوتاه‌بودن همیشه به معنی خوانابودن نیست.

## ۴۶. مسیر کامل جلسه

```text
متد تکراری برای int، string و double
              ↓
راه‌حل object و مشکل cast / Boxing
              ↓
Generic Method با T
              ↓
Type inference
              ↓
Generic Class و چند type parameter
              ↓
شناخت List<T>، Func و Action به‌عنوان Generic
              ↓
Dictionary<TKey, TValue>
              ↓
Result<T>
              ↓
Generic Extension Method برای List<T>
              ↓
Where و LINQ روی IEnumerable<T>
              ↓
فیلتر، جست‌وجو، مرتب‌سازی و تبدیل داده
```

## ۴۷. پرسش‌های مرور جلسه

1. چرا overloadهای `GetFirst` باعث تکرار می‌شوند؟
2. راه‌حل `object` چه مزیت و چه مشکلاتی دارد؟
3. `T` در `GetFirst<T>` چه مفهومی دارد؟
4. چرا خروجی Generic Method به cast نیاز ندارد؟
5. type inference چگونه `T` را پیدا می‌کند؟
6. چه زمانی Generic Class از Generic Method مناسب‌تر است؟
7. آیا یک class می‌تواند بیش از یک type parameter داشته باشد؟
8. `List<T>` و `Func<T, TResult>` چگونه نمونه‌های Generic هستند؟
9. Key و Value در Dictionary چه تفاوتی دارند؟
10. تفاوت `Add` و indexer در Dictionary چیست؟
11. چرا `TryGetValue` برای lookup مناسب است؟
12. `Result<T>` چه مشکلی را حل می‌کند؟
13. Generic Extension Method چگونه برای تمام Listها کار می‌کند؟
14. چرا type پارامتر lambda را اغلب نمی‌نویسیم؟
15. `IEnumerable<T>` دقیقاً چه قراردادی است؟
16. چرا متدهای LINQ روی List قابل استفاده‌اند؟
17. چرا خروجی `Where` الزاماً List نیست؟
18. `ToList` چه زمانی query را اجرا می‌کند؟
19. تفاوت `FirstOrDefault` و `SingleOrDefault` چیست؟
20. چرا `Single` ممکن است از `First` اعضای بیشتری را بررسی کند؟
21. تفاوت `Find` و `FirstOrDefault` چیست؟
22. `Where` و `Select` چه تفاوتی دارند؟
23. چرا `Any` برای بررسی وجود مناسب‌تر از `Count() > 0` است؟
24. Delegateها چه نقشی در LINQ دارند؟

## ۴۸. تمرین‌ها

### تمرین ۱: Utility Generic

متدهای `GetFirst`، `GetLast` و `GetMiddle` را generic بنویس و با `int`، `string` و `Student` آزمایش کن. آرایهٔ خالی را نیز مدیریت کن.

### تمرین ۲: Swap

متد `Swap<T>` را برای عددها، رشته‌ها و دو Student اجرا کن و قبل و بعد مقادیر را چاپ کن.

### تمرین ۳: Generic Box

کلاس `Box<T>` را گسترش بده تا متد `ShowValue` و `Replace` داشته باشد.

### تمرین ۴: دو type parameter

کلاس `Response<TData, TCode>` بساز که data، code و message نگه دارد. آن را با Student/string و List<Student>/int استفاده کن.

### تمرین ۵: Dictionary دانشجوها

یک Dictionary با `StudentNO` به‌عنوان key و Student به‌عنوان value بساز. افزودن، تغییر، جست‌وجو با `TryGetValue` و پیمایش را انجام بده.

### تمرین ۶: شمارش کلمه‌ها

یک آرایهٔ string بگیر و با Dictionary تعداد تکرار هر کلمه را محاسبه کن.

### تمرین ۷: Result Pattern

متدی بنویس که Student را با id پیدا کند و `Result<Student>` برگرداند. حالت موفق و ناموفق را در Program مدیریت کن.

### تمرین ۸: Generic Extension Method

متد `BeSharteInke<T>` را پیاده‌سازی کن و با List عدد، string و Student آزمایش کن.

### تمرین ۹: Where و Any

از لیست Student این موارد را پیدا کن:

- دانشجوهای قبول‌شده؛
- دانشجوهای فعال بالای ۲۰ سال؛
- آیا دانشجوی زیر ۱۸ سال وجود دارد؟
- آیا همهٔ دانشجوها Score مثبت دارند؟

### تمرین ۱۰: First و Single

برای id از `FirstOrDefault` و برای UserName یکتا از `SingleOrDefault` استفاده کن. دادهٔ تکراری بساز و رفتار `SingleOrDefault` را بررسی کن.

### تمرین ۱۱: مرتب‌سازی

دانشجوها را ابتدا بر اساس Score نزولی و سپس Name صعودی مرتب کن. نتیجه را به List تبدیل و چاپ کن.

### تمرین ۱۲: Select

از Studentها لیستی از متن‌های `Name - Score` بساز. سپس فقط لیست نام‌ها و فقط لیست Scoreها را تولید کن.

### تمرین ۱۳: زنجیرهٔ LINQ

دانشجوهای فعال بالای ۱۸ سال را فیلتر کن، بر اساس Score نزولی مرتب کن، نام آن‌ها را انتخاب کن و در `List<string>` قرار بده.

### تمرین ۱۴: اجرای deferred

یک query با `Where` بساز، سپس پیش از `ToList` یک عضو به List اصلی اضافه کن. نتیجه را مشاهده و توضیح بده query چه زمانی اجرا شده است.

## جمع‌بندی

Genericها اجازه می‌دهند یک الگوریتم یا ساختار داده را برای typeهای مختلف بنویسیم، بدون اینکه به `object`، cast دستی یا تکرار کد وابسته شویم. `T` یک type parameter است که هنگام استفاده با type واقعی جایگزین می‌شود و compiler رابطهٔ ورودی و خروجی را کنترل می‌کند.

`List<T>`، `Dictionary<TKey, TValue>`، `Func`، `Action` و `Result<T>` نمونه‌های کاربردی Generic هستند. Generic Extension Method نیز باعث شد یک فیلتر را برای تمام `List<T>`ها بنویسیم.

LINQ همین ایده‌ها را در سطح گسترده‌تری استفاده می‌کند. متدهایی مانند `Where`، `Any`، `FirstOrDefault`، `SingleOrDefault`، `OrderBy` و `Select` extension methodهای generic روی `IEnumerable<T>` هستند و رفتار متغیر خود را از طریق delegate و lambda دریافت می‌کنند. فهم Generic، Delegate و IEnumerable باعث می‌شود LINQ دیگر مجموعه‌ای از متدهای جادویی به نظر نرسد.

## پیش‌نیازها و ادامهٔ مسیر

- [جلسهٔ یازدهم: Interface، List و Extension Method](session-11.md)
- [جلسهٔ چهاردهم: Exception Handling](session-14.md)
- [جلسهٔ شانزدهم: Delegate، Lambda، Func و Action](session-16.md)

