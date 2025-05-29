<img src="foundation_logo_colored.png" alt="Logo" width="150" align="right"/>

# Foundation

This contains types which correspond to the .NET namespace `System`.

- [Foundation](#foundation)
  - [BitConverterExt](#bitconverterext)
  - [ByteString](#bytestring)
  - [Countable](#countable)
  - [DateOnly Extensions](#dateonly-extensions)
  - [DateTime Extensions](#datetime-extensions)
  - [DateTimeHelper](#datetimehelper)
  - [DateTimeOffset Extensions](#datetimeoffset-extensions)
  - [Decimal Extensions](#decimal-extensions)
  - [Disposable](#disposable)
  - [DoubleExtensions](#doubleextensions)
  - [Error](#error)
  - [Event](#event)
  - [Exception Extensions](#exception-extensions)
  - [For](#for)
  - [Fused](#fused)
  - [HashCode](#hashcode)
  - [Id](#id)
  - [If](#if)
  - [`IIdentifiable<T>`](#iidentifiablet)
  - [IIdentifier, `IIdentifier<T>`](#iidentifier-iidentifiert)
  - [Is](#is)
  - [Money](#money)
  - [NamedId](#namedid)
  - [OneOf](#oneof)
  - [Option{T}](#optiont)
  - [Period](#period)
  - [Quantity](#quantity)
  - [RandomExtensions](#randomextensions)
  - [RandomHelper](#randomhelper)
  - [Rc](#rc)
  - [Result\<TOk, TError\>](#resulttok-terror)
    - [**`Result<TOk, TError>`**](#resulttok-terror-1)
    - [**`Result<TError>`**](#resultterror)
  - [ReturnValueException](#returnvalueexception)
  - [ReturnValueNullException](#returnvaluenullexception)
  - [ReturnValueOutOfRangeException](#returnvalueoutofrangeexception)
  - [Scope](#scope)
  - [TimeDef](#timedef)
  - [TimedRc](#timedrc)
  - [TriState](#tristate)
  - [TriState\<TState1, TState2\>](#tristatetstate1-tstate2)


## BitConverterExt

Extends the functionality of `System.BitConverter`.

```csharp
// example: ToDecimal
{
    var expected = 12345.67M; // decimal

    var bytes = BitConverterExt.GetBytes(expected).ToArray();

    var value = BitConverterExt.ToDecimal(bytes);

    Assert.AreEqual(expected, value); // same decimal values
}
```
## ByteString

A byte string representation.

- **FromBase64String**
Create a ***ByteString*** from a Base64 encoded string.

- **FromString**
Creates a ***ByteString*** from a string. `Encoding` can be defined. The default is `Encoding.Unicode`.

- **FromUtf8String**
Create a ***ByteString*** from a UTF8 encoded string.

**ToBase64String**
Converts the ***ByteString*** to a Base64 encoded string.

## Countable

A decorator to make an object countable.
- **Count**
The value of the counter.

- **Dec**
Decrements the counter. 0 is the minimum.

- **Inc**
Increments the counter.

- **New**
Creates a ***Countable***. Default of count is 1.

- **Value**
This is the associated object.

## DateOnly Extensions

Extends `DateOnly` type.

- **Add**
  Adds a `TimeSpan` to a `DateOnly`.

- **Subtract**
  Subtracts a `DateOnly` from a `DateOnly` and the result is a `TimeSpan` or 
  subtracts a `TimeSpan`from a `DateOnly` and the result is a `DateOnly`.

- **ToDateTime**
  Creates a `DateTime` from a `DateOnly`.

- **ToTicks**
  Converts a `DateOnly` to ticks.

## DateTime Extensions

Extends `DateTime` type.

- **DaysOfYear**
- **EndOfDay**
- **EndOfHour**
- **EndOfMinute**
- **EndOfMonth**
- **EndOfWeek**
- **EndOfYear**
- **FirstDayOfWeek**
- **IsEmpty**
- **LastDayOfMonth**
- **SetDate**
- **SetTime**
- **ToIso8601String**
- **ToDateOnly**
- **ToTimeOnly**
- **Truncate**
- **TruncateMinutes**
- **TruncateMilliseconds**
- **TruncateSeconds**

## DateTimeHelper

Includes some convertion methods.

- **CreateTime**
- **GetDaysOfYear**
- **Max(DateTime lhs, DateTime rhs)**
- **Max(DateTimeOffset lhs, DateTimeOffset rhs)**
- **Min(DateTime lhs, DateTime rhs)**
- **Min(DateTimeOffset lhs, DateTimeOffset rhs)**
- **Now(DateTimeKind kind)**
- **TryParseFromIso8601**

## DateTimeOffset Extensions

Extends `DateTimeOffset` type.

- **EndOfDay**
- **EndOfHour**
- **EndOfMinute**
- **EndOfMonth**
- **EndOfWeek**
- **EndOfYear**
- **FirstDayOfWeek**
- **IsEmpty**
- **LastDayOfMonth**

## Decimal Extensions

- **ToByteArray**
  Converts a `decimal` into a byte array.

## Disposable

Can be used to dispose components when using return early pattern.

```csharp

// example
void Func()
{
   // disposable will be disposed after leaving scope.
   using var disposable = new Disposable(() => collection.CollectionChanged -= OnChanged);

  // no need to call collection.CollectionChanged -= OnChanged on every exit.
   if(conditon) return;
  
   ...
   //you can't forget necessary cleanups.
} 
```
## DoubleExtensions

- **Equal**
  Checks if equation is within the accepted deviation.
- **GreaterThan**
  Checks if left is greater than right within the accepted deviation.
- **GreaterThanOrEqual**
  Checks if left is greater than or equal right within the accepted deviation.
- **IsZero**
  Checks if the value is zero within the accepted deviation.
- **LessThan**
  Checks if left is less than right within the accepted deviation.
- **LessThanOrEqual**
  Checks if left is less than or equal right within the accepted deviation.

```csharp

//examples

{
    var lhs = 1.253D;
    var rhs = 1.258D;

    var eq = lhs.Equal(rhs, .01); //.01 is the accuracy.
    // eq == true
}
{
    var lhs = 2.123D;
    var rhs = 2.122D;

    var eq = lhs > rhs; // eq == true

    eq = lhs.GreaterThan(rhs, .01); //.01 is the accuracy
    // eq == false
}
```

## Error

This is a generic Error type. Use this if a method can return different kind of errors like exceptions, error messages, ...

- **FromException**
Creates an ***Error*** instance from an `Exception`. The `Exception` and all inner exceptions are fetched and created as a list of Errors. The ***Id*** is the name of the exception type. 

- **FromType**
Creates an Error instance from a specific type. The ***Id*** is the name of the type. 

- **Id**
The `Id` of the error.

- **Message**
The error message.

- **InnerErrors**
A list of ***Error*** instances if there are nested errors.

## Event

Acts like a C# `event` but removes all subscribers on Dispose(). If a subscriber is disposed the subscription is automatically removed from the ***Event***.

- **Dispose** 
Unsubscribes all subscribers.

- **Publish**
Publishes changes to the subscribers.

- **Subscribe**
Subscribers can subscribe to the event. On Calling `Subscribe` you get an `IDisposable`. The subscriber can call `Dispose()` to unsubscribe from the event.

```csharp

// example

var executed1 = false;
void func1() => executed1 = true;

var executed2 = false;
void func2() => executed2 = true;

// leaving the scope unregisters all subscriptions automatically.
var sut = new Event<Action>();

sut.Subscribe(func1);
sut.Subscribe(func2);

// fire event
sut.Publish();

//calling subscribe twice does ignore the second subscription.
var disposable = sut.Subscribe(func1);

// unsubsribe the delegate.
disposable.Dispose();
```

## Exception Extensions

- **Flatten**
  Returns the exception and all inner exceptions as a list.

- **FlattenedMessages**
  Returns the exception message and all inner exception messages as a list.

## For

For is a generator returning a list. This enables a `for` loop to return values and thus prevents unnecessary state.

- **Collect**
Returns a list of values. **Attention!** limit the number of iterations.

```csharp
// example

var value = 1;


var values = For.Collect(() => value++)
                .Take(5)
                .ToArray();

// values: [1, 2, 3, 4, 5]
```

- **StartAt**

Defines a seed value.

```csharp

// example

var values = For.StartAt(() => 3)
                .Collect(value => ++value)
                .TakeUntil(x => x == 5, inclusive: true)
                .ToArray();

// values: [3, 4, 5]
```

## Fused

Acts like a semiconductor fuse. If blown it gets immutable, which means the value and state `IsBlown` won't change any longer. You don't need an if statement in your code.

- **BlowIf**
  Gets immutable when predicate matches. After change `IsBlown` stays true.

```csharp

// example 1

var fused = Fused.Value(-1).BlowIf(value => value > 5);

fused.IsBlown; // IsBlown == false

// value and state will not change
fused.Value = 4; // Value == 4; IsBlown == false

// value and state will change, because it is blown on matching predicate.
fused.Value = 6; // Value == 6; IsBlown == true
```

- **BlowIfChanged**
  Gets immutable on value change. After change `IsBlown` stays true.

```csharp

// example 1

var numbers = Enumerable.Range(1, 100).ToList();

var removed = Fused.Value(false).BlowIfChanged(); // IsBlown == false

foreach(var number in [11, 32, 53, 64])
{
    removed.Value = numbers.Remove(number); // once the value changes it gets immutable.
}

// removed: Value == true; IsBlown == true

```

## HashCode
  
Can create hashcodes from a list of objects and hashcodes.

```csharp

// example 1
var hashCode = HashCode.FromHashCode(hashcode1, hashcode2, ...);

// example 2
var hashCode = HashCode.FromObject(obj1, obj2, ...);

// example 3
var hashCode = HashCode.CreateBuilder()
                       .AddObject(obj1, obj2, ...)
                       .AddHashCode(hc1, hc2, ...)
                       .AddObjects(objects)         // list of objects
                       .AddHashCodes(hashcodes)     // list of hashcodes
                       .GetHashCode();
```

## Id
  
An entity identifier.

```csharp

// examples
{
  var transactionId = Id.New(Guid.NewGuid());

  var invoiceNumber = Id.New<Invoice>("294-5220381-3931160");
}

// example Id considering the EntityType
{
  var guid = Guid.NewGuid();

  var deviceId = Id.New<Device>(guid);

  var sessionId = Id.New<Session>(guid);

  var eq = deviceId.Equals(sessionId) // eq = false
}
```
## If

An `if` statement that returns a value. It acts like an `if` expression in other programming languages.

```csharp
// example 1
{
  var x = 10;
  var expected = 100;

  var result = If.Value(x).Is(x => x == 1).Then(x => expected).Else(x => 20); 
  
  // result == 20
}

// example 2
{
  string? x = null;
  var expected = 1;

  var result = If.Value(() => x).NotNull()
                                .Then(x => int.Parse(x))
                                .Else(() => expected);
  // result == 1
}

// example 3
{
  var x = 10;
  var expected = 100;

  var result = If.True(x == 10).Then(() => expected).Else(() => 20);

  // result == 100
}
```

## `IIdentifiable<T>`

This is an interace for objects that have an identifier.

## IIdentifier, `IIdentifier<T>`

This is an interface for identifiers.

## Is

This is a factory for **IRangeExpression**.

- **Between**
Checks a range `from..to`.

- **Exactly**
Checks exactly one value.

- **Matching**
Checks a predicate.

- **NumericBetween**
Check numeric range.

- **OneOf**
Checks a list of options.

- **OfType**
Check the type of an object.

```
// examples

// Between example
{
  var between = new Between<int>(3, 5);

  //in range
  between.IsInRange(2); // false
  between.IsInRange(3); // true
  between.IsInRange(4); // true
  between.IsInRange(5); // true
  between.IsInRange(6); // false
}

// OneOf example
{
  var numbers = new int[] { 1, 3, 5 };
  var oneOf = Is.OneOf<int>(numbers);

  //in range
  oneOf.IsInRange(1); // true
  oneOf.IsInRange(2); // false
  oneOf.IsInRange(3); // true
}

```

## Money

This value object represents a **RegionInfo** with an **Amount**. For the `name` argument of the `New(string name, decimal amount)` method see `RegionInfo` constructor.

```
var dollar = Money.New("en-US", 10.50M);
var euro   = Money.New("de-de", 10.50M);

var eq = dollar.Equals(euro); // eq is false
```

## NamedId

This is a named identifier. The name and value are used for equality and comparison.

```csharp

// example 1
{
  var id = new NamedId.New("InvoiceNumber", Guid.NewGuid());

  // a later change of the type of the value, does not lead to changes of the classes using the id.

  // e.g. 
  // var id = new NamedId.New("InvoiceNumber", "294-5220381-3931160");

  var invoice = new Invoice<NamedId>(id);
}

// example 2
{
  var guid = Guid.NewGuid();

  var id1 = new NamedId.New("InvoiceNumber", guid);
  var id2 = new NamedId.New("InvoiceNumber", guid);

  var eq id1.Equals(id2); // eq is true


  var id3 = new NamedId.New("DeviceId", Guid.NewGuid());

  var eq = id1.Equals(id3); // eq is false
}

// example 2
{
  var id1 = new NamedId.New("InvoiceNumber", Guid.NewGuid());
  var id2 = new NamedId.New("InvoiceNumber", Guid.NewGuid());

  var eq id1.Equals(id2); // eq is true


  var id3 = new NamedId.New("DeviceId", Guid.NewGuid());

  var eq = id1.Equals(id3); // eq is false
}
```

## OneOf

This class represents disjoint alternatives of types. Types are mutually exclusive. Just one of the types is set.

- **implicit cast**

```csharp
// example

void method(OneOf<int, string> oneOf) // value can be int or string.
{
  ...
}

method(2)
method("test");
```

- **Either**
  Calls the lambda with the selected type and returns the transformed type.

```csharp
// example

var oneOf = new OneOf<int, string>(34);

// value is a double
var value = oneOf.Either(n => (double)n,        // transform to double
                         s => double.Parse(s)); // transform to double

```

- **Invoke**
  Invokes an action only if the selected type matches the specific type.

```csharp
// example 1
{
  void UseNumber(int number) { ... }

  void UseString(string str) { ... }

  oneOf.Invoke(UseNumber); // oneOf has int
  oneOf.Invoke(UseString); // oneOf has string
}

// example 2
{
    var oneOf = new OneOf<int, string, double>("myValue");
    var value = "";

    oneOf.Invoke((int _) => value = "int");       // is not executed and returns: false
    oneOf.Invoke((string s) => value = s);        // is executed and returns: true
    oneOf.Invoke((double _) => value = "double"); // is not executed and returns: false
}

// example 3
{
  void UseNumber(int number) { ... }

  void UseString(string str) { ... }

  oneOf.Invoke(UseNumber, UseString); // only one method is called
}

// example 4
{
  var oneOf = new OneOf<int, double>(12);

  if (oneOf.TryGet(out int value)) // is true
  ...

  if (oneOf.TryGet(out double value)) // is false
  ...
}
```

- **IsOfType**
  Returns true if the selected type matches T.

```csharp
// example

var oneOf = new OneOf<int, string, double>("myValue");

var isInt = oneOf.IsOfType<int>();       // isInt == false;
var isString = oneOf.IsOfType<string>(); // isString == true
var isDouble = oneOf.IsOfType<double>(); // isDouble == false;
var isDate = oneOf.IsOfType<DateOnly>(); // isDate == false;
```

- **SelectedType**
  Returns the selected type.
  
```csharp
// example

var oneOf = new OneOf<int, string, double>("myValue");

var type = oneOf.SelectedType; // type == typeof(string)
```

- **TryGet**
  Returns true if the selected type matches `T`. The out value is only set if `T` matches the selected type otherwise the out value has the `default` value of `T`.

```csharp
// example 1

var oneOf = new OneOf<int, string>("orange");

var hasState = oneOf.TryGet(out string? fruit) // fruit == "orange"
                                               // hasState == true
```
## Option{T}
  
Option can be Some or None. This should be used to get rid of null and can be used with reference types and value types.

- **==**
Can be used to compare two options ot an option and a value.

- **Either**
Calls function `some`, if ***IsSome*** is true. Calls function `none`, if ***IsSome*** is false.

- **Invoke**
Calls action `some` if ***IsSome*** is true. Calls action `none` if ***IsSome*** is false.

- **IsSomeAndAlso**
Returns true if ***IsSome*** is true and `predictate` returns true.

- **OnNone**
Calls ***Action*** `action` if `option` is none.

- **OnSome**
Calls ***Action*** `action` if `option` is some.
- **Or**
If option is some, the value is returned otherwise an alternative value is returned.

- **OrThrow**
If option is some, the value is returned otherwise an exception is thrown.

- **To<T, TResult>**
Converts an option of type T into an option of type TResult.

- **TryGet**
If returning true it has a value otherwise it returns false. This is the fastest way to get the value without having a side effect.

```csharp

// examples

var maybe = Option.Maybe(value);
if(maybe.IsSome) ...


var number = Option.Some(5);
if (number == 5) ...

if(maybe.TryGet(out int number)) ...


var some = Option.Some(value);
var none = Option.None<int>();


var values = List<int>();
var noneCounter = 0;

// case distinction without if statement.
maybe.Match(x => values.Add(x), 
           () => noneCounter++);

var str = maybe.Match(x => x.ToString(),
                     () => "unknown");


var value = 0;

maybe.OnNone(() => value = 1); // will be invoked when maybe is None.
maybe.OnSome(x => value = x);  // will be invoked when maybe is Some.


var value = maybe.Or(otherValue);    // returns value if maybe is Some otherwise otherValue.
var myObject = maybe.Or(() => new MyObject());

var value = maybe.OrThrow(); // returns value if IsSome is true otherwise throws exception.

var optionalNumber = Option.Some(12);
var newOption = optionalNumber.To(x => x.ToString()); // Option.Some("12");

var option = Option.Some(5);
if (option.TryGet(out var number))
    ...
```

## Period
  
Represents a period of time.

```csharp

// examples

var start = new DateTime(2019, 1, 1);
var end = new DateTime(2022,12, 31);

var period   = Period.New(start, end);

var duration = period.Duration;
var days     = period.Days();
var hours    = period.Hours();
var minutes  = period.Minutes();
var months   = period.Months();
var weeks    = period.Weeks(start: DayOfWeek.Monday);
var years    = period.Years();

var daysOfWeek = period.WeekDays();

if(period.IsBetween(start, end)) ...

var diff = period.SymmetricDifference(otherPeriod);

var union = period.Union(otherPeriod);
union = period.Union(startDate, endDate);

var intersected = period1.Intersect(period2);
var listOfintersected = period1.Intersect(new [] { period2, period3, period4});

var isOverlapping = period1.IsOverlapping(period2);

// is the date within the period?
var isWithin = period.IsWithin(new DateTime(2015, 6, 1));

var diff = period1.SymmetricDifference(period2);

var merged = period1.Union(period2); // only merge when overlapping.
```

## Quantity
This value object specifies a quantity with ***Unit*** and ***Value***.

- **IsEmpty**
If not initialized `IsEmpty` is true.

## RandomExtensions

Extensions to `System.Random` type.

- **GetItem**
  Selects an item randomly out of a list of items.

```csharp
// example

var rnd = new Random(1);
var numbers = Enumerable.Range(1, 5).ToArray();

var number = rnd.GetItem(numbers); //number is randomly selected from numbers

// number contains value between 1 and 5.
```

- **GetItems**
  Randomly selects `length` items from a list of items.

```csharp
// example 1
{
  var rnd = new Random(1);

  var numbers = Enumerable.Range(1, 5).ToArray();

  var randomlySelected = rnd.GetItems(numbers, 10).ToArray(); // randomly selects 10 items from numbers

  // randomlySelected.Length == 10;
}

// example 2
{
  var rnd = new Random(1);

  var numbers = Enumerable.Range(1, 10).ToArray();

  var randomlySelected = rnd.GetItems(numbers, 5).ToArray(); // randomly selects 5 items from numbers

  // randomlySelected.Length == 5;
}
```
- **IntegersWithoutDuplicates**

```csharp

// example

var rnd = new Random();
var numbers = rnd.IntegersWithoutDuplicates(min: 1, max: 100);
```

- **NextBoolean**

```csharp
// example

var boolean = rnd.NextBoolean();
```
- **NextDateOnly**
```csharp
// example
 var min = new DateOnly(2020, 6, 15);
 var max = new DateOnly(2020, 7, 15);

 var dateOnly = random.NextDateOnly(min, max);
```
- **NextDateTime** 

```csharp
// example

var dt = rnd.NextDateTime(new (2022, 6, 3), new (2022, 6, 5))
```
- **NextDouble**

```csharp
// example

var value = rnd.NextDouble(min: 3.5D, 7.2D);
```
- **NextGuid**

```csharp
// example

// with the same seed for Random you get the same sequence.
// this can be used for tests.
var guid = rnd.NextGuid();
```
- **NextTimeOnly**
```csharp
// example
var min = new TimeOnly(8, 0, 0);
var max = new TimeOnly(17, 0, 0);

var timeOnly = random.NextTimeOnly(min, max);
```

## RandomHelper

Helper for `System.Random` type.

- **GetRandomOrdinalGuids**

Returns random Guids at specific indices. The same index returns always the same Guid.

```csharp

// example

var guids1 = RandomHelper.GetRandomOrdinalGuids(new[] { 3, 5, 8 }).ToArray();
var guids2 = RandomHelper.GetRandomOrdinalGuids(new[] { 3, 5, 8 }).ToArray();

CollectionAssert.AreEqual(guids1, guids2);
```

- **GetRandomOrdinalValues**

Returns random values at specific indices. The same index returns always the same value.

```csharp

// example with DateTime
{
    var indices = new int[] { 1, 5, 10 };

    var min = new DateTime(2022, 6,  1);
    var max = new DateTime(2022, 6, 10);

    var dateTimes1 = RandomHelper.GetRandomOrdinalValues(indices, min, max).ToArray();
    var dateTimes2 = RandomHelper.GetRandomOrdinalValues(indices, min, max).ToArray();

    // dateTime1[] == dateTimes2[]
}

// example with double
{
  var number1 = RandomHelper.GetRandomOrdinalValues(new int[] { 1, 5, 10 }, 0D, 1.5).ToArray();
  var number2 = RandomHelper.GetRandomOrdinalValues(new int[] { 1, 5, 10 }, 0D, 1.5).ToArray();

  CollectionAssert.AreEqual(number1, number2);
}

//example with int
{
  var number1 = RandomHelper.GetRandomOrdinalValues(new int[] { 1, 5, 10 }, 0, 10).ToArray();
  var number2 = RandomHelper.GetRandomOrdinalValues(new int[] { 1, 5, 10 }, 0, 10).ToArray();

  CollectionAssert.AreEqual(number1, number2);
}

// example with long
{
  var number1 = RandomHelper.GetRandomOrdinalValues(new int[] { 1, 5, 10 }, 0L, 10L).ToArray();
  var number2 = RandomHelper.GetRandomOrdinalValues(new int[] { 1, 5, 10 }, 0L, 10L).ToArray();

  CollectionAssert.AreEqual(number1, number2);
}
```

- **GetRandomValues**

Generates random values from a set of values.

```csharp
// example with double with default seed returns always different values.
{
    var deviation = .1;

    var number1 = RandomHelper.GetRandomValues(new double[] { .5, 1.0, 1.5 }, deviation).Take(10).ToArray();
    var number2 = RandomHelper.GetRandomValues(new double[] { .5, 1.0, 1.5 }, deviation).Take(10).ToArray();

    CollectionAssert.AreNotEqual(number1, number2);
}

// example with double and same seed.
{
    var seed = 1;
    var deviation = .1;

    var number1 = RandomHelper.GetRandomValues(new double[] { .5, 1.0, 1.5 }, deviation, seed).Take(10).ToArray();
    var number2 = RandomHelper.GetRandomValues(new double[] { .5, 1.0, 1.5 }, deviation, seed).Take(10).ToArray();

    CollectionAssert.AreEqual(number1, number2);
}

// example with int and same seed
{
    var seed = 0;

    var numbers1 = RandomHelper.GetRandomValues(new int[] { 3, 6, 9 }, seed).Take(10).ToArray();
    var numbers2 = RandomHelper.GetRandomValues(new int[] { 3, 6, 9 }, seed).Take(10).ToArray();

    CollectionAssert.AreEqual(numbers1, numbers2);
}

// example with long and same seed
{
    var seed = 0;

    var numbers1 = RandomHelper.GetRandomValues(new long[] { 3, 6, 9 }, seed).Take(10).ToArray();
    var numbers2 = RandomHelper.GetRandomValues(new long[] { 3, 6, 9 }, seed).Take(10).ToArray();

    CollectionAssert.AreEqual(numbers1, numbers2);
}
```

## Rc

A reference counter.

```csharp
// examples

var rc = Rc.New("test"); // Counter = 0

var str1 = rc.Get();     // Counter = 1

if(rc.TryGet(out string str2))...  // Counter = 2

var eq = rc1.Equals(rc2); //compares values and counters.

var eq = rc.ValueEquals(str1); //compares values only.
```

## Result<TOk, TError>

A Result type is typically used in **CQRS** scenarios where commands don't deliver data. You just get an ***ok*** or an ***error***. The other advantage is that a result can be sent over the network depending whether `TOk` and `TError` are serializable.

- **Either**
If `IsOk` is true the delegate function ***ok*** is called otherwise ***error***.

- **Invoke**
If `IsOk` is true the delegate action ***ok*** is called otherwise ***error***.

- **IsOk**
Returns true if the result is ***ok*** otherwise false.

- **OkOrThrow**
Returns the ***Ok*** value or throws an exception, if `IsOk` is false.

- **OnError**
Is called only when `IsOk` is false;

- **OnOk**
is called only when `IsOk` is true;

- **ToError**
Returns ***error*** or throws an exception is `IsOk` is true.

- **ToOk**
Returns ***ok*** or throws an exception is `IsOk` is false.

- **ToOption**
Creates on [Option{T}](Foundation#optiont) from the `Result`. If `IsOk` is true `Option.Some(TOk)` is created otherwise `Option.None<TError>`.

- **TryGetError**
If true an ***error*** value exists otherwise it is false and ***error*** is not set.

- **TryGetOk**
If true an ***ok*** value exists otherwise it is false and  ***ok*** is not set.

### **`Result<TOk, TError>`**

A result can be either `TOk` or `TError`. If `IsOk` is true then `TOk`is available otherwise `TError` You just get an OK or an Error.

### **`Result<TError>`**

This result has only `TError` and no `Ok` value. It just has the boolean `IsOk`;

```csharp

// examples
{
  var result = Result.Ok("solved");
  var value = 0;

  //invokes action
  result.Invoke(ok => value = ok, error => throw error);
  
  //returns new value
  var value = result.Either(ok => 1, error => -1);
}

// examples with ok
{
  var result = Result.Ok(value);

  if(result.TryGetOk(out var ok)) Console.WriteLine(ok);

  var newValue = result.IsOk ? result.ToOk() : -1;

  var ok = result.OkOrThrow();
}

// example with error
{
  var result = Result.Error(new NotImplementedException());

  if(result.TryGetError(var out error)) throw error;
  
  // throws an exception if IsOk is true.
  var error = result.ToError();
}
```

## ReturnValueException

Should be thrown on unexpected return values.

## ReturnValueNullException

Should be thrown on unexpected `null` return.

## ReturnValueOutOfRangeException

Should be thrown when return value is not within the expected range.

## Scope

This class can be used to avoid state. With this class you can have e.g. an if statement that always returns value.

- **ReturnsOption**
  - Returns an [Option{T}](Foundation#optiont).
  - Returns an [Option{T}](Foundation#optiont). If `decision` is true it returns `Some`  otherwise `None`.

- **Returns**
Returns allways a value.

```
// examples
{
var result = Scope.Returns(() =>
             {
                 var evenNumbers = Enumerable.Empty<int>();
                 foreach(var number in numbers)
                 {
                     if(number % 2 == 0) evenNumbers = evenNumbers.Append(number);
                 }
                 return evenNumbers;
             })
}
```
## TimeDef

A generic time definition. `TimeDef` objects can be always compared.

```csharp

//examples

var day = new TimeDef.Day(2); // day of month: yyyy-mm-02

var duration = TimeDef.DateTimeSpan(from, to);

var days = new TimeDef.Days(3); // number of days

var hour    = new TimeDef.Hour(8);    // 08:00
var minute  = new TimeDef.Minute(30); // xx:30

var months  = new TimeDef.Month(Month.Apr, Month.Jul); // April, July

var weekday = new TimeDef.Weekday(DayOfWeek.Monday, DayOfWeek.Wednesday); // Monday, Wednesday

var notMondayAndNotWednesday = new TimeDef.Not(weekday); // not Monday and not Wednesday

var day2 = new TimeDef.Day(2); // yyyy-mm-02
var day3 = new TimeDef.Day(3); // yyyy-mm-03

var day2OrDay3 = new TimeDef.Or(day2, day3);

// 2015.9.12
var td1 = new TimeDef.FromDate(2015, 9, 12);

// 2015.11.1
 var td2 =  new TimeDef.FromDate(2015, Month.Nov, 1);

var eq = td1.Equals(td2);

var difference = TimeDef.Difference(td1, td2);

var union = TimeDef.Union(td1, td2);

var date = TimeDef.FromDateOnly(new DateOnly(2022, 6, 12));                // 2022.06.12

var dateTime = TimeDef.FromDateTime(new DateTime(2022, 6, 13, 8, 30, 0));  // 2022.06.13 08:30

var time = TimeDef.FromTimeOnly(new TimeOnly(8, 13));                      // 08:00
```
## TimedRc

A timed reference counter.

```csharp

Rc<string> rc = ...
var timedRc = TimedRc.New(rc); // Timestamp is DateTime.UtcNow.

var value = timedRc.Get(); // timestamp is changed.
```

## TriState

Can have three states. Two defined states and one undefined.

```csharp

// TriState examples
// -----------------
{
  var tristate = new TriState();            // no state
  Assert.IsTrue(tristate.State.IsNone);     // State has no state.
}
{
  var tristate = new TriState(false);       // state is false

  Assert.IsTrue(tristate.State.IsSome);     // has state
  Assert.IsFalse(tristate.State.OrThrow()); // State is false
}
{
  var tristate = new TriState(true);        // state is true
  Assert.IsTrue(tristate.State.IsSome);     // has state
  Assert.IsTrue(tristate.State.OrThrow());  // state is true
}
```

## TriState<TState1, TState2>

Can have three states. Two defined states and one undefined. This is an extension of [OneOf](#oneof).

```csharp
// TriState<TState1, TState2> examples
// -----------------------------------

// initialization examples
{
  var tristate = new TriState<int, string>(); // has no state
  var hasState = tristate.State.IsSome;       // hasState == false


  var tristate = new TriState<int, string>(5); // has state
  var hasState = tristate.State.IsSome;        // hasState == true
}
```
- **Invoke:** Is called on a specific state.

```csharp
// Invoke examples TriState<int, string>
{
  var value = "";

  tristate.Invoke(state1: state => value = $"{state}");

  tristate.Invoke(state2: state => value = state);

  tristate.Invoke(none: () => value = "none");


  // no if needed
  tristate.Invoke(state1: state => value = 5,
                  state2: state => value = int.Parse(state),
                  none: -1);
}
```

- **Either:** Is called on a specific state and returns a value.

```csharp
// Match example: Match always returns a value
{
   var tristate = new TriState<int, string>(5);

   // value is 5
   var value = tristate.Either(state1  =>  state1,  // state1 is 5
                               state2  =>  int.Parse(state2),
                               noState => -1);
}
```

- **OnState1:** is called on state1 and returns an optional
- **OnState2:** is called on state2 and returns an optional

```csharp

// example 1
var tristate = new TriState<int, string>(2);

var value = tristate.OnState1(state => state + 10).OrThrow(); // value == 2

// example 2

var sut = new TriState<int, string>("hello");

var value = sut.OnState2(state => state + " world").OrThrow();

```
- **TryGet**

```csharp
// TryGet examples
{
  var tristate = new TriState<int, string>(5);

  var hasState = tristate.TryGet(out int state); // state == 2, hasState == true


  var tristate = new TriState<int, string>("apple");

  var hasState = tristate.TryGet(out string? state); // state == "apple", hasState == true
}
```
