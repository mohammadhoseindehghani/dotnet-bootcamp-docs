---
title: جلسهٔ هجدهم · Equality، Struct، Record، Null Safety و Pattern Matching
---

# جلسهٔ هجدهم · آشنایی با چند قابلیت پیشرفته‌تر C#

<div class="lesson-intro">تاریخ برگزاری: <bdi dir="ltr">1405/09/24</bdi><br>در این جلسه با چند مفهوم پیشرفته‌تر آشنا می‌شویم که ممکن است در پروژه‌ها، مستندات یا کدهای پیشنهادی ابزارهای هوش مصنوعی ببینیم: Equality، Struct و Record، Null Safety و Pattern Matching. لازم نیست در اولین مطالعه همهٔ جزئیات را حفظ کنید؛ هدف این است که منطق هر ابزار را بفهمید، مثال‌ها را اجرا کنید و هنگام دیدن این کدها سردرگم نشوید.</div>

!!! note "روش مطالعهٔ این جلسه"
    این فصل از مباحث قبلی سنگین‌تر است. هر قطعه‌کد را ابتدا بدون اجرا بخوانید و خروجی را حدس بزنید، سپس اجرا کنید. اگر بخشی کاملاً جا نیفتاد، سؤال دقیق خود را از مدرس، منتور یا AI بپرسید؛ مثلاً: «تفاوت Value Equality و Reference Equality را فقط با یک مثال ساده توضیح بده.» از AI برای فهمیدن استفاده کنید، نه برای کپی‌کردن کدی که منطقش را نمی‌دانید.

## نقشهٔ راه

```text
Equality
   ├── Value Equality
   ├── Reference Equality
   └── Equals / == / GetHashCode
            ↓
Struct و Record
   ├── Value Type و Reference Type
   ├── Copy و Immutability
   └── Value-based Equality
            ↓
Null Safety
   ├── string? و int?
   └── ?.  ??  ??=  !
            ↓
Pattern Matching
   ├── type / constant / relational / logical / property
   └── switch statement و switch expression
```

---

## بخش اول: Equality؛ «برابر بودن» دقیقاً یعنی چه؟

در برنامه‌نویسی سؤال «آیا این دو مقدار برابرند؟» همیشه یک معنی ندارد. باید مشخص کنیم دربارهٔ **دادهٔ داخل متغیرها** صحبت می‌کنیم یا دربارهٔ **شیئی که متغیرها به آن اشاره می‌کنند**.

### ۱. Value Equality

در Value Equality می‌پرسیم: «آیا داده‌ها طبق معیار مقایسهٔ ما برابرند؟»

```csharp
int a = 10;
int b = 10;
int c = 20;

Console.WriteLine(a == b); // True
Console.WriteLine(a == c); // False

b = 30;
Console.WriteLine(a);      // 10
Console.WriteLine(a == b); // False
```

`a` و `b` دو متغیر مستقل‌اند. برابر بودن مقدارشان به معنی یکی بودن محل ذخیره‌سازی آن‌ها نیست.

### ۲. Reference Equality

در Reference Equality می‌پرسیم: «آیا هر دو متغیر به همان یک object اشاره می‌کنند؟»

```csharp
var p1 = new Person { Name = "Ali" };
var p2 = new Person { Name = "Ali" };
var p3 = p1;

Console.WriteLine(p1 == p2); // False
Console.WriteLine(p1 == p3); // True

p3.Name = "Sara";
Console.WriteLine(p1.Name); // Sara

class Person
{
    public string Name { get; set; } = "";
}
```

مدل ذهنی:

```text
p1 ─────┐
        ├──► Object A { Name = "Sara" }
p3 ─────┘

p2 ────────► Object B { Name = "Ali" }
```

`p1` و `p2` دادهٔ ظاهراً مشابه دارند، اما با دو بار `new` دو object جدا ساخته شده است. در مقابل، `p3 = p1` فقط reference را کپی کرده است.

### ۳. تفاوت `==`، `Equals()` و `ReferenceEquals()`

| ابزار | سؤال اصلی |
|---|---|
| `==` | operator این type چه قانونی برای برابری دارد؟ |
| `Equals()` | این type برابری را چگونه تعریف کرده است؟ |
| `object.ReferenceEquals(a, b)` | آیا هر دو دقیقاً به یک object اشاره می‌کنند؟ |

```csharp
var p1 = new Person("Ali");
var p2 = new Person("Ali");
var p3 = p1;

Console.WriteLine(p1 == p2);                         // False
Console.WriteLine(p1.Equals(p2));                    // False
Console.WriteLine(object.ReferenceEquals(p1, p2));   // False

Console.WriteLine(p1 == p3);                         // True
Console.WriteLine(p1.Equals(p3));                    // True
Console.WriteLine(object.ReferenceEquals(p1, p3));   // True

class Person
{
    public string Name { get; }
    public Person(string name) => Name = name;
}
```

!!! warning
    اگر متغیری `null` باشد، صدا زدن `variable.Equals(...)` می‌تواند exception ایجاد کند. برای مقایسهٔ null-safe می‌توان از `object.Equals(a, b)` استفاده کرد. `ReferenceEquals` نیز برای بررسی هویت object است، نه مقایسهٔ معمول Value Typeها.

### ۴. رفتار پیش‌فرض typeهای مختلف

| type | رفتار معمول `==` | رفتار معمول `Equals()` |
|---|---|---|
| `int` و Value Typeهای ساده | مقایسهٔ مقدار | مقایسهٔ مقدار |
| `struct` معمولی | به‌صورت پیش‌فرض operator ندارد | مقایسهٔ fieldها |
| `class` معمولی | مقایسهٔ reference | مقایسهٔ reference |
| `string` | مقایسهٔ متن | مقایسهٔ متن |
| `record class` | مقایسهٔ داده‌ها | مقایسهٔ داده‌ها |

این جدول رفتار **پیش‌فرض** را نشان می‌دهد. یک type می‌تواند `Equals` یا operator `==` را خودش تعریف کند.

### ۵. String Equality

`string` یک Reference Type است، اما `==` و `Equals()` برای آن معمولاً محتوای متن را مقایسه می‌کنند:

```csharp
string a = "Ali";
string b = new string(new[] { 'A', 'l', 'i' });

Console.WriteLine(a == b);                       // True
Console.WriteLine(a.Equals(b));                  // True
Console.WriteLine(object.ReferenceEquals(a, b)); // False

Console.WriteLine(a == "ALI"); // False
Console.WriteLine(string.Equals(
    a,
    "ALI",
    StringComparison.OrdinalIgnoreCase)); // True
```

پس Reference Type بودن به این معنی نیست که operator `==` همیشه reference را مقایسه می‌کند.

### ۶. تعریف Custom Equality

فرض کنید در فروشگاه، `Id` هویت محصول است. دو object با `Id` یکسان باید یک محصول محسوب شوند، حتی اگر `Name` متفاوت باشد:

```csharp
var a = new Product(101, "Keyboard");
var b = new Product(101, "Updated keyboard name");

Console.WriteLine(a.Equals(b)); // True
Console.WriteLine(a == b);      // False

sealed class Product
{
    public int Id { get; }
    public string Name { get; }

    public Product(int id, string name)
    {
        Id = id;
        Name = name;
    }

    public override bool Equals(object? obj)
        => obj is Product other && Id == other.Id;

    public override int GetHashCode()
        => Id.GetHashCode();
}
```

در این مثال فقط `Equals` را تغییر داده‌ایم؛ بنابراین `==` هنوز رفتار پیش‌فرض class را دارد.

### ۷. چرا `GetHashCode()` مهم است؟

ساختارهایی مثل `HashSet<T>` و `Dictionary<TKey, TValue>` ابتدا از hash code برای پیدا کردن سریع محل احتمالی داده و سپس از equality برای بررسی نهایی استفاده می‌کنند.

قانون مهم:

```text
اگر a.Equals(b) برابر True است
باید a.GetHashCode() و b.GetHashCode() هم برابر باشند.

برعکس آن الزامی نیست:
hash code یکسان، به‌تنهایی برابری را ثابت نمی‌کند.
```

```csharp
var a = new Product(101, "Keyboard");
var b = new Product(101, "Changed name");

var set = new HashSet<Product> { a, b };
Console.WriteLine(set.Count); // 1

var dictionary = new Dictionary<Product, string>();
dictionary[a] = "First";
Console.WriteLine(dictionary[b]); // First
```

Propertyهایی که در equality و hash code شرکت می‌کنند بهتر است هنگام استفاده به‌عنوان key تغییر نکنند؛ وگرنه collection ممکن است object را در محل قبلی جست‌وجو کند.

### ۸. Equality در collectionها

```csharp
int[] numbers = { 1, 2, 2, 3 };
var unique = numbers.Distinct();
Console.WriteLine(string.Join(",", unique)); // 1,2,3

int[] first = { 1, 2, 3 };
int[] second = { 1, 2, 3 };

Console.WriteLine(first == second);             // False
Console.WriteLine(first.SequenceEqual(second)); // True
```

`Distinct()` بر اساس equality اعضا تکراری‌ها را حذف می‌کند. `SequenceEqual()` اعضای دو دنباله را **به همان ترتیب** مقایسه می‌کند؛ بنابراین `[1, 2]` با `[2, 1]` برابر نیست.

---

## بخش دوم: Struct و Record

### ۹. Struct چیست؟

`struct` راهی برای تعریف یک Value Type سفارشی است:

```csharp
var point = new Point { X = 3, Y = 4 };
Console.WriteLine(point.X); // 3

struct Point
{
    public int X;
    public int Y;
}
```

!!! note
    نگویید «struct همیشه روی Stack و class همیشه روی Heap است». Value Type و Reference Type دربارهٔ رفتار type و شیوهٔ نگهداری/کپی داده‌اند؛ محل واقعی ذخیره‌سازی به context و تصمیم runtime نیز وابسته است.

### ۱۰. تفاوت کپی در Class و Struct

```csharp
var s1 = new PointStruct { X = 3 };
var s2 = s1;
s2.X = 9;

var c1 = new PointClass { X = 3 };
var c2 = c1;
c2.X = 9;

Console.WriteLine(s1.X); // 3
Console.WriteLine(s2.X); // 9
Console.WriteLine(c1.X); // 9
Console.WriteLine(c2.X); // 9

struct PointStruct { public int X; }
class PointClass { public int X; }
```

در assignment یک struct، مقدار کپی می‌شود. در assignment یک class، reference کپی می‌شود.

!!! warning "کپی struct همیشه Deep Copy نیست"
    اگر field داخل struct خودش Reference Type باشد، reference آن field کپی می‌شود، نه تمام objectهای داخلی. پس دو struct جدا ممکن است هنوز به یک `List` مشترک اشاره کنند.

### ۱۱. Property، Method، Constructor و مقدار پیش‌فرض Struct

```csharp
var point = new Point(3, 4);
Console.WriteLine(point.Distance()); // 5

Point empty = default;
Console.WriteLine(empty.X); // 0

struct Point
{
    public int X { get; }
    public int Y { get; }

    public Point(int x, int y)
    {
        X = x;
        Y = y;
    }

    public double Distance()
        => Math.Sqrt((double)X * X + (double)Y * Y);
}
```

Struct می‌تواند constructor، property و method داشته باشد. همچنین همیشه یک default value دارد؛ در مثال بالا propertyهای عددی آن صفر هستند.

### ۱۲. Interface و `readonly struct`

Struct نمی‌تواند از class یا struct دیگری ارث‌بری کند، اما می‌تواند interface پیاده‌سازی کند. اگر نمی‌خواهیم state یک struct پس از ساخته‌شدن تغییر کند، `readonly struct` مفید است:

```csharp
var point = new Point(2, 5);
Console.WriteLine(point.GetX()); // 2

interface IPoint
{
    int GetX();
}

readonly struct Point : IPoint
{
    public int X { get; }
    public int Y { get; }

    public Point(int x, int y)
    {
        X = x;
        Y = y;
    }

    public int GetX() => X;
}
```

`readonly` بودن struct الزاماً objectهای mutable داخل آن را immutable نمی‌کند.

### ۱۳. Struct Equality

`Equals()` پیش‌فرض یک struct معمولی fieldهای آن را مقایسه می‌کند، ولی operator `==` برای هر struct معمولی خودکار ساخته نمی‌شود:

```csharp
var a = new Point { X = 2, Y = 5 };
var b = new Point { X = 2, Y = 5 };

Console.WriteLine(a.Equals(b)); // True
b.X = 9;
Console.WriteLine(a.Equals(b)); // False
// Console.WriteLine(a == b);   // Compile error

struct Point
{
    public int X;
    public int Y;
}
```

### ۱۴. Record Class و Value-based Equality

Record برای مدل‌هایی مناسب است که داده‌هایشان بخش اصلی هویت و مقایسهٔ آن‌هاست:

```csharp
var a = new Person("Ali", 25);
var b = new Person("Ali", 25);
var c = new Person("Sara", 25);

Console.WriteLine(a == b);                       // True
Console.WriteLine(a == c);                       // False
Console.WriteLine(object.ReferenceEquals(a, b)); // False
Console.WriteLine(a); // Person { Name = Ali, Age = 25 }

record Person(string Name, int Age);
```

`record Person(...)` یک **Record Class** و در نتیجه Reference Type است؛ اما C# برایش constructor، propertyها، نمایش خوانا و Value-based Equality تولید می‌کند.

### ۱۵. تفاوت `set`، `init` و Immutability

| تعریف property | زمان مقداردهی |
|---|---|
| `get; set;` | هنگام ساخت و بعد از آن |
| `get; init;` | هنگام initialization؛ بعد از ساخت مستقیماً تغییر نمی‌کند |
| `get;` | معمولاً در constructor مقدار می‌گیرد و فقط خواندنی است |

```csharp
var person = new Person
{
    Name = "Ali",
    Age = 25
};

person.Age = 26;       // Allowed
// person.Name = "Sara"; // Compile error

record Person
{
    public string Name { get; init; } = "";
    public int Age { get; set; }
}
```

Record الزاماً immutable نیست؛ وجود property دارای `set` یا یک object mutable مثل `List<T>` درون آن هنوز امکان تغییر ایجاد می‌کند.

### ۱۶. ساخت نسخهٔ تازه با `with`

```csharp
var original = new Person("Ali", 25);
var updated = original with { Age = 26 };

Console.WriteLine(original.Age); // 25
Console.WriteLine(updated.Age);  // 26
Console.WriteLine(original == updated); // False

record Person(string Name, int Age);
```

`with` یک نسخهٔ جدید می‌سازد و تغییر را روی آن اعمال می‌کند. این کپی به‌صورت پیش‌فرض **shallow copy** است؛ اگر record دارای `List` باشد، ممکن است هر دو نسخه به همان list اشاره کنند.

### ۱۷. Record Struct

```csharp
var a = new Point(2, 5);
var b = a;
b.X = 9;

Console.WriteLine(a.X); // 2
Console.WriteLine(b.X); // 9
Console.WriteLine(a == b); // False
Console.WriteLine(a == new Point(2, 5)); // True

record struct Point(int X, int Y);
```

Record Struct یک Value Type است و C# اعضای equality و operatorهای مقایسه را برای آن تولید می‌کند. در positional record struct معمولی propertyها قابل تغییرند؛ برای مدل فقط‌خواندنی می‌توان نوشت:

```csharp
readonly record struct Point(int X, int Y);
```

### ۱۸. چه زمانی Class، Struct یا Record؟

| انتخاب | راهنمای شروع |
|---|---|
| `class` | object دارای هویت و چرخهٔ تغییر؛ مثل `Student` در سیستم آموزشی |
| `struct` | Value Type کوچک و مستقل؛ مثل مختصات یا اندازه |
| `record class` | مدل دادهٔ خوانا با equality مبتنی بر داده؛ مثل DTO |
| `record struct` | یک value کوچک همراه با امکانات record |

این‌ها قانون مطلق نیستند؛ سناریو و نیاز برنامه تصمیم نهایی را مشخص می‌کند.

---

## بخش سوم: Nullable Reference Types و Null Safety

### ۱۹. `null` و `NullReferenceException`

`null` یعنی داده یا object مورد انتظار وجود ندارد. این با رشتهٔ خالی فرق دارد:

```csharp
string? a = null;
string b = "";

Console.WriteLine(a is null); // True
Console.WriteLine(b is null); // False
Console.WriteLine(b.Length);  // 0
```

اگر از طریق یک reference برابر `null` به member دسترسی پیدا کنیم، در runtime با `NullReferenceException` روبه‌رو می‌شویم.

### ۲۰. Nullable Value Type: تفاوت `int` و `int?`

```csharp
int score = 0;
int? optionalScore = null;

Console.WriteLine(optionalScore.HasValue); // False

optionalScore = 80;
Console.WriteLine(optionalScore.HasValue); // True
Console.WriteLine(optionalScore.Value);    // 80
```

`int?` شکل کوتاه `Nullable<int>` است. اگر `HasValue` برابر `false` باشد، خواندن مستقیم `Value` یک `InvalidOperationException` ایجاد می‌کند.

```csharp
int? age = null;
Console.WriteLine(age.GetValueOrDefault());   // 0
Console.WriteLine(age.GetValueOrDefault(-1)); // -1
```

### ۲۱. Nullable Reference Type: تفاوت `string` و `string?`

وقتی nullable analysis فعال باشد:

- `string` یعنی انتظار داریم reference همیشه non-null باشد؛
- `string?` یعنی `null` نیز یک حالت مجاز و پیش‌بینی‌شده است.

این تفاوت برای Reference Typeها یک قرارداد و تحلیل compiler است؛ هر دو در runtime از نوع `System.String` هستند. این قابلیت به‌تنهایی runtime check ایجاد نمی‌کند.

### ۲۲. فعال‌کردن Nullable و warningهای مهم

در فایل پروژه:

```xml
<PropertyGroup>
  <Nullable>enable</Nullable>
</PropertyGroup>
```

| warning | معنی ساده |
|---|---|
| `CS8602` | احتمال دسترسی به object دارای reference برابر null |
| `CS8604` | احتمال ارسال argument برابر null |
| `CS8618` | field یا property اجباری در constructor مقدار نگرفته است |

Warning را فقط خاموش نکنید؛ علت را با type درست، مقداردهی مناسب، null check یا fallback حل کنید.

### ۲۳. Null Check

```csharp
string? name = null;

if (name is not null)
{
    Console.WriteLine(name.Length);
}
else
{
    Console.WriteLine("No name");
}
```

بعد از شرط، compiler می‌فهمد که در مسیر `if` مقدار non-null است. Null check فقط نبودن object را بررسی می‌کند؛ خالی یا نامعتبر بودن متن مسئلهٔ Validation است.

### ۲۴. Null-Conditional Operator: `?.` و `?[]`

```csharp
string? name = null;
int? length = name?.Length;
Console.WriteLine(length is null); // True

name = "Ali";
Console.WriteLine(name?.Length); // 3
```

در زنجیرهٔ زیر اگر `user` یا `Address` برابر null باشد، ادامهٔ دسترسی انجام نمی‌شود و نتیجه null است:

```csharp
User? user = new User((Address?)null);
Console.WriteLine(user?.Address?.City);

record User(Address? Address);
record Address(string City);
```

`?.` فقط null را مدیریت می‌کند؛ exceptionهای دیگر، مانند index نامعتبر، همچنان ممکن‌اند.

### ۲۵. Null-Coalescing Operator: `??`

```csharp
string? name = null;
string display = name ?? "Unknown";
Console.WriteLine(display); // Unknown

int length = name?.Length ?? 0;
Console.WriteLine(length); // 0
```

اگر سمت چپ null باشد، fallback سمت راست انتخاب می‌شود. `??` رشتهٔ خالی یا عدد صفر را null در نظر نمی‌گیرد.

### ۲۶. Null-Coalescing Assignment: `??=`

```csharp
string? name = null;
name ??= "Guest";
Console.WriteLine(name); // Guest

name ??= "Unknown";
Console.WriteLine(name); // Guest

List<string>? names = null;
names ??= new List<string>();
names.Add("Ali");
```

`??` فقط یک نتیجه برمی‌گرداند؛ `??=` در صورت null بودن، خود متغیر را مقداردهی می‌کند.

### ۲۷. Null-Forgiving Operator: `!`

```csharp
string? name = null;
string value = name!;

Console.WriteLine(value is null); // True
// Console.WriteLine(value.Length); // Runtime exception
```

`!` فقط warning را ساکت می‌کند. نه داده را تغییر می‌دهد و نه runtime check انجام می‌دهد. تا جای ممکن null check، fallback و nullable type درست را به آن ترجیح دهید.

### ۲۸. مثال کاربردی Null Safety

```csharp
UserProfile? user = new UserProfile("Ali", null);

string display = user?.Nickname
    ?? user?.Name
    ?? "Guest";

Console.WriteLine(display); // Ali

user = null;
display = user?.Nickname ?? user?.Name ?? "Guest";
Console.WriteLine(display); // Guest

record UserProfile(string Name, string? Nickname);
```

---

## بخش چهارم: Pattern Matching

Pattern Matching کمک می‌کند type، مقدار یا شکل یک object را بررسی کنیم و در صورت موفقیت، دادهٔ مورد نیاز را همان‌جا به دست بیاوریم. هدف آن خواناتر کردن شرط‌هاست، نه حذف همهٔ `if`ها و `switch`ها.

### ۲۹. Type Pattern و Declaration Pattern

روش قدیمی‌تر:

```csharp
object value = "Hello";

if (value is string)
{
    string text = (string)value;
    Console.WriteLine(text.Length);
}
```

با declaration pattern، بررسی type و ساخت متغیر یک‌جا انجام می‌شود:

```csharp
object value = "Hello";

if (value is string text)
{
    Console.WriteLine(text.Length); // 5
}
```

اگر pattern موفق نشود، بدنهٔ `if` اجرا نمی‌شود و cast نامعتبر نیز انجام نمی‌گیرد.

### ۳۰. Constant Pattern و Null Pattern

```csharp
int statusCode = 200;
Console.WriteLine(statusCode is 200); // True
Console.WriteLine(statusCode is 404); // False

string? name = null;
if (name is null)
    Console.WriteLine("No name");

name = "Ali";
if (name is not null)
    Console.WriteLine(name.Length); // 3
```

### ۳۱. Relational Pattern

```csharp
int age = 25;

Console.WriteLine(age is >= 18);           // True
Console.WriteLine(age is >= 18 and <= 65); // True
```

در pattern بازه‌ای، خود حدود نیز داخل بازه‌اند؛ `>= 18 and <= 65` شامل ۱۸ و ۶۵ است.

### ۳۲. Logical Patternها: `and`، `or` و `not`

```csharp
int score = 75;
Console.WriteLine(score is >= 60 and <= 100); // True
Console.WriteLine(score is < 0 or > 100);     // False
Console.WriteLine(score is not 100);          // True

string role = "Editor";
Console.WriteLine(role is "Admin" or "Editor"); // True
```

این‌ها operatorهای pattern هستند. همان منطق را گاهی با `&&` و `||` نیز می‌توان نوشت؛ روشی را انتخاب کنید که شرط را خواناتر می‌کند.

### ۳۳. Property Pattern

```csharp
var person = new Person("Ali", 25, true);

if (person is { Age: >= 18, IsActive: true })
{
    Console.WriteLine("Allowed");
}

record Person(string Name, int Age, bool IsActive);
```

این pattern چند property را در یک عبارت بررسی می‌کند. اگر object برابر null باشد، property pattern موفق نمی‌شود.

### ۳۴. Pattern در Switch Statement

```csharp
object? value = "Hello";

switch (value)
{
    case string text:
        Console.WriteLine(text.Length);
        break;

    case int number:
        Console.WriteLine(number * 2);
        break;

    case null:
        Console.WriteLine("Empty");
        break;

    default:
        Console.WriteLine("Unknown");
        break;
}
```

می‌توان بعد از pattern شرط اضافهٔ `when` نوشت:

```csharp
case string text when text.Length > 3:
    Console.WriteLine("Long text");
    break;
```

ابتدا pattern بررسی می‌شود؛ سپس `when`.

### ۳۵. Switch Expression

وقتی هدف، تولید یک مقدار بر اساس حالت‌هاست، switch expression معمولاً خواناتر است:

```csharp
int score = 85;

string grade = score switch
{
    < 0 or > 100 => "Invalid",
    >= 90 => "A",
    >= 80 => "B",
    >= 70 => "C",
    >= 60 => "D",
    _ => "F"
};

Console.WriteLine(grade); // B
```

ترتیب مهم است؛ اولین pattern موفق انتخاب می‌شود. `_` یعنی هر حالت باقی‌مانده و مشابه `default` است.

### ۳۶. مثال ترکیبی Pattern Matching

```csharp
string GetStatus(Person? person) => person switch
{
    null => "No person",
    { Age: < 0 } => "Invalid",
    { IsActive: false } => "Inactive",
    { Age: >= 18 } => "Active adult",
    _ => "Active child"
};

var person = new Person("Ali", 25, true);
Console.WriteLine(GetStatus(person)); // Active adult
Console.WriteLine(GetStatus(null));   // No person

record Person(string Name, int Age, bool IsActive);
```

در این مثال به‌ترتیب نبودن object، دادهٔ نامعتبر، غیرفعال بودن و سن بررسی شده‌اند.

!!! info "برای مطالعهٔ بعدی"
    Pattern Matching قابلیت‌های بیشتری مثل positional pattern، list pattern و slice pattern دارد. برای این جلسه همان type، declaration، constant، null، relational، logical، property و switch کافی است.

---

## تمرین‌های جلسه

### تمرین ۱: حدس خروجی Equality

```csharp
var a = new Person("Ali");
var b = a;
var c = new Person("Ali");

Console.WriteLine(a == b);
Console.WriteLine(a == c);
Console.WriteLine(object.ReferenceEquals(a, c));

record Person(string Name);
```

??? answer "پاسخ"
    خروجی‌ها `True`، `True` و `False` هستند. `a` و `b` یک reference دارند؛ `a` و `c` objectهای جدا ولی recordهایی با دادهٔ برابرند.

### تمرین ۲: Struct یا Class؟

برای هر مورد یک انتخاب اولیه انجام دهید و دلیل بنویسید:

1. مختصات دوبعدی `X` و `Y`
2. دانشجوی دارای هویت، رمز و وضعیت ثبت‌نام
3. DTO پاسخ یک API شامل `Id` و `Name`

??? answer "پاسخ پیشنهادی"
    `Point` کوچک می‌تواند struct باشد؛ `Student` دارای هویت و رفتار معمولاً class است؛ DTO ساده می‌تواند record class باشد. این پاسخ‌ها مطلق نیستند و به نیاز پروژه وابسته‌اند.

### تمرین ۳: نمایش امن نام

متدی بنویسید که `string?` بگیرد و برای null، رشتهٔ خالی یا whitespace عبارت `"No name"` را برگرداند.

??? answer "پاسخ"
    ```csharp
    string DisplayName(string? name)
    {
        if (string.IsNullOrWhiteSpace(name))
            return "No name";

        return name;
    }
    ```

### تمرین ۴: هزینهٔ ارسال

با switch expression متدی بنویسید که:

- وزن منفی را `"Invalid"`؛
- وزن تا ۱ کیلو را `"Small package"`؛
- وزن تا ۵ کیلو را `"Medium package"`؛
- بقیه را `"Large package"` برگرداند.

??? answer "پاسخ"
    ```csharp
    string GetPackageType(double weight) => weight switch
    {
        < 0 => "Invalid",
        <= 1 => "Small package",
        <= 5 => "Medium package",
        _ => "Large package"
    };
    ```

### تمرین ۵: فیلتر محصول یکتا

یک `Product` بسازید که equality آن فقط بر اساس `Id` باشد؛ سپس دو محصول با `Id` یکسان داخل `HashSet<Product>` قرار دهید و تعداد اعضا را بررسی کنید. توضیح دهید چرا `GetHashCode()` نیز باید از `Id` ساخته شود.

## جمع‌بندی

- Equality می‌تواند دربارهٔ داده یا هویت object باشد.
- رفتار `==` برای همهٔ typeها یکسان نیست؛ `string` و record نمونه‌های مهم‌اند.
- Custom Equality و `GetHashCode()` باید هماهنگ باشند.
- Struct یک Value Type سفارشی است؛ Record ابزار مناسبی برای مدل‌های داده با Value-based Equality است.
- nullable analysis کمک می‌کند خطر null را پیش از اجرا ببینیم، اما جای Validation و تصمیم برنامه را نمی‌گیرد.
- `?.`، `??` و `??=` ابزارهای امن‌اند؛ `!` فقط warning را خاموش می‌کند.
- Pattern Matching شرط‌های مربوط به type، مقدار و propertyها را خواناتر می‌کند.
- در switch expression ترتیب patternها مهم است و اولین مورد موفق اجرا می‌شود.

## فایل‌های کامل جلسه برای دانلود

برای مرور نمودارها، جدول‌ها و مثال‌های اصلی، چهار PDF جلسه نیز در سایت قرار گرفته‌اند:

- [دانلود PDF برابری و Reference Equality](../assets/downloads/session-18/CSharp_Equality_Bootcamp150_FA.pdf)
- [دانلود PDF Struct و Record](../assets/downloads/session-18/CSharp_Struct_Record_Bootcamp150_FA.pdf)
- [دانلود PDF Nullable Reference Types و Null Safety](../assets/downloads/session-18/CSharp_Null_Safety_Bootcamp150_FA.pdf)
- [دانلود PDF Pattern Matching](../assets/downloads/session-18/CSharp_Pattern_Matching_Bootcamp150_FA.pdf)
