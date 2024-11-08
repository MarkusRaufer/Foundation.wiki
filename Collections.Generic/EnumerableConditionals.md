# EnumerableConditionals

Extends `IEnumerable<T>` with **LINQ** like conditionals functions.

**Definition**
Namespace: Foundation.Collections.Generic

- [EnumerableConditionals](#enumerableconditionals)
  - [AddIfEmpty](#addifempty)
  - [EmptyIfNull](#emptyifnull)
  - [IfEmpty](#ifempty)
  - [IsInAscendingOrder](#isinascendingorder)
  - [IsSubsetOf](#issubsetof)
  - [IsNullOrEmpty](#isnullorempty)
  - [ModifyIf](#modifyif)
  - [NotNull](#notnull)
  - [NotOfType](#notoftype)
  - [OnlyWhen](#onlywhen)
  - [ThrowIfElementNull](#throwifelementnull)
  - [ThrowIfEmpty](#throwifempty)
  - [ThrowIfNull](#throwifnull)

Some examples:

## AddIfEmpty

Adds an item if the list is empty.

```csharp
// example

var numbers = Enumerable.Empty<int>();

var notEmptyNumbers = numbers.AddIfEmpty(() => 10)
                             .ToArray(); // notEmptyNumbers.Length == 1

var number = notEmptyNumbers.First();    // number == 10

```

## EmptyIfNull
Returns an empty enumerable if items is null.

```csharp
// example

IEnumerable<int>? numbers = null;

foreach(var number in numbers.EmptyIfNull()) // numbers is empty
{
   ...
}
```

## IfEmpty

Returns alternative elements if enumerable is empty.

```csharp
// example 1
{
   var numbers1 = Enumerable.Range(0, 5);
   var numbers2 = Enumerable.Range(5, 5);

   var result = numbers1.IfEmpty(numbers2).ToArray();
   
   //result: [0, 1, 2, 3, 4]
}

// example 2
{
   var numbers1 = Enumerable.Empty<int>();
   var numbers2 = Enumerable.Range(5, 5);
   var result = numbers1.IfEmpty(numbers2).ToArray();
   
   //result: [5, 6, 7, 8, 9]
}

// example 3
{
   var numbers = Enumerable.Empty<int>();
   var result = numbers.IfEmpty(() => new [] { 10 }).ToArray();
   
   //result: [10]
}

// example 3
{
   var numbers = Enumerable.Empty<int>();

   var result = numbers.IfEmpty(x => 0, x.Max()); // if empty Max would throw an exception
   
   //result: 0
}
```

## IsInAscendingOrder

Returns true if all items are in ascending order.

```csharp
// example 1
{
   var numbers = Enumerable.Range(1, 5);

   // items must be comparable.
   var asc = numbers.IsInAscendingOrder(); // asc == true
}

// example 2
{
   var numbers = new[] { 3, 4, 4, 7, 9 };

   var asc = numbers.IsInAscendingOrder(); // asc == false
}

// example 2
{
   var numbers = new[] { 3, 4, 4, 7, 9 };

   var asc = numbers.IsInAscendingOrder(allowEqual: true); // asc == true
}

// example 3
{
   var numbers = new[] { 3, 4, 4, 7, 9 };

   var asc = numbers.IsInAscendingOrder((a, b) =>
   {
         if (a < b) return CompareResult.Smaller;
         if (a > b) return CompareResult.Greater;
         return CompareResult.Greater;
   }); // act == true
}
```

## IsSubsetOf

Checks if `rhs` is a subset of `lhs`.


## IsNullOrEmpty

Returns true if items is null or empty.

## ModifyIf

Modifies a `IEnumerable<T>` if condition is `true`` otherwise it returns the unmodified list of items.

```csharp
# example

var s1 = "1";
var s2 = "2";
string? s3 = null;
var s4 = "4";

var items = Enumerable.Empty<string>()
                      .Append(s1)
                      .Append(s2)
                      .ModifyIf(() => s3 is not null, elems => elems.Append(s3!))
                      .Append(s4)
                      .ToArray();

# items == ["1", "2", "4"]
```
## NotNull

Filters null items.

## NotOfType

Returns all items not of a list of types.

```csharp
// example

{
   var values = new object[] 
   { 
       1, 
      "2", 
      new DateOnly(2022, 3, 5), 
       4, 
      "5", 
      6.6 
   };

   var noString = values.NotOfType(types: typeof(string)).ToArray();

   // noString = [1, (2022, 3, 5), 4, 6.6]
}
```

## OnlyWhen

Acts like a valve. If predicate is satisfied it returns all elements otherwise an emtpty list.

```csharp
var numbers = Enumerable.Range(1, 10);

// actual is empty
var actual = numbers.OpenWhen((n, i) => i == 11);


actual = numbers.OpenWhen((n, i) => i >= 5)
// actual == [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

## ThrowIfElementNull

Throws an `ArgumentNullException` if an element of the enumerable is null.

```csharp
// example

var strings = new string [] { "one", null, "three" };

foreach(var str in strings.ThrowIfElementNull()) // throws ArgumentNullException
{
   ...
}
```

## ThrowIfEmpty

Throws an `ArgumentOutOfRangeException` if the enumerable is empty.

## ThrowIfNull

Throws an ArgumentNullException if enumerable is null.


```csharp
// example

IEnumerable<int>? numbers = null;

foreach(var number in numbers.ThrowIfNull()) // throws an ArgumentNullException
{
   ...
}